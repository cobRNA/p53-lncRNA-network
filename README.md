# The lncRNA logic of the expanding p53 network

Data accompanying the review by Liu, Sukhenko, Yaghmouri, Mehdi, Swiatkowska, Dutkiewicz, Koralewska and Uszczyńska-Ratajczak.

<p align="center">
  <img src="graphical_abstract.png" width="1000"
       alt="Graphical abstract">
</p>

<p align="center">
  <em>Graphical abstract</em>
</p>

## Files

| File | Rows | Content |
|---|---|---|
| [`p53_lncRNA_35.tsv`](p53_lncRNA_35.tsv) | 35 | the lncRNAs discussed in the review, with mechanism and references |
| [`p53_lncRNA_screen_included.tsv`](p53_lncRNA_screen_included.tsv) | 127 | the literature screen: every record with a direct link between a lncRNA and p53, scored |
| [`p53_lncRNA_screen_excluded.tsv`](p53_lncRNA_screen_excluded.tsv) | 268 | the literature screen: every paper that was excluded, with the reason |
| [`p53_lncRNA_screen_summary.tsv`](p53_lncRNA_screen_summary.tsv) | 89 | one row per lncRNA of the screen, with what was reported for it and whether the review discusses it |

All files are tab-separated, UTF-8, with one header line. `lncRNA` is spelled the same way in every file, and `pmid` identifies a paper.

## The literature screen

**Search.** PubMed was searched on 2 December 2026 with two queries. The binding query returned 169 papers and the target query 259, 49 of them in both, which gives 379 papers. 5 papers that the review discusses were not found by either query and were added by hand, so 384 papers were screened. The column `found_by` records the route for each paper.

Binding query:

```
("RNA, Long Noncoding"[MeSH] OR lncRNA[tiab] OR lncRNAs[tiab] OR lincRNA[tiab] OR lincRNAs[tiab] OR "noncoding RNA"[tiab] OR "non-coding RNA"[tiab] OR "noncoding RNAs"[tiab] OR "non-coding RNAs"[tiab] OR "antisense transcript"[tiab]) AND ("p53 binds"[tiab:~3] OR "p53 binding"[tiab:~3] OR "p53 interacts"[tiab:~3] OR "p53 interacted"[tiab:~3] OR "p53 interaction"[tiab:~3] OR "p53 interacting"[tiab:~3] OR "p53 associates"[tiab:~3] OR "p53 bound"[tiab:~3] OR "p53 bind"[tiab:~3] OR "p53 antisense"[tiab:~3]) NOT Review[Publication Type]
```

Target query:

```
("RNA, Long Noncoding"[MeSH] OR lncRNA[tiab] OR lncRNAs[tiab] OR lincRNA[tiab] OR lincRNAs[tiab] OR "noncoding RNA"[tiab] OR "non-coding RNA"[tiab] OR "noncoding RNAs"[tiab] OR "non-coding RNAs"[tiab]) AND ("p53 target"[tiab:~2] OR "p53 induced"[tiab:~2] OR "p53 induces"[tiab:~2] OR "p53 regulated"[tiab:~1] OR "p53 responsive"[tiab:~1] OR "p53 inducible"[tiab:~1] OR "p53 activated"[tiab:~1] OR "p53 response element"[tiab:~2] OR "p53 transcriptional target"[tiab:~3] OR "p53 effector"[tiab:~1]) NOT Review[Publication Type]
```

**Inclusion rule.** Primary research on a named lncRNA that shows a direct link to p53 by experiment:

- A. the lncRNA associates physically with p53 protein, wild type or mutant;
- B. the lncRNA binds or pairs with TP53 mRNA;
- C. the lncRNA gene is a direct transcriptional target of p53, shown by p53 binding at the locus or by a reporter with the response element, together with p53-dependent expression.

A paper that studies several lncRNAs gives one record per lncRNA.

**Result.** 116 papers were included and 268 excluded. The included papers give 127 records and 89 named lncRNAs. One further record (Idogawa 2014) describes a set of 23 lincRNAs that the abstract does not name. By class of evidence, 69 records show a direct target of p53, 39 binding to p53 protein, 16 a direct target that also acts back on p53, and 3 binding to TP53 mRNA.

**Reasons for exclusion.**

