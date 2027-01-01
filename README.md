<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:0d1117,100:7c3aed&height=170&section=header&text=Purvajit%20Patil&fontSize=48&fontColor=ffffff&desc=AI%2FML%20and%20backend%20engineering&descAlignY=72&descSize=17" width="100%" alt="Purvajit Patil: AI/ML and backend engineering" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&pause=1000&color=A78BFA&center=true&vCenter=true&width=600&lines=Python+%7C+AI+Pipelines+%7C+Backend;RAG+systems+and+LLM+tooling;Open+to+Software+%2F+ML+internships" alt="Typing SVG" />

[![Portfolio](https://img.shields.io/badge/Portfolio-purvajit.online-7c3aed?style=flat-square)](https://purvajit.online)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-7c3aed?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/purvajit-patil-2100b3241/)
[![Email](https://img.shields.io/badge/Email-7c3aed?style=flat-square&logo=gmail&logoColor=white)](mailto:poorvjeet01@gmail.com)
![Views](https://komarev.com/ghpvc/?username=purvajitpatil&color=7c3aed&style=flat-square&label=Profile+views)

</div>

I build AI and machine-learning systems and the backends that run them: retrieval with checked citations, trained models
with honest baselines, and APIs with tests and CI.

## `> whoami`

```python
purvajit = {
    "role": "Third-year IT student, Bharati Vidyapeeth College of Engineering",
    "builds_with": ["Python", "AI/ML pipelines", "RAG", "backend services"],
    "exploring": ["ML infrastructure", "distributed systems", "applied AI"],
    "looking_for": "Student Researcher / SWE internships (ML Infra, Backend, AI)",
}
```

## Featured projects

AI and machine learning first, then backend. Each one has tests, CI, and a README that says what is not done yet.

<table>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/purvajitpatil/weathergpt"><img src="assets/weathergpt.jpg" alt="WeatherGPT: weather for Pune" /><br /><b>WeatherGPT</b></a></td>
    <td width="50%" align="center"><a href="https://github.com/purvajitpatil/smart-resort-360"><img src="assets/smart-resort-360.jpg" alt="Smart Resort 360: staff dashboard" /><br /><b>Smart Resort 360</b></a></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/purvajitpatil/UE-Trust"><img src="assets/ue-trust.jpg" alt="UE-Trust: 5G trust dashboard" /><br /><b>UE-Trust</b></a></td>
    <td width="50%" align="center"><a href="https://github.com/purvajitpatil/TERVI-Ai_Basedtradingbot"><img src="assets/tervi.jpg" alt="TERVI: trading research dashboard" /><br /><b>TERVI</b></a></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="https://github.com/purvajitpatil/Velora-AI"><img src="assets/velora.jpg" alt="Velora AI: processed document" /><br /><b>Velora AI</b></a></td>
    <td width="50%" align="center"><a href="https://github.com/purvajitpatil/rideup"><img src="assets/rideup.jpg" alt="RideUp: ride booking map" /><br /><b>RideUp</b></a></td>
  </tr>
</table>

Screenshots are from the running apps, with demo data except for WeatherGPT and the RideUp map.

### [WeatherGPT](https://github.com/purvajitpatil/weathergpt) · [Live app](https://weathergpt-azure-mu.vercel.app)
Weather, air quality and official warnings for any place, with an AI assistant that shows its sources.
- Assistant with more than 25 tools and 8 languages; every number is looked up, not guessed
- Six models trained on NOAA forecasts; mean temperature error down from 2.01 °C to 1.77 °C on unseen stations

`TypeScript` `React` `Node.js` `Python` `PostgreSQL` `Docker`

### [Document Copilot](https://github.com/purvajitpatil/document-copilot)
Answers questions about SEC filings, with a citation for every claim.
- Vector and full-text search merged with reciprocal rank fusion
- Checks each citation against its source passage, and shows no answer if one fails

`Python` `FastAPI` `Pydantic AI` `pgvector` `React`

### [UE-Trust](https://github.com/purvajitpatil/UE-Trust)
Trust scores for 5G devices, based on how they behave towards the core network.
- Detects five attack types, including SIM spoofing and registration floods
- 0.95 macro F1 against 0.87 for logistic regression and 0.76 for hand-written rules, [on synthetic data](https://github.com/purvajitpatil/UE-Trust/blob/main/docs/evaluation.md); not yet run against a live 5G core

`Go` `Python` `XGBoost` `C++` `Prometheus`

### [TERVI](https://github.com/purvajitpatil/TERVI-Ai_Basedtradingbot)
Quantitative research and paper-trading platform. Educational only.
- Python engine for backtests, options pricing, portfolio and risk analysis, [checked against known answers](https://github.com/purvajitpatil/TERVI-Ai_Basedtradingbot/blob/main/docs/validation.md)
- The AI copilot only rewords results the engine has calculated

`React` `Node.js` `FastAPI` `NumPy` `MongoDB` `Redis`

### [Velora AI](https://github.com/purvajitpatil/Velora-AI)
Upload a business document and get its type, key fields, priority, summary and a suggested next step.
- LangGraph workflow of five steps, with an audit log and team workspaces

`Python` `LangGraph` `FastAPI` `Next.js`

### [Smart Resort 360](https://github.com/purvajitpatil/smart-resort-360)
Guest and staff apps for resort operations, on one FastAPI backend.
- Routes each request by type and time of day, sets an SLA and escalates overdue ones
- Remembers guest preferences across stays, and lets guests delete them; 117 backend tests on SQLite and PostgreSQL

`Python` `FastAPI` `React` `SQLAlchemy` `Docker`

### [RideUp](https://github.com/purvajitpatil/rideup)
Ride booking with live driver tracking, for riders and drivers.
- Accepting a ride is one atomic database update, so two drivers can never take the same request

`React` `Node.js` `Socket.IO` `MongoDB`

## Open source

| Project | Contribution | State, December 2026 |
|---|---|---|
| [MNE-Python](https://github.com/mne-tools/mne-python) (brain signal analysis) | Documentation example fix, [#14700](https://github.com/mne-tools/mne-python/pull/14700) | **Merged** |
| [MNE-Python](https://github.com/mne-tools/mne-python) | Sensor highlighting in the dipole-fit GUI, [#14722](https://github.com/mne-tools/mne-python/pull/14722) | Open |
| [Jenkins ghprb-plugin](https://github.com/jenkinsci/ghprb-plugin) | `pull_request_review` webhook support, [#1025](https://github.com/jenkinsci/ghprb-plugin/pull/1025) | Open |
| [SunPy](https://github.com/sunpy/sunpy) (solar physics) | One docstring style for time inputs, [#8981](https://github.com/sunpy/sunpy/pull/8981) | Open |

## Tech stack

**Languages:** Python, TypeScript, JavaScript, C++, SQL  
**Backend and AI:** FastAPI, Node.js, Express, LangGraph, Pydantic AI, scikit-learn, XGBoost  
**Frontend:** React, Next.js, Tailwind CSS  
**Data and tools:** PostgreSQL, MongoDB, Redis, Docker, Git
