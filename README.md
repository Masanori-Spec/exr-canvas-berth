# ExrCanvasBerth

[配布ZIPをダウンロード](./ExrCanvasBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A bounded offline numeric-EXR pass alignment tool. Preserve every stored HDR sample, including overscan and nonzero RGB at zero alpha, while expanding a set of differing OpenEXR display/data windows onto the smallest shared aligned, zero-origin canvas. A separate coverage mask identifies real stored pixels versus zero padding.

## Difference and why

OpenEXR already specifies dataWindow and displayWindow; some consumers crop or pad their interpretation to a display frame. A data pass may have stored pixels outside the display window, or the declared display window may have a nonzero or negative origin. Directly loading and blending such sources can lose information or misalign them if their local array origins are assumed equal. ExrCanvasBerth explicitly builds one common frame that contains every data and display window, with controllable coordinate and size alignment. It copies raw HALF/FLOAT sample bits without conversion, emits original coverage separately, and permits approval only after checking both native FFmpeg and Blender numeric reads of the standardized outputs. The included source display diagnostic compares direct FFmpeg decoding against this tool's explicit display-window intersection and zero-fill reference; a difference does not by itself establish a bug in FFmpeg or imply a particular application's visual policy.

Unlike LayerWindowBerth (ORA layers and viewport offsets), FrameTether (general crop handling), and MatrixPaletteBerth (YUV/RGB), this is a narrow uncompressed HDR EXR window/bit-preservation workflow. It is not a general EXR reader, a compositing/color-correction tool, or a new image format.

## Quick start

Python 3.10+, Pillow for the mask. Native gate uses NumPy, installed FFmpeg+ffprobe (RGBA float EXR decoding and grayscale PNG), and Blender 4.3.2 headless. Tested Linux FFmpeg 7.1.6, Blender 4.3.2. No network, credentials, paid API, external test images or audio.

    python3 exrcanvas.py examples/models/HeroPasses/model.json my-bit-review
    python3 native.py run examples/models/HeroPasses/model.json my-native-review

Both output names must be new. The first command generates a bit-preserving **candidate** and plan, not native approval. The native command writes a subfolder named by the manifest title. Inspect its receipt.json; only NATIVE_APPROVED passes both application gates. Each pass has id.exr and id_coverage.png, a grayscale mask: 255 = a source sample exists, 0 = zero-filled absent pixel. The same-size output EXR has equal zero-origin dataWindow and displayWindow. The plan records the exact global original origin of the new local pixel (0,0), original data and display windows, type, pLinear, offsets and source hashes. Retain this mapping when integrating with the original project. Existing source files are never modified. HOLD_CAPACITY means the minimal common frame exceeds the explicit pixel/window limit; no cropped output is created. HOLD_NATIVE means verification did not complete; do not use output from an unapproved candidate.

The HeroPasses example has three differing windows, output global origin (-8,-8), 24x24 common canvas (global frame -8,-8 to 15,15 inclusive). All original stored bits, including the data beyond individual display windows, are preserved. A synthetic 1-pixel placement mistake instead causes 326 unequal float samples in both actual readers.

For Blender numeric use: load the generated EXR as an Image data-block, set Color Space **Non-Color** and Alpha Mode **Channel Packed**, reload before reading numerical samples. This is the exact configuration used for native verification; it deliberately does not perform color management, display exposure, premultiplication or conventional image blending. For intended color-managed beauty images, interpret their original color/alpha semantics yourself; the tool does not infer them. Coverage is separate from alpha, so a valid source pixel with alpha zero remains distinguishable from missing coverage. RGB values outside [0,1], negative values and signed zero are retained raw. Do not assume padded zero is a physical depth/normal or beauty color: consult coverage.

## Input and alignment

Use examples/models/HeroPasses/model.json as a template. Manifest fields: title (safe ASCII identifier), origin_align [x,y], size_align [x,y] each integers 1–16, max_pixels 1–262144 per output pass, passes (1–6 entries, unique safe id and filename). Filenames must be local simple .exr names beside the manifest, no paths or symlinks.

The parser accepts **only** canonical OpenEXR version 2, no feature flags, single-part uncompressed increasing-Y contiguous scanlines; uniform HALF (16-bit) or FLOAT (32-bit) RGBA channels ordered A/B/G/R, full-rate x/y sampling=1, pLinear flag 0 or 1 (preserved). Finite RGB and alpha finite 0–1, including signed zero. Required attributes exactly channels, compression, dataWindow, displayWindow, lineOrder, pixelAspectRatio=1, screenWindowCenter=(0,0), screenWindowWidth=1. Input windows have coordinates within -4096..4096, each extent 1..2048, at most 262144 stored pixels, file cap 8 MiB. Offset table must point to contiguous increasing-Y blocks with exactly expected sizes. Unknown attributes are rejected rather than silently losing metadata. Compressed, tiled, deep, multipart, extra channels or metadata, nonuniform sample types, noncanonical chunk layouts, nondefault pixel/screen metadata, nonfinite values and oversize inputs are outside scope.

OpenEXR box coordinates are inclusive. Take the union bounding box of every stored data window AND every declared display window. For each axis, choose the latest aligned origin <= minimum coordinate and the smallest aligned positive size that also covers the maximum coordinate (inclusive). This is the exact minimum axis width/height because an earlier origin cannot reduce required width; ties choose the latest origin. The product is the smallest common aligned area under this model. If caps fail, report the required size only. Translation of each stored pixel to output coordinate = global pixel - common origin; copy the plane's original bytes to that location. Absent pixels get binary +0 in each channel and zero coverage. No interpolation, quantization, blending, conversion or dropping of overscan. Output writes the same uniform sample type and pLinear bits, neutral screen and pixel metadata, zero-origin full-frame windows. The global frame map is essential to preserve project coordinates; this does not preserve nondefault camera/frustum or arbitrary other header semantics.

## Actual verification

31 generated fixture sets, 28 native approvals, 3 capacity HOLDs, zero native HOLD on admitted cases. 74 passes with 5,291 stored pixels including 2,514 overscan pixels. 71,398 padding positions, 306,756 output float samples matched exactly in FFmpeg and Blender (HALF promotion to float32 exact). Coverage PNG pixels matched actual FFmpeg grayscale and Blender non-color float mask reads. The actual original FFmpeg display-window numeric probe is diagnostic: 16 exact, 58 different from the specified zero-background reference (no unsupported read). This illustrates why a deterministic coordinate and missing-data policy is useful, without claiming that all differences are misplacement or a decoder bug.

The native checker also builds a local full-window reference of each source's stored data, decodes every source sample in FFmpeg, independently checks the actual output pixel format and dimensions, then compares planar float bit samples. Native Blender loads the full standardized EXR and PNG mask, selects Non-Color and Channel Packed and reloads, reads RGBA float buffers (correcting Blender row orientation), and checks exact expected float bits including signed zero. The wrong 1-pixel-shift EXR is rejected by both actual native readers with 326 changed samples. Raw input and output EXR samples remain in original HALF/FLOAT format; native float32 promotion is used only for reading evidence.

An independent raw EXR scanline walker and pixel-coordinate dictionary plus exhaustive per-axis aligned-frame search verify 671 cases (31 fixture sets + 640 seeded random), 430,159 origin/size trials, 1,396,920 channel positions including padding; 273 capacity HOLDs. Twelve malformed/unsupported EXR files and eight invalid manifests rejected. See examples/oracle.json, examples/results/summary.json.

    python3 tests/oracle.py examples/models
    python3 native.py batch examples/models my-batch
    python3 native.py verify-archive examples/models examples/results
    bash tests/verify_release.sh /absolute/new/output/folder

Release replay regenerates every source EXR/manifest, independent oracle and native output, compares deterministic receipt and native output bytes, exercises the original saved output in both actual native applications, and repeats the single-input native entry. ExrCanvasBerth uses canonical raw uncompressed files, so deterministic output byte equality is a goal and tested on this environment.

## Limits

Only original synthetic numeric passes and canonical uncompressed inputs; no arbitrary production EXR conversion, compression/decompression support other than NONE, premultiplied-to-straight alpha effects, camera metadata, chromaticity/color-space conversions, multilayer/deep/tiled/other channels, non-square pixels, video or GUI interactions tested. No actual commercial assets, demand or patent claim. Padding has no data semantics unless understood with coverage. Native verification uses exact configured software versions; do not infer other readers or later image edits behave identically. Original code and synthetic inputs MIT. External tools installed separately, not bundled.

See README.ja.md, SOURCES.md, LICENSE and overview.pdf.
