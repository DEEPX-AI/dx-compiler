# RELEASE_NOTES

## DX-Compiler v2.5.1 / 2026-11-27

-   DX-COM: v2.5.1

----------

Here are the **DX-Compiler v2.5.1** Release Notes. This is a DX-COM hotfix release.

### DX-COM (v2.5.1)

### 1. Changed

-   **`ppu` and `pre_optimize` Conflict Rejected for Keyword Arguments**: Combining `pre_optimize` and `ppu` through a keyword argument now raises `ConfigInputError` before compilation starts. This covers the new `pre_optimize` argument with `ppu_config` or with a JSON `ppu` block, and `ppu_config` with a JSON `pre_optimize` block. Supply only one of the two. A config file that contains both a `ppu` block and a `pre_optimize` block is still not rejected: as in v2.5.0, DX-COM compiles with `ppu` and ignores `pre_optimize`, or fails later with an unrelated error. The `ConfigInputError` is raised only when every other argument is valid; if DX-COM falls back to its legacy compile path first, the compile runs with `ppu` only. See [Combining with `ppu`](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/02_09_Pre_Optimize_API/#combining-with-ppu) for every combination.

### 2. Fixed

-   **CLIP-Family Model Accuracy**: Fixed a large accuracy drop after compilation in some CLIP-family models, where a few extremely large activations set the INT8 range of a whole tensor. DX-COM now restructures the affected parts of the graph automatically; no configuration change is needed, and the floating-point output of the model is unchanged. Affected models include the CLIP ResNet-50 text encoder (OpenAI) and CLIP ViT-B/16 (MetaCLIP). On the CLIP ResNet-50 text encoder the restructured graph adds NPU work, so throughput is lower than with v2.5.0: about -4% on an x86 host and about -25% on a Raspberry Pi 5 (DX-RT `run_model` throughput). The same restructuring also applies to other ViT-based models, such as ViT-Tiny/16, ViT-Base/16, DEIMv2 DINOv3-S and Depth-Anything-V2. No accuracy gain was measured on those models, and their NPU latency can increase: about +0.8% per restructured MLP on ViT-B models, about +2.3% on ViT-L/14, and about +8.5% on Depth-Anything-V2 ViT-L.

### 3. Added

-   **`pre_optimize` Keyword Argument**: `dx_com.compile()` accepts [Pre-Optimize](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/02_09_Pre_Optimize_API/) passes through the new `pre_optimize` keyword argument, so a JSON `pre_optimize` block is no longer required. It takes a list of single-key `{pass_name: config}` dicts (the JSON block form) or a `{pass_name: config}` dict (the `dx_com.pre_optimize()` form). When both the argument and a JSON `pre_optimize` block are given, the argument is used. See [Execution of DX-COM](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/02_06_Execution_of_DX-COM/).
-   **Third-Party Notices**: The `dx-com` wheel now contains a `THIRD_PARTY_NOTICES` file with the copyright notices and license texts of the open-source components in the package. It is installed under the `dx_com-2.5.1.dist-info` directory; `pip show -f dx-com` prints its location.

### Documentation

### 1. Changed

-   **`ppu` and `pre_optimize` Combinations**: The *Pre-Optimize API* and *Common Use Cases* pages now state what DX-COM does for each combination of `ppu` and `pre_optimize`.
-   **Advanced `compile()` Parameters**: *Execution of DX-COM* no longer refers to `help(dx_com.compile)`, which does not list parameters for the installed package. The advanced parameters are described under *Optional Parameters*.

### Examples

### 1. Changed

-   **Sample Models and Calibration Images Replaced**: The example scripts now download YOLOX-s (`YOLOXS-1`, Apache-2.0) and Ultra-Light-Fast-Generic-Face-Detector RFB-320 (`ulfgfd-RFB-320-1`, MIT) instead of `YOLOV5S-1` and `YOLOV5S_Face-1`; `MobileNetV2-1` is unchanged. The calibration data set now holds 100 COCO 2017 validation images under CC BY 2.0, with a `CREDITS.csv` that credits the author of each image. [`example/SAMPLE_LICENSES.md`](./example/SAMPLE_LICENSES.md) lists the origin and license of each sample.

----------

## DX-Compiler v2.5.0 / 2026-10-23

-   DX-COM: v2.5.0
-   DX-TRON: Removed

----------

> **Removal Notice — DX-TRON**
>
> **DX-TRON** was deprecated in **DX-Compiler v2.4.0** and is **removed as of v2.5.0**. The `dx_tron` install target, the `dxtron` CLI/desktop AppImage, the web-server variant, and the `run_dxtron_web.sh` / `run_dxtron_appimage.sh` launcher scripts no longer ship with this package. Use the DX-COM **Compilation Summary Report** (`--export_html`) for model inspection and visualization.

Here are the **DX-Compiler v2.5.0** Release Notes.

### DX-COM (v2.5.0)

### 1. Changed

-   **`.dxnn` File Format v9**: DX-COM v2.5.0 outputs `.dxnn` file format v9 only. Loading these models requires **DX-RT v3.5.0 or later**; DX-RT v3.4.2 and earlier cannot load them. See [System Requirements of DX-COM](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/02_01_System_Requirements_of_DX-COM/).
-   **Python Entry Point Signature**: `dx_com.compile()` now accepts keyword arguments (`**kwargs`). Invoke it with keyword arguments as documented in [Execution of DX-COM](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/02_06_Execution_of_DX-COM/).
-   **`quantization_device` Deprecated**: The JSON `quantization_device` field and the Python `quantization_device` argument are deprecated and ignored — DX-COM prints a `UserWarning` and selects the quantization device with `--use_gpu` / `use_gpu` (default `True`) and the `CUDA_VISIBLE_DEVICES` environment variable. Remove the field from existing configs.
-   **QAT Parameters Restructured**: The Python arguments `quantization_mode`, `qat_config`, `qat_skip_training`, and `qat_resume_from_checkpoint` are **replaced by a single `qmaster` argument** that takes a `QMasterConfig` object (import it from `dx_com`). The former `qat_*` arguments are no longer honored from Python code. Triggering QAT from a JSON `qmaster` block is unchanged — QAT is still auto-selected.
-   **`pre_optimize` Pass Renaming (Breaking)**: `yolo_postprocess` → `yolo_dfl_postprocess` and `yolo26_postprocess` → `yolo_no_dfl_postprocess`. The previous pass names are no longer accepted and raise an error.
-   **`pre_optimize` Configuration Changes (Breaking)**: The YOLO passes (`yolo_dfl_postprocess`, `yolo_no_dfl_postprocess`) now require an explicit `task` key (`base` / `seg` / `pose`). The `input_height` / `input_width` keys are removed — the input size is derived from the model input, and supplying them raises `ValueError`.

### 2. Added

-   **Segmentation QAT**: Quantization-Aware Training now supports dense segmentation models via an opt-in `task_type` block in the `qmaster` config (`seg_root`, `seg_pairs_train` / `seg_pairs_val`, `seg_ignore_index`, `seg_binary`, `seg_ce`).
-   **GPU/CPU Quantization Toggle**: New `--use_gpu {True,False}` CLI flag and `use_gpu` Python argument to run quantization on GPU (default, when available) or force CPU. Select a specific GPU on the CLI with the `CUDA_VISIBLE_DEVICES` environment variable.
-   **Verbose Error Output**: New `--verbose` CLI flag and `verbose` Python argument that expand masked error messages with the origin type, the original message, and one bounded direct cause.
-   **`QMasterConfig`**: Public QAT configuration object exported from the top-level `dx_com` package.
-   **New `pre_optimize` Tasks**: The `task` key (`base` / `seg` / `pose`) adds pose (keypoint) and segmentation post-processing support.
-   **`rtmdet_postprocess` Pass**: RTMDet detection post-processing.
-   **`Gather` 2-D Indices**: The `Gather` operator now supports a 2-D `indices` tensor (previously limited to 0-D/1-D). See [Supported ONNX Operators](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/Building_Models/).
-   **`Einsum` Operator**: Two-input `Einsum` equations that reduce to a (batched) matrix multiplication (e.g., `ij,jk->ik`, `bij,bjk->bik`) are now supported. See [Supported ONNX Operators](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/Building_Models/).
-   **3D Convolution Support**: `Conv` and `ConvTranspose` with a 5D input (3 spatial dimensions) are now supported on the NPU (previously CPU-only), subject to constraints such as `group=1`, no dilation, and a compile-time constant weight. See [Supported ONNX Operators](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/Building_Models/) for the full constraints.

### Installer

### 1. Changed

-   **DX-TRON Support Removed**: `--target=dx_tron` is no longer accepted by `install.sh` or `uninstall.sh`. Valid targets are now `dx_com` and `all`.
-   **DX-TRON Launcher Scripts Removed**: `run_dxtron_web.sh` and `run_dxtron_appimage.sh` were deleted.
-   **`compiler.properties` Simplified**: `TRON_VERSION` and `TRON_DOWNLOAD_URL` were removed, leaving only `COM_VERSION`. `install.sh` no longer reads or validates the DX-TRON properties.
-   **DX-TRON DEB Removal Is Now Manual**: `uninstall.sh` no longer runs `apt-get remove dxtron`. If the `dxtron` DEB package is still installed on a Debian/Ubuntu host, remove it with `sudo apt-get remove dxtron`.
-   **`--target=all` and `--target=dx_com` Converged in `uninstall.sh`**: With DX-TRON gone the two targets perform the same work. In `install.sh` they remain distinct — `all` skips the OS/architecture check in archive mode and probes silently, while `dx_com` checks strictly.
-   **Dead Installer Internals Removed**: `scripts/install_module.sh` and `scripts/downloader.py` were deleted. They implemented the tarball download/extract/symlink flow used only by the DX-TRON installer; DX-COM has always installed via `pip`.

### 2. Fixed

-   **Leftover `dx_tron/` Cleanup**: `uninstall.sh` removes a leftover `dx_tron/` directory or symlink from an earlier release whenever it uninstalls (`--target=dx_com` or the default `all`), so upgrading does not orphan it.
-   **Default Python Follows the OS**: When `--python_version` is not given, `install.sh` now creates the virtual environment with the OS default `python3` instead of the newest `python3.X` found on the host (e.g., a deadsnakes `python3.14` on Ubuntu 24.04 whose default is 3.12). Newer interpreters are only considered when the OS default is below the minimum supported version; an explicit `--python_version` is unchanged.

### 3. Added

-   **Explicit Message for the Removed Target**: Passing `--target=dx_tron` now exits non-zero with a specific explanation instead of the generic "invalid target" error — `install.sh` points at `--target=dx_com` and the `--export_html` summary report, and `uninstall.sh` points at `sudo apt-get remove dxtron`. Existing scripts and CI jobs fail with the reason rather than a misleading message.
-   **One-Line Installation**: New `oneline-install.sh` installs DX-COM from PyPI without cloning the repository: `curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-compiler/main/oneline-install.sh | sh`.
    -   Creates a dedicated virtualenv (default `~/deepx/venv-dx-compiler`) and links the `dxcom` launcher onto `PATH` (default `~/.local/bin`).
    -   Environment overrides: `DX_VERSION`, `DX_INSTALL_DIR`, `DX_BIN_DIR`, `DX_NO_UV`, `UV_PIN`.
    -   `oneline-uninstall.sh` removes the virtualenv and the launcher; `uninstall.sh` also removes a one-line install.
-   **uv-Based Installation**: `install.sh` installs Python packages with [uv](https://docs.astral.sh/uv/) when uv is already available, and falls back to pip otherwise.
    -   New `--uv=<true|false>` option: `--uv=true` bootstraps a pinned uv release as a standalone binary if it is missing, `--uv=false` forces pip.
    -   The virtual environment is created with `uv venv --seed` (falling back to `python -m venv`).
    -   Archive mode keeps using pip, since uv has no `pip download` equivalent.

### Documentation

### 1. Changed

-   **Model Viewer Page Removed**: The *Model Viewer — DX-TRON* user manual page, its navigation entry and its four screenshots were removed. The page documented an install target, launcher scripts, and a binary that no longer ship, instructing readers to run commands that now fail. Use the *Compilation Summary Report* page instead.
-   **Compilation Summary Report Renumbered**: `04_02_Compilation_Summary_Report.md` became `04_Compilation_Summary_Report.md`, now that *Development Tools* holds a single document. All references were repointed.
-   **Validation Guidance Updated**: The agent-driven development knowledge base (`.deepx/`) and all generated platform instruction files now direct validation to `dxcom --export_html` and the resulting `<model_name>_summary.html` instead of DX-TRON inspection.
-   **`Resize` Supported Scale Ranges Documented**: `nearest` upsampling supports powers of two only (`2`, `4`, `8`, `16`, …). `linear` upsampling supports integer factors ≥ 2, except primes greater than `8` (`11`, `13`, `17`, …). Downsampling is supported only for `linear` at scale `0.5`; `nearest` downsampling is not supported.

----------

## DX-Compiler v2.4.1 / 2026-08-14

-   DX-COM: v2.4.0
-   DX-TRON: v2.0.1 (Deprecated)

----------

Here are the **DX-Compiler v2.4.1** Release Notes. This is a documentation-only hotfix; no changes to DX-COM or DX-TRON binaries.

### Documentation

### 1. Fixed

-   Added missing documentation for the `iqr` (Interquartile Range) calibration method.
-   Improved PPU type configuration table formatting and clarified that `PPUTypes.YOLOV8` supports multiple YOLO versions (v8, v9, v11, v12).
-   Added deprecation warning to the DX-TRON chapter directing users to the HTML graph viewer replacement.
-   Added Codex CLI to Agent-Driven Development supported tools list and scenario tables.
-   Fixed broken internal links and reorganized several pages in the user manual for improved navigation.
-   Corrected the `dx_com.pre_optimize()` supported-model listings in the user manual: YOLOv10 is not a valid target and has been removed from the `yolo_postprocess` and PPU-type-2 migration guidance.

----------

## DX-Compiler v2.4.0 / 2026-07-22

-   DX-COM: v2.4.0
-   DX-TRON: v2.0.1 (Deprecated)

----------

> **Deprecation Notice — DX-TRON**
>
> Starting with DX-Compiler **v2.4.0**, **DX-TRON is deprecated** and will be removed in a future release. No further feature updates or bug fixes are planned for DX-TRON. We recommend migrating to the new **HTML graph viewer** bundled with DX-COM (see *Interactive HTML Graph Viewer* below) for model inspection and visualization.

> **Deprecation Notice — PPU Type 2**
>
> Starting with DX-Compiler **v2.4.0**, the legacy **PPU type 2** post-processing mode (used for YOLOv8-family DFL post-processing) is **deprecated** and will be removed in a future release. Compiling a model that uses PPU type 2 now emits a deprecation warning. Please migrate to the new **`dx_com.pre_optimize()` API** with the built-in YOLO post-processing passes (see *Added* below).

Here are the **DX-Compiler v2.4.0** Release Notes.

### DX-COM (v2.4.0)

### 1. Changed

-   **PPU Type 2 Deprecated**: The legacy PPU type 2 post-processing mode is now deprecated and emits a deprecation warning when used. See the Deprecation Notice above for the migration path.
-   **Faster, Lighter Compilation**: Reduced memory usage and improved compile time, especially on large models.
-   **Expanded Python Version Support**: In addition to Python 3.8–3.12, DX-COM now supports **Python 3.13 and 3.14**.

### 2. Fixed

-   Fixed a Python API issue where models expecting integer inputs were sometimes fed float data, causing accuracy degradation.
-   Fixed several Q-PRO/DXQ quantization crashes and stability issues observed on real models.
-   Fixed multiple compilation errors and runtime issues caused by tiling, partitioning, and memory allocation in models containing `Split`, `Concat`, `Reshape`, `Bilinear Resize`, `Clip`, or odd spatial dimensions.
-   Fixed compatibility issues with **NumPy 2.4+** and **onnxruntime ≥ 1.25.0**.
-   Fixed grayscale conversion automatically squeezing one channel, which caused a dimensional difference from RGB images and required an additional `ExpandDim` pre-processing step in the config. The grayscale pre-processing config is now identical to that of RGB images.

### 3. Added

-   **Automated Q-PRO Configuration**: Q-PRO quantization (formerly available only by hand-picking DXQ combinations) is now much easier to use. DX-COM can now **automatically generate DXQ combinations** for you and run Q-PRO under the hood, removing the need to manually tune the many DXQ knobs to get higher-accuracy quantization.
-   **Quantization-Aware Training (QAT)**: Added end-to-end **QAT** support directly through `dx_com.compile()`. When the supplied config JSON includes a `qmaster` block, `dx_com.compile()` automatically switches to QAT mode and runs the training pipeline using the same dataset settings as PTQ calibration. Available from both the `dxcom` CLI and the Python API. A new `fast_run` flag is also available for quick QAT smoke tests.
-   **QXNN Resume (Re-quantization without Recompile)**: Added a checkpoint-based **QXNN resume** flow available from both the `dxcom` CLI and the Python API. Once a model has been compiled, users can re-run quantization with different settings (e.g., a different calibration method) without repeating the earlier compile phases, dramatically shortening the iteration loop when tuning quantization quality.
-   **Quantization Diagnosis Report (HTML)**: Added an HTML report that visualizes per-region quantization quality, flags high-severity regions, and includes ready-to-paste compile snippets to retry compilation with recommended settings. Enabled via the new `quant_diagnosis` option, available from both the `dxcom` CLI and `dx_com.compile()`.
-   **Interactive HTML Graph Viewer (replaces DX-TRON)**: DX-COM now produces a standalone HTML viewer for inspecting compiled models, including parameter shapes, CPU/NPU partition reasons, and cross-subgraph connections. This replaces the DX-TRON workflow (see Deprecation Notice above).
-   **`dx_com.pre_optimize()` API**: Added a new top-level `dx_com.pre_optimize()` API for applying ONNX-level pre-processing transforms before compilation, with built-in support for **YOLO post-processing** integration (detection and segmentation modes). See the [Pre-Optimize API](https://developer.deepx.ai/tech-docs/DXNN-SDK/DX-COM/02_09_Pre_Optimize_API/) chapter of the user manual.
-   **Ubuntu 26.04 Validation**: DX-COM is now validated on **Ubuntu 26.04**, in addition to the previously supported Linux distributions.
-   **DEEPX Agent-Driven Development (`dx-agent-dev`) — Beta**: Compile models with a natural-language prompt. An AI coding agent drives DX-COM to turn ONNX/`.pt` (including Ultralytics `format=deepx`) into a deployable `.dxnn`, with ONNX-vs-DXNN numerical verification. (Beta — behavior may change.)

### 4. Known Issues

-   Significant FPS degradation has been observed in models using PReLU as an activation function.

### Installer

### 1. Changed

-   **Expanded OS Support**: `install.sh` supported the **Red Hat family** — **Fedora 42–45**, **RHEL 9–10**, and **CentOS Stream 9–10** — in addition to **Ubuntu 20.04/22.04/24.04/26.04** and **Debian 11–13**. Required repositories (CRB/PowerTools, EPEL) and build dependencies were set up automatically. Ubuntu 18.04 was no longer supported.
-   **Expanded Python Version Support**: The installer accepted **Python 3.8–3.14** (previously 3.8–3.12), installing a supported version via the system package manager or a source build when the OS default was unsuitable.
-   **Simplified DX-COM Installation**: DX-COM was installed as a published `pip` package, so a matching wheel no longer had to be selected per Python version. `compiler.properties` no longer carried per-Python download URLs.
-   **Fully Unattended Installation**: All interactive prompts were removed — the Python version confirmation and its 10-second timeout, plus package prompts such as the `tzdata` timezone selection. `install.sh` ran to completion without user input, making it usable in Dockerfiles and CI pipelines.

### 2. Fixed

-   Fixed the installer reporting success on an unsupported OS/architecture after creating a virtual environment. It stopped early with a clear message when neither DX-COM nor DX-TRON could be installed.
-   Fixed reinstallation failures caused by leftover files or broken symlinks from a previously interrupted install.
-   Improved installation error reporting: a failed dependency step failed immediately with the actual error, instead of surfacing later as an unrelated build error.

### 3. Added

-   **DX-TRON on the Red Hat Family (Web Only)**: On Fedora/RHEL/CentOS, the web variant was installed and could be started with `./run_dxtron_web.sh`. The `dxtron` CLI/desktop build required FUSE and remained available on the Debian/Ubuntu family only.
-   **Installation in Minimal Container Images**: The installer worked in images without `sudo` (e.g., minimal UBI/RHEL images, or running as `root` in CI), instead of failing with `sudo: command not found`.

### DX-TRON (v2.0.1)

**Deprecated.** DX-TRON is deprecated as of DX-Compiler v2.4.0 and will be removed in a future release. Please migrate to the DX-COM Interactive HTML Graph Viewer for model visualization. No changes in this release.

----------

## DX-Compiler v2.3.1 / 2026-05-06

-   DX-COM: v2.3.0
-   DX-TRON: v2.0.1

----------

Here are the **DX-Compiler v2.3.1** Release Notes.

### Installer

### 1. Fixed

-   Fixed `uninstall.sh` not removing installed packages and extracted module directories.
    -   `dx_com` Python package is now properly uninstalled via `pip3 uninstall` before the virtual environment is removed.
    -   `dxtron` Debian package is now properly removed via `apt-get remove`.
    -   `dx_com/` and `dx_tron/` directories are now deleted on uninstall.

### 2. Added

-   Added `--target=<dx_com|dx_tron|all>` option to `uninstall.sh` (default: `all`), consistent with `install.sh`.

----------

## DX-Compiler v2.3.0 / 2026-04-10

-   DX-COM: v2.3.0
-   DX-TRON: v2.0.1

----------

Here are the **DX-Compiler v2.3.0** Release Notes.

### DX-COM (v2.3.0)

### 1. Changed

-   Relaxed Python package dependency constraints to improve installation flexibility.
-   Reduced NPU inference latency for most models.
-   Improved compiler performance to reduce compilation time.

### 2. Fixed

-   Fixed various DX-COM compiler stability issues.

### 3. Added

-   **TopK-Optimized Post-Processing Pipeline**: Added an optimized post-processing pipeline for supported DFL-based YOLO models that applies TopK filtering before bounding box decoding, reducing CPU post-processing workload and improving runtime efficiency.
-   **Batched Convolution Support**: Added support for batched convolution.
-   **Expanded Linux Distribution Validation**: In addition to previously supported Ubuntu 20.04, 22.04, and 24.04, DX-COM was verified on Fedora 42–45, RHEL 9–10, and CentOS Stream 9–10 in this release.

### 4. Known Issues

-   Significant FPS degradation has been observed in models using PReLU as an activation function. This will be resolved in an upcoming release.
-   The following models from [DX-ModelZoo](https://developer.deepx.ai/modelzoo/) show high accuracy variability depending on the host CPU and calibration dataset used: OSNet0_5, RepVGGA2, YoloV9C, DnCNN series.

### DX-TRON (v2.0.1)

No changes in this release.

----------

## DX-Compiler v2.2.1 / 2026-02-09

-   DX-COM: v2.2.1
-   DX-TRON: v2.0.1

----------

Here are the **DX-Compiler v2.2.1** Release Notes.

### DX-COM (v2.2.1)

### 1. Changed

-   None

### 2. Fixed

-   Fixed DXQ enhanced quantization option bugs.
-   Fixed PPU compilation bug in Python wheel package for Python 3.8, 3.9, and 3.10.
-   Fixed an issue where compilation proceeded without error when invalid model input names were specified.

### 3. Added

-   **GPU Quantization (JSON Config)**: Added `quantization_device` support in JSON configuration file, enabling GPU-accelerated quantization via CLI (`dxcom`) in addition to the Python API. Available only with the Python wheel package installation.
-   **GPU Auto-Detection**: When `quantization_device` is not specified, DX-COM now automatically uses GPU if a CUDA-compatible GPU is available, otherwise falls back to CPU.

### 4. Known Issues

-   Significant FPS degradation has been observed in models using PReLU as an activation function.

### DX-TRON (v2.0.1)

No changes in this release.

----------

## DX-Compiler v2.2.0 / 2026-01-16

-   DX-COM: v2.2.0
-   DX-TRON: v2.0.1

----------

Here are the **DX-Compiler v2.2.0** Release Notes.

### DX-COM (v2.2.0)

### 1. Changed

-   None

### 2. Fixed

-   Resolved accuracy degradation issue in the `DeepLabV3PlusMobilenet-1` model from DX-ModelZoo.

### 3. Added

-   **New Installation Option: Python Wheel Package**
    -   Install DX-COM via `pip` for Python projects (Python 3.8, 3.9, 3.10, 3.11, 3.12).
    -   Use `dx_com.compile()` API directly in your Python code.
    -   No JSON configuration file needed (optional) - use torch DataLoader instead.
    -   Perfect for: automated workflows, Jupyter notebooks, integration with existing ML pipelines.
-   **Multi-Input Model Support** (via Python API)
    -   Compile models with multiple inputs (e.g., stereo vision, dual-stream models).
    -   Use torch DataLoader to provide data for each input independently.
-   **Extended PPU Support**
    -   YOLOv8, YOLOv9, YOLOv10, YOLOv11, YOLOv12 now compatible with hardware-accelerated post-processing.
    -   In addition to previously supported YOLOv3, YOLOv4, YOLOv5, YOLOv7.

### 4. Known Issues

-   Significant FPS degradation has been observed in models using PReLU as an activation function.

### DX-TRON (v2.0.1)

### 1. Changed

-   None

### 2. Fixed

-   None

### 3. Added

-   **New Installation Method: Debian Package (DEB)**
    -   Install via `.deb` package on Ubuntu 20.04, 22.04, and 24.04 (supports amd64, arm64).
-   **Local Web Server Support**: Run DX-TRON locally to view compiled models in your browser.
-   Added support for Ubuntu 24.04.

----------

## DX-Compiler v2.1.0 / 2025-11-28

-   DX-COM: v2.1.0
-   DX-TRON: v2.0.0

----------

Here are the **DX-Compiler v2.1.0** Release Notes.

### DX-COM (v2.1.0)

### 1. Changed

-   Removed deprecated command-line options: `--jobs`, `--shrink`, `--info` (or `-i`).
-   Clarified ONNX opset version support: versions 11–21 are supported (version 22 and above are not supported).
-   Removed restrictions on `Split`, `Transpose`, `Reshape`, `Flatten`, and `Slice` operators.

### 2. Fixed

-   None

### 3. Added

-   Added new command-line options:
    -   `--aggressive_partitioning`: Enables aggressive partitioning to maximize operations executed on NPU.
    -   `--opt_level {0,1}`: Controls optimization level (default: 1).
    -   `--compile_input_nodes` / `--compile_output_nodes`: Support for Partial Compilation.
-   Added support for `Gather` operator.
-   Reintroduced the DXQ enhanced quantization option (`enhanced_scheme`, DXQ-P0 to DXQ-P5), previously removed in DX-COM v2.0.0.
-   Reinstated PPU (Post-Processing Unit) support.
    -   Supported models: YOLOv3, YOLOv4, YOLOv5, YOLOv7 (anchor-based), YOLOX (anchor-free).

### 4. Known Issues

-   Accuracy degradation has been observed in the `DeepLabV3PlusMobilenet-1` model from DX-ModelZoo.

----------

## DX-Compiler v2.0.0 / 2025-09-08

-   DX-COM: v2.0.0
-   DX-TRON: v2.0.0

----------

Here are the **DX-Compiler v2.0.0** Release Notes for each module.

### DX-COM (v2.0.0)

### 1. Changed

-   Compatibility with DX-RT versions earlier than v3.0.0 is not guaranteed.
-   Removed the DXQ enhanced quantization option (`enhanced_scheme`) in DX-COM v2.0.0 (reintroduced in DX-COM v2.1.0).
-   PPU (Post-Processing Unit) is no longer supported, and there are no current plans to reinstate it.

### 2. Fixed

-   None

### 3. Added

-   Re-enabled support for the following operators:
    -   `Softmax`
    -   `Slice`
-   Newly added support for the `ConvTranspose` operator.
-   Partial support for Vision Transformer (ViT) models:
    -   Verified with the following OpenCLIP models:
        -   ViT-L-14, ViT-L-14-336, ViT-L-14-quickgelu
        -   RN50x64, RN50x16
        -   ViT-B-16, ViT-B-32-256, ViT-B-16-quickgelu

### DX-TRON (v2.0.0)

### 1. Changed

-   None

### 2. Fixed

-   None

### 3. Added

-   DX-TRON can now run on Linux amd64 environments and can be installed via dx-all-suite.

----------

## DX-Compiler v1.0.0 Initial Release / 2025-07-23

-   DX-COM: v1.60.1
-   DX-TRON: v0.0.8

We're excited to announce the **initial release of DX-Compiler v1.0.0!**

DX-COM is a core component of the DEEPX SDK, designed to streamline your AI development workflow by efficiently converting pre-trained ONNX models into highly optimized `.dxnn` binaries for DEEPX NPUs. This initial release marks a significant step towards enabling low-latency and high-efficiency inference on DEEPX NPU hardware.

----------

### What's New?

This v1.0.0 release introduces the foundational capabilities of DX-COM:

-   **ONNX to `.dxnn` Conversion**: Seamlessly transforms your pre-trained ONNX models into a hardware-optimized `.dxnn` binary format.
-   **JSON Configuration Support**: Utilizes an associated JSON file to define crucial pre/post-processing settings and compilation parameters, giving you fine-grained control over the optimization process.
-   **Optimized for DEEPX NPU**: Generates `.dxnn` files specifically tailored for low-latency and high-efficiency inference on DEEPX Neural Processing Units.
-   **Includes `dx_com` Module (v1.60.1)**: This version of DX-Compiler bundles the `dx_com` module, providing the core compilation functionalities.
-   **`dx_tron` Module (v0.0.8) Available**: The `dx_tron` module is also part of DX-Compiler. While its official inclusion in the main release is planned for an upcoming version, you can download `dx_tron` (v0.0.8) today from [developer.deepx.ai](https://developer.deepx.ai/).

----------

### Key Role in the DEEPX SDK

DX-COM plays a pivotal role within the broader DEEPX SDK ecosystem, interacting closely with other components to provide a complete AI development toolchain:

-   **Complements DX-RT**: The compiled `.dxnn` files are directly consumable by **DX-RT (Runtime)** for execution on DEEPX NPU hardware.
-   **Integrates with DX-ModelZoo**: Models from **DX-ModelZoo** can be compiled using DX-COM for optimized performance on DEEPX NPUs.

----------

We believe DX-Compiler v1.0.0 will be an indispensable tool for developers looking to deploy high-performance AI applications on DEEPX NPUs with minimal effort.

----------

### DX-COM (v1.60.1)

### 1. Changed

-   None

### 2. Fixed

-   None

### 3. Added

-   Initial version release of DX-Compiler. This core component of the DEEPX SDK now includes the `dx_com` module (version 1.60.1). It is designed to streamline AI development by efficiently converting pre-trained ONNX models into highly optimized `.dxnn` binaries for DEEPX NPUs, enabling low-latency and high-efficiency inference.

### DX-TRON (v0.0.8)

-   The `dx_tron` module (v0.0.8) is currently available for download at [developer.deepx.ai](https://developer.deepx.ai/). This module is part of the DX-Compiler, and its official inclusion in the main release will be in an upcoming version.
