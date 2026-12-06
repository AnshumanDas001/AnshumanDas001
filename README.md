<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=Hi,%20I'm%20Anshuman&fontColor=ffffff&fontSize=52&animation=fadeIn&fontAlignY=36&desc=AI%20Engineer%20%7C%20LLM%20Systems%20%7C%20Agent%20Safety&descAlignY=56&descAlign=50" alt="Header" />
</div>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/anshuman-das-875a9a282)
[![Portfolio](https://img.shields.io/badge/Portfolio-121212?style=for-the-badge&logo=githubpages&logoColor=white)](https://anshumandas001.github.io)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dasanshuneel001@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-Knight%201898-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com)

</div>

```python
@dataclass
class Engineer:
    name: str = "Anshuman Das"
    role: str = "AI Engineer @ ACT Fibernet"
    focus: list = ["LLM Systems", "RAG", "Agent Safety", "Inference Optimization"]
    building: list = ["Production RAG", "LLM Gateways", "Guardrails for AI Agents"]
    base: str = "Bengaluru, India"
```

---

## 🚀 About Me

- 🛰️ I build **production LLM systems**: RAG platforms, model serving, guardrails and cost aware LLM routing
- 🏢 At **ACT Fibernet** I built a RAG assistant from scratch that **200 network operations engineers** use every day
- ⚡ Tuned serving with vLLM and llama.cpp to cut **GPU memory 40%** and go from **2 to 20 concurrent users** on the same hardware
- 🛡️ Deep into **AI agent safety**: catching harmful tool calls before an agent gets to run them
- 🎓 B.Tech, Electronics and Instrumentation @ **NIT Agartala** (2022 to 2026)

---

## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**AI / LLM**

![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square)
![llama.cpp](https://img.shields.io/badge/llama.cpp-0467DF?style=flat-square&logo=meta&logoColor=white)
![Llama Guard](https://img.shields.io/badge/Llama%20Guard-0467DF?style=flat-square&logo=meta&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-6E56CF?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-1F6FEB?style=flat-square)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**Cloud & DevOps**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Google Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 💡 Featured Projects

### 🛡️ [AgentGuard](https://github.com/AnshumanDas001/AgentGuard)
A safety monitor that checks every tool call an LLM agent proposes **before it runs**, then allows it, asks a human, or blocks it.
- Benchmarked regex rules, a fine tuned **DeBERTa** classifier and **LLM judges** on 257 held out actions
- A cheap to strong judge cascade let the agent finish **94% of normal tasks** with nobody to ask and stopped **all 50 sabotage attempts**
- On 196 MonitoringBench attacks it caught **63.3% at 1% false positives**, beating the published GPT-5 result (60.2%)
- **Stack:** Python · DeBERTa · Docker · Claude API · OpenRouter · Streamlit

### 💸 [ThriftLLM](https://github.com/AnshumanDas001/llm-router) · [Live Demo](https://thriftllm-582468287136.asia-south1.run.app/)
An OpenAI compatible LLM gateway that sends each prompt to the cheapest model likely to get it right, checks the answer, and escalates only when the check fails.
- **82% cheaper** than a frontier model on a 116 query benchmark, with all 76 graded answers correct
- Rates prompt difficulty in **~7 ms** with k-NN over sentence embeddings, no LLM call needed
- A logprob gate plus a cheap judge catches **94% of wrong answers** before escalating
- **Stack:** Python · FastAPI · LiteLLM · Sentence Transformers · Turso · Google Cloud Run

### 🐝 [Synthetic User Swarm](https://github.com/AnshumanDas001/synthetic-user-swarm)
Launches **10 to 100 LLM driven personas** at a live website in parallel and turns where they struggle into a ranked list of usability issues.
- **No evidence, no issue:** every reported problem must cite recorded steps, screenshots or quotes
- Runs a full session for about **$0.01** on a small model
- **Stack:** Python · FastAPI · Playwright · Pydantic · SQLite

### 🚦 [Event Plan Optima](https://github.com/AnshumanDas001/EventPlanOptima) · [Live Demo](https://sweet-ganache-a1c701.netlify.app/)
Traffic congestion forecasting for Bengaluru Traffic Police, built on **8,173 real event records**. Interpretable ML models that run fully in the browser.
- **Stack:** JavaScript · Machine Learning

---

## 💼 Experience

- **Management Trainee, Technology @ ACT Fibernet** (Jan 2026 to now): production RAG, LLM serving, a two layer guardrails service (Llama Guard + fine tuned DistilBERT), and RBAC down to each vector collection
- **Summer Intern @ Texas Instruments** (May to Jul 2025): Python + Jenkins CI for hardware validation, test turnaround cut by **66%**

---

## 🏅 Achievements

- 🏆 **LeetCode Knight**, rating 1898 (top 4.42% globally), 600+ problems solved
- 🥇 **Flipkart GRiD 8**: top 5% of 30,000+ participants

---

## 📈 GitHub Stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=AnshumanDas001&theme=tokyonight" height="170" alt="GitHub Stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AnshumanDas001&theme=tokyonight" height="170" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=AnshumanDas001&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" width="100%" alt="Footer" />
