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

There are no specific settings for this in `immich-server`. If the driver is installed, vainfo is happy and `immich-server` has been restarted since, then hardware accelerated video trancoding should work.

## Machine learning

Only affects service `immich-machine-learning`. In general it is required:
- install machine learning packages/drivers for your your hardware
- verify the driver is working
- configure in `machine-learning.env` and set `DEVICE=` to your driver type
- restart the service

Then hopefully hardware accelerated machine learning works.

# Specific

## Intel Core 6th-gen (here: i5-6500)

Overall: you can use `intel_gpu_top` from package `intel-gpu-tools` to see gpu activity.

Video transcoding basically as written in the debian wiki.
- Install `i965-va-driver`
- Add `LIBVA_DRIVER_NAME=i965` to `/etc/environment` (by default they try the newer driver for newer CPU's)
- Restart terminal
- `vainfo` should now show directly transcoding capabilities

For machine-learning I couldn't find an existing package.
- For ubuntu they offer an [APT repository](https://docs.openvino.ai/2025/get-started/install-openvino/install-openvino-apt.html)
- All others either [use snap](https://snapcraft.io/openvino-toolkit-2404) or [build by source](https://www.intel.com/content/www/us/en/support/articles/000094846/boards-and-kits.html)
- There may also be needed [additional configuration for using the iGPU](https://docs.openvino.ai/2025/get-started/install-openvino/configurations/configurations-intel-gpu.html)
- Set `DEVICE=openvino` in `machine-learning.env` and restart the service
