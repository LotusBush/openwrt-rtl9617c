# LeoooChen → lyq 修复吸收对拍审计（TYFZA1 / RTL9617C）

审计日期：2026-12-07。方法：`git log --no-merges leooo-main -- port/overlay` 全部 32 条含 fix 提交，逐条 `git show` 取核心语义，再在 lyq 树（`sources/openwrt-lyq`，分支 main）grep/读取对应实现。布局映射：`port/overlay/target/linux/rtl9617c/**` → `target/linux/rtl9617c/**`；leooo 单文件驱动在 lyq 重构为 `fe/ pon/ ni/ bosa/` 子树；leooo 的 `rtl_ax_ap` Wi-Fi 驱动在 lyq 不存在（lyq 使用 rtw89 AP 固件 + WFO，`feeds/rtl9617c/rtl9617c-wfo`）。

判定口径：PRESENT=lyq 已有等价逻辑；ABSENT=lyq 缺失且可移植；N/A=LeoooChen 特有架构或 lyq 已用别方案覆盖。优先级=移植价值。

| hash | 标题一句话 | 判定 | 证据 / 移植建议 | 优先级 |
|---|---|---|---|---|
| 2e7d18a263 | port4（2.5G 网口）10/100 Mbps 必须保持 GMII 而非 MII | **ABSENT** | lyq `ni/ni_port.c:293-295 rtl_ni_mac_link_up` 仍为 `speed >= SPEED_1000 ? 0 : 1`，无 port4 例外（leooo 修复为 `lan->port == 4 \|\| speed >= SPEED_1000`）。port4 接 FastEthernet 设备时链路建立但无流量（DHCP 失败）。移植：`rtl_ni_rmw(..., PORT_STATIC_SPEED, port->id == 4 \|\| speed >= SPEED_1000 ? 0 : 1)`；`rtl_ni_is_ge(4)=true`，DTS port@4=lan1/phy_2p5g 走 SGMII PCS，语义一致。风险低 | 高 |
| a23bfe1baa | PON 桥（br-pon）之上的服务 VLAN 也要解析（去掉 bridge_port 直接拒绝） | **ABSENT** | lyq `pon/data/path_data.c:18-26 rtl_pon_itu_service_entry` 保留旧式 `if (!packet->count \|\| netif_is_bridge_port(dev)) return false;`。影响：VLAN 设备挂在 PON 桥上时 PPPoE(IPTV) 服务被判非本地。移植：与 62f25f6f9a 合并取 leooo 终版函数体（见下行），函数签名/调用点在 lyq 完全同名，补丁可干净移植 | 高 |
| 62f25f6f9a | 桥口 PVID 生成 vlan_info 后 deep VLAN 查找停止，需沿 master 二次查找 | **ABSENT** | 同上文件同函数：lyq 无 `netif_is_bridge_port + netdev_master_upper_dev_get_rcu` 回退。移植目标同上（两条一起吸收，取 62f25f6f9a 终版）。风险：仅 service_entry 函数体，接收/发送路径共用，行为兼容 | 高 |
| 2ec68056e5 | flowtable 输出 encap 动作按内→外层序下发（QinQ/PPPoE 线上顺序） | **ABSENT** | leooo 补丁 230 将 `nf_flow_rule_route_common` 循环反转为 `for (i = encap_num-1; i>=0; i--)`；lyq 树中 grep 无 `encap_num - 1`，其 650-netfilter-flowtable-offload-pppoe.patch 修改同一函数且保持正向循环。lyq 有 PPPoE/QinQ 硬件 offload，PPPoE+VLAN 嵌套输出到 PON 时会出现外层/内层颠倒、错选 GEM。移植：在 `target/linux/rtl9617c/patches-6.18/` 新增补丁（建议编号 658-），在 650/654/656 之后应用，同一函数注意上下文重叠 | 高 |
| cd93d96cfb | 驱动回滚/关机生命周期（FE 快照所有权、EPON 先停光 TX、PON shutdown 回调、PCIe 共享模拟电源引用计数） | **ABSENT（部分）** | 4 项中 3 项已在 lyq：FE `rtl_fe_enable_locked` 对未回滚快照先 `rtl_fe_disable_locked`（fe_main.c:3527-3528）；PON `.shutdown = rtl9617c_pon_shutdown`（pon_main.c:407/446）；EPON disable 先 `tx_disable=1` 再清转发（pon/epon/epon.c:226-233）。缺 PCIe lane 共享模拟供电引用计数：lyq `drivers/phy/realtek/phy-taurus-lane.c:287-300` 关机直接 `pwr_v &= ~pwr_en_set_m` 清除共享 ISO_ANA_B 等位，无 leooo 的 `powered_lanes` 位图（lane0/lane1 共享模拟对）。移植目标 phy-taurus-lane.c，需把 leooo 的 supply/analog 位映射到 lyq 寄存器模型；风险中（多 lane 并存热插拔场景） | 中 |
| a2e5d320b9 | 同步已验证修复并修剪诊断（含 mac80211 PS 内存预算补丁 222） | **ABSENT（部分）+ PRESENT（部分）** | 已覆盖：sysctl（lyq `base-files/etc/sysctl.d/30-rtl9617c-net.conf`）、packet-steering.sh。缺失：`222-mac80211-ps-memory-budget.patch`（PS 缓存按 8MiB/STA、16MiB/无线电 的 truesize 预算替代 64 帧上限）在 lyq `package/kernel/mac80211/patches/subsys/` 无对应。移植目标：该 subsys 目录新补丁；移植前先确认 rtw89 AP 固件/WFO 路径下休眠客户端 PS 缓存是否走 mac80211 通用队列（适用性待验证，若适用为真实丢包修复）。rtl_ax_ap/pe-tx-code/monitor.h 部分为专有 N/A | 中 |
| 5afea1d6c3 | 2.5G LAN4 初始化移出启动路径 + QSPI 忙等 | N/A | 10s 启动阻塞源于 leooo xram.c 的 OEM 100×100ms force-down 轮询；lyq 用 phylink + `realtek_hisgmii.c`（wait_ready 上限 1.5s，`phy_read_mmd_poll_timeout(...,2000,1500000)`），无同一 boot-path 结构。QSPI 部分 lyq 已是原子忙等（`spi-taurus-qspi.c:55 readl_poll_timeout_atomic`） | 低 |
| 2fee9229e7 | 双板变体共用同一 TYFZA1 sysupgrade 归档 | N/A | leooo 特有共享归档契约；lyq 每板独立 `fit_check_image/fit_do_upgrade`（base-files/lib/upgrade/platform.sh），无该问题 | 低 |
| 439d26b35e | 四网口映射审计完成 | PRESENT | lyq `dts/rtl9617c-tianyi-tyfza1-2p5g.dts`：port@0→lan4、@1→lan3、@2→lan2、@4→lan1(2500base-x)、port3 未接线；`01_leds` 按板映射 LED_EPHY↔lan；另有 0344980cc4 "5-port L2 mapping" | 低 |
| a1f8705e5b | 两块 TYFZA1 映射到 4 个物理 LAN 网口 | PRESENT | 同上证据（DTS label + 01_leds + 02_network 固定 lan1-4；lan_devs 序与 leooo 终版一致） | 低 |
| 968a06740c | 保持独立 LAN 口并匹配 RTL8221B 超时语义 | N/A | leooo xram 一体驱动 + `rtl8221b-tyfza1.h` 专有；lyq 独立 PHY 驱动 `realtek_hisgmii.c` 已将 HiSGMII enable 失败降级为 `phydev_warn`（:340），attach 不因此失败，语义已覆盖 | 低 |
| 03b4c32be2 | 支持从 alpha 固件直接升级（UBI 迁移脚本） | N/A | leooo 专有 tyfza1-storage.sh/preinit 迁移契约（OEM 回滚卷）；lyq 走标准 FIT/UBI sysupgrade（5e29d00645 修复竞态），无 OEM 双槽卷 | 低 |
| 40217a66ad | 扩大可写 UBI 空间并保留 OEM 回滚 | N/A | 签名双槽 ubi_k/专有启动契约为 LeoooChen 特有；lyq 无对应布局 | 低 |
| b8b0067686 | 0.7.0-alpha：netifd/firewall4 桥拓扑传播补丁 | PRESENT | lyq 已有 `package/network/config/netifd/patches/120-interface-topology.patch` 与 `firewall4/patches/121-interface-topology.patch`（b8eabaf45b）；其余（双板 DTS、rtl_ax_ap Wi-Fi）为 lyq 自有板级/WFO 覆盖 | 低 |
| 3bd1d21e88 | FE 分类器默认 profile 索引是 1024\|(profile<<2) | PRESENT | lyq `fe/fe_main.c:244/350/518` 使用 `FE_CLASSIFIER_BASE(1024) + 4*i`，与修复后寻址一致；fe_cls.c 注释并保证默认 FIB 1024..1039 不被业务规则占用 | 低 |
| 09c26c16ec | Hash AXI/reorder 初始化、TTL/CPU 保留、模板隔离 | PRESENT | lyq `fe/fe_hw.c:618 rtl_fe_cache_start`：AXI_PATCH `\|=0x80000001`(0x3944)、ID1_LIMIT `\|=1`(0x3948)、OUTSTANDING `\|=255`(0x3c80)、MISS_TEMPLATE `0xd0d0`(0x3940，模板失配 CPU bypass)；`fe_main.c:4284 rtl_fe_axi_reorder` 在 admission 前；hkey_id bit217 已入 L3/bridge 掩码（fe_hw.c:448/459）。pe-tx-code 部分 N/A | 低 |
| 65913b80e1 | PON VLAN 重写跨 DMA BUSY 重试（克隆 wire skb、BUSY 释放） | PRESENT | lyq `pon/data/path_data.c:43-76`：`wire=skb_clone(...)`、`ret==NETDEV_TX_BUSY ? kfree(wire) : consume(skb)` 与 leooo 修复逐行等价 | 低 |
| 62d2fcd7ce | GEM 选择在 mapper/IWTP 规则后完成（rank 冲突判定） | PRESENT | lyq `rtl9617c_itu.h:284-317 rtl_itu_path_transmit_vlan` 与修复版逐行等价（`rank<best continue; rank>best selected=0; rtl_itu_path_vlan(3,RTL_EVTO_STAGES,0); conflict?0:selected`） | 低 |
| 54c5e0af31 | 0.4.1：wireless country 默认 + ACS 无 survey 回退 + PON 路径 | PRESENT | country：lyq `board.d/04_wireless` `ucidef_set_country "CN"`；pon-path 部分已由 62d2fcd7ce/65913b80e1 行覆盖（PRESENT）；471-hostapd-acs-no-survey 为 RTL_AX_AP（无 get_survey）特有，rtw89 支持 survey，N/A | 低 |
| 7e52e03ea6 | 引入原生 ITU OMCI 业务路径 | N/A | leooo 初版 ITU 路径集成；lyq 已独立实现完整 ITU 业务路径（`pon/data/path_data.c`、`fe/fe_itu.c`、`rtl9617c_itu.h`、`feeds/rtl9617c/rtl9617c-pon-control/omci`） | 低 |
| 13fb668ed3 | 原生 Wi-Fi 序列与省电所有权、PON/桥生命周期 | N/A | rtl_ax_ap + pe-tx-code 专有；lyq 桥/PON 生命周期为自有实现（fe_bridge.c、660-net-bridge-hardware-flow-learning.patch、WFO 系列补丁） | 低 |
| a106911cb7 | 升级探测不完整时保持固定 TYFZA1 LAN 口 | PRESENT | lyq `board.d/02_network` 固定 `lan1 lan2 lan3 lan4`，无探测式端口列表，问题不存在 | 低 |
| f8d190ad57 | 桥策略变更时撤销同 AP 硬件发夹流 | N/A | lyq `fe/fe_bridge.c:503` 直接拒绝 `data.input == data.output` 的学习——硬件中不存在发夹流，旧流无法产生。若 lyq 将来引入同 AP 硬件发夹 offload，leooo 的策略审计（bridge hairpin 标志、nf hook 独占校验、`rtl9617c_bridge_hairpin_flush`）是必要安全配方 | 低 |
| 7ffbed1fdd | 遵守 OMCI 组播 GEM 与 IPv4 组映射（v5 wire 记录、组变更不闪断） | N/A | lyq 用自有组播架构：omci 侧 Class 281 组语义（`omci/src/mib.rs` 多处），内核侧 L3 组播硬件 offload（f18a3413b1/1a985dc163 `rtl_fe_itu_mcast_downstream`），且 `fe_bridge.c` 拒绝向 `fe->itu_netdev` offload 组播桥流（PPPoE 组播留在软件路径）；leooo 的 RTL_ITU_PATH_V5_BYTES/group_first/last 是 overlay 私有 wire 契约，lyq wire 格式 v4-only | 低 |
| df7e172d20 | 重启 TX BA 前要求新鲜 NI 流量 | N/A | rtl_ax_ap（monitor.h/tx.c）专有；lyq 无 rtl_ax_ap（rtw89 WFO） | 低 |
| 50110ab50c | 在所有权 drain 中消费 TX credit 唤醒 | N/A | 同上 | 低 |
| a7ba6305da | 约束 PE TX 请求并精简宿主队列 | N/A | pe-tx-code.h/qm/rtl_ax_ap 专有（lyq ni_qm.c 为自有实现） | 低 |
| 7198ed1718 | 无线电重载间保持 PE 事件分发 | N/A | rtl_ax_ap（pe-event.h/pci.c）专有 | 低 |
| 7fc118d2d0 | 保持 retirement 进度与 RPQ 诊断次序 | N/A | rtl_ax_ap + PE 固件（pe-tx-code/radio-wd）专有 | 低 |
| d9ae8c4630 | 0.8.2-beta：双板存储 + Wi-Fi 修复 | PRESENT | 内核侧关键项已在 lyq：RX checksum 校验（ni/ni_qm.c:2106 `rtl_ni_rx_csum_valid` 对应 rtl9617c-rx-checksum.h）、sysctl、packet-steering、CPU 频率策略（c3fbfd2d77/5690876d38/086002a045）；存储部分见 40217a66ad 行（N/A）；PE/QM/DFS 内核项为 rtl_ax_ap 配套，N/A | 低 |
| cf24031140 | 新 CPU 配置默认 1000 MHz | PRESENT | lyq `uci-defaults/93-rtl9617c-cpu-default`：`set system.cpu.frequency='1000000'`（086002a045） | 低 |
| 2d0f0a4367 | 无线电 RX 预初始化 + FE flowtable block 绑定 | PRESENT | FE 部分：lyq `fe/fe_main.c:3227-3290 rtl_fe_setup_tc` 与 leooo 修复语义一致（`flow_block_cb_lookup/incref` 容忍 fw4 探测性重复绑定、retired 口绑定、decref 后摘链、bindings 计数）；radio 部分 rtl_ax_ap 专有 N/A | 低 |

