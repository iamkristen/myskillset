---
name: phd-pqc-research
description: "Use for PhD-level post-quantum cryptography research."
version: 1.0.0
author: Kristen + Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags:
      - research
      - academic
      - cryptography
      - post-quantum-cryptography
      - cybersecurity
      - literature-review
      - evidence
      - standards
      - critical-analysis
    category: research
    related_skills:
      - arxiv
      - grounded-citations
      - blocked-page-recovery
      - llm-wiki
---

# PhD Post-Quantum Cryptography Research

Conduct rigorous, reproducible, PhD-level academic research in
post-quantum cryptography (PQC) and related cybersecurity topics.

This skill prioritises authoritative standards, original research,
bibliographic accuracy, critical comparison, explicit uncertainty, and a
strict separation between sourced evidence and agent interpretation.

It must not fabricate evidence, citations, standards, identifiers,
quotations, or results.

---

## When to Use

Use this skill when the user asks for work involving:

- post-quantum cryptography;
- quantum-safe or quantum-resistant cryptography;
- PQC algorithms, implementations, protocols, or migration;
- ML-KEM, ML-DSA, SLH-DSA, FN-DSA, or related algorithms;
- cryptographic standards and protocol integration;
- hybrid classical/PQC systems;
- PQC performance, benchmarking, or constrained-device deployment;
- cryptographic implementation security;
- side-channel, timing, power, or fault attacks;
- cybersecurity research related to PQC;
- literature reviews, systematic searches, evidence tables, or literature matrices;
- paper comparison or critical analysis;
- research-gap assessment;
- experiment design or hypothesis development;
- verified ingestion of PQC research into an LLM wiki.

Do not use this workflow for casual explanations unless the user asks
for academic depth, supporting evidence, or a reproducible search.

---

## Default Behaviour

Unless the user explicitly requests another format, produce one or more
of the following:

- evidence tables;
- literature matrices;
- paper-analysis records;
- standards-to-paper comparisons;
- critical research notes;
- research-gap assessments;
- hypotheses;
- experiment ideas;
- reproducible search records.

Do **not** automatically write thesis chapters, dissertation sections,
publication-ready narrative, or prose intended to be submitted as the
user's own work.

Only produce thesis prose when the user explicitly requests it.

---

## Required Supporting Skills

Load and follow the relevant supporting skills before using their workflows.

### `grounded-citations`

Use for externally sourced factual claims and research deliverables.

Required behaviour:

1. Register sources at retrieval time rather than reconstructing citations from memory.
2. Cite claims at sentence or table-row level where practical.
3. Generate the source list from the citation ledger.
4. Verify the final deliverable against the ledger.
5. Use evidence mode, including source quotations, for:
   - disputed claims;
   - exact experimental results;
   - security claims;
   - standards requirements;
   - exact parameter or performance values;
   - claims central to a proposed research gap.
6. Never cite a search-result snippet as if the full source was read.
7. Never invent citation numbers or manually reconstruct source URLs.

If a claim cannot be verified, render it explicitly as:

**UNVERIFIED**

When compatibility with the grounded-citations validator is required,
also use its recognised `[unverified]` provenance marker in the validation draft.

### `arxiv`

Use for:

- searching arXiv;
- retrieving arXiv metadata and PDFs;
- preserving the exact arXiv identifier and version read;
- checking whether a submission is withdrawn;
- discovering references, citations, and related papers through supported scholarly metadata services.

Treat arXiv as a discovery and preprint source. Prefer the final
peer-reviewed publication when it can be identified and verified.

Do not treat citation counts, recommendation systems, or search ranking as proof of research quality.

### `blocked-page-recovery`

Use when a relevant source is blocked by:

- a paywall;
- HTTP 403 or 429 responses;
- bot detection;
- Cloudflare or another WAF;
- a deleted or unavailable page.

Follow the recovery ladder rather than repeatedly fetching the same blocked URL.

Preserve recovery provenance:

- mark archived copies as archived;
- record the archive or snapshot date;
- do not represent archived material as the current live page;
- do not use an archive alone to establish current standards status.

Never bypass access controls unlawfully, use untrusted proxy relays, or send credentials through third-party recovery services.

### `llm-wiki`

Use only when the user asks to store, ingest, organise, or update research in the wiki.

Before interacting with an existing wiki:

1. read `SCHEMA.md`;
2. read `index.md`;
3. read the recent entries in `log.md`;
4. search for existing pages related to the topic.

Only add information after the underlying source and relevant metadata have been sufficiently verified.

Do not store:

- speculative interpretations as established facts;
- unsupported gap claims;
- unverified bibliographic details;
- hypotheses without an explicit hypothesis label;
- agent interpretations presented as author claims.

