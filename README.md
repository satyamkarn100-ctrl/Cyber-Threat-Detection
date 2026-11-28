# 🛡️ Cyber Threat Detection (CyberShield)

**A dual-layer phishing detection system — one model for emails, one for URLs — built with classical NLP and Machine Learning.**

🔗 **[Live Demo](https://satyamkarn100-cybershield-app.hf.space)** · 🤗 **[Trained Models (Hugging Face)](https://huggingface.co/Satyamkarn100/cybershield-models)** · 📊 **[Self-Curated Email Dataset (Kaggle)](https://www.kaggle.com/datasets/satyamkarn100/email-threat-detection-dataset)**

---

## What this is

This project started with a simple question: can a phishing email or a malicious link be caught using nothing but classical ML — no LLMs, no transformers, just TF-IDF, domain-driven feature engineering, and models like Logistic Regression, Random Forest, and XGBoost?

It turned into two full pipelines:

- **Email layer** — analyzes email text and scores phishing risk (`Safe`, `suspicious`, `high_risk_phishing`, or `low_signal`)
- **URL layer** — inspects the URL string structurally and classifies it as `Safe` (benign), `phishing`, `defacement`, or `malware`

Both models are hosted on **Hugging Face Hub**, served through a **FastAPI** backend with an HTML/CSS/JS frontend, and deployed live on **Hugging Face Spaces**.

---

## The problem that shaped this project

Validation accuracy alone doesn't tell you if a model actually works. Early versions of both models scored well on their held-out test sets, yet real-world testing exposed clear failure modes:

```text
"Hi"                          → predicted PHISHING
"How are you?"                → predicted PHISHING
[https://google.com](https://google.com)            → predicted PHISHING
[https://youtube.com](https://youtube.com)           → predicted PHISHING
```

Diagnosing and fixing this gap shaped the entire project — from data curation and feature engineering to final model selection:

- **Short text carries almost no TF-IDF signal.** On a 2-word message, TF-IDF produces a near-empty vector and the classifier falls back on training priors. Because short texts in the public corpora skewed toward spam/scam snippets, the model quietly learned "short = suspicious."
- **The public URL dataset lacked everyday benign URL diversity.** Standard legitimate sites were flagged as phishing because similar patterns were underrepresented in the training distribution.
- **URL feature mismatch between training and inference.** Training URLs were frequently bare domains without `http://` or `https://`, while real-world user inputs almost always include a protocol — so features like `has_https` meant different things in training vs. production and had to be dropped.

Rather than blindly stacking more of the same public corpora, the fix in both pipelines targeted the exact failure modes: curating a large, natural-language email supplement (103K+ rows) for the email model, adding a targeted set of realistic benign URLs for the URL model, and enforcing identical feature extraction during training and inference.

---

## How it works

```text
                            User Input
                    ┌───────────┴───────────┐
              📧 Email Text             🔗 URL String
                    │                       │
                    ▼                       ▼
           TF-IDF Vectorizer        Feature Extraction
       (trained on cleaned text:   (length, character counts,
        stopwords, vowel &          subdomains, phishing keywords,
        base64-noise filtering)     IP check, TLD frequency)
                    │                       │
                    ▼                       ▼
              Random Forest           Random Forest
                    │                       │
                    ▼                       ▼
        Safe / Suspicious /         Safe (Benign) / Phishing /
       High-Risk / Low-Signal         Defacement / Malware
          + probability                     │
                    │                       │
                    └───────────┬───────────┘
                                ▼
             FastAPI  (/scan-email, /scan-url, /health)
                                ▼
                        HTML / CSS / JS UI
                   (Deployed on Hugging Face Spaces)
```

---

## Repository structure

```text
Cyber-Threat-Detection/
├── Email-Phishing-Threat-Detector.ipynb   # Email model: EDA → cleaning → TF-IDF → training
├── URL-Phishing.ipynb                     # URL model: feature engineering → training
├── backend/                               # FastAPI app — loads models and serves APIs
├── frontend/                              # HTML/CSS/JS UI for interacting with the API
├── dataset/sample_data/                   # Local sample data referenced by the notebooks
└── .gitignore
```

---

## Datasets

### Email model

Six public real-world sources were merged as the base training set:

| Source | What it adds |
|---|---|
| Enron | Legitimate corporate email traffic |
| CEAS 2008 | Labeled spam/ham challenge data |
| Ling | Clean academic mailing-list email |
| Nazario | Hand-verified real phishing emails |
| Nigerian Fraud | Classic advance-fee scam emails |
| SpamAssassin | General spam/ham corpus |

Combined base set: **~82,500 emails**, roughly balanced between safe and phishing.

**On top of that**, a self-curated dataset — [Email Threat Detection Dataset (Kaggle)](https://www.kaggle.com/datasets/satyamkarn100/email-threat-detection-dataset) — was merged in after real-world testing exposed the short-message false-positive problem. At **103,518 rows**, it is larger than all six public sources combined and makes up the majority of the final training data (**186,004 emails** after merging and deduplication, ~52% safe / ~48% phishing). It was built specifically to expose the model to short, natural, everyday messages underrepresented in traditional spam/phishing corpora.

### URL model

Base dataset: [Malicious URLs Dataset (Kaggle)](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset) — ~640,000 URLs across four classes (benign, phishing, defacement, malware).

Because initial testing showed legitimate everyday domains being misclassified, a targeted, manually collected set of realistic benign URLs was merged in before the final training run. After merging and deduplication, the final dataset contains **641,172 rows**:

| Class | Count | Share |
|---|---|---|
| Benign (`Safe`) | 428,098 | 66.8% |
| Defacement | 95,308 | 14.9% |
| Phishing | 94,106 | 14.7% |
| Malware | 23,660 | 3.7% |

---

## What the models actually learn

### Email — text preprocessing & vectorization

During training, raw email dumps pass through a cleaning pipeline before TF-IDF vectorization:

```text
lowercase → strip URLs/emails/digits → remove stopwords
→ drop tokens under 3 characters → drop tokens with no vowels
  (removes base64/encoding garbage from raw email dumps)
```

TF-IDF is configured with `max_df=0.85` to prevent the model from latching onto corpus-specific artifacts — words like `enron` or `ect` that appear constantly in one source but carry no general phishing signal.

### URL — lexical & structural feature engineering

Each URL is stripped of its protocol (`http://` / `https://`) and transformed into 13 lexical and structural features:

`url_length`, `hyphen_count`, `dot_count`, `slash_count`, `special_char_count`, `has_at`, `has_double_slash`, `subdomain_count`, `query_length`, `path_length`, `phishing_keyword`, `has_ip`, `tld_encoded` (TLD frequency learned from the training set, not hardcoded).

Two early features — `has_https` and `has_protocol` — were tested and intentionally dropped: because benign URLs in the base dataset were mostly bare domains without protocols, the model learned to treat `https://` as suspicious, which actively hurt real-world inference where every request includes a protocol.

---

## Model results

### Email — Random Forest (final)

| Model | Accuracy | F1 (macro) | Notes |
|---|---|---|---|
| Naive Bayes | 92.3% | 0.92 | Fast baseline |
| Logistic Regression | 96.6% | 0.97 | Fast and lightweight, close to RF |
| XGBoost | 95.4% | 0.95 | Solid middle ground |
| **Random Forest (RandomizedSearchCV)** | **97.4%** | **0.97** | **Selected** — highest overall accuracy |

Best hyperparameters: `n_estimators=200`, `min_samples_split=10`, `max_depth=None`.

Instead of a single binary cutoff, the deployed API returns tiered risk levels:
- `proba ≥ 70%` → `high_risk_phishing`
- `40% ≤ proba < 70%` → `suspicious`
- `proba < 40%` → `Safe`
- No recognized TF-IDF tokens (`nnz == 0`) → `low_signal` (avoids forced guesses on empty/out-of-vocabulary inputs)

### URL — Random Forest (final)

Two tuned candidates performed closely on headline metrics, so the final choice prioritized security recall over raw accuracy:

| Model | Accuracy | Macro F1 | Phishing Recall |
|---|---|---|---|
| Logistic Regression | 73.2% | — | — |
| Naive Bayes | 72.0% | — | — |
| XGBoost (RandomizedSearchCV) | 86.9% | 0.81 | 61% |
| XGBoost (GridSearchCV) | **88.63%** | 0.84 | 66% |
| **Random Forest (GridSearchCV)** | 87.69% | 0.84 | **82%** |

Although XGBoost achieved ~0.9% higher raw accuracy, Random Forest caught significantly more actual phishing URLs (**82% vs. 66% recall**). In threat detection, missing a malicious link is far costlier than a minor dip in headline accuracy, so Random Forest was selected for deployment.

---

## Handling the gap between benchmark and reality

- **Targeted data curation over blind augmentation:** Both models were improved with purpose-built datasets addressing concrete failure patterns observed in live testing.
- **Training–inference feature parity (URL):** Every lexical feature and TLD frequency mapping computed during training is reproduced identically at inference time.
- **Tiered confidence & low-signal fallback (Email):** Borderline predictions surface as `suspicious`, and zero-signal inputs return `low_signal` instead of a misleading binary prediction.

These models are trained on public Kaggle corpora plus self-curated supplements rather than live enterprise threat feeds; distribution shift on novel obfuscated attacks remains a known, documented limitation.

---

## Tech stack

| Layer | Tools |
|---|---|
| Language | Python 3.10+ |
| NLP | NLTK, TF-IDF (scikit-learn) |
| ML & Tuning | scikit-learn, XGBoost, GridSearchCV, RandomizedSearchCV |
| EDA & Visualization | Pandas, Matplotlib, Seaborn, WordCloud |
| URL Parsing | `urllib.parse` (inference), `tldextract` (EDA/exploration) |
| Backend | FastAPI, Uvicorn |
| Frontend | HTML, CSS, Vanilla JavaScript |
| Model Storage & Hosting | joblib, Hugging Face Hub, Hugging Face Spaces |

---

## Running it locally

Trained model artifacts (`tfidf_vectorizer.pkl`, `email_rf_model.pkl`, `url_model.pkl`, `tld_freq.pkl`) are hosted on [Hugging Face Hub](https://huggingface.co/Satyamkarn100/cybershield-models) and downloaded automatically at startup via `huggingface_hub`.

```bash
git clone [https://github.com/satyamkarn100-ctrl/Cyber-Threat-Detection.git](https://github.com/satyamkarn100-ctrl/Cyber-Threat-Detection.git)
cd Cyber-Threat-Detection

# Install dependencies and start the FastAPI server
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Then open the app directly in your browser at **`http://127.0.0.1:8000`** (FastAPI serves both the API routes and the frontend UI on the same origin so relative API requests work cleanly).

### API endpoints

```http
POST /scan-email
Content-Type: application/json
{ "email_text": "Urgent: verify your account immediately to avoid suspension." }

→ { "status": "high_risk_phishing" | "suspicious" | "Safe" | "low_signal",
    "phishing_probability": "84.50%" }
```

```http
POST /scan-url
Content-Type: application/json
{ "link": "[https://example.com](https://example.com)" }

→ { "status": "Safe" | "phishing" | "defacement" | "malware",
    "url": "[https://example.com](https://example.com)" }
```

```http
GET /health

→ { "status": "alive" }
```

---

## Links

| Resource | Link |
|---|---|
| Live Web App | [CyberShield — Hugging Face Spaces](https://satyamkarn100-cybershield-app.hf.space) |
| Trained Model Artifacts | [Hugging Face — `Satyamkarn100/cybershield-models`](https://huggingface.co/Satyamkarn100/cybershield-models) |
| Email Augmentation Dataset (self-curated) | [Kaggle — Email Threat Detection Dataset](https://www.kaggle.com/datasets/satyamkarn100/email-threat-detection-dataset) |
| Email Base Dataset | [Kaggle — Phishing Email Dataset](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset) |
| URL Base Dataset | [Kaggle — Malicious URLs Dataset](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset) |

---

## What's next

- Expand benign URL coverage further to reduce reliance on manual supplements
- Evaluate URL generalization with a domain-holdout split (beyond the current random train/test split)
- Add a detailed model card with evaluation metrics and limitations to the Hugging Face model repository

---

## Author

**Satyam Karn** — dataset curation, feature engineering, model training, and deployment.

---

## License

MIT — free to use, modify, and learn from.
