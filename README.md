# Memorability and Familiarity | Analysis Guide

## Where to find the results

Download DataAnalysis.zip and extract it. The archive contains all three HTML reports, the PDF figures, the CSV data files, and the R Markdown analysis scripts listed below. Open the HTML report you want to read in a web browser. You do not need R to view the results.

| Results | Open this report | Analyses included |
|---|---|---|
| Experiment 1 | [E1_ROC_Analysis_MC.html](./E1_ROC_Analysis_MC.html) | Effects of face memorability and perceptual familiarity on recognition. |
| Experiment 2 | [E2_ROC_Analysis_MC.html](./E2_ROC_Analysis_MC.html) | Effects of face memorability and perceptual and conceptual familiarity on recognition. |
| Experiments 1 and 2 combined | [E1E2_Pooled_Analysis.html](./E1E2_Pooled_Analysis.html) | Mixed ANOVAs comparing the unfamiliar and perceptually familiar conditions shared by both experiments, plus an internal meta-analysis of the memorability × familiarity interaction. |

In either individual experiment report, go to **Descriptive statistics** for condition means, **Inferential analyses** for statistical tests, or **Figures** for plots. Both reports cover hit rates, false-alarm rates, response bias, discriminability, and z-ROC slopes.

### Experiment 1 | E1_ROC_Analysis_MC.html

The report describes how we excluded participants based on attention checks,and how ROC curves were fitted for each participant and condition. It summarizes five measures including hit rate, false-alarm rate, response bias (`c_a`), discriminability (`Az`), and z-ROC slope.

For each measure, a **2 × 2 repeated-measures ANOVA** tests memorability (high vs. low), perceptual familiarity (unfamiliar vs. familiar), and their interaction. Follow-up tests compare familiarity at each memorability level and memorability at each familiarity level. The report includes Bonferroni-adjusted comparisons and Bayes factors.

### Experiment 2 | E2_ROC_Analysis_MC.html

This report adds a third condition in which participants learned names for familiar faces. It also describes how participants were excluded based on attention-check performance and how ROC curves were fitted for each participant and condition. It summarizes five measures,  including hit rate, false-alarm rate, response bias (`c_a`), discriminability (`Az`), and z-ROC slope.

For the same five measures, **2 × 3 repeated-measures ANOVAs** test memorability (high vs. low), familiarity (unfamiliar, familiar, or familiar with a name), and their interaction. The report also includes follow-up paired-samples t-tests with Bonferroni corrections and Bayes factors. Exploratory Pearson correlations examine whether participants who remembered more names showed a greater improvement in face recognition when faces were paired with names.

### Combined analysis | E1E2_Pooled_Analysis.html

This report uses the two familiarity conditions shared by both experiments (unfamiliar and familiar without names). It excludes the familiar-with-name condition unique to Experiment 2.

- **Descriptives by experiment** summarizes the measures separately for each experiment.
- **Mixed ANOVAs** use a 2 × 2 × 2 design with memorability and familiarity as within-participant factors and experiment as a between-participant factor. The three-way interaction tests whether the memorability × familiarity interaction differs between experiments.
- **Internal meta-analysis** combines the interaction estimates from the two experiments. The figure displays each experiment’s estimate alongside the pooled fixed-effect estimate.

## Figures

| Figure | Experiment 1 | Experiment 2 |
|---|---|---|
| Hit rate and false-alarm rate | [E1_Figure_rates.pdf](./E1_Figure_rates.pdf) | [E2_Figure_rates.pdf](./E2_Figure_rates.pdf) |
| Response bias | [E1_Figure_bias.pdf](./E1_Figure_bias.pdf) | [E2_Figure_bias.pdf](./E2_Figure_bias.pdf) |
| Receiver operating characteristic (ROC) curves and discriminability | [E1_Figure_ROC.pdf](./E1_Figure_ROC.pdf) | [E2_Figure_ROC.pdf](./E2_Figure_ROC.pdf) |

[E1E2_Figure_interactions.pdf](./E1E2_Figure_interactions.pdf) shows the interaction estimates for each experiment and the pooled estimate.

## Data and analysis code

| Files | Contents |
|---|---|
| `participants_data_E1.csv`, `participants_data_E2.csv` | Trial-level data for each experiment. |
| `E1_participant_measures.csv`, `E2_participant_measures.csv` | Measures calculated for each participant and condition, used in the pooled analysis. |
| `E1_ROC_Analysis_MC.Rmd`, `E2_ROC_Analysis_MC.Rmd` | R Markdown source code for the individual experiment reports. |
| `E1E2_Pooled_Analysis.Rmd` | R Markdown source code for the pooled report. |

## Experiment code and stimuli

**Memorability Exp1** contains the jsPsych code used to run Experiment 1.
**Memorability Exp2**  contains the jsPsych code used to run Experiment 2.
To run both experiments, extract the ZIP file and double-click index.html to open it in a web browser.

### Face selection

The face came from the **10k US Adult Faces Database** (Bainbridge et al., 2013). We calculated a memorability score for each face using the hit and false-alarm rates provided in the database. We classified faces in the top 25% of scores as high in memorability and those in the bottom 25% as low in memorability. This yielded 553 high-memorability faces and 555 low-memorability faces. The faces used in both Experiment can be found in the assets folder within the dist folder.

We randomly selected faces from these two pools for each experiment.

| Experiment | High memorability | Low memorability | Total faces |
|---|---:|---:|---:|
| Experiment 1 | 100 | 100 | 200 |
| Experiment 2 | 90 | 90 | 180 |

### Names used in Experiment 2

We used the same pool of 100 names (50 male and 50 female) as Akan and Benjamin (2023). The names came from the U.S. Social Security Administration’s database of popular baby names from the 2000s. For each participant, we randomly selected 30 male and 30 female names to pair with faces during familiarization. The names used in Experiment 2 can be found in the assets folder within the dist folder.
