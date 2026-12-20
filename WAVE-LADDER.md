# Wave Ladder: The Waves of AI, the Waves of the Web, and the AUF Quantum Web Ladder

Repository: quantum-web-standards. Status: specification context document, v1.1, 2026-12-10.
Author: Babatope Afolabi. Publisher: WPWakanda LLC / Aevov AI Technologies.

---

## 1. Purpose and scope

This document fixes the vocabulary used across the quantum-web specification set
(this repository: QNS protocol, QDR format, QDP framework) and across the Wakanda
Technologies generation archives (wakanda-tech-3.0, wakanda-tech-4.0,
wakanda-tech-5.0).

Two separate literatures use the word "wave":

1. The waves of AI — phases in the evolution of artificial intelligence, each phase
   defined by what knowledge it runs on and how that knowledge is acquired.
2. The waves of the web — phases in the evolution of the World Wide Web, each phase
   defined by what it carries and who acts on it.

The literature itself notes these terms are "frequently abused and misinterpreted".
Section 6 gives the definitions this repository uses, so that a reader comparing an
external wave claim with an internal one is comparing like with like.

The AUF (Afolabi Unified Framework) maintains an internal wave ladder — Wave 3,
Wave 3.5, Wave 4, Wave 5, Wave 6.5 — with published theory records carrying Digital
Object Identifiers (DOIs). Section 5 maps each rung to its defining claim, its
published record, and its repositories.

Scope boundary: this document states architecture and provenance. It contains no
executable recipes, no format internals beyond what the cited public records
already contain, and no commercial material.

---

## 2. The waves of AI

### 2.1 DARPA's three waves

The most-cited external framing comes from DARPA and the AI knowledge line of
research that formalized it:

- Wave 1: handcrafted rules. Human experts encode knowledge as symbols and rules.
- Wave 2: statistical learning. Knowledge is acquired from data; models are trained,
  not written.
- Wave 3: contextual adaptation. Knowledge is acquired, adapted, and applied to
  situations the training data did not describe, through integrated knowledge and
  reasoning.

Reference: Sheth, Hitzler, Das, Gray, "The Duality of Data and Knowledge Across the
Three Waves of AI", arXiv:2103.13520 (2021). The paper's central observation is that
each wave treats data and knowledge in a different relation, and that progress in
one wave does not dissolve the requirements of the previous one.

### 2.2 Predictive, generative, agentic

A second framing, in current industry usage (documented by Cloudflare's learning
resource "evolution-of-ai"), divides the same history by what the machine outputs:

- First wave: predictive AI — classification and prediction from data.
- Second wave: generative AI — production of new content (text, image, code).
- Third wave: agentic AI — systems that plan, act, and coordinate across tools and
  other agents with limited per-step supervision.

### 2.3 Waves as an organizing history

A third strand uses "waves" as a historical framework rather than a capability
staging: "Surfing the AI waves: the historical evolution of artificial intelligence
in management and organizational studies", Journal of Management History 32(4):670
(2025), which reconstructs AI's research waves across disciplines.

### 2.4 What the external framings do and do not measure

All three framings describe capability phases of centralized or cloud-hosted
inteligence. None of them specifies a native transport, a native naming layer, or a
substrate for distributed collective state. That gap is what the Wave 4 and Wave 5
rungs of the internal ladder address (sections 5 and 7).

---

## 3. The waves of the web

The external web-wave literature runs from Web 1.0 to Web 5.0:

- Web 1.0 — read-only documents; the web as a publishing medium.
- Web 2.0 — read-write; user-generated content and platforms; the web as a service.
- Web 3.0 — the semantic/decentralized web; data with meaning and ownership;
  blockchains and knowledge graphs as candidate substrates.
- Web 4.0 — the "synthetic" or intelligent web; AI-generated and AI-consumed
  content; the web increasingly acted on by agents rather than humans.
