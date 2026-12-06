# Tip wallet

PulseChain-first **Android** soft wallet for tips and short holds.

**Live face:** https://ihelpmaybe.github.io/tip-wallet/  
**APK:** [Tip-Wallet.apk (0.1.0)](https://github.com/ihelpmaybe/Tip-wallet/releases/download/0.1.0/Tip-Wallet.apk)  
**License:** [MIT](./LICENSE)

## What it does

- Scan / paste PulseChain payment QRs and links (**EIP-681**)
- Send and receive on PulseChain (chain id `369`)
- PulseX swap with a **0%** Tip fee
- Seed phrase and private key backup on device

Native PLS and ERC-20 transfers only. Contract-call pay links are rejected.

## Not included (on purpose)

- Hardware wallets
- Website connect / WalletConnect
- Multi-chain portfolio clouds

## Install

1. Download the APK from [Releases](https://github.com/ihelpmaybe/Tip-wallet/releases).
2. Sideload on Android (Graphene / Obtainium / direct). Not a Play Store listing.
3. If Tip is already installed, **update over it** — do not uninstall first, or you can lose the wallet on that phone.
4. Verify the SHA-256 below against the file you downloaded.

### Checksum (0.1.0)

| File | SHA-256 |
|------|---------|
| `Tip-Wallet.apk` | `932bf3e838f15a76f0bf77b5399eed05a647cfd9e24d7011b528bc27f00a1760` |

## Safety

- Self-custody: your seed stays on the device.
- Never share your seed or private key.
- Double-check **address**, **token**, **amount**, and **PulseChain** before you confirm.
- PulseChain receive addresses often look like Ethereum ones — confirm the network before moving funds.
- On-chain sends cannot be undone.
- Not financial advice. Not official PulseChain.

## Network

- **PulseChain** `369`
- Optional Testnet V4 `943` in Settings
- English UI only for now

## Repo layout

This public repo is the **product face**: `index.html` peek (same as hub Pages), install notes, checksums, and release APKs.

Full Android app source is **not** published here yet. Status and rules: [TIP0-source.md](./TIP0-source.md). Do not invent a second soft wallet — wait for the real Tip tree.

| Doc | Role |
|-----|------|
| [SECURITY.md](./SECURITY.md) | Sideload + self-custody notes |
| [read.me](./read.me) | Short sideload card |
| [NOTES.md](./NOTES.md) | Product notes |
| [TODO.md](./TODO.md) | Program backlog |
| [AGENTS.md](./AGENTS.md) | Contributor routing |
| [teach/COURSE.md](./teach/COURSE.md) | Install class index |

## License / lineage

MIT. PulseChain-first product built from a fork of Rabby Mobile (lineage, not identity).
