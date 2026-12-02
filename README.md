# Frosteam Cited Studies Bibliography

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24144701.svg)](https://doi.org/10.5281/zenodo.24144701)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Bibliography of the 191 scientific studies and scholarly references cited in, or used as supporting references for, the Frosteam Journal ([thefrosteam.com/blogs/articles](https://thefrosteam.com/blogs/articles)), The Science page ([thefrosteam.com/pages/the-science](https://thefrosteam.com/pages/the-science)) and the Frosteam knowledge base. The topics are facial cold therapy, cold-water immersion and the diving reflex, facial steam and skin barrier physiology, aromatherapy, skin science and wellbeing.

The full list can be searched and filtered by topic and evidence class on the Frosteam Research Library: [thefrosteam.com/pages/scientific-references](https://thefrosteam.com/pages/scientific-references).

This repository mirrors **version 1.2 (2026-12-02)** of the dataset archived on Zenodo. The archived record is the reference version:

- Concept DOI, always the latest version: [10.5281/zenodo.24144701](https://doi.org/10.5281/zenodo.24144701)
- Version 1.2 DOI: [10.5281/zenodo.24755282](https://doi.org/10.5281/zenodo.24755282)

## File

`frosteam-cited-studies-bibliography.csv`: UTF-8, comma-separated, one row per study, sorted by title.

| Column | Content |
|---|---|
| doi | Digital Object Identifier, in lowercase (empty for the one study that has no DOI) |
| pmid | PubMed identifier, when one exists |
| pmcid | PubMed Central identifier, when one exists |
| title | Official title, as registered with Crossref |
| first_author | First author: family name and initials, PubMed style (for example "Gooden BA") |
| year | Year of publication |
| journal_or_book | Journal, book or book series |
| wikidata_qid | Wikidata item for the study (empty when no item exists yet) |
| wikidata_url | Link to the Wikidata item |
| cited_on_thefrosteam_com | `yes` = cited with a link on thefrosteam.com; `no` = supporting reference used in editorial research or in the Frosteam knowledge base, not linked on the site |
| main_topic | Main topic of the study |
| topics | Main topic followed by secondary topics, separated by semicolons |
| evidence_class | `Direct` = human study with a comparable facial stimulus; `Indirect` = same type of stimulus on another body area, or a review; `Mechanistic` = laboratory or preclinical study; `Context` = skin science, stress or behaviour |
| study_type | Study design, checked against the indexed publication types and abstracts in PubMed or Europe PMC |
| relevant_to | Frosteam products whose technology the study is relevant to (Harmony, Dive Breather, Face Roller); empty for general context. This column never means that the study evaluated a Frosteam product |

## Counts

- 191 studies: 176 cited on thefrosteam.com and 15 supporting references.
- 190 have a DOI, 184 have a PMID and 79 have a PMCID. All 191 studies have a Wikidata item.
- Publication years range from 1965 to 2025.
- Evidence classes: 16 Direct, 77 Indirect, 9 Mechanistic, 89 Context.

## Changes in v1.2

- Added 6 studies that are cited on thefrosteam.com and were missing from v1.1: DOI 10.1016/j.ijwd.2018.03.002 (Rahrovan S, 2018, review of male versus female skin; Wikidata Q91267998), DOI 10.1111/psyp.14183 (Ackermann SP, 2022, meta-analysis of the diving response and cardiac vagal activity), 10.1038/s41598-022-23222-9 (Richer R, 2022, randomized controlled trial of the cold face test), 10.3121/cmr.2017.1363 (Purnamawati S, 2017), 10.4040/jkan.2006.36.7.1123 (Hwang JH, 2006), 10.1038/s41574-018-0059-4 (Franceschi C, 2018). Their titles, years and journals come from Crossref; their PMIDs, PMCIDs, first authors and publication types from PubMed (checked on 2026-12-02); their Wikidata items (Q142362287, Q142362306, Q47759931, Q79519649, Q56363344) were found or created by their DOI (P356); the first two were created on 2026-12-02.
- The 185 rows of v1.1 are unchanged.

## Changes in v1.1

- Added 3 studies cited in the Frosteam knowledge base, all on the facial diving response (cold face test): DOI 10.1152/jappl.1983.54.3.661, 10.1042/cs0780139 and 10.1007/s004210000217. Their titles come from Crossref, their PMIDs and first authors from Europe PMC, and their Wikidata items (Q52707738, Q43867559, Q54516274) were found by their DOI (P356).
- Added five classification columns: main_topic, topics, evidence_class, study_type and relevant_to.
- The 182 rows of v1.0 are unchanged in their first ten columns.

## Method and verification

- **Titles, years and journals**: taken from the Crossref API, which is the official DOI registry.
- **First authors**: taken from Europe PMC or PubMed (PubMed-style initials) and cross-checked against Crossref.
- **Wikidata items**: each item's DOI (P356), or its PMID (P698) for the study without a DOI, matches the row.
- **Study types and evidence classes**: assigned from the indexed publication types and the abstracts in Europe PMC (168 abstracts read on 2026-11-30) and PubMed (5 records checked on 2026-12-02); for the references without an indexed abstract, from the title and the Crossref record. The classification describes the study design and its relation to the Frosteam ritual; it is not a quality appraisal.

## Declaration of interests

This bibliography was compiled by Ritchie Deraiche, founder and president of Frosteam (9527-3165 Québec inc.). Frosteam is a company that sells Frosteam Harmony, an at-home facial device.

The list is not a systematic review and was not peer reviewed. It records the references cited on thefrosteam.com and the supporting references used in editorial research.

## Scope and disclaimer

This dataset only lists bibliographic references. It does not summarize, endorse or reinterpret the findings of the cited studies. Their copyright and licenses remain with their authors and publishers. Being listed here, including in the relevant_to column, does not mean that a study evaluated, or supports, any Frosteam product. Nothing in this dataset is medical advice.

## Related open data

- [Frosteam Harmony — Official FAQ](https://doi.org/10.5281/zenodo.24400642) (DOI 10.5281/zenodo.24400642) · source: [thefrosteam/harmony-faq](https://github.com/thefrosteam/harmony-faq) · [Hugging Face](https://huggingface.co/datasets/thefrosteam/harmony-faq)
- [Frosteam Intellectual Property Register](https://doi.org/10.5281/zenodo.24146611) (DOI 10.5281/zenodo.24146611)
- Wikidata item for this bibliography: [Q142176580](https://www.wikidata.org/wiki/Q142176580) · Frosteam: [Q141818757](https://www.wikidata.org/wiki/Q141818757)
- All Frosteam datasets: [Zenodo community](https://zenodo.org/communities/frosteam)

## Author, license and citation

- **Author**: Ritchie Deraiche, Founder & President, Frosteam (9527-3165 Québec inc.), ORCID [0009-0008-2761-667X](https://orcid.org/0009-0008-2761-667X).
- **License for this compilation**: Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). See [LICENSE](LICENSE).
- **Suggested citation**: Deraiche, R. (2026). *Frosteam Cited Studies Bibliography* (v1.2) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24144701

```bibtex
@dataset{deraiche_2026_frosteam_bibliography,
  author    = {Deraiche, Ritchie},
  title     = {Frosteam Cited Studies Bibliography: 191 Scientific References on Facial Cold Therapy, Facial Steam and Aromatherapy},
  year      = {2026},
  version   = {1.2},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24144701},
  url       = {https://doi.org/10.5281/zenodo.24144701}
}
```
