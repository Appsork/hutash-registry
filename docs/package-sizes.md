# Package sizes and "will it run" floors

What a model package declares, and how far to trust it.

## The numbers

| Field | Meaning |
|---|---|
| `download_size_gb` (weights.yaml) | The weights the install downloads: the sum of the files matched by every source in `weights.yaml`, at the pinned revision, rounded up to 0.01 GB. The engine's own memory check reads this. |
| `environment_gb` (weights.yaml) | The package's own Python environment on disk. |
| `environment_estimated` (weights.yaml) | `false` only when summed from a real install. Otherwise it is an estimate from the closest measured package. |
| `min_vram_gb`, `min_ram_gb` (manifest.yaml) | Floors. Every package states a RAM floor. |
| `floors_measured`, `floors_measured_on` (manifest.yaml) | `true` only when a real run on a named machine produced the floors. The index builder refuses a package that says `true` without naming the machine. |

The index carries `weights_gb`, `environment_gb`, `environment_estimated`, `floors_measured`, `floors_measured_on`, and
`disk_size_gb` = weights + environment (what the free-space check and the Models page show).

## Where the numbers come from

`scripts/package-measurements.yaml` holds one row per package. `scripts/apply_measurements.py` writes the rows into the
packages and the loose `models/<id>/` files, changing nothing else in an archive. `scripts/build_index.py` then rebuilds the
index. Package versions are not changed, so a package whose bytes changed at the same version reaches existing installs only
when reinstalled.

Measured environments (summed from real installs, 10 Dec 2026): kokoro 0.86, opus-mt-en-hi 0.69, qwen3-1.7b 0.98,
real-esrgan-x4 5.06, whisper-tiny 0.83 GB. Estimates use the closest of these: a GPU torch stack about 5.1 to 5.6 GB
(real-esrgan-x4 plus the libraries the package adds), a CPU-index torch about 0.7 to 0.9 GB, faster-whisper with the NVIDIA
libraries about 3.3 GB (0.83 plus about 2.5), a llama.cpp wheel about 1.0 GB, an ONNX runtime about 0.5 GB.

## Floors changed in run 10A (all estimates, none measured)

gemma4-e4b VRAM 5 to 6 (the weights alone are 4.98 GB) and RAM 8; RAM floors added for ace-step-1.5 (12, relies on
offload), madlad400-3b (16), svara-tts (16), whisper-large-v3 (8), distil-whisper-large-v3 (4), chatterbox, dia-1.6b,
indic-parler-tts, parler-tts-mini-1.1, qwen3.5-4b. The svara-tts VRAM floor (8 GB against 13.2 GB of bf16 weights) is left as
declared: whether the engine's offload makes it run is unknown until it is run on a real card.

An unmeasured number warns and never refuses. The engine refuses only when `min_vram_gb` exceeds VRAM plus RAM.

## Gated models

`black-forest-labs/FLUX.1-schnell` and `ai4bharat/indic-parler-tts` answer an anonymous request with 401. An install without
a Hugging Face token will most likely fail. Not tested; reported only.

## Guard

`tests/test_package_measurements.py` runs without a network: declared weights within 10 percent of the measured total,
index disk size equals weights plus environment, every package states its floors and whether they were measured, a
"measured" package names its machine, madlad400-3b's filter leaves out its unused quantised copies, and the packages and
index are in step with the table. Refresh the table's byte totals from the Hub before a release.
