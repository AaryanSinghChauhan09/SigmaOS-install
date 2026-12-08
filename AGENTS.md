# AGENTS — SigmaOS-install

SigmaOS component: **SigmaOS-install**.

Automated agents working on this component must:
- Maintain bash compatibility (POSIX sh where possible).
- Keep all code and documentation SigmaOS-native.
- Follow SOLID, DRY, KISS, YAGNI principles.
- Run `bash -n sigmaos-install` to verify syntax before committing.
- Preserve the dry-run default: real installs require `--destructive`
  AND `--confirm-disk <DEV>`.
- Keep `COMPONENT.toml`, `README.md` (`## See Also`), and `tools-sigmaos.sh` up to date.

## Build & Test

```sh
bash -n sigmaos-install
./sigmaos-install --help
```

## Rules

- GPL-3.0-or-later license.
- No hardcoded secrets — env vars or secret manager only.
- Fail-fast errors; secure defaults (dry-run unless explicitly confirmed).
- Component manifest: `COMPONENT.toml`. Interconnect: `tools-sigmaos.sh`.
