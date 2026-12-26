# iOS port plan — Motorola Edge 50 Pro (`eqe`, SM7550 / crow)

Status: **approved boot path: Native HackiOS first** (user decision 2026-12-26). References gathered side by side in this directory (`REFS.md`); no fork, commit, upload, flash or wipe has been performed yet.
Research date: 2026-12-26. Evidence: ADB reads on transport `192.168.0.131:39037`, iOSOnAnd tracker, upstream docs and cloned sources.

## 1. Exact device baseline

| Field | Observed value | Source |
| --- | --- | --- |
| Retail / codename / SKU | `motorola edge 50 pro`, `eqe`, `eqe_ge`, `XT2403-2`, dual-SIM `ds` | ADB `getprop`, `catalog "edge 50 pro"` |
| SoC / platform / GPU | `SM7550` (Snapdragon 7 Gen 3), `crow`, KGSL `Adreno720` (`Adreno 720`), `ro.gfx.driver.1=com.qualcomm.qti.gpudrivers.kalama.api33`; exact A7xx chip ID **unknown** (needs root/KGSL or DTB read; `garnet`'s Adreno 710 is `0x07010000`, `oosexgang/hakios-metal` targets 7c3 `0x06030500`, neither is assumed for `eqe`) | ADB `getprop`, `/sys/class/kgsl/kgsl-3d0/gpu_model`, `rafsanbasunia_ios-garnet/devices/garnet/README.md`, `oosexgang/hakios-metal/README.md`, Linux `adreno_gpu.h` |
| CPU | 8-core ARMv8.2-A (PAC): 4× Cortex-A510 (`0xd46` r1p2) + 4× Cortex-A715 (`0xd4d` r1p1), 2 clusters of 4; 4 KiB pages. Matches Mu-Silicium `NetraniPkg` build flags (`armv8.2-a+crypto+rcpc`, 8 cores / 2 clusters) better than `PalawanPkg` (`armv9.2-a`, 3 clusters, SM8635/SM7675). GIC bases still to verify against `eqe.dtb`. | ADB `/proc/cpuinfo`, `ro.boot.hardware.cpu.pagesize`, `Mu-Silicium/Silicon/Qualcomm/{Netrani,Palawan}Pkg/*.dsc.inc` |
| RAM | `MemTotal: 11569256 kB` (~11.0 GiB), ~7.4 GiB available at baseline | ADB `/proc/meminfo` |
| Panel | 6.7" pOLED, 1220×2712, 450 dpi, modes 144 / 120 / 90 / 60 Hz, HDR10+, 10-bit | ADB `dumpsys display`, Motorola/GSMArena specs |
| Touch / buttons | `goodix_ts` (`vendor=0xbeef product=0xdead`, `/vendor/usr/keylayout/goodix_ts.kl`, ABS ~8757×23383); `gpio-keys` (`/system/usr/keylayout/gpio-keys.kl`) | ADB `dumpsys input` |
| Storage | UFS `soc/1d84000.ufshc`, A/B (`_a`), dynamic `super` ~9.1 GB, `boot`/`recovery` 128 MiB header v4, `/data` f2fs 464 GB (420 GB free) | ADB `getprop`, `df`, `twrpdtgen/android_device_motorola_eqe` `BoardConfig.mk`, `recovery.fstab` |
| Wi-Fi / BT | `wlan0` 802.11ax (Wi-Fi 6), 5 GHz WPA2 verified live; exact WCN chip **unknown** without root | ADB `dumpsys wifi`, `dumpsys bluetooth_manager` |
| Audio | ALSA `card0`, 32 PCM devices observed; exact codec (WCD/WSA/amplifiers) **unknown** without root | ADB `/sys/class/sound` |
| Modem | `M7550_DE312_18.58.01.68R`, dual SIM (`dsds`), `ro.baseband=msm` | ADB `getprop` |
| Firmware | Android 16 `motorola/eqe_ge/eqe:16/W1UMS36H.52-73-8-1/eaac8-6ef0d:user/release-keys`, security `2026-03-01`; kernel `5.15.178-android13-8-00025-g7feb0b0b7cd8`; vendor/odm Android 13 `TUM3S3HV-W1-ST8.2`; bootloader `MBM-3.0-eqe_g-c93363036c0f-260319-TUM3S3HV-W1-ST8.2-eaac8`; vbmeta digest `ef1b45...327`; `ro.boot.verifiedbootstate=orange`, `flash.locked=0`, `vbmeta.device_state=unlocked` | ADB `getprop`, `uname -a` |
| Privilege | `uid=2000(shell)`, `which su` → none | ADB `id`, `which su` |

Bootloader is **already unlocked** (no OEM unlock needed). No `eqe`/`crow`/`SM7550` Linux DTS in mainline or Mu-Silicium `Status.md`; board addresses must come from the phone's own DTB (`Resources/DTBs/eqe.dtb`) and vendor XBL UEFI binaries, extracted by the owner from their own device.

## 2. Closest ports and what they prove

Tracker (`references --chip SM7550`, `--chip "Snapdragon 7 Gen 3"`, `--gpu "Adreno 720"`) has **no same-chip or exact-GPU port**. Ranked by relevance for the native path:

1. **`poco-x6` (`garnet`, SM7435 / Adreno 710, same 1220×2712 panel)** — `rafsanbasunia/ios-garnet` (`dev` @ `3fa923f2`): iOS 16.5 booted RAM-only via `fastboot boot` of Mu-Silicium `garnetPkg` UEFI + XNU loader; native Metal on A7xx Adreno 710 at 940 MHz (`metal=1 metal_all=1 metal_gmem=1`), 62–68 fps page swipes, 35–40 fps Control Center; Wi-Fi 2.4/5 GHz WPA2, audio, touch, LTE data work. Its `docs/garnet/GPU.md`, `devices/garnet/{README.md,bootargs.md,soc.args,uefi/,configs/}` are the primary source for **Adreno 720 / A7xx Metal, clock PLL, GMEM, tearing and memory map**.
2. **`motorola-edge-2024` (`avatrn`, SM7435 / Adreno 710, Motorola, 144 Hz)** — `sung12-png/hakios-avatrn` (`main` @ `5740a0c6`) and `marmantion16/hakios-xnu-kernel-avatrn` (`common` @ `0d269efb`): iOS 16.5 lock/home screen, touch/buttons, CPU/thermal, GLES via Mesa freedreno (`adreno=21 adreno_keep=1 adreno_pause=10 gpu_soc=sm7435 adreno_speed=3/4`, 500–600 MHz, `z-a7xx-fb-read-wait.patch`), `fb_beam` tearing fix ported from `ios-garnet`, speaker sound, battery, WPA2 Wi-Fi. `devices/avatrn/uefi/` shows how a **Motorola** Mu-Silicium UEFI port is applied (`avatrn.patch`, `mu_basecore.patch`, vendor XBL drivers, `Resources/DTBs/avatrn.dtb`, ACPI tables, XNU payload base `0xF4000000`).
3. **`oosexgang/hakios-xnu-kernel` (`common` @ `af2c2899`)** — upstream Darwin 26/27 XNU (`xnu-12377.121.6`), loader, drivers and `hakios-metal` (moved here since kernel 2.3.3); host tests and QEMU for driver work without a phone. `oosexgang/hakios-metal` (`main` @ `d36f329e`) documents the C++ Metal core (PM4, A6xx registers, GEM submit/fences, AIR→NIR→IR3) targeting 7c3 chip ID `0x06030500` — **not** a drop-in for Adreno 720, but the architectural reference.
4. **`xiaomi-pad-7` (`uke`, SM7675 / Adreno 732)** — `Allenwdk/UniXNU-uke` + `AdrenoMetal` + `NativeAdreno`: `metal-vulkan` works, no FPS; reference for newer A7xx register/firmware/Vulkan path only.
5. **`s24-ultra` (OneiOS)** — white-widget HEVC fix (`AppleVideoToolboxParavirtualizationDriver` + `oneios-encoder` + iOS 27 tile session), `gpu-issues` #1/#23; keep in mind for widgets if Metal renders them white.

All performance numbers are **repo/tracker claims for those phones**, not results on `eqe`.

## 3. GPU / driver fit and known failures

- `Adreno 720` has no exact entry in `/docs/gpu-drivers` or tracker `gpu-get`. Nearest docs: Adreno 732 (`uke`/SM7675), Adreno 730, Adreno 740 (`NativeMetal`).
- `oosexgang/hakios-metal` targets 7c3 `0x06030500` (A6xx-derived), while `garnet`'s Adreno 710 is A7xx `0x07010000`. The proven A7xx GMEM path is **the `hakios-metal/` inside `rafsanbasunia/ios-garnet` `dev`**, with `CP_SET_PSEUDO_REG` stream addresses, `gpu_cc_pll0` Lucid EVO PLL programming, GMEM `CCU_RESOLVE_CLEAN` / UCHE rules, and `fb_beam` scan-sync. Whether Adreno 720 accepts those registers, firmware (`a720_sqe.fw`, `gmu_gen70000.bin`, ZAP) and chip-ID checks is **unknown** and must be probed on `eqe`.
- Known failures: white widgets = CMPhoto/VideoToolbox hardware HEVC missing (`hvc1` -12900); black widgets/blurs = Metal refusal; GPU faults/OOM = recover/log, start at low GPU clock; `avatrn` notes `z-a7xx-fb-read-wait.patch` for missing icon pieces and `fb_beam` for tearing.

## 4. Boot path, base repo and branch (approved: native HackiOS first)

- **Primary base:** fork `marmantion16/hakios-xnu-kernel-avatrn` branch `common` @ `0d269efbf986dd29da94c1403024f8aaae60f77a` onto `LeSteakDePoulet/hakios-eqe` branch `port/eqe-sm7550`. Rationale: Motorola, same 144 Hz class, closest vendor+kernel starting point; `sung12-png/hakios-avatrn` and `rafsanbasunia/ios-garnet` are brought in as `uses` references for the Motorola UEFI layout, GLES and proven A7xx Metal.
- **UEFI:** new `Platforms/Motorola/eqePkg` in `Mu-Silicium`, modeled directly on `sung12-png/hakios-avatrn/devices/avatrn/uefi/files/Platforms/Motorola/avatrnPkg` (the proven Motorola + `NetraniPkg` layout: `avatrn.dsc` / `.dec` / `.fdf`, `DeviceBuild.py`, `Library/MemoryMapLib`, `Library/ConfigurationMapLib`, `Drivers/{SpmiAbortSkipDxe,UsbProbeDxe,ButtonKeyDxe,BeaconDxe,LinuxBootDxe}`, `Include/{ACPI,APRIORI,DXE,RAW}.inc`) with `PcdFrameBufferWidth=1220`, `PcdFrameBufferHeight=2712`, plus `devices/avatrn/uefi/avatrn.patch` (XNU_PAYLOAD hook at `0xF4000000`, GOP boot markers) and `mu_basecore.patch`. Starting config `Resources/Configs/eqe.toml`: `requires_kernel_header = true`, `uefi_fd base = 0xA7100000 size = 0x300000`, `boot_image.header_version = 4` (matching `eqe`'s TWRP `BOARD_BOOTIMG_HEADER_VERSION := 4`). Requires **owner-supplied** `Binaries/eqe/` (vendor UEFI drivers/raw files extracted from the phone's own `xbl`), `Resources/DTBs/eqe.dtb`, and `eqe/AcpiTables.inf` in `Silicium-ACPI` — none of these vendor files are committed or uploaded.
- **Root prerequisite (both paths):** unprivileged shell on this user build cannot read `/sys/firmware/fdt`, `/vendor/firmware*`, `/vendor/bt_firmware/image`, `/sys/class/kgsl/kgsl-3d0/` or `/sys/firmware/devicetree/base/*` (all `Permission denied`). Extracting `eqe.dtb`, XBL UEFI drivers and GPU/Wi-Fi/audio firmware requires temporary root via a Magisk-patched `init_boot` (or `fastboot boot` of one). **No flashing or wiping without explicit approval**; stock `init_boot_a` backed up first.
- **Boot method:** `fastboot boot` of the built UEFI/boot image + XNU payload over USB (RAM only, **nothing flashed or wiped**), following `rafsanbasunia/ios-garnet/devices/garnet/README.md` and `sung12-png/hakios-avatrn/devices/avatrn/uefi/README.md`. Do **not** use `sung12-png/hakios-avatrn`'s `userdata`-overwriting system layout; keep the RAM-only root so Android data survives. Rebooting the phone into fastboot and any `fastboot` command requires explicit user approval first.
- **Secondary (later):** hosted OneiOS (`akshaynexus/OneiOS` `main` @ `57f51f9c...`, MIT) as a fallback only if the UEFI bring-up stalls — it would need temporary root on this phone.

**Risks:** building a new `eqe` UEFI from vendor XBL binaries is the main effort and can fail at GOP/ACPI/memory map; wrong DDR/reserved-memory or payload base can hang or panic; `fastboot boot` is RAM-only so a reboot restores Android, but an untested USB boot can still leave the phone needing a normal reboot; no wipe or flash is planned. Never commit vendor firmware or Apple IPSW contents.

## 5. Memory map and board details (plan)

- **RAM:** 11.0 GiB physical (`MemTotal`), 4 KiB pages; exact DDR regions, carveouts and reserved-memory are **unknown** until the phone's `eqe.dtb` is extracted. `avatrnPkg` and `garnetPkg` share `PcdSystemMemoryBase 0x80000000`, UEFI FD `0xA7100000..0xA7400000`, stack `0xA760D000`, kernel staging `0xA8000000`, and XNU Payload `0xF4000000` (64 MiB) with DXE Heap `0xF8000000`. `eqe` needs its own `MemoryMapLib` / `ConfigurationMapLib` derived from `eqe.dtb` (the `avatrn` map documents exact reserved gaps discovered from that phone's stock layout; copying them to `eqe` would risk external aborts). Guest/iOS memory window to be measured, not copied.
- **Screen:** 1220×2712 pOLED, 450 dpi; 144/120/90/60 Hz. Start with GOP framebuffer at `1220x2712`, 60 Hz, `fbscale=2` fallback if needed; check `INTF_1` / `INTF_VSYNC_PERIOD_F0` registers for `fb_beam` scan-sync on 144 Hz timing (as in `docs/garnet/GPU.md` and `avatrn/README.md`). Panel brightness/backlight node unknown until driver probe.
- **Storage:** UFS `soc/1d84000.ufshc`, A/B, 420 GB free `/data`; RAM-only first boot (no `/private/var` on `userdata`), optional `var_store=1 ufs_write=1` later after explicit consent and backup.
- **Touch / buttons:** Goodix `goodix_ts` (`vendor=0xbeef product=0xdead`, ABS ~8757×23383) — needs a new kernel driver or adaptation of `garnet`'s FocalTech SPI driver; exact I2C/SPI bus, interrupt GPIO and power rails from `eqe.dtb`. `gpio-keys` for power/volume; verify key codes and axes in portrait/landscape.
- **Wi-Fi / BT:** `wlan0` 802.11ax; exact WCN chip and firmware **unknown**; start after boot/touch/GPU, targeting WPA2 2.4/5 GHz as on `garnet`/`avatrn`.
- **Audio:** ALSA `card0` 32 PCM devices, dual stereo speakers; exact codec/amplifiers **unknown**; AudioReach/GPR + vendor firmware path to be derived from the phone's own `/vendor/firmware`.
- **Modem / sensors / fingerprint:** `M7550_DE312_18.58.01.68R`, `dsds`, goodix fingerprint; out of the first milestone (`unknown`).

