# GitHub profile checklist

Everything here is done on github.com (2–3 minutes each). The README files come separately.

## 1. Profile settings
Click your photo (top right) → **Settings → Public profile**:
- **Name:** Nilambar Mandal
- **Bio:** `Chemical Engineering @ IIT Kharagpur · Speech & NLP, RAG, MLOps · Building ML systems end to end`
- **Company / Location:** IIT Kharagpur, India
- **Social accounts:** add your LinkedIn URL
- **Profile picture:** a clear photo of you (the same one as LinkedIn)

## 2. Pin your best 6 repos
On your profile page → **Customize your pins** → select, in this order:
1. BTP_WORK
2. multimodal-rag
3. END_TO_END_MLOPS
4. ipl-prediction-platform-
5. medflow_backend
6. medflow_frontend

## 3. Add a description, website and topics to each repo
Open the repo → click the ⚙️ gear next to **About** (right side) → paste these:

| Repo | Description | Website | Topics |
|---|---|---|---|
| BTP_WORK | Voice-only correction of Bengali speech-recognition errors via slow / syllable re-pronunciation (B.Tech project, IIT Kharagpur) | https://frontend-three-psi-tz8kxezc8c.vercel.app | `speech-recognition` `bengali` `whisper` `asr` `nlp` `fastapi` `react` `mlflow` |
| multimodal-rag | EvidenceGraph: multimodal evidence-aware RAG for scientific PDFs, with text + figure + table retrieval, citations and claim–evidence verification | – | `rag` `llm` `retrieval` `multimodal` `clip` `fastapi` `nextjs` `typescript` |
| END_TO_END_MLOPS | Predictive-maintenance MLOps platform: ZenML pipeline, MLflow tracking, quality-gated deployment, FastAPI serving, React dashboard | https://end-to-end-mlops.vercel.app | `mlops` `zenml` `mlflow` `fastapi` `docker` `predictive-maintenance` `github-actions` |
| ipl-prediction-platform- | Full-stack IPL win-probability predictor and analytics: React + Node gateway + Python ML service | https://ipl-prediction-platform.vercel.app | `machine-learning` `cricket` `ipl` `react` `nodejs` `fastapi` `microservices` `docker` |
| medflow_backend | REST API for MedFlow, a medical appointment platform: Node.js, Express, MongoDB, JWT, role-based access | https://medflow-backend-2q2a.onrender.com | `nodejs` `express` `mongodb` `rest-api` `jwt` `healthcare` |
| medflow_frontend | React 19 frontend for MedFlow: patient, doctor and admin dashboards with light/dark theme | https://medflow-frontend-azure.vercel.app | `react` `vite` `healthcare` `frontend` `tailwindcss` |
| Credit-Card-Fraud-Detection | Credit-application risk scoring with a Self-Organizing Map + neural network, served in Streamlit | – | `deep-learning` `self-organizing-map` `tensorflow` `streamlit` `fraud-detection` |
| fake_news_detection | Fake news classifier (TF-IDF + SVM, ~95.6% on WELFake) with an LLM fact-check step | – | `nlp` `svm` `fake-news-detection` `streamlit` `llm` |


## 4. Clean up the clutter
These make the profile look unfinished. For each one: repo → **Settings** → scroll down to the **Danger Zone**.

| Repo | Suggestion |
|---|---|
| localrepo | Delete or make private (practice repo) |
| first_demo_contribution | Delete or make private (practice repo) |
| express | Delete (a fork you didn't change) |
| BTP | Delete (it's empty; your real work is in BTP_WORK) |
| ipl-win-predictor | Archive (replaced by ipl-prediction-platform-) |
| flappy_bird | Its files are stored with Git LFS, so its README and code don't display properly. Make it private unless you want to fix it |
| plivo-systems--23CH30022- | If this was a company assignment, check whether it's okay for it to be public. If it is, rename it to something readable |

## 5. Optional extras
- Rename `ipl-prediction-platform-` to `ipl-prediction-platform` (repo → Settings → Repository name). The trailing dash looks like a typo. GitHub redirects the old URL, but update the link in your profile README and in your local clone (`git remote set-url origin <new-url>`)
- Add a screenshot or GIF near the top of each featured project's README. Recruiters look at pictures first
- Fill in the missing Live Demo links if you deploy the Streamlit apps (Streamlit Community Cloud is free)
