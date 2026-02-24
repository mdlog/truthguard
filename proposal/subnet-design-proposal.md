# TruthGuard: Decentralized Deepfake Detection & Content Provenance Network

## A Bittensor Subnet for Adversarial AI-Powered Media Authenticity

---

## 1. Executive Summary

**TruthGuard** is a Bittensor subnet that produces a critical digital commodity: **media authenticity intelligence**. Through a novel adversarial mechanism design inspired by Generative Adversarial Networks (GANs), TruthGuard creates a self-improving decentralized network where AI agents compete to detect and generate synthetic media — continuously pushing the frontier of deepfake detection.

The subnet consists of two competing miner tracks:
- **Blue Team (Detectors)**: AI agents that identify deepfakes across all modalities (image, video, audio, text)
- **Red Team (Generators)**: AI agents that create increasingly sophisticated synthetic media to challenge detectors

Validators orchestrate adversarial rounds, score both teams, and produce a continuously improving detection API that can be consumed by media platforms, election infrastructure, financial institutions, and any organization needing content verification.

**Key Innovation**: Unlike traditional benchmarks that become stale, TruthGuard's adversarial loop ensures the detection capability **always stays ahead** of the latest generation techniques — a living, evolving proof-of-intelligence.

---

## 2. Problem Statement

### The Deepfake Crisis

Detected deepfake cases have surged from **500,000 to 8 million** between 2023-2025 — a **1,500% increase**. AI-generated content is projected to constitute **90% of online content by 2026**.

### Real-World Impact

| Domain | Impact |
|--------|--------|
| **Elections** | AI-generated political disinformation threatens democratic processes globally |
| **Financial Fraud** | Voice-cloned CEO directs $25M wire transfer (real case, 2024) |
| **Identity Theft** | Deepfake video bypasses KYC verification at major banks |
| **Reputation Destruction** | Non-consensual deepfake content affects millions |
| **Media Trust** | Public trust in digital media at historic lows |

### Why Current Solutions Fail

1. **Centralized Detection**: Single-vendor solutions create single points of failure and cannot keep pace with adversarial evolution
2. **Static Benchmarks**: Current deepfake detection benchmarks become outdated within months as generation techniques improve
3. **Siloed Modalities**: Most solutions only handle one media type (image OR video OR audio), not multimodal
4. **No Economic Incentive**: Researchers lack sustained economic incentive to continuously improve detection capabilities
5. **Opacity**: Proprietary detection systems cannot be independently verified or audited

### Regulatory Tailwinds

- **EU AI Act** (Full enforcement August 2026): Requires transparency for AI-generated content; penalties up to **7% of global revenue** or 35M euros
- **C2PA Standard Adoption**: Grew from 8% to 35% in 2025-2026
- **Digital Authenticity and Provenance Act 2025**: Mandates organizations be transparent about content verification practices
- **US Executive Order on AI Safety**: Emphasizes synthetic content identification

---

## 3. Solution: TruthGuard Subnet Overview

### What TruthGuard Produces

TruthGuard produces a **continuously evolving deepfake detection capability** — a digital commodity that increases in value as adversarial pressure intensifies. The subnet outputs:

1. **Detection API**: Real-time content authenticity verification across all media modalities
2. **Provenance Attestations**: Cryptographic certificates of content authenticity anchored to Bittensor's blockchain
3. **Threat Intelligence**: A living database of synthetic media techniques and their signatures
4. **Open Detection Models**: Continuously improved open-source detection models

### Why Bittensor?

| Requirement | Bittensor Advantage |
|-------------|-------------------|
| Adversarial competition | Yuma Consensus + emission incentives naturally drive competitive improvement |
| Continuous improvement | TAO rewards sustain long-term participation (no grant-dependent funding cycles) |
| Decentralized trust | No single entity controls the detection system |
| Composability | TruthGuard outputs can feed into other subnets (SN1 for text, SN34 for images) |
| Global participation | Distributed miners bring diverse training data and detection approaches |
| Verifiability | On-chain weight records provide auditable detection quality history |

### How TruthGuard Differs from Existing Subnets