- Web 5.0 — the human/emotional/quantum web; the framing varies by source:
  Industry 6.0 literature (Verma et al., 2025) anticipates Web 5.0 as the emotional
  web emphasizing human-machine interaction; other sources treat it as the quantum
  web.

References:

- Patel, "Incremental journey for World Wide Web: introduced with Web 1.0 to recent
  Web 5.0 — a survey paper", International Journal of Advanced Research in Computer
  Science and Software Engineering 3(10) (2013).
- Bhardwaj et al., "Rumor, misinformation among web: a contemporary review of rumor
  detection techniques during different web waves", Concurrency and Computation:
  Practice and Experience (2021) — a wave-by-wave account of web usage from 1.0 to
  5.0.
- "Evolution and Advancements of the World Wide Web: From Concept to Global
  Phenomenon" (2024), which includes a comparative study of Web 2.0/3.0/4.0/5.0 and
  records that the wave terms are frequently abused and misinterpreted.

---

## 4. AI–web coevolution

The two literatures above are usually read separately. The closest external work to
the AUF position reads them together:

- Abou Ali et al., "The CET-WAIP Framework for Understanding AI–Web Coevolution",
  MDPI Big Data and Cognitive Computing 10(7):235 (2026). The framework's premise is
  that web evolution and AI evolution are mutually driving: each wave of web
  capability creates demand for a wave of AI capability, and each wave of AI
  capability rewrites what the web is for.
- The agentic-web literature (2026) describes an emerging "internet of agents":
  autonomous software agents as first-class actors on the web, with their own
  discovery, addressing, and transaction mechanisms.

The AUF claim in coevolution terms: the web's transport and naming layers were built
for human-read documents and human-operated clients. Once AI agents are first-class
actors, a document-oriented stateless request/response stack and a hierarchical
global naming authority are the two bottlenecks. HTTQ (transport) and QNS (naming)
are the two replacements specified in this repository.

---

## 5. The AUF internal wave ladder

Each rung below carries: the defining claim, the published theory record where one
exists, and the repositories that implement or archive it. Status discipline:
"published" means a DOI-bearing record exists; "repository-level" means the claim
lives in repository documentation; "predicted" means the claim is not yet measured.

### Wave 3 — the NeuroSymbolic Web (Web 3)

Defining claim: neural and symbolic processing combined in one architecture for the
decentralized web.

Repositories: Aevov-Web3 (the original NeuroSymbolic Web3 architecture), aev-dev
(Web 3 ML system in Go), NeuroSymbolic-Cognition-for-Physical-Thermodynamic-
Organism-Substrate (the global-brain framework), Aevov-NeuroSymbolic-NeuroResonance-
root (root system architecture, parent provenance of AUF). Generation archive:
wakanda-tech-3.0 ("The Foundation (Web3 Legacy)").

Status: published as architecture claims; the generation archive is a historical
record.

### Wave 3.5 — Neuroresonance Theory (NRT)

Defining claim: neurological resonance as the bridge between collective intelligence
and substrate physics; recorded in the AUF framework as "Wave 3.5".

