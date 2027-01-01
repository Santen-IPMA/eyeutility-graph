# EyeUtility Graph

A knowledge graph of published health-state utility values (HSUVs) in eye disease: 149 studies and 407 values across 16 groups of eye conditions, linked by study, condition, health state, instrument and country.

**Live site:** https://santen-ipma.github.io/eyeutility-graph/

## What is in it

| | |
|---|---|
| Studies | 149 (from two Europe PMC searches, 9,060 + 6,335 records; 177 + 327 screened at abstract level) |
| Values | 407 utility levels, decrements and gains |
| Conditions | Glaucoma & OHT, AMD, diabetic retinopathy & DME, inherited retinal disease, other retinal disease (RVO, ROP, retinal detachment, floaters), cataract, myopia & refractive error, dry eye & Sjögren's, keratoconus, ocular surface inflammation, uveitis, thyroid eye disease, neuro-ophthalmology, strabismus & amblyopia, anophthalmia & other, visual impairment (mixed causes) |
| Methods | TTO, standard gamble, rating scale, EQ-5D (3L/5L/Y, vision bolt-on), HUI2, HUI3, SF-6D, SF-36-derived utility, CHU-9D, AQoL-7D, AQoL-8D, 15D, VFQ-UI, VisQoL, HUG-5, Glau-U (glaucoma), DRU-I (diabetic retinopathy) |

## Files

- `index.html` – the site (Story, severity view with a drag-and-drop compare tray, 3D graph, value browser, method notes). Opens in any modern browser.
- `data/values.csv` – one row per extracted value, with PMID, condition, health state, instrument, method class, value type, value, dispersion, respondent type and notes.
- `data/studies.csv` – one row per included study.
- `data/screening_log.csv` – decision and reason for every screened record (included, full text needed, excluded).
- `data/benchmarks.csv` – utilities for well-known non-eye diseases used as benchmarks in the **Severity** view, grouped by instrument: EQ-5D (heart failure by NYHA, COPD by GOLD, stroke, lung cancer by stage, breast cancer), SF-6D (heart failure), HUI (Alzheimer's disease by stage on HUI2; Canadian chronic conditions on HUI3), TTO (stroke by mRS, metastatic breast cancer) and standard gamble (metastatic breast cancer, non-small cell lung cancer). Every value was checked against its PubMed abstract; add a row to extend the benchmarks.
- `data/eye-graph.json` – the full dataset used by the site, including the record flow and the benchmarks.
- `vendor/` – d3 7.8.5 and topojson-client 3.1.0 (ISC licence).
- `fonts/` – Geist and Geist Mono (SIL Open Font License).

## Hosting

Served by GitHub Pages from the `main` branch (root). The site is a single static page with no server or back end, and it loads nothing from other services; every push to `main` republishes it.

## Method

1. Europe PMC search: about 70 eye-condition and vision terms combined with a utility term block (utility, EQ-5D, time trade-off, standard gamble, HUI, SF-6D, CHU-9D, AQoL, QALY); MEDLINE records with abstracts.
2. Rule-based pre-screen: removed letters, editorials and similar article types; records not about an eye condition; and records whose title and abstract contain no utility-type number. Cost-effectiveness models (82) and reviews (13) were set aside.
3. Abstract screening and extraction of the remaining 177 records. A study was included when its abstract reports a preference-based utility value, decrement or gain for people with an eye condition.
4. Every extracted value and sample size was checked by script against the abstract text.
5. Update search (November 2026): the search was re-run on Europe PMC (6,335 records). It retrieved all 95 studies already included; after the same rules, 327 new abstracts were screened, giving 54 new studies, 4 more for the full-text queue and 269 exclusions (all listed in the screening log).

## Limits

- Values come from abstracts only; subgroup values reported only in full-text tables are missing (see the full-text queue in the screening log).
- Screening and extraction were AI-assisted, without independent dual human review.
- Countries are recorded only where the abstract names them.
- Some values come from clinicians, the general public, carers, students or parent proxies rather than patients; these are labelled by respondent type.
- A few values are derived from what the abstract reports (for example a stated decrement) and are flagged.

## Acknowledgement

Structure and workflow inspired by [EQ-Graph](https://github.com/abundance-ds/eq-graph) by Abundance Decision Systems. This project is independent and not affiliated with EuroQol or Abundance Decision Systems.

## Licence

Code (`index.html`) is released under the MIT licence; see `LICENSE`. Data in `data/` is released under CC BY 4.0; see `data/LICENSE.md`. Cite the original studies when using their values.
