# Third-Party Software Notices

## Scope of the Repository License

The MIT License in [`LICENSE`](LICENSE) applies **only** to the Dockerfiles, build scripts, configuration files, and documentation authored by PhyStack Holding Limited in this repository.

Built container images published from this repository (`phystack/cuda-base`) include third-party operating system packages, proprietary NVIDIA software components, and open-source libraries. Each third-party component remains governed by its own upstream license terms. By pulling, running, or redistributing images built from this repository, you agree to comply with the applicable third-party licenses listed below.

---

## Major Third-Party Components in Built Container Images

### NVIDIA Software & Base Images

| Component | Architecture | License / Agreement | Reference |
|-----------|--------------|---------------------|-----------|
| NVIDIA NGC Base Images (`nvcr.io/nvidia/cuda`, `nvcr.io/nvidia/l4t-cuda`) | amd64, arm64 | NVIDIA Deep Learning Container License | https://developer.download.nvidia.com/licenses/NVIDIA_Deep_Learning_Container_License.pdf |
| NVIDIA CUDA Toolkit, Runtime & Math Libraries (`libcublas`, `libcurand`, `libcusparse`, `libcusolver`, `libcufft`, `cuda-compat`) | amd64, arm64 | NVIDIA CUDA Toolkit End User License Agreement (EULA) | https://docs.nvidia.com/cuda/eula/index.html |
| NVIDIA cuDNN 9 (`libcudnn9-cuda-12`) | amd64 | NVIDIA cuDNN Software License Agreement (SLA) | https://docs.nvidia.com/deeplearning/cudnn/latest/reference/eula.html |
| NVIDIA TensorRT (`10.12.0.36`) | amd64 | NVIDIA TensorRT Software License Agreement (SLA) | https://docs.nvidia.com/deeplearning/tensorrt/sla/index.html |

### FFmpeg, Video Codec & Media Libraries

| Component | Architecture | License | Reference |
|-----------|--------------|---------|-----------|
| FFmpeg (custom shared library build) | amd64 | LGPL-2.1-or-later | https://ffmpeg.org/legal.html |
| `nv-codec-headers` (NVIDIA Video Codec SDK FFmpeg headers) | amd64 | MIT License | https://github.com/FFmpeg/nv-codec-headers |
| GnuTLS (`libgnutls30t64`) | amd64 | LGPL-2.1-or-later | https://www.gnutls.org/ |
| libvpx (`libvpx9`) | amd64 | BSD-3-Clause | https://www.webmproject.org/ |
| libopus (`libopus0`) | amd64 | BSD-3-Clause | https://opus-codec.org/ |
| libvorbis (`libvorbis0a`, `libvorbisenc2`) | amd64 | BSD-3-Clause | https://xiph.org/vorbis/ |
| PyAV (`av`) | amd64, arm64 | BSD-3-Clause (arm64 PyPI wheel bundles LGPL FFmpeg libraries) | https://github.com/PyAV-Org/PyAV |

#### FFmpeg LGPL-2.1+ Compliance Notice

On `linux/amd64`, FFmpeg is compiled strictly under the **GNU Lesser General Public License v2.1 or later (LGPL-2.1+)** without `--enable-gpl` and without `--enable-nonfree`. Hardware-accelerated decode/encode (`cuvid`, `nvenc`, `nvdec`) is built against the MIT-licensed `nv-codec-headers`, which dynamically loads host NVIDIA driver libraries at runtime. FFmpeg is linked as shared libraries (`--enable-shared --disable-static`) installed under `/opt/ffmpeg/lib` so downstream users can inspect or relink the LGPL libraries. Upstream FFmpeg source code is available at https://github.com/FFmpeg/FFmpeg (and https://ffmpeg.org/download.html).

### Operating System & System Libraries

| Component | Architecture | License | Reference |
|-----------|--------------|---------|-----------|
| Ubuntu 24.04 LTS (Noble) / Debian packages | amd64 | Various open-source licenses (GPL, LGPL, MIT, BSD, Apache-2.0, PSF-2.0, etc.) | https://ubuntu.com/legal/intellectual-property-policy |
| Ubuntu 22.04 LTS (Jammy) / L4T packages | arm64 | Various open-source licenses (GPL, LGPL, MIT, BSD, Apache-2.0, PSF-2.0, etc.) | https://ubuntu.com/legal/intellectual-property-policy |
| OpenSSL (`libssl3t64`, system runtime for Python/OS) | amd64 | Apache-2.0 | https://www.openssl.org/source/license.html |
| Protocol Buffers (`libprotobuf32t64`) | amd64 | BSD-3-Clause | https://github.com/protocolbuffers/protobuf |

Detailed per-package copyright and license notices for OS packages are included inside the container image under `/usr/share/doc/*/copyright`. Corresponding source code for GPL/LGPL Ubuntu packages is available from Ubuntu's upstream package archives (`https://archive.ubuntu.com/ubuntu/` and `https://ports.ubuntu.com/ubuntu-ports/`).

### Pre-installed Python Packages

| Package | License |
|---------|---------|
| FastAPI | MIT |
| Uvicorn | BSD-3-Clause |
| Pydantic | MIT |
| NumPy | BSD-3-Clause |
| Pillow | MIT-CMU (HPND) |
| Requests | Apache-2.0 |
