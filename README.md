# Course delivery report -- AI Engineering and MLOps Season 2

**17 December 2026**

I reviewed the course roadmaps, available class recordings and published labs to see what we have delivered and what remains. I counted a topic as delivered where I found evidence for the core activity in a recording or an exercise in that course’s lab catalog. I used coursework from the separate MLOps catalog as supporting practice.

## Delivery at a glance

| What I measured | AI Engineering | MLOps Season 2 |
| --- | ---: | ---: |
| Roadmap modules reviewed | 30 | 124 |
| Available class recordings or lesson pages | 22 recordings | 69 lesson pages |
| Published course lab cards | 29, including a capstone placeholder | 179, including a capstone placeholder |
| Topics in scope | 123 | 505 |
| Topics with core coverage | **16** (13.0%) | **36** (7.1%) |
| Topics still to cover | **107** | **469** |
| Open topics with partial coverage | 29 | 148 |
| Roadmap lab assignments with a published equivalent | 12 | 52 |
| Roadmap lab assignments still to cover | **87** | **251** |

The percentages measure roadmap topics with core coverage I could establish from the available evidence. A single lab can support several topics or match more than one planned assignment. A topic may be covered while its larger project assignment still needs delivery.

## AI Engineering

**What we delivered** -- Most of the observed teaching is in the framework and GPU foundations. We have PyTorch training and deployment demos, MiniTorch scalar autodiff, tensor storage and broadcasting, element-wise operations, CNN building, CUDA kernels and GPU memory. The S1 labs give practical work in tensors, autodiff, parallel computing, network training and basic model deployment.

**What we still need to deliver** -- We need the full tensor backward implementation, measured framework and CUDA optimization, Triton kernels and the MiniTorch GPU backend. The later stages still need dedicated implementations for tokenization, attention and complete transformers, language-model training and evaluation, KV cache and optimized serving, RAG and agents, and production deployment, observability, guardrails and CI/CD.

**Practical backlog** -- I kept 87 exact lab assignments in the detailed report. Early examples are **Lab 1.3: Gradient Testing Framework** and **Lab 2.3: Tensor Autodiff Integration**. I treated the standalone gradient fundamentals topic as a prerequisite and kept applying the chain rule in the autodiff implementation.

[AI Engineering module-by-module report](Poridhi%20AI%20Engineering%20Course%20Coverage%20and%20Gap%20Report.md)

## MLOps Season 2

**What we delivered** -- The Season 2 labs cover core activities in MLflow tracking and model registry, Feast, FastAPI inference, GitHub Actions, Docker, AWS networking, batch and streaming pipelines, Spark feature engineering, Airflow orchestration and API monitoring. The available lab work also includes Locust load tests and blue-green rollback. I credited these activities when the recordings alone did not establish coverage.

**What we still need to deliver** -- We need the complete fraud and anomaly pipelines, including Kafka schema and monitoring, streaming feature updates, serving and drift-triggered retraining. We also need course-specific Kubernetes and EKS work, Kubeflow, distributed Ray workloads, production recommender and CV pipelines, optimized model serving, production RAG and LLM serving, time-series deployment, and the enterprise capstone. The other MLOps catalog has reusable Kubernetes, Ray and LoRA exercises.

**Practical backlog** -- I kept 251 exact lab assignments in the detailed report. Examples are **Lab 3.4: Feature Freshness Monitoring**, **Lab 21.3: Schema Registry Setup**, and **Lab 48.1: Build CI/CD Pipeline Deploying New Model Version to EKS with Rollback on SLO Violation**. I excluded one prerequisite topic and the DVC-specific work. General data versioning and Git LFS are in scope.

[MLOps Season 2 module-by-module report](Poridhi%20MLOps%20Season%202%20Course%20Coverage%20and%20Gap%20Report.md)

## Cross-cutting material and evidence gaps

- **AI Engineering** -- The PyTorch refresher, transfer learning and TensorCode demos support several roadmap modules. The S1 catalog also lists an Episode 1 capstone placeholder. I sampled 77 positions across all 22 recordings and reviewed 29 lab detail pages with a shared overview.
- **MLOps Season 2** -- ML System Design and Container Networking have lessons outside the expanded roadmap module list. I checked all 30 official lab groups and opened 25 selected lab detail pages. Playback evidence comes from three lesson pages. I used the available titles for the other 66 pages and kept those leads separate from observed delivery.
- **Canary practice** -- The Season 2 canary lab card names canary deployment and the detail description covers Docker restart policies. I left the canary assignments in the backlog.

## Source reports

[AI Engineering class evidence](Poridhi%20AI%20Engineering%20Class%20Recordings%20Report.md) · [AI Engineering lab inventory](Poridhi%20AI%20Engineering%20S1%20Lab%20Coverage.md) · [MLOps class evidence](Poridhi%20MLOps%20Season%202%20Class%20Recordings%20Report.md) · [MLOps Season 2 lab inventory](Poridhi%20MLOps%20Season%202%20Lab%20Coverage.md)