## 6. Bring-up order

1. **UEFI & diagnostics first:** `eqePkg` + BootShim + XNU_PAYLOAD hook, GOP boot markers (`avatrn.patch`), `python3 build_uefi.py -d eqe -r RELEASE`, `fastboot boot` with explicit consent. Confirm GOP framebuffer, memory map, ACPI/SMBIOS and payload handoff before touching XNU drivers.
2. **Kernel & board:** `devices/eqe/{device.conf,configs/,soc/,bootargs.md,pull-firmware.sh}` derived from `garnet` + `avatrn`; `-v` panel log plus **NEGRONI boot log** (`akshaynexus/iOSPlus10` `patches/xnu/0367-negroni-bootlog.patch` persistent log survives USB loss, `0360-negroni-panic-usb.patch` keeps USB alive after panic, UDP 5140 live console, UDP 5141 `ctl`/`bootlog`, host script `scripts/debug/usblog.sh`). Prove 8 cores, UFS/root APFS, display, Goodix touch, buttons and clean reboot back to Android.
3. **GPU:** start `gpu=0` (software); then `gpu=1` with Mesa freedreno GLES (`adreno=21`, `z-a7xx-fb-read-wait.patch`, clock via `gpu_cc_pll0`); then A7xx Metal ported from `rafsanbasunia/ios-garnet`'s `hakios-metal/` (chip ID, `CP_SET_PSEUDO_REG`, GMEM `CCU_RESOLVE_CLEAN`, `fb_beam`, constant buffers at 8-byte offsets). Report `gpu`, `gles` and `metal` separately; only claim Metal with loaded backend, completed submission and known rendered image on `eqe`; HEVC VideoToolbox for white widgets.
4. **Wi-Fi then audio:** `wifi=1` (WPA2 2.4/5 GHz), then AudioReach speakers; then battery/thermal and later Bluetooth/cellular.

