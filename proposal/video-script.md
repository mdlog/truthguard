# TruthGuard — Video Script (7-8 minutes)

> Explanation video for Bittensor Subnet Ideathon submission

---

## OPENING — The Hook (0:00 - 0:45)

**[Visual: News montage — deepfake incidents, AI-generated content, fraud cases]**

**NARRATOR:**
"In 2025, over 8 million deepfakes were detected worldwide. A CEO's voice was cloned to steal 25 million dollars in a single phone call. Politicians appeared in videos saying things they never said. And experts predict that by the end of 2026, 90% of online content could be AI-generated.

The question is no longer IF you've seen a deepfake — it's whether you knew it was one.

Today, we're introducing TruthGuard — a Bittensor subnet that turns the deepfake crisis into an opportunity for decentralized AI."

---

## SECTION 1 — The Problem (0:45 - 2:00)

**[Visual: Statistics with animated infographics]**

**NARRATOR:**
"Let's talk about why current solutions are failing.

Centralized deepfake detection tools — like those from Microsoft or Sensity AI — suffer from three critical problems:

**First, they go stale.** A detection model trained today becomes ineffective within months as generation techniques evolve. It's an arms race, and static benchmarks always lose.

**Second, they're siloed.** Most tools handle only one media type — images OR video OR audio. But deepfakes are multimodal. A convincing attack combines a cloned voice with a swapped face.

**Third, there's no sustained economic incentive.** Academic researchers publish a paper, maybe release a model, and move on. There's no engine driving continuous improvement.

**[Visual: Show EU AI Act logo, August 2026 deadline]**

And the stakes are getting higher. The EU AI Act takes full effect in August 2026. Organizations face penalties up to 7% of their global revenue for non-compliance with AI-generated content transparency requirements. Content provenance isn't optional anymore — it's the law."

---

## SECTION 2 — The Solution: TruthGuard (2:00 - 3:30)

**[Visual: TruthGuard logo animation → architecture diagram appears]**

**NARRATOR:**
"TruthGuard is a Bittensor subnet that solves these problems through a novel idea: what if we designed an entire network as a GAN — a Generative Adversarial Network — but at the scale of a decentralized network?

Here's how it works.

TruthGuard has two types of miners:

**[Visual: Blue shield icon]**
**Blue Team miners** are detectors. They analyze media — images, videos, audio, text — and determine if it's authentic or synthetic. They compete to be the most accurate, fastest, and most innovative detectors.

**[Visual: Red sword icon]**
**Red Team miners** are generators. They create deepfakes — face swaps, voice clones, synthetic text — specifically designed to fool the Blue Team. They compete to be the most deceptive.

**[Visual: Adversarial loop animation — arrows cycling between Red and Blue]**

The magic is in the loop. When Red Team creates better fakes, Blue Team is forced to develop better detection. When Blue Team improves, Red Team must innovate new techniques. Both sides continuously push each other forward.

In a traditional GAN, gradient descent drives improvement. In TruthGuard, **TAO emission rewards** drive improvement. Economic incentives become the optimization signal. Market competition becomes the backpropagation.

The result? A detection system that **never stops improving** — because the economic incentive never stops."

---

## SECTION 3 — Mechanism Design (3:30 - 5:00)

**[Visual: Scoring formulas appear, color-coded]**

**NARRATOR:**
"Let me walk you through TruthGuard's incentive mechanism — the heart of this subnet.

Each validation cycle — or tempo — follows six steps:

**[Visual: Animated flow diagram]**

Step 1: Validators create a challenge set mixing real media with known deepfakes.

Step 2: Red Team miners receive source material and generate new deepfakes.

Step 3: Validators combine everything — real samples, known fakes, and fresh Red Team fakes — into a balanced 50/50 challenge.

Step 4: Blue Team miners analyze the mixed set and submit their predictions.

Step 5: Validators score everyone.

**[Visual: Blue scoring formula]**

Blue Team miners are scored on four dimensions: Accuracy at 30%, F1 Score at 35% — which balances precision and recall — Speed at 15%, and a Novelty bonus at 20% for developing new detection techniques.

**[Visual: Red scoring formula]**

Red Team miners are scored on: Deception Rate at 35% — how many Blue miners they fooled — Perceptual Quality at 25%, Technique Diversity at 20%, and Novelty at 20%.

**[Visual: Anti-gaming measures table]**

And we've built in robust anti-gaming measures. Random guessing caps at 50% on balanced sets. Commit-Reveal prevents prediction copying. Perceptual hashing catches recycled deepfakes. And team assignments are anonymized to prevent collusion.

