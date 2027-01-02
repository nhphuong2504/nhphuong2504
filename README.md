![Phuong Nguyen · Applied AI](./header.svg)

I build ML systems that help people decide which listings need human review and which customers to contact. I also work on making LLM agents recover from crashes without repeating actions.

**M.S. in Computer Engineering** · Iowa State University · Expected May 2027<br/>
B.S. in Computer Science · Top 2% of graduating class · First place in Software Design competition<br/>
[LinkedIn](https://www.linkedin.com/in/nhphuong2504) · [Email](mailto:nhphuong@iastate.edu) · [Watch my customer retention demo](https://youtu.be/t083cHw5GV4)

## Applied AI in production

**Tractor Zoom · Data Scientist Intern** &nbsp; May – Aug 2026

- Increased the share of automated listing decisions from **9.5% to 80.5%** across roughly 76,000 listings a month. The text classifier reached **99.7% precision** on automatic rejections.
- Combined text with predictions from multiple equipment photos using DINOv3 and ViT. Accuracy across 15 equipment classes rose from **78.7% to 91.7%**.
- Automated model training, evaluation and promotion with MLflow, Databricks and GitHub Actions.

## Featured projects

### [Crash recovery for LLM agents](https://github.com/nhphuong2504/cs554-durable-agent)

What happens if an agent sends an email and crashes before recording success? I built a Python runtime that restores progress from checkpoints and a write-ahead log. Tools use idempotency keys to recognize repeated requests.

In local tests with a simulated LLM, the runtime recovered at **112 of 112 crash points** without duplicating an action. A retry baseline without keys produced 20 duplicates.

### [Customer retention assistant](https://github.com/nhphuong2504/AI-assistant-ver-2) · [Demo](https://youtu.be/t083cHw5GV4)

If a retailer can contact only 20% of active customers, whom should it prioritize? I combined predicted 90-day inactivity risk with recent spending and made the results available through a LangGraph assistant and FastAPI.

In a retrospective evaluation, the selected customers accounted for **54.1% of prior sales** among customers who later became inactive. Ranking by spending alone captured **34.8%**.

### [TreeBoost from scratch](https://github.com/nhphuong2504/gradient-boosting-machine)

I implemented regression trees and gradient boosting in NumPy to compare how squared, absolute and Huber losses respond to outliers. The repository includes experiments, plots and 30 tests.

### Evaluating LLM judges

When a judge scores the same answer twice, can the training signal change direction? In my [Health RL audit](https://github.com/nhphuong2504/health-rl-reward-audit), the reconstructed advantage changed sign in **267 of 1,181 comparisons**. [RewardScope](https://github.com/nhphuong2504/rewardscope) lets you replay those comparisons offline and check how closely a judge agrees with human preferences.

## Research and data quality

**Iowa State University · Research Assistant** &nbsp; Jun 2025 – Present

I found an **11% measurement bias** in a study of crops grown under solar panels. A filter that ignored treatment labels reduced the bias to **0.6%** and changed three conclusions before publication.

I also built the [solar telemetry pipeline](https://github.com/nhphuong2504/solar-telemetry-pipeline) behind quarterly reporting. It processes **19.25 million** power records and cuts reruns for unchanged months from 394 seconds to 24 seconds.

---

I play badminton and built [Tournova](https://tournova.app) to help organizers manage draws, court schedules and live scores. I also follow Arsenal and love sharing Vietnamese food.
