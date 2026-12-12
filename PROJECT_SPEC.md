# Slate — Project Spec

## Overview

A CLI tool that scans a directory of camera footage, generates short AI-written
descriptions of each clip's content using a local vision-language model, and
appends those descriptions to the filenames — so generic camera-generated names
like `A017_C015_0806GQ.mov` become self-describing.

Personal-use tool, Apple Silicon only, no cloud dependency.

## Platform Constraint

**Apple Silicon Mac only.** This is a hard requirement, not a limitation to
work around:
- MLX (and mlx-vlm) only runs on Apple Silicon.
- ProResRAW decoding relies on `qlmanage`/AVFoundation, which are macOS-only.
- The tool should check `platform.machine() == 'arm64'` at startup and fail
  with a clear error rather than a cryptic MLX import failure. See
  Preflight Checks, below, for the full concrete startup check this implies.

## Preflight Checks

Run once, at the very start of **every** invocation — `--dry-run`,
`--rename-only`, and `--process-and-rename` alike — before any inference or
file renaming happens. Rationale: fail fast with one specific, actionable
error message per problem, rather than surfacing a confusing downstream
failure (a cryptic MLX import error, or a `FileNotFoundError` from a
`subprocess.run` call halfway through a batch) after the tool has already
started doing real work.

**Run every check and report all failures together**, rather than stopping
at the first one — same "report all problems up front" principle already
used for Phase 2's pre-flight (missing files, name collisions). Knowing
about a missing `ffmpeg` *and* a missing `qlmanage` in one pass is more
useful than fixing one, re-running, and discovering the next.

1. **Running on macOS** — `platform.system() == "Darwin"`. Checked first,
   since every other check below is meaningless on a non-Mac platform.
