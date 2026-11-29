# Fairness Audit of Hematopoietic Cell Transplantation Survival Prediction

We focused on a practical question: if clinical resources are limited, would the algorithmic decision-support system prioritize patients based on different racial groups?

The score was evaluated as a ranking used to guide additional monitoring or follow-up, rather than as a clinical probability.

## Project Focus

Our audit examined three aspects of the system:

- how well it ranked patient risk across racial groups;
- how its errors differed under a shared top-20% high-risk cutoff;
- how often it identified patients who experienced an early adverse event.

## Data and Methods

We used the Kaggle Equity Post-HCT Survival Predictions dataset. It contains demographic, clinical, transplant, treatment, and HLA-related variables. The dataset was synthetically generated with SurvivalGAN. `efs` records whether an event occurred, while `efs_time` records the time to an event-free outcome or censoring in months.

For the analysis, we created HLA-matching features, constructed survival targets, and trained CatBoost and LightGBM models. Then, we combined the model outputs into a rank-based ensemble. We evaluated ranking with a stratified Concordance Index and compared subgroup TPR, FPR, and FNR under a top-20% high-risk policy. Bootstrap resampling was used to assess uncertainty in the results.

## My Role

I served as the Team Leader, Audit Analyst, and Co-author. Specifically, I 

- helped choose the direction of the audit, organized regular meetings, and kept track of our progress
- developed the audit notebook independently, carried out the main analyses, wrote parts of the final report, and prepared the presentation slides.

## Key Findings

- The final ADS achieved a stratified C-index of `0.6711`. This was above the `0.5` random-ranking benchmark, but the improvement was modest.
- At the top-20% cutoff, the `More than one race` group had a TPR of `0.2233` and an FNR of `0.7767`. This means that approximately 77.67% of observed adverse-event cases in this group were not flagged.
- Early-event capture was also lowest for this group: `0.3672`, compared with `0.5907` for White patients and `0.6304` for Asian patients.

The overall ranking score alone did not show the full picture. Once the score was used to select a fixed share of patients, the audit found a clear difference in who was missed and who was prioritized.

## Conclusion and Limitations

Based on these results, we do not recommend using the ADS for autonomous or high-stakes clinical decision-making in its current form.

The data are synthetic and may not reflect real patient populations, clinical conditions, or real-world missing-data patterns. This project was therefore an audit of the system.

Further work would require representative real-world data, improved missing-data handling, and additional testing of fairness-aware thresholds or post-processing methods.

## Project Materials

- Final audit report
- `Audit_of_an_HCT_Survival_System.ipynb`
