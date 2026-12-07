# openwrt-rtl9617c — RTL9617C（Taurus）原生 OpenWrt 融合开发树

**简体中文** | [English](README.md)

本仓库是基于 [lyq1996/rtl9617c-openwrt](https://github.com/lyq1996/rtl9617c-openwrt)（`refactor` 分支，Linux 6.18 原生 Taurus 平台）的私有融合开发树，配套 [crysister/rtl9617c-packages](https://github.com/crysister/rtl9617c-packages) 全栈软件包 feed，并以 [LeoooChen/PonWRT-TYFZA1](https://github.com/LeoooChen/PonWRT-TYFZA1) 为参考吸收源。主开发机型：**天邑 TYFZA1 2.5G**（RTL9617C，1×2.5G + 3×1G，Wi-Fi 6 双卡 RTL8852CE+RTL8192XBE，USB 3.0，FTTR 下行光 Cane FPGA）。

> lyq 系上游**不发布固件**，全部镜像由本树自行编译并经三闸校验后发布。

## 项目谱系

| 角色 | 上游 | 说明 |
|---|---|---|
| 主框架 | lyq1996/rtl9617c-openwrt `refactor` | 原生 6.18 target 树：clk-taurus 调频、QSPI SPI-NAND（XT26G02C/GSTO GSS02GSAK1）、原生 NI/PON MAC/SerDes/BOSA、RTL8221B 2.5G PHY、Flowtable/Bridge 硬件卸载、rtw89 AP-FW Wi-Fi 6 |
| 软件包 feed | crysister/rtl9617c-packages（`feeds.conf.default` 内 `src-git rtl9617c`） | PON 控制面/DDMI、双核 PE 卸载、WFO 无线卸载、QoS-v2/DPI、FXS 电话口、**FTTR 全家桶（openwrt-fttr：Rust fttrd + kmod-tyfza1-cane-fpga + 16 槽位驾驶舱 luci-app-fttr）** |
| 刷机三件套 | lyq1996/rtl9617c-migration-tools / rtl9617c-uboot / rtl9617c-factory | 免拆 Web 迁移刷 U-Boot（:3333）、Web Failsafe（192.168.0.1，**必须插 1GE 口**）、factory.bin 校准组装（TYFZA1 8MiB 含 BOSA/Wi-Fi 校准与 FPGA CIPHERTEXT） |
| 吸收源 | LeoooChen/PonWRT-TYFZA1 + U-Boot-TYFZA1 | 签名双槽 ubi_k 启动契约研究、fttr-rewrite（miniolt/P6）探索线、tyfza1 细节修复择优移植 |

背景总览帖：恩山 [thread-8500456](https://www.right.com.cn/forum/thread-8500456-1-1.html)，QQ 群 1135293003。

## 分支结构

| 分支 | 内容 | 用途 |
|---|---|---|
| `main` | lyq1996 refactor tip（基线 `fe6378c2e2`，2026-12-06） | **主开发线**（实机 lyq U-Boot 直刷标准 sysupgrade.itb） |
| `leooo-main` | LeoooChen main @`570a1f22` | 参考线（框架历史留档） |
| `leooo-fttr` | LeoooChen fttr-rewrite @`b1009e80` | miniolt/P6 研究吸收源 |
| `leooo-longboard` | main + 长板 cherry-pick（GSTO/XTX NAND、BBT 修复、omcproxy 双 VLAN） | 已入库特性存档（NAND/组播同源项 lyq 已含） |
| `lyq/*`（remote refs） | refactor / fix-and-cleanup / board/tianyi-tyfza1-4ge-asic | 上游跟踪 |

三端同步：本地开发树 ↔ GitHub `LotusBush/openwrt-rtl9617c` ↔ Gitea `jieme/openwrt-rtl9617c`。

## 自行编译

前置：宿主机需 `clang/llvm/lld-18`（WFO 裸机固件 MIPS32 目标）与 Rust（`aarch64-unknown-linux-musl` target，fttrd/pon-omcid 用）。

```sh
cd sources/openwrt-lyq
export PATH=/usr/lib/llvm-18/bin:~/.cargo/bin:$PATH
# 非交互选设备（注意：<device>_defconfig 会拉交互式 menuconfig，无 TTY 必炸，用种子 .config）
printf 'CONFIG_TARGET_rtl9617c=y\nCONFIG_TARGET_rtl9617c_generic=y\nCONFIG_TARGET_rtl9617c_generic_DEVICE_tianyi_tyfza1_2p5g=y\n' > .config
make defconfig
./scripts/feeds update -a && ./scripts/feeds install -a
# FTTR 线勾选
cat >> .config <<CFG
CONFIG_PACKAGE_openwrt-fttr=y
CONFIG_PACKAGE_kmod-tyfza1-cane-fpga=y
CONFIG_PACKAGE_luci-app-fttr=y
CFG
make defconfig && make -j50
# 产物: bin/targets/rtl9617c/generic/openwrt-rtl9617c-tianyi_tyfza1_2p5g-sysupgrade.itb
```

**发版三闸（缺一不发）**：① 构建日志零 ERROR；② 镜像存在且 SHA 相对上一版变化；③ `.config` 设备 profile 与镜像 DTS 匹配（tyfza1-2p5g）。

**发布规范**：开发机 nginx `:8090`，目录名=北京时间 `YYYY-MM-DD-HH-MM-SS`，随包附 `sha256sums`。

## 安装与升级（lyq 三件套流程摘要）

1. **原厂系统**跑 `rtl9617c-migration-tools` → 浏览器 `http://<光猫IP>:3333/` 先**全量备份分区**（MAC/PON SN/校准/FPGA 密钥都在里面），再刷 `tianyi-tyfza1-2p5g.boot.bin`（逐字节校验 BL2/BL31，先备槽后主槽回读）。
2. 电脑上 `rtl9617c-factory build --model tianyi-tyfza1-2p5g --device mtd4-ubi_device.bin -o tyfza1-factory.bin` 组装本机专属 factory.bin。
3. 网线插**普通 1GE 口**，按住 Reset 上电至流水灯 → `http://192.168.0.1/` Web Failsafe：先整机备份，再刷 factory.bin，再刷 `*-sysupgrade.itb`。
4. 日常升级：LuCI 网页或 `sysupgrade -n /tmp/openwrt-rtl9617c-...-sysupgrade.itb`。
5. 救砖：TTL 串口狂按 `?` → `M` → `F` → XModem 上传 `<board>.fip.bin`。

## 基础配置

首次进入 `http://192.168.1.1/`：ONU 线路协议按自家宽带选 **10G EPON（非对称）或 XG-PON**（激光头物理能力限定，仅此两项），填 LOID/密码/ITU-T SN（留空自动取原厂 factory 值）；WAN VLAN（如 pon0.41）+ PPPoE/桥接；防火墙勾选硬件流量卸载。CPU 默认 **1000 MHz 定频**保稳，体质好的机器可在「系统 → CPU 频率」切动态调频。

## 与上游的差异（本树改动）

- 树本体保持 lyq1996 refactor 基线，**暂未注入本地补丁**（吸收进行中，逐 commit 记录于本分支提交历史）。
- 编译/发布工具链在树外 `artifacts/`（构建脚本、巡检、8090 发布流程），不改上游源码。
- 计划吸收项（参考线）：LeoooChen fttr-rewrite miniolt/P6 成果对拍 cane-fpga 16 槽方案；tyfza1 细节修复逐项比对。

## 致谢与许可

致谢 [lyq1996](https://github.com/lyq1996)（底层基石与刷机三件套）、[crysister](https://github.com/crysister)（双系统与软件包生态）、LazuliKao（openwrt-fttr）、[LeoooChen](https://github.com/LeoooChen)（PonWRT-TYFZA1 与 U-Boot 参考线）、georgica（libv90modem）及恩山社区/QQ 1135293003 全体坛友。

GPL-2.0-only（引用上游 FTTR 组件保留 Apache-2.0/GPL-2.0 原许可）。本树 README 结构套自 LeoooChen PonWRT-TYFZA1 文档模块。
