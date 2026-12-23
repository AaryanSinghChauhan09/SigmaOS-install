# SigmaOS-install

SigmaOS system installer — creates a Btrfs-based installation with
selectable session, bootloader, kernel, display manager, theme, and
optional LUKS2 full-disk encryption.

- **Category:** System
- **Language:** Bash

## Safety model

The installer defaults to **dry-run**: it writes nothing unless both
`--destructive` and `--confirm-disk <DEV>` are given, and it must run
as root for a real install.

```sh
sigmaos-install                      # dry-run preview (default)
sigmaos-install --destructive --confirm-disk /dev/sdX /dev/sdX
sigmaos-install --destructive --confirm-disk /dev/sdX --encrypt /dev/sdX
sigmaos-install --help
```

`--encrypt` (or `SIGMAOS_ENCRYPT=1`) places the root partition inside a
LUKS2 container unlocked to `/dev/mapper/sigmaos_root`. Passphrases are
prompted interactively, or supplied via `SIGMAOS_LUKS_PASSPHRASE` for
noninteractive runs; the initramfs gets the `sd-encrypt` hook and
`/etc/crypttab` so the disk unlocks at boot.

## Build & Test

```sh
bash -n sigmaos-install
./sigmaos-install --help
```

Part of the SigmaOS multi-repository component ecosystem.

## What's next

- Declared next milestone: Unattended/ZFS install profiles
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-live-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-live-installer) - Rust installer library
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) - The shipping distribution images (Arch + Debian trixie tracks)
- [SigmaOS-btrfs-subvols](https://github.com/AaryanSinghChauhan09/SigmaOS-btrfs-subvols) - Btrfs subvolume management
- [SigmaOS-ab-boot](https://github.com/AaryanSinghChauhan09/SigmaOS-ab-boot) - A/B boot slots
