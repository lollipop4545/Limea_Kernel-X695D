# Limea Kernel for Infinix Note 10 Pro (`X695D`)

```text
  ██╗     ██╗███╗   ███╗███████╗ █████╗
  ██║     ██║████╗ ████║██╔════╝██╔══██╗
  ██║     ██║██╔████╔██║█████╗  ███████║
  ██║     ██║██║╚██╔╝██║██╔══╝  ██╔══██║
  ███████╗██║██║ ╚═╝ ██║███████╗██║  ██║
  ╚══════╝╚═╝╚═╝     ╚═╝╚══════╝╚═╝  ╚═╝
          L I M E A   K E R N E L   /   X695D
  ─────────────────────────────────────────
   Dev / Modder : Surakiat (Borzx)
   GitHub / Web : @lollipop4545 | borzx.site
   Base Kernel  : MiCode / begonia-r-oss
```

Custom Linux `4.14.186` kernel with full **Docker / OCI container support**, **24/7 headless server hardening**, and `AnyKernel3` packaging for the **Infinix Note 10 Pro (`X695D` / `MT6785`)**, brought up cleanly on top of `MiCode/begonia-r-oss` without official Transsion kernel sources.

> [!NOTE]
> **Target Environment & Known Hardware Limits**
> - **Verified on:** Stock Infinix `X695D` **Android 11 (`V248` vendor)** and **Android 14 Vanilla GSI** (`boot_a`).
> - **Not working yet:** Rear/front cameras, torch/flashlight, and the `silead` fingerprint sensor (Transsion `imgsensor` and fingerprint HAL sources are not public).
> - **24/7 Docker Server Proven:** Continuously running **7 production containers** (`Postgres 15`, `Next.js`, `Home Assistant`, `Matter Server`, `ESPHome`, and `cloudflared` tunnels) on Android 14 GSI at `~28°C` with MTK USB power-path bypass charging.
> - **Backup first:** Always back up your stock `boot_a`, `vbmeta`, `misc`, and `nvram`/`nvdata` before flashing.

---

## Device Info

- **Device:** Infinix Note 10 Pro (`Infinix-X695D` / `X695D-OP`, board `CY-X695-H854-D`)
- **SoC:** MediaTek Helio G95 (`mt6785`)
- **Kernel String:** `4.14.186-Limea-v0.5.1-dev-V`
- **Defconfig:** `arch/arm64/configs/x695d_docker_defconfig`
- **Compiler:** AOSP Clang `11.0.1` (`r383902`) + `lld`
- **Partition Layout:** A/B (`IS_SLOT_DEVICE=1`, `boot_a` / `boot_b`, recovery-in-boot)

---

## Hardware & Feature Status

| Component | Status | Notes |
|---|---|---|
| Display (`NT36672C` C-PHY 90Hz) | Working | Awake + sleep/wake (`FBIOBLANK` non-blocking async notifier + `lcm_init_power` state fix) |
| Touch (`NVT-ts` / `NT36672C` SPI) | Working | `/vendor/firmware/novatek_ts_fw.bin` (`PID=6244`), spinlock-protected `irq_lock` & deadlock-safe suspend |
| Battery / Fuel Gauge | Working | `FG_DAEMON_CMD_FROM_USER_NUMBER=88` matched to stock `fuelgauged`, plus `/proc/mtk_battery_cmd/current_cmd` bypass charging |
| Wi-Fi (2.4 GHz & 5 GHz) | Working | Stock `/vendor/lib/modules/` (`wmt_drv.ko`, `wlan_drv_gen4m.ko`) |
| Bluetooth | Partial | Stock `bt_drv.ko` works on XOS 11 V248; Android 14 GSI may hit HCI `WMT` timeout unless patched/bypassed |
| Internal Speakers (`tran_audio`) | Working | Clean-room `extamp_gpio` / `dual_speaker_gpio` 1-wire PA control with `1 ms` off reset delay |
| Sensors & Vibrator | Working | 19 hardware sensors (`lsm6dsm`, `akm09918`, `stk33562`, etc.) |
| LTE Modem / RIL | Ready | Baseband `MOLY.LR13.R1.MP.V93.P44` (`ready`, RF signal verified) |
| Docker / OCI Containers | Working | `overlay2`, `cgroup v1`, `veth`, `bridge`, `NAT/MASQUERADE`, `IPVS`, `VXLAN`, `MACVLAN` |
| Cameras & Torch | Not working | Missing `X695D` `imgsensor` sources (`s5kgw1sd`, `gc8034main`, `hi1631q`, `s5k3p9sp`, `ov02b1b`) |
| Fingerprint (`silead`) | Not working | `vendor.silead.hardware.fingerprintext@1.0-service` fails to open HAL |

---

## Docker & 24/7 Android Server Features

