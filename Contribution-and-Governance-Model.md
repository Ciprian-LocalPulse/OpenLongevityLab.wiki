# Contribution and Governance Model

**Author:** Ciprian Ștefan Pleșca

This page connects the project's governance, security, data-governance, and reproducibility policies — each stated concisely in the repository root — into a single view of how OpenLongevity is maintained and how contributions are expected to be evaluated.

## Governance structure

```mermaid
flowchart TD
    Author["Ciprian Ștefan Pleșca\nFounder, Lead Maintainer, Principal Author"]
    Author --> Decisions["Decisions affecting scientific behavior:\npublic issues, pull requests, release notes"]
    Decisions --> Release{"Release checklist"}
    Release --> CI["CI passes"]
    Release --> Review["Reviewed pull request into main"]
    Release --> Tag["Annotated version tag"]
    CI --> Shipped[Release]
    Review --> Shipped
    Tag --> Shipped
```

Per `GOVERNANCE.md`, the project is led and maintained by Ciprian Ștefan Pleșca, using public issues, pull requests, and release notes as the decision-making record for anything that affects scientific behavior. A release requires all three of: passing CI, a reviewed pull request merged to `main`, and an annotated version tag — no single one of these is sufficient on its own.

## The contribution pipeline

```mermaid
flowchart LR
    Branch["Create a focused branch"] --> Tests["Add tests for behavior changes"]
    Tests --> Provenance["Document provenance for\nany scientific record touched"]
    Provenance --> Local["Run pytest and ruff check locally"]
    Local --> PR["Open pull request"]
    PR --> Gate{"Rationale + fixture-based\ntests for evidence-rule changes?"}
    Gate -- no, and rule changed --> Reject[Request changes]
    Gate -- yes, or no rule changed --> Merge[Merge after review]
```

`CONTRIBUTING.md` places a specific, higher bar on **changes to evidence rules** — anything touching `evidence.py`'s grading or scoring logic, or `gaps.py`'s heuristics — requiring both a written rationale and fixture-based tests, not just passing existing tests. This reflects that these two modules encode the project's scientific-navigation judgment calls (base scores, multiplier thresholds, gap-detection conditions) directly in code, so a silent change to a threshold is a silent change to how every downstream grade and gap is computed.

Contributors are also explicitly directed not to commit secrets, private datasets, or unsupported medical claims — a rule that maps directly onto the security threat model's concern about prompt injection via scientific content and the project's broader refusal to let synthetic or ingested content imply clinical validation (see [[Scientific-Methodology-and-Limitations]]).

## Data governance requirements

```mermaid
flowchart TD
    Record[Any dataset or evidence record] --> Req1[Source]
    Record --> Req2[License]
    Record --> Req3[Version]
    Record --> Req4[Retrieval date]
    Record --> Req5[Transformation history]
    Record --> Req6[Validation status]
    Record --> Req7[Correction / retraction state]
    Req7 --> AppendOnly["Corrections and retractions are\nappend-only provenance events —\nprior analyses remain auditable"]
```

`DATA_GOVERNANCE.md` states these seven attributes as the expected minimum for every dataset and evidence record. In the current implementation, `Provenance` ([[Domain-Model]]) directly carries `source_provider`, `license`, `retrieved_at`, `normalization_version`, and `parser_version`; `PublicationRepository`'s revision history ([[Persistence-and-Data-Governance]]) is the concrete mechanism that makes "append-only provenance events" true in practice rather than merely aspirational — a correction to a publication produces a new revision row, never an overwrite of history.

## Security posture

```mermaid
flowchart TD
    Threats["Threat model (SECURITY.md)"]
    Threats --> T1[API abuse]
    Threats --> T2[Malicious datasets]
    Threats --> T3[Dependency / CI action compromise]
    Threats --> T4[Prompt injection in scientific content]
    Threats --> T5[Path traversal]
    Threats --> T6[Secret leakage]

    T1 -.mitigated by.-> M1["Typed validation at every boundary\n(SearchQuery, Pydantic response models)"]
    T2 -.mitigated by.-> M2["Source content is treated as data,\nnever as trusted instructions"]
    T4 -.mitigated by.-> M2
    T3 -.mitigated by.-> M3["Dependency review; least-privilege credentials"]
    T6 -.mitigated by.-> M4["Environment variables for secrets;\nsecrets.compare_digest for key checks"]
```

Two mitigations are directly visible in the code documented elsewhere in this wiki:

- **Typed validation at every boundary**: `SearchQuery.__post_init__` ([[Literature-Provider-Adapters]]) and the Pydantic request/response models in `api.py` ([[API-Reference]]) reject malformed input before it reaches business logic.
- **Constant-time key comparison**: the PubMed ingestion route compares the supplied `X-Ingestion-Key` using `secrets.compare_digest` rather than `==`, mitigating timing side-channel attacks against the ingestion key.

Vulnerability reports are handled privately rather than through public issues, and `SECURITY.md` specifies that the latest `0.1.x` release line receives fixes while the project remains pre-1.0 — a detail worth checking against the current package version before assuming a given release is still supported.

## Reproducibility commitments

`REPRODUCIBILITY.md` asks contributors to pin runtime and dependency versions, record source snapshots and transformation parameters, and use deterministic seeds for any stochastic analysis. It also makes an explicit connection to the fixture-based design discussed throughout this wiki: "synthetic fixtures make core grading and gap detection reproducible without network credentials" — meaning the evidence-grading and gap-detection test suites (see [[Evidence-Grading-Engine]], [[Research-Gap-Detection]]) can run deterministically in CI without ever touching PubMed or any other live provider.

## How the pieces fit together

```mermaid
flowchart TB
    Gov[GOVERNANCE.md] --> Contrib[CONTRIBUTING.md]
    Contrib --> DataGov[DATA_GOVERNANCE.md]
    DataGov --> Repro[REPRODUCIBILITY.md]
    Repro --> Sec[SECURITY.md]
    Sec --> Gov
    style Gov fill:#37474f,color:#fff
    style Contrib fill:#455a64,color:#fff
    style DataGov fill:#546e7a,color:#fff
    style Repro fill:#607d8b,color:#fff
    style Sec fill:#78909c,color:#fff
```

These five documents form a closed governance loop: who decides (`GOVERNANCE.md`), how a change is proposed and reviewed (`CONTRIBUTING.md`), what a scientific record must carry (`DATA_GOVERNANCE.md`), how a result can be re-derived later (`REPRODUCIBILITY.md`), and how the system is protected against misuse in the meantime (`SECURITY.md`).

## Attribution and citation

The project is authored and led by **Ciprian Ștefan Pleșca**, credited across the repository as Founder, Project Creator, Lead Maintainer, and Principal Author. Citation metadata is maintained in `CITATION.cff`, and the full author record is in `AUTHORS.md`.

## Next
Return to [[Home]] for the complete wiki index.
