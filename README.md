# SentinelVerify

**Verification infrastructure for the synthetic-media era.**

SentinelVerify detects AI-generated and tampered identity documents — passports, driver licenses, state IDs, residency cards, utility bills — for institutions whose existing KYC stack was built before generative AI made document fabrication a $15, five-minute commodity.

[![Status: Active development](https://img.shields.io/badge/status-active%20development-2ea44f)]() [![License: Proprietary](https://img.shields.io/badge/license-proprietary-red)](LICENSE) [![Compliance: NIST AI RMF aligned](https://img.shields.io/badge/compliance-NIST%20AI%20RMF-informational)]()

---

## Why this exists

By 2026, a competent fraudster no longer needs Photoshop, a printer, or insider knowledge of a state DMV's template. They need a $20 subscription, a face photo, and three minutes. The same generative tools that power legitimate creative work — diffusion image models, large language models, voice clones — are being repurposed at scale to produce identity documents that pass casual human review and most automated KYC pipelines.

The institutions exposed to this — banks, insurers, government agencies, immigration counsel, healthcare providers, e-commerce platforms — were not built to defend against it. SentinelVerify is the layer that closes that gap: a verification stack purpose-built to detect the specific forensic signatures of machine-generated documents and to compare submitted documents against a controlled corpus of authentic specimens.

---

## The threat landscape

The tools below are publicly available, in active use, and produce documents that defeat traditional pixel-counting fraud detectors. SentinelVerify is built specifically to recognize the artifacts each class of generator leaves behind.

### Image & document generation
| Tool | Class | Threat |
|------|-------|--------|
| DALL·E 3 (OpenAI) | Diffusion | Fake IDs, passports, certificates |
| Midjourney | Diffusion | Photorealistic document templates |
| Stable Diffusion / Flux | Open-source diffusion | Custom fine-tuned forgeries |
| Adobe Firefly | Diffusion | Professional-grade facsimiles |
| Ideogram | Diffusion (text-aware) | Documents with accurate field text |
| Leonardo.ai | Diffusion | Consistent synthetic identity photos |

### Language model generation
| Tool | Class | Threat |
|------|-------|--------|
| GPT-4o / ChatGPT (OpenAI) | LLM | Fake invoices, contracts, employment letters, medical records |
| Gemini (Google) | LLM | High-coherence synthetic narratives |
| Claude (Anthropic) | LLM | Convincing legal and immigration documents |
| Llama 3, Mistral | Open-source LLM | Mass-scale forgery with no usage controls |
| Copilot (Microsoft) | LLM | Office-integrated tampering |

### Fraud-as-a-service platforms
| Service | Threat |
|---------|--------|
| OnlyFake | Realistic digital IDs in minutes for ~$15 |
| ProKYC | Synthetic identity bundles with liveness-bypass video |
| Vondy | AI-generated student and employee badges |
| Telegram / Signal fraud bots | On-demand document creation at scale |

### Deepfake & biometric bypass
| Tool | Threat |
|------|--------|
| FaceSwap, DeepFaceLab | Replacing photos on real IDs; video liveness spoofing |
| Reface, Avatarify | Real-time biometric bypass |
| ThisPersonDoesNotExist | Synthetic identity photographs |
| ElevenLabs | Voice cloning for audio verification bypass |

> **Industry reference:** Sumsub's 2025–2026 *Identity Fraud Report* ranked deepfakes among the top five fraud categories of 2025. TransUnion estimated US lenders' synthetic-identity exposure at **$3.3B in H1 2025 alone**, an 18% year-over-year increase.

---

## What SentinelVerify detects

SentinelVerify does not pattern-match on a single signal. It composes evidence across four independent layers and reasons over the combined picture:

- **Generative-model fingerprints** — diffusion-model spectral signatures, GAN checkerboard residues, over-smoothed skin and paper textures
- **Pixel-history forensics** — error-level analysis, recompression discontinuities, splice boundaries
- **Metadata contradictions** — missing or inconsistent EXIF, generator software markers, absence of expected camera/scanner provenance, C2PA validation
- **Structural divergence from authentic templates** — fonts, field positions, security features, holograms, micro-text, MRZ checksum integrity, evaluated against a controlled reference corpus per document type and issuer

---

## Use cases by industry

| Sector | Application |
|--------|-------------|
| **Banking & lending** | Mobile check deposit fraud, synthetic-identity loan applications, business account onboarding |
| **Government / DMV** | Identity document and passport verification at the counter and online |
| **Insurance** | Claims invoice and medical record validation, staged-loss documentation review |
| **Immigration & legal** | Travel document, visa, residency card, civil-record fraud screening |
| **E-commerce & marketplaces** | Seller and high-value buyer KYC at onboarding |
| **Healthcare** | Synthetic prescription, medical record, and provider credential detection |
| **Higher education & HR** | Diploma, transcript, and employment letter authentication |
| **Financial aid** | Ghost-student and enrollment-fraud prevention |

---

## Conceptual architecture

SentinelVerify combines three complementary patterns in a single pipeline:

1. **Multi-signal forensic stack** — independent classical detectors (pixel-history, frequency-domain, metadata) provide deterministic, explainable evidence that does not depend on any single AI model.
2. **Reference-Augmented Verification (RAV)** — submitted documents are classified by type and issuer, then compared against a controlled corpus of authentic specimens for that exact document class. Discrepancies in template, font, or security features become explicit, citeable evidence rather than vague suspicion.
3. **Vision-language reasoning layer** — a frontier multimodal model synthesizes the forensic and reference-comparison evidence, produces a structured verdict, and articulates its reasoning in natural language so analysts and regulators can audit every decision.

The architecture is intentionally model-agnostic: detectors and reasoning models are swappable as the state of the art advances, without changes to the API surface or compliance posture.

---

## Technology stack (category level)

- **Backend** — Python AI/ML ecosystem
- **Vision-language reasoning** — Frontier multimodal foundation models (cached, structured-output)
- **Forensic image analysis** — Classical computer-vision and signal-processing primitives
- **Document intelligence** — OCR + structural template comparison
- **Provenance & metadata** — EXIF, C2PA / Content Credentials, generator-software fingerprinting
- **API & integration** — Modern async REST framework with auto-generated OpenAPI specs
- **Persistence & audit** — Relational store with full case history and immutable verdict trail
- **Deployment target** — FedRAMP-eligible cloud (AWS GovCloud / Google Cloud for Government)

Specific libraries, model identifiers, and weights are intentionally omitted from this overview.

---

## Roadmap (with success criteria)

### Phase 1 — Hardened MVP *(in progress)*
**Goal:** ship a single end-to-end verification pipeline good enough for a controlled pilot.
- ✅ Multi-signal forensic detector stack
- ✅ Vision-language reasoning layer with structured output
- ✅ Reference-Augmented Verification with prompt caching
- ✅ Audit log with immutable case history
- 🟡 **Success criterion:** ≥95% true-positive rate on a curated 200-document adversarial test set spanning the threat-landscape table; <2% false-positive rate on a matched authentic set.

### Phase 2 — Pilot deployment *(Q3 2026 target)*
**Goal:** one institutional pilot, one regulated vertical.
- Production deployment with rate limiting, key auth, observability
- Reference corpus expanded to all 50 US state IDs + top-10 foreign passports
- White-label admin console with case review and analyst override
- 🟡 **Success criterion:** measured fraud-loss reduction vs. control cohort over a 90-day pilot, with statistical significance.

### Phase 3 — Multi-tenant SaaS *(2027)*
**Goal:** public availability, multiple paying customers, repeatable onboarding.
- Multi-tenant isolation, per-tenant reference corpora
- SOC 2 Type II audit completed
- Cross-registry verification integrations (IRS BDS, OpenCorporates, state DMV APIs where lawful)
- 🟡 **Success criterion:** three paying institutional customers, each processing ≥10K verifications/month, with documented integration time-to-value <30 days.

### Phase 4 — Federal & regulated-industry compliance *(2027–2028)*
- FedRAMP Moderate authorization
- HIPAA Business Associate readiness for healthcare deployments
- StateRAMP for DMV and state-agency contracts
- 🟡 **Success criterion:** at least one ATO from a federal or state agency in production use.

---

## Compliance alignment

SentinelVerify is designed from the ground up for deployment in regulated environments. Architecture and data-handling choices are aligned with:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — Govern, Map, Measure, Manage controls applied across the model lifecycle
- **White House Blueprint for an AI Bill of Rights** — Safe & effective systems, algorithmic discrimination protections, notice & explanation
- **NIST SP 800-53 / FedRAMP** — control mapping for cloud deployments serving federal data
- **SOC 2** — security, availability, and confidentiality criteria for SaaS delivery
- **HIPAA** — BAA-eligible deployment posture for healthcare verticals
- **CCPA, GLBA** — consumer data protection across state and financial verticals
- **2024 Critical and Emerging Technologies (CET) List — NSC/OSTP** — alignment with national-priority AI assurance areas
- **ISO/IEC 27001** — information security management posture

Every verdict is logged, attributable, and reproducible from stored evidence — the audit trail is a first-class product feature, not an afterthought.

---

## Aggregate results to date

> *Internal benchmarks against the Phase 1 adversarial test set, as of April 2026:*
> Performance figures will be published here once the full Phase 1 success criterion is independently re-tested. Until then, no precision/recall claims are made publicly to avoid the well-documented hazard of vendor-reported metrics.

---

## About the author

**Andros K. Blandon Barahona** — AI engineer and cybersecurity researcher based in Sandy, Utah.

Andros works at the intersection of synthetic-media forensics and verification infrastructure for institutions, with a focus on production AI systems deployed in adversarial contexts. He builds and ships the full stack: detection pipelines, reasoning models, audit infrastructure, and the regulatory wrappers needed to deploy them in financial, governmental, and healthcare environments.

In addition to SentinelVerify, Andros leads [socialmaker.ai](https://socialmaker.ai), a production AI SaaS platform.

- 🌐 **Website:** [androsblandon.com](https://androsblandon.com)
- 💼 **LinkedIn:** [linkedin.com/in/androsblandon](https://linkedin.com/in/androsblandon/)
- 💻 **GitHub:** [github.com/androskent-cell](https://github.com/androskent-cell)
- 📧 **Email:** androskent@gmail.com

---

## Status & contact

SentinelVerify is in active development. Pilot inquiries from financial institutions, government agencies, immigration counsel, and regulated-industry buyers are welcome — reach out via the channels above.

This repository is a public overview. Implementation source, model weights, reference corpora, and evaluation harnesses are maintained privately for security, compliance, and IP reasons.

---

## License

This overview is published for informational purposes only. **All rights reserved** — no license is granted to reproduce, redistribute, or build derivative works on this content. The SentinelVerify name and the production codebase are proprietary. See [LICENSE](LICENSE) for the full notice.
