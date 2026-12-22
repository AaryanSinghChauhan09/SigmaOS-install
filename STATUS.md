# sigmaos-install — Current Working & Connection Status

## Component

- **Name:** sigmaos-install
- **Description:** SigmaOS installer — Btrfs layout with selectable session, bootloader, kernel, display manager, and theme
- **Manifest:** `COMPONENT.toml`
- **Agent rules:** `AGENTS.md`

## Working status

- Implementation: Rust crate (`src/lib.rs` + `src/main.rs`), real working code — no stubs.
- Verification gates: `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check`.
- Tests: AAA-pattern integration tests under `tests/`; where the component mirrors a standard Unix tool, output is verified byte-identical against the reference implementation.

## Contract

- Provides:  `os_installation`
- Depends on:  
- Interconnect hook: `tools-sigmaos.sh`

## Connection status

- Part of the SigmaOS multi-repository component ecosystem; single `main` branch per repository.
- Cross-component wiring is declared in `COMPONENT.toml` ([contract] provides/depends_on) and exercised through `tools-sigmaos.sh`.
- Gaps and next milestones are tracked in `COMPONENT.toml` ([maturity]) and the project wiki.

## Debian-edition readiness (agent guide)

This is the SigmaOS-native installer (Btrfs layout, dry-run default,
`--destructive` + `--confirm-disk` guards). On the Debian edition the
shipping path is d-i preseed in `SigmaOS-ISO`; this component remains the
native/fallback installer:

- [ ] Support apt/dpkg-based target installs or document its scope as
      Arch-track only to avoid agent confusion.
- [ ] Keep `--dry-run` default and disk-confirmation guards; never weaken.
- [ ] If ported to Debian targets: LUKS2, UEFI+BIOS detection, preseed
      parity with `SigmaOS-installer-config` schema.

## AI agent rules for future development

See `AGENTS.md` — it is the authoritative rule set (build/test gates, no-unsafe, AAA tests,
GPL-3.0-or-later, SigmaOS identity, no upstream references, fail-fast, secure defaults).

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Next milestone:** Unattended/ZFS install profiles
- **Test evidence:** Dry-run mode verified; --destructive path requires --confirm-disk
- Declared next milestone: Unattended/ZFS install profiles
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