Enabled in `arch/arm64/configs/x695d_docker_defconfig`:
- **Namespaces & IPC:** `CONFIG_NAMESPACES`, `CONFIG_USER_NS`, `CONFIG_PID_NS`, `CONFIG_IPC_NS`, `CONFIG_UTS_NS`, `CONFIG_NET_NS`, `CONFIG_POSIX_MQUEUE`, `CONFIG_SYSVIPC`
- **Cgroups:** `CONFIG_CGROUPS`, `CONFIG_CGROUP_CPUACCT`, `CONFIG_CGROUP_DEVICE`, `CONFIG_CGROUP_FREEZER`, `CONFIG_CGROUP_PIDS`, `CONFIG_CGROUP_SCHED`, `CONFIG_CFS_BANDWIDTH`, `CONFIG_MEMCG`, `CONFIG_MEMCG_SWAP`, `CONFIG_BLK_CGROUP`, `CONFIG_CPUSETS`
- **Networking & Storage:** `CONFIG_OVERLAY_FS`, `CONFIG_VETH`, `CONFIG_BRIDGE`, `CONFIG_STP`, `CONFIG_BRIDGE_NETFILTER`, `CONFIG_IP_VS` (`IPV6`, `TCP`, `UDP`, `RR`, `WRR`, `LC`), `CONFIG_IP6_NF_NAT`, `CONFIG_IP6_NF_TARGET_MASQUERADE`, `CONFIG_NETFILTER_XT_MATCH_ADDRTYPE`, `CONFIG_NETFILTER_XT_MATCH_IPVS`, `CONFIG_VXLAN`, `CONFIG_MACVLAN`
- **Container Hardening:** `CONFIG_STATIC_USERMODEHELPER=y` prevents container `CAP_NET_ADMIN` `request_module()` escapes into `init_nsproxy` while preserving stock V248 vendor module compatibility.

### Server / Android 14 GSI Tips
- **Docker inside Alpine chroot:** Run `mount --make-rprivate /` with `DOCKER_RAMDISK=true` before starting `dockerd` so `runc` `MS_SLAVE` / `pivot_root` works cleanly under Android init.
- **Android `netd` & Container Networking:** Add `ip rule add to 172.17.0.0/16 lookup main pref 90` and `ip rule add from 172.17.0.0/16 lookup <upstream_table> pref 91` so container traffic routes alongside Android `netd` without breaking Wi-Fi/LTE.
- **Matter / mDNS over Wi-Fi:** Add `ip route replace 224.0.0.0/4 dev wlan0`, `ip -6 route replace ff00::/8 dev wlan0`, and `ip -6 route replace fe80::/64 dev wlan0` for IPv4/IPv6 mDNS multicast discovery.
- **24/7 Battery Protection:** Write `0 1` to `/proc/mtk_battery_cmd/current_cmd` above `60%` (MTK bypass / `Not charging` power-path mode) and `0 0` below `50%` to prevent Li-ion swelling.

---

## Flashing

- **AnyKernel3 Zip (Recommended over an existing Magisk-patched boot):**
  Flash `Limea_v0.5.1-dev-Vanilla-x695d-*.zip` in **Kernel Flasher** or custom recovery (`split_boot` / `flash_boot` preserves your existing ramdisk & root).
- **Prebuilt Boot Image (`fastboot`):**
  ```sh
  fastboot flash boot_a boot.img
  fastboot reboot
  ```
  > If using Magisk on Android 14 GSI, keep your Magisk app version matched to the ramdisk `magiskboot` version (e.g. `v27.0`), and do not run in-app **Direct Install** over an `overlay.d` GSI ramdisk.

---

## Building from Source

Requires AOSP `clang-r383902` and `aarch64-linux-android-4.9` binutils:

```bash
export PATH="/path/to/clang-r383902/bin:/path/to/aarch64-linux-android-4.9/bin:$PATH"
export KBUILD_BUILD_USER=lollipop4545
export KBUILD_BUILD_HOST=Limea
make O=out ARCH=arm64 x695d_docker_defconfig
make -j$(nproc) O=out ARCH=arm64 CC=clang CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-android- LD=ld.lld LOCALVERSION= Image.gz
```

Package an `AnyKernel3` zip:
```bash
cp out/arch/arm64/boot/Image.gz AnyKernel3/Image.gz
cd AnyKernel3 && zip -r9 ../Limea_v0.5.1-dev-Vanilla-x695d-$(date +%Y%m%d-%H%M).zip . -x "*.git*"
```

---

## Credits

- **Surakiat Sittisomboon / Borzx** ([@lollipop4545](https://github.com/lollipop4545) | [borzx.site](https://borzx.site)) — Creator, Lead Developer & Maintainer of **Limea Kernel** (`X695D` hardware bring-up, driver fixes, Docker microserver architecture, validation, and releases)
- **Antigravity AI** — AI pair-programming & kernel debugging assistant
- **Xiaomi / MiCode** — [`MiCode/begonia-r-oss`](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/begonia-r-oss) base `MT6785` `4.14.186` kernel tree
- **osm0sis** — [`AnyKernel3`](https://github.com/osm0sis/AnyKernel3)
