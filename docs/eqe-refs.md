# References for the Motorola Edge 50 Pro (`eqe`, SM7550 / crow) iOS port

Research date: 2026-12-26. Head commits from GitHub API at that date. All entries are read-only references; nothing has been cloned, forked, flashed or committed yet.

## Tracker

- URL: https://hackios.appaiproxy.com (`TRACKER_URL=https://hackios.appaiproxy.com`)
- CLI: `~/.local/share/iosonand/cli.mjs`, sha256 `EF4213B1F411C1ED352EF82655457B9605C584076D7571480976B1A5168E71FF` (93887 bytes), read in full before first run; `check` → `ok: true`, 129 endpoints / 30 areas / 100 devices, not logged in.
- Device line: `catalog "edge 50 pro"` → `motorola edge 50 pro`, codenames `["eqe"]`, `tracked: null`.
- `references --chip "SM7550"`, `--chip "Snapdragon 7 Gen 3"`, `--gpu "Adreno 720"` → empty; `references --gpu "Adreno 7xx"` → 50 ports.
- Nearest ports by area: `poco-x6` (garnet, SM7435, Adreno 710, native-metal), `motorola-edge-2024` (avatrn, SM7435, Adreno 710, GLES, Motorola 144 Hz), `xiaomi-pad-7` (uke, SM7675, Adreno 732, metal-vulkan), `poco-f6` (peridot, SM8635, Adreno 735, native-metal), `s24-ultra` (SM8650, Adreno 750, video-encode / HEVC fix).

## Repositories, branches, commits and licenses

