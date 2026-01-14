<!-- markdownlint-disable MD041 MD024 MD033 -->
Immich supports hardware acceleration for two distinct workloads, each improving performance while reducing CPU load:

- **[Video Transcoding](https://docs.immich.app/features/hardware-transcoding)** - Accelerates video encoding/decoding for playback and thumbnail generation
- **[Machine Learning](https://docs.immich.app/features/ml-hardware-acceleration/)** - Accelerates smart search, facial recognition, and object detection

Overall you can monitor GPU utilization using:

- `nvidia-smi` for NVIDIA GPUs
- `intel_gpu_top` for Intel GPUs
- `radeontop` for AMD GPUs

## Overview

### Video Transcoding Acceleration

Video transcoding acceleration affects the `immich-server` service and uses your GPU to encode and decode videos more efficiently than software-based transcoding.

The Debian wiki page on [HardwareVideoAcceleration](https://wiki.debian.org/HardwareVideoAcceleration) provides excellent guidance.

#### Setup requirements

1. Install the appropriate video transcoding packages and drivers for your hardware
2. Verify the driver is working correctly
3. Configure the acceleration method in the immich web interface: **Admin Settings → Video Transcoding Settings → Hardware Acceleration**
    - VA-API for Intel and AMD
    - NVENC for NVIDIA

#### Verification

Use `vainfo` (for VA-API compatible devices) to verify your hardware is detected and check which encoding/decoding capabilities are available.

### Machine Learning Acceleration

Machine learning acceleration affects the `immich-machine-learning` service and uses your GPU to speed up AI tasks like facial recognition and smart search.

#### Setup requirements

1. Install the appropriate packages and drivers for your hardware
2. Verify the driver is working correctly
3. Configure the acceleration device in `/etc/immich/immich-machine-learning.env` by setting `DEVICE=` to your backend type
4. Restart the service: `sudo systemctl restart immich-machine-learning.service`

#### Verification

You can verify the driver is working using tools like:

- `clinfo` (available as a package)
- `hashcat` (available as a package)
  - List all available devices to verify GPU is detected: `hashcat -I`
  - Optional: Run a very quick benchmark test: `hashcat -D 2 -b --runtime=1`
- GPU monitoring tools mentioned above

#### Intel OpenVINO

For Intel integrated graphics (7th generation and newer) or dedicated Intel GPUs:

| Component | Installation |
| --- | --- |
| OpenCL Runtime | `ocl-icd-libopencl1` (Debian repository) |
| Intel Graphics Compiler | Download from [intel/intel-graphics-compiler releases](https://github.com/intel/intel-graphics-compiler/releases) |
| Intel Compute Runtime | Download from [intel/compute-runtime releases](https://github.com/intel/compute-runtime/releases) |

Check [Additional Configurations](https://docs.openvino.ai/2025/get-started/install-openvino/configurations.html) whether your device needs additional software.

Set `DEVICE=openvino` after installation and restart `immich-machine-learning`

<details>
<summary>From docker image as of immich v2.4.1</summary>

```bash
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/igc-1.0.17537.24/intel-igc-core_1.0.17537.24_amd64.deb
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/igc-1.0.17537.24/intel-igc-opencl_1.0.17537.24_amd64.deb
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/v2.24.8/intel-igc-core-2_2.24.8+20344_amd64.deb
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/v2.24.8/intel-igc-opencl-2_2.24.8+20344_amd64.deb
wget -nv https://github.com/intel/compute-runtime/releases/download/25.48.36300.8/intel-opencl-icd_25.48.36300.8-0_amd64.deb
wget -nv https://github.com/intel/compute-runtime/releases/download/24.35.30872.36/intel-opencl-icd-legacy1_24.35.30872.36_amd64.deb
wget -nv https://github.com/intel/compute-runtime/releases/download/25.48.36300.8/libigdgmm12_22.8.2_amd64.deb
```

</details>

#### AMD ROCm

Unsure which packages are really required. There is:

- An [apt repository](https://apt.rocm.debian.net/) maintained by the Debian ROCm Team
- Official installation instructions for [Debian](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/install-methods/package-manager/package-manager-debian.html#debian-native-installation) and [Ubuntu](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/install-methods/package-manager/package-manager-ubuntu.html).

Set `DEVICE=rocm` after installation and restart `immich-machine-learning`

#### NVIDIA CUDA

| Component | Installation |
| --- | --- |
| CUDA toolkit | According to [download page](https://developer.nvidia.com/cuda-downloads?target_os=Linux) |
| cuDNN libraries | According to [download page](https://developer.nvidia.com/cudnn-downloads?target_os=Linux) |

**Note:** Pascal GPU support was dropped in cuDNN 9.11+. Use cuDNN 9.10 or earlier for Pascal-generation GPUs.

Set `DEVICE=cuda` after installation and restart `immich-machine-learning`

## Troubleshooting

### Loading machine-learning environment

For python debugging as the `immich-machine-learning` service would use, first change to the immich user:

```bash
su - immich -s /bin/bash
```

And then load the environment similar on how the service would:

```bash
export PATH=/usr/lib/immich/machine-learning/bin:$PATH
cd /usr/lib/immich/machine-learning
set -a; source /etc/immich/machine-learning.env; set +a;
source /var/cache/immich/uv/venv/bin/activate
```

You should now see `(immich-ml) immich@immich:/usr/lib/immich/machine-learning$` as your prompt. You can now run `uv` and inspect the python environment, e.g. `uv pip check`.

### Check GPU device permissions

User `immich` is automatically added to the `render` group. Check that the GPU render device can be accessed by the `render` group.

```bash
ls -lh /dev/dri/
```

should list:

```bash
crw-rw---- 1 root render 226, 128 Nov  8 00:21 renderD128
```

### Verify driver functionality

#### OpenVINO

After loading the machine-learning environment (as described above), create a Python test script:

```bash
cat > /tmp/debug.py << 'EOF'
from openvino import Core
ie = Core()
devices = ie.available_devices
for device in devices:
  device_name = ie.get_property(device, "FULL_DEVICE_NAME")
  print(f"{device}: {device_name}")
EOF
```

Run the script using `uv`:

```bash
uv run /tmp/debug.py
```

The output should list your GPU (optionally with CPU) for example:

```text
CPU: Intel(R) Core(TM) i5-6500 CPU @ 3.20GHz
GPU: Intel(R) HD Graphics 530 (iGPU)
```

If you encounter a `no module named 'openvino'` error, temporarily install the OpenVINO python library:

```bash
uv pip install openvino
```

Then run the debug script again. If only the CPU appears in the output, either the driver isn't configured correctly or your device isn't supported.

### Python version incompatibility

If you see an error like:

> error: Distribution `onnxruntime-openvino==1.18.0 @ registry+https://pypi.org/simple` can't be installed because it doesn't have a source distribution or wheel for the current platform
> hint: You're using CPython 3.12 (`cp312`), but `onnxruntime-openvino` (v1.18.0) only has wheels with the following Python ABI tags: `cp310`, `cp311`

This means the OpenVINO runtime doesn't support Python 3.12 (yet?). Set Python to version 3.11 in `/etc/immich/immich-machine-learning.env`:

```bash
UV_PYTHON=3.11
```

Then restart the service.

### Executable stack error

If you encounter:

> ImportError: /var/cache/immich/uv/venv/lib/python3.11/site-packages/onnxruntime/capi/onnxruntime_pybind11_state.cpython-311-x86_64-linux-gnu.so: cannot enable executable stack as shared object requires: Invalid argument

This seems to be a [known issue](https://github.com/community-scripts/ProxmoxVE/discussions/7252) with the onnxruntime library. [According to them](https://github.com/community-scripts/ProxmoxVE/blob/a7a3514f921f64a66b0c68312401e5cfa90ee157/install/immich-install.sh#L351) fix it by patching the library.

Install patchelf:

```bash
sudo apt install patchelf
```

Patch the problematic library:

```bash
sudo -u immich -- patchelf --clear-execstack /var/cache/immich/uv/venv/lib/python3.11/site-packages/onnxruntime/capi/onnxruntime_pybind11_state.cpython-311-x86_64-linux-gnu.so
```

**Note:** The exact path may vary depending on your Python version. Adjust the path accordingly.

Then restart the service.

---

## Contributing

Have you successfully set up hardware acceleration on different hardware? Please consider contributing your configuration to help others! Everyone's system is different, and community contributions make this wiki more valuable.

You can add your own hardware-specific guide by editing this page and append a new section below.