## 7. Cargo crates and public APIs (step 7 rule)

Import Rust libraries via Cargo; **never** wrap `op10tool` with `std::process::Command`, a shell script, parsed stdout or argument forwarding. Pin git revs to checked commits and verify `Cargo.toml`, `[lib]` exports, target support and licenses before use.

| Plan operation | Cargo package | Public API | Port-specific logic to implement |
| --- | --- | --- | --- |
| IPSW members by range, IM4P, APFS root | `oneios-image` | `remotezip::RemoteZip::open`/`read`/`get`, `im4p::decode`, `apfs::apfs_info`, `apfs::ApfsTree::open`, `verify_set` | `eqe` root seed selection and verification |
| Android sparse images / root filesystem holes | `android-sparse`, `oneios-phone::sparse` | `Reader`, `Writer`, `Block`; `copy` | RAM image packing rules, zero-hole handling |
| Build and package image set | `oneios-imagebuild`, `oneios-package` | `build` with `Args`; `pack::check`, `pack::manifest`, `pack::archive` | `eqe` image layout and checksum manifest |
| Root tweaks (daemons / hooks) | `oneios-tweaks` | `apply`, `plist`, `launchd`, `run_hook` | `eqe`-specific daemon policy |
| Kernel panic and DWARF resolution | `oneios-ksym` | `panic::blocks`, `Index::resolve` with matching kernel index | NEGRONI panic triage for `eqe` |
| Dyld user addresses | `oneios-sym` | `open_index`, `Index::name` | symbolication of guest crashes |
| UEFI app / Qualcomm image handling | `uefi` (plus `flate2`, `lzma-rs` where needed) | crate API after checking manifest at pinned rev | firmware layout / driver patch logic specific to `eqe`, if a Rust helper is needed |
| NEGRONI USB logging and control | `std::net::UdpSocket` | UDP 5140 console, UDP 5141 `ctl`/`bootlog` (protocols in `iOSPlus10` `src/bootlog.rs`, `src/ctl.rs`) | `eqe` log/control client only if a distinct workflow exists; otherwise document `usblog.sh` for manual use |

