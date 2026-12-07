# openwrt-rtl9617c — Native OpenWrt fusion dev tree for RTL9617C (Taurus)

**English** | [简体中文](README_zh.md)

A private fusion development tree based on [lyq1996/rtl9617c-openwrt](https://github.com/lyq1996/rtl9617c-openwrt) (`refactor` branch, native Linux 6.18 Taurus platform), bundled with the [crysister/rtl9617c-packages](https://github.com/crysister/rtl9617c-packages) full-stack feed, using [LeoooChen/PonWRT-TYFZA1](https://github.com/LeoooChen/PonWRT-TYFZA1) as the reference/absorption source. Primary development target: **Tianyi TYFZA1 2.5G** (RTL9617C, 1x2.5G + 3x1G, Wi-Fi 6 RTL8852CE+RTL8192XBE, USB 3.0, FTTR downstream optics via Cane FPGA).

> The upstream lyq ecosystem publishes **no firmware binaries** — every image is built by this tree, triple-gate verified, and published over HTTP.

## Lineage

| Role | Upstream | Notes |
|---|---|---|
| Framework | lyq1996/rtl9617c-openwrt `refactor` | Native 6.18 target: clk-taurus DVFS, QSPI SPI-NAND (XT26G02C / GSTO GSS02GSAK1), native NI & PON MAC/SerDes/BOSA, RTL8221B 2.5G PHY, Flowtable/Bridge HW offload, rtw89 AP-firmware Wi-Fi 6 |
| Package feed | crysister/rtl9617c-packages (`src-git rtl9617c` in feeds.conf) | PON control/DDMI, dual-core PE offload, WFO radio offload, QoS-v2/DPI, FXS, **FTTR stack (openwrt-fttr: Rust fttrd + kmod-tyfza1-cane-fpga + 16-slot cockpit luci-app-fttr)** |
| Flash toolchain | lyq1996 migration-tools / rtl9617c-uboot / rtl9617c-factory | Web migration flash (port :3333), Web Failsafe (192.168.0.1, **1GE port only**), per-device factory.bin (8 MiB on TYFZA1: BOSA/Wi-Fi calib + FPGA CIPHERTEXT) |
| Reference source | LeoooChen PonWRT-TYFZA1 + U-Boot-TYFZA1 | signed dual-slot ubi_k boot contract research, fttr-rewrite (miniolt/P6) exploration, selective tyfza1 fixes |

Ecosystem overview (Chinese): Enshan thread [8500456](https://www.right.com.cn/forum/thread-8500456-1-1.html), QQ group 1135293003.

## Branches

| Branch | Content | Purpose |
|---|---|---|
| `main` | lyq refactor tip (baseline `fe6378c2e2`, 2026-12-06) | **Main development line** (device runs lyq U-Boot, standard sysupgrade.itb) |
| `leooo-main` | LeoooChen main @`570a1f22` | reference line |
| `leooo-fttr` | LeoooChen fttr-rewrite @`b1009e80` | miniolt/P6 research source |
| `leooo-longboard` | main + cherry-picks (GSTO/XTX NAND, BBT fix, omcproxy dual-VLAN) | archived features (NAND/multicast equivalents already upstream in lyq tree) |
| `lyq/*` remote refs | refactor / fix-and-cleanup / board/tianyi-tyfza1-4ge-asic | upstream tracking |

Mirrored three ways: local tree ↔ GitHub `LotusBush/openwrt-rtl9617c` ↔ Gitea `jieme/openwrt-rtl9617c`.

## Building

Host prerequisites: `clang/llvm/lld-18` (MIPS32 target for the WFO bare-metal firmware) and Rust with `aarch64-unknown-linux-musl` (fttrd / pon-omcid).

```sh
cd sources/openwrt-lyq
export PATH=/usr/lib/llvm-18/bin:~/.cargo/bin:$PATH
# Non-interactive device seed (the <device>_defconfig target spawns menuconfig — fails without TTY)
printf 'CONFIG_TARGET_rtl9617c=y\nCONFIG_TARGET_rtl9617c_generic=y\nCONFIG_TARGET_rtl9617c_generic_DEVICE_tianyi_tyfza1_2p5g=y\n' > .config
make defconfig
./scripts/feeds update -a && ./scripts/feeds install -a
cat >> .config <<CFG
CONFIG_PACKAGE_openwrt-fttr=y
CONFIG_PACKAGE_kmod-tyfza1-cane-fpga=y
CONFIG_PACKAGE_luci-app-fttr=y
CFG
make defconfig && make -j50
# Output: bin/targets/rtl9617c/generic/openwrt-rtl9617c-tianyi_tyfza1_2p5g-sysupgrade.itb
```

Release gates (all three required): clean log, fresh image SHA vs previous, device profile matches image DTS (tyfza1-2p5g). Publishing: nginx `:8090`, directory named in Beijing time `YYYY-MM-DD-HH-MM-SS`, with `sha256sums`.

## License & attribution

GPL-2.0-only (bundled FTTR components keep their Apache-2.0/GPL-2.0 terms). Credits: lyq1996, crysister, LazuliKao, LeoooChen, georgica and the Enshan community.

---

Upstream base is the OpenWrt project; original OpenWrt README follows for attribution.

![OpenWrt logo](include/logo.png)

OpenWrt Project is a Linux operating system targeting embedded devices. Instead
of trying to create a single, static firmware, OpenWrt provides a fully
writable filesystem with package management. This frees you from the
application selection and configuration provided by the vendor and allows you
to customize the device through the use of packages to suit any application.
For developers, OpenWrt is the framework to build an application without having
to build a complete firmware around it; for users this means the ability for
full customization, to use the device in ways never envisioned.

Sunshine!

## Download

Built firmware images are available for many architectures and come with a
package selection to be used as WiFi home router. To quickly find a factory
image usable to migrate from a vendor stock firmware to OpenWrt, try the
*Firmware Selector*.

* [OpenWrt Firmware Selector](https://firmware-selector.openwrt.org/)

If your device is supported, please follow the **Info** link to see install
instructions or consult the support resources listed below.

##

An advanced user may require additional or specific package. (Toolchain, SDK, ...) For everything else than simple firmware download, try the wiki download page:

* [OpenWrt Wiki Download](https://openwrt.org/downloads)

## Development

To build your own firmware you need a GNU/Linux, BSD or macOS system (case
sensitive filesystem required). Cygwin is unsupported because of the lack of a
case sensitive file system.

### Requirements

You need the following tools to compile OpenWrt, the package names vary between
distributions. A complete list with distribution specific packages is found in
the [Build System Setup](https://openwrt.org/docs/guide-developer/build-system/install-buildsystem)
documentation.

```
binutils bzip2 diff find flex gawk gcc-6+ getopt grep install libc-dev libz-dev
make4.1+ perl python3.8+ rsync subversion unzip which
```

### Quickstart

1. Run `./scripts/feeds update -a` to obtain all the latest package definitions
   defined in feeds.conf / feeds.conf.default

2. Run `./scripts/feeds install -a` to install symlinks for all obtained
   packages into package/feeds/

3. Run `make menuconfig` to select your preferred configuration for the
   toolchain, target system & firmware packages.

4. Run `make` to build your firmware. This will download all sources, build the
   cross-compile toolchain and then cross-compile the GNU/Linux kernel & all chosen
   applications for your target system.

### Related Repositories

The main repository uses multiple sub-repositories to manage packages of
different categories. All packages are installed via the OpenWrt package
manager called `opkg`. If you're looking to develop the web interface or port
packages to OpenWrt, please find the fitting repository below.

* [LuCI Web Interface](https://github.com/openwrt/luci): Modern and modular
  interface to control the device via a web browser.

* [OpenWrt Packages](https://github.com/openwrt/packages): Community repository
  of ported packages.

* [OpenWrt Routing](https://github.com/openwrt/routing): Packages specifically
  focused on (mesh) routing.

* [OpenWrt Video](https://github.com/openwrt/video): Packages specifically
  focused on display servers and clients (Xorg and Wayland).

## Support Information

For a list of supported devices see the [OpenWrt Hardware Database](https://openwrt.org/supported_devices)

### Documentation

* [Quick Start Guide](https://openwrt.org/docs/guide-quick-start/start)
* [User Guide](https://openwrt.org/docs/guide-user/start)
* [Developer Documentation](https://openwrt.org/docs/guide-developer/start)
* [Technical Reference](https://openwrt.org/docs/techref/start)

### Support Community

* [Forum](https://forum.openwrt.org): For usage, projects, discussions and hardware advise.
* [Support Chat](https://webchat.oftc.net/#openwrt): Channel `#openwrt` on **oftc.net**.

### Developer Community

* [Bug Reports](https://bugs.openwrt.org): Report bugs in OpenWrt
* [Dev Mailing List](https://lists.openwrt.org/mailman/listinfo/openwrt-devel): Send patches
* [Dev Chat](https://webchat.oftc.net/#openwrt-devel): Channel `#openwrt-devel` on **oftc.net**.

## License

OpenWrt is licensed under GPL-2.0
