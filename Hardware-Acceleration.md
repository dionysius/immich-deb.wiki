# Basics

There are two types of hardware acceleration immich can use:
- [video transcoding](https://docs.immich.app/features/hardware-transcoding)
- [machine learning](https://docs.immich.app/features/ml-hardware-acceleration/)

## Video transcoding

Only affects service `immich-server`. In general it is required:
- install video transcoding packages/drivers for your your hardware
- verify the driver is working
- restart the service

The Debian wiki page to [HardwareVideoAcceleration](https://wiki.debian.org/HardwareVideoAcceleration) is excellent - especially section "Checking hardware support" to verify your installation. Using `vainfo` you can check whether your hardware is detected and what encoding and decoding features it has.

There are no specific settings for this in `immich-server`. If the driver is installed, `vainfo` is happy and `immich-server` has been restarted since, then hardware accelerated video trancoding should work.

## Machine learning

Only affects service `immich-machine-learning`. In general it is required:
- install machine learning packages/drivers for your your hardware
- verify the driver is working
- configure in `machine-learning.env` and set `DEVICE=` to your driver type
- restart the service

You can verify whether the driver is working using the package `hashcat` or [downloading hashcat](https://hashcat.net/hashcat/) - the downloaded version comes with example scripts. Please update this if there's a better/easier way to verify this. In the end hopefully hardware accelerated machine learning works.

_proxmox community scripts for [installing immich](https://github.com/community-scripts/ProxmoxVE/blob/main/install/immich-install.sh) may be useful to find required tweaks_

# Guides and How-to's to specific hardware

## Intel Core 6th-gen (here: i5-6500)

Overall: you can use `intel_gpu_top` from package `intel-gpu-tools` to see gpu activity.

### Video transcoding

Basically as written in the debian wiki.

- Install `i965-va-driver`
- Add `LIBVA_DRIVER_NAME=i965` to `/etc/environment` (by default they try the newer driver for newer CPU's)
- Restart terminal
- `vainfo` should now show directly transcoding capabilities

### machine learning

I couldn't find an existing package and it's pretty confusing to navigate around and find the right packages. In the end I used the links [immich uses in the docker image](https://github.com/immich-app/immich/blob/main/machine-learning/Dockerfile#L91):

```bash
mkdir intel && cd intel
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/igc-1.0.17537.24/intel-igc-core_1.0.17537.24_amd64.deb
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/igc-1.0.17537.24/intel-igc-opencl_1.0.17537.24_amd64.deb
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/v2.24.8/intel-igc-core-2_2.24.8+20344_amd64.deb
wget -nv https://github.com/intel/intel-graphics-compiler/releases/download/v2.24.8/intel-igc-opencl-2_2.24.8+20344_amd64.deb
wget -nv https://github.com/intel/compute-runtime/releases/download/25.48.36300.8/intel-opencl-icd_25.48.36300.8-0_amd64.deb
wget -nv https://github.com/intel/compute-runtime/releases/download/24.35.30872.36/intel-opencl-icd-legacy1_24.35.30872.36_amd64.deb
wget -nv https://github.com/intel/compute-runtime/releases/download/25.48.36300.8/libigdgmm12_22.8.2_amd64.deb
dpkg -i *.deb
```

<details>
<summary>Other resources I found</summary>

- For ubuntu an [APT repository](https://docs.openvino.ai/2025/get-started/install-openvino/install-openvino-apt.html)
- Or [build by source](https://www.intel.com/content/www/us/en/support/articles/000094846/boards-and-kits.html)
- There may also be [additional configuration for using the iGPU](https://docs.openvino.ai/2025/get-started/install-openvino/configurations/configurations-intel-gpu.html) needed
- Since this cpu is pretty old it is [considered legacy](https://github.com/intel/compute-runtime/blob/master/LEGACY_PLATFORMS.md)

</details>

Verify hashcat works by running an example for a second.
Set `DEVICE=openvino` in `machine-learning.env` and restart the service.

> error: Distribution `onnxruntime-openvino==1.18.0 @ registry+https://pypi.org/simple` can't be installed because it doesn't have a source distribution or wheel for the current platform
> hint: You're using CPython 3.12 (`cp312`), but `onnxruntime-openvino` (v1.18.0) only has wheels with the following Python ABI tags: `cp310`, `cp311`

So we also need to set python to 3.11 by setting `UV_PYTHON=3.11.14` in `machine-learning.env` and restart again.

> ImportError: 
> /var/cache/immich/uv/venv/lib/python3.11/site-packa
> ges/onnxruntime/capi/onnxruntime_pybind11_state.cpy
> thon-311-x86_64-linux-gnu.so: cannot enable
> executable stack as shared object requires: Invalid
> argument

According to [this issue](https://github.com/community-scripts/ProxmoxVE/discussions/7252) I looked [at their code](https://github.com/community-scripts/ProxmoxVE/blob/a7a3514f921f64a66b0c68312401e5cfa90ee157/install/immich-install.sh#L351) and they just patch it:
```
apt-get install patchelf
patchelf --clear-execstack /var/cache/immich/uv/venv/lib/python3.11/site-packages/onnxruntime/capi/onnxruntime_pybind11_state.cpython-311-x86_64-linux-gnu.so
```

And after a last restart `immich-machine-learning` service finally boots up ok:

> INFO     Application startup complete.
