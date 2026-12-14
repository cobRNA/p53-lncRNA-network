# The lncRNA logic of the expanding p53 network

Data accompanying the review by Liu, Sukhenko, Yaghmouri, Mehdi, Swiatkowska, Dutkiewicz, Koralewska and Uszczyńska-Ratajczak.

<p align="center">
  <img src="github_1.png" width="600" alt="The canonical p53 network">
</p>

<p align="center">
  <em>Figure 1. The canonical p53 network.</em>
</p>
## Contents

[`p53_lncRNA_35.tsv`](p53_lncRNA_35.tsv) lists the 35 long noncoding RNAs discussed in the review. They were selected from 89 lncRNAs with a direct experimental link to p53, identified in a screen of 384 publications.

| Column | Meaning |
|---|---|
| `lncRNA` | name of the transcript, with a common alias where one exists |
| `link_to_p53` | direction of the regulation (acts on p53, induced or repressed by p53, feedback) |
| `reported_mechanism` | mechanism as reported in the cited study |
| `step_of_p53_life_cycle` | step on which the transcript acts, as placed in Figure 4 of the review |
| `references` | supporting publications, separated by ` \| ` |

Rows are grouped by the direction of the regulation and ordered within each group along the life cycle of p53.

## Notes

Mechanisms are those reported by the cited authors and are not an independent assessment. Two entries are indirect (RMRP, HOTAIR), one concerns a mutant form of p53 only (LFPM), and one is disputed in the literature (PURPL).

## Contact

Barbara Uszczyńska-Ratajczak, Institute of Bioorganic Chemistry, Polish Academy of Sciences, Poznan
