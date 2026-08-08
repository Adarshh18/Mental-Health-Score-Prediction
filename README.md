<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:163D33,50:21594A,100:4C9A78&height=220&section=header&text=Mental%20Health%20Score%20Prediction&fontSize=38&fontColor=EEF2EE&animation=fadeIn&fontAlignY=38&desc=Predicting%20student%20wellbeing%20from%20digital%20habits&descAlignY=58&descSize=18" width="100%"/>

<a href="https://mental-health-score-prediction-1-46h3.onrender.com">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=4C9A78&center=true&vCenter=true&width=600&lines=Regression+model+trained+on+5%2C000+students;Social+media+habits+%2B+sleep+%2B+stress+%E2%86%92+Mental+Health+Score;FastAPI+backend+%2B+vanilla+JS+frontend;Deployed+live+on+Render+%E2%9A%A1" alt="Typing SVG" />
</a>

<br/>

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Render-4C9A78?style=for-the-badge&labelColor=163D33)](https://mental-health-score-prediction-1-46h3.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=163D33)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=163D33)](https://fastapi.tiangolo.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white&labelColor=163D33)](https://scikit-learn.org/)

![GitHub repo size](https://img.shields.io/github/repo-size/Adarshh18/Mental-Health-Score-Prediction?style=flat-square&color=4C9A78&labelColor=163D33)
![GitHub last commit](https://img.shields.io/github/last-commit/Adarshh18/Mental-Health-Score-Prediction?style=flat-square&color=E3B341&labelColor=163D33)
![GitHub stars](https://img.shields.io/github/stars/Adarshh18/Mental-Health-Score-Prediction?style=flat-square&color=D9534F&labelColor=163D33)
![GitHub forks](https://img.shields.io/github/forks/Adarshh18/Mental-Health-Score-Prediction?style=flat-square&color=4C9A78&labelColor=163D33)

</div>

<br/>

## 🧭 Overview

**Mental Health Signal** is an end-to-end machine learning application that estimates a student's **Mental Health Score** (a continuous ~0–10 rating) from everyday, self-reportable habits — screen time, most-used platform, sleep, study hours, physical activity, and perceived stress. It is **not a diagnosis**; it's a quick, data-driven read on wellness trends built for education and portfolio purposes.

The project covers the **full ML lifecycle**:

```
Raw survey data → EDA & cleaning → feature engineering → pipeline (Random Forest)
        → serialized model (.pkl) → FastAPI inference API → static JS frontend → deployed on Render
```

<div align="center">

### 🔴 [**Try the live app →**](https://mental-health-score-prediction-1-46h3.onrender.com)

</div>

<br/>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

**🧠 Predictive Engine**
- Random Forest regression pipeline trained on 5,000 student records
- Handles skewed, numeric, ordinal & categorical features via `ColumnTransformer`
- Model benchmarked against Linear Regression + hyperparameter-tuned RF

**⚡ FastAPI Backend**
- Type-safe request validation with Pydantic
- Single clean `POST /predict` inference endpoint
- CORS-enabled for browser-based clients

</td>
<td width="50%" valign="top">

**🎨 Themed Frontend**
- Handcrafted HTML/CSS/JS — no framework overhead
- Editorial "paper & pine" design system with custom typography (Fraunces + Inter + JetBrains Mono)
- Client-side validation with inline field-level error states

**☁️ Live Deployment**
- Fully deployed and publicly usable on Render
- Zero local setup required to try it out

</td>
</tr>
</table>

<br/>

## 🏗️ Architecture

```mermaid
flowchart LR
    A["🧑 User\n(Browser)"] -->|"fills form"| B["index.html\n+ style.css + script.js"]
    B -->|"POST /predict\n(JSON payload)"| C["FastAPI\nmain.py"]
    C -->|"validates via\nPydantic schema"| D["Preprocessing\nPipeline"]
    D --> E["Random Forest\nRegressor (.pkl)"]
    E -->|"predicted_mental_health_score"| C
    C -->|"JSON response"| B
    B -->|"renders score"| A

    style A fill:#EEF2EE,stroke:#21594A,color:#182420
    style B fill:#E4EFE9,stroke:#21594A,color:#182420
    style C fill:#21594A,stroke:#163D33,color:#EEF2EE
    style D fill:#4C9A78,stroke:#163D33,color:#EEF2EE
    style E fill:#163D33,stroke:#E3B341,color:#EEF2EE
```

<br/>

## 📊 Model Performance

Three models were trained and compared on a held-out 30% test split; the **default Random Forest pipeline** was selected and shipped as `Mental_Health_Model.pkl`.

| Model | Test R² | Train R² | MAE | RMSE |
|---|:---:|:---:|:---:|:---:|
| Linear Regression | 0.740 | 0.724 | 0.536 | 0.676 |
| **Random Forest (default)** ✅ | **0.878** | 0.981 | **0.347** | **0.464** |
| Random Forest (tuned via `RandomizedSearchCV`) | 0.865 | 0.955 | 0.369 | 0.487 |

> **R²** — proportion of variance in the score explained by the model (closer to 1 = better).
> **MAE / RMSE** — average prediction error, in score points (lower = better).

The default Random Forest generalized best on the untouched test set and was the one serialized for production.

<br/>

## 🧩 Tech Stack

<div align="center">

| Layer | Technology |
|---|---|
| **Modeling** | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/-pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) |
| **Notebook / EDA** | ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C?style=flat-square) ![Seaborn](https://img.shields.io/badge/-Seaborn-3776AB?style=flat-square) |
| **Backend / API** | ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/-Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![Uvicorn](https://img.shields.io/badge/-Uvicorn-2A9D8F?style=flat-square) |
| **Frontend** | ![HTML5](https://img.shields.io/badge/-HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **Deployment** | ![Render](https://img.shields.io/badge/-Render-46E3B7?style=flat-square&logo=render&logoColor=white) |

</div>

<br/>

## 📁 Project Structure

```text
Mental-Health-Score-Prediction/
├── ML_Project.ipynb          # Full EDA → preprocessing → modeling → evaluation notebook
├── ML Project.html           # Exported notebook (view without running Jupyter)
├── Mental_Health_Model.pkl   # Serialized, trained Random Forest pipeline
├── Student Social Media And Mental Health Impact.csv   # Source dataset (5,000 rows)
├── main.py                   # FastAPI application & /predict endpoint
├── requirements.txt          # Backend dependencies
├── index.html                # Frontend markup
├── style.css                 # "Paper & pine" design system
├── script.js                 # Form validation + API calls
└── README.md
```

<br/>

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- `pip`

### 1 — Clone the repo

```bash
git clone https://github.com/Adarshh18/Mental-Health-Score-Prediction.git
cd Mental-Health-Score-Prediction
```

### 2 — Install backend dependencies

```bash
pip install -r requirements.txt
```

### 3 — Run the API locally

```bash
uvicorn main:app --reload
```

The API will be live at `http://127.0.0.1:8000` — interactive Swagger docs at `http://127.0.0.1:8000/docs`.

### 4 — Run the frontend

Open `index.html` directly in your browser (or serve it with any static server). If you're testing against your local API instead of the deployed one, update the `API_BASE` constant at the top of `script.js`:

```js
const API_BASE = "http://127.0.0.1:8000";
```

<br/>

## 🔌 API Reference

<details open>
<summary><b>POST</b> <code>/predict</code> — get a mental health score prediction</summary>

<br/>

**Request body**

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 5.5,
  "daily_unlocks": 60,
  "study_hours": 3,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 6,
  "stress_level": "High"
}
```

**Response `200 OK`**

```json
{
  "predicted_mental_health_score": 5.42
}
```

</details>

<details>
<summary><b>GET</b> <code>/</code> — health check</summary>

<br/>

Returns a simple welcome payload confirming the API is up and running.

</details>

<br/>

## 🗺️ Roadmap

- [ ] Add SHAP-based explainability to show *why* a score was predicted
- [ ] Persist prediction history per session
- [ ] Migrate frontend build to a component framework
- [ ] Add automated tests for the FastAPI endpoints
- [ ] Dockerize for one-command local + deployment parity

<br/>

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

```bash
# Fork the repo, then:
git checkout -b feature/your-feature
git commit -m "Add your feature"
git push origin feature/your-feature
# Open a Pull Request
```

<br/>

## ⚠️ Disclaimer

This tool is built for **educational and portfolio purposes**. Predictions are statistical estimates derived from a survey dataset and **do not constitute medical or psychological advice**. If you or someone you know is struggling, please reach out to a qualified mental health professional or local support line.

<br/>

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

<br/>

## 👤 Author

<div align="center">

**Adarsh**

[![GitHub](https://img.shields.io/badge/GitHub-Adarshh18-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Adarshh18)

<br/>

### If this project helped you, consider giving it a ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4C9A78,100:163D33&height=120&section=footer" width="100%"/>

</div>