| Reason | Papers |
| --- | --- |
| indirect, acts on p53 through another factor | 83 |
| other RNA class | 44 |
| indirect, p53-dependent without a p53 site shown | 39 |
| other | 38 |
| p53 only as a readout | 26 |
| not primary research | 23 |
| no named lncRNA | 15 |

**Scoring.** Each included paper was scored against a written rubric, from the full text in PubMed Central where one could be retrieved, or from a PDF supplied by the authors (96 records in all), and from the abstract otherwise (31 records, column `read_from`). Nine papers discussed in the review were scored from PDFs supplied by the authors. Supplementary files were not read. A score of `yes` means that the text shows it. `not assessable` means that the text read is silent, which is the usual value for a record scored from an abstract. Screening and scoring were done by Claude (Anthropic), one reading per paper, and have not yet been checked by a second reader. The column `scoring_confidence` marks the records that most need checking.

## Columns of `p53_lncRNA_35.tsv`

| Column | Meaning |
|---|---|
| `lncRNA` | name of the transcript, with a common alias where one exists |
| `link_to_p53` | direction of the regulation (acts on p53, induced or repressed by p53, feedback) |
| `reported_mechanism` | mechanism as reported in the cited study |
| `step_of_p53_life_cycle` | step on which the transcript acts, as placed in Figure 4 of the review |
| `references` | supporting publications, separated by ` \| ` |

Rows are grouped by the direction of the regulation and ordered within each group along the life cycle of p53.

## Columns of `p53_lncRNA_screen_included.tsv`

One row per lncRNA and paper, sorted by lncRNA and year.

| Column | Meaning |
|---|---|
| `lncRNA` | name used in this repository |
| `name_in_paper` | name used by the authors of the paper |
| `first_author`, `year` | first author's surname and year of publication |
| `in_review` | `yes` if the review discusses this lncRNA |
| `evidence_class` | binds p53 protein, binds TP53 mRNA, direct target of p53, or direct target with feedback |
| `direction` | p53 induces lncRNA, p53 represses lncRNA, lncRNA acts on p53, feedback, or other |
| `evidence` | the experiments that show the link |
| `binding_to_p53_shown` | yes, no, `tested, negative`, or not assessable |
| `p53_site_at_locus_shown` | p53 binding at the lncRNA locus, or a reporter with the response element |
| `p53_domain_mapped`, `p53_domain_detail` | binding mapped to a region of p53 protein with truncations, deletions or domain constructs; `not applicable` for lncRNAs that do not bind p53 |
| `p53_isoforms_compared`, `p53_isoforms_detail` | an experiment used or distinguished p53 isoforms |
| `copy_number_measured`, `copy_number_detail` | absolute copies of the lncRNA per cell were reported |
| `compartment_determined`, `compartment_detail` | location of the lncRNA, or of its interaction with p53, determined by experiment |
| `rna_region_mapped`, `rna_region_detail` | the region of the lncRNA that binds was mapped |
| `wild_type_p53_examined` | experiments in cells with wild-type p53 or with wild-type p53 protein; `no` also covers papers that do not state the p53 status |
| `mutant_p53_tested`, `mutant_p53_detail` | a missense or hotspot mutant, or a cell line chosen for its mutant p53, was tested |
| `p53_null_or_knockdown_control` | p53-null cells, knockout or knockdown used as a control |
| `lncRNA_perturbation` | knockdown, knockout, overexpression, a combination, or none |
| `animal_experiment` | an animal experiment with the lncRNA manipulated or measured |
| `effect_on_p53` | effect of the lncRNA on the level or activity of p53 |
| `species`, `system` | species and the cells or tissues of the main experiments |
| `read_from` | full text or abstract only |
| `scoring_confidence` | high, medium or low |
| `found_by` | binding query, target query, added by hand, separated by ` \| ` |
| `correction_notice` | erratum recorded by Crossref, or none |
| `pmid`, `pmcid`, `doi`, `title` | identifiers and title of the paper |

Detail columns are empty where there is nothing to add.

## Columns of `p53_lncRNA_screen_excluded.tsv`

One row per paper, sorted by reason for exclusion.

| Column | Meaning |
|---|---|
| `lncRNA_or_subject` | the lncRNA or other subject of the paper, `none named` where there is none |
| `first_author`, `year` | first author's surname and year of publication |
| `reason_for_exclusion` | one of the seven classes listed above |
| `note` | why the paper was excluded |
| `decided_from_abstract_alone` | yes, no, or not recorded |
| `discussed_in_review` | `yes` for three papers that the review discusses although they show an indirect link |
| `retraction_or_correction` | retracted, corrected or none, from the PubMed record |
| `found_by`, `pmid`, `doi`, `title` | as in the included table |

