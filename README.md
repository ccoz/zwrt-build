# zwrt-build (`USBWAN` 分支) — ZTE ZXHN G7615AV5 USB 随身 WiFi / 纯路由固件

本分支为 **[ccoz/zwrt-build](https://github.com/ccoz/zwrt-build)** 的 **`USBWAN`** 分支，在 `main` 分支（基于 [vhu231/ZWRT-Mod@77b61fe908](https://github.com/vhu231/ZWRT-Mod/commit/77b61fe9087b5d401528e99970182333b2b6e848)）基础上，专为 **USB 随身 WiFi / 4G & 5G 模块 / 手机 USB 共享 / 有线光猫接入 WAN 口的纯路由场景** 深度优化与精简。

> 如需完整光口 PON 拨号、FTTR 主光猫与 `zmesh` 组网（默认 `192.168.1.1`），请切换至 [`main`](https://github.com/ccoz/zwrt-build/tree/main) 分支。两个分支分区布局完全一致，均支持传统直刷与 BootWeb 统一 UBI，可通过 `sysupgrade -n`（不保留配置）自由互刷。

## 核心增强与优化

### 1. 完整 USB 随身 WiFi / 网卡 / 拨号驱动（18 个内核模块）
- **USB 随身 WiFi / 蜂窝模块 / 手机共享**：`rndis_host`、`cdc_ether`、`cdc_ncm`、`huawei_cdc_ncm`、`cdc_mbim`、`qmi_wwan`、`cdc_eem`、`cdc_subset`、`ipheth` + `usbmuxd`、`usb-modeswitch`（自动切换光驱模式到网卡模式）。
- **USB 有线网卡**：`r8152`（含 `r8152-firmware`，支持 2.5G RTL8156）、`asix`、`ax88179_178a`、`aqc111`。
- **蜂窝拨号协议与驱动**：`uqmi` + `luci-proto-qmi`、`umbim` + `luci-proto-mbim`、`comgt-ncm` + `luci-proto-ncm`、`cdc-acm`、`usb_wwan`、`option`、`usbutils`（`lsusb`）。

### 2. NPU `usb_wan_egress=direct` 硬件加速直出修复
- 编译期直接修改 `package/kernel/linux/modules/zte.mk`，将 ROM 内 `/etc/modules.d/30-zte-npu` 与 `/etc/modules-boot.d/30-zte-npu` 默认写入：
  ```text
  npu vlan_offload=1 usb_wan_egress=direct
  ```
- 彻底解决默认 `loop` 模式下 **Wi-Fi WOE → NPU 硬件流卸载 → USB WAN（`usb0`/`eth1`）触发 `qmg enq_drop` 断流**的问题，无需关闭 `flow_offloading_hw=1` 或 Wi-Fi WOE。

### 3. 纯路由网络、默认 Wi-Fi 6 与精选插件
- **默认管理与设备标识**：LAN IP 为 **`192.168.10.1`**（编译期同步修改 `config_generate` 与 `99-zte-onu-network`），与常见 USB 随身 WiFi / 上级光猫（`192.168.1.1` / `192.168.0.1` / `192.168.100.1`）彻底避开网段冲突；默认主机名 **`ZWRT`**，备注 **`ZWRT by YANG`**。
- **开箱稳态 Wi-Fi 6 默认配置**（`files/etc/hotplug.d/ieee80211/95-zwrt-wifi-init`，仅首次开机生效，不覆盖用户修改）：
  - 国家代码 `CN`，关闭无线信号覆盖密度（`cell_density=0`）。
  - 加密方式为纯 **`WPA2-PSK`（`psk2`）**，默认密码 **`12345678`**（首次登录建议修改密码）。
  - **5G（`ZWRT-5G`）**：默认**开启**，`HE80` 频宽 + 固定非 DFS 信道 `36`。
  - **2.4G（`ZWRT-2.4G`）**：默认**关闭**，`HE20` 频宽 + 信道 `6`（后台一键启用即可直接生效）。
- **默认关闭光口 PON 激光发射**（`pon.config` 设为 `enabled='0'`，保留底层 `zte-pon-tools` 以维持原厂 MAC）。
- **内置应用**：`Design` + `Argon` 主题、预打包离线 Prism 三件套（`mihomo-zxsec` + 精简字体 `MetaCubeXD` + `geoip/geosite-lite`）、**`AdGuardHome`**（`adguardhome` + `luci-app-adguardhome`）、`Tailscale`、`luci-app-zte-sqm`、**`luci-app-zte-audit`**（NPU 行为审计）、**`luci-app-ramfree`**（一键释放内存）、`luci-app-fwupdate`、`WOL`、`TTYD`、基础 USB 存储驱动与 `automount`、`ZRAM lzo-rle`、`br-lan` 组播 `NOTRACK` 优化与 BootWeb 统一 UBI 支持。
- **精简移除**：`luci-app-zte-pon`、FTTR、`zmesh`、`usteer`、WireGuard、Samba4、Diskman、IPTV、DDNS、UPnP、USB 打印 `p910nd`、通用 USB 串口驱动（`ch341`/`cp210x`/`ftdi`）、`WinBox`、`cpufreq` 等。
- **自动镜像验真**：编译完成后由 [`scripts/verify_usbwan_firmware.sh`](scripts/verify_usbwan_firmware.sh) 自动解包校验 18 个 USB `.ko` 模块、`/etc/modules.d/*`、`usb_wan_egress=direct`、`192.168.10.1`、`pon enabled=0`、必需与已裁剪包清单、BootWeb 钩子及 `ROM_WORLD_WRITABLE=0`。

## 触发云编译（USBWAN 分支）

1. 打开 **Actions** → **Build ZWRT Firmware (G7615AV5)** → **Run workflow**。
2. 在 **Use workflow from** 下拉框中选择 **`Branch: USBWAN`**（也可通过命令行执行 `gh workflow run build-zwrt.yml --ref USBWAN`）。
3. 默认参数即可直接编译并发布带 `-usbwan` 后缀的 Release（`configs/g7615av5-usbwan.config` + `vhu231/ZWRT-Mod@77b61fe908` + 离线 Prism 三件套）。

## 刷入与接入 USB 随身 WiFi 快速上手

1. **刷机**：在现有 ZWRT 后台「系统 → 备份与升级」上传 `zwrt-g7615av5-usbwan-squashfs-sysupgrade-*.bin`，建议**取消勾选「保留配置」**（或 SSH 执行 `sysupgrade -n /tmp/<固件>.bin`）。
2. **登录后台**：刷完重启后，访问 **`http://192.168.10.1`**（用户名 `root`，默认无密码）。
3. **接入 USB 随身 WiFi**：
   - 将 USB 随身 WiFi 插入 G7615AV5 的 USB 口，在「网络 → 接口 → 设备」中即可看到自动识别出的 `usb0` 或 `eth1`（亦可通过 `lsusb` / `dmesg` 确认）。
   - 在「网络 → 接口」新建接口 `wan`：协议选 **DHCP 客户端**（若为 QMI/MBIM/NCM 4G/5G 网卡则选对应协议）、设备选 `usb0`（或 `eth1`）、防火墙区域选 **`wan`**，保存并应用即可上网。
   - 如需验证 NPU USB WAN 硬件加速状态，可在 SSH / TTYD 执行：
     ```bash
     cat /sys/module/npu/parameters/usb_wan_egress   # 应输出 direct
     /usr/libexec/zx279133-wan-ports --status        # active= 中应包含 usb0 / eth1
     ```
   - 如需改用 **2.5G 网口（`lan1`）** 接上级光猫作有线 WAN，先在「网络 → 接口 → 设备 → `br-lan`」中取消勾选 `lan1`，再将 `wan` 设备绑定为 `lan1` 即可（同样自动启用 NPU 硬件转发）。
