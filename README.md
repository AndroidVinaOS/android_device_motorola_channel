# VinaOS KitKat — Motorola Channel

Experimental Android 4.4.4 device tree for
the Motorola Moto G7 Play (channel).

Part of the AndroidVinaOS project.

## Platform

- Device: Motorola Moto G7 Play
- Codename: channel
- SoC: Qualcomm Snapdragon 632
- Platform: msm8953
- Architecture: ARMv7-A NEON
- Android: 4.4.4 KitKat
- API level: 19
- AOSP build: KTU84Q
- Kernel: ChocoHolo 4.9.337

## Build target

    source build/envsetup.sh
    lunch vina_channel-eng
    make -j4 systemimage

## Development status

- [x] Initial device tree
- [x] Product configuration
- [x] Lunch target validation
- [ ] System image validation
- [ ] Boot integration
- [ ] Hardware abstraction
- [ ] Graphics support
- [ ] First successful boot

This project is experimental.
No installable release is currently available.

## Project

VinaOS — Powered by ChocoHolo.