## 汇总

- PRESENT（已吸收/等价实现）：cf24031140、3bd1d21e88、09c26c16ec、65913b80e1、62d2fcd7ce、2d0f0a4367(FE)、439d26b35e、a1f8705e5b、a106911cb7、54c5e0af31、b8b0067686、d9ae8c4630(内核关键项)
- ABSENT（建议移植）：2e7d18a263、a23bfe1baa、62f25f6f9a、2ec68056e5（高）；cd93d96cfb(PCIe 模拟供电引用计数)、a2e5d320b9(mac80211 PS 内存预算，适用性待确认)（中）
- N/A（LeoooChen 专有架构/lyq 别方案覆盖）：rtl_ax_ap/pe 固件 Wi-Fi 全系（df7e172d20、50110ab50c、a7ba6305da、7198ed1718、7fc118d2d0、13fb668ed3）、发夹流撤销（f8d190ad57）、OMCI 组播 v5 契约（7ffbed1fdd）、UBI 双槽存储契约（03b4c32be2、40217a66ad）、共享归档（2fee9229e7）、xram 专有 boot-path（5afea1d6c3）、xram/tyfza1 PHY 超时（968a06740c）、ITU 初版（7e52e03ea6）

### ABSENT 且优先级最高的前 5 条
1. **2e7d18a263** — port4 GMII@10/100（lyq ni_port.c rtl_ni_mac_link_up 缺 port4 例外；lan1 接 10/100 设备链路通无流量）
2. **a23bfe1baa** — PON 桥上服务 VLAN 解析（lyq path_data.c 保留 netif_is_bridge_port 直接拒绝）
3. **62f25f6f9a** — 桥口 PVID vlan_info 后沿 master 二次 deep lookup（与 2 同函数，一并移植 leooo 终版）
4. **2ec68056e5** — flowtable encap 内→外层序反转（lyq 650 patch 同函数正向循环；PPPoE+VLAN offload 出 PON 线序错乱）
5. **cd93d96cfb（部分）** — phy-taurus-lane.c 共享模拟供电缺引用计数（power-off 清共享 ISO_ANA_B 位；其余 3 项 lyq 已具备）