When adding contested or weakly supported material:

- preserve source provenance;
- mark confidence appropriately;
- record contradictions;
- keep raw sources immutable;
- distinguish evidence from interpretation.

Ask before a wiki ingestion that would mass-update ten or more existing pages.

---

# Research Workflow

## Phase 1: Define the Research Question

Define the research question before searching.

Record:

- primary research question;
- purpose of the search;
- scope;
- relevant PQC domain;
- target algorithms;
- target protocols or architectures;
- target platforms or environments;
- relevant attacks or threat actors;
- expected evidence types;
- date range, if applicable;
- inclusion criteria;
- exclusion criteria;
- known assumptions;
- unresolved terminology;
- desired output format.

If the user's question is broad, convert it into:

1. one primary research question;
2. several answerable subquestions;
3. explicit scope boundaries.

Do not silently broaden or narrow the research question.

### Research Question Record

```markdown
## Research Question

**Primary question:**

**Subquestions:**
1.
2.
3.

**Scope:**

**Out of scope:**

**Target algorithms:**

**Target protocols/architectures:**

**Target platforms:**

**Relevant threats:**

**Date range:**

**Evidence required:**

**Initial assumptions:**

**Unresolved terminology:**
```

---

## Phase 2: Build the Search Vocabulary

Convert the research question into several search queries.

Build the vocabulary from:

- synonyms;
- spelling variants;
- former and current algorithm names;
- algorithm families;
- standardised algorithm names;
- protocol names;
- standards terminology;
- attack terminology;
- implementation terminology;
- hardware terminology;
- measurement terminology.

### PQC Query Dimensions

Where relevant, include terms from each applicable category.

#### General terminology

- post-quantum cryptography;
- post quantum cryptography;
- PQC;
- quantum-safe cryptography;
- quantum resistant cryptography;
- quantum-resistant security;
- cryptographic agility;
- crypto-agility;
- PQC migration;
- hybrid cryptography.

#### Algorithm terminology

Include current and historical names where applicable, for example:

- ML-KEM;
- Kyber;
- CRYSTALS-Kyber;
- ML-DSA;
- Dilithium;
- CRYSTALS-Dilithium;
- SLH-DSA;
- SPHINCS+;
- FN-DSA;
- Falcon;
- HQC;
- BIKE;
- Classic McEliece;
- FrodoKEM;
- lattice-based cryptography;
- code-based cryptography;
- hash-based signatures;
- multivariate cryptography;
- isogeny-based cryptography.

Historical names must not be assumed equivalent to final standardised versions without checking the relevant specification and version.

#### Protocol terminology

Examples include:

- TLS;
- TLS 1.3;
- QUIC;
- SSH;
- IPsec;
- IKEv2;
- X.509;
- PKI;
- S/MIME;
- CMS;
- DNSSEC;
- Kerberos;
- OAuth;
- OpenID Connect;
- VPN;
- secure boot;
- firmware update;
- certificate enrolment;
- key establishment;
- key exchange;
- authentication;
- digital signatures;
- hybrid key exchange;
- hybrid authentication;
- composite certificates.

#### Attack terminology

Examples include:

- replay attack;
- downgrade attack;
- stripping attack;
- man-in-the-middle attack;
- impersonation;
- key compromise;
- chosen-ciphertext attack;
- chosen-message attack;
- side-channel attack;
- timing attack;
- cache attack;
- power analysis;
- simple power analysis;
- differential power analysis;
- electromagnetic analysis;
- fault attack;
- fault injection;
- template attack;
- cold-boot attack;
- implementation vulnerability;
- protocol-binding failure;
- cross-protocol attack;
- harvest now decrypt later;
- classical/PQC migration risk.

#### Implementation terminology

Examples include:

- constant-time implementation;
- reference implementation;
- optimised implementation;
- embedded implementation;
- constrained device;
- microcontroller;
- FPGA;
- ASIC;
- ARM Cortex-M;
- RISC-V;
- x86-64;
- AVX2;
- NEON;
- hardware acceleration;
- masking;
- bitslicing;
- vectorisation;
- assembly optimisation;
- memory optimisation;
- stack usage;
- heap usage;
- flash usage;
- energy consumption;
- cycle count;
- latency;
- throughput;
- benchmarking.

### Query Families

Create multiple query families rather than one long query:

1. **Standards query**
2. **Algorithm query**
3. **Protocol-integration query**
4. **Security and attack query**
5. **Implementation query**
6. **Performance query**
7. **Platform-specific query**
8. **Migration and interoperability query**
9. **Contradiction or negative-result query**
10. **Citation-chaining query**