## Columns of `p53_lncRNA_screen_summary.tsv`

One row per named lncRNA, computed from the included table.

| Column | Meaning |
|---|---|
| `lncRNA` | name used in this repository |
| `name_in_review` | name used in `p53_lncRNA_35.tsv`, empty if the review does not discuss it |
| `records` | number of included records |
| `evidence_class` | classes of evidence across its records |
| `p53_form_reported` | `yes` if any record maps a region of p53 or compares isoforms |
| `copy_number_reported` | `yes` if any record reports an absolute copy number |
| `compartment_reported` | `yes` if any record determines the compartment |
| `lncRNA_perturbed` | `yes` if any record has a loss-of-function or gain-of-function experiment |
| `p53_control_used` | `yes` if any record uses p53-null cells, knockout or knockdown as a control |
| `read_in_full` | `yes` if at least one record was scored from the full text |
| `selected_for_review` | `yes` for the lncRNAs discussed in the review |
| `selection_step` | `initial set` or `added from the screen` |
| `selection_note` | for lncRNAs added from the screen, what they contribute to the review |

In the five `yes` or `no` columns above, `not assessable` means that no record was explicit.

## How the 35 lncRNAs of the review were selected

The screen found 89 named lncRNAs with a direct link to p53. The review discusses 35 lncRNAs, selected in two steps.

**Initial set, 20 lncRNAs.** These are the cases that the authors had chosen from the literature before the screen, to represent the modes of action and the steps of the p53 life cycle. They also served to test the search: the two queries found the primary paper for 17 of the 20, and the papers for LINC00176, LINC02593 and MALAT1 were added by hand. Nineteen have a direct link and are in the included table. The twentieth, RMRP, lowers p53 through SNRPA1 and MDM2 without binding it. The screen therefore classed it as indirect, it is in the excluded table, and the review keeps it as an example of indirect action.

**Added from the screen, 15 lncRNAs.** After scoring, lncRNAs were added when they contributed something that the initial set lacked. This was either a measurement of one of the properties that the review examines (a region or form of p53, an absolute copy number, a compartment) or a mechanism that was not yet represented, such as a further step of the life cycle, another type of feedback loop or a new partner. The reason for each lncRNA is given in `selection_note`. One of them, HOTAIR, is discussed for its complex with PURB (Xia 2025), which the screen classed as indirect and which is in the excluded table.

**What the selection covers.** The 34 selected lncRNAs of the summary table include every lncRNA of the screen for which a region of p53 was mapped or isoforms were compared (9) and every lncRNA with an absolute copy number (10), 15 lncRNAs in all. None of the 55 lncRNAs that were left out has either. The compartment did not guide the selection: it was determined for 24 of the selected and 23 of the other lncRNAs. A loss-of-function or gain-of-function experiment is recorded for all 34 selected lncRNAs and for 47 of the 55 others.

## Notes and limits

- The search finds papers whose title or abstract uses the listed phrases, so it is not exhaustive. Exclusions decided from the abstract alone could change on a full-text reading.
- TILR was scored from the abstract only, because no full text was available. The review may therefore report more for it than these tables do. LFPM was first scored from the abstract and was rescored on 16 December 2026 from the publisher's PDF. Its supplementary figures were not read, so its copy number is recorded as stated in the text of the paper.
- Figure 5 of the review uses these tables together with the full texts of the papers that the review cites. For TILR, RMRP and the complex of PURB and HOTAIR it therefore shows properties that are not scored here.
- Pvt1b is recorded under PVT1, with the name used in each paper in `name_in_paper`. PURPL is also known as LINC01021 and PANDA as PANDAR.
- Mechanisms in `p53_lncRNA_35.tsv` are those reported by the cited authors and are not an independent assessment. Two entries are indirect (RMRP, HOTAIR), one concerns a mutant form of p53 only (LFPM), and one is disputed in the literature (PURPL).
- Four excluded papers are marked as retracted in PubMed. For the included papers the screen recorded 3 errata and no retraction.

## Contact

Barbara Uszczyńska-Ratajczak, Institute of Bioorganic Chemistry, Polish Academy of Sciences, Poznan
