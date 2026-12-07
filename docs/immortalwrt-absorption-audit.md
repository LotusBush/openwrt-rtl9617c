# crysister/rtl9617c-immortalwrt 吸收对拍审计报告

- 日期：2026-12-07
- 审计源：`/home/work/tmp/rtl9617c-audit/immortalwrt`（分支 master，90 提交，blob:none 克隆）
- 对拍目标：`/home/work/openwrt-rtl9617c/sources/openwrt-lyq`（lyq1996 refactor 原生 target 树，HEAD `b414f21451`）
- 方法：①标题逐条对拍（90 条中 54 条在 lyq 树有同名提交，逐条比对 diff stat 与关键新增符号）；②对 36 条 NOMATCH 提交提取 diff 新增行特征 token（snake_case 标识符/宏/新增文件名），在目标树 `target/linux/rtl9617c`、`feeds/rtl9617c`、`package`、`target/root` 全量 grep 取证（FOUND/TOKENS 比率），低比率与任务指定条目逐条人工读 diff。
- 判定口径：PRESENT=目标树已有等价逻辑（给出文件:行或比率证据）；ABSENT=缺失且可移植（给出目标路径+依赖）；N/A=ImmortalWrt 特有生态/无代码路径/被系列内终态提交覆盖。

## 汇总

- PRESENT：79 条
- ABSENT：7 条（板型三提交 + e6b61af + ed1280d + cf8a2b3 之 120-netifd 子项 + c091284/c2996b2 合项）
- N/A：4 条（ffc1fb5、2433df0、08da7e3、79f59d5）

## 判定表（按时间序，旧→新）

