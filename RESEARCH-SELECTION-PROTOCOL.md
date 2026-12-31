# Lupuscope — Search and Study Selection Protocol (Draft)

## 1. Review question
What published evidence describes epidemiology, clinical manifestations, mechanisms, biomarkers, organ involvement, and outcomes of systemic lupus erythematosus with onset during childhood or adolescence? This is a broad mapping question for the platform library. A narrower question must be written before any focused systematic review or meta-analysis.

## 2. Sources
- PubMed/MEDLINE
- PubMed Central (PMC)
- Crossref or DOI landing pages for bibliographic verification
- Reference lists of eligible reviews and primary studies (backward citation searching)

For every search, record database, exact query, date, filters, and result count. A PubMed-only search must not be described as an exhaustive search of all literature.

## 3. Search concepts
Combine disease terms ("systemic lupus erythematosus", SLE, lupus) AND age/onset terms (childhood-onset, juvenile-onset, pediatric/paediatric, child, adolescent). Add domain terms when running a focused search: nephritis/kidney/renal; neuropsychiatric/neurologic; cardiovascular/cardiac/pulmonary; genetics/genomic; interferon/biomarker/immunology; musculoskeletal/skin.

Example PubMed query (starting point only):
```text
(("systemic lupus erythematosus"[Title/Abstract] OR SLE[Title/Abstract] OR lupus[Title/Abstract])
AND
(child*[Title/Abstract] OR pediatric[Title/Abstract] OR paediatric[Title/Abstract] OR juvenile[Title/Abstract] OR childhood-onset[Title/Abstract] OR adolescent*[Title/Abstract]))
```
This is not a validated sensitive search strategy. Have an experienced reviewer or librarian assess it before claiming systematic-review completeness.

## 4. Core inclusion criteria
1. Human SLE with onset before age 18, or mixed-age SLE data with a separately extractable childhood-onset subgroup.
2. Reports at least one cSLE-relevant topic: epidemiology, clinical features, organ involvement, pathophysiology, genetics, biomarkers, outcomes, quality of life, or health services.
3. Identifiable scholarly publication: full research article, brief report, trial, observational study, or systematic review/meta-analysis.
4. Traceable source with DOI, PMID, PMCID, or stable publisher record.
5. Enough information to establish relevance. Abstract-only records must be labelled `abstract-only`; do not imply full-text extraction.

## 5. Background-only records
Narrative reviews, guidelines, editorials, protocols, conference abstracts, and case reports may be retained in a separate background collection. Do not mix them with primary studies in quantitative synthesis. Protocols and conference abstracts are not completed outcome studies.

## 6. Exclusion criteria
- Adult-onset-only SLE without a separable childhood-onset subgroup.
- Other diseases without extractable SLE-specific findings.
- Animal, in-vitro, or laboratory-only work for a human cSLE evidence collection (optionally retain in a separate preclinical category).
- Duplicate reports (retain the most complete version and link related records).
- Unidentifiable sources or insufficient information to establish relevance.
- Non-scholarly webpages, promotional material, and untraceable claims.

Do not exclude a paper because its results are negative or do not support a hypothesis.

## 7. Screening workflow
1. Export results and preserve original citations.
2. Deduplicate by PMID, PMCID, DOI, and title.
3. Screen titles/abstracts.
4. Retrieve full text where available and assess eligibility.
5. Record one primary exclusion reason for each full-text exclusion.
6. Both team members independently screen a pilot batch, discuss disagreements, refine ambiguous rules, then divide the remaining work with cross-checks.
7. Keep candidate, included, excluded, and background statuses distinct.

## 8. Required record fields
Record ID; PMID; PMCID; DOI; stable URL; title; authors; journal; year; publication type; study design; country/setting; recruitment dates; population and age-at-onset definition; sample size and group counts; domain/tags; outcomes and definitions; main findings with exact values/units; follow-up; author-stated limitations; funding/conflicts; full-text availability; extraction level; screening decision; exclusion reason; reviewer initials/date; verification status.

Never guess missing fields. Use `Not reported`, `Not available`, or `Not yet extracted` as appropriate.

## 9. Quality appraisal
Choose a tool by design, not a generic score by study type. Potential tools include RoB 2 for randomized trials, ROBINS-I for non-randomized intervention studies, an appropriate JBI checklist or Newcastle–Ottawa Scale for observational studies, and AMSTAR 2 for systematic reviews. Confirm tool applicability and version. Record reviewer judgments and reasons.

## 10. Quantitative synthesis
Do not pool studies just because they cover the same topic. Confirm compatible populations, exposure/intervention, outcome definitions, time points, effect measures, and designs. If compatibility is not established, use narrative/descriptive comparison.

## 11. Status labels
- Candidate — discovered, not screened.
- Title/abstract screened — first screening completed.
- Full text pending — potentially eligible, full text not checked.
- Included — full text — meets criteria and full text checked.
- Included — abstract only — preliminary eligibility, abstract only; clearly flagged.
- Background — context only, not part of primary synthesis.
- Excluded — fails eligibility; reason recorded.
- Duplicate — linked to retained report.

## 12. Scope statement
The current Lupuscope library is a curated prototype collection. Its record count is not a measure of all cSLE literature, and low counts in a domain do not prove that the domain is under-researched globally.