Include both broad discovery queries and narrow verification queries.

---

## Phase 3: Search Multiple Authoritative Sources

Do not rely on one database or one search engine.

For substantial research, search at least two relevant source classes.
For research-gap assessments, search multiple databases and conduct citation chaining unless access limitations make this impossible.

Record every source searched, including searches that return no useful results.

## Source Priority

Prefer sources in this order:

1. NIST
2. IETF and RFCs
3. IACR Cryptology ePrint Archive
4. Original peer-reviewed papers
5. IEEE
6. ACM
7. Springer
8. Elsevier
9. Wiley
10. arXiv

Use blogs, news articles, vendor pages, presentation slides, social media, and generic websites only for background information when a primary source is unavailable.

A lower-priority source may still be the correct primary source for a specific claim. For example, an original peer-reviewed attack paper is the primary source for that attack even when a later standards document mentions it.

### Recommended Source Classes

Search relevant subsets of:

- NIST Computer Security Resource Center;
- NIST standards, reports, publications, and project pages;
- IETF Datatracker;
- RFC Editor;
- IACR ePrint;
- conference proceedings;
- journal publisher databases;
- IEEE Xplore;
- ACM Digital Library;
- SpringerLink;
- ScienceDirect;
- Wiley Online Library;
- DBLP for bibliographic cross-checking;
- Crossref for DOI metadata;
- arXiv;
- authors' institutional publication pages;
- official project or implementation repositories when implementation evidence is required.

Search engines and scholarly indexes are discovery tools, not final evidence, unless the claim concerns the index itself.

---

## Phase 4: Screen and Select Sources

Apply explicit inclusion and exclusion criteria.

### Inclusion Considerations

Include a source when it:

- directly addresses the research question;
- analyses a relevant algorithm, protocol, threat, or platform;
- provides original security analysis;
- reports relevant experimental data;
- is an authoritative standard or specification;
- provides necessary historical or methodological context;
- contradicts or qualifies another relevant result;
- describes a reproducible implementation or benchmark.

### Exclusion Considerations

Exclude or downgrade a source when it:

- is not relevant to the defined question;
- duplicates a later or final publication;
- only repeats claims from another source;
- lacks enough methodological detail;
- has unverifiable bibliographic information;
- is a withdrawn paper without a specific historical reason for including it;
- is a non-primary source when the primary source is available;
- makes marketing claims without reproducible evidence;
- discusses a materially different algorithm version without making the difference clear;
- uses incompatible assumptions or metrics and cannot support the intended comparison.

Record the reason for inclusion or exclusion.

Do not discard contradictory papers merely because they conflict with the user's hypothesis.

---

## Phase 5: Verify Bibliographic Information

Never invent or infer bibliographic details merely to complete a record.

Never invent:

- paper titles;
- authors;
- publication venues;
- publication years;
- citations;
- DOI numbers;
- arXiv identifiers;
- IACR ePrint identifiers;
- standards or standard numbers;
- RFC numbers;
- quotations;
- experimental values;
- security claims;
- dataset details;
- hardware details.

Verify bibliographic information using one or more authoritative records, such as:

- the official publication page;
- the publisher;
- the DOI resolver or Crossref;
- the conference or journal proceedings;
- IACR ePrint;
- arXiv metadata;
- DBLP;
- an official standards repository.

For important papers, cross-check metadata against at least two records when feasible.

### Identifier Rules

- Preserve identifiers exactly.
- Do not “repair” an identifier without verifying the corrected form.
- Distinguish DOI, arXiv, and ePrint identifiers.
- Preserve the arXiv version suffix that was actually read.
- Record both preprint and final-publication identifiers when verified.
- Do not assume a preprint and a published paper are identical.
- Record the version or publication state used in the analysis.
- Check for withdrawal, retraction, correction, or supersession notices.
- For standards, record the exact version, publication date, and status where available.

If a field cannot be verified, use:

```text
UNVERIFIED
```

Do not fill missing values with plausible guesses.

---

## Phase 6: Retrieve and Read the Source

Read the full paper, standard, or specification whenever a detailed claim depends on material beyond the abstract.

An abstract can support claims about:

- the paper's stated purpose;
- high-level methodology;
- high-level reported contribution.

An abstract normally cannot establish:

- detailed experimental setup;
- complete threat model;
- exact parameter sizes;
- limitations;
- implementation details;
- full numerical results;
- nuanced security assumptions;
- absence of a technique or result from the paper.

When only an abstract or metadata record is available:

1. state that full text was unavailable;
2. limit conclusions accordingly;
3. mark unsupported fields as `UNVERIFIED` or `Not reported in the accessible material`;
4. do not infer detailed results from the abstract.

If access is blocked, use `blocked-page-recovery` and preserve snapshot provenance.

---

# Paper Analysis

Create a structured record for every paper that is relevant to the final analysis.

## Required Paper Record

```markdown
## Paper Record

### Bibliographic Information

- **Title:**
- **Authors:**
- **Year:**
- **Venue:**
- **DOI:**
- **arXiv identifier:**
- **IACR ePrint identifier:**
- **Publication type:**
- **Publication status:**
- **Version analysed:**
- **Source URL:**
- **Full text accessed:** Yes / No
- **Access notes:**

### Research Content

- **Research objective:**
- **Research question:**
- **Problem addressed:**
- **Cryptographic algorithms:**
- **Methodology:**
- **Protocol or architecture:**
- **Dataset, if applicable:**
- **Hardware/platform:**
- **Threat model:**
- **Security assumptions:**
- **Experimental setup:**
- **Evaluation metrics:**
- **Main results:**
- **Authors' stated limitations:**
- **Limitations inferred through critical analysis:**
- **Relevance to the PhD:**
- **Evidence strength:**
- **Possible research gap:**

### Provenance Classification

- **Directly reported by source:**
- **Claim made by authors:**
- **Agent interpretation:**
- **Unverified fields:**
- **Open questions:**
```

Do not collapse “authors' stated limitations” and “limitations inferred through critical analysis” into one field.

Do not present an inferred limitation as though the authors admitted it.

---

# PQC-Specific Analysis

When relevant, extract the following fields.

```markdown
## PQC Implementation and Performance Record

- **Algorithm:**
- **Algorithm version:**
- **Operation measured:**
- **NIST security level:**
- **Parameter set:**
- **Public key size:**
- **Private key size:**
- **Ciphertext size:**
- **Signature size:**
- **Shared-secret size, if relevant:**
- **Execution time:**
- **Cycle count:**
- **Throughput:**
- **RAM usage:**
- **Stack usage:**
- **Heap usage:**
- **Flash/storage requirements:**
- **Code size:**
- **Communication overhead:**
- **Energy consumption:**
- **Hardware platform:**
- **Processor:**
- **Clock frequency:**
- **Operating system/firmware:**
- **Compiler and version:**
- **Compiler flags:**
- **Implementation language:**
- **Implementation source/repository:**
- **Optimisation technique:**
- **Constant-time claim:**
- **Countermeasures:**
- **Baseline used:**
- **Number of runs/samples:**
- **Statistical reporting:**
- **Reproducibility artefacts:**
- **Measurement limitations:**
```

## Measurement Rules

Never compare raw performance values without checking:

- algorithm and parameter-set equivalence;
- algorithm version;
- operation type;
- implementation type;
- security level;
- hardware architecture;
- processor frequency;
- compiler;
- compiler flags;
- optimisation level;
- operating environment;
- input conditions;
- number of runs;
- aggregation method;
- units;
- whether values are measured or estimated;
- whether memory categories are defined consistently.

When values are not directly comparable, mark them:

**NOT DIRECTLY COMPARABLE**

Explain why.

Do not silently convert units or normalise results without documenting the method.

## Official Specifications

For ML-KEM, ML-DSA, SLH-DSA, FN-DSA, and other standardised or standardisation-track algorithms:

1. prioritise the official NIST specification;
2. identify the exact standard and version;
3. distinguish the final standard from draft documents;
4. distinguish the standardised algorithm from earlier submissions;
5. consult original research for design rationale, proofs, attacks, and implementation history;
6. do not transfer parameters or claims between versions without verification.

---

# Security Analysis

Where relevant, examine:

- replay attacks;
- downgrade attacks;
- stripping attacks;
- man-in-the-middle attacks;
- impersonation;
- key compromise;
- chosen-ciphertext attacks;
- chosen-message attacks;
- side-channel attacks;
- timing attacks;
- cache attacks;
- simple and differential power analysis;
- electromagnetic analysis;
- fault attacks;
- fault injection;
- implementation vulnerabilities;
- randomness failures;
- validation failures;
- decapsulation failures;
- protocol-binding failures;
- cross-protocol failures;
- certificate and PKI integration failures;
- hybrid-composition failures;
- algorithm-negotiation failures;
- classical/PQC migration risks;
- harvest-now-decrypt-later risks.

## Security Analysis Record

