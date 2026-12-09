# Vehicle Recall Prediction Using Consumer Complaints and Text Analytics

A retrospective early-warning and decision-support system that investigates whether consumer complaint narratives and historical complaint activity can identify emerging vehicle defects before official recalls. Developed for INSY 669/670 (Text Analytics).

## Research objective

**Main research question:** Can text analytics identify emerging patterns of vehicle defects in consumer complaints before official recalls are announced?

The approved hypothesis is that recurring defect-related patterns can be detected before official recalls, providing early indications of potential vehicle safety issues. The operational evaluation uses recall report receipt dates as a proxy for public announcement dates. The project compares traditional and contextual text representations, component classification, similarity, topic discovery, and importance- and severity-weighted complaint signals. It generates threshold-based alerts and evaluates detection rate, lead time, and unmatched alerts. A separate supervised model estimates next-30-day recall risk.

The intended user is a manufacturer or quality investigator who wants to prioritize investigation of a vehicle-component combination already receiving complaints, coordinate with suppliers, and plan replacement parts and service capacity. This is a research prototype, not a vehicle safety assessment or autonomous recall decision system.

## Research questions and findings

The following secondary questions organize the experiments around the approved research objective. The 30-day probability model is an extension of the original threshold-based early-warning proposal, not a replacement for it.

| ID | Research question | Notebooks |
| --- | --- | --- |
| RQ1 | How do complaint frequency, reported severity and temporal patterns change before recalls? | 02–04 |
| RQ2 | How do preprocessing choices affect defect-related text representations and classification? | 05, 07 |
| RQ3 | Which terms and word associations characterize defects, and how do they differ between pre-recall and comparison periods? | 06 |
| RQ4 | Which document representations and classifiers best identify affected vehicle components? | 07–08, 07b–08b |
| RQ5 | Can similarity, clustering and topic modeling discover recurring defect patterns beyond broad component categories? | 09 |
| RQ6 | Can NLP distinguish individual issues and estimate component-specific importance, sentiment and severity? | 10–11b |
| RQ7 | Do importance-, sentiment- and severity-weighted signals improve early detection compared with raw complaint frequencies? | 12–13, 13b, 15b |
| RQ8 | What proportion of recalls can be flagged in advance, with what lead time and unmatched-alert burden? | 13, 13b, 15b |
| RQ9 | Can historical complaint patterns estimate the probability of a vehicle-component recall within 30 days? | 14–15, 14b–15b |
| RQ10 | How does performance change when monitoring components with prior or recent complaints? | 14–15, 14b–15b |
| RQ11 | Do model rankings and the incremental value of NLP change across evaluation metrics? | 16 |

### Findings by research question

| ID | Empirical finding |
| --- | --- |
| RQ1 | Matched pre-recall windows show higher mean complaint counts, with a median difference of zero. Steering and braking show sharp final-month increases in the exploratory component plots. Reported outcome proportions do not consistently increase; aggregate seasonality is not evidence of component-specific seasonality. |
| RQ2 | Negation removal can reverse the meaning of malfunction reports. In the unigram TF-IDF validation comparison, stemming achieved micro F1 of 67.50%, while boilerplate removal achieved macro average precision of 59.66%. Differences were modest. |
| RQ3 | The initial association network was dominated by reporting boilerplate. The revised analysis produced 39 association rules and 540 component-network edges, and retrieved 142,885 unique complaints for temporal text analysis. Steering → power had lift of approximately 4.17. Pre-recall differences are exploratory and may be driven by large campaigns. |
| RQ4 | The original benchmark selected TF-IDF with a multilabel linear SVM (C=0.1). The revised temporal CV benchmark (13 representations, 59 representation–classifier combinations) selected the same configuration: test micro F1 72.72%, macro F1 56.17%, macro AP 63.73%. Frozen contextual encoders did not consistently outperform lexical representations. |
| RQ5 | LSA with cosine similarity achieved Precision@5 of 59% using shared component labels as a relevance proxy. NMF produced higher topic coherence than LDA (NPMI 0.3837 vs. 0.1062). Sentence-BERT was selected for all eight component-specific clustering models. Cluster overlap and lack of verified same-defect labels limit interpretation. |
| RQ6 | The original extraction union was overly permissive: a mileage-only statement was assigned to four component families. The revised hierarchy improved micro precision from 15.25% to 70.11% but reduced recall from 62.53% to 28.29% against weak component labels. Severity was unspecified for 89.5% of pilot issue statements; zero-shot contextual severity did not resolve the coverage problem. Issue-level manual validation remains pending. |
| RQ7 | Full-corpus inference expanded recorded complaint-component links from 1,400,031 to 1,901,778 combined candidate links (+35.84%). Weighted signals did not consistently outperform raw counts. The union alert policy produced fewer unmatched alerts but also fewer detections; different thresholds prevent attributing the difference to NLP alone. |
| RQ8 | The raw-count policy detected 928 of 1,903 events and 325 of 450 campaigns with prior complaint history and complete alert opportunity. Detected events had mean lead time of 91.7 days. Overall event detection was 11.05%; complete-alert precision was 2.33%, indicating substantial triage workload. |
| RQ9 | In the revised common-cohort ablation, NLP improved test AP for four of five classifiers, generally modestly. Structured-only XGBoost had the highest observed test AP (0.015166); combined logistic regression was the validation winner (test AP 0.014893). |
| RQ10 | In the revised cohort, observed 30-day recall prevalence increased from 0.0817% overall to 1.5494% for observations with at least ten recorded complaints in the preceding 90 days (~19×). Higher complaint activity is informative, but prediction remains difficult. |
| RQ11 | Combined logistic regression leads on F1, F2, F0.5 and MCC; structured-only XGBoost leads on AP and ROC-AUC. TF-IDF + SVM leads on six of seven component classification metrics. |

