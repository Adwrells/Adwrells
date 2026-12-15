# 👋 Amit Raj

**Data Scientist • AI Fairness & Governance • Healthcare Analytics Platform Builder**

I build analytics tools and data systems, with a focus on healthcare and fairness in machine learning. I'm pursuing a Master of Data Analytics at the University of Niagara Falls Canada and lead platform operations at Synod Intellicare.

[Featured projects](#-featured-projects) · [Portfolio](https://amitrajdev.com.np) · [LinkedIn](https://www.linkedin.com/in/amitdevraj/)

---

## 🎯 Areas of Focus

- **AI Fairness & Bias Detection** – Implementing industry-standard fairness metrics in production systems
- **Healthcare AI Governance** – Building compliance-ready clinical decision support with bias auditing across demographic subgroups
- **Data-Driven Platforms** – End-to-end: Python pipelines → Flask APIs → Docker → AWS → CI/CD automation
- **Agile Data Science** – Product Owner role managing analytics workflows with Scrum methodology

---

## 🏥 Featured Projects

**Open source** · [NepType](https://github.com/anuphunt/nep-type), a cross-platform Nepali keyboard — Contributed a [Rust engine update](https://github.com/Adwrells/nep-type/commit/d630c218c6f3ee7b90ab8e58cbd12d0b09f816ee) to reuse suggestions as you type.

### Toronto Crime Indicators Analytics Tool
*Python • Streamlit • Agile (Scrum)*
- Product Owner managing 16 user stories across 2 disciplined sprints
- Predictive analytics dashboard for crime trend analysis
- Full APA technical report and peer/self-evaluation
- TDD-driven development with continuous refactoring

**Repo:** [Toronto_Crime_Indicators_Analysis](https://github.com/Adwrells/Toronto_Crime_Indicators_Analysis)

---

### Supply Chain Shipment Summary Tool
*Python • pandas • Matplotlib • pytest • Agile (Scrum) • Taiga*

A modular Python package that ingests a health-commodity shipment dataset (ARVs and HIV rapid test kits) and turns it into reusable summary functions. Amit led the build as Product Owner across a one-week Agile sprint with a 4-person team.

- Installable `shipment_tool` package: loader plus country, vendor, and product-group summary modules
- Data cleaning for real-world messiness: missing values, non-numeric text in cost and weight columns
- 100% test coverage across the suite (pytest + pytest-cov), with flake8 and black enforced
- Branch-per-feature workflow: every user story merged via peer-reviewed pull request
- Functions return ready-to-use data and figure objects for a future dashboard layer

**Repo:** [supply-chain-shipment-tool](https://github.com/Adwrells/supply-chain-shipment-tool) *(private, course requirement)*

---

### Healthcare Analytics Platform (Capstone)
*React • TypeScript • Express • FastAPI • SQLite • Statistical Analysis*

A full-stack analytics platform for Emergency Department (ED) performance, built for the DAMO-699 capstone at the University of Niagara Falls Canada. Two services — a React/Vite frontend behind an Express server (port 3000) and a FastAPI analytics backend (port 8000, JWT-secured, 33 routes) — ingest Canadian Institute for Health Information (CIHI) emergency department data and answer one operational question: what drives ED length of stay, and which patient cohorts are most affected?

- Five pre-registered hypotheses (H1–H5) tested with non-parametric methods suited to skewed clinical data
- Executive dashboard with an Emergency Resource Burden Index (ERBI) and ranked clinical problems
- Throughput forecasting via exponential smoothing with Mann-Kendall trend detection
- Post-cleaning overfitting/underfitting diagnostics with learning and complexity curves
- Multi-format exportable clinical reports, including genuine vector PDF output
- 299 tests across 20 suites (pytest)

**Repo:** [Capstone_Project-DAMO-6994](https://github.com/Adwrells/Capstone_Project-DAMO-6994-) *(private while in development)*

---

### Nepal Flood Watch
*Python • FastAPI • SQLite • Leaflet • Docker*

A live multi-hazard flood early-warning console for Nepal. It scrapes the country's official hydrological, disaster, and news sources every 12 minutes, scores all 309 DHM river gauges on a 0–100 Flood Severity Index, and forecasts each gauge's trajectory 12 hours ahead.

- Probability of breaching the danger mark within 6 hours, plus a ranked, lead-time-gated action list per gauge
- Hazard layers beyond river thresholds: earthquakes (landslide triggers), active fires, official incidents, and 5-source news coverage
- Models landslide- and moraine-dammed lake outburst floods — the event class behind the July 2025 Rasuwa disaster
- Interactive map with per-river forecast charts, the nearest of Nepal's 16,295 health facilities, verified emergency numbers, and live SSE-pushed updates
- CI and CodeQL on every push; 5 of 6 data sources require no API key

**Repo:** [nepal-flood-watch](https://github.com/Adwrells/nepal-flood-watch)

---

### DDFA Platform – Healthcare AI Fairness Assessment
*Python • Flask • AWS • Docker • GitHub Actions • SQL* (In Development)

Production-grade fairness metrics system for clinical ML models:
- Real-time bias detection dashboard (Plotly.js)
- Demographic Parity, Disparate Impact, Equalized Odds
- Automated data validation pipelines
- AWS CodeDeploy integration for zero-downtime deployments

---

## 🛠️ Tech Stack

### 💻 Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

### ☁️ Hosting / SaaS
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

### 🧩 Frameworks
![React](https://img.shields.io/badge/React%2019-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

### 📚 Platforms & Libraries
![Node.js](https://img.shields.io/badge/Node.js%2020-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37726?style=for-the-badge&logo=jupyter&logoColor=white)
![SheetJS](https://img.shields.io/badge/SheetJS-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

### 🖥️ Servers
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### 🗄️ Databases / ORM
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![better-sqlite3](https://img.shields.io/badge/better--sqlite3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

> Data access is hand-written parameterized SQL against a versioned `schema.sql`. There is no ORM layer, by design, so query plans and index behaviour stay explicit and auditable.

### 🎨 Design
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS%20v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Lucide](https://img.shields.io/badge/Lucide%20Icons-F56565?style=for-the-badge&logo=lucide&logoColor=white)
![Motion](https://img.shields.io/badge/Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)

### 🤖 ML / Statistical Modeling
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=for-the-badge&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy%20Stats-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)

> His current work is weighted toward classical statistical inference rather than deep learning: ANOVA, chi-square, Kruskal–Wallis, and OLS regression with assumption diagnostics and model validation.

### 🔄 CI/CD & VCS
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088F0?style=for-the-badge&logo=github-actions&logoColor=white)
![CodeQL](https://img.shields.io/badge/CodeQL-2088F0?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### 🧪 Testing & Code Quality
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Coverage](https://img.shields.io/badge/pytest--cov-A9225C?style=for-the-badge&logo=codecov&logoColor=white)
![TypeScript](https://img.shields.io/badge/tsc%20--noEmit-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Bandit](https://img.shields.io/badge/Bandit-FFD43B?style=for-the-badge&logo=python&logoColor=black)
![pip-audit](https://img.shields.io/badge/pip--audit-3775A9?style=for-the-badge&logo=pypi&logoColor=white)

### ⚙️ Others
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![esbuild](https://img.shields.io/badge/esbuild-FFCF00?style=for-the-badge&logo=esbuild&logoColor=black)
![Scrum](https://img.shields.io/badge/Scrum%20%2F%20Agile-009FDA?style=for-the-badge&logo=jira&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

---

## 📊 GitHub Stats & Activity

Amit's contribution patterns, language mix, and consistency at a glance.

<!--
  NOTE: the public github-readme-stats.vercel.app instance is frequently rate-limited
  (returns HTTP 503 / "Maximum retries exceeded"), which is why the classic stats and
  top-langs cards render as broken images. The cards below use github-profile-summary-cards
  and streak-stats, which are served from independent infrastructure.
  To bring the classic cards back, self-host github-readme-stats on your own Vercel account
  with a PAT_1 env var and swap the hostname in the URLs.
-->

### Overall Statistics

![Amit's GitHub Stats](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Adwrells&theme=tokyonight)

### Most Used Languages

<p>
  <img width="49%" alt="Languages by repository" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Adwrells&theme=tokyonight" />
  <img width="49%" alt="Languages by commit volume" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Adwrells&theme=tokyonight" />
</p>

### Contribution Consistency

![GitHub Streak](https://streak-stats.demolab.com/?user=Adwrells&theme=tokyonight&hide_border=false)

![Commit Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Adwrells&theme=tokyonight)

### Contribution Activity

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Adwrells&theme=tokyo-night&hide_border=false&area=true)

![Productive Time](https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Adwrells&theme=tokyonight&utcOffset=-4)

---

### 💡 What These Stats Show

- **Activity** – Total commits, pull requests, and issues across public repositories
- **Languages** – Primary focus on Python and Jupyter Notebook for analytics work, with TypeScript/HTML for dashboards and web delivery
- **Consistency** – Ongoing contribution streaks rather than one-off bursts
- **Collaboration** – The mix of commits and PRs reflects both solo builds and team workflows

[![Profile Views](https://komarev.com/ghpvc/?username=Adwrells&color=70a5fd&style=flat-square&label=Profile+Views)](https://github.com/Adwrells)

---

## 🌟 Why Fairness?

Bias in machine learning isn't theoretical. It directly impacts real lives in healthcare, lending, hiring, and criminal justice. Amit builds systems that make fairness measurable, auditable, and enforceable, on the principle that every ML model should ship with fairness metrics the same way it ships with accuracy.

---

## 📚 Skills Breakdown

| Category | Skills |
|----------|--------|
| **Machine Learning** | Classification, Regression, PCA, Fairness Metrics, Feature Engineering, Model Evaluation |
| **Data Engineering** | ETL Pipelines, Data Validation, Synthea Simulation, Data Quality Assurance |
| **Analytics** | EDA, Statistical Analysis, Hypothesis Testing, Dashboard Design |
| **Software Engineering** | API Development (Flask), CI/CD, Cloud Architecture (AWS), Containerization |
| **Healthcare AI** | Clinical Data Analysis, Bias Auditing, Compliance Monitoring, HIPAA Fundamentals |
| **Agile** | Product Owner, Scrum, User Story Writing, Sprint Planning, Taiga |

---

## 🚀 Currently Exploring

- Advanced causal inference & counterfactual fairness
- LLM-based data pipelines and prompt engineering
- Cybersecurity in data systems
- Production ML monitoring & observability

---

## 🎓 Education & Background

**Master of Data Analytics (MDA)**  
University of Niagara Falls Canada | In Progress  
*President's Academic Distinction List (4.0 GPA)*

**B.E. Electronics & Communication Engineering**  
Completed 2020

**5+ Years IT Experience** (Prior to MDA)  
Systems administration, infrastructure, cloud fundamentals

---

## 🔗 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amitdevraj/)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B35?style=for-the-badge&logo=googlechrome&logoColor=white)](https://amitrajdev.com.np)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:adwrells@gmail.com)

**Open to:**
- Fairness-focused ML projects
- Healthcare AI governance  
- Data science collaboration
- Mentoring on Python & analytics

---

## ❤️ Beyond Code
- Open-source advocate & passionate about ethical AI
- 5+ years in IT before transitioning to data science

---

*Built with ❤️ • Data scientist focused on fairness, governance, and impact*
