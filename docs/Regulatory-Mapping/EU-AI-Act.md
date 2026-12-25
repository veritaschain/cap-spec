# CAP Relevance Mapping: EU AI Act

## Overview

The **EU AI Act** (Regulation (EU) 2024/1689), as amended by **Regulation (EU) 2026/1744**
(Digital Omnibus on AI), sets requirements for AI systems placed on the market or used
in the European Union. This document identifies which CAP v1.0 records may be relevant
to which provisions.

This is a relevance mapping, not a compliance mapping. Implementing CAP does not
constitute compliance with the EU AI Act or any other law (VAP v1.2 §1.6, adopted
in the [README](../../README.md)). CAP makes the recorded events auditable and
attributable after the fact; it does not perform, prevent or block any AI behaviour.

> **Revision — 25 October 2026.** This page previously cited Article 53 for content
> transparency, attributed Article 12(3) items to all systems, used the v0.2 levels
> (L2/L3) and event types, and stated application dates that predate Regulation (EU)
> 2026/1744. It has been corrected; see the [Git history](https://github.com/veritaschain/cap-spec/commits/main/docs/Regulatory-Mapping/EU-AI-Act.md) for the earlier text.
>
> **Revision — 25 December 2026.** Added Article 5(1), points (ba) and (bb), which
> apply from 2 December 2026, the Commission guidelines and the code of practice on
> Article 50, and the change to Article 72(3). The Official Journal text of
> Regulation (EU) 2026/1744 was read for this revision. No CAP requirement is changed.

---

## Applicable Provisions

### Article 5(1), points (ba) and (bb): prohibited practices on intimate and child sexual abuse material

Regulation (EU) 2026/1744 (Article 1, point 7) inserted two prohibited practices into
Article 5(1) of Regulation (EU) 2024/1689, with two new paragraphs that limit them.
They apply from 2 December 2026. The table paraphrases the Official Journal text;
the text itself governs.

| Provision | Content |
|-----------|---------|
| Art. 5(1)(ba) | An AI system that generates or manipulates realistic images, video, audio or similar material showing an identifiable natural person's intimate parts, or an identifiable natural person engaged in sexually explicit activities, without that person's explicit consent to the generation or manipulation |
| Art. 5(1)(bb) | An AI system that generates or manipulates material or a performance within the meaning of Article 2, points (c) and (e), of Directive 2011/93/EU (child sexual abuse material), except where a "without right" defence applies under national law |
| Art. 5(1a)(a) | Placing such a system on the market or putting it into service is prohibited only where (i) that generation or manipulation is its intended purpose, or (ii) its design, training, architecture, capabilities or user-facing functionalities make that outcome reasonably foreseeable and reproducible without significant technical modification, and it lacks reasonable and adequate technical safety measures and other safeguards to reliably prevent the outcome and to correct observed or reported misuse |
| Art. 5(1a)(b) | Use is prohibited only where the deployer uses the system for the purpose of generating or manipulating such material |
| Art. 5(1b) | For point (ba), a change that does not increase the exposure of depicted intimate parts or alter the nature of depicted sexually explicit activities is not manipulation |

Point (ii) of Article 5(1a)(a) turns on what safeguards a system has and how they
perform. CAP records that may be relevant:

| Evidentiary question | CAP record | Limit |
|----------------------|------------|-------|
| Were recorded requests in these categories refused? | GEN_ATTEMPT → GEN_DENY with `RiskCategory` = `NCII_RISK` or `CSAM_RISK`, `RiskScore`, `PolicyID`, `PolicyVersion` (SRP, §12–§14) | Covers recorded attempts only. A generation that was never recorded leaves nothing to detect |
| Which policy version was in force when a request was refused or fulfilled? | `PolicyID` and `PolicyVersion` on the events | CAP does not record a misuse report or the decision to change a policy |
| Does every recorded attempt have a recorded outcome? | SRP attempt–outcome invariant (§13) | Same limit as in the SRP table below |

These records are evidence of how a safeguard operated on the recorded requests.
They do not show that the safeguard was reasonable, adequate or reliable, and CAP
is not itself a safety measure: it refuses, filters and blocks nothing. Whether a
system falls under Article 5 is a legal question for the provider, the deployer and
the competent authorities.

### Article 50: Transparency obligations for providers and deployers of certain AI systems

Article 50(2) requires providers of AI systems that generate synthetic audio, image,
video or text content to mark the outputs in a machine-readable format and make them
detectable as artificially generated or manipulated. This is the provision most often
relevant to content and creative AI.

| Provision | CAP record that may be relevant | Note |
|-----------|---------------------------------|------|
| Art. 50(2) marking of generated outputs | GEN event (CAP v1.0 §6.1; output-hash fields such as `OutputAssetHash` exist only in CAP v0.2 and its repository schema), EXPORT event with Asset object (§7.2 `AssetID`, `AssetHash`) | CAP records that an output was generated and exported. It does not itself mark or watermark content; marking is performed by the provider (for example with C2PA manifests) |
| Art. 50(4) disclosure of deep fakes by deployers | EXPORT event | CAP can record export of generated content; the disclosure itself is the deployer's act |

The Commission published guidelines on Article 50 on 20 July 2026 (Official Journal
C series, C/2026/6005, 12 November 2026) and a Code of Practice on marking and
labelling AI-generated content on 10 June 2026. Article 50(7), which concerns codes
of practice on the detection and labelling of artificially generated or manipulated
content, was replaced by Regulation (EU) 2026/1744 (Article 1, point 20). Adherence
to a code of practice is voluntary. A CAP record is not a mark or a label, and CAP
conformance is not adherence to the code. The guidelines and the code were not read
in full for this page; they are listed so that a reader can check them.

### Article 12: Record-keeping (high-risk AI systems)

Article 12 applies to **high-risk** AI systems. Most content-generation systems are not
high-risk under Article 6; where a system is, the following CAP records may be relevant.

| Provision | CAP record that may be relevant |
|-----------|---------------------------------|
| Art. 12(1) automatic recording of events over the lifetime of the system | Signed, hash-chained CAP events (§7–§8) with external anchoring (§9) |
| Art. 12(2) logging relevant to risk identification, post-market monitoring and operational monitoring | GEN_ATTEMPT / GEN_DENY with `RiskCategory`, `RiskScore`, `PolicyID` (SRP, §12–§14) |
| Art. 12(3)(a)–(d) period of use, reference database, matched input data, verifying persons | Applies **only** to remote biometric identification systems (Annex III point 1(a)); not generally applicable to CAP deployments |

Log retention periods are set by **Article 19(1)** (providers: at least six months,
unless other Union or national law provides otherwise) and **Article 26(6)**
(deployers), not by Article 12. CAP v1.0 §10 states its own minimum retention per
conformance level.

### Article 14: Human oversight

| Oversight aspect | CAP record |
|------------------|------------|
| Identity and role of the person acting | `UserID`, `Role` |
| Override of an automated refusal | `HumanOverride` on GEN_DENY (§14.2) |
| Escalation | `ModelDecision` = `ESCALATE` on GEN_DENY, with `EscalationID` (Appendix A.3). In CAP v1.0, `GEN_ESCALATE` is not an event type; it was a v0.2 event type |

CAP records oversight actions; it does not provide oversight, intervention or override
capability.

### Article 53: Obligations for providers of general-purpose AI models

Article 53 applies to providers of general-purpose AI models (technical documentation,
information for downstream providers, copyright policy, training-content summary). Where
a CAP user is such a provider, INGEST and TRAIN events may help document training-data
provenance. Article 53 is not the content-transparency provision; that is Article 50.

### Article 72: Post-market monitoring (high-risk AI systems)

| Provision | CAP record that may be relevant |
|-----------|---------------------------------|
| Post-market monitoring data | Event chain with timestamps; Evidence Pack manifest `CompletenessVerification` counts (§15.3) |

Article 72(3), as replaced by Regulation (EU) 2026/1744, has the Commission adopt
guidance, including a template, on the post-market monitoring plan by 2 September 2027.

---

## SRP Extension

| Evidentiary question | What SRP records | Limit |
|----------------------|------------------|-------|
| Was a refusal policy applied to a recorded request? | GEN_ATTEMPT → GEN_DENY linking with `PolicyID` | Does not show that the policy was adequate |
| Does every recorded attempt have a recorded outcome? | SRP attempt–outcome invariant (§13): ∑GEN_ATTEMPT = ∑GEN + ∑GEN_DENY + ∑GEN_ERROR | Covers recorded attempts only. A request that was never recorded leaves nothing to detect (pre-measurement drop, VAP v1.2 Appendix A). This profile-level invariant is distinct from the VAP v1.2 Completeness Invariant (INT-008) |
| Can the records be checked by a third party? | Evidence Pack (§15) | Subject to trusted keys and anchors |

---

## Conformance levels

CAP v1.0 defines Bronze, Silver and Gold (§2). Silver adds daily external anchoring and
SRP; Gold adds hourly anchoring and HSM-protected keys. In CAP v1.0, external anchoring is
optional at Bronze; VAP v1.2 (INT-006) requires it at every conformance level, so a
Bronze deployment cannot be described as meeting the VAP v1.2 requirement set (see the
[README](../../README.md)). Levels are declared by the implementer (§2.5); no
CAP-specific certification is offered (VC-Certified covers VCP only) and no independent
CAB is registered (VAP ERRATA E-2026-10-21). CAP v1.0 calls for third-party audit at Gold
(§2.5 item 4; Appendix D.3, annual); an audit is not a certification.

---

## Application dates

| Provision | Applies from | Source |
|-----------|--------------|--------|
| Prohibited practices (Art. 5) | 2 February 2025 | Regulation (EU) 2024/1689, Art. 113 |
| Prohibited practices in Art. 5(1), points (ba) and (bb), with Art. 5(1a) and (1b) | 2 December 2026 | Art. 113, third paragraph, point (a), as amended by Regulation (EU) 2026/1744 |
| General-purpose AI model obligations (Chapter V, incl. Art. 53) | 2 August 2025 | Regulation (EU) 2024/1689, Art. 113 |
| Transparency obligations (Art. 50) | 2 August 2026 | Regulation (EU) 2024/1689, Art. 113 |
| Art. 50(2) marking, for systems placed on the market before 2 August 2026 | 2 December 2026 | Art. 111(4), inserted by Regulation (EU) 2026/1744 |
| High-risk obligations for systems classified under Art. 6(2) and Annex III | 2 December 2027 | Art. 113, third paragraph, point (c), as amended by Regulation (EU) 2026/1744 |
| High-risk obligations for systems classified under Art. 6(1) and Annex I | 2 August 2028 | Same |

Dates are stated as of 25 December 2026 and may change; confirm them against the
Official Journal of the European Union. The 2 December 2026 dates have passed.

---

## Disclaimer

This document provides a technical relevance mapping only. It does not constitute legal
advice or a compliance determination. Consult legal counsel for jurisdiction-specific
requirements.

---

## References

- [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)
- [Commission guidelines on Article 50, C/2026/6005](https://eur-lex.europa.eu/eli/C/2026/6005) (OJ C, 12 November 2026)
- [Code of Practice on marking and labelling AI-generated content](https://digital-strategy.ec.europa.eu/en/news/commission-publishes-code-practice-marking-and-labelling-ai-generated-content) (European Commission, 10 June 2026)
- [Directive 2011/93/EU](https://eur-lex.europa.eu/eli/dir/2011/93/oj)
- [CAP Specification v1.0](../CAP-Specification-v1.0.md)
- [SRP Introduction (§11)](../CAP-Specification-v1.0.md#11-srp-introduction)
- [VAP v1.2 Draft 3](https://github.com/veritaschain/vap-spec/blob/main/spec/v1.2/VAP_Framework_Specification.md)

---

*Last updated: 2026-12-25*
