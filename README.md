# Hi, I'm Anshuman

AI engineer building production LLM systems: RAG, model serving, guardrails, agent safety, and cost-aware LLM routing.

Currently a **Management Trainee (Technology) at ACT Fibernet**, where I built a production RAG platform from scratch for 200 Network Operations Center engineers. It covers document ingestion, Qwen3 embeddings and generation, a two-layer guardrails service, and RBAC down to each vector collection. Serving it with vLLM and llama.cpp cut GPU memory 40% and took concurrent users from 2 to 20 on the same hardware.

## Featured Projects

**[AgentGuard](https://github.com/AnshumanDas001/AgentGuard)**: a safety monitor that checks every tool call an LLM agent proposes *before* it runs, then allows it, asks a human, or blocks it.
- Benchmarked regex rules, a fine-tuned DeBERTa classifier and LLM judges on 257 held-out actions.
- A cheap-to-strong judge cascade let the agent finish 94% of normal tasks with nobody to ask, and stopped all 50 sabotage attempts.
- On 196 MonitoringBench attacks, it caught 63.3% at a 1% false-positive rate (published GPT-5: 60.2%).

**[ThriftLLM](https://github.com/AnshumanDas001/llm-router)** · [Live Demo](https://thriftllm-582468287136.asia-south1.run.app/): an OpenAI-compatible LLM gateway that sends each prompt to the cheapest model likely to answer it correctly.
- Cut inference cost 82% versus a frontier model, with all 76 objectively graded answers correct.
- Checks cheap answers before escalating, catching 94% of wrong ones.

**[Synthetic User Swarm](https://github.com/AnshumanDas001/synthetic-user-swarm)**: launches 10 to 100 LLM-driven personas at a live website in parallel and turns where they struggle into a ranked list of usability issues. An issue is reported only when recorded screenshots and steps back it up. Built with FastAPI, Playwright and Pydantic.

**[Event Plan Optima](https://github.com/AnshumanDas001/EventPlanOptima)** · [Live Demo](https://sweet-ganache-a1c701.netlify.app/): traffic congestion forecasting for Bengaluru Traffic Police, built on 8,173 real event records. Its interpretable ML models run with no backend.

## Tech Stack

- **Languages:** Python, C++, JavaScript, SQL
- **AI / LLM:** RAG, AI agents, vLLM, llama.cpp, Llama Guard, Hugging Face Transformers, Sentence-Transformers, scikit-learn, LLM evaluation
- **Backend:** FastAPI, Flask, PostgreSQL, Redis, REST APIs, Microservices
- **DevOps:** Docker, Jenkins, CI/CD, Google Cloud Run, Linux

## Reach Me

[LinkedIn](https://linkedin.com/in/anshuman-das-875a9a282) · [Portfolio](https://anshumandas001.github.io) · dasanshuneel001@gmail.com · LeetCode Knight (1898, top 4.42%)
