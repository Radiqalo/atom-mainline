# Atom mainline Linux kernel

Source preview for the Xiaomi Redmi 10X 5G (`atom`). The phone uses MediaTek MT6875. The board DTS filenames and several shared SoC identifiers use MT6873.

This series is based on Linux stable `v7.2.12` (`cc9de5d4b5ab6459f5774946aa3195ad51236fa8`). The base patches cover Atom board support, MediaTek clocks and pinctrl, UFS and USB bring-up, Samsung S6E8FC01 display scanout, and FocalTech FT5452 touch. The [Debian kernel adaptations](KERNEL-ADAPTATIONS.md) add the hardware support developed in later device builds. Bootloader, distribution and userspace graphics work are outside the scope of this preview.

## Build

Use an ARM64-capable LLVM/Clang toolchain, GNU make, a host C compiler, flex, bison, bc, OpenSSL and ELF development headers, and pahole with BTF support. From this release directory, run these commands in a shell.

```sh
sha256sum -c SHA256SUMS
git clone --depth 1 --branch v7.2.12 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git linux
test "$(git -C linux rev-parse HEAD)" = cc9de5d4b5ab6459f5774946aa3195ad51236fa8 || exit 1
git -C linux apply --index --whitespace=nowarn "$PWD"/patches/*.patch
test "$(git -C linux write-tree)" = 5405ff8c6689ab3e36e828877ef2a159acda44b7 || exit 1
make -C linux O="$PWD/out" ARCH=arm64 LLVM=1 atom_defconfig
make -C linux O="$PWD/out" ARCH=arm64 LLVM=1 -j"$(nproc)" Image \
  mediatek/mt6873-xiaomi-atom.dtb \
  mediatek/mt6873-xiaomi-atom-fullmem.dtb \
  mediatek/mt6873-xiaomi-atom-ufs.dtb
```

The kernel image is under `out/arch/arm64/boot/`. The DTBs are under `out/arch/arm64/boot/dts/mediatek/`. The original patch series has one trailing blank line in the base board DTS. The apply command preserves it so the resulting tree matches the recorded source exactly.

The published defconfig leaves the built-in initramfs source empty, so the build does not need an initramfs from the original development machine. An ARM64 build with Clang/LLD 23.1.5 and pahole 1.32 produced `Image` and all three DTBs. The base board DTB matched the SHA-256 of the historical touch-test DTB below.

## Device evidence

- **Display and touch (October 26, 2026).** A RAM boot candidate with a paired external DTB showed kernel logs and a full-screen white test pattern. The Samsung panel and FT5452 touch operated together. Touch testing covered the center, four corners, and 1, 2, and 10 fingers. The archived touch boot image has SHA-256 `7a74c1f5455b8fb7c821774c991e4f911d26d442a64d850a2b704ef70e82dc94`, paired with the DTB SHA-256 `d9e52a2a3a891893b4119f34ed69f251155e1118810f2389db83ef279e80f2aa`.
- **Memory (October 25, 2026).** A separate RAM candidate booted with a 6 GiB physical memory window. Its 5 GiB userspace pattern test reported zero errors and zero overlap with reserved memory.
- **Release scope.** The historical results apply to their respective candidates. Images and DTBs built from this release have no fresh on-device results. Full memory with display and touch as a single combination, cold boot, and long-duration stability are unverified for this preview.

## Licensing

The patches preserve the original per-file SPDX and copyright notices. See [COPYING](COPYING) and the license texts in [LICENSES](LICENSES). The board work used Xiaomi's [public Android kernel source](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/9be022c0db171ac622e528752410d613c0e4e64d) as a hardware reference. The MediaTek pinctrl source retains its MediaTek copyright notices.
