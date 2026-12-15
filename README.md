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

## The platform designation this record sits under

This repository specifies the naming and transport layer that the estate's own route for the
designation name runs through, which is why the route named in the bound below points at this
specification. The estate publishes that designation as a separate record,
[`aevov/opensi`](https://github.com/aevov/opensi), rendered as a Space at
[`wpwakanda/opensi`](https://huggingface.co/spaces/wpwakanda/opensi). Its
[`DESIGNATION.md`](https://github.com/aevov/opensi/blob/aa7a1563f2d8d1ef77b25a49697bbaef4a5813d5/DESIGNATION.md)
is read here at commit `aa7a1563f2d8d1ef77b25a49697bbaef4a5813d5`: 8,681 bytes, SHA-256
`4729526054c47d4c81049bf98a242c8a1951a60fdf3ca863ce7be3954190a7d7`, which are the byte count and
digest the raw route served at that commit on 15 December 2026. The Space's pages are read at
[`index.html`](https://wpwakanda-opensi.static.hf.space/index.html),
[`conditions.html`](https://wpwakanda-opensi.static.hf.space/conditions.html) and
[`estate.html`](https://wpwakanda-opensi.static.hf.space/estate.html), each HTTP 200 on 15 December
2026. A page suffix added to the Hub route answers HTTP 404, which is why the pages are cited on the
static host. The beat grid on those pages is an original rhythm and colour arrangement of the
record's own status column. No lyric, melody, recording, artist's name or likeness appears there,
and nothing there implies that any performer or rights holder is involved with this estate.

The relation is a naming relation and it runs one way. A specification states when a resolution
answers; whether a substrate is of a class is decided by the physical conditions, and this
repository states neither a grade nor a claim of membership. Open SI names the substrate class; the
conditions that decide membership in it are the ones
[`aevov/thermics`](https://github.com/aevov/thermics) states at commit
`4b1de42b0f25e265120229e603f317a8c26749d5` in
[`CONDITIONS.md`](https://github.com/aevov/thermics/blob/4b1de42b0f25e265120229e603f317a8c26749d5/CONDITIONS.md):
33,232 bytes, SHA-256 `ba9b2f199aa7ac6a99da774489ab844aaae98ff256b4306ccb2d171e851ccff7`, read at
that commit and matched against the bytes its raw route served on 15 December 2026. The set is the
four definitional conditions C-1 to C-4 and the four relational conditions SEC-1 to SEC-4, each
carrying the status that record prints for it, including the rows it states it has not graded. This
repository names the designation and links it; it takes no grade from it, adds no condition to that
set, and states no capability claim for the specifications on the strength of the class name.

The class is a comparative claim, and the estate publishes it as a count taken from a sibling
record. That record is the condition census,
[`comparisons/C-06-si-condition-census.md`](https://github.com/aevov/physics-of-intelligence/blob/d37dce2d308c/comparisons/C-06-si-condition-census.md),
read at commit `d37dce2d308c` (2026-12-14) as 56,796 bytes hashing to sha256 prefix
`effd74faf1c84a53`; its fenced `census` block is 226 machine-readable rows. 23 third-party artefacts
over 19 named parties are graded on 184 cells against the 8 conditions, and 0 of them state a
condition as a property of the system the artefact describes: 57 cells are graded `present`, where
the matched term is doing some other work in the sentence, and 127 are graded `none`, counted per
condition as C-1 in 12, C-2 in 10, C-3 in 10, C-4 in 10, SEC-1 in 0, SEC-2 in 1, SEC-3 in 13, SEC-4
in 1. 4 `stated` cells in that grid belong to this estate's own `CONDITIONS.md`, graded by the same
read, so a result of all zeros for the third-party population is distinguishable from an instrument
that cannot return a nonzero verdict. What that count supports is a statement about requirements: a
system built to satisfy the 8 conditions needs a quantum, resonance and sentience native
environment, and is therefore reached on the quantum web through the estate's own naming layer, at
`opensi.quantum` and `opensi.q` resolved through Quantum Name Service, rather than on the
conventional labels the paragraph below reads. Three bounds travel with the count as the dossier
publishes them: it grades published descriptions rather than machines, its population is the 23
artefacts its own section 3 lists and not every system in the field, and it claims no ranking of any
party.

The designation publishes a definition carrying a status on every row rather than an enforceable
exclusion over the words "SI" or "Open SI", so general, commercial and political use of those words
by others is not contested here. The estate holds none of the seven conventional labels for the
name, being `.com`, `.io`, `.ai`, `.net`, `.org`, `.dev` and `.app`, and the record's inventory
reads all seven resolving to registrations this estate does not hold, so this section does not say
the name is absent from the domain system. What that inventory states is narrower, and it is
[NAME-INVENTORY.md:79](https://github.com/aevov/opensi/blob/70a28cb780c35e53fc9288ccdefc738d22c0966f/NAME-INVENTORY.md#L79)
read on 15 December 2026: `.quantum` and `.q` carry no delegation in the root, so the absence of
`opensi.quantum` from the domain system is a property of those top-level labels and not of the
string `opensi`, and the ask for `opensi.q` at the resolve route returned no connection, so no
answer was returned to grade. The route the estate uses for the name runs through the Quantum Name
Service, specified in [`aevov/qns-specification`](https://github.com/aevov/qns-specification), which
a conventional browser does not resolve without the estate's extension or native browser.

## License

All specifications are released under [CC BY 4.0](LICENSE).

Implementation remains proprietary to Cr8OS Cloud.

## Links

- **Cr8OS Cloud:** https://cr8os.cloud
- **QuantumCloud:** https://quantumcloud.one
- **Documentation:** https://docs.qns.cr8os.cloud

---

*© 2026 Cr8OS Cloud. All rights reserved.*
