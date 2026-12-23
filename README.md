# SigmaOS-boot-manager

Boot entry manager for SigmaOS — systemd-boot/GRUB-style boot entries
with default selection, boot counting for A/B updates, and EFI variable
persistence.

- **Category:** Utilities
- **Kind:** boot_manager
- **Language:** Rust
- **License:** GPL-3.0-or-later

## What it does

- Models boot entries: title, EFI/Linux path, initrd, kernel cmdline,
  `OsKind` (`linux`, `sigmaos`, `recovery`, `windows`, `other`), options
- Default-entry selection and boot counting — the policy core for
  try-boot budgets and automatic fallback (pairs with `SigmaOS-ab-boot`'s
  slot state machine)
- EFI variable persistence model; a real backend writes loader entries —
  this crate is the tested entry/policy layer, not the on-disk writer

## CLI

```sh
sigmaos-boot list|status|entries          # inspect entries/state
sigmaos-boot add <args>                   # register a boot entry
sigmaos-boot remove <id>                  # drop an entry
sigmaos-boot default <id>                 # set default entry
sigmaos-boot boot <id>                    # mark an entry as booting (try count)
sigmaos-boot success <id>                 # confirm boot health (resets peer tries)
sigmaos-boot hide|unhide <id>             # entry visibility
sigmaos-boot timeout <secs>               # loader menu timeout
```

## Build & Test

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

## Relationship to the shipped boot path

`SigmaOS-ISO` installs GRUB (Arch track) or the d-i grub-efi path
(Debian track); this component is the SigmaOS-native entry/policy model
for a future transactional bootloader layer, not yet wired into the
shipped images.

## What's next

- Declared next milestone: Hardware and runtime integration
- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-ab-boot](https://github.com/AaryanSinghChauhan09/SigmaOS-ab-boot) — A/B slot state machine (try_boot/good/bad) — A/B bootloader slot management with try-boot and auto-rollback.
- [SigmaOS-grub](https://github.com/AaryanSinghChauhan09/SigmaOS-grub) — GRUB config/entry manager
- [SigmaOS-sigma-bootloader](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-bootloader) — modular Rust bootloader
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — shipped bootloaders
- [SigmaOS-efivar](https://github.com/AaryanSinghChauhan09/SigmaOS-efivar) — EFI variable runtime

## Depends on

- [SigmaOS-system](https://github.com/AaryanSinghChauhan09/SigmaOS-system) — Base system orchestration, process supervision, and resource management
