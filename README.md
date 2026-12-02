# Vehicle Recall Prediction Using Consumer Complaints and Text Analytics

A retrospective early-warning and decision-support system that investigates whether consumer complaint narratives and historical complaint activity can identify emerging vehicle defects before official recalls. Developed for INSY 669/670 (Text Analytics).

## Research objective

Can text analytics identify recurring vehicle defect patterns before recalls are reported? The project compares traditional and contextual text representations, component classification, similarity, topic discovery, and importance- and severity-weighted complaint signals. It generates threshold-based alerts and evaluates detection rate, lead time, and unmatched alerts. A separate supervised model estimates next-30-day recall risk.

The intended user is a manufacturer or quality investigator who wants to prioritize investigation of a vehicle-component combination already receiving complaints, coordinate with suppliers, and plan replacement parts and service capacity. This is a research prototype, not a vehicle safety assessment or autonomous recall decision system.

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
| 15 | Held-out detection, lead time, unmatched alerts, probability metrics and equal-budget comparisons |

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

### Next-30-day probability prediction

| Test metric | Raw-feature logistic regression | NLP-enriched logistic regression |
| --- | ---: | ---: |
| ROC-AUC | 0.9271 | 0.9282 |
| Average precision | 0.01437 | 0.01435 |
| Precision at frozen threshold | 3.50% | 3.81% |
| Recall at frozen threshold | 8.67% | 3.86% |
| Brier score | 0.0007653 | 0.0007795 |

The test set contains 3,296,672 monitored prediction observations, with an event prevalence of 0.0763%. Among observations with at least ten recorded complaints in the preceding three months, observed next-30-day recall prevalence was 1.55%. The probabilities are not sufficiently validated for live operational use; both models have worse overall Brier scores than the retrospective constant-prevalence benchmark.

### Key findings

- Complaint frequency is a strong baseline, especially when prior complaint evidence is available.
- TF-IDF plus linear SVM performed well in component classification (held-out micro F1 72.35%). Contextual representations were useful for semantic retrieval and topic discovery but did not consistently outperform simpler features.
- NLP expands component coverage and helps characterize reported issues; it did not consistently improve final recall prediction at equal alert budgets.
- Severity and importance are experimental proxies. Many consequences cannot be reliably assigned to individual components.
- Approximately three months of lead time for successfully detected events may support earlier investigation and planning, but low precision requires human triage.

## Repository layout

```text
vehicle-recall-prediction/
├── data/
│   ├── raw/                 # Local original NHTSA files (ignored)
│   ├── interim/             # Filtered CSVs (ignored)
│   └── processed/           # Cleaned data, embeddings, models, checkpoints (ignored)
├── docs/                    # Data dictionaries and project documentation
├── notebooks/               # Sequential notebooks 01–15 and 11b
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

The requirements list direct notebook dependencies rather than an exact environment lock. If using the original working environment, preserve it; for exact reproducibility, export its package versions separately with `python -m pip freeze > requirements-lock.txt`.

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

Open the repository in VS Code or Jupyter and select the `recall-prediction` kernel. Run the notebooks in numerical order, using the final corrected versions of NB01, NB06 and NB10. NB06 writes to `outputs/word_associations/`. NB11b is an optional experiment and does not feed the full-corpus inference. NB12 supports checkpoints; preserve its local artifacts if resuming. Shut down unused notebook kernels to release RAM. Do not regenerate cached embeddings or other intermediate results unless necessary. NB15 requires the local `outputs/recall_prediction/frozen_test_predictions.csv` produced by NB14.

Large generated files are excluded from Git but are needed locally for downstream notebooks. Figures and small summary tables can be committed. If another generated CSV exceeds GitHub's size limit, add its specific path to `.gitignore` before committing.

## Limitations

- Recall report receipt date (`RCDATE`) is used as a proxy for announcement date.
- Matching is at component-family level, not verified identical malfunction or exact physical part level.
- Many recalls lack observed prior complaint history; conditional results must not be generalized to all recalls.
- Complaint reporting is selective and vehicle exposure is unknown, so complaint frequencies are not actual defect incidence rates.
- Historical snapshots, monthly alert timing, incomplete labels and limited manual validation constrain interpretation.
- Unmatched alerts are not proof of nonexistent defects; they indicate no observed matching recall within the evaluation horizon. Incomplete follow-up is treated separately.
- No demonstrated live deployment, causal inference or validated vehicle-specific safety probabilities.

## Output locations

Final aggregate tables and figures: `outputs/final_evaluation/`. Earlier experiment summaries are in the corresponding notebook output folders. Large local artifacts can be regenerated from the official sources and notebooks.