Toolchain: Rust/`cargo` is not currently installed; install before `cargo check`/`cargo test` (with `op10tool` and `oneios-tool` absent from `PATH`). Keep the language rule (Rust for new logic; C/C++ for XNU, IOKit, existing patches, vendor ABIs; Python for small dev scripts) and the no-wrapper rule in the fork's `AGENTS.md`.

## 8. Tracker and first commit (after fork exists)

- Done (2026-12-26): update/post preference `ask` in `~/.config/iosonand/agent-prefs.json` for `LeSteakDePoulet/hakios-eqe-sm7550 motorola-edge-50-pro`; scoped `TRACKER_TOKEN` from the owner's local key file (never committed or printed); `repo-add` created device `motorola-edge-50-pro` (`model eqe`, `soc SM7550`) and claimed `LeSteakDePoulet/hakios-eqe-sm7550` branch `port/eqe-sm7550`; `repo-lineage` recorded `derived-from` `marmantion16/hakios-xnu-kernel-avatrn` (kernel) and `uses` for `oosexgang/hakios-xnu-kernel`, `rafsanbasunia/ios-garnet` (gpu), `sung12-png/hakios-avatrn` (boot), `Project-Silicium/Mu-Silicium` (boot); `status-set motorola-edge-50-pro boot in-progress` with this doc as public source. All other areas remain `unknown`.
- Future `status-set` calls on `gpu`, `wifi`, `audio`, `metal`, `gles` use `--repo LeSteakDePoulet/hakios-eqe-sm7550` and only move to `in-progress`/`works` with a public `--source` and observed evidence; `gpu-get motorola-edge-50-pro` before any `gpu-set`.
- First commit installs `.claude/skills/iosonand-tracker/SKILL.md`, `.gitignore` (`.env`, `.env.*`, `cli.mjs`, `TRACKER_QUEUE.md`), and `AGENTS.md` with "## iOSOnAnd tracker" + language and crate-import rule. `gpu-get eqe` before any `gpu-set`. Always ask before uploading any image/video and before anything that wipes or flashes the device; never commit API keys, personal data or vendor firmware.

## 9. Unknowns

Exact DDR/reserved-memory map, A7xx chip ID and GMU firmware names, Wi-Fi/BT chip, audio codec, panel/brightness registers, Goodix bus and power rails, `fastboot` variable list, whether A7xx Metal accepts Adreno 720, and whether temporary root via patched `init_boot` works on this firmware. All stay `unknown` until a build, log, photo or video on `eqe` shows them.
