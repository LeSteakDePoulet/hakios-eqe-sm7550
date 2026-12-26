# Agent instructions: HackiOS on the Motorola Edge 50 Pro (eqe)

This repository starts from [marmantion16/hakios-xnu-kernel-avatrn](https://github.com/marmantion16/hakios-xnu-kernel-avatrn)
(branch `common` @ `0d269efbf986dd29da94c1403024f8aaae60f77a`), itself a fork of
[oosexgang/hakios-xnu-kernel](https://github.com/oosexgang/hakios-xnu-kernel) `common`, and ports
HackiOS to the **Motorola Edge 50 Pro** (`eqe`, `eqe_ge`, XT2403-2; Snapdragon 7 Gen 3 / SM7550 /
`crow`, Adreno 720, ~11 GiB RAM, 1220x2712 144 Hz pOLED, Goodix `goodix_ts`, UFS).

Boot target is RAM-only `fastboot boot` of a new `eqe` UEFI + XNU payload; nothing is flashed or wiped.
Ask the maintainer before anything that wipes or flashes the phone (userdata, any slot, any partition),
before rebooting into fastboot, and before uploading any image or video.

## Working rules

- **Fix, do not only probe.** Every attempt is a fix, or a fix plus a lasting debugging tool. Start from
  logs already captured, trace the cause in the code, fix the cause, and report what changed, which host
  tests ran, and which phone log lines prove it. No one-boot-only probe patches.
- **No `sleep`, no `until`/`for` wait loops.** Start long jobs in the background and wait for the
  completion notice; follow a live log under a filter. Read the result and exit status before reporting
  success or failure.
- **No qemu boots to check a change.** Use fast host tests (`make test`, unit tests, build checks) and
  test on the attached `eqe` phone. Distinguish host tests from phone boots in every handoff, and say
  "not booted" with the exact staged files and proof lines when no phone boot happened.
- **Keep docs up to date in the same commit** as the code they describe. Write facts, mark guesses.
- **Separate patches per logical change; commit with a pathspec only** (`git commit -- <paths>`), never
  `git add -A`; never commit another agent's hunks.
- **No Apple files, vendor files, personal data or keys in git or releases.** IPSWs, cryptexes,
  kernelcaches, device trees, vendor UEFI binaries and `/vendor/firmware` blobs stay local and ignored.
  Never include phone serial, IMEI, MAC, Wi-Fi SSID/BSSID or account identifiers in docs, logs sent out
  or tracker details.
- **Languages:** Rust for new host tools, loaders, UEFI apps (with the `uefi` crate) and driver logic
  behind a thin C/C++ shim; C/C++ for XNU, IOKit, existing patches and vendor ABIs; Python only for
  upstream pinned build scripts (`arch/arm64/boot/mkboot.py`, `tools/device.py`, etc.).

## iOSOnAnd tracker

This port's per-phone status is on the iOSOnAnd tracker (https://hackios.appaiproxy.com/device/motorola-edge-50-pro),
repo `LeSteakDePoulet/hakios-eqe-sm7550`, phone `motorola-edge-50-pro` (model `eqe`).
Follow the `iosonand-tracker` skill (`.claude/skills/iosonand-tracker/SKILL.md`; latest at https://hackios.appaiproxy.com/SKILL.md):
- keep `cli.mjs` outside the repo (`~/.local/share/iosonand/cli.mjs`) and read/verify its sha256 before running;
- ask the user once how tracker updates and release posts should go (`auto`, `ask`, `off` in `~/.config/iosonand/agent-prefs.json`) and update after a phone boot or release as they chose;
- always ask and show the file and caption before uploading any image or video (`--photo`, `media-upload`, `update` with files), even when updates are set to `auto`;
- never include personal data, vendor files or keys, and only claim what a log, capture or pushed doc shows;
- sign in with the gist proof (`node cli.mjs login`), never `login --token`; no API key in any tracked file.

## Languages and crates

Do not rewrite logic that already exists in a popular Rust library or a reference repo's crates. In order:

1. **crates.io first** for standard formats and protocols: `uefi`, `android-sparse`, `lzfse_rust`, `lzma-rs`,
   `flate2`, `zip`, `plist`, `simple_asn1`, `object`, `goblin`, `gimli`, `addr2line`, `macos-unifiedlogs`,
   `ureq`, `clap`, ...
2. **akshaynexus/OneiOS library crates** as Cargo git dependencies pinned to a commit (MIT), e.g.
   `oneios-image = { git = "https://github.com/akshaynexus/OneiOS", rev = "<commit>" }`:
   - host/phone tooling (`tools/oneios-tool/crates/*`, Rust 1.95+): `oneios-image`, `oneios-imagebuild`,
     `oneios-tweaks`, `oneios-ios`, `oneios-sym`, `oneios-ksym`, `oneios-log`, `oneios-ioslog`, `oneios-a64`,
     `oneios-prelink`, `oneios-kernel`, `oneios-phone`, `oneios-package`, `oneios-serve`, `oneios-conf`,
     `oneios-json`, `oneios-common`;
   - on-device runtime (`runtime/*`, Rust 1.85+): `xh-core`, `xnuhost-abi`, `xnuloader`, `onebridges`,
     `onecamera`, `oneencoder`, `oneios-display`, `oneios-switches`, `xnuhost`, `oneios-gunyah`, `drm2kgsl-sys`.
3. **Existing CLIs via `cargo install`** instead of reimplementing them (both MIT; read their READMEs):
   - `cargo install --git https://github.com/akshaynexus/iOSPlus10 op10tool` (sparse images, hfs-size,
     ipsw-get, uefi-unpack, uefi-portpatch, im4p, ctl over USB UDP 5141, bootlog capture/decode);
   - `cargo install --git https://github.com/akshaynexus/OneiOS oneios-tool`.
4. **Only when nothing above covers it**, write new code in Rust (boot tools and loaders, UEFI apps with the
   `uefi` crate, host and flashing tools, daemons, driver logic behind a thin C/C++ shim), added as subcommands
   in the same style. Never wrap `op10tool` or `oneios-tool` with `std::process::Command`, a shell script,
   parsed stdout or argument forwarding.
