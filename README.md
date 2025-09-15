# AuditLens – Anomaly Detection & Predictive Analytics Dashboard

##  Overview
AuditLens is a machine learning + analytics pipeline for detecting anomalous financial transactions.  
It combines **predictive modeling** (KNN regression), **unsupervised anomaly detection** (Isolation Forest, LOF), and a **Power BI dashboard** to surface irregularities.

---

## 🛠 Tech Stack
- Python (pandas, scikit-learn, numpy, matplotlib)
- Jupyter Notebook
- Power BI

---

## Workflow
1. **Data Preprocessing** – Cleaned transactions, handled duplicates, missing values.
2. **Feature Engineering** – Rolling averages, deviation metrics, merchant/category frequencies.
3. **Modeling** – KNN regression to predict expected amounts.
4. **Anomaly Detection** – IsolationForest & LOF flagged suspicious transactions.
5. **Visualization** – Power BI dashboard with KPIs, anomaly trends, and breakdowns.

---

## 📸 Dashboard Preview
Here’s a snapshot of the interactive Power BI dashboard built on top of the ML outputs:

![AuditLens Dashboard](dashboard.png)

![AuditLens Dashboard 2](dashboard2.png)

---

## 📂 Repo Structure
- `notebooks/` — Jupyter notebooks for data prep and modeling  
- `outputs/` — model outputs (`predictions.csv`)  
- `powerbi/` — dashboard (`.pbix` + screenshot)  
- `requirements.txt` — dependencies  
- `README.md` — project overview  

---

## ⚡ How to Run
```bash
git clone https://github.com/soham-tries/AuditLens-Anomaly-Detection-Predictive-Analytics-Dashboard.git
cd AuditLens-Anomaly-Detection-Predictive-Analytics-Dashboard
pip install -r requirements.txt
