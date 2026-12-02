<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:EF4444,50:F59E0B,100:22C55E&text=TrafficPulse%20AI&fontColor=0B1120&fontSize=58&fontAlignY=38&desc=Read%20the%20road.%20Predict%20the%20jam.&descSize=20&descAlignY=60&descColor=0B1120" alt="TrafficPulse AI"/>

<a href="https://github.com/Ashwinnbmenon/TrafficPulse-AI">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=F59E0B&center=true&vCenter=true&width=620&lines=Machine+learning+for+traffic+congestion;Clean+data.+Smart+models.+Clear+charts.;Built+with+Python+%26+Streamlit" alt="Typing animation"/>
</a>

<br/>

<img src="https://img.shields.io/badge/Python-0B1120?style=for-the-badge&logo=python&logoColor=22C55E" alt="Python"/>
<img src="https://img.shields.io/badge/Scikit--learn-0B1120?style=for-the-badge&logo=scikitlearn&logoColor=F59E0B" alt="Scikit-learn"/>
<img src="https://img.shields.io/badge/XGBoost-0B1120?style=for-the-badge&logoColor=EF4444" alt="XGBoost"/>
<img src="https://img.shields.io/badge/Streamlit-0B1120?style=for-the-badge&logo=streamlit&logoColor=EF4444" alt="Streamlit"/>
<img src="https://img.shields.io/badge/Plotly-0B1120?style=for-the-badge&logo=plotly&logoColor=22C55E" alt="Plotly"/>

</div>

<br/>

## 🚦 What is TrafficPulse AI?

A machine learning web app that predicts **traffic congestion levels** from traffic data, so you can understand road conditions and support smarter traffic management.

| Signal | Meaning |
|:------:|:--------|
| 🟢 | Traffic flowing freely |
| 🟡 | Traffic building up |
| 🔴 | Heavy congestion |

<sub>Illustrative legend to show the idea; the exact congestion classes come from the dataset and trained model.</sub>

---

## ⚡ Features

<table>
  <tr>
    <td align="center" width="25%">🤖<br/><b>ML predictions</b><br/><sub>Trained model classifies congestion</sub></td>
    <td align="center" width="25%">📊<br/><b>Live charts</b><br/><sub>Interactive Plotly visuals</sub></td>
    <td align="center" width="25%">🔍<br/><b>Pattern analysis</b><br/><sub>Trends across the dataset</sub></td>
    <td align="center" width="25%">🖥️<br/><b>Dashboard</b><br/><sub>Simple Streamlit interface</sub></td>
  </tr>
</table>

---

## 🧠 How It Works

```mermaid
flowchart LR
    A[(Traffic data)] --> B[Clean and prepare]
    B --> C[Train models]
    C --> D[Save best model]
    D --> E[Streamlit app]
    E --> F[Prediction and charts]
    style A fill:#0B1120,stroke:#22C55E,color:#fff
    style C fill:#0B1120,stroke:#F59E0B,color:#fff
    style F fill:#0B1120,stroke:#EF4444,color:#fff
```

Models are trained in `main.ipynb` / `ml.py`. The best one is saved to `models/best_traffic_model.pkl` and loaded by `app.py` to serve predictions.

---

## 🚀 Quick Start

```bash
git clone https://github.com/Ashwinnbmenon/TrafficPulse-AI.git
cd TrafficPulse-AI
pip install -r requirements.txt
streamlit run app.py
```

Open **http://localhost:8501** and you're live.

<details>
<summary><b>🔒 Use a virtual environment (recommended)</b></summary>

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

</details>

---

## 🧰 Tech Stack

| 🟢 Core | 🟡 ML and Data | 🔴 App and Visuals |
|:--------|:---------------|:-------------------|
| Python | Scikit-learn | Streamlit |
| Jupyter Notebook | XGBoost | Plotly |
| | Pandas, NumPy | Matplotlib, Seaborn |

---

## 📁 Project Structure

<details>
<summary><b>Expand</b></summary>

```text
TrafficPulse-AI/
├── app.py                        # Streamlit web app
├── ml.py                         # Model training / ML code
├── main.ipynb                    # Data exploration & experiments
├── Banglore_traffic_Dataset.csv  # Traffic dataset
├── requirements.txt              # Dependencies
├── models/
│   └── best_traffic_model.pkl    # Trained model
└── README.md
```

</details>

<!--
📸 Add screenshots once you have them:
<p align="center"><img src="screenshots/dashboard.png" width="800" alt="Dashboard"/></p>
-->

---

## 🔮 Roadmap

- [ ] 🟢 Real-time traffic data integration
- [ ] 🟡 More cities and datasets
- [ ] 🔴 Model performance metrics in the dashboard
- [ ] 🚀 Deploy on Streamlit Community Cloud

---

<div align="center">

### 👨‍💻 Built by **Ashwinn B Menon**

<a href="https://ashwinnbmenonportfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0B1120?style=for-the-badge&logo=vercel&logoColor=22C55E" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/ashwinn-b-menon"><img src="https://img.shields.io/badge/LinkedIn-0B1120?style=for-the-badge&logo=linkedin&logoColor=F59E0B" alt="LinkedIn"/></a>
<a href="https://github.com/Ashwinnbmenon"><img src="https://img.shields.io/badge/GitHub-0B1120?style=for-the-badge&logo=github&logoColor=EF4444" alt="GitHub"/></a>

<sub>Developed for academic and educational purposes · ⭐ Star the repo if it helped!</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:22C55E,50:F59E0B,100:EF4444&section=footer" alt="Footer"/>

</div>
