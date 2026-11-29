# SigmaOS-install

SigmaOS system installer — creates a Btrfs-based installation with
selectable session, bootloader, kernel, display manager, and theme.

- **Category:** System
- **Language:** Bash

## Safety model

The installer defaults to **dry-run**: it writes nothing unless both
`--destructive` and `--confirm-disk <DEV>` are given, and it must run
as root for a real install.

```sh
sigmaos-install                      # dry-run preview (default)
sigmaos-install --destructive --confirm-disk /dev/sdX /dev/sdX
sigmaos-install --help
```

## Build & Test

```sh
bash -n sigmaos-install
./sigmaos-install --help
```

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [[SigmaOS-installer]] - Rust installer library
- [[SigmaOS-ISO]] - The shipping Arch-based distribution image
- [[SigmaOS-btrfs-subvols]] - Btrfs subvolume management
- [[SigmaOS-ab-boot]] - A/B boot slots
