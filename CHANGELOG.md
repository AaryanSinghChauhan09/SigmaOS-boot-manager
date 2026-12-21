# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `ec5cfe3`)
- Add SECURITY.md (2026-12-02, `ece395f`)
- Add docs directory (2026-12-02, `b16ff30`)
- Add CHANGELOG.md (2026-12-02, `aa12c93`)
- Add AGENTS.md and tools-sigmaos.sh per component standards (2026-12-01, `ae1f157`)
- Add .gitignore policy: *.md files moved to Wikis (2026-11-20, `a504401`)
- Add standard cargo test CI workflow (2026-11-16, `de04560`)
- Add README and LICENSE (2026-11-16, `dd6d61a`)
- Add esp module: install entries to systemd-boot loader/entries layout, idempotent reinstall (2026-11-06, `6252d4f`)
- Implement boot entry model with fail-fast validation and conf rendering (2026-11-06, `6e5fe55`)

### Fixed

- replace phantom Component boilerplate in main.rs with compiling entry (2026-11-17, `d2fe380`)

### Changed

- Align Cargo.toml license with GPL-3.0-or-later LICENSE (2026-12-02, `2435977`)
- Forbid unsafe code at crate level (2026-12-02, `b3c180d`)
- Write boot config atomically with owner-only permissions (2026-12-02, `629b7fc`)
- Update wiki: Standardize format with AAA pattern, principles, architecture (2026-11-22, `db79393`)
- Initial wiki content for SigmaOS-SigmaOS-boot-manager component (2026-11-20, `230ad23`)
- Initial wiki content for SigmaOS-SigmaOS-boot-manager component (2026-11-20, `c3e647d`)
- Initial commit: SigmaOS-boot-manager repository structure (2026-10-28, `aca5f61`)
