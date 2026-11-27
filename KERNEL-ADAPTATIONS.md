# Later Atom kernel adaptations

Apply `patches/debian/0004-board-adaptations.patch` after the three base patches. This source snapshot consolidates the in-tree parts of the Debian bring-up. The historical results below refer to individual device builds. The combined source snapshot was built offline.

| Area | Source and device evidence |
| --- | --- |
| Memory, boot and USB | Includes the UFS full-memory device tree, MTU3/xHCI dual-role setup, MediaTek watchdog restart priority and the seccomp configuration used by Debian OpenSSH. A historical Debian build booted from UFS with the 6 GiB window and touch automatically loaded. USB host keyboard and mouse were verified. Type-C PD port registration and simultaneous host data with charging remain unresolved. |
| Audio | Includes the MT6873 ASoC driver, audio clocks and power domain, MT6359 headset path, CS35L41 speaker path, and keypad device tree. Headphone playback was confirmed in a RAM build. Speaker playback and hardware volume keys were confirmed on the persistent s3 build. The system mixer configuration, microphone tests and persistent headphone retest are outside that evidence. |
| GPU and power | Includes Mali-G57 Panfrost kernel support, GPU clocks, power domains, DVFS and utilization reporting, MT6359 battery reporting, MCUPM CPU frequency scaling, and LVTS temperature and cooling support. Hardware GLES, GPU clocks, UPower readings, CPU frequency changes and forced thermal throttling were observed in their corresponding builds. Battery percentage is an estimate from voltage. Wake from suspend and extended power testing remain open. |
| Motion sensor and display power | Includes the BMI220 SPI/IIO driver changes and panel power control used by the Waydroid session. Automatic rotation and the Waydroid session's screen off/on action were confirmed on the device. BMI220 needs the separately supplied `bmi220-init-data.fw`. The AK09918 node appears in the device tree; its I²C read timed out in the hardware test. |
| Debian and Waydroid configuration | Includes Btrfs, LZ4 zram, uinput and the kernel configuration used for ARM32 Waydroid, including Binder, 32-bit time compatibility, PSI and cross-process memory access. A historical Waydroid candidate booted Android and passed interaction and networking checks. |
| Wi-Fi | Includes the board DTS, CONSYS power domain, WMT services, EMI glue, and `CONFIG_PACKET`. Historical tests verified association and network traffic with separately built BTIF, WMT, and WLAN gen4m modules. The external modules are under source-release review. Runtime also requires the matching vendor firmware and WMT initialization. |

## Build the combined kernel

Start with the checked-out and patched `linux/` tree from the [README](README.md). Use an ARM64 GCC cross-toolchain (`aarch64-linux-gnu-`), GNU make, a host C compiler, flex, bison, and OpenSSL and ELF development headers.

```sh
git -C linux apply --index --whitespace=nowarn "$PWD"/patches/debian/0004-board-adaptations.patch
test "$(git -C linux write-tree)" = c5f7ae81000ffa9a475187bd4f86c18e158d24cc || exit 1
make -C linux O="$PWD/out-debian" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- atom_debian_defconfig
make -C linux O="$PWD/out-debian" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j8 \
  Image modules mediatek/mt6873-xiaomi-atom-sensors.dtb \
  mediatek/mt6873-xiaomi-atom-gpu3-cpu1-wifi-audio.dtb \
  mediatek/mt6873-xiaomi-atom-ufs-fullmem.dtb
```

The ARM64 GCC 16.2.0 build produced the image, modules, and all three DTBs. The thermal protection DTB was also built. GCC emitted warnings in the adapted code. The sensors DTB SHA-256 matched the November 8 GPU DVFS candidate, `31273ec6652e06af6d0c375534d382ced0209f2febcd58f2bae2e7b9366059c3`.

## Source provenance

Original per-file copyright and license notices are preserved. The MT6873 ASoC port uses upstream MT8183 ASoC code and the MT6873 register definitions and tables from the [public MediaTek vendor kernel](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/9be022c0db171ac622e528752410d613c0e4e64d). MediaTek copyright notices are also retained in the adapted CPU frequency and SoC support files. Firmware binaries and system configuration have separate distribution requirements.
