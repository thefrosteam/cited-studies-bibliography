# Frosteam Cited Studies Bibliography

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24144701.svg)](https://doi.org/10.5281/zenodo.24144701)

Bibliography of the 182 scientific studies and scholarly references cited in, or used as supporting references for, the Frosteam Journal ([thefrosteam.com/blogs/articles](https://thefrosteam.com/blogs/articles)) and The Science page ([thefrosteam.com/pages/the-science](https://thefrosteam.com/pages/the-science)). The topics are facial cold therapy, cold-water immersion and the diving reflex, facial steam and skin barrier physiology, and aromatherapy.

This repository mirrors version 1.0 (2026-11-11) of the dataset archived on Zenodo. The archived record is the reference version: **DOI [10.5281/zenodo.24144701](https://doi.org/10.5281/zenodo.24144701)** (all versions).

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
| wikidata_qid | Wikidata item for the study |
| wikidata_url | Link to the Wikidata item |
| cited_on_thefrosteam_com | `yes` = cited with a link on thefrosteam.com; `no` = supporting reference used in editorial research, not linked on the site |

## Counts

- 182 studies: 170 cited on thefrosteam.com and 12 supporting references.
- 181 have a DOI, 175 have a PMID and 76 have a PMCID.
- Publication years range from 1965 to 2025.

## Method and verification (2026-11-11)

- **Titles, years and journals**: taken from the Crossref API, which is the official DOI registry.
- **First authors**: taken from Europe PMC (PubMed-style initials) and cross-checked against Crossref.
- For the 9 studies that are not indexed by DOI in Europe PMC, the first author comes from Crossref, cross-checked against OpenAlex.
- For the one study with no author record in Crossref or OpenAlex, it comes from the publisher's article page.
- **Wikidata items**: every item was checked. Its DOI (P356), or its PMID (P698) for the study without a DOI, matches the row, and no item is a redirect.
- **PMID and PMCID**: cross-checked between Wikidata and Europe PMC, with 0 discrepancies.

## Declaration of interests

This bibliography was compiled by Ritchie Deraiche, founder and president of Frosteam (9527-3165 Québec inc.). Frosteam is a company that sells Frosteam Harmony, an at-home facial device.

The list is not a systematic review and was not peer reviewed. It records the references cited on thefrosteam.com and the supporting references used in editorial research.

## Scope and disclaimer

This dataset only lists bibliographic references. It does not summarize, endorse or reinterpret the findings of the cited studies. Their copyright and licenses remain with their authors and publishers. Being listed here does not mean that a study evaluated, or supports, any Frosteam product. Nothing in this dataset is medical advice.

## Related open data

- [Frosteam Harmony — Official FAQ](https://doi.org/10.5281/zenodo.24400642) (DOI 10.5281/zenodo.24400642) · source: [thefrosteam/harmony-faq](https://github.com/thefrosteam/harmony-faq)
- [Frosteam Intellectual Property Register](https://doi.org/10.5281/zenodo.24146611) (DOI 10.5281/zenodo.24146611)
- Wikidata item for this bibliography: [Q142176580](https://www.wikidata.org/wiki/Q142176580)
- All Frosteam datasets: [Zenodo community](https://zenodo.org/communities/frosteam)

## Author, license and citation

- **Author**: Ritchie Deraiche, Founder & President, Frosteam (9527-3165 Québec inc.), ORCID [0009-0008-2761-667X](https://orcid.org/0009-0008-2761-667X).
- **License for this compilation**: Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Suggested citation**: Deraiche, R. (2026). *Frosteam Cited Studies Bibliography* (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24144701
