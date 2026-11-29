# Hi, I'm Shaimaa AlQahwaji 👋

**AI Engineer** · B.Sc. in Artificial Intelligence, Zarqa University (2026) · Amman, Jordan

I build LLM applications for Arabic users and measure them: every project below has its own evaluation set, and the README reports what worked and what didn't.

---

### 🔬 Featured projects

#### [Basira (بصيرة) — multi-agent AI data analyst](https://github.com/shaimaa204/basira) · [**Live demo**](https://basira-analyst.streamlit.app)
Ask business questions in Arabic or English; agents write the SQL, a Critic reviews it, and every number in the answer is checked against the data.
- On a holdout set never used for tuning, the Critic raises execution accuracy from **75% to 90%** (hard questions: 40% → 80%).
- Root-cause analysis and forecasts computed in code; the forecast model is chosen by rolling backtest against a naive baseline.
- `Python` `LangGraph` `DuckDB` `Groq (gpt-oss)` `Streamlit` · 36 tests + CI

#### [Jordanian Labor Law Assistant — Arabic RAG](https://github.com/shaimaa204/jordan-labor-rag)
Answers questions about the Jordanian Labor Law in formal Arabic or Jordanian dialect, citing the exact article.
- Hybrid retrieval (BM25 + multilingual embeddings, weighted RRF) and LLM rewriting of dialect questions only.
- On 55 hand-labelled questions: **Hit@5 85.5% → 94.5%, MRR 0.646 → 0.827** compared to keyword search.
- `Python` `sentence-transformers` `rank-bm25` `PyMuPDF` `Gradio` · 23 tests + CI

### 🏆 Highlights
- 🥇 **1st Place – Future Health Impact Hackathon 2** (KHCC & Jordan Breast Cancer Program), Early Detection Track, 2026, with **OncoTrack**, a colorectal-cancer screening and tracking platform (team project)
- 💼 **AI Intern – Orange Jordan** (2026)
- 🚀 **Jordan 2076 Bootcamp**: built **ANBAT**, a multilingual (7 languages) visitor platform for Petra

### 🧩 Other work
| Project | What it does | Stack |
|---|---|---|
| [**MedEcho**](https://github.com/shaimaa204/MEEDECHO_PROJECT) | Team project: transcribes doctor–patient consultations and generates structured medical reports | Python, Whisper, OpenAI API, FastAPI, Electron |
| **OncoTrack** | Early-detection platform for colorectal cancer: risk scoring (A-APCS) and a central screening registry | Web app |
| **ANBAT** | Petra visitor web app with bookings, souvenirs and multilingual content | React, TypeScript, Express |
| [**ScholarFlow**](https://github.com/shaimaa204/scholar-flow) | Study planner with goals, a timetable and AI-generated study schedules | React, TypeScript, Vite, Firebase, Gemini API |

### 🛠️ Skills
- **LLM & NLP:** RAG (hybrid retrieval, reranking, query rewriting) · multi-agent systems (LangGraph) · prompt engineering · retrieval & LLM evaluation · Arabic text processing · speech-to-text (Whisper)
- **ML & data:** Python · pandas · scikit-learn · gradient boosting (CatBoost, LightGBM, XGBoost) · SQL (DuckDB) · time-series forecasting
- **Engineering:** pytest · GitHub Actions · Docker · Streamlit / Gradio · FastAPI · React · TypeScript · Firebase · Git

### 📫 Contact
[LinkedIn](https://www.linkedin.com/in/shaimaa-alqahwaji-6bb501252) · ✉️ shaimaa.qahwaji7@gmail.com

> Open to AI Engineer / AI Developer roles (junior or internship) in Jordan and remote.