| Repository | Branch / head commit | License | Why it is in the reference set |
| --- | --- | --- | --- |
| `akshaynexus/OneiOS` | `main` @ `57f51f9c0bf6f3452baf7023fa34ad31aabdb335` | MIT | Proposed primary base: hosted XNU on Android; `docs/porting.md`, `devices.json`, `runtime/bridges/hw/host_device.rs`, `tools/oneios-tool/crates/oneios-phone/src/host.rs`, `docs/gpu.md`, `kernel/patches/oneios-hosted/`. |
| `akshaynexus/iOSPlus10` | `main` @ `146e889430bab755329dde7104cc0fa002f44bfb` | NOASSERTION | NEGRONI native-boot debug patches (`patches/xnu/0367-negroni-bootlog.patch`, `0360-negroni-panic-usb.patch`, `README-bootlog.md`, `README-panic.md`, `README-usb.md`) if the native path is chosen later. |
| `oosexgang/hakios-xnu-kernel` | `common` @ `af2c28996adea7dabcc63fe323a8170e1e8b9dd3` | none declared | Upstream native HackiOS XNU kernel (Mu-Silicium UEFI + EFI loader boot). |
| `oosexgang/hakios-metal` | `main` @ `d36f329e2684a1968b7c1a0ceee1661472cb707a` | MIT | Metal plug-in with GMEM tile rendering; used on Adreno 710 (`poco-x6`) and referenced by the `avatrn` fork. |
| `marmantion16/hakios-xnu-kernel-avatrn` | `common` @ `0d269efbf986dd29da94c1403024f8aaae60f77a` | none declared | Closest Motorola + 144 Hz + Adreno 710 native kernel fork (`motorola-edge-2024`), uses `oosexgang/hakios-metal`. |
| `sung12-png/hakios-avatrn` | `main` @ `5740a0c65f5b04c216e4de36727db300b2de85f2` | NOASSERTION | `motorola-edge-2024` GLES stack: CoreAnimation OpenGL ES → Mesa freedreno → hakios-drm → HakiosGPU XNU driver (30–42 fps home screen, 600 MHz). |
| `rafsanbasunia/ios-garnet` | `dev` @ `3fa923f2588bd0b5212083a4d6a22b01ea026a2a` (`main` @ `f6276db3aaf07c62647c37dfbc32e932c80c0e53`) | NOASSERTION | `poco-x6` native-metal README: 62–68 fps page swipes, 35–40 fps Control Center at 940 MHz. |
| `rafsanbasunia/hakios-xnu-kernel-garnet` | `main` @ `63fc2b4633bac3af8e57dadab9f5a8d4cb940438` | NOASSERTION | `poco-x6` XNU kernel side for the Metal stack. |
| `vael01id/HakiOS-Garnet-by-Vael` | `main` @ `f032ac8f32f8112caa544bff77903fea9c31cc66` | NOASSERTION | Second `poco-x6` native-metal build (120 Hz claim without measured rate). |
| `slayedkaito/xnu-kernel-peridot-amiaxf` | `peridot-2.3.4` @ `f393a2659c05ef3647621724afdba086b803700f` | NOASSERTION | `poco-f6` SM8635 / Adreno 735 native-metal via ZAP shader through TrustZone. |
| `Allenwdk/UniXNU-uke` | `main` @ `84197ad85a0c9a952d012ae9fafd451cd2c437e1` | NOASSERTION | `xiaomi-pad-7` SM7675 / Adreno 732 iPadOS 27, `docs/GPU-IOS27.md` (Metal → AdrenoMetal → metal2vulkan → Turnip → NativeAdreno). |
| `Allenwdk/AdrenoMetal` | `main` @ `cd97e74ff686d014aaec2db4f2731ff87eef1d28` | MIT | Deprecated metal2vulkan frontend used by `uke`; reference for A7xx Vulkan translation. |
| `Allenwdk/NativeAdreno` | `main` @ `06c4c3a6fb54c528d3af46404232bd00719fdac4` | MIT | Kernel GPU driver used by `uke`. |
| `UniXNU/UniXNU` | `main` @ `ef97191f9624513d043f72de91f778d8e3f4f3d3` | NOASSERTION | Native XNU through UEFI, board.toml / soc.toml / component pins (iPadOS path). |
| `UniXNU/NativeMetal` | `main` @ `13fdbead63070f54d7f0a95dfbbac80874fc1c81` | NOASSERTION | Mainline NativeMetal (AIR → NIR → IR3 + PM4), currently A740/SM8550; also OneiOS's default hosted Metal bundle for 740/750. |
| `UniXNU/LLM-Docs` | `main` @ `90f1a318c1b2115baa73c440e25f8c87bf5b1868` | none declared | Porting requirements, GPU generation / ABI matching, boot arguments and rejected paths. |
| `Project-Silicium/Mu-Silicium` | `main` @ `afbb34fc538b63ded6b767e644f800c55313e854` | BSD-2-Clause | UEFI device list (`Status.md`): no `eqe`, `crow`, `SM7550` or `Snapdragon 7 Gen 3`; `Platforms/Qualcomm/qrd8550Pkg` is SM8550 (SOC_TYPE 0/1 = SM8550-AB/AC), not SM7550. |
| `twrpdtgen/android_device_motorola_eqe` | `eqe_g-user-13-U2UMS34.27-63-2-1-5013e-release-keys` @ `a8af4417d1c925f514ed24fd2ba40f1f2d5acfb7` | Apache-2.0 | `BoardConfig.mk`, `device.mk`, `recovery.fstab` for `eqe` (450 dpi, A/B, 128 MiB boot/recovery, `BOARD_BOOTIMG_HEADER_VERSION := 4`, `TARGET_BOARD_PLATFORM := crow`, dynamic partitions ~9.1 GB). |

## Local research notes in `%TEMP%\opencode`

- `mu_status.md`, `oneios_devices.json`, `oneios_forks.md`, `oneios_gpu.md`, `oneios_porting.md`, `oneios_building.md`, `tracker_rust_crates.txt`, `asoft_devices.md`, `eqe_props.txt`, `eqe2_*`, `qrd_*`, `device-get` dumps.
