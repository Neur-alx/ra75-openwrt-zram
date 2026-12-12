# ra75-openwrt-zram

Reproducible OpenWrt `v25.12.6` custom build for **Xiaomi Mi WiFi Range Extender AC1200 (`ra75`)** (`ramips/mt76x8`, profile `xiaomi_mi-ra75`) with:
- `CONFIG_KERNEL_SWAP=y`
- `zram-swap` + `kmod-zram` + `kmod-lib-lz4`
- `dropbear` with Ed25519 (`CONFIG_DROPBEAR_ED25519=y`)
- `luci` + `luci-ssl` + `travelmate` + `luci-app-travelmate` + `luci-i18n-travelmate-de` + `curl` + `ca-bundle` + `ca-certificates`
- `ppp` / `ppp-mod-pppoe` excluded to save flash space
- `CONFIG_KERNEL_CGROUPS` and `CONFIG_PROCD_ZRAM_TMPFS` explicitly excluded