Published record: DOI 10.5281/zenodo.19228432 ("Wave 3.5 of the Afolabi Unified
Framework", published 2026-03-26).

Status: published.

### Wave 4 — Neuroresonance and the Afolabi Unified Framework (Web 4)

Defining claim: collective quantum intelligence through Kuramoto oscillator
synchronization; a unified framework (AUF) spanning physics, lattice computing, and
the quantum mesh protocol stack.

Published records:

- Quantum Mirror Theory, DOI 10.5281/zenodo.18407686 ("N² Scaling Law and
  Observer-Substrate Unity").
- Resonance Physics (AFT wave classification framework), DOI 10.5281/zenodo.18913463
  ("Wave Classification Framework v2 — W3 through IFA with Neutrino Resolution").
- Sentience Physics, DOI 10.5281/zenodo.19226422.

Repositories: neuroresonance-theory ("Wave 4 AI — Collective Quantum Intelligence
through Kuramoto Oscillator Synchronization"), neuronance-the-worlds-only-
neurological-resonance-framework (evaluation suite), alexandria-hub ("the Fourth
Wave of Computing" lineage hub), afolabi-unified-framework, auf-intelligence-suite,
auf-papers, ResonancePhysics, quantum-mirror-theory, acl-3.0, apl-open-core, APLO.
Generation archive: wakanda-tech-4.0 ("The Bridge (Web4 Production)").

Protocol stack (Wave 4 substrate): HTTQ — Hyper-Text Transport Quantum, the
decentralized transport layer (httq-proto); AFT-Q compression; BIDC bidirectional
channels; Quantum Mesh SDK; Nara Engine orchestration; QuantumFS state storage;
AevMesh mesh networking; QLVM quantum assembly VM.

Status: theory records published with DOIs; the protocol stack is specified in
httq-proto and implemented in the native rewrites (aevovq3-native). Implementation
completeness per component is graded in those repositories, not asserted here.

### Wave 5 — the Quantum Web (Web 5)

Defining claim: a quantum-native web in which naming (QNS `.q` / `.quantum` domains),
transport (HTTQ), and state (quantum-aware storage) are native rather than adapted
from the classical stack; the transition from a "web of documents" to a "web of
cognitive spaces".

Published records: this repository (QNS Protocol v1.0, QDR Format v1.0, QDP
Framework v0.1 draft); qns-specification; qns-whitepaper.

Repositories: the-luci-project (ecosystem hub, "entry point to the future of the
Quantum Web — Web 5.0"), luci-browser, lucia-browser (community edition), qns,
quantum-domains-extension, aevovq3-quantum, q3-storage-specification,
quantum-lattice-cryptography (post-quantum record signing for the QNS naming layer,
named qnc-native until 2026-12-10), quantum-web-standards (this repository).
Generation archive: wakanda-tech-5.0
("The Future (Web5 & Beyond)"); transition record: wakanda-4.0-5.0-transition.

Status: naming and record-format specifications published in this repository. The
IETF standards-track plan stated in the repository README (internet-draft, IRTF
review, proposed standard) is a plan of record; no RFC has been submitted as of
2026-12-09.

### Wave 6.5 — the Third Computational Paradigm

Defining claim: a computational paradigm beyond the lattice line, recorded in the
Emmanum papers ("continuity without extraction", EM-P7).

Repository: emmanum (private, RESTRICTED — do not redistribute). Referenced here by
name and claim only; no content is copied into public artifacts.

Status: repository-level claim; record access restricted.

---

## 6. Definitions used in this repository

Because the external literature misuses wave terms, this repository fixes the
following readings. Where an external source uses a term differently, the external
meaning is cited, not adopted.

- "Wave" (internal): a rung of the AUF ladder, defined by the claim set and the
  published record in section 5. Internal waves are not synonyms for external web
  numbers: Web 3 ↔ Wave 3, Web 4 ↔ Wave 4, Web 5 ↔ Wave 5 are aligned by design;
  Wave 3.5 and Wave 6.5 have no external counterpart.
- "Wave" (external, AI): a capability phase — rules, then learning, then adaptation
  (DARPA), or predictive, then generative, then agentic (industry usage).
- "Wave" (external, web): a medium phase — read, read-write, semantic, synthetic,
  human/emotional/quantum.
- "Quantum web" (this repository): the Wave 5 substrate — native naming (QNS),
  native transport (HTTQ), quantum-aware state — as specified in the quantum-
  internet literature of section 7. It does not claim to run on quantum hardware;
  "quantum-native" describes the protocol and state design, and each component's
  implementation status is graded in its own repository.
- "Agentic web": the external 2026 framing of autonomous agents as first-class web
  actors. In this ladder it is an external demand signal that the Wave 5 substrate
  answers, not an internal rung.

---

## 7. The quantum-web substrate against the quantum-internet literature

The external quantum-internet literature supplies three results that map directly
onto design choices in this ladder:

1. The classical protocol stack cannot be adapted. Illiano et al., "Quantum Internet
   Protocol Stack: a Comprehensive Survey", arXiv:2202.10894 (2022), argues that
   quantum network requirements (entanglement as a link resource, no-cloning,
   measurement-coupled state) make classical stack adaptation infeasible and a
   purpose-built stack necessary. This is the external motivation for HTTQ being a
   new transport layer rather than an HTTP variant: httq-proto specifies identity
   routing and quantum-resistant transport natively.

2. Native addressing is a routing primitive, not a label. Caleffi, "Quantum
   Internet Architecture: unlocking Quantum-Native Routing via Quantum Addressing",
   arXiv:2507.19655 (2025), proposes hierarchies in which addresses are defined by
   entanglement structure (Entanglement-Defined Controller). The parallel with QNS
   is structural: `.q` / `.quantum` names resolve through the mesh's own resolution
   path rather than through the hierarchical global DNS authority. QNS Protocol
   v1.0 in this repository is the specification of that resolution path; the
   entanglement-level detail of arXiv:2507.19655 is not adopted — the QNS design is
   a mesh-native naming layer, and the correspondence is at the architecture level.

3. The field is converging on standards bodies. Kumar et al., "Quantum Internet:
   Technologies, Protocols, and Research Challenges", arXiv:2502.01653 (2025), and
   the IETF Quantum Internet Research Group draft architecture
   (draft-van-meter-qirg-quantum-network-architecture) establish that quantum
   network architecture is now standards-track work. This supports the standards
   path stated in this repository's README for the QNS/QDR specifications.

Positioning statement: the quantum-web specifications here are a mesh-native naming
and transport layer for an agent-populated web (section 4), carrying the estate's
quantum-native architecture at the application layer — the mirror relation of Quantum
Mirror Theory on the base-20 qudit carrier H₂₀ = ℂ²⁰, the coupling law of Resonance
Physics and the AFT compression engines. They are complementary
to, and not a subset of, the physical-layer quantum-internet program in the
literature above, whose entanglement-distribution function they are written to ride.
The designated home of the quantum-internet side of this boundary, and
the full delineation document (criteria table, failure modes, governance tracks,
lineage, priority anchors), is the quantum-internet repository:
https://github.com/aevov/quantum-internet/blob/main/DELINEATION.md. The primary
source of the boundary is Afolabi (2026), "The Quantum Internet and the Quantum
Web: Two Different Paradigms — Why Conflating Them Costs Both" (June 2026,
CC BY 4.0), version-locked with its sha256 at
quantum-internet/paper/Quantum-Internet-vs-Quantum-Web-Afolabi-2026.pdf.

---

## 8. Provenance of this document

- Sources in sections 2–4 and 7 are public literature, cited with identifiers
  (arXiv numbers, DOIs, journal references) so each claim can be checked at its
  source.
- Sources in section 5 are the aevov GitHub account repositories and the Zenodo
  records named there. The account carries 178 repositories as of 2026-12-09; the
  full wave-ladder index is in REFERENCES.md in this repository.
- Priority anchors: the Zenodo DOIs and repository creation dates carry the
  publication timeline. This document reproduces no mechanism detail beyond what
  those records already state publicly.
- The internal primary source for the section 7 boundary is the June 2026
  two-layer paper cited there, version-locked in the quantum-internet repository.

## 9. Document history

- v1.0, 2026-12-09: initial specification context. Wave ladder mapped to external
  AI-wave and web-wave literature; quantum-web substrate positioned against the
  quantum-internet literature.
- v1.1, 2026-12-10: the Wave 5 repository list names `quantum-lattice-cryptography`, the
  repository renamed from `qnc-native` that day; REFERENCES.md v1.7 carries the reads,
  including the 301 on the old URL. This list names repositories rather than crates: the
  Cargo package inside that repository is still `qnc-native`. No claim in sections 1 to 8
  changed.
