<div align="center">

### `Mo` - ML/data pipeline engineer

> I build ML data pipelines, distributed retrieval systems, and tools for running and evaluating AI agents.


[![Coffee](https://img.shields.io/badge/Powered_by-Coffee-6F4E37?style=flat-square&logo=buymeacoffee&logoColor=white)](#)
[![Coding](https://img.shields.io/badge/Always-Coding-00ADD8?style=flat-square&logo=visualstudiocode&logoColor=white)](#)
[![Focus](https://img.shields.io/badge/Focus-ML%20pipelines%20%2B%20Agent%20Evals-2E7D32?style=flat-square)](#)

</div>

---

### Recent work

- **Portfolio reporting.** I built a pipeline that extracts figures from fund managers’ statements. Reviewers can trace a figure to its original PDF page or spreadsheet cell before approving it.
- **Conversation memory.** I tested whether a prototype could answer questions from conversation notes, cite the supporting passage, and flag ambiguity when two contacts share a name.
- **Codebase walkthroughs.** I built a tool that turns a Git commit into an interview about design decisions. One AI agent asks follow-up questions, and another answers from a brief based on that version’s code and documentation.
- **Appointment alerts.** My monitor checks several offices for appointments on or before a chosen date and skips repeat alerts while a slot stays open.

<table>
<tr><td valign="top" width="55%">

### About

I build datasets from transaction logs and monitoring tools for industrial
telemetry. In my agent projects, a reviewer can trace a risk report back to
its tool calls, see which intake questions a caller declined, or check who
authorized a payment.

### Engineering focus

- Building labeled datasets from transaction streams and training classifiers on them
- Scoring agent reports against labeled cases and reviewing the tool calls behind each result
- Verifying partial reads from distributed storage with cached Merkle proofs

### Open to

Collaborations on:

- ML/NLP evaluation systems and agent observability
- dataset construction, feature engineering, and offline analysis pipelines
- retrieval, telemetry, and real-time ingestion infrastructure

</td><td valign="top" width="45%">

### Stack

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit--learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PyArrow](https://img.shields.io/badge/-PyArrow-4B8BBE?style=flat-square)
![Pydantic](https://img.shields.io/badge/-Pydantic-E92063?style=flat-square)
![Anthropic](https://img.shields.io/badge/-Anthropic-D97757?style=flat-square)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Twilio](https://img.shields.io/badge/-Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

### Stats

![GitHub stats](https://github-stats-extended.vercel.app/api?username=26dos&show_icons=true&theme=transparent&hide_border=true&hide_title=true&hide_rank=true)

</td></tr>
</table>

---

### Selected work

| Repo | Why it matters |
|------|------|
| [`AryaHack-Patient-Intake`](https://github.com/26dos/AryaHack-Patient-Intake) | Hackathon prototype that uses Twilio and Gemini to turn a pre-visit phone call into a structured mock patient chart |
| [`agent-payment-workflows`](https://github.com/26dos/agent-payment-workflows) | Sandbox for tracing a paid agent task from its spending mandate and price quote through escrow and dispute resolution |
| [`defi-risk-reasoner`](https://github.com/26dos/defi-risk-reasoner) | Tool-using LLM agent with structured risk reports, labeled eval cases, and scoring scripts |
| [`mev-pattern-miner`](https://github.com/26dos/mev-pattern-miner) | Event-stream mining pipeline that builds labeled parquet datasets and trains classifiers |
| [`token-risk-feature-store`](https://github.com/26dos/token-risk-feature-store) | Multi-source feature pipeline for token-level risk signals and offline analysis |
| [`industrial-telemetry-ingestion`](https://github.com/26dos/industrial-telemetry-ingestion) | Industrial telemetry ingestion and monitoring system using MQTT, Modbus, IEC 104, Express, and Vue |
| [`distributed-retrieval-pipeline`](https://github.com/26dos/distributed-retrieval-pipeline) | Distributed retrieval pipeline with schedulers, resolvers, workers, retries, and result aggregation |
| [`verified-retrieval-cache`](https://github.com/26dos/verified-retrieval-cache) | Caches Merkle proofs so clients can verify a byte range without downloading the full object again |
| [`verifiable-agent-memory`](https://github.com/26dos/verifiable-agent-memory) | Verifiable trace registry for AI agent decisions, with contracts plus a Python SDK |

### Demo gallery

| Repo | Demo artifact |
|------|------|
| [`AryaHack-Patient-Intake`](https://github.com/26dos/AryaHack-Patient-Intake#demo) | Front-desk dashboard screenshots showing call progress, captured fields, and missing intake details |
| [`agent-payment-workflows`](https://github.com/26dos/agent-payment-workflows/blob/master/docs/demo-walkthrough.md) | Desktop and mobile views of spending limits, escrow state, and the task event log |
| [`industrial-telemetry-ingestion`](https://github.com/26dos/industrial-telemetry-ingestion/blob/main/docs/demo-walkthrough.md) | MQTT/Modbus/IEC 104 telemetry flow, entity graph, and sample payload |
| [`defi-risk-reasoner`](https://github.com/26dos/defi-risk-reasoner/blob/main/docs/demo-walkthrough.md) | Tool-using LLM agent eval sequence, scoring flow, and sample metrics |
| [`mev-pattern-miner`](https://github.com/26dos/mev-pattern-miner/blob/main/docs/demo-walkthrough.md) | Blocks-to-parquet-to-classifier pipeline and detector metrics |
| [`token-risk-feature-store`](https://github.com/26dos/token-risk-feature-store/blob/main/docs/demo-walkthrough.md) | Source adapters, feature entities, parquet snapshots, and sample feature row |
| [`distributed-retrieval-pipeline`](https://github.com/26dos/distributed-retrieval-pipeline/blob/master/docs/demo-walkthrough.md) | Scheduler/resolver/worker sequence and sample retrieval result |
| [`verified-retrieval-cache`](https://github.com/26dos/verified-retrieval-cache/blob/master/docs/demo-walkthrough.md) | Merkle proof cache flow and sample window-path artifact |
| [`verifiable-agent-memory`](https://github.com/26dos/verifiable-agent-memory/blob/main/docs/demo-walkthrough.md) | Agent trace commitment sequence and verification result |

<details>
<summary>Activity over time</summary>

<br>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=26dos&theme=tokyo-night&hide_border=true&area=true" />

</details>

---

<sub>The opinions and code in these repos are mine alone. Most repos are prototype-grade; read each README before assuming production readiness.</sub>
