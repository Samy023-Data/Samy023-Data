# Samy — Data Engineering · Data Science · Data Analytics

> Concevoir des pipelines de données fiables, des modèles de Machine Learning rigoureux (sans *data leakage*) et des analyses chiffrées orientées décision.

---

## Stack technique

| Domaine | Outils & Technologies |
|---|---|
| **Data Engineering & Big Data** | ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **Machine Learning, Serving & XAI** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-94A3B8?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-XAI-7C3AED?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-SARIMA-1F77B4?style=flat-square) |
| **Data Viz, SIG & R** | ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![R Shiny](https://img.shields.io/badge/R%20Shiny%20%2B%20Leaflet-276DC3?style=flat-square) ![Matplotlib](https://img.shields.io/badge/Matplotlib%20%2F%20Seaborn-11557C?style=flat-square) ![SIG](https://img.shields.io/badge/INSEE%20IRIS%20%2F%20SIG-10B981?style=flat-square) |
| **Qualité logicielle & CI** | ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## Projets phares (7)

| Projet | Domaine & Stack | Chiffres clés vérifiés |
|---|---|---|
| [**companies-house-bigdata-pipeline**](https://github.com/Samy023-Data/companies-house-bigdata-pipeline) | **Data Engineering & Lakehouse** · PySpark, Kafka, Airflow, MySQL, Data Catalogue, FastAPI, Streamlit, Docker, CI | POC d'optimisation Big Data · **5 tables Gold** + quarantaine · **99,2 %** DQ · Pilotage **1 clic** & lignage |
| [**us-buildings-energy-ml**](https://github.com/Samy023-Data/us-buildings-energy-ml) | **Machine Learning & Serving** · LightGBM, scikit-learn, SHAP, FastAPI, Streamlit, Docker, CI | WiDS Datathon · **ROC-AUC 0,877** / **R² 0,716** · **SHAP** global & local · Simulateur What-If (**−42,6 %** EUI) |
| [**paris-traffic-analysis**](https://github.com/Samy023-Data/paris-traffic-analysis) | **Data Analytics** · Open Data Paris, Pandas, Matplotlib | **109 100 relevés horaires** (6 mois) · Détection d'anomalies & doublons · Diagramme fondamental (seuil critique **25–30 %**) |
| [**insee-time-series-forecasting**](https://github.com/Samy023-Data/insee-time-series-forecasting) | **Séries Temporelles** · statsmodels, SARIMA, Holt-Winters, CI | **289 mois INSEE** (1999–2023) · Prévision 24 mois : **Log-SARIMA MAPE = 8,30 %** vs Holt-Winters 9,15 % |
| [**france-weather-events-shiny**](https://github.com/Samy023-Data/france-weather-events-shiny) | **App Web & SIG** · R Shiny, Leaflet, Audit Python, CI | **7 916 événements météo extrêmes** (2016–2022) · **96 départements** · Carte interactive & statistiques |
| [**geomarketing-implantation-action**](https://github.com/Samy023-Data/geomarketing-implantation-action) | **Géomarketing** · INSEE IRIS, Scoring multi-critères, Python | **8 833 zones IRIS** · **21 départements** · **4 339 zones prioritaires** (Score 8–9/9) |
| [**mnist-dimension-reduction**](https://github.com/Samy023-Data/mnist-dimension-reduction) | **Deep Learning & Manifold** · Deep Autoencoder (Adam), PCA, t-SNE, UMAP, CI | **6 métriques** · Autoencoder **−47,6 % MSE** & **90,1 % k-NN** vs PCA (63,2 %) · **t-SNE/UMAP 98,9 %** |

---

## Autres réalisations & fondamentaux

- [**dc-vs-marvel-boxoffice-analysis**](https://github.com/Samy023-Data/dc-vs-marvel-boxoffice-analysis) — Inférence statistique (effet MCU `p<0,0001`, *Superhero Fatigue* `p=0,0037`) + modèle ML *Break-Even* (**ROC-AUC 0,865**) + simulateur Streamlit & CI.
- [**acp-from-scratch-numpy**](https://github.com/Samy023-Data/acp-from-scratch-numpy) — ACP implémentée intégralement en NumPy pur (**91,6 %** d'inertie sur PC1+PC2, 30 stations climatiques).
- [**student-mobility-survey-r**](https://github.com/Samy023-Data/student-mobility-survey-r) — Enquête statistique R Markdown (`n = 83`, IC 95 %, $\chi^2$/Fisher, V de Cramér).
- [**lol-toplane-counterpick-cli**](https://github.com/Samy023-Data/lol-toplane-counterpick-cli) — **LoL Draft Intelligence Suite** : 30 modules Python 3 pur (Théorie des jeux/Nash, ALS/Bandits, PageRank, Causal/Bayésien, NLP/SHAP, API OpenAPI, Dashboard HTML) · **37 tests & CI**.
- [**r-intro-statistiques-probabilites**](https://github.com/Samy023-Data/r-intro-statistiques-probabilites) — Fondamentaux R Markdown : probabilités (Binomiale, Poisson, $\chi^2$, Normale) et inférence.
