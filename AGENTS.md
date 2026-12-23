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

## Repository Skill

- Read `.agents/skills/sigmaos-install-maintenance/SKILL.md` before changing code, tests, manifests, or documentation.
- Also load `~/.agents/skills/sigmaos-universal-component-maintenance/SKILL.md` (universal rules for all SigmaOS repos).
- Also load `~/.agents/skills/sigmaos-engineering-principles-extended/SKILL.md` (domain-specific rules).
- Also load `.agents/skills/sigmaos-debian-mint-parity/SKILL.md`, `.agents/skills/sigmaos-testing-and-verification/SKILL.md`, and `.agents/skills/sigmaos-docs-wiki-and-security/SKILL.md`.
