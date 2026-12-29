# Phoenyx Ignis

[Portfolio](https://github.com/Unmute1-Ai/Unmute1ai#readme) · [Engineering](https://github.com/Unmute1-Ai/U1Ai#readme) · [Security evidence](https://github.com/Unmute1-Ai/glass-box#readme)

Phoenyx Ignis is a small, auditable recovery environment built on Alpine Linux.
It inventories a machine, connects to Wi-Fi, evaluates repair policy, performs
explicit recovery primitives, and writes signed repair receipts.

> **Status:** early development. Always keep a verified backup. Ignis defaults
> to dry-run behavior and does not make a repair unless policy allows it.

## Visual walkthrough

![ignis --help and the repair primitive's options](docs/walkthrough/01-cli-help.png)
The `ignis` CLI: `twin`, `wifi`, and `repair`, plus the options of the `windows-bootmanager-entry` primitive.

![ignis twin writing a Machine Twin JSON inventory](docs/walkthrough/02-machine-twin.png)
`ignis twin` records block devices, firmware, host, and network state as JSON before anything is changed.

![Dry-run repair producing a planned, unsigned receipt](docs/walkthrough/03-repair-dry-run.png)
A `--dry-run` repair against a fixture ESP returns the exact `efibootmgr` plan and the policy reasons that would block a live run. Nothing is executed.

![Dry-run repair producing an HMAC-SHA256 signed receipt](docs/walkthrough/04-signed-receipt.png)
With a throwaway 32-byte key in `IGNIS_RECEIPT_KEY_FILE` and the packaged policy, the receipt is signed and written to `/var/lib/ignis/receipts/`.

![Receipt verification detecting a tampered receipt](docs/walkthrough/05-receipt-verification.png)
`ReceiptSigner.verify` accepts the stored receipt and rejects it once its `status` field is altered.

![Approval, disk-path, and missing-loader refusals](docs/walkthrough/06-safety-refusals.png)
Fail-safe refusals: `--approve` is denied without UEFI firmware, a non-`/dev` disk is rejected, and a missing Windows loader stops the run (each exits non-zero before any command runs).

![pytest and ruff passing](docs/walkthrough/07-tests-and-lint.png)
The test suite (13 tests) and `ruff check .` pass.

Captured 2026-12-28 from a real run of `ignis` 0.1.0, installed with `python3 -m pip install --break-system-packages --no-deps /opt/phoenyx-ignis` (as in `install.sh`) into an Alpine 3.20 minirootfs chroot under WSL2, with private UTS and network namespaces (hostname `phoenyx`, loopback only). These are terminal transcripts rendered to HTML and screenshotted with headless Edge (Playwright). The ESP is a fixture directory, not a real partition, and `efibootmgr` was not installed, so no firmware entry was ever written. `ignis wifi` is not shown because the environment has no wireless adapter or `iwd`.

## Features

- Alpine Linux recovery image builder
- Python 3.12 application with no required runtime dependencies
- Wi-Fi discovery and connection through Alpine's `iwd`
- Machine Twin JSON inventory for reproducible diagnostics
- Policy engine with primitive allowlists and approval requirements
- `repair.windows.bootmanager_entry` UEFI repair primitive
- Canonical, HMAC-SHA256 signed repair receipts
- Unit tests and GitHub Actions CI

## Quick start

On Alpine Linux:

```sh
./install.sh
ignis twin --output machine-twin.json
ignis wifi scan
ignis wifi connect "My Network"
```

Build a bootable Alpine recovery ISO (requires root, Alpine, and network
access):

```sh
sudo ./build-iso.sh
```

The ISO and its SHA-256 checksum are written to `dist/`. It supports UEFI and
legacy BIOS boot and installs the `ignis` command during startup.
CI also publishes both files as the `phoenyx-ignis-iso` workflow artifact.

Build an Alpine minirootfs recovery archive instead:

```sh
sudo ./build-alpine.sh
```

Build outputs are written to `dist/`. Set `ALPINE_VERSION`, `ALPINE_MIRROR`,
or `TARGET_ARCH` to customize a build.

## Repair workflow

First inspect the intended operation:

```sh
ignis repair windows-bootmanager-entry \
  --esp /mnt/esp --disk /dev/sda --part 1 --dry-run
```

Then provide explicit approval and a receipt signing key:

```sh
export IGNIS_RECEIPT_KEY_FILE=/run/secrets/receipt.key
ignis repair windows-bootmanager-entry \
  --esp /mnt/esp --disk /dev/sda --part 1 --approve
```

The EFI System Partition must contain
`EFI/Microsoft/Boot/bootmgfw.efi`. The primitive uses `efibootmgr` and refuses
to proceed if the loader is missing, policy denies the operation, or approval
is absent.

Generate a key with restrictive permissions:

```sh
umask 077
head -c 32 /dev/urandom > /run/secrets/receipt.key
```

See [docs/architecture.md](docs/architecture.md),
[docs/recovery-runbook.md](docs/recovery-runbook.md), and
[docs/policy.md](docs/policy.md) for details.

## Development

```sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[dev]'
pytest
ruff check .
```

## Security

Please read [SECURITY.md](SECURITY.md). Repairs are privileged operations;
review the generated plan and keep receipt keys off persistent recovery media.

## License

MIT — see [LICENSE](LICENSE).