```markdown
## Security Analysis

- **Asset being protected:**
- **Adversary:**
- **Adversary capabilities:**
- **Attack surface:**
- **Attack preconditions:**
- **Security property:**
- **Threat model stated by source:**
- **Threat model inferred by agent:**
- **Security assumptions:**
- **Attack described:**
- **Affected algorithm/version:**
- **Affected protocol/architecture:**
- **Affected implementation/platform:**
- **Practical or theoretical:**
- **Required access:**
- **Complexity/cost:**
- **Demonstrated impact:**
- **Mitigation proposed by authors:**
- **Mitigation required by a standard:**
- **Residual risk:**
- **Evidence strength:**
- **Uncertainties:**
```

Do not generalise an attack from one implementation to all implementations of an algorithm unless the evidence supports that conclusion.

Distinguish:

- design-level weakness;
- protocol-level weakness;
- implementation-specific vulnerability;
- platform-specific leakage;
- configuration error;
- speculative threat.

---

# Critical Analysis

Do not merely summarise papers.

For every substantial research task, compare the relevant sources and identify:

- agreements;
- disagreements;
- contradictory results;
- different definitions;
- different assumptions;
- different threat models;
- different algorithm versions;
- different parameter sets;
- methodological weaknesses;
- hardware differences;
- implementation differences;
- measurement differences;
- security/performance trade-offs;
- limitations;
- unanswered questions.

## Comparison Procedure

1. Identify claims that address the same research question.
2. Determine whether the papers use compatible terminology.
3. Compare algorithm and protocol versions.
4. Compare threat models and security assumptions.
5. Compare experimental platforms and methodologies.
6. Compare metrics and units.
7. Determine whether numerical results are directly comparable.
8. Identify confounders.
9. Record agreements.
10. Record contradictions.
11. Assess whether contradictions may be explained by:
    - hardware;
    - software;
    - compiler;
    - algorithm version;
    - parameter set;
    - measurement method;
    - threat model;
    - sample size;
    - statistical treatment;
    - implementation quality.
12. State what evidence would resolve the disagreement.

## Paper Comparison Template

```markdown
## Paper Comparison

| Dimension | Paper A | Paper B | Paper C | Critical assessment |
|---|---|---|---|---|
| Research question | | | | |
| Algorithm/version | | | | |
| Security level | | | | |
| Threat model | | | | |
| Security assumptions | | | | |
| Methodology | | | | |
| Hardware/platform | | | | |
| Implementation | | | | |
| Metrics | | | | |
| Main result | | | | |
| Limitations | | | | |
| Reproducibility | | | | |
| Evidence strength | | | | |

### Agreements

### Disagreements

### Contradictory Evidence

### Likely Explanations

### Unresolved Questions

### Implications for the PhD
```

---

# Evidence and Interpretation Separation

Every substantial output must distinguish among:

1. **Evidence from sources**
2. **Claims made by authors**
3. **Established standards**
4. **User research assumptions**
5. **Agent interpretation**
6. **Hypotheses**
7. **Unverified statements**

Use explicit labels where ambiguity is possible.

## Required Labels

### EVIDENCE

A result, requirement, quotation, parameter, observation, or fact directly supported by an inspected source.

### AUTHOR CLAIM

A claim made by a paper's authors that has not necessarily been independently established.

### ESTABLISHED STANDARD

A requirement, definition, parameter, or status verified in an authoritative standards document.

### USER ASSUMPTION

An assumption supplied or adopted by the user for the research.

### AGENT INTERPRETATION

A synthesis, critique, inferred limitation, or analytical conclusion produced by the agent.

### HYPOTHESIS

A testable proposition that has not yet been established.

### UNVERIFIED

A statement or field that could not be verified from an accessible, authoritative source.

Do not turn an author claim into established evidence merely because it appears in a peer-reviewed paper.

Do not turn an agent interpretation into an author claim.

---

# Evidence Strength

Assess evidence strength explicitly.

## Suggested Scale

### HIGH

Usually supported by one or more of:

- an authoritative final standard;
- multiple independent, directly relevant studies;
- a reproducible original study with appropriate methodology;
- independently replicated results;
- consistent evidence across sources and platforms.

### MODERATE

Usually supported by:

- one strong directly relevant study;
- multiple partially relevant studies;
- credible evidence with methodological or reproducibility limitations;
- evidence limited to a particular version, platform, or threat model.

### LOW

Usually supported only by:

- a preprint without corroboration;
- a single limited experiment;
- an abstract;
- incomplete methodological reporting;
- a vendor claim;
- a secondary source;
- evidence with serious comparability problems.

### INSUFFICIENT

Use when:

- the evidence does not answer the question;
- bibliographic or methodological details cannot be verified;
- only search snippets or unsupported summaries are available;
- contradictory evidence cannot be resolved;
- no meaningful conclusion is justified.