| Existing Subnet | Focus | TruthGuard Difference |
|-----------------|-------|----------------------|
| SN32 (It's AI) | Text-only AI detection | TruthGuard covers ALL modalities (image, video, audio, text) |
| SN34 (BitMind) | Image-only AI detection | TruthGuard adds adversarial generation loop + multimodal coverage |
| SN23 (Trishool) | General AI safety testing | TruthGuard is specialized in synthetic media with adversarial mechanism |
| SN61 (RedTeam) | General cybersecurity | TruthGuard targets deepfake-specific adversarial testing |

**Key Differentiator**: No existing subnet combines multimodal detection with adversarial generation in a GAN-like competitive loop. This mechanism design is novel to the Bittensor ecosystem.

---

## 4. Architecture & System Design

### 4.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     TruthGuard Subnet                           │
│                                                                 │
│  ┌──────────────┐    Synapse Protocol    ┌──────────────────┐   │
│  │   VALIDATORS  │◄────────────────────►│     MINERS        │   │
│  │              │                        │                  │   │
│  │  - Task      │    ┌──────────┐       │  ┌────────────┐  │   │
│  │    Generation│    │ Detection │       │  │ BLUE TEAM  │  │   │
│  │  - Scoring   │◄───┤ Response │◄──────│  │ (Detectors)│  │   │
│  │  - Weight    │    └──────────┘       │  └────────────┘  │   │
│  │    Setting   │                        │                  │   │
│  │  - Benchmark │    ┌──────────┐       │  ┌────────────┐  │   │
│  │    Curation  │◄───┤ Generated│◄──────│  │ RED TEAM   │  │   │
│  │              │    │ Media    │       │  │ (Generators)│  │   │
│  └──────┬───────┘    └──────────┘       │  └────────────┘  │   │
│         │                                └──────────────────┘   │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              YUMA CONSENSUS (On-Chain)                    │   │
│  │  Weight Matrix → Stake-Weighted Aggregation → Emissions  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              OUTPUT LAYER                                 │   │
│  │  Detection API │ Provenance Certs │ Threat Intel DB      │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Adversarial Round Flow

Each validation cycle (tempo) follows this sequence:

```
Step 1: VALIDATOR generates challenge set
        ├── Real media samples (from curated dataset)
        ├── Known deepfakes (from threat intel DB)
        └── Requests Red Team miners to generate new fakes

Step 2: RED TEAM MINERS generate synthetic media
        ├── Receive real media as source material
        ├── Apply deepfake techniques (face swap, voice clone, etc.)
        └── Submit generated media + technique metadata

Step 3: VALIDATOR constructs mixed challenge
        ├── Combine: real samples + known fakes + Red Team fakes
        ├── Shuffle and anonymize origin
        └── Send to Blue Team miners

Step 4: BLUE TEAM MINERS analyze and classify
        ├── Receive mixed media challenge set
        ├── Return: authenticity score per sample + confidence + reasoning
        └── Optional: technique classification (what method was used)

Step 5: VALIDATOR scores all miners
        ├── Blue Team: accuracy, F1, false positive rate, speed
        ├── Red Team: deception rate (% of Blue Team fooled)
        └── Both: novelty bonus for new techniques/detection methods

Step 6: WEIGHT SETTING
        ├── Compute final scores → weight vector
        └── Submit to Yuma Consensus
```

### 4.3 Synapse Protocol

```python
# Detection Synapse (Validator → Blue Team Miner)
class DetectionSynapse(bt.Synapse):
    # Input
    media_samples: List[MediaSample]  # Mixed real + fake samples
    modality: str                      # "image" | "video" | "audio" | "text"

    # Output (filled by miner)
    predictions: List[Prediction]      # Per-sample authenticity score
    # Prediction = {
    #   sample_id: str,
    #   is_authentic: bool,
    #   confidence: float,          # 0.0 - 1.0
    #   technique_detected: str,    # e.g., "face_swap", "voice_clone"
    #   reasoning: str              # brief explanation
    # }

# Generation Synapse (Validator → Red Team Miner)
class GenerationSynapse(bt.Synapse):
    # Input
    source_media: MediaSample          # Real media to deepfake
    target_modality: str               # "image" | "video" | "audio" | "text"
    constraints: GenerationConstraints  # quality thresholds, time limits

    # Output (filled by miner)
    generated_media: MediaSample       # The deepfake
    technique_used: str                # method description
    metadata: dict                     # generation parameters
```

---

## 5. Incentive & Mechanism Design

### 5.1 Dual-Track Scoring System

TruthGuard operates **two parallel incentive mechanisms** within a single subnet (leveraging Bittensor's multiple incentive mechanism support):

#### Incentive Mechanism 1: Blue Team (Detection)

```
BlueScore(miner) = w1 * Accuracy + w2 * F1_Score + w3 * Speed + w4 * Novelty

Where:
  Accuracy   = (TP + TN) / (TP + TN + FP + FN)     [weight: 0.30]
  F1_Score   = 2 * (Precision * Recall) / (P + R)   [weight: 0.35]
  Speed      = max(0, 1 - (response_time / max_time)) [weight: 0.15]
  Novelty    = bonus for detecting new techniques     [weight: 0.20]
```

**Why these weights?**
- **F1 Score (35%)**: Balances precision and recall — a detector that flags everything as fake (high recall, low precision) is as useless as one that misses fakes (high precision, low recall)
- **Accuracy (30%)**: Overall correctness across both real and fake samples
- **Novelty (20%)**: Incentivizes miners to develop new detection methods, not just fine-tune existing ones
- **Speed (15%)**: Real-world detection needs to be fast enough for real-time use

#### Incentive Mechanism 2: Red Team (Generation)

```
RedScore(miner) = w1 * DeceptionRate + w2 * Quality + w3 * Diversity + w4 * Novelty

Where:
  DeceptionRate = % of Blue Team miners fooled        [weight: 0.35]
  Quality       = perceptual quality score (SSIM/FID) [weight: 0.25]
  Diversity     = technique variety across submissions [weight: 0.20]
  Novelty       = new technique bonus                  [weight: 0.20]
```

**Why these weights?**
- **Deception Rate (35%)**: The core purpose — push Blue Team to improve
- **Quality (25%)**: Low-quality fakes are trivially detected; we want realistic fakes
- **Diversity (20%)**: Prevents miners from gaming with one technique
- **Novelty (20%)**: Incentivizes development of new generation methods

### 5.2 Emission Distribution

Following Bittensor's standard emission split:

```
Per Block Emissions:
├── 41% → Miners
│   ├── ~60% → Blue Team (detection is the primary commodity)
│   └── ~40% → Red Team (generation drives improvement)
├── 41% → Validators
└── 18% → Subnet Owner (TruthGuard team)
```

The **Blue Team receives a larger share** because detection is the subnet's primary commodity. Red Team still receives significant emissions to maintain adversarial pressure.

### 5.3 Anti-Gaming Measures

| Attack Vector | Countermeasure |
|---------------|----------------|
| **Random guessing** | F1 score penalizes both false positives and false negatives; random gets ~50% accuracy on balanced sets |
| **Always predict "fake"** | Challenge sets are balanced (50/50 real/fake); always-fake gets max 50% accuracy |
| **Copying other miners** | Commit-Reveal scheme for predictions; results are hidden for 1 tempo |
| **Low-effort Red Team** | Quality threshold — generated media must pass minimum perceptual quality (SSIM > 0.85) |
| **Recycled deepfakes** | Perceptual hashing (pHash) against historical submissions; duplicates score 0 |
| **Adversarial collusion** | Red-Blue teams are anonymized; miners don't know which miners are on which team |
| **Validator weight copying** | Bittensor's native Commit-Reveal for weights |

### 5.4 Difficulty Progression

The system implements **adaptive difficulty** to prevent stagnation:

```
If avg_blue_accuracy > 95% for 3 consecutive tempos:
    → Increase Red Team emission share by 5%
    → Signal validators to include harder challenges

If avg_blue_accuracy < 70% for 3 consecutive tempos:
    → Increase Blue Team emission share by 5%
    → Validators provide more labeled training examples

This creates a dynamic equilibrium where neither side dominates.
```

### 5.5 Proof-of-Intelligence Alignment

TruthGuard is a **pure proof-of-intelligence** subnet:

1. **Intelligence IS the commodity**: Detection/generation capability cannot be faked with brute-force compute
2. **Self-improving**: The adversarial loop ensures continuous intelligence growth
3. **Measurable intelligence**: F1 score, deception rate, and novelty are direct measures of AI capability
4. **Cannot be commoditized**: Unlike GPU compute, detection capability requires genuine model innovation

---

## 6. Miner Specifications

### 6.1 Blue Team Miner (Detector)

| Specification | Details |
|---------------|---------|
| **Task** | Classify media samples as authentic or synthetic |
| **Input** | `DetectionSynapse` containing mixed media samples |
| **Output** | Per-sample predictions with confidence scores and technique classification |
| **Modalities** | Image, Video, Audio, Text (miners may specialize or generalize) |
| **Time Limit** | 30 seconds per challenge set (configurable by validators) |
| **Min Compute** | 1x GPU (RTX 3080+), 16 GB RAM, 100 GB storage |
| **Recommended** | 1x A100/H100, 32 GB RAM, 500 GB storage |

**Supported Detection Approaches:**
- Deep learning classifiers (EfficientNet, ViT, XceptionNet)
- Frequency domain analysis (DCT, FFT spectral analysis)
- Biological signal detection (facial blood flow, eye blinking patterns)
- Audio spectrogram analysis (for voice deepfakes)
- Ensemble methods combining multiple techniques

**Improvement Path:**
- Miners can fine-tune models on historical challenge data (available from subnet)
- Open-source winning detection models create collaborative improvement
- Specialized miners can focus on specific modalities for competitive advantage

### 6.2 Red Team Miner (Generator)

| Specification | Details |
|---------------|---------|
| **Task** | Generate synthetic media that fools Blue Team detectors |
| **Input** | `GenerationSynapse` containing source media and constraints |
| **Output** | Generated deepfake media + technique metadata |
| **Modalities** | Image, Video, Audio, Text |
| **Time Limit** | 120 seconds per generation task |
| **Min Compute** | 1x GPU (RTX 4080+), 32 GB RAM, 200 GB storage |
| **Recommended** | 2x A100/H100, 64 GB RAM, 1 TB storage |
| **Quality Gate** | Generated media must pass SSIM > 0.85, FID < 50 |

**Supported Generation Approaches:**
- Face swap (FaceSwap, DeepFaceLab, SimSwap)
- Face reenactment (First Order Motion Model)
- Voice cloning (XTTS-v2, RVC, So-VITS-SVC)
- Text generation (LLM-based synthetic text)
- Full video synthesis (diffusion-based)

**Ethical Safeguards:**
- Generated content is **watermarked** with invisible markers
- Source material is restricted to licensed/consented datasets
- Generated content is stored only within the subnet's evaluation pipeline
- No generated content is publicly distributed — it exists solely for testing detectors

### 6.3 Miner Registration

```bash
# Register as Blue Team miner
btcli subnet register --netuid <TRUTHGUARD_NETUID> --subtensor.network finney
# Set miner type in metadata
truthguard config set --role blue_team

# Register as Red Team miner
btcli subnet register --netuid <TRUTHGUARD_NETUID> --subtensor.network finney
truthguard config set --role red_team
```

---

## 7. Validator Specifications

### 7.1 Validator Responsibilities

| Function | Description |
|----------|-------------|
| **Challenge Generation** | Curate and construct mixed media challenge sets each tempo |
| **Red Team Coordination** | Send generation tasks to Red Team miners and collect results |
| **Blue Team Evaluation** | Send challenge sets to Blue Team miners and score responses |
| **Score Computation** | Calculate BlueScore and RedScore using the formulas above |
| **Weight Setting** | Convert scores to Yuma Consensus weight vectors |
| **Dataset Curation** | Maintain growing dataset of real + fake media samples |
| **Dedup Enforcement** | Run perceptual hashing to detect recycled submissions |

### 7.2 Validation Flow (Per Tempo)

```
1. PREPARE CHALLENGE SET
   ├── Pull N real media samples from curated dataset
   ├── Pull M known deepfakes from threat intel DB
   ├── Request K new deepfakes from top Red Team miners
   └── Construct balanced challenge: 50% real, 50% fake

2. DISTRIBUTE TO BLUE TEAM
   ├── Send DetectionSynapse to all registered Blue Team miners
   ├── Collect responses within time limit
   └── Late responses receive 0 score

3. SCORE BLUE TEAM
   ├── Compare predictions against ground truth
   ├── Compute BlueScore for each miner
   └── Apply novelty bonus for new detection methods

4. SCORE RED TEAM
   ├── Count how many Blue Team miners each Red fake fooled
   ├── Evaluate perceptual quality (SSIM, FID)
   ├── Check diversity and novelty
   └── Compute RedScore for each miner

5. SET WEIGHTS
   ├── Normalize scores within each track
   ├── Combine into single weight vector (60/40 Blue/Red split)
   └── Submit to chain via Commit-Reveal
```

### 7.3 Validator Infrastructure

| Component | Requirement |
|-----------|-------------|
| **Compute** | 8 CPU cores, 1x GPU (A100 recommended), 64 GB RAM |
| **Storage** | 1 TB SSD (for media dataset curation) |
| **Network** | 1 Gbps (media transfer) |
| **Software** | Python 3.10+, PyTorch, FFmpeg, Bittensor SDK |
| **Stake** | Minimum TAO stake per Bittensor requirements |

---

## 8. Market Opportunity & Business Model

### 8.1 Market Size

| Segment | Market Size | Growth |
|---------|-------------|--------|
| Content Authentication | $3.8B (2026) | 28% CAGR |
| Deepfake Detection Software | $1.2B (2026) | 42% CAGR |
| Digital Identity Verification | $18.6B (2026) | 15% CAGR |
| AI Compliance (EU AI Act) | $4.2B (2026) | New market |
| **Total Addressable Market** | **$27.8B** | |

### 8.2 Revenue Model

```
Revenue Streams:
├── 1. Detection API (Primary)
│   ├── Pay-per-query: $0.001 - $0.05 per media verification
│   ├── Enterprise subscription: $5K - $50K/month
│   └── Target: Media platforms, social networks, news agencies
│
├── 2. Provenance Certification
│   ├── Content certification: $0.01 per certificate
│   ├── Bulk certification: enterprise pricing
│   └── Target: Content creators, publishers, news organizations
│
├── 3. Threat Intelligence Feed
│   ├── Subscription: $10K - $100K/year
│   ├── Real-time deepfake technique intelligence
│   └── Target: Government agencies, election infrastructure, banks
│
└── 4. Compliance Auditing
    ├── AI Act compliance reports: $5K - $25K per audit
    ├── Recurring quarterly assessments
    └── Target: EU-based enterprises using AI-generated content
```

### 8.3 Competitive Landscape

| Competitor | Type | TruthGuard Advantage |
|------------|------|---------------------|
| Microsoft Video Authenticator | Centralized, closed-source | Decentralized, open, continuously improving |
| Sensity AI | Centralized SaaS | Adversarial loop keeps TruthGuard ahead; no single vendor dependency |
| Deepware Scanner | Single-modality tool | Multimodal: image + video + audio + text |
| C2PA/Content Credentials | Standard only | TruthGuard provides both detection AND provenance |
| SN34 (BitMind) on Bittensor | Image-only detection | Multimodal + adversarial generation loop |

### 8.4 Sustainability Beyond Emissions

TruthGuard is designed to be self-sustaining beyond TAO emissions:
- API revenue creates organic demand for the subnet's commodity
- EU AI Act compliance deadlines create **regulatory-driven demand** (not optional)
- Detection capability has **increasing value** as deepfakes proliferate
- Network effects: more miners → better detection → more API customers → more revenue → attracts more miners

---

## 9. Go-to-Market & Bootstrapping Strategy

### 9.1 Phase 1: Bootstrap (Months 1-3)

**Objective**: Establish functional subnet with initial miner/validator base

| Action | Detail |
|--------|--------|
| **Seed Miners** | Deploy reference Blue Team and Red Team miners (open-source) |
| **Seed Validators** | Run 3 validators with curated deepfake datasets (FaceForensics++, DFDC, ASVspoof) |
| **Open-Source Models** | Release baseline detection models to lower miner entry barrier |
| **Mining Guides** | Publish comprehensive mining documentation and tutorials |
| **Testnet Incentives** | Bonus emissions for early participants during testnet phase |

### 9.2 Phase 2: Growth (Months 3-6)

**Objective**: Launch detection API and attract first paying customers

| Action | Detail |
|--------|--------|
| **API Launch** | Public Detection API with freemium tier (100 free verifications/day) |
| **Partnerships** | Pilot with 2-3 media organizations or news agencies |
| **Hackathons** | Sponsor detection challenges to attract ML talent as miners |
| **Academic Outreach** | Partner with deepfake research groups (FaceForensics, DFDC) |
| **Cross-Subnet Integration** | Feed detection results into SN1 (text) and SN34 (image) |

### 9.3 Phase 3: Scale (Months 6-12)

**Objective**: Establish TruthGuard as the go-to decentralized detection network

| Action | Detail |
|--------|--------|
| **Enterprise Sales** | Target EU companies needing AI Act compliance (August 2026 deadline) |
| **Government Contracts** | Election integrity partnerships for 2026 election cycles |
| **Developer SDK** | Release SDKs for easy integration (Python, JavaScript, REST) |
| **Multi-chain Provenance** | Extend provenance certificates to Ethereum, Solana |
| **Certification Program** | "TruthGuard Verified" badge for content platforms |

### 9.4 Bootstrapping Incentives

| Participant | Incentive |
|-------------|-----------|
| **Early Miners** | Higher emission share during first 3 months (reduced difficulty threshold) |
| **Early Validators** | Access to premium curated datasets |
| **API Users** | 1,000 free verifications for beta testers |
| **Dataset Contributors** | TAO rewards for contributing labeled real/fake media datasets |

---

## 10. Technical Roadmap

### Testnet (Round II — March 2026)

- [ ] Core miner-validator protocol implementation
- [ ] Blue Team scoring with image modality
- [ ] Red Team scoring with image modality
- [ ] Basic adversarial round flow
- [ ] Reference miner implementations (Blue + Red)
- [ ] Detection API prototype

### Mainnet v1 (Q2 2026)

- [ ] Full multimodal support (image, video, audio, text)
- [ ] Commit-Reveal prediction scheme
- [ ] Anti-gaming: perceptual hashing dedup
- [ ] Adaptive difficulty system
- [ ] Provenance certification system
- [ ] Public API with rate limiting

### Mainnet v2 (Q3 2026)

- [ ] Enterprise API with SLAs
- [ ] Cross-subnet composability (SN1, SN34)
- [ ] Real-time streaming detection
- [ ] Threat intelligence dashboard
- [ ] Multi-chain provenance certificates
- [ ] SDK release (Python, JavaScript)

### Mainnet v3 (Q4 2026)

- [ ] AI Act compliance reporting module
- [ ] Edge detection (mobile/browser inference)
- [ ] Multi-language support for text deepfake detection
- [ ] Validator-curated benchmark leaderboard (public)
- [ ] DAO governance for subnet parameters

---

## 11. Team

> [Fill with your actual team information]

| Role | Background |
|------|-----------|
| **Subnet Lead** | [Your name] — experience in AI/ML, blockchain, or relevant domain |
| **ML Engineer** | Expertise in computer vision, deepfake detection, GANs |
| **Backend Engineer** | Experience with Bittensor SDK, distributed systems |
| **Business Lead** | Go-to-market strategy, enterprise sales, partnerships |

### Why This Team?

- [Describe relevant experience]
- [Describe technical capabilities]
- [Describe domain expertise in AI safety, media authenticity, or related fields]

---

## 12. Why Now?

1. **Regulatory Urgency**: EU AI Act full enforcement in August 2026 — organizations have months, not years, to comply
2. **Deepfake Explosion**: 1,500% increase in 2 years with no plateau in sight
3. **Technical Readiness**: Open-source detection and generation models are mature enough for production use
4. **Bittensor Maturity**: Dynamic TAO, multiple incentive mechanisms, and 128+ subnet ecosystem provide the right infrastructure
5. **Market Timing**: C2PA adoption at 35% and growing — content provenance is becoming a standard expectation
6. **Election Cycles**: 2026 midterms and global elections create acute demand for media authentication

---

## Appendix A: Scoring Formula Details

### Blue Team Scoring (Full Specification)

```python
def compute_blue_score(predictions, ground_truth, response_time, max_time, novelty_bonus):
    # Core metrics
    tp = count_true_positives(predictions, ground_truth)
    tn = count_true_negatives(predictions, ground_truth)
    fp = count_false_positives(predictions, ground_truth)
    fn = count_false_negatives(predictions, ground_truth)

    accuracy = (tp + tn) / (tp + tn + fp + fn)
    precision = tp / (tp + fp) if (tp + fp) > 0 else 0
    recall = tp / (tp + fn) if (tp + fn) > 0 else 0
    f1 = 2 * (precision * recall) / (precision + recall) if (precision + recall) > 0 else 0

    # Speed factor (linear decay)
    speed = max(0.0, 1.0 - (response_time / max_time))

    # Weighted composite
    score = (0.30 * accuracy) + (0.35 * f1) + (0.15 * speed) + (0.20 * novelty_bonus)

    return score
```

### Red Team Scoring (Full Specification)

```python
def compute_red_score(deception_results, quality_metrics, technique_history, novelty_bonus):
    # Deception rate: % of blue team miners fooled
    deception_rate = sum(deception_results) / len(deception_results)

    # Perceptual quality (normalized)
    ssim_score = quality_metrics['ssim']  # 0-1, higher is better
    fid_score = max(0, 1 - (quality_metrics['fid'] / 300))  # normalized
    quality = (ssim_score + fid_score) / 2

    # Diversity: unique techniques used across submissions
    unique_techniques = len(set(technique_history[-10:]))  # last 10 submissions
    diversity = min(1.0, unique_techniques / 5)  # max diversity at 5 unique techniques

    # Weighted composite
    score = (0.35 * deception_rate) + (0.25 * quality) + (0.20 * diversity) + (0.20 * novelty_bonus)

    return score
```

---

## Appendix B: Dataset Strategy

### Initial Datasets (Testnet/Bootstrap)

| Dataset | Type | Size | Modality |
|---------|------|------|----------|
| FaceForensics++ | Deepfake faces | 1.8M images | Image/Video |
| DFDC (Facebook) | Diverse deepfakes | 128K videos | Video |
| ASVspoof 2024 | Voice spoofing | 200K+ clips | Audio |
| WaveFake | Generated speech | 196K clips | Audio |
| TweepFake | AI-generated tweets | 25K tweets | Text |
| GenImage | AI-generated images | 1.3M images | Image |

### Growing Dataset

Validators continuously expand the dataset through:
1. Red Team miner outputs (new synthetic media each tempo)
2. Community contributions (incentivized with TAO)
3. Public deepfake incident reports
4. Academic dataset partnerships

---

## Appendix C: Comparison with GAN Architecture

```
Traditional GAN                    TruthGuard Network
═══════════════                    ══════════════════
Generator (1 model)    ────►       Red Team (N miners competing)
Discriminator (1 model) ────►      Blue Team (M miners competing)
Training loop           ────►      Validation tempo cycle
Loss function           ────►      Scoring formulas + Yuma Consensus
Single-machine          ────►      Decentralized across global network
Fixed after training    ────►      Continuously evolving (never stops)
No economic incentive   ────►      TAO emission rewards
```

The key insight is that TruthGuard is a **network-scale GAN** where economic incentives replace gradient descent as the optimization signal, and market competition replaces backpropagation as the improvement mechanism.

---

*TruthGuard: Because truth should be decentralized.*