Step 6: Validators submit weight vectors to Yuma Consensus, and emissions are distributed. Blue Team receives 60% of miner emissions because detection is our primary commodity. Red Team receives 40% to maintain adversarial pressure."

---

## SECTION 4 — Market & Business Model (5:00 - 6:15)

**[Visual: Market size circles — TAM/SAM/SOM]**

**NARRATOR:**
"TruthGuard isn't just technically interesting — it addresses a massive and growing market.

The total addressable market across content authentication, deepfake detection, digital identity verification, and AI compliance is approximately 28 billion dollars, with the deepfake detection segment alone growing at 42% annually.

**[Visual: Revenue streams diagram]**

TruthGuard generates revenue through four streams:

First, a **Detection API** — pay-per-query for media verification. Think of it as Stripe for content authenticity.

Second, **Provenance Certificates** — cryptographic proof that content is authentic, anchored to Bittensor's blockchain.

Third, a **Threat Intelligence Feed** — real-time intelligence on deepfake techniques for government agencies and election infrastructure.

Fourth, **Compliance Auditing** — helping EU companies meet AI Act requirements before the August 2026 deadline.

**[Visual: Comparison table with competitors]**

What sets TruthGuard apart from existing solutions? We're the only platform that is decentralized, multimodal, self-improving through adversarial competition, AND open-source. No single vendor dependency. No static benchmarks. No single point of failure."

---

## SECTION 5 — Why Bittensor? Why Now? (6:15 - 7:15)

**[Visual: Bittensor ecosystem diagram with TruthGuard highlighted]**

**NARRATOR:**
"Why build this on Bittensor?

Because Bittensor provides exactly what TruthGuard needs: an economic engine for continuous AI improvement. Yuma Consensus naturally drives competitive optimization. TAO emissions sustain long-term participation. And the dual incentive mechanism support lets us run Red and Blue teams as parallel competition tracks within a single subnet.

**[Visual: Timeline — deepfakes, EU AI Act, C2PA, Bittensor milestones]**

And the timing is perfect. Deepfakes are exploding. The EU AI Act enforces in six months. Content provenance standards like C2PA are reaching mainstream adoption. And Bittensor's infrastructure — with Dynamic TAO, multiple incentive mechanisms, and 128+ subnets — is mature enough to support exactly this kind of sophisticated mechanism design.

TruthGuard is also designed for cross-subnet composability. Our detection results can feed into SN1 for text verification, SN34 for image analysis, and any future media-focused subnet. We don't just detect deepfakes — we make the entire Bittensor ecosystem more trustworthy."

---

## CLOSING — Call to Action (7:15 - 7:45)

**[Visual: TruthGuard logo + team photo + contact info]**

**NARRATOR:**
"TruthGuard is a network-scale GAN for media authenticity. We turn the deepfake arms race into a feature, not a bug — using economic incentives to drive continuous AI improvement.

We're ready for Round II. We have the mechanism design, the technical architecture, and the team to deliver a functional implementation on the Bittensor testnet.

Because in a world where seeing is no longer believing, truth should be decentralized.

We are TruthGuard. Thank you."

**[Visual: Fade to logo + website + social links]**

---

## PRODUCTION NOTES

### Equipment Needed
- Screen recording software (OBS Studio, Loom, or similar)
- Slide presentation tool (Canva, Figma, Google Slides)
- Optional: voiceover recording (any USB microphone)
- Optional: background music (royalty-free, subtle)

### Visual Assets Needed
- TruthGuard logo (can be designed with AI tools)
- Architecture diagrams (from the proposal)
- Animated flowcharts (Canva or After Effects)
- Statistics infographics
- Comparison tables

### Tips for a Strong Video
1. **Keep pace steady** — don't rush through mechanism design
2. **Show, don't just tell** — use diagrams and animations heavily
3. **Demo if possible** — even a prototype deepfake detection demo adds huge credibility
4. **Professional audio** — clear voiceover is more important than fancy visuals
5. **Call to action** — end with confidence and clarity about what you're asking for

### Estimated Timing
| Section | Duration |
|---------|----------|
| Opening / Hook | 0:45 |
| Problem | 1:15 |
| Solution | 1:30 |
| Mechanism Design | 1:30 |
| Market & Business | 1:15 |
| Why Bittensor / Why Now | 1:00 |
| Closing | 0:30 |
| **Total** | **~7:45** |