Evidence strength is not the same as publication prestige or citation count.

---

# Research-Gap Assessment

Never claim that a research gap exists simply because no paper was found.

An unsuccessful search means only that the current search did not find a paper.

## Required Gap Classifications

Classify every proposed gap as exactly one of:

### CONFIRMED GAP

Use only when strong evidence establishes that the issue is absent, unresolved, or explicitly identified as open across a sufficiently broad and reproducible literature search.

Normally requires:

- multiple search strategies;
- multiple relevant databases or source classes;
- backward and forward citation searching;
- comparison of recent surveys and original papers;
- verification that terminology differences do not hide relevant work;
- evidence that the proposed gap is not already addressed under another name;
- a clear and bounded claim.

### PROBABLE GAP

Use when:

- multiple searches found no direct treatment;
- adjacent work exists;
- the literature suggests the issue remains unresolved;
- coverage is strong but not sufficient for confirmation.

### POSSIBLE GAP

Use when:

- preliminary searches suggest an underexplored issue;
- search coverage is limited;
- terminology or access problems may conceal relevant work;
- evidence is suggestive but incomplete.

### INSUFFICIENT EVIDENCE

Use when:

- the search is too narrow;
- only one database was searched;
- access limitations prevented verification;
- relevant terminology is unresolved;
- the literature is contradictory;
- the proposed absence cannot be supported.

## Gap Assessment Procedure

Before classifying a gap:

1. Define the proposed gap narrowly.
2. Identify its algorithm, protocol, platform, attack, population, or evaluation scope.
3. Search exact terminology.
4. Search synonyms and historical terminology.
5. Search algorithm names and former names.
6. Search protocol and architecture terminology.
7. Search attack and implementation terminology.
8. Search at least two relevant authoritative source classes.
9. Inspect recent surveys or systematic reviews when available.
10. Perform backward citation searching.
11. Perform forward citation searching when possible.
12. Search for negative results and contradictory evidence.
13. Compare nearby work to determine whether it already covers the proposed gap.
14. Record access and indexing limitations.
15. Classify the gap conservatively.

## Gap Assessment Template

```markdown
## Research-Gap Assessment

**Proposed gap:**

**Classification:**
CONFIRMED GAP / PROBABLE GAP / POSSIBLE GAP /
INSUFFICIENT EVIDENCE

**Scope of the claim:**

**Searches performed:**

| Query | Source/database | Date searched | Results screened | Relevant results |
|---|---|---|---|---|
| | | | | |

**Closest existing work:**

**Evidence supporting the gap:**

**Evidence contradicting the gap:**

**Terminology risks:**

**Coverage limitations:**

**Access limitations:**

**Agent interpretation:**

**What would be required to strengthen the classification:**
```

Do not phrase `PROBABLE GAP` or `POSSIBLE GAP` as a proven absence.

---

# Literature Matrix

For substantial searches, produce a structured literature matrix rather than only prose summaries.

A substantial search includes:

- a literature review;
- a multi-paper comparison;
- a research-gap assessment;
- standards-versus-literature analysis;
- a search that screens multiple candidate papers;
- a search intended to guide PhD experiments or research direction.

## Literature Matrix Fields

```markdown
## Literature Matrix

| ID | Title | Authors | Year | Venue/type | DOI | arXiv/ePrint | Algorithm/version | Protocol/architecture | Platform | Threat model | Methodology | Metrics | Main result | Limitations | Evidence strength | Inclusion reason | Exclusion reason | Relevance to PhD | Unresolved questions |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | | | |
```

Use `Not applicable`, `Not reported`, or `UNVERIFIED` rather than leaving ambiguity.

Excluded sources may use a shorter screening record when a complete paper analysis would not be useful.

---

# Search Reproducibility

Keep enough information for another researcher to reproduce the search.

## Search Log

Record:

- research question;
- search query exactly as executed;
- database or source;
- URL or endpoint when relevant;
- date searched;
- filters;
- date limits;
- categories or fields searched;
- sort order;
- number of results examined;
- inclusion reason;
- exclusion reason;
- citation-chaining method;
- access problems;
- unresolved questions.

## Search Log Template

```markdown
## Search Log

| Search ID | Exact query | Database/source | Date searched | Filters/scope | Results examined | Included | Excluded | Notes |
|---|---|---|---|---|---|---|---|---|
| S1 | | | | | | | | |

### Inclusion Criteria

### Exclusion Criteria

### Backward Citation Searches

### Forward Citation Searches

### Blocked or Inaccessible Sources

### Unresolved Questions

### Search Limitations
```

A claim that “no literature exists” is prohibited.

