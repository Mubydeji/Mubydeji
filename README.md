<h1 align="center">Mubarak Adedeji</h1>
<h3 align="center">Data Analyst · Health data, data pipelines and machine learning · Kaduna, Nigeria</h3>

<p align="center">
  <a href="https://linkedin.com/in/mubarak-adedeji-776804273">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/Mubydeji">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="mailto:adedejimubarakadesola@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

## About me

I am a data analyst at Natview Foundation for Technology Innovation in Kaduna, Nigeria. I build the Python and SQL pipelines behind state supply chain reports, supervise field data collection for Longitudinal Study 2.0 (Gates Foundation), and manage the Natview cloud database. Some of the work happens in clinics, where I check facility registers against what was reported.

I also teach. I co-instruct the Click-On Kaduna Data Science Fellowship (DSFP 6.0) and teach data science at StoneTech Academy. I finished DSFP 5.0 as a top 3 graduating fellow of 45. I hold a B.Sc. in Mathematics from the Air Force Institute of Technology, Kaduna.

Portfolio: [mubydeji.github.io](https://mubydeji.github.io). Open to remote and hybrid roles.

## Reproducible work

Both repos run from a fresh clone with one command. Tests, a secret scan and a check on commit authors run on every push.

| Repo | What it shows |
|---|---|
| [nigeria-facility-data-cleaning](https://github.com/Mubydeji/nigeria-facility-data-cleaning) | Cleaning of an open list of 46,146 Nigerian health facilities (2020 snapshot, CC BY). Every change is counted in a log, and a checksum confirms the input file. ![CI](https://github.com/Mubydeji/nigeria-facility-data-cleaning/actions/workflows/ci.yml/badge.svg) |
| [ci-template](https://github.com/Mubydeji/ci-template) | The test and security setup I reuse across repos: Python 3.11 to 3.13, a gitleaks scan of full history, and a fresh-clone job. ![CI](https://github.com/Mubydeji/ci-template/actions/workflows/ci.yml/badge.svg) |

## Projects

| Project | What it does | Stack | Link |
|---|---|---|---|
| **Chest X-Ray Pneumonia Classifier** | Compares ResNet-50 and EfficientNet-B0 on 5,856 images. Splits by patient to stop data leakage and tunes the threshold for sensitivity. | PyTorch, FastAPI, Docker | [Live app](https://pneumonia-classifier-app.onrender.com) · [Code](https://github.com/Mubydeji/pneumonia-classifier) |
| **Clinical NLP Validator** | Scores a language model's extraction of 11 fields from clinical notes: 97.7% mean accuracy and 0 hallucinations across 220 fields (measured on the earlier model). | Python, Groq API, Streamlit | [Live app](https://llm-output-validator.streamlit.app) · [Code](https://github.com/Mubydeji/llm-output-validator) |
| **BBC News Classification** | Compares TF-IDF, Word2Vec, fine-tuned DistilBERT and zero-shot Llama on one split. The simplest method won (98.8%). | scikit-learn, PyTorch, Groq | [Code](https://github.com/Mubydeji/bbc-news-classifier) |
| **Diabetes Risk Predictor** | Predicts diabetes risk from clinical measurements and moves the threshold from 0.50 to 0.26, cutting missed cases from 27 to 6 of 54. | scikit-learn, Streamlit | [Live app](https://diabetesriskapp.streamlit.app) · [Code](https://github.com/Mubydeji/diabetes-risk-prediction) |
| **Nftify** | Answers questions about Click-On Kaduna and NFTI from a document set, with the sources shown. | ChromaDB, Gemini, Streamlit | [Live app](https://nftifybot.streamlit.app) · [Code](https://github.com/Mubydeji/nftify-rag) |
| **Heart Disease Risk Predictor** | Predicts heart disease risk from 13 clinical measurements. | scikit-learn, Streamlit | [Live app](https://dsfp5app.streamlit.app) · [Code](https://github.com/Mubydeji/heart-disease-uci-) |
| **Healthcare A/B Testing Framework** | Hypothesis tests, power analysis and effect sizes on a simulated trial of 768 patients. | SciPy, Statsmodels | [Code](https://github.com/Mubydeji/healthcare-ab-testing) |

## Tech stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**AI and machine learning**

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-purple)
![Groq](https://img.shields.io/badge/Groq-LLM%20API-orange)
![Gemini](https://img.shields.io/badge/Gemini-2.5%20Flash-blue)

**Data and analytics**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)

**Tools and platforms**

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![ODK](https://img.shields.io/badge/ODK-00A651?style=flat&logo=data&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)

## Work

**Natview Foundation for Technology Innovation, Data Analyst (Jun 2026 to present)**
- Build Python and SQL pipelines for state supply chain reporting
- Write monthly execution and supply chain performance reports for Kaduna State Government
- Manage the Natview cloud SQL database

**Natview Foundation, Field Data Supervisor, Longitudinal Study 2.0 (Feb 2026 to present)**
- Supervise field data collection (Gates Foundation): 130+ facilities across 6 LGAs in Kaduna State
- Run the ODK Central to cloud database pipeline for the study data
- Write longitudinal facility monitoring reports for leadership

**Natview Foundation, Co-Instructor, DSFP 6.0 (Sep 2026 to present)**
- Teach fellows Python, Excel and SQL

**StoneTech Academy, Data Science Consultant (Aug 2026 to present)**
- Build the curriculum decks and exercises for the data science bootcamp and teach it

**Bilsun Textile, Data Analyst (Sep 2023 to Mar 2026)**
- Managed 1,000+ monthly transaction records across 5 product lines
- Built Power BI and Excel reports that cut manual reporting time by 30%
- Used 18 months of sales data to model demand and cut overstock by 15%

## GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Mubydeji&show_icons=true&theme=default&hide_border=true" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mubydeji&layout=compact&theme=default&hide_border=true" width="48%" />
</p>

## Contact

- Email: adedejimubarakadesola@gmail.com
- LinkedIn: [linkedin.com/in/mubarak-adedeji-776804273](https://linkedin.com/in/mubarak-adedeji-776804273)
- Location: Kaduna, Nigeria. Open to remote data analyst, data science and machine learning roles.
