<div align="center">
  <img src="profile/assets/synomosai-banner.svg" alt="SynomosAI — Human &amp; AI, Living and Evolving Together. 人与 AI，共生共进。 Symbiosis · Governance · Co-evolution" width="100%">
</div>

# SynomosAI (Nomos AI) — Organization Home

**Human & AI, Living and Evolving Together.**  
**人与 AI，共生共进。**

**Brand philosophy**: `Symbiosis · Governance · Co-evolution` / 共生 · 共治 · 共进化  
**Engineering pillars**: `Identity · Traceability · Governance · Symbiosis` / 身份 · 溯源 · 治理 · 共生

[Chinese version](https://github.com/SynomosAI/.github/blob/main/README.md) · [LGD Lab](https://synomosai.github.io/lgd-lab/) · [Open Review Bench](https://github.com/SynomosAI/open-review-bench) · [Skill Ecosystem](https://github.com/SynomosAI/synomosai-skills)

> Humans should not be merely users of AI, and AI should not be merely a tool.  
> We work toward a society of long-term collaboration grounded in human values, shared rules and clear responsibility boundaries.  
> — a shared orientation for XLGD · LGD · UIBC · AITB · ORB · SynomosAI.

---

## Start here — choose a path

| I want to… | Go to | What you will find |
|---|---|---|
| See a runnable assurance lab | **[LGD Lab ↗](https://synomosai.github.io/lgd-lab/)** · [repo](https://github.com/SynomosAI/lgd-lab) | Public preview: four outcomes, evidence grades, Reliance Records, reports and limits |
| Read / challenge the theory | [traceability-audit](https://github.com/SynomosAI/traceability-audit) · [LGD Lifecycle Governance Doctrine](https://github.com/zhaoxinghua09-cell/lgd-theory) | The stance on identity, traceability, governance and symbiosis; concept DOI |
| Try an open review bench | [open-review-bench](https://github.com/SynomosAI/open-review-bench) | A bench, not a body: rerunnable review, nine-seat perspectives, gap cards |
| Get tools / Agent Skills | [synomosai-gov-tooling](https://github.com/SynomosAI/synomosai-gov-tooling) · [synomosai-skills](https://github.com/SynomosAI/synomosai-skills) | Governance tools, MCP / OpenAPI, installable skills catalogue |
| Find the org entry / AI-readable files | [`SynomosAI/.github`](https://github.com/SynomosAI/.github) | This page, security policy, [llms.txt](llms.txt), [AGENTS.md](AGENTS.md) |

---

## What we are building

**An AI lifecycle governance engineering system around registry, evidence and gates.**

The three brand words give posture; the four working pillars give engineering interfaces:

| Working pillar | Question | Directions / representative repos |
|---|---|---|
| **Identity** | Who acts? Are identity and authority separate? | `synomosai-gov-tooling` · AI passport / identity specs |
| **Traceability** | Can this fact chain be reconstructed — who, when, what changed? | `traceability-audit` · `traceability-audit-team` · `audit-trail-keeper` |
| **Governance** | When evidence is insufficient, may we act? Who can release? | `SynomosAI/lgd-lab` · `ai-governance-audit-chain` · `human-oversight-gate` |
| **Symbiosis** | How do humans and AI collaborate and review each other over time? | `open-review-bench` · `synomosai-skills` · `ai-grader` |

**How the brand words turn into work**

- **Symbiosis** — not humans as a training-data source and not AI as a mere tool: public review, human counter-sign, portable evidence.
- **Governance** — register, evidence, gate; **registration ≠ authorisation; signature ≠ truth; missing evidence is not a pass**.
- **Co-evolution** — versions, validity, `STALE`, re-evaluation, withdrawal and dispute stay on record. Conclusions may be rewritten by new evidence; history is not silently deleted.

---

## New entry: LGD Lab

**Open AI Trust Laboratory · Test · Verify · Trust**  
A public evidence workbench: not just a score, but checkable fields for whether — and until when — a conclusion may be relied on.

- **Four outcomes**: `ALLOW / REFUSE / NOT EVALUABLE / STALE` (order `REFUSE > NOT EVALUABLE > STALE > ALLOW`)
- **Evidence grades**: E0–E4 by independence; a same-operator self-run cannot be written as independent review
- **Scope and time**: scope, `as_of`, `valid_until`, withdrawal / supersession / dispute stay on record
- **Negative controls first**: show the instrument can go red; the three expected-FAIL cases of the AITB selftest are recorded
- **Current public snapshot** (2026-12-20): 12 test files, 99 tests passing; 1 internal self-use; **external independent validation / adoption = 0**
- Explicit limits: **not a certification body, not an independent third party, not a service or production multi-tenant sandbox**; the current signing key is a public demo key

**Links**: [site](https://synomosai.github.io/lgd-lab/) · [code](https://github.com/SynomosAI/lgd-lab) · [culture charter v0.1](https://github.com/SynomosAI/lgd-lab/blob/main/docs/LGD-LAB-ORGANIZATIONAL-CULTURE-20261220.md) · [competitor & accuracy report v2](https://github.com/SynomosAI/lgd-lab/blob/main/docs/LGD-LAB-COMPETITIVE-REPORT-20261220.md)

---

## Core 5 · governance line

| Layer | Repo | Description |
|---|---|---|
| **Theory** | [`zhaoxinghua09-cell/lgd-theory`](https://github.com/zhaoxinghua09-cell/lgd-theory) | LGD Lifecycle Governance Doctrine · text all rights reserved · concept DOI `10.5281/zenodo.22456647` |
| **Protocol** | [`zhaoxinghua09-cell/uibc-core`](https://github.com/zhaoxinghua09-cell/uibc-core) | reference implementation + conformance tests (code Apache-2.0) |
| **Verification** | [`zhaoxinghua09-cell/silent-failure-catalog`](https://github.com/zhaoxinghua09-cell/silent-failure-catalog) · [`zhaoxinghua09-cell/assayance`](https://github.com/zhaoxinghua09-cell/assayance) | silent-failure catalogue · a meta-method for whether a check is a check |
| **Entry** | [`zhaoxinghua09-cell/LGD`](https://github.com/zhaoxinghua09-cell/LGD) | public entry and contribution system: RUN IT / BREAK IT / BUILD IT |
| **Review Bench** | [`SynomosAI/open-review-bench`](https://github.com/SynomosAI/open-review-bench) | rerunnable, recomputable review bench; gaps become cards; a human signs |

> The older theory / protocol / verification / entry repositories still live under `zhaoxinghua09-cell`. `SynomosAI` hosts the review bench and LGD Lab, and is converging the public entry onto this organization home.

---

## Skills and tools

- **Skill ecosystem**: [`SynomosAI/synomosai-skills`](https://github.com/SynomosAI/synomosai-skills) — Agent Skills (`SKILL.md` convention)
- **Governance chain**: `ai-governance-audit-chain` · `audit-trail-keeper` · `human-oversight-gate` · `publish-quality-gate` · `regulatory-review-planner`
- **Quality gates**: `research-quality-gate` · `code-review-standard` · `continuous-test-review-loop` · `academic-pre-review-committee` · `autoreview`
- **Evaluation / cognition**: `ai-grader` · `premise-and-config-audit` · `traceability-audit-team`
- **Governance tools**: [`SynomosAI/synomosai-gov-tooling`](https://github.com/SynomosAI/synomosai-gov-tooling) (MCP Server + OpenAPI governance API)

## How we work (culture summary)

**Accuracy before shine · registration is not authorization · independence has a name · limits are part of the product · machine speed, human authority · open to inspect, private by default · contested, revisable, reusable.**

- A capability without evidence is not written as passing; if it cannot be judged, write `NOT EVALUABLE`.
- Public reports carry `does not prove` / `not a certification`; numbers carry dates, sources and limits.
- AI may draft, test, find errors and route — it **cannot sign for a human, be an independent witness, or make the final release decision**.
- Errors are publicly correctable; history is kept, not silently deleted.

Longer working draft: [LGD Lab / SynomosAI culture charter v0.1](https://github.com/SynomosAI/lgd-lab/blob/main/docs/LGD-LAB-ORGANIZATIONAL-CULTURE-20261220.md).

---

## Boundaries (read first)

- **Not a certification body or accredited laboratory**; no certificates; no representation of any standards organization.
- **Not an independent third party**; all LGD Lab sample receipts are currently same-operator; external independent validation = 0.
- **Not a commercial service commitment**; this is theory stance and tooling exploration, not a claim of commercial delivery or named customers.
- References to ISO/IEC 42001, NIST AI RMF, GB/Z 185, EU AI Act and other external standards are public-source summaries — **verify independently** before formal use.
- API, authorization codes and ambassador programmes are roadmap items; future items are not written as present facts.
- The public demo key's seed lives in the `SynomosAI/lgd-lab` repo; anyone can sign. It is a prototype, not an identity, trust anchor or authorization.

## Repository structure

`SynomosAI/.github` is the organization-level configuration and facade repository (GitHub convention; the org home page renders `profile/README.md`):

- `profile/README.md` — org home page content (kept in sync with root `README.md`)
- `profile/assets/synomosai-banner.svg` — org home brand banner
- `SECURITY.md` — organization security policy
- `CODEOWNERS` — code-review ownership
- `llms.txt` / `llms-full.txt` / `AGENTS.md` / `README.en.md` — AI discoverability and English index
- `LICENSE-CONTENT` — content licence (ARR + citation notice)

## Licence and security

- Content in this repository is **All Rights Reserved + cite with attribution**; see [LICENSE-CONTENT](LICENSE-CONTENT). Code repositories are governed by their own LICENSE.
- Report security issues per [SECURITY.md](SECURITY.md); contribution guidance lives in each code repository.
- Copyright, ownership and citation wording appear below; only maintainers change them.

### Ownership declaration (verbatim from "LGD External Representation Standard" v1.4 §3.2)

```
© 2026 赵兴华 / Steven Zhao·China (ORCID 0009-0001-0512-1237). All rights reserved.
Attribution: LGD (Lifecycle Governance Doctrine) — SynomosAI initiative
Name status: "SynomosAI" / "MedXpert" — not a registered legal entity; no trademark registered
Production reference (self-reported): MedXpert — not a certification or endorsement
Code license: this page carries no code; LGD governance-line code repos are Apache-2.0 (see repo LICENSE)
Cite as: no standalone DOI — theory source zhaoxinghua09-cell/lgd-theory · concept DOI 10.5281/zenodo.22456647
```
