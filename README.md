# Designing the Post-AI Enterprise

**What Factory Electrification Teaches Us About Rebuilding Organizations Around Persistent Obligations**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Publication Date](https://img.shields.io/badge/Published-December%202026-1f4e79.svg)](https://keyexchange.org/post-ai-enterprise/)
[![Format](https://img.shields.io/badge/Format-Open%20Access%20Monograph-2e6f40.svg)](https://keyexchange.org/post-ai-enterprise/designing-the-post-ai-enterprise.pdf)

- **Author:** Ashton Mozano (`ash@keyexchange.org`)
- **ORCID iD:** [https://orcid.org/0009-0009-7801-019X](https://orcid.org/0009-0009-7801-019X)
- **Canonical Web Edition:** [https://keyexchange.org/post-ai-enterprise/](https://keyexchange.org/post-ai-enterprise/)
- **Print PDF Edition:** [designing-the-post-ai-enterprise.pdf](https://keyexchange.org/post-ai-enterprise/designing-the-post-ai-enterprise.pdf)
- **Publication Date:** December 28, 2026
- **License:** Creative Commons Attribution 4.0 International (`CC BY 4.0`)

---

## Executive Summary

A school sends its uniform supplier a corrected roster. Two names have changed, and one student needs a different size. The truck leaves tomorrow. The factory has already printed the work order. Has anyone started stitching?

That last question matters more than how fast the supplier can answer an email. Before the first stitch, a correction costs a few minutes. After it, a replacement can consume the last blank in that size, displace another school's order, or miss the truck. A faster reply helps only if the factory can still act on it.

This concrete test frames the real design problem of enterprise AI: **How close to dispatch can an organization accept a change and still deliver the right outcome on time, at the agreed cost, without breaking another promise?**

Most enterprises are not yet organized around that question. In a U.S. Census Bureau working paper revised in October 2026 covering more than 117,000 employer firms, **64% of U.S. businesses using AI reported none of the organizational adjustments listed in the survey**; roughly 15% reported developing new workflows, and only about 10% reported any human task replacement. Linked survey and administrative records covering workers and workplaces in exposed occupations in Denmark (revised March 2026) tell a parallel story: Rapid workplace uptake and new oversight duties, yet estimated effects on earnings and recorded hours were bounded within 2% in magnitude across the first two years of generative AI adoption. Meanwhile, on METR's *Time Horizon 1.1* software benchmark (last model addition May 8, 2026; maintenance freeze noted September 8, 2026), three early-2026 production models reached a predicted 50% success rate on tasks taking human experts **5.7–12.0 hours**, while demanding 80% predicted success cuts those human-expert task-difficulty horizons **roughly 4× to 10×** (to **0.9–1.5 hours**)—and openly licensed models such as Alibaba's Apache 2.0 **Qwen4-35B-A3B** (35B language-model parameters with 3B active, plus 20B n-gram embeddings and 2B MTP, ~57B total checkpoint parameters; native 1M-token context) can be deployed on organization-controlled infrastructure subject to hardware, workload, and end-to-end data-flow verification.

Against that empirical baseline, this monograph advances three arguments:

1. **Design around the persistent obligation, not the task:** Every enterprise maintains continuing promises to customers, employees, and regulators. A *persistent obligation* has four explicit parts: A named owner, a verifiable condition with clear start and end boundaries, hard limits on authority and spend, and external evidence showing whether the condition holds.
2. **Treat inherited structures as hypotheses about scarce human attention:** Meetings, early batch cutoffs, annual plans, approval chains, and sampled audits evolved because human attention and coordination were expensive. When coordination costs fall, each structure must earn its keep again.
3. **Separate process redesign from delegated autonomy:** Redesigning stock, timing, and records around ordinary deterministic software is the baseline investment. An AI assistant inside the old workflow is a second investment. Granting an agent authority to act inside the redesigned workflow is a third. Each must beat the simpler option after review, error, and recovery costs are counted.

> **Keep responsibility for the promise stable. Let the way the work gets done change with the circumstances.**

---

## Figure 1: Factory Power Evolution Mapped to Enterprise Operating Models

![Four stages of factory power distribution mapped to enterprise operating models](./assets/diagrams/fig1-textile-evolution.svg)

*Figure 1. Central mechanical shafts, central electric substitution, group drive, and unit electric drive mapped to legacy enterprise queues, AI task wrappers, team-level automation, and obligation-driven closed-loop execution.*

---

## Repository Contents

| Path | Description |
|---|---|
| `designing-the-post-ai-enterprise.pdf` | Complete print-ready US Letter monograph with outline bookmarks, 13 sections, 5 embedded vector diagrams, 14 tables, 24 glossary terms, 30 references, and open-license/AI-assistance colophon. |
| `designing-the-post-ai-enterprise.md` | Full canonical Markdown source text of the monograph. |
| `assets/diagrams/fig1-textile-evolution.svg` | Figure 1: Four stages of factory power distribution mapped to enterprise operating models. |
| `assets/diagrams/fig2-decision-loop.svg` | Figure 2: Linear request pipelines contrasted with a six-step closed-loop reconciliation cycle. |
| `assets/diagrams/fig3-seven-layers.svg` | Figure 3: Seven layers of responsibility in an obligation-driven enterprise. |
| `assets/diagrams/fig4-org-vs-execution.svg` | Figure 4: Permanent functional silos compared with stable accountability and temporary execution groups. |
| `assets/diagrams/fig5-graduated-autonomy.svg` | Figure 5: Author's six-level graduated autonomy ladder showing the Level 2 to Level 3 promotion gate. |
| `CITATION.cff` | Machine-readable Citation File Format (`CFF 1.2.0`) metadata for GitHub and Zenodo. |
| `citation.bib` | BibTeX citation entry for LaTeX and reference managers. |
| `LICENSE` | Creative Commons Attribution 4.0 International (`CC BY 4.0`) legal notice. |

---

## How to Cite

### APA / Plain Text

> Mozano, A. (2026). *Designing the Post-AI Enterprise: What Factory Electrification Teaches Us About Rebuilding Organizations Around Persistent Obligations*. December 2026. Available at https://keyexchange.org/post-ai-enterprise/

### BibTeX

```bibtex
@techreport{mozano2026postai,
  author      = {Mozano, Ashton},
  title       = {Designing the Post-AI Enterprise: What Factory Electrification Teaches Us About Rebuilding Organizations Around Persistent Obligations},
  year        = {2026},
  month       = dec,
  type        = {Architecture Monograph},
  url         = {https://keyexchange.org/post-ai-enterprise/},
  note        = {Open Access (CC BY 4.0). ORCID: 0009-0009-7801-019X. Contact: ash@keyexchange.org}
}
```

---

## License, Independent Capacity, and AI-Assistance Disclosure

- **License:** Copyright © 2026 Ashton Mozano. Released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share, quote, and adapt this work with attribution.
- **Independent Capacity:** The views expressed in this monograph are strictly the author's own and do not represent any current or former employer.
- **Generative AI Disclosure:** During the preparation of this monograph, the author used large language models (Gemini, GPT, and Claude) for structural editing, adversarial review, and drafting assistance. After using these tools, the author reviewed, edited, and finalized the text, audited the bibliography and cited figures against accessible primary texts, datasets, and publisher records, and takes full responsibility for all claims and content.