| hash | 日期 | 作者 | 一句话 | 判定 | 证据/移植建议 | 优先级 |
|---|---|---|---|---|---|---|
| ffc1fb5 | 2026-11-24 | crysister | Import ImmortalWrt master(6003f6b8c3) 基底 | N/A | ImmortalWrt 基底快照；lyq 树为 OpenWrt master 基，基底生态（apk/i18n/软件包集）整体不对拍 | - |
| cf8a2b3 | 2026-11-24 | crysister | kernel 6.18→6.18.64 + netifd/firewall4 拓扑补丁 | **ABSENT(部分)** | 6.18.64 PRESENT（目标 `target/linux/generic/kernel-6.18:2` 即 6.18.64 hash）；`121-interface-topology.patch` PRESENT（目标 firewall4/patches 同名同作者）；**120-netifd-lower-devices ABSENT**：fw4.uc `resolve_lower_devices` 增加 `devstatus[devname]?.type` 回退与 `8021q/8021ad` case，目标 fw4.uc 无此效果。移植：加 `package/network/config/firewall4/patches/120-netifd-lower-devices.patch`（目标 120 号位空闲）。删除的 ImmortalWrt 专属 backport 属 N/A | 高(子项) |
| 2433df0 | 2026-11-24 | crysister | overlay 树 bootstrap（target+驱动+pon-control） | N/A | lyq 树为原生 target 谱系，overlay 骨架不可移植；驱动代码同源（token 取证 FOUND 21/60 为骨架布局差异所致） | - |
| 8373060 | 2026-11-24 | crysister | pon-control 解耦到外部 feed | PRESENT | 目标 `feeds/rtl9617c/rtl9617c-pon-control` 已存在 | - |
| fb88c93 | 2026-11-24 | crysister | 4 队列 RX RSS、SG TX/TSO、MDIO/CPLL/pstore 稳定性 | PRESENT | 57/60 token 命中目标驱动树 | - |
| 08da7e3 | 2026-11-24 | crysister | 删除 host 测试脚本与多余文档 | N/A | 被删文件目标树从未存在 | - |
| 48f506b | 2026-11-24 | crysister | ni_l2fe GE LAN L3FE bypass drop + 4 队列 RPS bounce | PRESENT | 22/22 token 全命中 | - |
| 7513015 | 2026-11-24 | crysister | L3QM LAN deep queue 全 GE/2.5G 启用 | PRESENT | 18/18 token 全命中 | - |
| 01cc6aa | 2026-11-25 | crysister | flowtable work-lifetime UAF + FE O(N²) 锁争用 | PRESENT | 58/60；对应目标 `patches-6.18/655-netfilter-flowtable-work-lifetime.patch` | - |
| a4b9a8d | 2026-11-25 | crysister | skb->priority 用于 EPON/NI CPU TX VoQ | PRESENT | 9/9 | - |
| 33565c3 | 2026-11-25 | crysister | NI 通用 RCU TX offload hook + DMA reset notifier | PRESENT | 41/42 | - |
| f5a182c | 2026-11-25 | crysister | L3TE policer 全局门 + FE hostpol 绑定同步 | PRESENT | 60/60 | - |
| 94c5282 | 2026-11-25 | crysister | VSFC 启用、L3TE WRED/ECN 校准、DoS drop/disarm 修复 | PRESENT | 60/60 | - |
| de4b33e | 2026-11-25 | crysister | 硬件 ECN、组播复制 offload、policer 清理 | PRESENT | 56/60 | - |
| a96d019 | 2026-11-26 | crysister | GPHY/NI loopback + NAPT6 头注释 | PRESENT | 22/24 | - |
| 97f4120 | 2026-11-26 | crysister | DS-Lite/6RD/L2TPv2/PPTP 隧道 offload 完成 | PRESENT | 55/60；目标 `patches-6.18/654`、`656` 存在 | - |
| 17e3cdd | 2026-11-26 | crysister | Taurus PCIe、coherent ATU、USB3、tyfza1 DTS 同步 | PRESENT | 59/60 | - |
| 650a1dc | 2026-11-26 | crysister | rtw89 AP 固件、mac80211 补丁、RTL8192XB RF 校准同步 | PRESENT | 55/60（目标 patches/rtl 104/105/120-122） | - |
| 67787a0 | 2026-11-26 | crysister | L2TP/PPTP offload IPv6 邻居查找 CONFIG_IPV6 守卫 | PRESENT | 目标 `patches-6.18/654-netfilter-flowtable-offload-l2tp-pptp.patch` 含 4 处 `IS_ENABLED(CONFIG_IPV6)` | - |
| ec760d0 | 2026-11-26 | crysister | rtw89 6GHz teardown devm_kfree 修复(79b6a451b6) | PRESENT | 5/6 | - |
| 8977e1f | 2026-11-27 | lyq1996 | 阻止 AP 固件锁死 MACID 睡眠 | PRESENT | 34/35 | - |
| 1dda4aa | 2026-11-27 | lyq1996 | rtw89 multi-BSS/txpower/SER L2/ACS/flush-beacon 超时 | PRESENT | 57/60（目标 patches 101/103/131 系） | - |
| de91832 | 2026-11-27 | lyq1996 | 移除 TYFZA1 交换 LAN 口 nvmem-cells | PRESENT | 目标 tyfza1-2p5g.dts port@0..3 内 0 处 nvmem-cells | - |
| 08bb798 | 2026-11-28 | crysister | 默认 QoS 包切换 luci-app-rtl9617c-qos-v2 | PRESENT | 目标 `image/Makefile:26` 含 qos-v2 | - |
| dd1c6ec | 2026-11-28 | crysister | KASAN/lockdep/DMA/UBSAN/CPLL/VSFC 稳定性 | PRESENT | 53/60 | - |
| 48acf11 | 2026-11-28 | crysister | hostpol SA ingress 流绑定 ingress POL1 + 跨端优先级 | PRESENT | 15/15 | - |
| 8dadea8 | 2026-11-28 | crysister | NI guarded zero-copy TX slot idle 排空（止 1kHz timer spin） | PRESENT | 8/8；cb4ea28 从上游同步同源修复 | - |
| b0ca439 | 2026-11-29 | crysister | L3TE POL2 硬件审计组 + per-app 限速校准 | PRESENT | 60/60 | - |
| 5f1d9b9 | 2026-11-29 | crysister | 解锁 PE direct RX/L3 CLS-PIE/L2 安全/VXLAN/crypto/跨速 DeepQ | PRESENT | 60/60 | - |
| f9f81ea | 2026-11-29 | crysister | rpcd exec timeout 提至 300s（web sysupgrade） | PRESENT | 目标 `base-files/etc/uci-defaults/99-rtl9617c-rpcd-timeout:5`（=目标 4e0e3b2a0a） | - |
| 410d43d | 2026-11-29 | crysister | TYFZA1 realtek,uni-ports 修正为 <4 2 1 0> | PRESENT | 目标 tyfza1-2p5g.dts:293 `<4 2 1 0>` | - |
| 77d5d2e | 2026-11-30 | crysister | Dual-PE Wi-Fi Offload(WFO) + AX3000 数据面调优 | PRESENT(终态) | 目标 `patches/rtl/132-wifi-rtw89-rtl9617c-wfo.patch` + `feeds/rtl9617c/rtl9617c-wfo`；其携带的 613/743/745/747/748/750 实验补丁在两树终态均删除（目标 patches-6.18 无 74x/75x，41/60 比率缺口即这些已删文件名） | - |
| 2df0f8a | 2026-11-30 | crysister | WFO 解耦为薄 rtw89 注册 ABI + 独立 kmod | PRESENT | 57/60；`feeds/rtl9617c/rtl9617c-wfo` 独立包存在 | - |
| a2d7b13 | 2026-11-30 | crysister | 8192xbe factory xtal_cap 修正 + RFE54 AP TX 功率 | PRESENT | 20/22（patches 105/121） | - |
| f76cb6a | 2026-12-01 | crysister | wiphy/channel max TX 功率封顶至 AP by-rate 上限 | PRESENT | 48/49（=目标 patches 131 系） | - |
| 4a05cc8 | 2026-12-01 | crysister | mtd spinand 支持 GSTO GSS02GSAK1 | PRESENT | 59/60；目标 `patches-6.18/402-mtd-spinand-gsto.patch` | - |
| cb4ea28 | 2026-12-01 | crysister | 同步 NI timer wakeup 修复 + direct CPLL DVFS（上游） | PRESENT | 34/35 | - |
| 59242f7 | 2026-12-01 | crysister | rtl_ni_qm_wifi_radio_pool_init -Wformat 修复 | PRESENT | 4/4 | - |
| 38b2a4a | 2026-12-01 | crysister | TYFZA1 Cane 2.5G FTTR FPGA 口 + SerDes 隔离 + 5 口 L2 | PRESENT | 57/60（=目标 0344980cc4） | - |
| 14e7c17 | 2026-12-01 | crysister | Port 6 HSGMII SerDes 模式 + XGE6 resync（Pango/Cane） | PRESENT | 59/60（=目标 e72200528c） | - |
| 79f59d5 | 2026-12-02 | lyq1996 | ip_finish_output2 读 sk_type 前查 sk_fullsock | N/A | 仅修改 `patches-6.18/750-rtl9617c-bridge-ipv4-udp-neigh-egress.patch`，该补丁被同系列 12742ae 删除；目标树无 750 补丁，无代码路径 | - |
| 531a4c1 | 2026-12-02 | lyq1996 | WFO host RX 跨投递持久化 rx_desc_info | PRESENT | 目标 132 补丁 `wfo->rx_desc_info`：字段声明(:644)、memset(:830)、desc_info 引用(:1132) | - |
| a85565b | 2026-12-02 | crysister | flowtable 快速路径去 L2 padding + orphan skb | PRESENT | 45/46（=目标 c8005afd1e；`patches-6.18/657-netfilter-flowtable-trim-l2-padding.patch`） | - |
| ad67a9d | 2026-12-02 | crysister | TYFZA1 暴露 factory fpga-ciphertext@4c00 nvmem cell | PRESENT | 目标 tyfza1-2p5g.dts:386-429（=目标 82b78fab99） | - |
| 3669195 | 2026-12-02 | crysister | 默认 feed 应用纳入 zh-cn LuCI i18n | PRESENT | 目标 `image/Makefile:31-32`（=目标 126addc8dc） | - |
| 2c8f527 | 2026-12-02 | crysister | TYFZA1 Wi-Fi/WPS/Reset 实体键对齐 stock 行为 | PRESENT | 42/43（=目标 1dbf935e48） | - |
| c44fb02 | 2026-12-02 | crysister | LED 静默切换加固 + mid-WPS LED 恢复 | PRESENT | 6/6（=目标 9d0cf0f401） | - |
| bc36051 | 2026-12-03 | crysister | AX WFO PPDU_STAT mac_id 归属修复 | PRESENT | 32/33（=目标 7c5ddb6026） | - |
| f1696e7 | 2026-12-03 | crysister | rtw89 WFO unbind RCU 竞态 + NI Wi-Fi VP DMA detach 排空 | PRESENT | 23/24（=目标 92e9b473f4） | - |
| 8b10f3c | 2026-12-03 | crysister | WFO fallback A-MSDU checksum + 延迟 STA re-attach | PRESENT | 24/25（=目标 3753a4e993） | - |
| 4033e5b | 2026-12-03 | crysister | WFO offloaded RX rate 同步 + 过滤 legacy 控制速率 | PRESENT | 58/60（=目标 19215f3a2b） | - |
| dc10539 | 2026-12-03 | crysister | multi-AP+STA WFO flush/IPS/STA VIF hooks | PRESENT | 18/19（=目标 e567d669e5） | - |
| 98fc1d2 | 2026-12-03 | crysister | DISABLE_KEY 期间 WFO active 跳过全局 mac_flush_txq | PRESENT | 目标 132 补丁 :377-378 `if (!rtw89_wfo_active(rtwdev)) rtw89_mac_flush_txq(...)` | - |
| 66a236a | 2026-12-03 | crysister | PT1500-H10/H01 DTS 拆分 + native FXS 音频特性 | PRESENT | 目标 `dts/rtl9617c-pt1500.dtsi` + `-pt1500-h10-2p5g.dts`(:16 fxs0 trigger,:20 &fxs)/`-h01-2p5g.dts`；Makefile audio-support（=目标系列已吸收） | - |
| 12b083e | 2026-12-03 | crysister | 硬件 port shaper + 8-VoQ ETS 级联共存 | PRESENT | 60/60（=目标 36db898fbc） | - |
| ba3674c | 2026-12-03 | crysister | XGTC 恢复升级停滞 + XGPON/XGS-PON 自恢复 | PRESENT | 46/46（=目标 e4513a216c） | - |
| c091284 | 2026-12-03 | crysister | firstboot 注释上游 apk distfeeds（targets/rtl9617c、video） | ABSENT(合项) | 目标 `base-files/etc/uci-defaults/` 无 `98-rtl9617c-apk-distfeeds`（现有 93/97/99）。移植：新建 98 号 uci-defaults；前提为构建启用 apk 签名分发，opkg-only 场景无收益 | 低-中 |
| ecd7d9d | 2026-12-04 | crysister | firstboot CPU 固定 1000MHz userspace 策略 | PRESENT | 目标 `uci-defaults/93-rtl9617c-cpu-default`（=目标 086002a045） | - |
| 1c9d7fd | 2026-12-04 | crysister | clk/dts 同 PLL DVFS + 仅换 PLL 时守 CPLL + 500MHz OPP + idle PE mux 隔离 FPLL | PRESENT | 30/31；目标 `dts/rtk-taurus.dtsi:76 opp-500000000` | - |
| 41b1e7e | 2026-12-04 | crysister | /etc/init.d/network restart 冻结 + 硬件看门狗复位(#2) | PRESENT | 53/54（=目标 6740631a6c） | - |
| 02702a8 | 2026-12-04 | crysister | L3 IPv4/IPv6 组播硬件 offload + L2FE DPB mcgid 保持 | PRESENT | 58/60（=目标 f18a3413b1） | - |
| 2498ca1 | 2026-12-04 | oenhu | Youhua PT1570-H10-CU 2.5G 板支持 | PRESENT | 目标 `dts/rtl9617c-pt1570-h10-cu.dts`（=目标 3cdb27e788） | - |
| ddc2ddf | 2026-12-05 | lyq1996 | flow offload helpers 对缺失 dev 加守卫 | PRESENT | 4/6（=目标 6abb02d28d） | - |
| bdb9f26 | 2026-12-05 | lyq1996 | rtw89 可选 DT AP LED + 保留板级 XTAL 设置 | PRESENT | 28/32（=目标 6d3f9b8b70；patch 130） | - |
| 0ece6d8 | 2026-12-05 | crysister | L3FE_PP L3 长度解析错误转发 + XGE6 PFC 寄存器偏移修正 | PRESENT | 21/21（=目标 f8feb9114c） | - |
| c66443a | 2026-12-05 | crysister | DEVICE_PACKAGES 纳入 proxy/TPROXY/TUN/diag kmods + omcproxy | PRESENT | 目标 `image/Makefile:25,40`（omcproxy/kmod-nft-tproxy/kmod-tun/inet-diag；=目标 fa275bac3c） | - |
| 19ca3f1 | 2026-12-05 | crysister | PON SerDes PSDS_POWER 泄漏 + reset-gated 寄存器中断修复(#2,#4) | PRESENT | 52/60（=目标 f41f1d25e8） | - |
| 8419951 | 2026-12-05 | crysister | MDIO PER_MDIO_CFG 编程为 2.5MHz（替代 U-Boot 15kHz） | PRESENT | 24/25（=目标 805af392de） | - |
| d7eb04d | 2026-12-05 | crysister | Dropbear bridge 锁死防护 + FIT/UBI sysupgrade 竞态 | PRESENT | 18/25（=目标 5e29d00645；`uci-defaults/97-rtl9617c-dropbear-bridge-safe`） | - |
| 08fb4e0 | 2026-12-05 | crysister | omcproxy 双 VLAN igmp_uplink + WRONGVIF 恢复 + 弹性 init | PRESENT | 59/60（=目标 ef47f00d46） | - |
| a381cbf | 2026-12-05 | crysister | 组播 MDB 过滤、per-bridge 作用域、ITU-PON mcast GEM L3 offload | PRESENT | 54/57（=目标 1a985dc163） | - |
| c2996b2 | 2026-12-05 | crysister | firstboot 注释 rtl9617c 外部 feed 的 apk distfeed 404 项 | ABSENT(合项) | 同 c091284：目标缺 `98-rtl9617c-apk-distfeeds`。两提交合并为一次移植 | 低-中 |
| 324f59d | 2026-12-05 | crysister | PON 硬件 MIB + L3FE per-interface 统计 | PRESENT | 57/60（=目标 b2c78fb3cd） | - |
| ed1280d | 2026-12-06 | crysister | factory PON 身份字段 nvmem + sysfs 暴露 | **ABSENT** | 目标 `pon/` 驱动 grep `pon-vendor-id/oam_model/equipment_id/omcc_version` 0 命中；pt1500.dtsi/pt1570-h10-cu/tyfza1-2p5g 三 DTS 均缺 0x1050-0x10e0 六个 nvmem cell。移植：目标 dts/ 同名文件加 cell + `pon_main.c`(+62 行 sysfs RO 属性，未编程 0xFF/0x00 报空串)。无新增依赖 | 高 |
| 6471296 | 2026-12-06 | crysister | mac80211 rtw89 补丁系列 100..132 对齐 + .orig 清理 + 105 EPROBE_DEFER 修复 | PRESENT | 目标 `patches/rtl/` 已是 100-132 干净编号（132=wfo）；目标 log 含 6b42742088/a551e0c864/19618aeaef（.orig 清理/AP 固件变体刷新，即 6471296 引用的三个上游提交）；105 含 EPROBE_DEFER | - |
| e6b61af | 2026-12-06 | crysister | TYFZA1 2p5g 启用 PEF31001 native FXS | **ABSENT** | 目标 `rtl9617c-tianyi-tyfza1-2p5g.dts` 无 `&fxs`（pef31001 零命中）；`btn_led`(KEY_LIGHTS_TOGGLE, dts:147) 未删（与 voip_spi GPIO_200..203 冲突源）；`image/Makefile` tyfza1_2p5g 无 fxs 包。移植：dts 加 `&fxs{realtek,slic-type="pef31001"; reset-gpios=<&gpio_bank3 2 ACTIVE_LOW>; status="okay"}` + LED_FXS `fxs0` trigger + 删 btn_led + Makefile 加 audio-support/kmod-rtl9617c-fxs/rtl9617c-fxs-tools/luci-app-rtl9617c-fxs/luci-i18n-zh-cn；kmod 已在 `feeds/rtl9617c/rtl9617c-fxs` | 高 |
| 4747473 | 2026-12-06 | xcc360 | Youhua PT1570-R10 (4GE) 板支持 | PRESENT | 57/60；目标 `dts/rtl9617c-pt1570-r10-4ge.dts`（=目标 6334e3462e） | - |
| 6039b69 | 2026-12-06 | lyq1996 | pt1570-r10 镜像构建修复 + DTS/upgrade 清理 + 删 133 补丁 | PRESENT | =目标 4b32a94235；目标 patches/rtl 无 133（终态一致） | - |
| 32be705 | 2026-12-06 | lyq1996 | fe bridge aging 重构 + per-port/MAC flush | PRESENT | 57/57（=目标 0265438294） | - |
| 22eb2a5 | 2026-12-06 | lyq1996 | set_channel 应用 AP-FW TX 功率限制旁路 | PRESENT | 18/19（=目标 70a945a997） | - |
| a7ab779 | 2026-12-06 | lyq1996 | 删除 rtl9617c TCP ACK coalesce 补丁(613) | PRESENT | =目标 b19728897c；目标 patches/rtl 无 613（终态一致） | - |
| a8d102c | 2026-12-06 | lyq1996 | wifi_miss 迁至 skb_ext + 删 743/746/751 | PRESENT | 14/18（=目标 de2f47f4af；`include/linux/soc/realtek/rtl9617c-bridge.h` 含 wifi_miss，`patches-6.18/664-net-skbuff-rtl9617c-bridge-extension.patch` 为 skb ext 载体；74x/751 已删） | - |
| b7f5b76 | 2026-12-06 | lyq1996 | qm 从 DT 读 WFO radio layout + PT1570 启用 WFO | PRESENT | 10/16（=目标 342e346caa；目标 ni_qm.c:540 `of_property_read_u32 "realtek,wifi-wfo-radios"`，pt1570-h10-cu/pt1570-r10 dts 已带该属性） | - |
| a4e5249 | 2026-12-06 | lyq1996 | fe 在 neigh/FDB 更新时失效 Wi-Fi L3 流 | PRESENT | 47/47（=目标 3a680ec154） | - |
| be3ad2b | 2026-12-06 | lyq1996 | ni wifi drain 超时后干净释放端口 | PRESENT | 2/4（=目标 023574b2bd，stat 一致：ni_wifi.c/rtl9617c-wifi.c） | - |
| 12742ae | 2026-12-06 | lyq1996 | 删除实验性 UDP 与 bridge datapath 补丁(743-750) | PRESENT | =目标 e873b33649；目标 patches-6.18 无 743/746/748/750 | - |
| a1aca58 | 2026-12-06 | lyq1996 | wfo: backend 重注册时 replay 活跃 STA | PRESENT | 17/18（=目标 870094d323，diff stat 逐行一致） | - |
| 1a0927d | 2026-12-07 | crysister | 新增 Tianyi TYFZA1 4GE (FPGA) 板 | **ABSENT** | 目标 dts/ 无 `rtl9617c-tianyi-tyfza1-4ge.dts`（481 行新文件），image/Makefile、02_network、platform.sh 均无 `tianyi,tyfza1-4ge`。要点：4×内置 GbE PHY(port@3..0→lan1..4, PORT_REMAPPING=03,02,01,00)、无 RTL8221B、保留 port@6/serdes_p6 + SPI+MDIO cane-fpga、uni-ports `<3 2 1 0>`、PEF31001 FXS、PON nvmem 扩展 | 高 |
| e4a4e15 | 2026-12-07 | crysister | 新增 Tianyi TYFZA1 2.5G ASIC (UMM1001M) 板 | **ABSENT** | 目标 dts/ 无 `rtl9617c-tianyi-tyfza1-2p5g-asic.dts`（499 行）。与我方 2p5g.dts 关键差异：compatible/model 更名 `-2p5g-asic`；V1.0.5 ASIC PCB 12-LED 全图迁 gpio_bank0（EPHY0..3 反序 lan1=LED_EPHY3…lan4=LED_EPHY0，新增 LED_USB0 bank0-7 高有效主 USB 灯，wps/power/internet 引脚全部重映射）；cane-fpga 改 MDIO-only@0x0f（去 reg/SPI，保 GPIO_006/007 给 USB LED）；&fxs pef31001 + 删 btn_led；PON 增 6 个身份 nvmem cell；删 `realtek,wifi-wfo-radios=<2>`。配套 board.d 01/02/04、platform.sh、image Device 条目 | 高 |
| a2fdb9b | 2026-12-07 | crysister | 新增 Tianyi TYFZA1 4GE ASIC (UMM1001M) 板 | **ABSENT** | 目标 dts/ 无 `rtl9617c-tianyi-tyfza1-4ge-asic.dts`（486 行）。= 2p5g-asic 的 4GE 形态：去 RTL8221B(phy_2p5g@7) 改 4 内置 PHY、uni-ports `<3 2 1 0>`、ASIC LED 图、MDIO-only cane、FXS、PON nvmem | 高 |

## ABSENT 移植说明（依赖与风险）

1. **TYFZA1 板型三提交（e4a4e15/a2fdb9b/1a0927d）**
   - 目标：`target/linux/rtl9617c/dts/` 三个新 DTS + `image/Makefile` 三个 Device 条目 + `base-files/etc/board.d/{01_leds,02_network,04_wireless}` + `lib/upgrade/platform.sh` 枚举。
   - **必改依赖**：提交中的 `ni_qm.c` `rtl_ni_qm_has_wifi_wfo()` compatible 硬编码 hunk 在目标树**必须丢弃**——目标已由 342e346caa（=iw b7f5b76）改为 DT 驱动（`ni_qm.c:540` 读 `realtek,wifi-wfo-radios`）。iw 新 DTS 删掉了该属性，移植进目标树时须在三个新 DTS 的 `&qm` 节点**补回 `realtek,wifi-wfo-radios = <2>;`**，否则新板 WFO 静默禁用。
   - 依赖：ed1280d 的 6 个 PON nvmem cell（新 DTS 直接引用 `pon_vendor_id` 等）与 FXS/`rtl9617c-fxs` 包（目标 feeds 已有）；cane-fpga MDIO-only 节点已被目标 `feeds/rtl9617c/openwrt-fttr/tyfza1-cane-fpga/src/cane-fpga.c:770`（mdio-bus phandle）支持，无需驱动改动。
   - 风险：LED/按钮 GPIO 映射声称以 stock FIT fdt@1 + board_init.sh 核对（V1.0.5+ ASIC PCB），上机前建议按 stock DTB 复核，避免与 voip_spi/USB 引脚冲突重演。
2. **e6b61af（TYFZA1 2p5g FXS）**：见表格行；kmod/i18n 均已在 feeds，纯板级启用。btn_led 删除与 FXS 启用绑定（GPIO_200..203 冲突），移植时勿只加 &fxs 不删 btn_led。
3. **ed1280d（PON 身份 nvmem+sysfs）**：DTS 侧 3 个目标文件同名存在，cell 偏移 0x1050/0x1060/0x1070/0x1090/0x10b0/0x10d0 直接对位；pon 驱动 62 行 sysfs 为新增只读属性，无锁定风险。板型三提交引用这些 cell，建议**先于/随板提交**移植。
4. **cf8a2b3 之 120-netifd-lower-devices**：目标 `package/network/config/firewall4/patches/` 现占用 001/121，120 号空闲；与 b414f21451 已吸收的「PON bridge service VLAN deep lookup」互补（同作者 Leooo 系列），VLAN 下层设备解析在无 sysfs DEVTYPE 的接口上回退 netifd class。低风险（fw4.uc 局部）。
5. **c091284+c2996b2（apk distfeeds 注释）**：仅当目标树发布 apk 签名 feed 时有意义；新建 `98-rtl9617c-apk-distfeeds`（98 号空闲）。opkg-only 构建 N-A，列低-中。

## 我们树已有但方向不同的项

1. **WFO 板级检测机制**：iw 在 `ni_qm.c` 用 `of_machine_is_compatible()` 硬编码板 compatible 列表（rtl_ni_qm_has_wifi_wfo）；我们树 342e346caa 已改为 DT 属性 `realtek,wifi-wfo-radios`（ni_qm.c:540，带越界钳制）。板型提交的 ni_qm hunk 移植时丢弃，语义由 DTS 属性承载。
2. **WFO 补丁编号**：iw 曾长期用 `106-wifi-rtw89-rtl9617c-wfo.patch`，6471296 才对齐到 100..132；我们树原生即 132。同理 98fc1d2/531a4c1 在 iw 打 106、在我们树落 132，效果逐行核对一致。
3. **实验性 datapath 系列**：iw 中段的 613(TCP ACK coalesce)、743/745/746/747/748/750(UDP/bridge neigh egress)、751、133(AP-FW txpwr reapply) 由 12742ae/a7ab779/6039b69 在终态删除；我们树从未引入（patches-6.18 与 patches/rtl 均无），79f59d5（对 750 的修复）因此判 N/A。
4. **ImmortalWrt 生态项已被我们吸收**：zh-cn i18n(3669195)、qos-v2(08bb798)、rpcd 300s(f9f81ea)、dropbear/FIT-UBI 竞态(d7eb04d)、CPU 1000MHz(ecd7d9d)、6.18.64 与 firewall4 121 拓扑补丁(cf8a2b3 主体)——这些不是 ImmortalWrt 基底特性，是同源工作，我们树以自有 uci-defaults 命名（93/97/99）落地。
5. **树形布局**：iw 为 overlay(2433df0 bootstrap)+ImmortalWrt 基；我们树为 lyq 原生 target 谱系。好在 `target/linux/rtl9617c/{dts,files-6.18,patches-6.18,base-files,image}` 与 mac80211 `patches/rtl` 路径同构，移植无需路径重写；iw 树 patches-6.18 无 series 文件问题（我们树同样按编号直接应用）。

## 摘要（ABSENT 高优先）

1. e4a4e15 — TYFZA1 2.5G ASIC (UMM1001M) 新板（DTS+board.d+platform.sh+image Device）
2. a2fdb9b — TYFZA1 4GE ASIC 新板
3. 1a0927d — TYFZA1 4GE FPGA 新板
4. ed1280d — PON factory 身份字段 nvmem(3×DTS)+sysfs（板提交的前置依赖）
5. e6b61af — TYFZA1 2p5g PEF31001 原生 FXS 启用（&fxs+删 btn_led+fxs 包）
6. cf8a2b3[120-netifd-lower-devices] — firewall4 fw4.uc VLAN lower-devices netifd class 回退（8021q/8021ad case）
7. c091284+c2996b2 — 98-rtl9617c-apk-distfeeds firstboot 注释（低-中，仅 apk 分发场景）

移植板提交时必改：新 DTS 的 `&qm` 补 `realtek,wifi-wfo-radios = <2>;`，丢弃 ni_qm compatible hunk。
