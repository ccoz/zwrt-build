# zwrt-build — ZTE ZXHN G7615AV5 云编译固件仓库

面向 **中兴 ZTE ZXHN G7615AV5（ZX279133，移动 256 MiB SPI-NAND）** 的 GitHub Actions 自动化云编译仓库，上游基于 [vhu231/ZWRT-Mod](https://github.com/vhu231/ZWRT-Mod)（默认锁定提交 [`77b61fe908`](https://github.com/vhu231/ZWRT-Mod/commit/77b61fe9087b5d401528e99970182333b2b6e848)，与 `vhu231/ZWRT-G7615AV5` 的 `v2026.12.24-77b61fe908` 同源，可在触发工作流时自由切换至 `next` 或任意新提交）。

## 固件特性

- **标准主光猫 / 主路由默认配置**：
  - 保留默认管理地址 **`http://192.168.1.1`**（用户 `root`，默认无密码）。
  - 保留 **IPv6** 与 **MT7916 Wi-Fi 6 WOE 硬件加速**，不强改 2.5G 口 `lan1` 角色，支持光口 PON 拨号与 FTTR 主光猫（默认开启 mini-OLT 与新版 `zmesh` 主路由）。
  - 内置 `ZRAM lzo-rle`、国内高可用 NTP 与 LAN UDP/123 透明校时、以及 `br-lan` SSDP/WSD/mDNS `raw_prerouting NOTRACK` 优化。
  - 所有自定义默认项均带 `sysupgrade` 配置保留检测，不会覆盖用户后续修改。
- **精简实用软件集（[`configs/g7615av5.config`](configs/g7615av5.config)）**：
  - **分流与组网**：`luci-app-prism`（默认预打包离线中兴 BTTL SEC 硬件加速版 `mihomo` 内核 + 精简字体 `MetaCubeXD` 面板 + `geoip-lite.metadb` / `geosite-lite.dat`）、`tailscale`、原生 `WireGuard`（`kmod-wireguard` + `luci-proto-wireguard`）、`luci-app-zte-sqm`。
  - **家庭网络工具**：`luci-app-zte-iptv`、`luci-app-ddns`、`luci-app-upnp`、`luci-app-wol`、`luci-app-usteer`、`luci-app-ttyd`、`luci-app-fwupdate`（默认更新源已指向 `ccoz/zwrt-build`）。
  - **USB 扩展**：`Samba4` + `Diskman` + 自动挂载（ext4 / exFAT / NTFS3 / FAT）、USB 打印服务 `p910nd`（默认关闭，按需在后台启用）、USB 网卡/手机共享、USB 串口驱动。
  - **主题与安全**：保留默认 `Design` + 可选 `Argon`，排除 `WinBox` / `OpenVPN Server` / `Vlmcsd` / 高危 `cpufreq` 等插件，并自动合入上游 CVE 软件包更新。
- **双布局兼容与原生在线更新**：
  - 构建阶段集成 [vhu231/ZWRT-G7615AV5](https://github.com/vhu231/ZWRT-G7615AV5) 的 BootWeb 统一 UBI 支持与 `zte-boot`（同时兼容传统 `16M kernel + 217M ubi` 直刷布局和 BootWeb `185M` 统一 UBI 布局）。
  - GitHub Actions 拉取完整提交历史生成标准 `DISTRIB_REVISION`，Release 固件按 `zwrt-g7615av5-squashfs-sysupgrade-<DISTRIB_REVISION>.bin` 命名，可直接在路由器 LuCI「系统 → 固件在线更新」中检测并更新。

## 如何触发云编译

1. 打开本仓库的 **Actions** → **Build ZWRT Firmware (G7615AV5)** → 点击 **Run workflow**。
2. 按需调整参数：
   - `zwrt_mod_ref`：默认 `77b61fe9087b5d401528e99970182333b2b6e848`；如需跟进上游最新代码可填 `next` 或目标提交 SHA。
   - `config_file`：默认 `configs/g7615av5.config`。
   - `bundle_prism`：是否预打包离线 Prism 三件套（默认 `true`）。
   - `build_initramfs`：是否额外编译过渡内存镜像 `initramfs.itb`（默认 `false`）。
   - `enable_ccache`：开启 `dl/`、`ccache` 与工具链缓存，后续编译大幅提速（默认 `true`）。
   - `publish_release`：编译完成后自动发布至 [Releases](https://github.com/ccoz/zwrt-build/releases)（默认 `true`）。

## 已刷 ZWRT 设备升级说明

- **首次从本仓库切入（或从旧版 `zte-meshd` 切换）**：
  1. 备份当前配置，记下 PON SN / LOID、宽带账号与 Wi-Fi 设置。
  2. 下载 Release 中的 `zwrt-g7615av5-squashfs-sysupgrade-*.bin`，在 LuCI「系统 → 备份与升级」上传并**建议取消勾选「保留配置」**（或 SSH 执行 `sysupgrade -n /tmp/<固件>.bin`）。
- **后续同分支升级**：直接在路由器后台「系统 → 固件在线更新」一键检查并更新即可。

## 目录结构

```text
.
├── .github/workflows/build-zwrt.yml                       # GitHub Actions 云编译与 Release 发布
├── configs/g7615av5.config                                # G7615AV5 精简实用版 .config
└── files/
    ├── etc/banner                                         # SSH 登录 Banner
    ├── etc/uci-defaults/
    │   ├── 80-zwrt-zmesh-edition                          # 默认 zmesh Full 主路由模式
    │   ├── 95-zwrt-tuning                                 # ZRAM lzo-rle、国内 NTP 与 LAN NTP 重定向
    │   ├── 98-zwrt-fttr-master                            # 默认开启 FTTR mini-OLT
    │   └── 99-zwrt-build-defaults                         # 时区、fwupdate 源与 Prism 默认参数
    └── usr/share/nftables.d/chain-post/raw_prerouting/
        └── 20-lan-multicast-notrack.nft                   # br-lan 组播免连接跟踪优化
```

## 致谢

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT) — 中兴 ZX279133 平台与 ZFP V4.0 硬件加速底座
- [vhu231/ZWRT-Mod](https://github.com/vhu231/ZWRT-Mod) & [vhu231/ZWRT-G7615AV5](https://github.com/vhu231/ZWRT-G7615AV5) — FTTR / `zmesh` / BootWeb 适配与刷机工具链
- [oxkearss/my-zwrt-build](https://github.com/oxkearss/my-zwrt-build) — 精简插件配置与离线 Prism 预打包思路参考