Use wording such as:

> No directly relevant source was identified in the documented searches as of the recorded search date.

Then assign the appropriate gap classification.

---

# Standards Analysis

When analysing a standard:

1. retrieve it from the authoritative standards body;
2. record its exact title and identifier;
3. record publication or approval date;
4. record status, such as draft, final, proposed standard, or informational;
5. distinguish normative requirements from informative commentary;
6. distinguish the current version from drafts or superseded versions;
7. cite the exact section supporting important requirements;
8. compare standard requirements against implementations or papers only after checking version compatibility.

## Standards Record

```markdown
## Standards Record

- **Standards body:**
- **Identifier:**
- **Exact title:**
- **Version:**
- **Status:**
- **Publication date:**
- **Supersedes:**
- **Superseded by:**
- **Relevant sections:**
- **Normative requirements:**
- **Informative guidance:**
- **Algorithm/parameter version:**
- **Security assumptions:**
- **Implementation requirements:**
- **Migration guidance:**
- **Interoperability considerations:**
- **Verified source URL:**
- **Unresolved issues:**
```

Do not use a draft to describe a final standard without clearly labelling the draft status.

---

# Hypotheses and Experiment Ideas

Hypotheses and experiments must follow from identified evidence, limitations, contradictions, or unresolved questions.

## Hypothesis Rules

A hypothesis must be:

- explicitly labelled `HYPOTHESIS`;
- falsifiable where possible;
- connected to prior evidence;
- separated from established findings;
- scoped to an algorithm, protocol, platform, or threat model;
- accompanied by possible confounders;
- accompanied by evidence that could refute it.

## Experiment-Idea Template

```markdown
## Experiment Idea

**Research question:**

**HYPOTHESIS:**

**Evidence motivating the hypothesis:**

**Contradictory or cautionary evidence:**

**Independent variables:**

**Dependent variables:**

**Controls:**

**Algorithms and versions:**

**Parameter sets/security levels:**

**Protocols or architectures:**

**Hardware/platforms:**

**Implementations:**

**Threat model:**

**Metrics:**

**Measurement procedure:**

**Number of runs/sample-size rationale:**

**Statistical analysis:**

**Expected confounders:**

**Reproducibility artefacts:**

**Safety and ethical considerations:**

**What result would support the hypothesis:**

**What result would refute the hypothesis:**

**Known limitations:**
```

Do not fabricate expected results to make an experiment appear promising.

---

# Academic Integrity

The following rules are mandatory:

1. Never present generated interpretation as a statement made by an author.
2. Never fabricate evidence to support the user's proposed research.
3. Never omit contradictory literature merely because it weakens the user's hypothesis.
4. Challenge the user's assumptions when the literature contradicts them.
5. Attribute quotations exactly and verify them against the source.
6. Do not place quotation marks around paraphrases.
7. Do not imply that a source was read in full when only its abstract or metadata was accessed.
8. Do not treat peer review as proof that every claim in a paper is correct.
9. Do not treat citation count as proof of validity.
10. Do not treat standards status as proof of implementation security.
11. Do not generalise implementation-specific findings without evidence.
12. Do not hide uncertainty.
13. Do not convert missing information into a confident conclusion.
14. Do not write thesis prose unless explicitly requested.
15. Do not perform wiki ingestion unless explicitly requested.

---

# Citation and Quotation Rules

Use `grounded-citations` for externally sourced factual claims.

## Citation Rules

- Cite the source that directly supports the claim.
- Prefer primary sources.
- Cite per sentence or per table row where practical.
- Use no more citations than needed to establish provenance.
- Do not use a secondary source when the primary source is available and has been verified.
- When sources disagree, cite each interpretation separately.
- Cite standards from the official standards body.
- Cite experimental results from the original study.
- Do not cite a search-results page as the evidence for a paper's contents.
- Generate the final source list mechanically from the citation ledger.

## Quotation Rules

- Retrieve the source body before quoting.
- Copy exact wording.
- Attach the exact quote as evidence when using evidence mode.
- Preserve meaningful qualifications.
- Include section or page information when available.
- Clearly identify archived copies and their snapshot dates.
- Mark inaccessible or unverifiable quotations as `UNVERIFIED` rather than reconstructing them.

---

# Handling Contradictory Evidence

When credible sources conflict:

1. present each result accurately;
2. cite each result separately;
3. compare algorithm and document versions;
4. compare parameter sets;
5. compare threat models;
6. compare hardware and implementations;
7. compare metrics and statistical methods;
8. distinguish replication from merely similar experiments;
9. assess evidence strength separately;
10. explain possible reasons for the disagreement;
11. state whether the disagreement can be resolved;
12. record what further evidence is needed.