2. **Apple Silicon** — `platform.machine() == "arm64"`, per the Platform
   Constraint section above. An Intel Mac passes check 1 but fails here —
   worth a distinct error message ("slate requires Apple Silicon; MLX does
   not support Intel Macs") rather than reusing check 1's wording.
3. **`ffmpeg` on `PATH`** — `shutil.which("ffmpeg")` is not `None`.
   Third-party (typically Homebrew-installed), so its absence is one of the
   most likely tool checks to actually trigger. Error message should
   suggest the fix (e.g. `brew install ffmpeg`).
4. **`ffprobe` on `PATH`** — `shutil.which("ffprobe")` is not `None`.
   Ships alongside `ffmpeg` in the same Homebrew package, but checked
   independently since it's a separate binary — a partial/corrupted
   install could plausibly have one without the other.
5. **`qlmanage` on `PATH`** — `shutil.which("qlmanage")` is not `None`.
   A macOS system binary (`/usr/bin/qlmanage` under normal circumstances),
   so this should always pass on a stock install; the check exists as a
   defensive guard against unusual environments (a minimal/managed
   corporate image, a stripped-down CI-style macOS runner) where it's been
   removed or `PATH` doesn't include the usual system directories.
6. **`sips` on `PATH`** — `shutil.which("sips")` is not `None`. Same
   rationale as `qlmanage`: a standard macOS system binary, checked
   defensively rather than because it's expected to actually fail.
7. **`exiftool` on `PATH`** — `shutil.which("exiftool")` is not `None`.
   Third-party (typically Homebrew-installed), same rationale as `ffmpeg`.
   Checked unconditionally on every invocation, not just when metadata
   embedding (`--add-metadata`/`--metadata-backfill`) is actually used —
   keeps this check flat/mode-unaware like the rest of the list, at the
   cost of requiring `exiftool` even for users who never touch those
   flags. Error message should suggest the fix (`brew install exiftool`).

**Conditional, fatal check — not part of the flat list above:**
`mp4dump`/`mp4extract`/`mp4edit` (Bento4, `brew install bento4`) back the
`mebx`-track repair described in Metadata Embedding, below.
`run_metadata_tool_checks()` (`preflight.py`) is a second, separate
function from `run_preflight_checks()`, but unlike check 7's flat/
mode-unaware treatment of `exiftool`, this one is *conditional*: the
caller (`cli._run_preflight_or_exit`) only runs it, and only lets its
failures block startup, when `--add-metadata` or `--metadata-backfill` is
passed — requiring Bento4 unconditionally would force it on every user,
including ones who never touch metadata embedding at all.

Once gated on that flag, though, a missing Bento4 binary *is* just as
fatal as a missing `exiftool`, not a warn-and-continue: an earlier design
treated it as advisory, on the theory that the `mebx` repair it enables
is best-effort on top of a Keys/mdta write that already succeeded without
it. That's true in isolation, but it misses that the repair's *inputs*
(the pre-remux `hdlr`/`stsd` atoms) only exist transiently, inside the one
`_ffmpeg_write_keys_family()` call that needs them — once that call
finishes and overwrites the file, they're gone. So a file processed while
Bento4 is missing can never be repaired by a later run, even after
installing Bento4 and re-trying — there's nothing left to source the
correct atoms from (see spec/metadata-write-corruption.md's "Where this
leaves things" for the full reasoning). A silent warning under those
conditions risks the exact permanent, unrecoverable degradation this
whole investigation was trying to prevent — hence a hard requirement,
same severity as checks 1–7, just conditional on the two flags instead of
unconditional.

**Scope note:** these checks only confirm the five binaries exist and are
executable — they say nothing about whether `ffmpeg`/`qlmanage` can decode
any *particular* clip's codec. That's a separate, per-file concern already
covered by the attempt-and-fallback ladder in Frame Extraction Strategy
(above): a clip-specific decode failure is expected, recoverable, and
handled by marking that one group `"error"` in `rename_mappings.json`, not by
failing the whole run. Preflight checks catch the case where the tool
can't function *at all*; the extraction ladder catches the case where one
clip can't be decoded even though the tools are present and working.

## Source Footage Format

The camera writes two files per recording, sharing the same base filename:
- `<name>.MOV` — ProResRAW, full resolution (e.g. 6K)
- `<name>.MP4` — H.264/H.265 in-camera proxy, lower resolution, same content

ffmpeg **cannot decode ProResRAW** (no native decoder exists, hardware or
software). Regular ProRes is fine via ffmpeg/VideoToolbox, but ProResRAW is
not. This is why the MP4 proxy matters: it's ffmpeg-readable and full
resolution buys no accuracy benefit for a VLM (see next section), so the
proxy should be strongly preferred as the captioning source when present.

## Model / Inference

**Library:** [mlx-vlm](https://github.com/Blaizzy/mlx-vlm) — MLX-native
vision-language model inference on Apple Silicon.

**Chosen model:** `mlx-community/Qwen2-VL-2B-Instruct-4bit`
- ~1.5GB, fast inference (well under 1s/frame on Apple Silicon)
- Good general scene/object recognition for short captions
- Configurable via the `model` key in `config.toml`, or overridden per-run
  with `--model REPO_ID` (see Configuration, below, for precedence) — takes
  any Hugging Face repo ID that mlx-vlm/huggingface_hub can resolve, not
  just the models listed here.
- Reasonable fallback alternatives if quality/speed needs shift later:
  - **Smaller/faster, purpose-built for short captions:**
    `vikhyatk/moondream2` — this is the canonical Moondream2 repo, not a
    confirmed mlx-community quantized build; verify an MLX-compatible
    revision/quant exists before switching to it.
  - **Larger, better fine-grained accuracy:**
    `mlx-community/Qwen2.5-VL-7B-Instruct-4bit` — ~5GB, slower.

**Key finding:** VLM inference time depends on the *input JPEG size fed to the
model*, not the source video resolution — the model resizes internally to its
native processing resolution regardless of whether the source was 6K RAW or
1080p. This means **6K ProResRAW does not slow down the captioning step** —
it only affects the frame-extraction step (see below).

**Caption prompt.** Instruction-tuned VLMs (Qwen2-VL included) default to
full descriptive sentences with scene-setting preamble ("In this image, we
can see...") unless explicitly steered away from it — a bare word-count
request ("in 5 to 8 words") is not enough on its own; it needs to be paired
with an explicit format constraint and a one-shot example to actually get
compliance. Default prompt text:

```
Describe the main subject and action in this frame in 5 to 8 words.
Respond with only a short lowercase phrase — no full sentence, no
punctuation, no preamble like "the image shows" or "this is a picture of".

Example output: waves crashing on rocky shore
```

- **Configurable via the `prompt` key in `config.toml`** (see
  Configuration, below) — **config-only, no CLI flag**, same rationale as
  `max_file_name_length`: a multi-line prompt isn't something worth
  retyping as a command-line argument on every invocation.
- **Word count is a soft target, not a guarantee** — no prompt wording
  makes an LLM/VLM reliably count words. The actual hard backstop is a
  generation-time **max token cap** (~20–25 tokens) on the model call
  itself, independent of the prompt text, so a model that ignores the
  instruction still can't produce a full paragraph. This is a fixed
  implementation detail, not currently exposed as a config option.
- This prompt text is the thing "iterating on prompt wording across
  multiple attempts" (mentioned when the dry-run re-run behavior was
  first speced out) refers to in practice — expect to revise it against
  real footage before settling on a final default.

**Caption normalization.** Raw model output is defensively normalized
before it ever reaches Filename Assembly — the prompt's formatting
requests (lowercase, no punctuation, one short phrase) are a soft target,
not a guarantee, same reasoning as the max-token backstop above. Applied
in this order:
1. **Replace filesystem-unsafe characters with a space:** `/` (a single
   filename path component can never contain one — the OS reads it as a
   path separator, which would turn an otherwise-valid rename into a hard
   `os.rename` failure) and the NUL byte `\0` (terminates a C-style string
   at the OS/syscall level). Extremely unlikely from real model output,
   but cheap to guard against so one degenerate caption can't break a
   rename mid-batch — consistent with this doc's general stance of
   isolating a single bad clip to its own `"error"` group rather than
   letting it disrupt the run. Done first, before whitespace collapsing
   below, so any space just introduced here gets cleaned up along with
   everything else.
2. Strip leading/trailing whitespace, and collapse any internal
   newlines/repeated whitespace to a single space — the prompt asks for
   one phrase, but nothing stops the model from wrapping output across
   lines.
3. Strip a single pair of surrounding quote characters (`"`/`'`), if
   present — models occasionally wrap their answer in quotes despite not
   being asked to.
4. Lowercase the entire string.
5. Strip trailing sentence-ending punctuation (`.`, `,`, `!`, `?`) —
   trailing only; punctuation elsewhere in the phrase is left alone.

**Explicitly out of scope:** the legacy Mac OS `:`/`/` display-translation
quirk (Finder shows a literal `:` typed by a user as-is, but historically
translated `/`↔`:` for compatibility with old HFS path syntax). `slate`
renames files directly via `os.rename`, never through Finder, so a literal
`:` in a caption is not a real risk — it's an ordinary, valid byte in an
APFS filename at the syscall level. Only `/` and NUL are actually
forbidden there, which is why they're the only two characters filtered in
step 1, above.

**Caption length cap.** After normalization above, the caption is
truncated to a maximum of **70 characters**, cutting at the last
whitespace boundary at or before position 70 (never mid-word), with no
ellipsis or other marker appended. This is a fixed cap, independent of
and applied *before* `max_file_name_length` (Filename Assembly, below) —
it exists so a caption that slips past the generation-time token backstop
(tokens ≠ characters, and a token cutoff can land mid-word) can't
dominate the whole filename budget on its own. Not currently a config
option — a fixed implementation detail, same as the max-token cap above.

**No bracket-wrapping.** Earlier worked examples throughout this doc
showed captions wrapped in `[brackets]` (e.g. `[waves crashing on rocky
shore]`) — that was illustrative formatting only, never a decided
behavior, and has been corrected throughout. The normalized caption is
inserted as **plain text**, relying entirely on Filename Assembly's
existing spacing rule (single-space joins, empty segments omitted) to
separate it from the rest of the assembled name.

## Model Caching

`slate` does not implement its own model cache — `mlx-vlm` resolves model
IDs like `mlx-community/Qwen2-VL-2B-Instruct-4bit` through `huggingface_hub`,
which has its own standard, well-established local cache convention. No
bespoke caching logic is needed; this section just documents the behavior
so it isn't a surprise at first run.

- **Default location:** `~/.cache/huggingface/hub/`, content-addressed per
  repo (e.g. `models--mlx-community--Qwen2-VL-2B-Instruct-4bit/`, with
  `blobs/`/`refs/`/`snapshots/` inside). Shared machine-wide with any other
  HF-based tool (LM Studio, other mlx-vlm scripts, `transformers`, etc.) —
  downloading a model once benefits every tool that references the same
  repo ID, rather than `slate` keeping a private copy.
- **Relevant environment variables** (standard `huggingface_hub` behavior,
  not `slate`-specific):
  - `HF_HOME` — base dir for all HF state (default `~/.cache/huggingface`).
  - `HF_HUB_CACHE` — the model/repo cache specifically (default
    `$HF_HOME/hub`). Users can override this to point at a different disk
    (e.g. an external SSD) if they'd rather not put multi-GB weights on
    their boot volume.
  - `HF_HUB_OFFLINE=1` — skips the network check for newer revisions and
    uses the cache as-is; useful once a model is already downloaded, since
    it removes a network dependency from what is otherwise a fully local
    pipeline.
- **One-time exception to "no cloud dependency":** the project's stated
  design goal (see Overview) is no cloud dependency, but the *first* run
  with a given model requires network access to download its weights
  (~1.5GB for the chosen 2B-4bit model). Every run after that is fully
  local. Worth surfacing in the CLI (e.g. a log line on first download) so
  it reads as an expected one-time step, not a violation of the "no cloud"
  premise.
- **Disk usage compounds across models:** switching models (e.g. trying
  the Moondream2 or Qwen2.5-VL-7B fallback) does not clean up the
  previously-downloaded one — each lives as a separate cache entry
  (~1.5GB–5GB apiece). Not a problem worth solving in `slate` itself (the
  standard `huggingface-cli delete-cache` / `huggingface_hub` cache
  management tools already cover this), just worth knowing about if
  experimenting with multiple models during development.

## Startup Time

Importing `mlx_vlm` pulls in `transformers`, `mlx.core`, `httpx`, and the
rest of that dependency tree — about **0.9 s** of pure import cost on an
M-series machine, before a single frame is decoded. `slate`'s own modules
account for a few milliseconds combined, so compiling them (Cython, mypyc,
Nuitka) buys nothing; the heavyweight packages are already compiled C
extensions with nothing left to squeeze.

The fix is to **not import what a given run won't use**. `inference.py`
keeps the heavy names (`mlx_vlm.load` / `.generate` /
`prompt_utils.apply_chat_template` / `utils.load_config`, plus
`huggingface_hub.snapshot_download`) as module-level `None` placeholders and
populates them on first use via `_ensure_mlx_deps()` / `_ensure_hub_deps()`.
`cli.py` imports `inference` for its function names only — resolving those
names is cheap until something actually calls one. Result:

- `--version`, `--help`, a failed preflight, a usage error — no heavy
  import at all (~0.1 s end to end instead of ~1 s).
- `--rename-only` (Phase 2) never captions, so it never touches `mlx_vlm`
  or `huggingface_hub`.
- `--dry-run` / `--process-and-rename` still pay the cost, but only at the
  first caption — after preflight, config resolution, discovery, pairing,
  and the `slate … started` / file-list output have already printed, so
  the run *looks* responsive instead of stalling silently on launch.

Placeholders are declared at module scope (rather than imported inside each
function) specifically so tests can monkeypatch them without importing the
real packages — the unit suite runs without `mlx_vlm` loaded.

## Frame Extraction Strategy

Operates on a single **selected source file** — whichever file the File
Pairing & Source Selection Logic (below) decided to use for a given clip.
Decode-method-agnostic: it doesn't matter whether the source file is a
`.MOV`, `.MP4`, or something else — the same three-step ladder applies to
whatever file it's handed.

**Step 1 — try `ffmpeg` directly.** This succeeds for H.264/H.265 (the MP4
proxy) and regular ProRes (via VideoToolbox), and fails for ProRes RAW and
camera-manufacturer RAW formats ffmpeg has no decoder for (X-OCN, N-RAW,
Canon RAW/Cinema RAW Light, etc. — see the caveat on plain ProRes below).
Detection is **attempt, not predict**: run the real extraction command and
check its exit status / whether it produced output, rather than
maintaining a static list of "known good" codecs — that list would need
constant upkeep as new camera RAW formats show up, where a live
attempt-and-fallback doesn't.
- Seek before decode (`-ss` before `-i`) for speed
- Downscale during extraction, not after (avoid full-res intermediate)
- **`num_frames_for_caption` frames per clip (default 3), spread across the
  clip, fed to the model together as one native multi-image call — one
  caption.** `mlx-vlm` (confirmed against the installed `0.6.17`) does
  accept a list for its `image` argument and a matching `num_images` on
  `apply_chat_template`, and Qwen2-VL's `MODEL_CONFIG` entry in
  `mlx_vlm.prompt_utils` is a genuine multi-image message format — not the
  speculative "unconfirmed" state an earlier version of this doc described.
  `inference.generate_caption()` takes `image_paths: list[str]` and passes
  it straight through as `image=image_paths`/`num_images=len(image_paths)`;
  no per-frame captioning + merge logic needed.
  - **Frame positions** are fractions of clip duration (from `ffprobe`'s
    `format=duration`), evenly spaced across `[0.0, 1.0]` and then each
    clamped into `[MIN_FRAME_POSITION_FRACTION, MAX_FRAME_POSITION_FRACTION]`
    = `[0.05, 0.9]` — landing right at the true start or end risks a
    black/fade/empty frame outside the real content. For the default
    `num_frames_for_caption=3` this produces exactly `[0.05, 0.5, 0.9]`
    (only the two endpoints move; the true midpoint 0.5 is already in
    range); `num_frames_for_caption=1` is a degenerate case, just
    `MIN_FRAME_POSITION_FRACTION`. See `extraction._frame_position_fractions()`.
  - **Configurable** via the `num_frames_for_caption` key in `config.toml`
    or `--num-frames-for-caption N` (see Configuration, below, for
    precedence — same pattern as `model`).
  - **RAW-format fallback still yields exactly one frame per clip**:
    `qlmanage -t` has no seek control (always grabs a fixed/poster frame),
    so `extract_frames()` degrades to its single-frame `qlmanage`/`sips`
    path for any clip ffmpeg can't decode, or whose duration `ffprobe`
    can't read — same Step 2/Step 3 ladder as before, just applied once
    per clip instead of once per requested frame (if the *first* `ffmpeg`
    timestamp attempt fails, the whole clip falls back rather than
    producing a partial/inconsistent frame set).

```bash
# One of num_frames_for_caption calls, -ss position varying per frame
# (0.05, 0.5, 0.9 fractions of duration for the default of 3 frames):
ffmpeg -ss 00:00:01.234 -i input.mp4 -vframes 1 -vf scale=896:-1 frame_0.jpg
```

**Optional hardware-accelerated variant for regular ProRes (not RAW):**
```bash
ffmpeg -hwaccel videotoolbox -i input.mov -vf scale=896:-1 -vframes 1 frame.jpg
```

**Review preview: a composited grid, decoupled from what the model sees.**
`extraction.build_montage()` stitches the extracted frames into one
left-to-right strip (`ffmpeg`'s `hstack` filter; a plain byte-copy when
there's only one frame) and that composite — not the individual frames —
becomes the single preview JPEG written to `review/` and hashed for
`review_sync.py`'s human-rename detection. This is purely a review
artifact: the model captions from the individual extracted frames
directly (native multi-image), never from the montage, so montage
compositing can never affect caption quality. The individual per-frame
JPEGs live in a `tempfile.TemporaryDirectory()` for the duration of one
clip's processing and are discarded once the montage is built — they're
never persisted or referenced by `rename_mappings.json`, so no
determinism guarantee is needed for them across separate runs, only for
the review-facing montage's placement in Phase 1's already-existing
skip-before-regenerate logic (a group already recorded in
`rename_mappings.json` is never reprocessed — see Phase 1 step 2 — so
the montage for a given group is built at most once, ever).

> **Note on "ProRes" vs. "ProRes RAW":** per the Platform Constraint
> section above, **regular ProRes decodes fine via ffmpeg/VideoToolbox —
> only ProRes RAW does not.** If Step 1 should be skipped for plain ProRes
> too, that's a change from what's documented earlier in this spec and
> needs to be confirmed explicitly, not assumed from a passing mention.

**Step 2 — if `ffmpeg` fails, fall back to `qlmanage`**, which uses
Apple's native frameworks (AVFoundation, or a vendor's own installed
QuickLook plugin — see Extensibility note below) and so can decode formats
ffmpeg can't, including ProRes RAW and other manufacturer RAW formats:

```bash
qlmanage -t -s 1024 -o /tmp A017_C015_0806GQ.mov
```

`qlmanage -t` always outputs **PNG**, regardless of the requested output name.
Convert to JPEG afterward with `sips` (no extra dependency):

```bash
sips -s format jpeg /tmp/A017_C015_0806GQ.mov.png --out /tmp/frame.jpg
```

**Step 3 — if `qlmanage` also fails** (no output produced, e.g. no
QuickLook generator registered for that file's type): this clip cannot be
processed. **Print an error naming the file, mark its group as errored in
`rename_mappings.json`** (see the `status` field in Phase 1's schema, below),
**and move on to the next file** — this must not halt the rest of the
batch, consistent with how partial failures are already handled elsewhere
in this doc (Phase 2 pre-flight, the MOV/MP4 pair-deletion edge case).

**Extensibility note:** `qlmanage` does no decoding of its own — it just
triggers whatever QuickLook generator/plugin macOS has registered for a
file's type, which for ProRes RAW happens to be Apple's own AVFoundation.
The same fallback path works unmodified for other camera-manufacturer RAW
formats ffmpeg can't read (e.g. RED `.r3d`, Blackmagic `.braw`, or the
X-OCN/N-RAW/Canon RAW formats mentioned above), *if* the user has the
relevant vendor's QuickLook plugin installed — `slate` wouldn't need any
format-specific code, just a file routed through the same `qlmanage`/`sips`
path. The current Source Footage Format section above still scopes this
project to a single camera's `.MOV`/`.MP4` pairs; this note just explains
why Step 2/Step 3 generalize cleanly if that scope ever widens. Two
caveats carry over from the ProRes RAW case: `qlmanage -t` has no seek
control (always grabs a fixed/poster frame, unlike ffmpeg's `-ss`), and
thumbnail fidelity depends entirely on the vendor's plugin implementation,
not on `slate`.

## Input Selection: `--input-dir` vs. `--input-files`

Two mutually exclusive ways to tell `slate` which files to operate on for a
given invocation. Applies to `--dry-run` and `--process-and-rename`
(anything that does file discovery); `--rename-only` doesn't discover files
at all — it operates purely on the `rename_mappings.json` it's given.

- **`--input-dir DIR`** (directory-scan mode): walks `DIR` for camera
  footage files, grouping by shared stem per the Pairing Logic below.
- **`--input-files FILE [FILE ...]`** (explicit-list mode): operates only on the
  exact filenames passed on the command line, e.g.:
  ```
  slate --input-files clip1.MOV clip1.MP4 clip2.MP4 clip3.MOV
  ```
  Accepts one or more files, in any order; mixing complete pairs and
  singles in the same invocation is fine, since stem-grouping (Pairing
  Logic step 1, below) still applies to whatever's in the list.

**Defined behavior — strictly scoped to the passed set, nothing
auto-discovered.** If a file's sibling exists on disk but wasn't included
in `--input-files`, `slate` does not go looking for it. E.g. passing only
`clip1.MOV` (and not `clip1.MP4`, even though it sits right next to it)
means clip1 is treated as a **single-file group** (Pairing Logic step 2) —
not a verified pair — so the MP4 is left completely untouched: not
compared, not renamed, not even considered for the `os.path.getsize`
check. This is deliberate, not an oversight: `--input-files` means "operate on
exactly this list, nothing implied," which matters both for
reproducibility (the same explicit list always touches the same files,
regardless of what else is sitting in the directory) and for deliberately
excluding one file from a batch without having to move it elsewhere first.

- **Mutually exclusive** with `--input-dir` — passing both is a usage
  error, same pattern as `--prepend-generated-name`/`--append-generated-name`.
- **Exactly one of the two is required** — specifying neither is also a
  usage error, not a default-to-cwd fallback.
- Paths may be relative or absolute, resolved the same as any other
  CLI-supplied path.

## Input Validation

Runs on the resolved input set (from `--input-dir` or `--input-files`) at
the very start of Phase 1, before pairing, frame extraction, or inference —
so junk never reaches the slow/expensive steps.

Two layers:

1. **Name filter (directory scans only).** `discover_input_dir` skips any
   entry whose name starts with `._`. Those are **AppleDouble sidecars**:
   macOS writes one next to every real file when a filesystem can't hold
   resource forks / extended attributes natively (exFAT, FAT, SMB) — e.g.
   after a QuickLook rotate on an exFAT camera card. They carry the video
   extension (`._A017_C015.MOV`) but are a few KB of metadata, and their
   stem (`._A017_C015`) doesn't match the real file's, so without this
   filter they sail through as lone single-file groups. `._` has exactly
   one meaning, so this one case is filtered by name rather than probed.

2. **`ffprobe` gate (both input modes).** `validate_media_files` runs one
   `ffprobe -show_format -show_streams` per file — a container header read,
   no frame decode, low-single-digit milliseconds against seconds per clip
   for extraction + VLM — in a small thread pool. A file is kept only if
   `ffprobe` can read it *and* it reports at least one `codec_type ==
   "video"` stream. Anything else is dropped with a per-file
   `output.warn` ("ffprobe could not read it" / "no video stream") and the
   run continues on what's left. This is the general net: AppleDouble
   files passed explicitly via `--input-files` (which bypass layer 1),
   zero-byte or truncated copies, and files whose extension lies about
   their contents.

Same spirit as Frame Extraction Strategy below — *attempt, not predict*:
run the real tool and check the result rather than maintaining a codec
allowlist. Known minor redundancy: a verified 2-file pair gets re-probed
in `verify_pair`; not worth threading the first probe's result through for
a personal-scale tool.

## MOV/MP4 Pairing Logic (File Pairing & Source Selection)

Decides, for each clip, which **one** file gets handed to the Frame
Extraction Strategy above as "the selected source file." This is a
selection step only — it doesn't itself decode anything.

1. **Group files by shared base filename (stem).** For each file
   encountered, check whether another file with the same stem but a
   different extension also exists — scoped entirely to the files provided
   for this run (the `--input-dir` scan or the explicit `--input-files` list; see
   Input Selection, above). `slate` never looks for a sibling outside that
   set — a file not passed in (`--input-files`) or not present under `DIR`
   (`--input-dir`) simply doesn't exist as far as this run is concerned.
2. **If only one file exists in the group** → that file is the selected
   source file. No verification needed; go straight to Frame Extraction
   Strategy.
3. **If a pair exists** (e.g. `.MOV` + `.MP4`) → verify they're the same
   recording before trusting either as a stand-in for the other:
   - Compare `duration` via `ffprobe` (±0.1s tolerance), or — if duration
     isn't reliably available — compare frame count (`nb_frames`) with a
     ±1-frame tolerance (container-reported frame counts are sometimes
     estimated/rounded by the muxer, so an exact match isn't guaranteed
     even for genuinely identical footage). This reads container metadata
     only — it does not require decoding ProRes RAW, so it's cheap even on
     the RAW file.
   - **If verified as matching** → select the **smaller file by size**
     (`os.path.getsize`, not a hardcoded extension check) as the source
     file. For this camera's footage that's the MP4 proxy in practice, but
     phrasing the rule as "smaller file" rather than "the MP4" means the
     same logic doesn't need rewriting if a future pairing has different
     extensions.
   - If ffprobe can't read stream info from one file at all (e.g. can't
     open the RAW file's container), fall back to trusting the filename
     match — log a warning, don't hard-fail — in practice the camera pairs
     these consistently.
   - **If verified as *not* matching** — ffprobe reads both files
     successfully, but duration and frame count both fall outside their
     tolerances — treat the group as **failed, not resolvable
     automatically**: write it to `rename_mappings.json` as an `"error"` group
     (same mechanism as Frame Extraction Strategy Step 3), with an `error`
     message that names the specific mismatch (e.g. "same-stem files
     `.MOV`/`.MP4` do not appear to be the same recording — durations
     differ by 4.2s" ), and move on to the next file. This is deliberately
     *not* auto-resolved (e.g. by guessing which file is "correct" or
     silently picking one) — a mismatch this specific means something is
     wrong with the pairing itself (stale proxy, mismatched rename from a
     prior batch, etc.), and that's for the user to reconcile by hand, not
     for `slate` to paper over.
4. **Both files get renamed together** regardless of which was selected as
   the source — even though only one was used for captioning, both the RAW
   and proxy must stay in sync under the same new name so they continue to
   travel together (e.g. for later grading). Does not apply to `"error"`
   groups from the mismatch case above — nothing gets renamed for those
   until the user resolves the mismatch and re-runs.

**Resolved — partial pair on rename:** if one file of a verified pair is
deleted between the dry-run and rename phases (e.g. the MP4 proxy removed
to save space), that's handled as **warning + skip** at Phase 2's
pre-flight check (see Phase 2 step 2, below) — a specific warning is
printed naming the group and the missing file, the surviving file is left
untouched, and the rest of the batch continues unaffected. Kept distinct
from "the whole clip is missing," which is skipped silently-but-reported
rather than warned about individually.

## Filename Assembly

Controls how the final `new_stem` (the value written to `rename_mappings.json` and
ultimately used for the rename, per the MOV/MP4 Pairing Logic above) is
built from the original filename stem, the generated caption, and optional
user-supplied text. This logic runs during Phase 1 (`--dry-run`) and Phase
3 (`--process-and-rename`) — anywhere a caption is generated.

**Caption position — `--prepend-generated-name` / `--append-generated-name`**
(mutually exclusive; **default: append**, matching the existing example
elsewhere in this doc):
- `--append-generated-name` (default): `<original_stem> <caption>`
- `--prepend-generated-name`: `<caption> <original_stem>`
- Passing both is a usage error — fail fast with a clear message rather
  than silently picking one.

**User-supplied wrapping — `--prefix TEXT` / `--suffix TEXT`** (independent
of each other and of caption position; **default: empty for both**). Use
case: text known ahead of time that isn't worth having the VLM infer, e.g.
a shoot's city/state/country when every clip in the batch shares one
location. These wrap the *entire* assembled name from the step above —
prefix goes at the very front, suffix at the very end, regardless of
whether the caption itself was prepended or appended:

```
<prefix> <original_stem> <caption> <suffix>     (append, default)
<prefix> <caption> <original_stem> <suffix>     (prepend)
```

**Spacing rule:** segments are joined with a single literal space, and any
segment that's empty (unset prefix/suffix) is **omitted entirely** rather
than contributing a stray double space — this is what keeps the pieces
from bumping together (`name1name2name3`) while also not leaving
leading/trailing whitespace in the filename when `--prefix`/`--suffix`
aren't used. `--prefix`/`--suffix` values are trimmed of leading/trailing
whitespace before joining, so accidental extra spaces in user input don't
produce doubled spaces in the result.

**Worked example**, extending the pairing-logic example above with
`--prefix "Boston, MA"`:
```
Boston, MA A017_C010_0806GC AMBIENCE-SEASIDE - Long Wharf - Boston, MA waves crashing on rocky shore
```

**Length limit and truncation — `max_file_name_length` (config only, no
CLI flag):** set via `config.toml` (see Configuration, below); default is
255, matching APFS's per-path-component limit. Applies to the fully
assembled `new_stem` from the steps above — i.e. after caption
prepend/append *and* prefix/suffix are applied, since prefix/suffix are
exactly what make hitting this limit more likely with a long reel name +
location + verbose caption combined. Not applied to `new_stem` +
extension — the `.MOV`/`.MP4` extensions are equal length (4 characters)
in this dataset, so scoping the limit to the shared stem doesn't produce
different results between the pair.

**Defined behavior:** if the assembled `new_stem` is longer than
`max_file_name_length`, truncate the **caption portion specifically** —
never the original stem, and never `--prefix`/`--suffix` — regardless of
whether the caption was prepended or appended. Truncating blindly off the
end of the whole string (an earlier version of this rule) is **wrong**
for `--prepend-generated-name`: with that order (`<caption> <original_stem>
<suffix>`), trimming the tail eats into the original camera filename and
the suffix instead of the caption — exactly the parts that must never be
touched. Since assembly already knows exactly where the caption sits
within `new_stem` (it built the string), it shrinks from the end of the
caption's own span until the whole assembled stem is **one character
shorter than** `max_file_name_length` — not equal to it; deliberate
headroom, not an off-by-one bug.

This composes with the caption's fixed 70-character cap (Model /
Inference, above): that cap already keeps most captions well under
budget, so this path should rarely trigger in practice. It exists as a
correctness guarantee for the rare long-original-stem-plus-prefix-plus-
suffix combination, not as the primary length control.

- **Edge case:** if truncating the caption down to nothing (0 characters,
  omitted entirely per the spacing rule) still leaves the remaining
  `prefix`/`original_stem`/`suffix` combination longer than
  `max_file_name_length`, the *non-caption* portions alone already
  exceed the limit — a pathological input (an extremely long original
  camera filename, or an unusually long `--prefix`/`--suffix`), not
  something normal use is expected to hit. `slate` should surface this
  plainly (e.g. a warning that the assembled name still exceeds
  `max_file_name_length` even with no caption) rather than silently
  truncating into the stem/prefix/suffix as a hidden fallback.

**Known caveat, not yet resolved:** `max_file_name_length` and the
truncation rule count *characters*, but APFS's actual 255 limit is
*UTF-8 bytes*. For reel names/locations/captions containing multi-byte
characters (accented letters, non-Latin scripts, emoji), a
character-count truncation could still produce a name that exceeds the
real filesystem limit. Character-counting was chosen for simplicity; byte
aware truncation is a possible future refinement if this proves to matter
in practice.

## Metadata Embedding

Beyond the filename, `--add-metadata` embeds the VLM-generated caption as
real, searchable QuickTime/XMP metadata (Title/Description/Keywords) on the
renamed footage file itself — Spotlight-searchable, visible in Photos/
QuickTime Player/DAM tools, and independent of the filename. A separate
standalone mode, `--metadata-backfill`, retrofits this metadata onto files
a past run already renamed, with no captioning prompt change needed to the
main flow. Off by default in every mode — existing scripts calling `slate`
get no new behavior or new requirements until `--add-metadata` is passed
explicitly.

### Metadata Containers

Three independent containers exist in MOV/MP4, all written together:
- **Classic `udta` atoms** (`©nam`/`©des`/`©key`, the iTunes/`ItemList`
  family) — exiftool's `ItemList` group.
- **`com.apple.quicktime.*` keys** — a newer, extensible `keys`/`ilst`
  mechanism; exiftool's `Keys` group. Other vendors (GoPro, DJI, capture
  apps like Lux Optics' Kino) write their own reverse-DNS keys into this
  same mechanism alongside Apple's — this is exactly how slate's own
  `com.slate.*` provenance keys (below) get embedded too.
- **XMP** (`dc:title`/`dc:description`/`dc:subject`) — the schema most DAM
  tools (Adobe Bridge, Lightroom, Premiere) search/filter against, and the
  only one of the three where the keyword field is a true multi-value list
  rather than a comma-joined string (see "Writing Mechanism," below).

### Caption Generation: SHORT / LONG / KEYWORDS

`--add-metadata` switches `inference.generate_caption()`'s prompt from the
plain short-caption prompt to `config.METADATA_PROMPT`, asking for three
labeled sections in one VLM call (one vision-encode pass regardless of how
many sections the decoder produces afterward — cheap relative to a second
encode):
```
SHORT: <3-6 words, for a filename>
LONG: <one to two sentences>
KEYWORDS: <6-10 comma-separated single words or short phrases>
```
`inference.MAX_CAPTION_TOKENS_WITH_METADATA` (140, a reasoned starting
estimate pending empirical tuning against real footage) replaces the
plain-caption `MAX_CAPTION_TOKENS` (25) budget for this path.
`inference.parse_caption_sections()` splits the response on the
`SHORT:`/`LONG:`/`KEYWORDS:` markers (order-independent and matched
case-insensitively, any subset may be absent — `--metadata-backfill`'s
prompt below omits `SHORT:` entirely). Case-insensitive matching matters
in practice: the quantized default model doesn't reliably keep the
prompt's uppercase labels, and a marker it emits in lowercase that the
parser doesn't recognize misses that whole section — before this was
case-insensitive, a missed `SHORT:` left `.short` `None` and `cli.py`'s
caller fell back to the *entire* raw response, leaking
`long: ... keywords: ...` text straight into filenames.
KEYWORDS is the least-constrained of the three and the most likely to
break format on a quantized model; if it's missing or doesn't parse as a
comma list, `inference._derive_keywords_from_long()` falls back to a
cheap, dependency-free derivation from LONG (tokenize, lowercase, strip
punctuation, drop a small hardcoded stopword list, dedupe) — deliberately
not real NLP (spaCy/nltk would cut against the lazy-import discipline in
"Startup Time," above), and deliberately just a safety net: the model
asked directly can name concepts it saw but never wrote as literal words
("recreation," "watercraft"), which a mechanical word-strip can never
recover. SHORT gets the same treatment on the other end: if it's missing
but LONG parsed, `cli.py`'s caller uses `inference.derive_short_from_long()`
(first few words of LONG) for the filename caption, falling further back
to `inference.derive_short_from_keywords()` (first few keywords) if LONG
is unusable too; only genuinely unstructured output (nothing parsed at
all) falls back to the raw text as-is.

A related failure mode: the model sometimes echoes the prompt's own
`<placeholder>` instruction text back instead of filling it in —
verbatim (`<3-6 words, for a filename>` → `3-6 words`), truncated to a
leading fragment, or paraphrased with digits swapped in for spelled-out
numbers (LONG's `one to two sentences` → `1-2 sentences`). Left
unfiltered this reads as real content and, worse, KEYWORDS's own
placeholder text happens to satisfy `_looks_like_keyword_list()`'s
comma-list heuristic, so an echoed KEYWORDS placeholder used to get
comma-split into garbage keyword entries. `parse_caption_sections()`
runs every section through `inference._looks_like_placeholder_echo()`
first — matched against `inference._SHORT_PLACEHOLDER` /
`_LONG_PLACEHOLDER` / `_KEYWORDS_PLACEHOLDER` (kept in sync by hand with
`config.METADATA_PROMPT`/`config.METADATA_BACKFILL_PROMPT`'s placeholder
text — no shared constant, since the prompt wraps these across lines for
readability while matching works against the whitespace-collapsed form)
as an exact match or a truncated prefix, plus `inference._COUNT_ECHO_RE`
for the digit-paraphrase case, which has no literal substring in common
with the spelled-out placeholder text — and treats a match as an absent
section, feeding the same SHORT/KEYWORDS fallback chains above.

**KEYWORDS quoting.** The model quotes its comma list two different ways
despite the prompt asking for a bare list, and each needs different
handling. Per-keyword quoting (`KEYWORDS: "train", "urban setting"`) is
stripped per-entry, after the comma split, by `inference._clean_keyword()`
(a single matching `"`/`'` pair, same idea as `normalize_caption()`'s
whole-string strip). Whole-list quoting (`KEYWORDS: "train, urban
setting"` — one pair wrapping the *entire* list) has to be stripped
*before* the comma split, by `inference._strip_whole_list_quotes()`, or
the stray quote is left stuck to the first/last keyword instead (verbatim
`\"Historic Building` / `Exterior\"` in JSON output — the bug this was
written against). The two can't share one code path: a per-keyword-quoted
list also happens to start and end with a quote character overall, purely
because its first/last *keyword* does. `_strip_whole_list_quotes()`
disambiguates by checking whether the first/last comma-separated token is
already a self-balanced quote pair (per-keyword quoting — leave it alone)
or not (whole-list quoting — strip the outer pair).

**Null-guarding the persisted fields.** `rename.py`/`review_sync.py` both
treat `long_caption is None or keywords is None` as "this file was never
captioned" and skip `--add-metadata` embedding/reconciliation for it
entirely. That's the right call when captioning genuinely never ran, but
it also fired on a file that *was* captioned whenever only one section
came back unusable (reported real-world case: SHORT and KEYWORDS parsed
as real content, only LONG was an echoed `<placeholder>` — a real caption
silently never got embedded on rename, with no error surfaced anywhere).
`cli.py`'s Phase 1 caller closes this gap once `caption` (the final,
fully-resolved short caption) is computed, backfilling whichever of
`long_caption`/`keywords` is still `None` from it — never from the raw
per-field text, so this always runs after SHORT's own fallback chain
above has already resolved: `long_caption` missing → `caption` itself
(`inference.derive_short_from_long()`'s 5-word cap already applies
upstream, from LONG, if SHORT was what was missing); `keywords` missing →
`inference.derive_keywords_from_short(caption)`, a plain regex word-split
(lowercased, deduped, capped at 10 words) — deliberately no stopword
filtering, unlike `_derive_keywords_from_long`, since SHORT is already a
terse phrase rather than prose by the time this runs. Guarded on
`caption` being non-empty first, so the genuinely-nothing-parsed case
(raw, unstructured model output that doesn't even yield a usable SHORT)
still skips cleanly instead of embedding blank metadata.

### Field Mapping

| Generation | Classic (`ItemList`) | `Keys` (quicktime.\*) | XMP | List-type? |
|---|---|---|---|---|
| **SHORT** | *(filename only — not embedded)* | | | — |
| **LONG** | `Description` | `Description` | `dc:Description` | no (single value) |
| **KEYWORDS** | `Keyword` | `Keywords` | `dc:Subject` | XMP only |
| **Title** | `Title` | `Title` | `dc:Title` | no |

**Title is always the file's final `new_stem`** — the whole assembled
filename stem, camera code included — computed fresh at embed time, right
after the physical rename, never stored as its own JSON field. The
filename is the human-edited source of truth (a reviewer routinely
hand-adds words by renaming the preview JPEG), so deriving Title live
makes drift structurally impossible.

**Provenance namespace, not from caption text** — `metadata.py` mints its
own reverse-DNS keys in the same `Keys` mechanism (idiomatic — the same
thing GoPro/DJI do for their own vendor data): `com.slate.original-filename`
(pre-rename stem/pair), `com.slate.app-version`, `com.slate.caption-model`,
`com.slate.generated-at` (the *captioning* run's timestamp — carried on
`MappingEntry.captioned_at`/`MetadataChangeEntry.captioned_at`, not
whenever the embed happens to run, since Phase 1/Phase 2 or backfill's
generate/apply can be arbitrarily far apart across the review checkpoint).

**Deliberately never written:** `com.apple.quicktime.software` (means "the
software that produced this file's *content*" — camera firmware/NLE/
capture app, not a metadata post-processor; overwriting it would
misrepresent real provenance) or any of `.make`/`.model`/`.creationdate`/
`.location.*` (genuine camera-sourced values, read-only from slate's
perspective).

### Writing Mechanism: `exiftool`

`metadata.py` shells out to `exiftool` (`subprocess`, not a Python
library, not ffmpeg — `mutagen` has no `Keys`/XMP support, ffmpeg needs a
full remux and can't write XMP) with `-overwrite_original` (no `_original`
backup copy — a backup twin per clip would roughly double the footage
directory's disk usage across a batch run).

**Tag syntax is empirically verified**, not just inferred from
documentation — against real `exiftool` (v13.55) and a synthetic ProRes
`.mov`, confirming:
- A bare `-Title=`/`-Description=` (no group prefix) resolves ambiguously
  to `ItemList`, **not** `Keys` — reaching the `com.apple.quicktime.*`
  namespace requires the explicit `-Keys:Title=` form.
- `ItemList:Keyword` (singular) and `Keys:Keywords` (plural) are **not**
  list-type tags — repeated flags overwrite rather than append, so both
  are written once as a comma-joined string, matching the KEYWORDS field's
  non-list entries in the table above.
- `XMP-dc:Subject` genuinely is list-type — repeated `-XMP-dc:Subject=`
  flags append, the one true multi-value list among the three families.
- Arbitrary custom tag names (`-com.slate.app-version=...`) are rejected
  outright ("Invalid tag name") — `exiftool` requires a user-defined-tag
  config for any name it doesn't already know. `QuickTime.pm`'s built-in
  `Keys` table shows the mechanism: a hash key that already starts with
  `"com."` (see its own built-in `com.android.*`/`com.xiaomi.*` entries)
  is written to the moov atom as that literal string with no
  `"com.apple.quicktime."` prefix added — exactly what GoPro/DJI rely on
  for their own keys. `metadata._EXIFTOOL_CONFIG` defines the seven
  `com.slate.*`/`com.slate.original-*` tags this way; confirmed by
  grepping a written file's raw bytes for the literal string
  `"com.slate.app-version"`. The config is generated once per process into
  a temp file (`metadata._exiftool_config_path()`) rather than shipped as
  a bundled package resource, to stay packaging-config-free.

**Pre-write collision check — read-before-write, preserve-then-overwrite.**
Camera-original footage typically has empty Title/Description/Keywords,
but this can't be assumed for every manufacturer/workflow (and backfill
mode specifically runs on files that already had at least one prior
processing pass). Before each write, `metadata.read_existing_metadata()`
issues one `exiftool -j` read for Title/Description/Keywords plus
`com.slate.*` presence (this same read also serves as backfill's
idempotency check — see below, no second subprocess call needed). Any
non-empty pre-existing field is copied into the matching
`com.slate.original-*` key before being overwritten, independently per
field. This bare-name read is deliberately ambiguous across
`ItemList`/`Keys`/`XMP-dc` when more than one is populated — accepted,
since slate itself always writes all three families together (so they
agree on a slate-written file) and the check only needs "is there
*something* pre-existing to preserve," not which family it came from.
Structurally safe regardless of manufacturer either way: `exiftool` only
ever touches the tags named explicitly on the command line, never `-all=`
or an equivalent blanket clear, so vendor-proprietary tracks (GoPro GPMF,
DJI atoms, a Kino/Halide-style `mebx` timed-metadata track) and genuine
camera fields stay untouched no matter what gets embedded.

**Fallback for a known exiftool bug on certain vendor-written files.**
Some recordings (confirmed on Lux Optics "Kino" captures, not on every
iPhone ProRes file — a second app on the same phone/codec was tested and
doesn't trigger it) hit a real exiftool bug parsing their top-level `meta`
atom: the combined write above fails outright with a minor error whose
text starts "Terminator found in" (`_RECOVERABLE_WRITE_ERROR_SIGNATURES`
in `metadata.py`, a small curated tuple — deliberately not "any exiftool
minor error," which would also catch unrelated warnings that have nothing
to do with this bug and don't need this fallback's cost). When one of
those signatures is seen, ownership of the three tag families splits in
two rather than retrying the same write: `_ffmpeg_write_keys_family()`
becomes the sole writer of the entire `Keys`/`mdta` family (repair + new
values + provenance, via an `ffmpeg` stream-copy remux using
fully-qualified `com.apple.quicktime.*`/`com.slate.*` `-metadata` keys),
and a second, narrower `exiftool` call — never touching `-Keys:` — handles
`ItemList`/XMP-dc afterward. An earlier design that just repaired the atom
structurally and retried the *same* combined `exiftool` write looked
correct under `exiftool`'s own reads but silently concatenated slate's new
values into the vendor's tags (visible via `ffprobe`, invisible to
`exiftool` since it resolves the name collision silently) — root cause and
full validation history are in `spec/metadata-write-corruption.md`.

That `ffmpeg` remux has a side effect: it dummy-values the sample
description/handler type of any track type its `mov` muxer doesn't
recognize — a Kino-style `mebx` timed-metadata track, for instance —
while leaving that track's actual sample data untouched.
`_repair_mislabeled_data_tracks()` detects this (comparing each track's
`stsd` fourcc before/after the remux) and repairs it by splicing the real
atoms back in from the pre-remux file via Bento4's `mp4extract`/`mp4edit`
(`brew install bento4`). `bento4` is a hard requirement whenever
`--add-metadata`/`--metadata-backfill` is used, checked up front by
`run_metadata_tool_checks()` (see "Preflight Checks," above) — not
because the repair itself can't function without it (structurally, it's
still just best-effort atom-splicing on top of a Keys/mdta write that
already succeeded), but because a file processed while it's missing can
never be repaired later: the correct atoms only exist in the pre-remux
bytes, which this same function's remux overwrites moments after they're
read. An earlier, advisory-only design skipped the repair silently in
that case, which is exactly the unrecoverable outcome the fatal check now
prevents. See "Follow-up: fixing the `mebx` mislabeling with Bento4" in
`spec/metadata-write-corruption.md` for the detection/repair mechanism in
full.

**Error handling — skip-and-warn, not abort.** By the time
`metadata.embed_metadata()` runs, the physical rename has already
happened (see "Where This Runs," below), so a single file's `exiftool`
failure (permission error, disk full) warns and skips just that file's
metadata rather than aborting the rest of the rename batch — the same
"warning + skip" precedent as the MOV/MP4 pairing edge case above. A
warned-and-skipped file is already renamed to its final name, so it's a
normal `--metadata-backfill` candidate afterward — that's the retry path,
no separate mechanism needed.

### `rename_mappings.json` Schema Additions

`MappingEntry` gains four fields, populated only under `--add-metadata`,
`None` otherwise (backward compatible with mapping files predating this
feature): `short_caption` (the SHORT text — JSON-editable alternative to
renaming the preview JPEG), `long_caption`, `keywords`, `captioned_at`.

**Reconciliation, JPEG rename vs. `short_caption` edit.**
`review_sync.reconcile_short_caption_edits()` runs after the existing
JPEG-hash sync in Phase 2, scoped to `--add-metadata`-generated entries
(`long_caption`/`keywords` populated) whose `short_caption_locked` field
is not set — a JPEG rename is the more direct, unambiguous signal and
wins. Within that scope, `short_caption` becomes the authoritative source
for the caption portion of `new_stem` (recomputed via
`filenames.assemble_stem()`), superseding a direct `new_stem` edit;
non-`--add-metadata` batches are completely unaffected, so the pre-existing
direct-`new_stem`-editing workflow keeps working unmodified for them.

`short_caption_locked` is a **persisted** field on `MappingEntry`, set
`True` by `review_sync.sync_from_review()` the moment it applies a JPEG
rename, not merely a same-invocation marker — this matters because
`sync_from_review()`'s save happens *before* the final rename
confirmation prompt, so a declined or interrupted run still persists the
synced `new_stem` to disk. A first implementation tracked "was this
entry just synced" only within the current call (a same-run `set[int]` of
object ids passed into `reconcile_short_caption_edits()`), which broke
across exactly that declined-then-rerun sequence: a later invocation
where the JPEG already matched what was stored had nothing new to sync
(correctly, a no-op), but with no persisted record that the name came
from a human JPEG rename, `reconcile_short_caption_edits()` would
confidently recompute it from the stale `short_caption` field and
silently clobber the human's choice. The fix replaced the same-run set
with this durable per-entry flag, which also simplified
`reconcile_short_caption_edits()`'s signature (no longer needs the caller
to compute and pass anything about this run's sync activity).

### CLI Flags

- **`--add-metadata`** — combinable with `--dry-run`/`--rename-only`/
  `--process-and-rename`. Must be passed again at `--rename-only` time
  even if the loaded mapping file already has `long_caption`/`keywords`
  populated — never inferred from the JSON's contents, so an existing
  automated `--rename-only` invocation never starts writing metadata just
  because a human (or later tooling) added those fields. If it's missing
  when the JSON has them, `run_phase2()` warns loudly (not a silent
  no-op) that metadata was generated but won't be written this run.
  `--rename-only` (Phase 2) still never touches `mlx_vlm` — missing
  `long_caption`/`keywords` on an "ok" entry is warn-and-skip for that
  entry's metadata specifically, never an on-the-fly VLM call.
- **`--verbose`/`-v`** — modifier, only adds output alongside
  `--add-metadata` (a silent no-op otherwise). `cli._print_metadata_tag_legend()`
  prints the Title/Description/Keywords → `ItemList`/`Keys`
  (`com.apple.quicktime.*`)/`XMP-dc` mapping once per run — it never varies,
  so it's not worth repeating per group. `cli._print_metadata_changes()`
  then prints per group in Phase 1, or per physical file in Phase 2/3
  (right before that file's "Metadata embedded" line) — short caption,
  Title (`new_stem`), Description (`long_caption`), Keywords — the actual
  values that *do* vary, otherwise visible only by opening
  `rename_mappings.json` or running `exiftool` after the fact. In
  `--process-and-rename`, the legend prints once from Phase 1's
  `run_phase1()` call; `run_phase2()` skips its own legend print whenever
  `phase3_newly_processed_ok` is set, so a combined invocation never prints
  it twice.
- **`--metadata-backfill`** — standalone mode (see below), mutually
  exclusive with `--rename-only`/`--process-and-rename`/`--add-metadata`
  (backfill never renames, and its metadata write isn't optional the way
  `--add-metadata` is) and with `--model-update-check`. Combines freely
  with `--dry-run` (selects backfill's generate vs. apply step) — not a
  simple pairwise conflict `argparse`'s `add_mutually_exclusive_group()`
  can express alone, so `cli._validate_mode_flags()` handles it as a
  manual post-parse check instead of folding it into `mode_group`.
- **`add_metadata: bool = False`** mirrors `config.toml`'s existing
  `prepend_generated_name` field exactly: dataclass default → `[defaults]`
  TOML key → CLI flag (`store_true`) → `cli._effective_settings()`
  precedence (`True` if the flag was passed, else the config value).

### Where This Runs in the Pipeline

Everything above is what `--add-metadata` turns on; **Phase 2**
(`rename.perform_renames()`) is where the embed call slots in, run per
physical file right after that file's own rename (both the `.MOV` and
`.MP4` in a pair get independent `exiftool` writes, not one call per
group) — Title needs the file's actual final name to exist on disk first.
**Phase 3** inherits this for free, since it reuses Phase 2's
rename-execution mechanics wholesale; its reconciliation step is a no-op
there (no review checkpoint, so nothing could have diverged between
`short_caption` and a hand-renamed JPEG).

### Undo Script: Title Reverts Too

Since Title always mirrors `new_stem`, undoing a rename without also
resetting Title would leave a reverted file's embedded Title pointing at
its post-rename caption text. `rename.RenameLogEntry.metadata_embedded`
tracks, per file, whether that specific file's embed actually succeeded
(not just whether `--add-metadata` was passed for the batch — the
skip-and-warn policy above means some files may end up with no metadata
even in an `--add-metadata` run). `write_undo_script()` emits an
`exiftool -overwrite_original -ItemList:Title=... -Keys:Title=...
-XMP-dc:Title=...` line immediately after each such entry's `mv` line
(ordering matters: if the `exiftool` call then fails, the file is already
correctly renamed back — a stale Title is a strictly better
partial-failure state than a wrongly-named file), and a one-time
`command -v exiftool` presence guard at the top of the script, but only
when the script actually contains at least one such line — a plain
rename-only batch's undo script is byte-identical to one generated before
this feature existed. Description/Keywords/`com.slate.*` are deliberately
**not** reset: they describe the clip's content or its processing
history, neither of which changes when a filename is undone.

### Backfill Mode: `--metadata-backfill`

Retrofits metadata onto files a past `slate` run already renamed (before
this feature existed, or simply without `--add-metadata`), with no
renaming involved. Almost none of the rename-specific machinery applies —
no `filenames.assemble_stem()`/disambiguation, no `rename.py` execution,
no `review_sync.py` JPEG-hash reconciliation (SHORT/Title isn't editable
here at all — it's just whatever the file is already named). What
carries over unmodified: `pairing.py` (still groups by shared stem) and
`extraction.py` (frame sampling doesn't care about filenames). Lives in
its own module, `backfill.py`, kept separate from `cli.py` rather than
grown into it.

**Generate step** (`--metadata-backfill --dry-run --input-dir=...`) —
`backfill.run_backfill_generate()` mirrors Phase 1's shape (scan, pair,
caption, incremental re-run keyed by `current_files` instead of
`original_files`), but uses `config.METADATA_BACKFILL_PROMPT` — the same
SHORT/LONG/KEYWORDS format with the `SHORT:` line dropped entirely, since
nothing would spend decode tokens on a caption that's discarded. `title`
is populated from the file's current name (informational only, not
authoritative), and the preview JPEG is named directly after that stem —
no tmp-name-then-rename dance like Phase 1's needed, since a group's
current filename is already guaranteed unique on disk. Writes
`review/metadata_changes.json` (`MetadataChangeEntry`: `current_files`,
`title`, `long_caption`, `keywords`, `preview_jpeg`,
`source_used_for_caption`, `captioned_at`).

**Apply step** (`--metadata-backfill --metadata-mappings=...`, no
`--dry-run`) — `backfill.run_backfill_apply()` re-checks every file still
exists, **re-derives `title` live from each file's actual current name**
(never trusts the stored field — same principle as Title everywhere else
in this design), confirms, then calls `metadata.embed_metadata()` directly
per file (no `rename.py` involvement). Skips files whose
`read_existing_metadata()` already shows `has_slate_provenance=True` (the
idempotency guard folded into that same read call), reporting them
separately in the completion summary. Archives the mapping file to
`applied_metadata_changes_<timestamp>.json` on completion, mirroring the
`applied_renames_<timestamp>.json` convention.

## Rotation Correction: `--rotate`

Standalone mode (`rotate.py`), independent of the three main phases:
`--rotate FILE [FILE ...] [--dry-run]`. Fixes a clip whose video track
carries a 90-degree-clockwise display rotation matrix — `ffprobe`'s
`stream_side_data=rotation` reporting `-90` — back to landscape playback.
Some phone camera apps (confirmed against Final Cut Camera in particular)
write this matrix on some clips; slate's own frame extraction/captioning
pipeline doesn't reliably respect it the way QuickTime/VLC do, so a
mis-rotated clip needs the container fixed before it's captioned.

**Why not just remux it with ffmpeg.** The naive fix — `ffmpeg -i in.mov -c
copy -display_rotation:v 0 out.mov` — was tried and rejected: even a pure
stream-copy remux that only touches display-rotation side data forces
ffmpeg through its generic muxer for every track, which silently
dummy-values (or retags) any track type it doesn't fully understand.
Verified concretely on a real Final Cut Camera fixture with no `mebx`
track at all: the remux changed the audio track's codec tag from `lpcm` to
`sowt`. This is the same class of bug documented in
`spec/metadata-write-corruption.md` for `--add-metadata`'s ffmpeg fallback
— not `mebx`-specific, just "ffmpeg's muxer can't be trusted to round-trip
an exotic container's tracks it doesn't need to touch."

**Why not GPAC's `MP4Box -mx` either**, despite it being the tool an
earlier AppleScript-based version of this workflow used (via
`ffprobe`+`MP4Box` shelled out from Keyboard Maestro) to apply the same
fix outside slate. Tried directly against the Final Cut Camera fixture
(which has no `mebx` track, so this comparison doesn't speak to `MP4Box`'s
behavior there) for comparison: `MP4Box -mx <trackID>=<matrix>` is
*closer* — audio came through with a matching decoded MD5 — but it's
still not byte-perfect. It silently shrank the video
track's `stsd` by 4 bytes, normalizing a non-standard-but-harmless 82-byte
`hvc1` sample-entry header down to the ISO spec's standard 78 bytes during
its own internal remux/interleave pass (confirmed via `mp4dump`:
`MP4Box`'s output prints "Unknown box type `logs` in parent `hvc1`" and
that atom does survive, but 4 bytes elsewhere in the fixed header don't).
Also not free of new dependencies: GPAC (`brew install gpac`, `mp4box` is
an alias) pulls in 14 additional Homebrew packages, versus zero for the
approach actually used.

**What's actually used: Bento4's `mp4extract`/`mp4edit --replace`** — the
exact same atom-surgery tool slate already depends on for
`--add-metadata`/`--metadata-backfill`'s `mebx`-repair fallback (see
"Writing Mechanism" above and `spec/metadata-write-corruption.md`), so
`--rotate` adds no new dependency. The fix touches exactly one atom:

1. `mp4extract "moov/trak[N]/tkhd" in.mov tkhd.bin` pulls the video
   track's `tkhd` out standalone (`N` found by scanning `mp4dump --format
   json`'s `moov.trak[*].mdia.hdlr.handler_type` for `"vide"`, not assumed
   to be `trak[0]`).
2. The 36-byte `matrix` field is patched in place, in Python, at a fixed
   byte offset computed from the box's `version` field (`48` for version
   0, `60` for version 1 — ISO/IEC 14496-12's `tkhd` layout; only version 0
   has been exercised against a real fixture so far), to the identity
   matrix (`a=1,b=0,c=0,d=1`, i.e. `65536,0,0, 0,65536,0, 0,0,1073741824`
   as the raw 16.16-fixed-point big-endian ints `tkhd` stores).
3. `mp4edit --replace "moov/trak[N]/tkhd:tkhd.bin" in.mov out.mov` splices
   it back in — Bento4 recalculates every ancestor box's size field itself,
   and (unlike the two alternatives above) never touches any atom outside
   the one path named.

**Verified empirically**, not just reasoned about, against three real
fixtures (Final Cut Camera H.265, and — since `--rotate` must also be safe
on Kino recordings, the source of the original `mebx`-corruption bug — Kino
H.265 and Kino ProRes, both carrying a real `mebx` track): decoded video
and decoded audio (`ffmpeg -f md5`, comparing against the original with
`-noautorotate` so the comparison is apples-to-apples on raw pixels) are
bit-for-bit identical before and after; the video track's own `stsd`
(including an unrecognized vendor `logs` box — Apple's "Log" color-profile
marker, present on both H.265 fixtures' `hvc1` entry regardless of source
app, tied to the Log gamma profile rather than to Final Cut Camera
specifically; absent from the ProRes fixture, whose `apcn` entry doesn't
carry HEVC config boxes at all), the `tmcd` track, and — critically — the
`mebx` track's
`hdlr`/`stsd`/`stts` and its actual raw sample payload all come through
byte-for-byte unchanged on every fixture. `rotate_file()` re-reads the
patched output's own rotation state before committing anything, as a
belt-and-suspenders check against a future regression in this logic
silently producing a file that merely *looks* successful (`mp4edit` exited
0) without actually being fixed.

**Scope: today, this only detects and corrects the exact `-90` state.**
`read_rotation_state()` classifies a clip's matrix against the four
standard QuickTime rotation matrices (identity/`-90`/`90`/`180`), but
`rotate_file()` only acts on `-90` — every other state (already correct,
`90`, `180`, or an unrecognized matrix) errors out (or, under `--dry-run`,
is reported as skipped) rather than being auto-corrected. This is
deliberate, matching how far real footage has actually exercised this: the
three fixtures above are the only real-world case seen so far.
Auto-detecting/normalizing every possible rotation state generally is a
known future improvement, not attempted here — see "Future Improvements."

**Confirmation prompt**: `run_rotate()` previews every file first — each
one gets its own dry-run-style check and status line, printed before
anything is written — then, unless `--dry-run` or `--yes`/`-y` is passed,
asks a single Y/N question before actually rotating anything (mirroring
Phase 2/3's rename confirmation). If nothing would be rotated, no prompt
is shown at all; declining leaves every file untouched. Like
`backfill.py`, `--rotate` owns this prompt itself (`from rich.prompt
import Confirm` inside `rotate.py`) rather than delegating it back to
`cli.py` — the established pattern for a standalone mode, not specific to
this feature.

**File handling**: the original is moved into an `original_unrotated/`
subfolder next to it (created on first use, one per directory processed —
not a single global folder), and the corrected file takes its place at the
exact original path/name, so nothing downstream (a shell script, a
half-finished `--dry-run` review, Finder) needs to learn a new filename.
Refuses to run (per-file error, not aborting the whole batch) if
`original_unrotated/<name>` already exists, rather than silently
overwriting a previously preserved original. Re-running `--rotate` against
an already-fixed file is a safe no-op: its matrix is identity now, which
isn't `-90`, so it's reported as skipped/errored exactly like any other
file that was never mis-rotated to begin with.

**Undo script**: `run_rotate()` writes `undo_rotations_<timestamp>.sh` to
the current directory after a successful (non-`--dry-run`) batch —
`--skip-generate-undo-script` disables it, same flag the main rename flow
uses. Unlike `rename.py`'s undo script, this one never shells out to
`ffmpeg`/Bento4 to reverse anything: since the true original was moved
into `original_unrotated/` untouched rather than discarded, undoing is
two plain `mv -n --` lines per file — move the corrected file aside to
`<name>.rotated-backup` (left on disk, not deleted, since this script
should never delete data on its own) so the destination is vacated, then
move the preserved original back into place. Each pair is preceded by an
explicit `[ -f <preserved> ]` guard, rather than letting a missing
`original_unrotated/` (deleted by hand, or already restored by an earlier
run of the same script) surface as a bare `mv: No such file or directory`
— the guard names the actual cause and fails before the *first* `mv` of
that pair runs, so a missing original can never leave the corrected file
renamed aside with nothing to restore in its place. Verified end to end
against a real fixture: running the generated script restores a
byte-for-byte identical copy of the pre-`--rotate` file, and separately,
that deleting `original_unrotated/` first makes the script exit 1 with a
clear message while leaving the corrected file completely untouched.

**Interaction with the three main phases**: `run_phase1()` (both
`--dry-run` and the captioning half of `--process-and-rename`) and
`backfill.run_backfill_generate()` both call `read_rotation_state()` on the
source file before extracting frames, and turn a detected `-90` into an
error entry telling the user to run `--rotate` first, rather than
captioning (and, worse, renaming) off a sideways-decoded frame. This check
is deliberately best-effort, not a new hard dependency on Bento4 for plain
captioning: `read_rotation_state()` returns `None` (never raises) whenever
Bento4 isn't installed, mp4dump can't parse the file, or no video track is
found, and a `None` result is treated as "can't tell, proceed as before"
— only `--rotate` itself (via `preflight.run_metadata_tool_checks()`, the
same gate `--add-metadata`/`--metadata-backfill` use) makes Bento4 a hard
requirement.

## Workflow Modes: Dry-Run → Rename, or Combined

Rationale: decouple the slow/expensive step (decode + inference) from the
destructive step (renaming real footage), with a human review checkpoint
in between. A third, combined mode is available for trusted/repeat runs
that skips the review checkpoint — see Phase 3 below.

### Phase 1: `--dry-run`

1. Determine file groups (Input Selection + Input Validation + MOV/MP4
   Pairing Logic, above). Input Validation runs first: drop `._` AppleDouble
   sidecars and anything `ffprobe` can't read as video, with a warning per
   dropped file, before pairing.
2. **Re-run behavior — skip groups already present in an existing
   `rename_mappings.json`.** If a `rename_mappings.json` already exists at the output
   location from an earlier `--dry-run`, load it *before* doing any
   extraction/captioning work, and check each newly-determined group
   against it:
   - A group counts as "already there" if its `original_files` — the
     pair, or the single file — **set-matches** (order-independent) an
     existing entry's `original_files`.
   - This check applies **regardless of that existing entry's `status`**
     — an old `"error"` entry still counts as already processed, and is
     *not* automatically retried on the next run. If the underlying
     problem (e.g. a missing `ffmpeg`) has since been fixed, force a
     retry by deleting that entry from `rename_mappings.json` before re-running
     — re-running `--dry-run` does not diff error causes, just file sets.
   - For every matched group: **skip extraction/captioning entirely** (no
     `ffmpeg`/`qlmanage` call, no VLM inference), print a line noting the
     skip (e.g. `A017_C010_0806GC.MOV / A017_C010_0806GC.MP4: skipping,
     already in rename_mappings.json`), and carry that entry into the
     output **unchanged** — its existing
     `new_stem`/`preview_jpeg`/`error` are preserved verbatim, not
     regenerated. This is what makes re-running `--dry-run` safe for
     hand-edited mapping files: since the skip check only looks at
     `original_files`, a caption a user has already hand-corrected (see
     step 8, below) survives a re-run untouched rather than being
     silently overwritten.
   - Any group with no match (new footage added since the last run, or no
     `rename_mappings.json` existed yet) proceeds to extraction/captioning as
     normal.
   - This resolves re-running `--dry-run` on the same folder as neither a
     hard overwrite-from-scratch nor a hard error: the output is the
     **union** of carried-over (skipped) groups and newly-processed ones.
3. Run extraction → captioning (Frame Extraction Strategy, above) for
   every group that wasn't skipped in step 2.
4. **Disambiguation pass — run once, after every `"ok"` group for this
   invocation has a computed `new_stem`** (the full set: carried-over
   groups from step 2 plus newly-processed ones from step 3, not just the
   latter). This camera's filenames are already unique on import
   (numeric/datecode-based — `IMG001`, `IMG002`, ...), so a collision here
   means two *different* clips' assembled names happened to land on the
   same output, not that the source names collided.
   - **Only triggers on a true output collision** — compares the
     **complete final file name** (`new_stem` + original extension, e.g.
     `....MOV`) across every file about to be written by every `"ok"`
     group, not `new_stem` alone. For this camera's pairs (which always
     share the same two extensions) that's equivalent to comparing
     `new_stem` directly, but scoping the check to the full file name
     keeps it correct if a mixed batch of single files with different
     extensions is ever in play.
   - Groups are processed in a **stable, deterministic order** (e.g.
     sorted by original filename) so re-running the same batch always
     assigns the same suffixes: the first group to claim a given final
     name keeps it unsuffixed; every later group that collides with it
     gets `_2`, `_3`, ... appended, in the order encountered.
   - The suffix is appended directly to `new_stem`. Both files of a pair
     get the identical, now-disambiguated stem (so they still travel
     together under Pairing Logic step 4) — e.g.
     `... waves crashing on rocky shore_2.MOV`.
   - **Interaction with `max_file_name_length`:** per-group truncation
     (Filename Assembly, above) already happened before this pass runs.
     If truncation itself is what caused two originally-different long
     names to collide (both clipped to the same value), this pass still
     catches and disambiguates them — a useful side effect, not just a
     guard against genuine duplicate captions. If appending a suffix
     pushes a name back over `max_file_name_length`, re-truncate the
     **base** portion (never the suffix) so the disambiguating suffix is
     always preserved — uniqueness takes priority over hitting the exact
     truncation length.
5. Do **not** rename source files.
6. Write the captioned JPEG to a review folder, using the **proposed new
   filename** — so captions can be visually sanity-checked against the frame.
   **Implementation note:** the extracted frame is held under a per-group
   tmp name (unique by construction — one per source stem) until *every*
   entry in the batch has run through Disambiguation (step 4) and gotten
   its final `new_stem`, then renamed into place. Two clips processed in
   the same run can coincidentally assemble to the identical name before
   disambiguation separates them (e.g. stem `"a"` + caption `"b c"` and
   stem `"a b"` + caption `"c"` both assemble to `"a b c"`) — writing
   straight to `<new_stem>.jpg` as each entry is processed would let the
   second one silently overwrite the first's preview file on disk.
7. Write a mapping file, `review/rename_mappings.json` — living inside
   `review/` itself, alongside the preview JPEGs it describes, not as a
   sibling of that folder (JSON preferred over YAML — no extra dependency,
   easily diffable/greppable). Top level is an object, not a bare list, so
   the mapping file's own format version can be stamped alongside the
   groups it contains (see "Mapping File Version Check," below):

```json
{
  "app_version": "0.2.2",
  "groups": [
    {
      "status": "ok",
      "original_files": [
        "A017_C010_0806GC AMBIENCE-SEASIDE - Long Wharf - Boston, MA.MOV",
        "A017_C010_0806GC AMBIENCE-SEASIDE - Long Wharf - Boston, MA.MP4"
      ],
      "new_stem": "A017_C010_0806GC AMBIENCE-SEASIDE - Long Wharf - Boston, MA waves crashing on rocky shore",
      "preview_jpeg": "A017_C010_0806GC ... waves crashing on rocky shore.jpg",
      "preview_jpeg_sha256": "b2c1...e4f0",
      "source_used_for_caption": "...MP4"
    },
    {
      "status": "error",
      "original_files": [
        "A017_C020_0806XX.MOV"
      ],
      "error": "ffmpeg and qlmanage both failed to decode a frame"
    }
  ]
}
```

Every group has a `status` of `"ok"` or `"error"`. An `"error"` group has
no `new_stem` or `preview_jpeg` (nothing was generated) and carries an
`error` string instead, so it's visible in the mapping file rather than
silently dropped. Two distinct things produce an `"error"` group:
- Frame Extraction Strategy Step 3 — neither `ffmpeg` nor `qlmanage` could
  produce a frame for the selected source file.
- File Pairing & Source Selection Logic's verified-mismatch case — a
  same-stem `.MOV`/`.MP4` pair exists, but duration and frame count both
  disagree beyond tolerance, so `slate` can't tell which file (if either)
  is trustworthy. Left for the user to reconcile by hand rather than
  guessed at automatically.

8. **The mapping file is meant to be hand-edited** between phases — this is
   the actual point of the two-phase design, so bad captions can be corrected
   before anything is renamed. Document this explicitly as the intended
   workflow. (Step 2, above, is what makes this safe across a re-run: hand
   edits to an entry survive as long as `original_files` for that group is
   unchanged.)
   - **Reviewing by renaming the preview JPEG is the other supported path**,
     and the more intuitive one for a human: since step 6 already names the
     JPEG after the proposed `new_stem`, correcting a caption can mean
     renaming `review/waves crashing on rocky shore.jpg` to `review/sunset
     over the harbor.jpg` in Finder (or any file manager/batch-rename tool)
     instead of hand-editing JSON text. `preview_jpeg_sha256` (the frame's
     SHA-256, computed once right after step 6 writes the file) is what
     makes this reconcilable despite happening out of band of the script —
     a plain rename never touches file bytes, so the hash is a durable link
     back to the JSON entry regardless of what the file is named when
     `--rename-only` next runs (Phase 2 step 0, below). The two review
     paths compose: an entry a human never touched (JSON or JPEG) carries
     both forward unchanged; if only the JPEG was renamed, the JPEG's name
     wins as the source of truth for `new_stem`; if only the JSON's
     `new_stem` was hand-edited, the JPEG's hash still matches its
     (unrenamed) file, so there's nothing to reconcile and the hand-edit
     stands.
9. **Print a run-level summary** to the console once `rename_mappings.json` has
   been written, so re-running `--dry-run` on a folder gives an
   at-a-glance answer to "what did this run actually do?" without having
   to scroll back through individual `SKIP` lines or open the JSON:
   ```
   Summary:
     14 groups total
     9 newly processed
     4 skipped (already in rename_mappings.json)
     2 disambiguated (suffix appended to avoid a name collision)
     1 error (0 new, 1 carried over from a previous run)
   ```
   - **Newly processed** — groups that went through extraction/captioning
     this run (step 3, above).
   - **Skipped** — groups carried over unchanged from step 2, above.
   - **Disambiguated** — groups whose `new_stem` got a `_2`/`_3`/... suffix
     from the Disambiguation pass (step 4, above); called out separately
     since it's the one case where the written `new_stem` differs from
     what Filename Assembly alone would have produced.
   - **Errors** — split into newly-erred-this-run vs. carried over from an
     earlier run (same distinction as the `SKIP` case), since a fresh
     error is more likely to need immediate attention than one already
     seen and left unresolved.
   - **Scope note:** this is a count-level summary only — it does not
     attempt to show *what specifically changed* for any individual group
     (e.g. old caption text vs. new, for a group that was manually deleted
     from `rename_mappings.json` and reprocessed). That finer-grained diff was
     considered and deliberately left out of scope: between this summary
     and the `SKIP` lines already printed per group, the common case
     (adding new footage to a folder) is fully covered without it.

### Mapping File Version Check

Applies every time a mapping file is loaded — Phase 1 step 2's carried-over
lookup and Phase 2 step 0's `--rename-mappings` load both go through it,
before anything else happens.

`review/rename_mappings.json`'s `app_version` field (step 7, above) is
stamped from the currently-*running* `slate`'s own version
(`importlib.metadata.version("slate")`, which reads what the installed
package's build backend recorded from `pyproject.toml` — not a value the
caller supplies) every time the file is written, in both Phase 1 and
Phase 2. On load, that stamped version is compared against the running
version:

- **Different major version** (the first `X` in `X.Y.Z`) — refuse to
  proceed. The mapping file's *format* is what's actually at risk across a
  major bump, not just its data, so blindly trusting it could misinterpret
  fields that changed meaning or silently drop ones that were removed.
  Fail loudly with a colorized (`output.fatal`, red) message naming both
  versions and suggesting a fresh `--dry-run`, then exit non-zero —
  matching the existing preflight-check failure pattern
  (`_run_preflight_or_exit`), not a soft warning that's easy to miss.
- **Same major version** (minor/patch may differ freely) — proceed
  normally; no message.
- **No `app_version` at all** — a file that predates this field, or one
  hand-created without it — treated as compatible, not as an
  automatic mismatch. There's no version to compare against, and
  retroactively failing every already-existing mapping file the moment
  this check shipped would be worse than the problem it's meant to catch.
  (`load_mappings` itself also still reads the older bare-list file format
  — `[{...}, {...}]` instead of `{"app_version": ..., "groups": [...]}` —
  for the same reason.)

This is deliberately coarse (major version only, not minor/patch) since
`slate`'s own versioning already reserves major bumps for breaking changes
(see the release process in `CLAUDE.md`) — a minor/patch difference is
expected to keep reading old mapping files fine.

### Phase 2: `--rename-only --rename-mappings=review/rename_mappings.json`

0. **Sync `new_stem` from any renamed preview JPEGs first** (`review_sync.
   sync_from_review`, Phase 1 step 8's other review path) — before anything
   else in this phase runs:
   - Hash every `.jpg` in `review/` and match it against each `"ok"`
     entry's recorded `preview_jpeg_sha256`. A match whose current filename
     differs from the entry's `new_stem` means a human renamed it — update
     `new_stem`/`preview_jpeg` from the on-disk name. Entries whose JPEG
     hash isn't found in `review/` at all are left untouched but excluded
     from this run's rename plan and reported (e.g. `WARNING: skipping
     rename for "...": preview JPEG no longer found in review/ (deleted?)`)
     — deleting a preview JPEG is how a human says "don't rename this one,"
     without needing to hand-edit the JSON.
   - Entries with no recorded `preview_jpeg_sha256` (mapping files written
     before this field existed) are skipped by sync entirely — same
     behavior as today, hand-editing the JSON is still fully supported.
   - If two entries' preview JPEGs are byte-identical (rare — e.g. two
     genuinely identical frames), a hash match is ambiguous: warn and leave
     both untouched rather than guess which one a renamed file belongs to.
   - If the sync step changed anything, `rename_mappings.json` is
     rewritten immediately (before the rest of Phase 2 runs) so the audit
     trail written at the end of this phase reflects what was actually
     applied, not the pre-sync state.
   - Two humans-renamed JPEGs landing on the same target name doesn't need
     special handling here — it's caught by the ordinary destination
     collision check in step 2 below, same as any other collision.
1. Skip extraction/captioning entirely — load the JSON directly.
2. **Pre-flight check before renaming anything:**
   - Skip `"error"` groups entirely — there's no `new_stem` to rename to.
     Report their count (e.g. "3 groups skipped due to earlier extraction
     errors") so they stay visible without blocking the rest of the batch.
   - Confirm every file in every remaining (`"ok"`) group still exists on
     disk (may have moved or been deleted since dry-run). Two distinct
     outcomes, handled differently:
     - **Whole group missing** (every file in the group is gone) — skip
       the group, report it (e.g. "1 group skipped: no files found on
       disk for ..."), and continue with the rest of the batch.
     - **Partial pair missing** — a verified pair from dry-run (e.g.
       `.MOV` + `.MP4`) where exactly one file still exists and the other
       has been deleted since (commonly the MP4 proxy, removed to save
       space) — **warning + skip, not a hard stop.** Print a specific
       warning naming the group and the missing file, e.g.:
       ```
       WARNING: skipping rename for "A017_C010_0806GC ...": paired file
       A017_C010_0806GC ....MP4 no longer exists on disk (deleted since
       dry-run?) — resolve manually and re-run.
       ```
       Leave the surviving file untouched (do **not** rename it alone) —
       a pair's `original_files` must never silently split into "one
       renamed, one not." Continue processing the rest of the batch;
       this must not halt on its own.
   - Check for new-name collisions.
   - Report all problems up front, rather than failing partway through.
3. Prompt for confirmation before executing (e.g. "42 rename operations, 3
   files missing since dry-run — continue? [y/N]"), with a `--yes`/`-y` flag
   to skip the prompt for scripted use.
4. **Log renames incrementally as they happen** (not just at the end) so a
   mid-batch crash (disk full, permissions, locked file) leaves a clear
   record of what already succeeded.
5. On completion, write an audit trail — rename `rename_mappings.json` in
   place, to `applied_renames_<timestamp>.json` within the same `review/`
   directory it already lived in (alongside the preview JPEGs, since both
   are per-run artifacts of the same batch) — so a batch can be reversed
   later if needed.

### Phase 3: `--process-and-rename`

Runs Phase 1's extraction/captioning and Phase 2's renaming in a single
invocation, skipping the pause for hand-editing `rename_mappings.json`.

**Tradeoff, stated explicitly:** this bypasses the human caption-review
checkpoint that is the stated rationale for the two-phase split. It's
intended for batches where the prompt/model quality has already been
validated (e.g. via `--dry-run` on a sample of the footage set), not as
the default way to run the tool. Not recommended for a camera dump you
haven't captioned with this model/prompt before.

To keep the risk bounded, Phase 3 must **not** skip the safety mechanics
from Phase 2 — only the manual review pause:
1. Run extraction → captioning as in Phase 1, writing `rename_mappings.json` and
   the preview JPEGs to the review folder (unchanged, for audit purposes
   even though nothing pauses on them).
2. Immediately run Phase 2's pre-flight checks (missing files, name
   collisions) and incremental rename logging / audit trail — all
   unchanged from Phase 2. **The confirmation prompt itself is stronger
   than Phase 2's**, to reflect that Phase 3 has no review checkpoint at
   all (see "Stronger confirmation prompt," below).
3. The only thing removed relative to running Phase 1 then Phase 2
   back-to-back is the opportunity to edit `rename_mappings.json` between them.

**Stronger confirmation prompt.** Phase 2's plain "N rename operations —
continue? [y/N]" is enough there because a human has already reviewed
captions against the preview JPEGs from a prior `--dry-run` before Phase 2
ever runs. Phase 3 skips that review entirely, so its prompt echoes a
**sample of the actual captions just generated** — not just a count —
before asking to continue:

```
Phase 3 (--process-and-rename): no review checkpoint — captions below
have not been manually reviewed.

42 rename operations pending (39 newly captioned, 3 carried over from a
previous run).

Sample of newly generated captions:
  A017_C010_0806GC ...  ->  ... waves crashing on rocky shore
  A017_C011_0806GD ...  ->  ... seagulls flying over pier pilings
  A017_C012_0806GE ...  ->  ... sunset light on the water

Continue with 42 renames? [y/N]
```

- **Sample source and size:** up to 3 groups, drawn only from the
  **newly-processed** set (this run-level breakdown is the same one
  computed for Phase 1's run-level summary, above) — never from
  skipped/carried-over groups, since those were already captioned (and
  presumably reviewed) in an earlier run. Selected deterministically (the
  first 3 in sorted order, matching the ordering already used for the
  Disambiguation pass), not randomly, so the same batch always shows the
  same sample.
- **Still skippable the same way as Phase 2** — `--yes`/`-y` skips this
  prompt too. No separate flag: the risk difference is handled by making
  the prompt itself show more before asking, not by making it harder to
  bypass. If the whole batch has 3 or fewer newly-processed groups, the
  sample is just all of them (not padded or omitted).

### Undo Script: on by default, `--skip-generate-undo-script` to disable

Applies to both Phase 2 and Phase 3 — anywhere a rename batch is actually
executed. Complements the `applied_renames_<timestamp>.json` audit trail
with a directly-runnable reversal: a plain shell script requires no
re-parsing of JSON and no reimplementation of rename logic to undo a
batch, which matters if the JSON structure ever changes or `slate` itself
is unavailable.

1. **Generated by default** after every successful rename batch in Phase 2
   or Phase 3 — no flag needed. Pass `--skip-generate-undo-script` to
   suppress it (e.g. for scripted/CI-like runs that manage their own
   reversal strategy). Defaulting to on matches the audit trail's stated
   purpose ("so a batch can be reversed later if needed") — a safety net
   only works if it doesn't depend on being remembered.
2. Written as `undo_renames_<timestamp>.sh` at the top level — one
   directory above `review/` (where `rename_mappings.json` and its
   corresponding `applied_renames_<timestamp>.json` live) — kept easy to
   find and run directly (`./undo_renames_<timestamp>.sh`) rather than
   buried with preview JPEGs. The shared timestamp is what correlates the
   two files, not directory placement.
3. **Only include renames that actually succeeded**, per the incremental
   rename log from step 4 of Phase 2 — a batch that crashes partway
   through should produce an undo script that correctly reverses only
   what was actually applied, not the full planned batch.
4. Content is intentionally simple — one `mv` per file, reversed:
   ```bash
   #!/usr/bin/env bash
   set -euo pipefail
   mv -n -- "new_name.MOV" "old_name.MOV"
   mv -n -- "new_name.MP4" "old_name.MP4"
   ```
   - **Quote every path** (e.g. via Python's `shlex.quote`) — filenames in
     this dataset routinely contain spaces and commas (see the
     `rename_mappings.json` example above), so naive unquoted `mv` lines would
     break or, worse, misparse as extra arguments.
   - Use `mv -n` (no-clobber) rather than plain `mv`: if a file matching
     the old name already exists at undo time (e.g. the user manually
     recreated it), fail that line loudly rather than silently
     overwriting it.
   - Write the file with executable permissions (`chmod +x`) so it's
     immediately runnable.
5. Undo operates per-file, not per-group — each original file (both the
   `.MOV` and `.MP4` of a pair) gets its own `mv` line, since that's the
   level renames are actually logged at in step 4 of Phase 2.

## Known Design Gaps to Resolve Before Building

These were identified as open questions, not yet decided:

1. ~~**Re-running `--dry-run` on the same folder**~~ — resolved via the
   re-run/skip behavior in Phase 1 step 2, above: groups whose
   `original_files` already appear in an existing `rename_mappings.json` are
   skipped and carried over unchanged (printed as `SKIP`), regardless of
   prior `status`; only new, previously-unseen groups get (re-)processed.
   Net effect is neither overwrite-from-scratch nor a hard error, but an
   incremental append.
2. ~~**Caption collisions**~~ — resolved via the Disambiguation pass in
   Phase 1 step 4, above: a batch-end pass over every `"ok"` group's
   complete final file name, appending `_2`/`_3`/... in deterministic
   (sorted) order to any group after the first that collides. Only
   triggers on a genuine output collision, since this camera's source
   filenames are already unique on import.
3. ~~**Partial pair on rename**~~ — resolved as warning + skip in Phase 2
   step 2, above: a specific warning naming the group and the missing
   file is printed, the surviving file is left un-renamed, and the rest
   of the batch continues. Distinct from a whole group being missing
   (skipped with a simpler batch-level report, not an individual warning).
4. ~~**Filename length limits**~~ — resolved via `max_file_name_length` in
   Filename Assembly, above (default 255, truncates to one character under
   the limit). Narrower open question remains: that config value counts
   characters, not the UTF-8 bytes APFS actually limits to — see the
   "Known caveat" note in that section.
5. ~~**Dry-run diffing**~~ — resolved via the run-level summary printed at
   the end of Phase 1, step 9, above (counts of newly-processed / skipped
   / disambiguated / errors-new-vs-carried-over). Deliberately scoped to
   counts only — a finer-grained per-group before/after diff (e.g. old
   caption text vs. new, for a manually force-reprocessed group) was
   considered and left out as unneeded beyond what the summary and the
   existing per-group `SKIP` lines already cover.
6. ~~**`--process-and-rename` confirmation**~~ — resolved via the
   "Stronger confirmation prompt" in Phase 3, above: the prompt echoes a
   deterministic sample of up to 3 newly-generated captions (never from
   skipped/carried-over groups) alongside the operation count, before
   asking to continue. Still skippable with `--yes`/`-y`, same flag and
   semantics as Phase 2 — the extra safety comes from showing more, not
   from making it harder to bypass.

## Future Improvements

Not yet built; identified after the phases above were implemented and
shipping.

1. **Content-hash-based idempotency across separate batches.** Today,
   idempotent re-running of `--dry-run` (design gap 1, above) only holds
   *within* a single not-yet-applied `rename_mappings.json`: Phase 2
   archives that file to `review/applied_renames_<timestamp>.json` on
   success (`rename.py`'s `write_audit_trail`), and nothing ever reads
   those archives back. `discover_input_dir` also has no filter for
   "generic camera name" -- it lists every `.mov`/`.mp4` in the directory
   by extension alone. So if `--input-dir` is pointed at the same folder
   across two separate `--dry-run`+`--rename-only` cycles run at different
   times, and files renamed by the first cycle are still sitting in that
   directory, slate has no record they were already captioned and will
   caption and rename them again, stacking a second caption onto the
   already-renamed name.

   The `preview_jpeg_sha256` hashing that exists today (`review_sync.py`)
   doesn't help here: it hashes the *extracted preview JPEG*, not the
   source video file, and is only ever checked against entries from the
   *current* run's `rename_mappings.json` -- reconciling a human's JPEG
   rename in `review/` before Phase 2 applies. It's archived away (and
   never read again) along with the rest of that file's contents once
   Phase 2 succeeds.

   A real fix would hash the source video files themselves (or a fast
   proxy -- size + mtime, or a partial hash of the first N bytes, to avoid
   reading full ProRes RAW files start-to-finish) and check that against a
   record persisted across runs -- e.g. scanning `review/
   applied_renames_*.json` archives, or maintaining a running index --
   before deciding whether to (re)caption a file. Not built; today's
   workaround is scoping `--input-dir`/`--input-files` to only the new
   files per run, or moving already-processed footage out of the watched
   directory between runs.

2. **Generalized ProRes/H.265 support from Final Cut Camera.** Apple's
   Final Cut Camera iOS app can deliver footage in either ProRes or H.265
   (HEVC), and neither has specifically been exercised against the
   extraction fallback ladder (`extraction.py`) or `pairing.py`'s
   `ffprobe` duration/frame-count checks in Final Cut Camera's own output
   -- today's ladder was built and tested against other apps' ProRes/
   ProRes RAW and standard H.264 output. Needs additional real-footage
   testing to confirm `ffmpeg` frame extraction and `build_montage()`
   behave correctly against both of Final Cut Camera's codec options
   (color space, container quirks, any HDR metadata it attaches), and
   likely tweaks to the ladder or pairing checks if either exposes those
   differently than the codecs already covered. Once working, the goal is
   to generalize the fix rather than special-case it to Final Cut Camera:
   fold it into the same extraction/pairing flow already shared across
   camera apps, porting the behavior over if Final Cut Camera turns out to
   need its own branch today.

3. **Auto-detecting/normalizing every rotation state, not just `-90`.**
   `--rotate` (see "Rotation Correction" above) landed, but deliberately
   scoped to the one state real footage has actually exercised so far
   (`ffprobe` rotation `-90`, i.e. 90-degree-clockwise). A file already at
   `90`/`180`, or carrying a non-standard/unrecognized matrix, is left
   alone today rather than normalized to `0`. Broadening that is future
   work, not yet needed by any real fixture on hand.

4. **Finder tags/metadata from existing embedded metadata
   (`--write-finder-metadata`).** Not built. Copy selected values that
   already exist inside a clip's container (QuickTime `Keys`/`ItemList`
   atoms or XMP -- anything `exiftool`/`ffprobe` can read) out to
   Finder-visible metadata, so they're searchable and sortable in Finder
   without opening the file. This is a read-from-file, write-to-Finder
   feature: it never writes into the container, so it doesn't conflict
   with "Deliberately never written" in "Metadata Embedding" above (that
   rule is about slate overwriting camera-sourced values *inside* the
   file; here `com.apple.quicktime.software` is only read).

   **Flag:** `--write-finder-metadata`, off by default, gating the whole
   feature -- same wiring as `--add-metadata` (config key
   `write_finder_metadata`, CLI flag > config > default `False`).
   Combinable with the three rename phases (applied per file right after
   its own rename, same slot as `--add-metadata`) and, most likely, with
   `--metadata-backfill` for already-renamed footage.

   **Mechanism:** the `osxmetadata` package (`OSXMetaData(path).tags`,
   `Tag(name, color)`), which handles the `com.apple.metadata:
   _kMDItemUserTags` binary-plist encoding and the `"name\n<colorIndex>"`
   suffix. Must be merged, not overwritten: read the file's existing tags,
   append, dedupe case-insensitively, so tags a human added by hand
   survive. Tradeoffs weighed and accepted for this prototype:
   `osxmetadata` pulls in PyObjC, which is slow to import, so it has to be
   imported lazily (same pattern as `mlx_vlm` in `inference.py` -- see
   "Startup Time"); a plain `xattr` + `plistlib` write would be lighter
   (no PyObjC) and is the fallback if the dependency weight or Python-
   version support becomes a problem. Because tags live in an xattr, they
   are *not* carried over by an `ffmpeg` remux (the `metadata.py`
   fallback) or by copies to non-APFS volumes -- so the tag write must run
   *after* any exiftool/remux step on that file, and a plain `os.rename`
   (Phase 2) preserves them. Tag names must not contain a newline (the
   color separator).

   **Config:** a new `[finder_metadata]` table in `config.toml`, mapping
   which source metadata fields get written and where in Finder they go.
   Config-only, no per-field CLI flag. For the first prototype exactly one
   source is supported -- the app that recorded the video:

   ```toml
   [finder_metadata]
   # Each entry: a source field read from the file's embedded metadata,
   # and the Finder destination it's written to. For now "tag" is the
   # only supported destination.
   [[finder_metadata.field]]
   source = "com.apple.quicktime.software"  # recording app, e.g. "Kino"
   destination = "tag"
   ```

   Adding another field later is a new `[[finder_metadata.field]]` entry,
   not a code change, as long as it is readable by `exiftool` and its
   destination is supported.

   **Prototype scope:** read `com.apple.quicktime.software` (falling back
   to the classic `©swr` atom, or an XMP equivalent, when `Keys` doesn't
   carry it), and append its value as one Finder tag on the file. A file
   with no such value gets no tag and no error -- reported in the status
   output as skipped, not failed.

   **Natural follow-ons, deliberately not part of the prototype**
   (candidates for further `field` entries or destinations):
   - Other tag sources: camera make/model (`com.apple.quicktime.make`/
     `.model`), codec, resolution class (`4K`), frame rate, year.
   - `destination = "comment"`: the caption/long description into Finder's
     Comments field (`kMDItemFinderComment`), the only free-text field
     Finder surfaces.
   - Restoring file Date Created/Modified from the embedded
     `com.apple.quicktime.creationdate`/`creation_time`, which footage
     routinely loses when copied between drives. Changing birthtime needs
     `SetFile -d` or a `setattrlist` call (`os.utime` only sets mtime/
     atime), and it alters real file timestamps, so it deserves its own
     opt-in rather than riding along with tags.
   - `kMDItemWhereFroms` (technically for download URLs, so a semantic
     stretch) and the FinderInfo color label (fiddly binary blob, largely
     superseded by colored tags): considered, probably skip.

   **Matching against already-known Finder tags (undefined, to be spec'd
   later).** The merge described above only dedupes (case-insensitively)
   against the tags already on *that file*. It does not consult the
   system-wide set of tags the user already has, so a clip with no tags
   would get a brand-new `NIKON ZR` tag even if `Nikon ZR` is already in
   use elsewhere, and nothing here defines handling for spacing
   differences (`NikonZR`, doubled/trailing spaces) at all. **The user's
   tag dedupe/normalization preferences are currently undefined** and
   will be spec'd out in a later pass; the sketch below is a starting
   point, not a decision.

   - *Source of known tags (unverified):* Finder's own tag list (believed
     to be a `FinderTagDict` key in `com.apple.finder.plist`, possibly
     synced under `~/Library/SyncedPreferences/` -- undocumented, may
     change between macOS versions), and/or Spotlight (`mdfind` on
     `kMDItemUserTags`, which only finds tags currently on files, not
     tags that exist in Finder with no files).
   - *Normalization for comparison only:* casefold, strip, collapse
     internal whitespace, and possibly ignore spaces entirely. Compare on
     that key; never alter the original value.
   - *Prefer the existing spelling:* on a normalized match, write the
     known tag's exact spelling; with several matches, pick
     deterministically (e.g. most-used).
   - *Fail safe:* if the known-tag list can't be read, write the new tag
     as-is and report it rather than failing.
   - *Possible config:* a switch such as `match_existing_tags = true`
     under `[finder_metadata]`; name and default undecided.
   - *To test first:* how Finder treats two differently-cased strings in
     the xattr (case-insensitive in some contexts, not others -- not yet
     confirmed), which determines how strict matching has to be.

   **User-maintained canonical names (`canonical_names`).** The known-tag
   matching above can only reuse a spelling that already exists somewhere
   on the system; it can't decide what the *first* `Nikon ZR` tag should
   look like, so the first one would be created with whatever spelling the
   camera/app embedded (`NIKON ZR`). A user-maintained list in the config
   file fixes that by acting as the source of preferred capitalization and
   spacing, independent of Finder internals:

   ```toml
   [finder_metadata.canonical_names]
   manufacturers = ["Nikon", "Apple", "Sony", "Blackmagic Design"]
   models = ["Nikon ZR", "iPhone 17 Pro", "FX3"]
   ```

   Lookup order for a value about to be written as a tag:
   1. Normalize it for comparison only (casefold, strip, collapse
      whitespace; whether to also ignore spaces entirely, so `NikonZR`
      matches `Nikon ZR`, is open -- see below).
   2. If it matches a canonical entry, write the canonical spelling.
   3. Otherwise fall back to the already-known-Finder-tag matching above.
   4. If that also finds nothing (or the tag list can't be read), write
      the raw value, as in the prototype.

   Notes:
   - Matching never alters the source file's embedded value, only the
     string written as the Finder tag.
   - A value that matches nothing falls through safely, so a missing entry
     degrades to the un-normalized behavior rather than failing. Logging
     "unrecognized value" in the status output would make gaps in the list
     visible; not decided.
   - The list is hand-maintained: each new camera or app needs an entry to
     benefit. That cost is accepted in exchange for not depending on
     undocumented Finder internals.
   - Applies naturally to the make/model follow-ons above, and the
     prototype's app name (`Kino`, `Moment Pro`) would benefit from the
     same list. Whether it should be one combined list rather than
     separate `manufacturers`/`models` lists, and what the table should
     be called, is not settled -- the `manufacturers`/`models` split
     above is illustrative only.

   **Decision: embedded values are not altered.** `canonical_names` (and
   everything else in this feature) normalizes only the string written as
   the Finder tag; slate does not rewrite the corresponding value inside
   the file (e.g. `NIKON ZR` stays `NIKON ZR` in `Keys`/`ItemList`/XMP).
   Rewriting embedded make/model/software values was considered and
   deliberately left out of scope for now. Reasons: it would break the
   "Deliberately never written" rule in "Metadata Embedding" (those are
   genuine camera-sourced values) and silently change provenance data;
   Bento4's `mp4edit --replace` could do it in principle, but unlike
   `--rotate`'s fixed-size `tkhd` patch it means hand-building `ilst`/
   `data` atom payloads kept consistent with the `keys` atom, with
   possible `stco`/`co64` chunk-offset shifts if `moov` precedes `mdat`
   and the size changes (unverified whether `mp4edit` corrects them) and
   duplicate containers to keep in sync (see `spec/
   metadata-write-corruption.md`); `exiftool` is the more natural tool
   for such edits if this is ever revisited. If it is revisited, it
   should be a separate opt-in, preserving the original value in a
   `com.slate.original-*` key as `metadata.py` already does for
   collisions.

   **Still unresolved after `canonical_names`:**
   - *Precedence between the two spelling sources.* If the config says
     `Nikon ZR` but an existing Finder tag is spelled `NIKON ZR`, which
     wins? Leaning toward the config (explicit, no dependence on
     undocumented Finder internals), but that can create a second tag next
     to the old one; a mode where the Finder tag list overrides is
     possible. Not decided.
   - Whether and how to read Finder's own known-tag list at all (the
     `FinderTagDict`/Spotlight options above are unverified).
   - How aggressive normalization should be (ignore internal spaces?
     punctuation?), and the tiebreak when several known tags match one
     normalized value.
   - The config switch's name, default, and whether `canonical_names`
     matching is always on once the table exists or gated separately.
   - How Finder treats differently-cased strings in the xattr (to be
     tested, as above).
   - The user's overall tag dedupe/normalization preferences remain
     undefined, as stated at the top of this section; `canonical_names`
     feeds into that pass rather than replacing it.

   **Open questions to check before building:** whether Spotlight's
   importer already surfaces `--add-metadata`'s Title/Description/Keywords
   in Get Info on its own (if so, duplicating them into xattrs adds
   little); how many tags per clip before the Finder sidebar becomes noise
   (argues for an explicit, short field list, as in the config above); and
   whether `osxmetadata` supports the project's Python floor and 3.15 once
   that upgrade is unblocked (see CLAUDE.md "Planned Improvements").

## Configuration

**Location:** `~/.config/slate/config.toml`, hardcoded as the default in
the Python code — deliberately not computed from `$XDG_CONFIG_HOME` or the
full XDG Base Directory spec, since only one override mechanism is needed
here and adding more would be unused complexity.

**Resolution order:**
1. `SLATE_CONFIG` env var, if set — used as the config file path verbatim.
2. Otherwise, `~/.config/slate/config.toml`.

If `SLATE_CONFIG` is set but points to a path that doesn't exist, that's a
hard error, not a silent fallback to the default location — the user set
it explicitly, so silently ignoring it would hide what's probably a typo.
By contrast, the *default* location not existing is fine: `slate` just
runs on built-in defaults, no error, no requirement that a config file
exists at all.

**Precedence** when a value could come from more than one place: **CLI
flags > config file > built-in defaults.** The config file exists purely
to avoid retyping the same flags across runs; it never becomes mandatory.
`model` follows this same precedence via `--model REPO_ID`: CLI flag wins
if passed, otherwise the config file's `model` key, otherwise the built-in
default (`mlx-community/Qwen2-VL-2B-Instruct-4bit`). `num_frames_for_caption`
follows the identical pattern via `--num-frames-for-caption N` (see Frame
Extraction Strategy, above); built-in default is `3`.

**Known asymmetry:** `max_file_name_length` and `prompt` are the two config
values with no corresponding CLI flag (see Filename Assembly and Model /
Inference, above, respectively) — everything else in `config.toml`
(`prepend_generated_name`/`prefix`/`suffix`, `model`,
`num_frames_for_caption`, `generate_undo_script`, `add_metadata`) has a
matching flag it can be overridden with. `add_metadata` mirrors
`prepend_generated_name`'s wiring exactly (see "Metadata Embedding,"
above) — default `False` at every layer, so an unset config still behaves
exactly like before this field existed.

**Format:** TOML — matches `pyproject.toml`, human-editable with comments,
unlike `rename_mappings.json`/`applied_renames_*.json` which are machine-written
and meant to be diffed/greppable rather than hand-authored from scratch.

**Example:** see `config.example.toml` at the repo root — persists some of
the defaults discussed in Filename Assembly, the Undo Script section, and
Model / Inference (model selection) so they don't need to be re-passed
every run. Copy it to `~/.config/slate/config.toml` (or wherever
`SLATE_CONFIG` points) to use
it as a starting point.

## Language / Packaging

**Python**, packaged with `uv`.

- `mlx-vlm` is a Python package — no reason to fight the ecosystem.
- Rest of the pipeline (subprocess orchestration for `ffmpeg`/`qlmanage`/`sips`,
  file walking, JSON I/O) is squarely in Python's comfort zone.
- **Packaging approach: proper installable CLI via `uv tool install`**, not
  just a single PEP 723 script — this will be run repeatedly against new
  camera dumps, so it should feel like a real installed command.

```
slate/
├── pyproject.toml
├── CLAUDE.md              # project conventions for Claude Code sessions
├── PROJECT_SPEC.md         # this file
├── config.example.toml    # sample config; see "Configuration" above
├── src/
│   └── slate/
│       ├── __init__.py
│       ├── backfill.py    # --metadata-backfill mode (Metadata Embedding, above)
│       ├── cli.py         # argument parsing + phase orchestration
│       ├── config.py      # config file resolution/parsing (Configuration, above)
│       ├── extraction.py  # frame extraction fallback ladder (Frame Extraction Strategy, above)
│       ├── filenames.py   # filename assembly + truncation (Filename Assembly, above)
│       ├── inference.py   # model resolution/caching + captioning (Model Caching, above)
│       ├── mappings.py    # rename_mappings.json/metadata_changes.json read/write + disambiguation
│       ├── metadata.py    # exiftool write mechanism (Metadata Embedding, above)
│       ├── output.py      # centralized colorized/emoji console output
│       ├── pairing.py     # MOV/MP4 pairing logic (File Pairing & Source Selection, above)
│       ├── preflight.py   # startup platform/binary checks (Preflight Checks, above)
│       ├── rename.py      # rename plan/execution, audit trail, undo script
│       └── review_sync.py # reconciles rename_mappings.json against human JPEG renames
```

```toml
[project]
name = "slate"
version = "0.1.0"
dependencies = ["mlx-vlm", "rich", "jinja2"]

[project.scripts]
slate = "slate.cli:main"
```

```bash
uv tool install .
# then callable anywhere as:
slate --input-dir ~/Footage --dry-run
slate --input-dir ~/Footage --rename-only --rename-mappings=review/rename_mappings.json
slate --input-dir ~/Footage --process-and-rename
# undo script is written by default; opt out with:
slate --input-dir ~/Footage --process-and-rename --skip-generate-undo-script
# caption prepended instead of appended, with a known location as prefix:
slate --input-dir ~/Footage --dry-run --prepend-generated-name --prefix "Boston, MA"
# operate on exactly these files, ignoring anything else in the directory
# (see "Input Selection" above — --input-dir and --input-files are mutually exclusive):
slate --input-files clip1.MOV clip1.MP4 clip2.MP4 --dry-run
# override the configured/default model for one run:
slate --input-dir ~/Footage --dry-run --model mlx-community/Qwen2.5-VL-7B-Instruct-4bit
```

Suggested CLI libraries: `typer` (CLI framework, `--help`, arg parsing),
`rich` (progress bars/output formatting for long batch jobs over many clips).

## Naming

**Decided: Slate** (`slate`) — short, clean CLI command name, nods to the
clapperboard/slate used to mark takes on set.

Other candidates considered and set aside: Shot List, Clip Notes, Dailies,
Roll Call, Rewrap, Recap, Reel Mark.

## Next Steps

1. ~~Resolve the six open design gaps above~~ — all six resolved. One
   remaining gap not in this numbered list: the VLM prompt/expected
   caption format is still unspecified (see the note where this list was
   first raised).
2. Scaffold the `uv` project structure.
3. Build Phase 1 (`--dry-run`) first — extraction, MOV/MP4 pairing logic,
   captioning, filename assembly (caption position, prefix/suffix), mapping
   file output.
4. Build Phase 2 (`--rename-only`) — pre-flight checks, confirmation,
   incremental logging, audit trail, undo script generation (default on,
   `--skip-generate-undo-script` to disable).
5. Build Phase 3 (`--process-and-rename`) by composing Phases 1 and 2 —
   should be a thin wrapper, not new logic, once both phases exist.
6. Test against a real sample folder of footage before running on a full
   camera dump.
