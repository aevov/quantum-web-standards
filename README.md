# Quantum Web Standards

**Official specifications for the Quantum Web (Web 5) naming infrastructure.**

---

## Overview

This repository contains the protocol specifications for the QDP (Quantum Domain Protocol) ecosystem, the next-generation naming system for the decentralized, quantum-secured internet.

## Specifications

| Specification | Description | Status |
|---------------|-------------|--------|
| [QNS Protocol](qns-protocol/) | Resolution protocol for `.q` domains | v1.0 Stable |
| [QDR Format](qdr-format/) | Data format for domain records | v1.0 Stable |
| [QDP Framework](qdp-framework/) | Overall architecture and vision | v0.1 Draft |
| [Wave Ladder](WAVE-LADDER.md) | The waves of AI, the waves of the web, and the AUF quantum-web ladder | v1.1 |
| [Reference Index](REFERENCES.md) | All wave-ladder repositories on github.com/aevov | v1.7 |

## Quick Links

| Component | Description |
|-----------|-------------|
| **QNS** | Quantum Name Service — resolves `.q` domains |
| **QDR** | Quantum Domain Record — structured data format |
| **QDP** | Quantum Domain Protocol — umbrella framework |
| **Wave Ladder** | Context document: external AI/web wave literature mapped to the AUF wave ladder |

## Related Repositories

| Repository | Visibility | Role |
|-----------|-------------|------|
| [philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence) | PUBLIC | The seven position papers the estate's condition set formalises, with the attribution record naming Ifá cosmology as the root; also pages at [spaces/wpwakanda/philosophy-of-intelligence](https://huggingface.co/spaces/wpwakanda/philosophy-of-intelligence) |
| [physics-of-intelligence](https://github.com/aevov/physics-of-intelligence) | PUBLIC | Conditions D-1 to D-4 and SEC-1 to SEC-4, the realisation of that position and the qualification a substrate claim has to satisfy |
| [quantum-internet](https://github.com/aevov/quantum-internet) | PUBLIC | The physical-layer quantum internet program and its delineation from the quantum web |
| [qns-specification](https://github.com/aevov/qns-specification) | PUBLIC | QNS protocol specification (distribution copy) |
| [qns](https://github.com/aevov/qns) | PUBLIC | Quantum Name Service — `.q` naming infrastructure |
| [httq-proto](https://github.com/aevov/httq-proto) | PUBLIC | HTTQ — Hyper-Text Transport Quantum specification |
| [quantum-lattice-cryptography](https://github.com/aevov/quantum-lattice-cryptography) | PUBLIC | Hybrid post-quantum record signing (ML-DSA-65 bound to BIP-340) for the QNS naming layer; opened to unauthenticated reads 2026-12-09 and it carries the dated dependency-pin record. Renamed from `qnc-native` on 2026-12-10; the old URL answers 301 to this one |
| [aevcoin](https://github.com/aevov/aevcoin) | PUBLIC | The designated AevCoin record (AEV, Proof-of-Coherence): the credential its section 8 settles over the `.q` name and HTTQ transport specified here, read at the Quantum layer and expressed so the Web3 and Web4 layers can settle against it. Read as public, HTTP 200 to an unauthenticated request, on 2026-12-13. This repository carries no supply, no emission schedule and no mint rule, and that record carries no wave-ladder criterion |

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     QDP FRAMEWORK                           │
│                   (Vision & Architecture)                   │
├─────────────────────────────────────────────────────────────┤
│    ┌─────────────────┐         ┌─────────────────┐         │
│    │   QNS Protocol  │         │   QDR Format    │         │
│    │   (Resolution)  │◄───────▶│   (Records)     │         │
│    └─────────────────┘         └─────────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

## Standards Track

These specifications are being prepared for IETF submission:

- **2026 Q1:** Internet-Draft submission
- **2026 Q3:** IRTF review
- **2027:** Proposed Standard RFC

## Implementation

**Official SDKs:**
- JavaScript: `@cr8os/qns-sdk`
- CLI: `cr8 domain`
- Browser Extension: Chrome, Firefox, Edge

**API Endpoint:**
```
https://qns.cr8os.cloud/v1/
```

## Published pages

The specification set this repository carries is rendered as pages at
[spaces/wpwakanda/quantum-web](https://huggingface.co/spaces/wpwakanda/quantum-web), served from
https://wpwakanda-quantum-web.static.hf.space: an index of the five records, a status page reproducing the
QNS Protocol v1.0 Stable, QDR Format v1.0 Stable and QDP Framework v0.1 Draft rows as this repository records
them, and a wave-ladder page giving the DOI or repository each rung is dated by.
The sibling records for the other layers are
[spaces/wpwakanda/quantum-internet](https://huggingface.co/spaces/wpwakanda/quantum-internet) and
[spaces/wpwakanda/qns](https://huggingface.co/spaces/wpwakanda/qns); the estate index is
[spaces/wpwakanda/aevov-site](https://huggingface.co/spaces/wpwakanda/aevov-site).

The pages restate the documents published in this repository and add no claim.
The derivation order the estate records is the position in
[aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution
record names Ifá cosmology as the root, then the condition set in
[aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence) that formalises it, then the
records these pages render.

The governance record those positions produce is published as a Space at
[spaces/wpwakanda/laws-of-sentience](https://huggingface.co/spaces/wpwakanda/laws-of-sentience): six sentences
on machine sentience and sapience, each quoted from one of three PDFs pinned by SHA-256, with the differences
between those copies listed rather than reconciled and resonance defined in the etymological sense the copy
carrying the definition supplies. The derivation runs from that position to the governance record, so the
specifications these pages render supply it no premise and it supplies none to them.

## License

All specifications are released under [CC BY 4.0](LICENSE).

Implementation remains proprietary to Cr8OS Cloud.

## Links

- **Cr8OS Cloud:** https://cr8os.cloud
- **QuantumCloud:** https://quantumcloud.one
- **Documentation:** https://docs.qns.cr8os.cloud

---

*© 2026 Cr8OS Cloud. All rights reserved.*