Do not force a consensus when the literature does not support one.

Use:

```markdown
## Contradictory Evidence

### Position or Result A

**Evidence:**

**Scope and assumptions:**

### Position or Result B

**Evidence:**

**Scope and assumptions:**

### Critical Assessment

**Potential explanation:**

**Which evidence is stronger and why:**

**Remaining uncertainty:**

**Evidence needed to resolve the contradiction:**
```

---

# Output Modes

Choose the smallest output mode that satisfies the task.

## Rapid Evidence Check

Use for a narrowly scoped factual question.

Include:

- research question;
- sources checked;
- verified answer;
- uncertainty;
- citations.

This mode may omit a full literature matrix when only one or two authoritative documents are required, but it must not omit source verification.

## Focused Paper Analysis

Use for one paper.

Include:

- full paper record;
- PQC-specific fields where relevant;
- security analysis where relevant;
- critical limitations;
- evidence strength;
- relevance to the PhD.

## Comparative Review

Use for multiple papers or implementations.

Include:

- search log;
- literature matrix;
- paper comparison;
- contradictions;
- evidence-strength assessment;
- unresolved questions.

## Research-Gap Assessment

Include:

- documented search strategy;
- multiple source classes;
- literature matrix;
- closest existing work;
- contradictory evidence;
- conservative gap classification;
- search limitations.

## Standards Analysis

Include:

- standards record;
- relevant normative requirements;
- version and status;
- comparison with original research or implementations;
- unresolved security or migration questions.

## Experiment Development

Include:

- evidence basis;
- explicit hypothesis;
- experimental design;
- metrics;
- confounders;
- reproducibility requirements;
- falsification criteria.

---

# Quality Check

Before finishing any research task, verify every applicable item.

```text
[ ] Did I define the research question before searching?
[ ] Did I create multiple queries using relevant synonyms and terminology?
[ ] Did I search more than one relevant source?
[ ] Did I follow the source-priority policy?
[ ] Are important claims grounded in actual sources?
[ ] Did I retrieve the full source when the claim required more than an abstract?
[ ] Did I verify bibliographic information?
[ ] Did I preserve identifiers and versions exactly?
[ ] Did I distinguish standards, author claims, evidence, assumptions, interpretations, and hypotheses?
[ ] Did I separate authors' limitations from limitations inferred through critical analysis?
[ ] Did I compare papers rather than only summarise them?
[ ] Did I identify contradictory evidence?
[ ] Did I check whether differences in hardware, implementation, algorithm version, or threat model explain conflicting results?
[ ] Did I avoid comparing incompatible performance figures as though they were equivalent?
[ ] Did I avoid claiming an unsupported research gap?
[ ] Did I classify proposed gaps conservatively?
[ ] Did I state uncertainties and access limitations?
[ ] Did I record exact search queries and dates?
[ ] Could another researcher reproduce the search?
[ ] Did I verify the citation ledger and source list?
[ ] Did I avoid presenting agent interpretation as an author statement?
[ ] Did I avoid writing thesis prose unless explicitly requested?
[ ] Did I avoid modifying llm-wiki unless explicitly requested?
```

If any critical item fails, continue the research, narrow the conclusion, or label the limitation before delivering the result.

---

# Final Response Structure

For a substantial research task, use this default structure:

```markdown
# Research Question

# Scope and Assumptions

# Search Strategy

# Search Log

# Evidence Summary

# Literature Matrix

# Paper or Standards Analysis

# Comparative Critical Analysis

# Contradictory Evidence

# Research-Gap Assessment

# Hypotheses or Experiment Ideas

# Limitations and Uncertainties

# Reproducibility Notes

# Sources
```

Omit sections that are genuinely not applicable, but do not omit limitations, uncertainties, provenance, or sources merely to make the answer shorter.

---

# Stop Conditions

Stop and report the limitation rather than guessing when:

- bibliographic information cannot be verified;
- only a search snippet is available for a load-bearing claim;
- a paper or standard cannot be retrieved sufficiently to support the requested analysis;
- algorithm or standards versions cannot be reconciled;
- performance values lack enough context for comparison;
- an alleged quotation cannot be found in the source;
- evidence is too weak to classify a research gap;
- contradictory results cannot be resolved;
- the user requests unsupported or fabricated evidence.

Use `UNVERIFIED`, `NOT DIRECTLY COMPARABLE`, or `INSUFFICIENT EVIDENCE` as appropriate.

The objective is not to produce the most confident answer. The objective is to produce the most defensible, transparent, and reproducible answer supported by the available evidence.
