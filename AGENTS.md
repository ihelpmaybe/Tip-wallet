# Agent / contributor notes

You are helping **ihelpmaybe** and contributor **[@togosh](https://github.com/togosh)** on Tip wallet and related PulseChain tooling.

## This repo

Public **face only**: Pages landing, checksums, install safety, release APKs.  
Full Android app source is **not** here yet — see [TIP0-source.md](./TIP0-source.md).

## Do

- Keep the live face honest: dark-first, update-over-install warning, SHA-256, TIP0 source status.
- Prefer wrapping existing Pulse / Desk / PulseX paths over inventing a second soft wallet.
- Hardware wallets stay out of Tip v1; Desk owns Trezor UX until TIP2 is explicitly opened.

## Don’t

- Invent a greenfield Android wallet while Tip source is pending.
- Pretend WalletConnect / hardware support ships in v1.
- Put seeds, private keys, or real `.env` values in this tree.
- Claim official PulseChain affiliation.

## Load order

1. [README.md](./README.md) + [SECURITY.md](./SECURITY.md)  
2. [TIP0-source.md](./TIP0-source.md)  
3. [TODO.md](./TODO.md) for a claimed id  
4. [NOTES.md](./NOTES.md) if blocked  

Program backlog pointers (optional): pulse-trezor `PRIORITY.md` / `ROADMAP.md` on the same org.
