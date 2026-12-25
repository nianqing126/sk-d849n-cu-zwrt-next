# Skyworth SK-D849N CU（中国联通）ZWRT 固件构建仓库

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) `next` 分支（Linux 7.3.7），为 **创维 SK-D849N CU（中国联通版，`vid=2` / `TDY09`）** 云编译 ZWRT 固件。

**分区方案采用上游源码默认大分区** `skyworth_sk-d849n-cu`（`zte-xgpon-onu-nand-ubi`）：
`22 MiB kernel @ 0x00200000` + `224 MiB dynamic UBI @ 0x02000000`，**不覆盖上游 DTS / mk / 分区表**。

**默认 LAN IP：`192.168.40.1/24`**（DHCP `192.168.40.100-249`），由 `99-zz-sk-d849n-cu-network` 在首次启动时设置。

---

## 沿用 SK-D847N 的自定义项

| 自定义项 | 说明 |
| :--- | :--- |
| ccache 加速 | `CONFIG_DEVEL=y` + `CONFIG_CCACHE=y`，`CCACHE_COMPILERCHECK=content`、`CCACHE_MAXSIZE=4G`，Actions 缓存 `dl` + `.ccache` |
| 默认 latest 基线 | `workflow_dispatch` 默认 `latest`（`next` HEAD），可选 `pinned` (`d3e73022`) / `master` / 自定义 SHA |
| 编译时间版本显示 | `DISTRIB_DESCRIPTION` / `os-release` 注入 `Build YYYY-MM-DD HH:MM CST`，LuCI「固件版本」页可见；Release 与产物名统一带版本号 |
| 无线 WOE / HW BA Reorder | **完全跟随上游源码**，无本地自定义开关（已移除 #297 `ZWRT_KEEP_HW_REORDER` 覆盖块） |
| NPU 超频 | 内置上游 `luci-app-zte-oc`（保持默认配置，LuCI 系统菜单可调） |
| 预装插件 | IPTV（`luci-app-zte-iptv` / `omcproxy` / `msd`）、NPU 智能 SQM、UPnP（nftables 版）、Argon 主题、ZWRT Mesh、FlowProxy |
| Wi-Fi 6 | `kmod-mt7915e` + `kmod-mt7916-firmware` + `wpad-openssl` + `zte-wlan-caldata`（修复 `mt7915e` probe `-12` 无无线）；上游 `11-mt7916-caldata` 自动从只读 `wlan` 分区提取本机 EEPROM |
| LuCI 修复 | `interfaces.js` 协议下拉默认读取已保存 proto，修复移动端误弹「确认切换协议」按钮 |

## 与 SK-D847N 仓库的差异

1. **不覆盖 DTS / mk / PCIe 补丁**：上游 `skyworth_sk-d849n-cu` 已原生支持 RTL8221B 2.5G、GN28L95/UX3361 BOSA、PCIe 与 WOE，且 `config-7.3` 已启用 `CONFIG_PCIE_ZX279133=y`。
2. **默认 IP 改为 `192.168.40.1`**（SK-D847N 为 `192.168.10.1`）。
3. **仅手动触发**：默认不启用每日定时编译，避免不必要的自动构建（需要时可在 `build.yml` 取消 `schedule` 注释）。
4. **专属刷机流程**：本机型有 `others` / `wlan` / `parameter tags` 夹在 `kernel` 与 `ubi` 之间的「夹层」分区，绝对不能套用其他机型的 `mtdparts` / `bootcmd`。

---

## 分区布局（源码默认大分区）

| MTD | 分区名 | 起始偏移 | 大小 | 属性 |
| :--- | :--- | :--- | :--- | :--- |
| `mtd0` | `u-boot` | `0x00000000` | `2 MiB` | RO，严禁擦除 |
| `mtd1` | `parameter tags` | `0x01d00000` | `3 MiB` | RO，严禁擦除 |
| `mtd2` | `kernel` | `0x00200000` | `22 MiB` | 可写，裸 FIT `config-1` |
| `mtd3` | `others` | `0x01800000` | `1 MiB` | RO，严禁擦除 |
| `mtd4` | `wlan` | `0x01900000` | `4 MiB` | RO，严禁擦除 |
| `mtd5` | `ubi` | `0x02000000` | `224 MiB` | 可写，动态 `linux,ubi` |

---

## 刷机方法

详见 **[docs/刷机方法.md](docs/刷机方法.md)**（TTL + TFTP 内存版 → 备份只读分区 → 格式化 `ubi` 刷入 `sysupgrade.bin` → 重启拦截 U-Boot 设置 `mtdparts` / `bootcmd` 并 `saveenv`）。

> 上游将该机型标注为「测试 / 未实机验证」，首次刷机前请务必完整备份 4 个只读分区。

---

## 触发编译

在 GitHub 仓库 `Actions → Build SK-D849N-CU ZWRT Firmware → Run workflow` 手动触发；默认 `latest`，版本号留空自动取编译时间，产物发布到 Releases 与 Artifacts：

- `sk-d849n-cu-zwrt-<版本>-initramfs.itb`（首次 TFTP 内存引导 / 救砖）
- `sk-d849n-cu-zwrt-<版本>-sysupgrade.bin`（正式刷入 / 后续在线升级）
- `sk-d849n-cu-zwrt-<版本>.manifest` / `VERSION.txt` / `CHANGELOG.txt` / `BASELINE.txt` / `SHA256SUMS`

本地复现：

```bash
chmod +x scripts/build-zwrt.sh
./scripts/build-zwrt.sh
```

---

## 致谢

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT) — ZX279133 主线 Linux 7.3、原生 PON/BOSA、NPU Offload/SQM、MT7916 WOE 与 `skyworth_sk-d849n-cu` 适配
- [OpenWrt](https://openwrt.org/) / [ImmortalWrt](https://immortalwrt.org/)