### Hypotheses and interpretation

| Hypothesis | Evidence |
| --- | --- |
| H1: Complaint frequency rises before recalls. | Supported on average in the matched exploratory analysis, not uniformly across events. |
| H2: Reported severity increases before recalls. | Inconclusive: absolute outcome counts increase, but outcome proportions do not consistently increase. |
| H3: Contextual embeddings outperform traditional text representations. | Not consistently supported; performance depends on the task. |
| H4: NLP can identify overlooked component associations. | Additional candidates were identified, but their correctness requires independent validation. |
| H5: Importance and severity weighting improve early detection. | Not consistently supported at the evaluated thresholds. |
| H6: Complaint monitoring provides advance warning of recalls. | Supported for a subset of events, subject to low alert precision and incomplete coverage. |
| H7: NLP-enriched models outperform raw-feature recall prediction. | Partially supported: four of five classifiers improved in test AP, but the gains were generally small and equal-budget results were mixed. |
| H8: Recent complaint activity is associated with higher recall likelihood. | Supported descriptively in the held-out monitored population; no causal claim. |

The main hypothesis is partially supported: complaint patterns can flag a subset of subsequent recalls in advance, but exact defect correspondence and the incremental predictive benefit of NLP are not established.

## Data

Source: [NHTSA Datasets and APIs](https://www.nhtsa.gov/nhtsa-datasets-and-apis). All vehicle makes, models and model years are eligible; records are filtered to vehicle product types.

| Dataset | Observation period | Extracted records |
| --- | --- | ---: |
| Consumer complaints | 2009-01-01 to 2026-10-31 | 1,533,974 |
| Recall records | 2010-01-01 to 2026-10-31 | 221,313 |

The cleaned data contain 1,111,077 unique complaints and 13,747 unique recall campaigns. NB12 processes 1,106,608 eligible complaints. Multiple component associations are preserved without counting the same complaint repeatedly within a component family. The additional year of complaints provides historical context for recalls starting in 2010.

## Methodology and notebook order

| Notebook | Purpose |
| --- | --- |
| 01 | Import official tab-separated data, validate schemas, export filtered CSVs |
| 02 | Explore missingness, complaint structure, severity and vehicle/component coverage |
| 03 | Clean records, standardize vehicle identifiers and harmonize component families |
| 04 | Compare temporal trends, pre-recall windows, matched controls and seasonality |
| 05 | Compare tokenization, stemming, lemmatization, negation, POS tagging and sentence segmentation |
| 06 | Word/document frequencies, n-grams, Apriori, lift, MDS, word networks and temporal associations |
| 07 | Binary/count/relative BoW, TF-IDF, LSA, component dictionaries, Word2Vec, Doc2Vec, BERT and Sentence-BERT |
| 08 | Multilabel component classification, model comparison and threshold tuning |
| 09 | Cosine/Euclidean/Jaccard similarity, LDA, NMF, clustering and BERTopic |
| 10 | Individual issue extraction, component importance and revised evidence filtering |
| 11 | Aspect sentiment, functional/safety cues, reported outcomes and attribution |
| 11b | Optional contextual severity experiment using zero-shot NLI |
| 12 | Full-corpus lexical/SVM inference and weighted complaint time series |
| 13 | Threshold-based early warning: fixed, growth, moving-average, Z-score, EWMA and CUSUM |
| 14 | Supervised 30-day recall prediction, calibration and threshold selection |
| 15 | Original held-out detection, lead time, unmatched alerts, probability metrics and equal-budget comparisons |
| 07b | Interpret lexical versus contextual representations using saved NB07 results |
| 08b | Temporal cross-validation and hyperparameter tuning for component classification |
| 13b | Early-warning validation comparison under common alert caps |
| 14b | Temporal CV and structured/text/combined recall prediction ablation |
| 15b | Final revised held-out evaluation, paired feature comparisons and equal monthly review budgets |
| 16 | Multi-metric sensitivity analysis using saved evaluation results; no retraining |

NB10 and NB11 are pilot experiments; NB12 scales selected computationally efficient methods rather than every experimental encoder. Recall descriptions are not used to generate future-looking alert features. Alert matching uses the vehicle make, model, model year and standardized component family. Complaint availability dates are used for temporal features. NLP representation training uses historical complaints through 2020; later splits support model selection. Alert thresholds use 2023–2024 validation data. NB14 uses 2023 for training, January–June 2024 for calibration and July–December 2024 for selection. The final test period is January 2025–October 2026.

## Results

### Threshold-based early warning (180-day matching window)

The held-out test period contains 10,871 recall events and 1,593 campaigns. In the full-opportunity cohort, 1,903 events across 450 campaigns had prior component complaint history. A campaign is counted as detected if at least one associated event is flagged in advance.

| Signal | Event detection, all test events | Event detection, prior history + full opportunity | Campaign detection, prior history + full opportunity | Mean lead time (full opportunity) | Alert precision (complete alerts) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Recorded complaint count | 11.05% | 48.77% | 72.22% | 91.7 days | 2.33% |
| NLP-predicted component count | 9.15% | 43.14% | 66.44% | 87.5 days | 2.23% |
| Structured severity | 5.93% | 26.96% | 49.11% | 84.2 days | 2.96% |
| Recorded + NLP union | 4.80% | 21.65% | 40.00% | 81.9 days | 3.93% |
| Combined importance/severity weight | 4.75% | 21.12% | 39.78% | 90.8 days | 2.78% |

The recorded-count baseline detected 928 of 1,903 events and 325 of 450 campaigns in the conditional full-opportunity cohort. Across all test campaigns, it detected 424 of 1,593 (26.62%). It produced 54,765 unmatched complete alerts, compared with 12,124 for the union signal. Thresholds differ, so this reduction cannot be attributed to NLP alone. Lead time is conditional on successful detection.

### Component classification and representation comparison (NB07b–08b)

The revised benchmark evaluates 59 compatible representation–classifier combinations across 13 representations using three expanding temporal validation folds (2021 H1, 2021 H2 and 2022 H1). Hyperparameters are selected using historical validation data; separate portions of 2022 H2 are used for threshold selection and ranking. Six selected or prespecified matched models are evaluated on 13,226 labeled test complaints.

| Representation | Classifier | Macro AP | Macro F1 | Micro F1 |
| --- | --- | ---: | ---: | ---: |
| TF-IDF (unigrams + bigrams) | Linear SVM (C=0.1) | **0.637259** | **0.561714** | **0.727242** |
| Count vectors | Logistic regression | 0.578718 | 0.546428 | 0.708226 |
| Sentence-BERT | MLP | 0.600120 | 0.529529 | 0.705606 |
| Sentence-BERT | Linear SVM | 0.589644 | 0.529110 | 0.702423 |
| BERT mean pooling | Linear SVM | 0.519402 | 0.473907 | 0.636042 |
| BERT CLS | Linear SVM | 0.375698 | 0.357816 | 0.498111 |

The original NB07 validation benchmark also favored TF-IDF in macro AP (0.5993 versus 0.5750 for Sentence-BERT, 0.4362 for BERT mean and 0.3007 for BERT CLS). Sentence-BERT nevertheless achieved higher fixed-threshold macro F1 in that benchmark (0.5179 versus 0.4962). A plausible explanation is that complaint narratives share relatively homogeneous contexts and recurring technical vocabulary, making lexical features highly discriminative. This is not an established causal explanation. The contextual encoders were frozen, not task-fine-tuned; some MLP fits generated convergence warnings. Sentence-BERT remains useful for component-specific clustering.

### Next-30-day recall prediction: revised feature ablation (NB14b–15b)

The revised experiment compares five classifiers on three feature sets, using the same recorded-component monitoring population and prediction cutoffs. Unlike the original NB14, the structured baseline is reconstructed directly from cleaned complaint tables rather than using union-based severity features influenced by NLP.

- **Structured only (`raw`):** complaint counts and growth, recorded outcomes (e.g., crashes, fires and injuries), vehicle age, component identity, calendar features and prior recall history.
- **Text only (`text`):** NLP-predicted component counts, extracted spans, importance, safety cues, negative sentiment and text-derived severity.
- **Combined (`enriched`):** structured and text-derived features together.

Each of the 15 configurations is tuned using three expanding temporal CV folds in 2023. A 30-day purge excludes training targets overlapping validation. Hyperparameters are selected by inverse-sampling-weighted average precision (AP). Early 2024 is reserved for calibration and late 2024 for threshold selection and ranking; January 2025–October 2026 is the historical test period. The common test cohort contains 2,833,248 observations and 2,315 positives (0.0817% prevalence). AP is the primary ranking metric because of severe class imbalance.

| Classifier | Validation AP: structured | Validation AP: text | Validation AP: combined |
| --- | ---: | ---: | ---: |
| Logistic regression | 0.013967 | 0.005173 | **0.014015** |
| Random forest | 0.013379 | 0.005074 | 0.013358 |
| XGBoost | 0.011637 | 0.006033 | 0.012568 |
| Linear SVM | 0.011368 | 0.006597 | 0.011491 |
| Histogram gradient boosting | 0.008574 | 0.006447 | 0.009141 |

| Classifier | Test AP: structured | Test AP: text | Test AP: combined | Combined − structured AP |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 0.014664 | 0.004325 | 0.014893 | +0.000229 |
| Random forest | 0.013586 | 0.004795 | 0.013658 | +0.000072 |
| XGBoost | **0.015166** | 0.005081 | 0.014435 | −0.000731 |
| Linear SVM | 0.013477 | 0.004710 | 0.013717 | +0.000240 |
| Histogram gradient boosting | 0.012137 | 0.005034 | 0.013606 | +0.001469 |

Combined logistic regression is the validation-selected winner. Its test AP is about 18 times the test prevalence baseline, but its absolute AP remains low; at its frozen threshold, precision is 3.42% and recall is 11.32%. Structured-only XGBoost has the highest observed test AP, a retrospective comparison rather than a new model-selection decision. Adding text improves four of five classifiers, with the largest relative increase for histogram gradient boosting (about 12.1%). These improvements are descriptive; statistical significance has not been established. Text-only models consistently underperform structured-only models.

The original NB14/15 experiment remains available as a historical benchmark (3,296,672 test observations; raw/enriched logistic AP 0.01437/0.01435). Its monitoring population and feature construction differ, so scores should not be interpreted as directly comparable improvements from the revised experiment.

### Investigation workload and early-warning comparisons

NB13b compares threshold-based signals on validation data under common maximum alert caps. Actual alert counts can differ within each cap; this is not an equal-workload held-out replay. At the lowest cap (27,615 alerts), SVM-predicted counts detected 5.23% of eligible events versus 2.62% for raw counts. At higher caps, raw counts and structured severity were competitive or stronger. The original 180-day test findings above remain unchanged.

NB15b separately evaluates the 30-day models at equal monthly review budgets. For logistic regression, across 22 test cutoffs:

| Reviews per month | Structured-only true positives | Combined true positives |
| ---: | ---: | ---: |
| 25 | 20 | 16 |
| 100 | 92 | 98 |
| 500 | 337 | 342 |

These are correctly flagged prediction observations, not unique recall campaigns. NLP's incremental value depends on the classifier and investigation capacity. For the validation-selected combined logistic model, the frozen threshold detected 248 of 10,871 test events (2.28%), including 108 of 1,593 campaigns, with mean lead time of 16.5 days among detected events. Among the 2,274 events with monitored positive opportunity, it detected 10.91%.

### Metric sensitivity analysis (NB16)

Model rankings depend on the evaluation objective. NB16 compares the 15 recall prediction configurations on the common historical test cohort (`all_monitored`), and separately exports rankings for the recent recorded-complaint cohort (`recorded_last3_ge1`). It reuses the NB08b and NB15b evaluation CSVs and derives additional metrics from the existing confusion counts; no models are retrained and no thresholds are retuned.

| Metric | Highest-performing configuration (lowest for Brier score) | Test score |
| --- | --- | ---: |
| Average precision | Structured-only XGBoost | 0.015166 |
| ROC-AUC | Structured-only XGBoost | 0.934875 |
| Precision | Combined linear SVM | 0.035047 |
| Recall | Combined XGBoost | 0.130886 |
| F1 | Combined logistic regression | 0.052500 |
| F2 | Combined logistic regression | 0.077396 |
| F0.5 | Combined logistic regression | 0.039722 |
| Matthews correlation coefficient (MCC) | Combined logistic regression | 0.060813 |
| Balanced accuracy | Combined XGBoost | 0.563554 |
| Brier score | Structured-only random forest | 0.000810 |
| Brier skill score | Structured-only random forest | 0.007324 |
| Accuracy | Text-only linear SVM | 0.998959 |

Average precision remains the primary hyperparameter selection metric for recall prediction because the positive class is rare. F1 balances precision and recall at a fixed threshold; F2 emphasizes recall, while F0.5 emphasizes precision. MCC and balanced accuracy incorporate both classes. ROC-AUC measures ranking discrimination; Brier score evaluates probability error, and Brier skill compares it against a constant probability equal to observed cohort prevalence (a retrospective reference, not a deployable forecast). The very small Brier skill scores indicate limited improvement over that reference.

Accuracy is misleading: text-only linear SVM achieves 99.8959% accuracy but only 0.9071% recall and 1.4047% F1. It misses over 99% of positive observations. An always-negative classifier would achieve approximately 99.9183% accuracy at the observed 0.0817% prevalence.

Adding NLP to matched structured-only classifiers improves AP for four of five classifiers; F1, F2, F0.5, precision, recall, ROC-AUC, MCC, balanced accuracy, Brier score and Brier skill improve for three of five. Accuracy improves for two of five. These descriptive comparisons reinforce the modest, model-dependent contribution of text analytics. They are not significance tests.

For component classification, TF-IDF bigrams + linear SVM leads on six of seven metrics among the evaluated test configurations: macro AP (0.637259), macro F1 (0.561714), micro F1 (0.727242), micro recall (0.736728), Hamming loss (0.034931; lower is better) and micro F2 (0.732904). Sentence-BERT + linear SVM leads on micro precision (0.728999). The contextual representation findings therefore remain robust across several metrics, rather than every metric.

These rankings are retrospective comparisons at the original validation-selected operating thresholds. They do not imply that each model was optimized separately for every metric, nor should test-set winners be used to reselect a deployment model without independent validation. For investigation prioritization, AP, recall at a fixed review budget, and lead time should be considered alongside F1/F2 and probability calibration.

### Complaint-driven operational scenario

| Recorded complaint history | Revised test observations | Observed next-30-day recall rate |
| --- | ---: | ---: |
| All monitored | 2,833,248 | 0.0817% |
| At least one in 30 days | 108,148 | 0.5816% |
| At least one in 90 days | 236,670 | 0.4707% |
| At least five in 90 days | 19,890 | 1.1111% |
| At least ten in 90 days | 7,035 | 1.5494% |

These nested cohorts show that recent complaint activity is informative. They do not establish causality or calibrated vehicle-specific safety probabilities.

## Managerial implications

The prototype is best suited to prioritizing human quality investigations rather than issuing recall decisions. Manufacturers could monitor vehicle-component complaint histories, use NLP to organize recurring symptoms, rank emerging issues and investigate alerts alongside engineering and warranty evidence. Earlier investigation may support supplier coordination, replacement-part procurement and service capacity planning. The study does not quantify cost savings or demonstrate that the alerts would have prevented incidents. The campaign detection rate conditional on prior complaints is not the probability that an arbitrary complaint will lead to a recall.

## Repository layout

```text
vehicle-recall-prediction/
├── data/
│   ├── raw/                 # Local original NHTSA files (ignored)
│   ├── interim/             # Filtered CSVs (ignored)
│   └── processed/           # Cleaned data, embeddings, models, checkpoints (ignored)
├── docs/                    # Data dictionaries and project documentation
├── notebooks/               # Original notebooks plus CV extensions
├── outputs/                 # Figures, summaries and experiment results
├── README.md
├── requirements.txt
└── .gitignore
```

## Reproduce the project

### 1. Environment

Python 3.11 is recommended. In PowerShell, from the repository root:

```powershell
conda create -n recall-prediction python=3.11 -y
conda activate recall-prediction
python -m pip install -r requirements.txt
python -m ipykernel install --user --name recall-prediction --display-name "Python (Recall Prediction)"
```

The consolidated `requirements.txt` should include XGBoost in addition to the original dependencies. The requirements list direct notebook dependencies rather than an exact environment lock. If using the original working environment, preserve it; for exact reproducibility, export its package versions separately with `python -m pip freeze > requirements-lock.txt`.

For an NVIDIA GPU, use the appropriate CUDA-enabled PyTorch wheel from the [PyTorch installation guide](https://pytorch.org/get-started/locally/). The project was run on Windows with an RTX 3060 Laptop GPU (6 GB VRAM) and a CUDA 12.8 PyTorch build. For that configuration, after installing requirements, if PyTorch is CPU-only:

```powershell
python -m pip uninstall torch -y
python -m pip install torch --index-url https://download.pytorch.org/whl/cu128
python -m pip check
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

CPU-only execution is possible but transformer inference can be much slower. The notebooks download NLTK resources and pretrained Hugging Face models as needed; internet access is required on the first run. NB09's optional BERTopic and NB11b's contextual NLI experiment are included in the dependency list.

### 2. Download source data

Place either the original ZIP files or their extracted TXT files in `data/raw/`:

- [FLAT_CMPL.zip](https://static.nhtsa.gov/odi/ffdd/cmpl/FLAT_CMPL.zip)
- [FLAT_RCL_POST_2010.zip](https://static.nhtsa.gov/odi/ffdd/rcl/FLAT_RCL_POST_2010.zip)

Save the official [CMPL.txt](https://static.nhtsa.gov/odi/ffdd/cmpl/CMPL.txt) and [RCL.txt](https://static.nhtsa.gov/odi/ffdd/rcl/RCL.txt) data dictionaries in `docs/` (not in `data/raw/`). Source files are periodically updated; NB01 records source hashes and extraction metadata. A later snapshot may not reproduce the exact reported counts.

### 3. Execute notebooks

Open the repository in VS Code or Jupyter and select the `recall-prediction` kernel. Run the notebooks in numerical order, using the final corrected versions of NB01, NB06 and NB10. NB06 writes to `outputs/word_associations/`. NB11b is an optional experiment and does not feed the full-corpus inference. The executed extension uses `MoritzLaurer/deberta-v3-xsmall-zeroshot-v1.1-all-33` with exact entailment-label matching. To reproduce the original NB10 comparison, preserve the v1 outputs before running the revised notebook; the revision archives existing results rather than rerunning the original experiment. NB12 supports checkpoints; preserve its local artifacts if resuming. Shut down unused notebook kernels to release RAM. Do not regenerate cached embeddings or other intermediate results unless necessary. NB15 requires the local `outputs/recall_prediction/frozen_test_predictions.csv` produced by NB14.

Large generated files are excluded from Git but are needed locally for downstream notebooks. Figures and small summary tables can be committed. If another generated CSV exceeds GitHub's size limit, add its specific path to `.gitignore` before committing.

### 4. Run the revised experiments

After the original pipeline is available, run these notebooks in order (one kernel at a time):

| Notebook | Required inputs | Output directory |
| --- | --- | --- |
| `07b_representation_findings.ipynb` | Saved NB07 benchmark | `outputs/representation_findings/` |
| `08b_component_classification_cv.ipynb` | Cached NB07 embeddings, labels and manifest | `outputs/component_classification_cv/` |
| `13b_validation_alert_budget.ipynb` | Saved NB13 validation grid | `outputs/early_warning_budget/` |
| `14b_recall_prediction_cv.ipynb` | Cleaned complaints, complaint families, NB12 monthly features and NB13 event registry | `outputs/recall_prediction_cv/` |
| `15b_final_evaluation_cv.ipynb` | NB14b frozen predictions and original early-warning results | `outputs/final_evaluation_cv/` |
| `16_metric_sensitivity_analysis.ipynb` | `outputs/final_evaluation_cv/nb14_test_probability_metrics.csv` and `outputs/component_classification_cv/test_results.csv` | `outputs/metric_sensitivity/` |

NB08b and NB14b can run independently. NB15b requires NB14b. Preserve the original NB08 models and NB12 outputs; the revised classifier selected the same TF-IDF/SVM configuration but may differ in fitted weights and thresholds. The recall ablation deliberately uses the original frozen NLP signals, not an end-to-end retuned pipeline. If the required local artifacts exist, no original notebooks or embeddings need to be regenerated. XGBoost is enabled by default; `RUN_XGB` can be disabled if the dependency is unavailable, but this omits its experiments. All six extension notebooks were executed on the project data with saved results. NB16 requires only the two small evaluation CSVs listed above; it does not require the large prediction file, new dependencies or model training.

## Limitations

- Recall report receipt date (`RCDATE`) is used as a proxy for announcement date.
- Matching is at component-family level, not verified identical malfunction or exact physical part level.
- Many recalls lack observed prior complaint history; conditional results must not be generalized to all recalls.
- Complaint reporting is selective and vehicle exposure is unknown, so complaint frequencies are not actual defect incidence rates.
- Historical snapshots, monthly alert timing, incomplete labels and limited manual validation constrain interpretation.
- Unmatched alerts are not proof of nonexistent defects; they indicate no observed matching recall within the evaluation horizon. Incomplete follow-up is treated separately.
- The chronological test period was already evaluated in the original study; it is a reused historical holdout, not a newly collected independent test set.
- The revised ablation isolates incremental NLP value within the recorded-component population; it does not quantify the effect of NLP-only coverage expansion. Frozen representations and weak labels limit the component CV interpretation.
- Multi-metric rankings use existing validation-selected thresholds, not metric-specific hyperparameter or threshold tuning. Differences are descriptive; statistical significance was not established.
- No demonstrated live deployment, causal inference or validated vehicle-specific safety probabilities.

## Output locations

| Results | Location |
| --- | --- |
| Representation comparison | `outputs/representation_findings/contextual_vs_lexical.csv` |
| Component CV and tuning | `outputs/component_classification_cv/` (`best_hyperparameters.csv`, `cv_component_classification_results.csv`, `test_results.csv`) |
| Early-warning validation caps | `outputs/early_warning_budget/validation_equal_alert_cap.csv` |
| Recall prediction tuning | `outputs/recall_prediction_cv/` (`best_hyperparameters.csv`, `cv_recall_prediction_results.csv`, `validation_model_comparison.csv`) |
| Final ablation and review budgets | `outputs/final_evaluation_cv/` (`feature_ablation_results.csv`, `feature_ablation_deltas.csv`, `equal_budget_ablation_deltas.csv`, `nb14_test_event_detection.csv`) |
| Multi-metric sensitivity | `outputs/metric_sensitivity/` (`recall_metrics.csv`, `recall_metric_rankings.csv`, `recall_metric_winners.csv`, `nlp_metric_deltas.csv`, `nlp_metric_summary.csv`, `component_metrics.csv`, `component_metric_rankings.csv`, `recall_rank_heatmap.png`) |
| Original results | `outputs/final_evaluation/` and corresponding original notebook directories |

Keep large generated prediction files, embeddings and model artifacts locally; they are necessary for downstream execution but should not be committed if they exceed GitHub's file-size limit. Small CSV summaries, plots and executed notebooks can be committed.
