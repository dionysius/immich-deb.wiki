<!-- markdownlint-disable MD024 MD033 -->
# Hardware Acceleration

Immich supports hardware acceleration for two distinct workloads, each improving performance while reducing CPU load:

- **[Video Transcoding](https://docs.immich.app/features/hardware-transcoding)** - Accelerates video encoding/decoding for playback and thumbnail generation
- **[Machine Learning](https://docs.immich.app/features/ml-hardware-acceleration/)** - Accelerates smart search, facial recognition, and object detection

## Overview

### Video Transcoding Acceleration

Video transcoding acceleration affects the `immich-server` service and uses your GPU to encode and decode videos more efficiently than software-based transcoding.

#### Setup requirements

1. Install the appropriate video transcoding packages and drivers for your hardware
2. Verify the driver is working correctly
3. Configure the acceleration method in the immich web interface: **Admin Settings → Video Transcoding Settings → Hardware Acceleration**

#### Verification

The Debian wiki page on [HardwareVideoAcceleration](https://wiki.debian.org/HardwareVideoAcceleration) provides excellent guidance, particularly the "Checking hardware support" section. Use `vainfo` to verify your hardware is detected and check which encoding/decoding capabilities are available.

You can monitor GPU utilization during transcoding using:

- `nvidia-smi` for NVIDIA GPUs
- `intel_gpu_top` for Intel GPUs
- `radeontop` for AMD GPUs

### Machine Learning Acceleration

Machine learning acceleration affects the `immich-machine-learning` service and uses your GPU to speed up AI tasks like facial recognition and smart search.

#### Setup requirements

1. Install the appropriate machine learning packages and drivers for your hardware
2. Verify the driver is working correctly
3. Configure the acceleration device in `/etc/immich/immich-machine-learning.env` by setting `DEVICE=` to your backend type
4. Restart the service: `sudo systemctl restart immich-machine-learning.service`

#### Verification

You can verify the driver is working using tools like:

- `hashcat` (available as a package or from [hashcat.net](https://hashcat.net/hashcat/))
- GPU monitoring tools mentioned above
- Check the `immich-machine-learning` service logs for messages indicating successful hardware acceleration initialization

---

## Hardware-Specific Guides

### Intel Core 6th Generation (Example: i5-6500)

This guide demonstrates hardware acceleration setup for older Intel processors. You can monitor GPU activity using `intel_gpu_top` from the `intel-gpu-tools` package.

#### Video Transcoding Setup

Follow the instructions from the Debian wiki with these specific adjustments:

1. Install the appropriate VAAPI driver:

    ```bash
    sudo apt install i965-va-driver
    ```

2. Configure the driver by adding this to `/etc/environment`:

    ```bash
    LIBVA_DRIVER_NAME=i965
    ```

    **Note:** By default, the system attempts to use the newer iHD driver designed for newer CPUs. This setting forces the use of the i965 driver which is compatible with 6th generation Intel processors.

3. Restart your terminal session or log out and back in to apply the environment variable.

4. Verify the installation:

    ```bash
    vainfo
    ```

    You should see hardware transcoding capabilities listed in the output.

5. Configure immich to use VAAPI:
    - Navigate to **Admin Settings → Video Transcoding Settings**
    - Set **Hardware Acceleration → Acceleration API** to `VAAPI`
    - Save the settings

#### Machine Learning Setup

Setting up machine learning acceleration for older Intel processors requires installing Intel's compute runtime manually, as pre-built packages aren't readily available in standard repositories.

**Important:** 6th generation Intel CPUs are considered [legacy hardware](https://github.com/intel/compute-runtime/blob/master/LEGACY_PLATFORMS.md) and require specific legacy drivers.

1. Create a directory for the downloads and download the required packages:

    ```bash
    mkdir intel-opencl && cd intel-opencl

    wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/igc-1.0.17537.24/intel-igc-core_1.0.17537.24_amd64.deb
    wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/igc-1.0.17537.24/intel-igc-opencl_1.0.17537.24_amd64.deb
    wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/v2.24.8/intel-igc-core-2_2.24.8+20344_amd64.deb
    wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/v2.24.8/intel-igc-opencl-2_2.24.8+20344_amd64.deb
    wget -nv https://github.com/intel/compute-runtime/releases/download/25.48.36300.8/intel-opencl-icd_25.48.36300.8-0_amd64.deb
    wget -nv https://github.com/intel/compute-runtime/releases/download/24.35.30872.36/intel-opencl-icd-legacy1_24.35.30872.36_amd64.deb
    wget -nv https://github.com/intel/compute-runtime/releases/download/25.48.36300.8/libigdgmm12_22.8.2_amd64.deb
    ```

    **Note:** These package URLs are based on the [immich Docker image configuration](https://github.com/immich-app/immich/blob/main/machine-learning/Dockerfile#L91). Check for newer versions if needed.

2. Install all the downloaded packages:

    ```bash
    sudo dpkg -i *.deb
    ```

3. Verify OpenCL is working with hashcat:

    ```bash
    # Install hashcat for testing
    sudo apt install hashcat

    # List all available devices to verify GPU is detected
    hashcat -I

    # Optional: Run a very quick benchmark test (1 second)
    hashcat -D 2 -b --runtime=1
    ```

    The `-I` command should show your Intel GPU in the device list. The benchmark test (if run) confirms it's actually usable.

4. Configure immich to use OpenVINO by editing `/etc/immich/immich-machine-learning.env`:

    ```bash
    DEVICE=openvino
    ```

5. Restart the service:

    ```bash
    sudo systemctl restart immich-machine-learning.service
    ```

6. Check for errors:

    ```bash
    journalctl -u immich-machine-learning.service -f
    ```

#### Troubleshooting Common Issues

##### Python version incompatibility

If you see an error like:

> error: Distribution `onnxruntime-openvino==1.18.0 @ registry+https://pypi.org/simple` can't be installed because it doesn't have a source distribution or wheel for the current platform
> hint: You're using CPython 3.12 (`cp312`), but `onnxruntime-openvino` (v1.18.0) only has wheels with the following Python ABI tags: `cp310`, `cp311`

This means the OpenVINO runtime doesn't support Python 3.12. Set Python to version 3.11 in `/etc/immich/immich-machine-learning.env`:

```bash
UV_PYTHON=3.11
```

Then restart the service.

##### Executable stack error

If you encounter:

> ImportError: /var/cache/immich/uv/venv/lib/python3.11/site-packages/onnxruntime/capi/onnxruntime_pybind11_state.cpython-311-x86_64-linux-gnu.so: cannot enable executable stack as shared object requires: Invalid argument

This seems to be a [known issue](https://github.com/community-scripts/ProxmoxVE/discussions/7252) with the onnxruntime library. [According to them](https://github.com/community-scripts/ProxmoxVE/blob/a7a3514f921f64a66b0c68312401e5cfa90ee157/install/immich-install.sh#L351) fix it by patching the library:

1. Install patchelf:

    ```bash
    sudo apt install patchelf
    ```

2. Patch the problematic library:

    ```bash
    sudo -u immich -- patchelf --clear-execstack /var/cache/immich/uv/venv/lib/python3.11/site-packages/onnxruntime/capi/onnxruntime_pybind11_state.cpython-311-x86_64-linux-gnu.so
    ```

    **Note:** The exact path may vary depending on your Python version. Adjust the path accordingly.

3. Restart the service:

    ```bash
    sudo systemctl restart immich-machine-learning.service
    ```

You should now see in the logs:

```text
INFO     Application startup complete.
```

#### Additional Resources (link dump)

<details>
<summary>Click to expand additional resources</summary>

- **Ubuntu users:** Intel provides an [APT repository for OpenVINO](https://docs.openvino.ai/2025/get-started/install-openvino/install-openvino-apt.html)
- **Building from source:** [Intel's official guide](https://www.intel.com/content/www/us/en/support/articles/000094846/boards-and-kits.html)
- **GPU configuration:** [Additional iGPU configuration options](https://docs.openvino.ai/2025/get-started/install-openvino/configurations/configurations-intel-gpu.html)
- **Legacy hardware:** [Intel compute runtime legacy platforms documentation](https://github.com/intel/compute-runtime/blob/master/LEGACY_PLATFORMS.md)

</details>

---

## Contributing

Have you successfully set up hardware acceleration on different hardware? Please consider contributing your configuration to help others! Everyone's system is different, and community contributions make this wiki more valuable.

You can add your own hardware-specific guide by editing this page and append a new section.
