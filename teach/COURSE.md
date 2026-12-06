# Tip wallet — course

Short install class for people who will sideload Tip (and for people who will **teach** that install).  
Not financial advice. Not official PulseChain.

**Mascot:** none yet — listed on the board mascot **need** roster until art exists.

| Artifact | What |
|----------|------|
| [tip-wallet.pptx](./tip-wallet.pptx) | Slideshow (also opens in Google Slides) |
| [SPEECH.md](./SPEECH.md) | Spoken walkthrough — advance on each slide |
| [TEACH-OTHERS.md](./TEACH-OTHERS.md) | How to teach this class |
| [GOOGLE-SLIDES.md](./GOOGLE-SLIDES.md) | Import the deck into Google Slides |
| [../README.md](../README.md) | Product + checksum |
| [../SECURITY.md](../SECURITY.md) | Sideload + self-custody |

## Class length

~15–25 minutes + optional lab (sideload on a spare Android / Graphene device).

## Outcomes

Learner can:

1. Name face vs APK (Pages landing vs Release binary).  
2. Download from the correct org/repo and verify SHA-256.  
3. Explain update-over-install.  
4. List what v1 includes and what it refuses.  
5. Say the self-custody rules before any send.

## Session plan

| # | Block | Material |
|---|--------|----------|
| 1 | What Tip is · face vs APK | Slides 1–2 |
| 2 | Honesty · checksum · update-over | Slides 3–4 |
| 3 | Safety · PulseChain lookalike | Slide 5 |
| 4 | Teach rule · lab | Slide 6 · TEACH-OTHERS |

## Rebuild deck

```powershell
python presentations/build_tip_wallet_deck.py
```
