<!-- markdownlint-disable MD041 MD024 MD033 -->
Immich supports hardware acceleration for two distinct workloads, each improving performance while reducing CPU load:

- [Video Transcoding](https://docs.immich.app/features/hardware-transcoding) - Accelerates video encoding/decoding for playback and thumbnail generation
- [Machine Learning](https://docs.immich.app/features/ml-hardware-acceleration/) - Accelerates smart search, facial recognition, and object detection

Overall you can monitor GPU utilization using:

- `nvidia-smi` for NVIDIA GPUs
- `intel_gpu_top` for Intel GPUs
- `radeontop` for AMD GPUs

## Video Transcoding Acceleration

Video transcoding acceleration affects the `immich-server` service and uses your GPU to encode and decode videos more efficiently than software-based transcoding.

For driver setup, the Debian wiki page on [HardwareVideoAcceleration](https://wiki.debian.org/HardwareVideoAcceleration) and the Jellyfin [Hardware Acceleration](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/) docs both provide good guidance (ignore the Jellyfin-specific parts).

### Setup requirements

1. Install the appropriate video transcoding packages and drivers for your hardware
2. Verify the driver is working correctly
3. Configure the acceleration method in the immich web interface: **Admin Settings → Video Transcoding Settings → Hardware Acceleration**
    - VA-API for Intel and AMD
    - NVENC for NVIDIA

### Verification

Confirm your hardware is detected and see which formats it can handle:

- `vainfo` lists the VA-API profiles your device supports (Intel and AMD).
- immich transcodes with jellyfin-ffmpeg by default, so querying that same binary shows exactly what immich can use. Use `/usr/lib/jellyfin-ffmpeg/ffmpeg`, or plain `ffmpeg` if you installed that instead:

```bash
# Hardware acceleration methods this build supports (vaapi, cuda, qsv, ...)
/usr/lib/jellyfin-ffmpeg/ffmpeg -hide_banner -hwaccels

# All encoders; hardware ones carry a backend suffix such as h264_vaapi or hevc_nvenc
/usr/lib/jellyfin-ffmpeg/ffmpeg -hide_banner -encoders
```

## Machine Learning Acceleration

Machine learning acceleration affects the `immich-machine-learning` service and uses your GPU to speed up AI tasks like facial recognition and smart search.

Each backend needs matching drivers and runtime libraries installed on the host. The systemd unit already grants access to the commonly needed accelerator device nodes.

For the current list of supported hardware and required driver/runtime versions, refer to immich's [machine learning hardware acceleration documentation](https://docs.immich.app/features/ml-hardware-acceleration/) — those are defined by immich upstream.

### Setup requirements

1. Install the appropriate packages and drivers for your hardware
2. Verify the driver is working correctly
3. Configure the acceleration device in `/etc/default/immich-machine-learning` by setting `DEVICE=` to your backend type (one of `cpu`, `openvino`, `cuda`, `rocm`, `armnn`, `rknn`)
4. Restart the service: `sudo systemctl restart immich-machine-learning.service`

### Verification

You can verify the driver is working using tools like:

- `clinfo` (available as a package)
- `hashcat` (available as a package)
  - List all available devices to verify GPU is detected: `hashcat -I`
  - Optional: Run a very quick benchmark test: `hashcat -D 2 -b --runtime=1`
- GPU monitoring tools mentioned above

### Intel OpenVINO

For Intel integrated graphics or dedicated Intel GPUs.

| Component | Installation |
| --- | --- |
| OpenCL Runtime | `ocl-icd-libopencl1` (Debian repository) |
| Intel Graphics Compiler | Download from [intel/intel-graphics-compiler releases](https://github.com/intel/intel-graphics-compiler/releases) |
| Intel Compute Runtime | Download from [intel/compute-runtime releases](https://github.com/intel/compute-runtime/releases) |

Check [Additional Configurations](https://docs.openvino.ai/latest/get-started/install-openvino/configurations.html) whether your device needs additional software. The [upstream base image](https://github.com/immich-app/base-images/blob/main/server/Dockerfile) pins the exact IGC / compute-runtime / GMMLIB versions it downloads from `github.com/intel`, which is a useful reference for known-good versions.

The inference precision (`MACHINE_LEARNING_OPENVINO_PRECISION`, FP16/FP32) is documented in `/etc/immich/machine-learning.env`.

Set `DEVICE=openvino` after installation and restart `immich-machine-learning`.

### AMD ROCm

For ROCm-capable AMD GPUs. AMD acceleration uses MIGraphX, which compiles models at runtime.

Install ROCm from the [Debian ROCm Team apt repository](https://apt.rocm.debian.net/) or AMD's official installers for [Debian](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/install-methods/package-manager/package-manager-debian.html#debian-native-installation) and [Ubuntu](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/install-methods/package-manager/package-manager-ubuntu.html), following their instructions for any device-specific setup.

Set `DEVICE=rocm` after installation and restart `immich-machine-learning`.

This backend is less tested here — contributions describing a working setup are welcome.

### NVIDIA CUDA

For NVIDIA GPUs with the proprietary NVIDIA driver installed.

| Component | Installation |
| --- | --- |
| CUDA toolkit | According to [download page](https://developer.nvidia.com/cuda-downloads?target_os=Linux) |
| cuDNN libraries | According to [download page](https://developer.nvidia.com/cudnn-downloads?target_os=Linux) |

Set `DEVICE=cuda` after installation and restart `immich-machine-learning`.

This backend is less tested here — contributions describing a working setup are welcome.

### ARM NN (Mali GPUs)

For ARM boards with a Mali GPU.

Install your board's Mali GPU driver and ARM NN runtime; these are typically closed-source and specific to your board's BSP.

Tuning options (`MACHINE_LEARNING_ANN`, `MACHINE_LEARNING_ANN_FP16_TURBO`, `MACHINE_LEARNING_ANN_TUNING_LEVEL`) are documented in `/etc/immich/machine-learning.env`.

Set `DEVICE=armnn` after installation and restart `immich-machine-learning`.

This backend is less tested here — contributions describing a working setup are welcome.

### RKNN (Rockchip NPUs)

For Rockchip SoCs with a supported NPU.

Install the RKNPU kernel driver and runtime for your board (from the Rockchip BSP).

By default one NPU thread is used. Setting `MACHINE_LEARNING_RKNN_THREADS` to 2–3 (in `/etc/immich/machine-learning.env`) can dramatically improve throughput, at the cost of multiplying each model's RAM use.

Set `DEVICE=rknn` after installation and restart `immich-machine-learning`.

This backend is less tested here — contributions describing a working setup are welcome.

## Troubleshooting

### Loading machine-learning environment

To debug the Python environment the way the `immich-machine-learning` service runs it, first switch to the immich user:

```bash
sudo su - immich -s /bin/bash
```

Then load the environment the same way the service does:

```bash
export PATH=/usr/lib/immich/machine-learning/bin:$PATH
cd /usr/lib/immich/machine-learning
set -a; source /etc/default/immich-machine-learning; source /etc/immich/machine-learning.env; set +a;
source /var/cache/immich/uv/venv/bin/activate
```

You should now see `(immich-ml) immich@immich:/usr/lib/immich/machine-learning$` as your prompt. You can now run `uv` and inspect the python environment, e.g. `uv pip check`.

This runs outside the systemd sandbox, so it won't reproduce failures caused by the unit's hardening — see [Debugging systemd sandbox restrictions](Configuration#debugging-systemd-sandbox-restrictions) for that.

### Check GPU device permissions

User `immich` is automatically added to the `render` and `video` groups. Check that the GPU render device can be accessed by the `render` group.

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

---

## Contributing

Have you successfully set up hardware acceleration on different hardware? Please consider contributing your configuration to help others! Everyone's system is different, and community contributions make this wiki more valuable.

You can add your own hardware-specific guide by editing this page and append a new section below.

## Example: Intel iGPU in Incus containers (VA-API + OpenVINO)

Immich runs in two unprivileged [Incus](https://linuxcontainers.org/incus/) system containers on a Debian host — one for `immich-server` (transcoding), one for `immich-machine-learning` (OpenVINO). The host's Intel integrated GPU (a Skylake HD Graphics 530) is passed into both.

### Passing the GPU into the container

Add an Incus `gpu` device of `gputype=physical` (see the [Incus GPU device docs](https://linuxcontainers.org/incus/docs/main/reference/devices_gpu/)). This exposes `/dev/dri/card0` and `renderD128` inside the container. The important part is `gid`: set it to the GID of the `render` group inside that container, so the passed render node is owned by a group the `immich` user belongs to.

```bash
# GID from inside the target container, not the host
incus exec immich-ml -- getent group render      # e.g. render:x:991:immich
incus config device add immich-ml gpu gpu gputype=physical gid=991
```

On a host with more than one GPU, narrow the device down with a selector such as `pci=`, `id=`, or `vendorid=`/`productid=` so only the intended card is mapped.

### Inside each container

Follow the normal per-workload steps from the sections above, run within the respective container:

- **`immich-server` (transcoding):** install the VA-API driver for the iGPU (`intel-media-va-driver-non-free`) plus `vainfo`, confirm with `vainfo`, then set **Admin Settings → Video Transcoding Settings → Hardware Acceleration** to VA-API.
- **`immich-machine-learning` (OpenVINO):** install the OpenCL runtime, Intel Graphics Compiler, and Intel Compute Runtime as described under [Intel OpenVINO](#intel-openvino), then set `DEVICE=openvino` and restart the service.
