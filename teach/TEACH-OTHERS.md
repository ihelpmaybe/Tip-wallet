# How to teach Tip wallet

Short rules for instructors. Use with [COURSE.md](./COURSE.md) + [SPEECH.md](./SPEECH.md) + the PPTX.

## Before class

- [ ] Open https://ihelpmaybe.github.io/tip-wallet/  
- [ ] Confirm Releases `0.1.0` (or current) and the SHA-256 on the face still match  
- [ ] Prefer a spare Android / Graphene device for lab — never the learner’s only funds phone  
- [ ] Never handle or type anyone’s seed

## During class

1. **One path** — live face → checksum → sideload. No tour of unrelated apps.  
2. **Honesty first** — face-only repo; APK is the product binary; source not public yet.  
3. **Advance on the speech** — do not invent hardware / WalletConnect for v1.  
4. **Checksum out loud** — learner repeats the verify step.  
5. **Update-over-install** — say it twice if Tip is already installed.

## After class

Learner should be able to repeat: face vs APK · SHA-256 · update-over · seed on device · PulseChain 369.

## Failure modes (say these)

| Smell | Say |
|-------|-----|
| Asking for a seed to “help install” | Hard no. |
| Random APK mirror site | Only this org Releases + published hash. |
| Promising Trezor / WalletConnect in v1 | Not included — Desk owns hardware for now. |
| Uninstall to “clean install” | Wrong — can wipe the wallet on that phone. |
