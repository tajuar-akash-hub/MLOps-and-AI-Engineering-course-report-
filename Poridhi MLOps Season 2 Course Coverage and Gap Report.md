# Poridhi MLOps Season 2 -- Course coverage and gaps

**Coverage review updated 17 December 2026**

**What I reviewed** -- I counted 15 stages, 124 expanded roadmap modules, 511 topic entries and 307 planned lab groups. I used the expanded module cards for the count. Poridhi’s roadmap header displays 88 modules. [Poridhi course page](https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/0)

**Prerequisites I excluded** -- I removed one topic entry on basic model architectures. I treated basic data transformation, basic CV/NLP architecture knowledge and model training, Linux, WSL2, and Git/GitHub as prerequisites. I kept topics that apply those skills to MLOps workflows and infrastructure.

**DVC scope** -- Following the course guidance I received, I removed 5 DVC-specific topics and 4 DVC-specific lab assignments from the gap report. Tool-independent data versioning and Git LFS remain in scope. I reviewed **505 topics** and **303 planned labs** after these exclusions.

**What we delivered in labs** -- I matched **36 topics** to a core activity in the Season 2 labs and found partial coverage for **148 topics**. I linked the named exercises beside each topic and used the separate catalog for supporting practice.

**What we still need to deliver** -- I found core course coverage for **36 topics**. The remaining **469 topics** are listed by name under their modules. For **148** of those, a Season 2 lab or a sampled recording covers part of the topic. The other **321** still need course evidence for the core activity.

**What I found in Classes** -- The sidebar lists 69 lesson pages and 25 lab links across 21 sections. 18 roadmap modules have a dedicated lesson section. CI/CD for ML Services has a lab-only section. I used playback samples from three lessons. One topic has core coverage in the footage and three have partial coverage. I found related lesson titles for 29 additional topics.

**Labs still to cover** -- I found published Season 2 equivalents for **52 roadmap lab assignments**. I listed the remaining **251** by exact number and title. Among them, **109** have partial Season 2 practice, **49** have practice in the related catalog, and **93** have no match I found.

[Full syllabus](Poridhi%20MLOps%20Season%202%20Full%20Syllabus.md) · [Class recordings and lab links](Poridhi%20MLOps%20Season%202%20Class%20Recordings%20Report.md) · [Lab coverage inventory](Poridhi%20MLOps%20Season%202%20Lab%20Coverage.md)

## Coverage legend

- **Covered in Season 2 labs** -- I found a named activity that matches the core roadmap topic. **Partly covered in Season 2 labs** means the activity covers a narrower component or a different application. Examples from the separate catalog can help with the remaining work.
- **Observed in video** -- A sample shows the core topic. **Partial video evidence** covers a component or a different application. **Related lesson title** is a lead. **No topic-specific class evidence** means the samples and titles I reviewed gave me no direct lead.
- **Delivered equivalent in Season 2** -- I found the same core assignment in the official catalog. A topic can be delivered through a lab while a larger, project-specific assignment still needs work.
- **Lab sources** -- I checked all 179 cards across 30 official groups and opened 25 selected detail pages. I used named activities and their available descriptions for these matches. Most individual pages I sampled shared a generic overview. [Official Season 2 lab catalog](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4>) · [Related MLOps With Cloud catalog](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec>)

## Coverage by stage

| Stage | Modules | Topics reviewed | Covered in labs | Partly covered in labs | Core coverage in labs or video | Topics still to cover | Planned labs still to cover |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1. MLOps & Cloud Foundations | 6 | 23 | 6 | 14 | 6 | 17 | 13 |
| 2. AWS Cloud Infrastructure for ML | 6 | 25 | 3 | 7 | 3 | 22 | 20 |
| 3. Docker & Containerization for MLOps | 7 | 34 | 7 | 15 | 7 | 27 | 20 |
| 4. Data Engineering for MLOps (Kafka, Spark, Batch & Streaming Pipelines, Data Quality) | 7 | 39 | 5 | 16 | 5 | 34 | 17 |
| 5. Fraud Detection Pipeline on AWS (End-to-End Real-Time ML Pipeline) | 14 | 54 | 6 | 23 | 6 | 48 | 39 |
| 6. Kubernetes for MLOps (Poridhi k8s Cluster, EKS) | 8 | 31 | 0 | 6 | 0 | 31 | 9 |
| 7. Kubeflow Pipelines for End-to-End Orchestration on Kubernetes | 9 | 36 | 0 | 5 | 0 | 36 | 9 |
| 8. Distributed Computing for ML with Ray | 9 | 34 | 0 | 0 | 0 | 34 | 9 |
| 9. Building a Scalable Recommender System Pipeline | 9 | 31 | 1 | 8 | 1 | 30 | 9 |
| 10. Deep Learning Pipelines & Model Serving | 8 | 39 | 6 | 7 | 6 | 33 | 6 |
| 11. Anomaly Detection in Production | 15 | 61 | 2 | 27 | 2 | 59 | 22 |
| 12. Computer Vision Pipeline with Distributed Training & Deployment | 9 | 30 | 0 | 6 | 0 | 30 | 9 |
| 13. NLP & LLM Engineering at Scale | 7 | 28 | 0 | 1 | 0 | 28 | 28 |
| 14. Time Series Prediction Pipeline in Edge Deployment | 4 | 16 | 0 | 6 | 0 | 16 | 16 |
| 15. Advanced Operational MLOps Practices | 6 | 24 | 0 | 7 | 0 | 24 | 25 |
| **Total** | 124 | 505 | 36 | 148 | 36 | 469 | 251 |

## Gaps I found across the course

- **Foundations and AWS** -- I found MLflow tracking, Feast, VPC design, and FastAPI serving labs. The evidence leaves gaps in Git LFS, feature freshness, API rate limiting, model promotion, AWS IAM, private endpoints and cost controls.
- **Containers and data engineering** -- I found Docker, Compose, Kafka, Spark and Airflow practice. GPU container setup, Kafka schema and monitoring, Spark on AWS, and end-to-end streaming feature and data quality work still need coverage.
- **Projects and Kubernetes** -- I found practice for individual steps in the fraud pipeline and for Kubernetes networking, rollout, scaling and observability. The full streaming scoring and retraining flow, EKS-specific deployment and GPU scheduling remain gaps.
- **Advanced projects** -- I found Ray cluster and training exercises, Ray monitoring and LoRA fine-tuning. Kubeflow, production RAG, optimized GPU inference, the full recommender and CV stacks, time-series deployment and the enterprise capstone still need dedicated coverage.

## Stage 1 -- MLOps & Cloud Foundations

### Module 1 -- Experiment Tracking & Model Metadata Management (MLflow)

I found 3 lesson pages and 0 lab links in the dedicated Classes section.

**What we delivered**

- **Logging metrics, parameters, and artifacts**
  - **Covered in Season 2 labs** -- Logging model parameters, metrics and artifacts to MLflow.
  - [Deployment of a Model Training Pipeline and Tracking System with MLflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>) · [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>)
  - **Observed in video** -- The code logs parameters, MSE, and a model-summary artifact in one run. [Class-2 Experiment Tracking with MLFlow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/2>)

**Topics still to cover**

- **MLflow components: tracking, registry, models, projects**
  - **Partly covered in Season 2 labs** -- Tracking, artifacts and model registry. MLflow Projects needs separate coverage.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)
  - **Partial video evidence** -- Experiment tracking and the run interface are visible. A complete component walkthrough remains open. [Class-2 Experiment Tracking with MLFlow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/2>)
- **Deploy MLflow on AWS EC2 with RDS (Postgres) and S3 artifact storage**
  - **Partly covered in Season 2 labs** -- EC2 registry deployment and PostgreSQL/S3 tracking practice. The exact RDS configuration is unverified.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Deploying MLflow for Model Registry on an EC2 instance](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd136cd410bebefcab73>)
- **Authentication and TLS setup with Nginx reverse proxy**
- **Integrating MLflow with scikit-learn, PyTorch, TensorFlow**
  - **Partly covered in Season 2 labs** -- Tracking examples for conventional ML. PyTorch and TensorFlow integration is unverified.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 1.1: MLflow Server Setup on AWS EC2 -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
- **Practice in the related catalog** -- Lab 1.2: RDS and S3 Backend Configuration -- [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>)
- **Practice in the related catalog** -- Lab 1.3: Nginx Reverse Proxy with TLS -- [Deploy Nginx in EC2 using systemd](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67c323fc8dacb1079926730b/67c70d41063fea2dfafbac3a>)
- **Partly covered by a Season 2 lab** -- Lab 1.4: Experiment Logging with Multiple Frameworks -- [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)

**Labs still to cover**

- Lab 1.1: MLflow Server Setup on AWS EC2
- Lab 1.2: RDS and S3 Backend Configuration
- Lab 1.3: Nginx Reverse Proxy with TLS
- Lab 1.4: Experiment Logging with Multiple Frameworks

### Module 2 -- Data & Pipeline Versioning (DVC, git-lfs)

I found 12 lesson pages and 0 lab links in the dedicated Classes section.

**Topics still to cover**

- **Versioning datasets alongside code**
  - **Partly covered in Season 2 labs** -- Data versioning is covered in a deep learning lab. The workflow for versioning datasets alongside source code is unverified.
  - [Data Dependencies and Versioning for DL](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f>)
- **Git LFS for large file handling**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 2.2: Dataset Versioning Workflow -- [Data Dependencies and Versioning for DL](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101fe58c2d39b4479abd0a/6b101fe58c2d39b4479abd16>)
- **No matching lab found in either reviewed catalog** -- Lab 2.3: Git LFS Setup for Large Files

**Labs still to cover**

- Lab 2.2: Dataset Versioning Workflow
- Lab 2.3: Git LFS Setup for Large Files

### Module 3 -- Feature Stores & Databases (Feast, Redis, Postgres)

I found 4 lesson pages and 1 lab link in the dedicated Classes section.

**What we delivered**

- **Feature store fundamentals: entities, feature views, materialization**
  - **Covered in Season 2 labs** -- Feature entities, registration, data retrieval and online materialization.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
  - **Related lesson title** -- The title names a Feast overview. Its coverage of entities, feature views, and materialization needs confirmation. [Overview of an Open Source Feature Store-Feast {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/3>)

**Topics still to cover**

- **Deploy Feast with S3 offline store and Redis online store on AWS**
  - **Partly covered in Season 2 labs** -- AWS Feast deployment and local offline/online store practice. The exact S3 and Redis combination is unverified.
  - [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Freshness metrics and monitoring feature health**
- **Online/offline feature consistency**
  - **Partly covered in Season 2 labs** -- The same feature definitions feed training and inference. Explicit point-in-time or parity tests are unverified.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
  - **Related lesson title** -- The title names batch, online, and streaming prediction. Store consistency needs confirmation. [Types of Prediction Services-Batch-Online-Streaming {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/0>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 3.1: Feast Installation and Configuration -- [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Partly covered by a Season 2 lab** -- Lab 3.2: S3 Offline Store Setup -- [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>)
- **Partly covered by a Season 2 lab** -- Lab 3.3: Redis Online Store Configuration -- [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>)
- **Practice in the related catalog** -- Lab 3.4: Feature Freshness Monitoring -- [Introduction to Feast](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9a3a1b4ad99ed2a46b28>)

**Labs still to cover**

- Lab 3.2: S3 Offline Store Setup
- Lab 3.3: Redis Online Store Configuration
- Lab 3.4: Feature Freshness Monitoring

### Module 4 -- API Development with FastAPI for Model Serving

I found 9 lesson pages and 7 lab links in the dedicated Classes section.

**What we delivered**

- **Designing inference APIs for ML models**
  - **Covered in Season 2 labs** -- Building a FastAPI inference service.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
  - **Related lesson title** -- The lesson title names API endpoint construction. Inference-specific design is also represented by linked FastAPI exercises. [3. API Endpoints and Building Your First API](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/10>)
- **Loading and serving MLflow-registered models in FastAPI**
  - **Covered in Season 2 labs** -- Deploying a model from the MLflow Model Registry through FastAPI.
  - [Deploying a ML Model from MLflow Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69a1dff26ca8bb65731ae99f>) · [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
- **Instrumentation with Prometheus metrics endpoints**
  - **Covered in Season 2 labs** -- FastAPI metrics collection with Prometheus.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [FastAPI Observability](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/683995ee3496c0a4989f6f79>)

**Topics still to cover**

- **Securing endpoints with API keys and rate limiting**
  - **Partly covered in Season 2 labs** -- JWT and gateway authentication practice. API keys and rate limiting need separate evidence.
  - [JWT Authentication with FastAPI and PostgreSQL](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>) · [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - **Related lesson title** -- JWT authentication is named. API keys and rate limiting are separate requirements. [4.5 JWT AUTH WITH FASTAPI AND POSTGRESQL](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/15>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 4.1: FastAPI Project Setup -- [FastAPI Fundamentals: Building and Validating APIs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/690a48491696b9c20a1626c1>)
- **Delivered equivalent in Season 2** -- Lab 4.2: MLflow Model Integration -- [Serving an ML Model from MLflow Model Registry with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd>)
- **Delivered equivalent in Season 2** -- Lab 4.3: API Security Implementation -- [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Delivered equivalent in Season 2** -- Lab 4.4: Prometheus Metrics Integration -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Labs still to cover**

I found equivalents for the planned labs in this module.

### Module 5 -- CI/CD for ML Services

I found 0 lesson pages and 1 lab link in the dedicated Classes section.

**What we delivered**

- **GitHub Actions workflows for ML model CI**
  - **Covered in Season 2 labs** -- GitHub Actions workflows for ML service CI/CD.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>) · [Introduction to GitHub Actions](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)

**Topics still to cover**

- **Docker build & push to AWS ECR**
  - **Partly covered in Season 2 labs** -- Dockerized service deployment and CI/CD. AWS ECR push is unverified.
  - [Dockerizing & Deploying ML Microservices in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>) · [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
- **Canary and blue/green deployment strategies overview**
  - **Partly covered in Season 2 labs** -- The blue-green lab covers rollback with NGINX. I still need a canary exercise whose guide shows the canary workflow.
  - [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)
- **Connecting CI/CD with MLFlow model promotion**
  - **Partly covered in Season 2 labs** -- The registry and the CI/CD pipeline are covered individually. A promotion trigger connecting them is unverified.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 5.1: GitHub Actions Workflow Setup -- [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
- **Partly covered by a Season 2 lab** -- Lab 5.2: Docker Build and ECR Push -- [GitHub Actions with Docker and Nginx](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)
- **Delivered equivalent in Season 2** -- Lab 5.3: Deployment Strategy Implementation -- [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)
- **Partly covered by a Season 2 lab** -- Lab 5.4: MLflow Model Promotion Pipeline -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)

**Labs still to cover**

- Lab 5.2: Docker Build and ECR Push
- Lab 5.4: MLflow Model Promotion Pipeline

### Module 6 -- Monitoring & Observability for ML Systems

I found 1 lesson page and 2 lab links in the dedicated Classes section.

**Topics still to cover**

- **Metrics: infra, application, model**
  - **Partly covered in Season 2 labs** -- Infrastructure, application and drift metrics have separate practice. An integrated three-layer exercise is unverified.
  - [Prometheus Monitoring with Node Exporter](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>)
  - **Related lesson title** -- Monitoring and observability are named. The metric types still need content confirmation. [Class 1 - Monitoring & Observability](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/5/2>)
- **Deploy Prometheus & Grafana on AWS EC2**
  - **Partly covered in Season 2 labs** -- AWS monitoring and a separate Prometheus/Grafana exercise. The exact deployment of both tools on EC2 is unverified.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [Deploying a FastAPI App with Monitoring on AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/67d55c758dacb1079927dae6>)
- **Dashboarding model accuracy, latency, drift indicators**
  - **Partly covered in Season 2 labs** -- Drift indicators and API instrumentation are covered. A joint model accuracy, latency, and drift dashboard is unverified.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>) · [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Alerting with Alertmanager + SNS**
  - **Partly covered in Season 2 labs** -- Alertmanager installation and configuration. SNS integration is unverified.
  - [Installation of Alertmanager](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Alertmanager Configuration](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 6.1: Prometheus Deployment on EC2 -- [Monitoring EC2 Instances](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Delivered equivalent in Season 2** -- Lab 6.2: Grafana Dashboard Creation -- [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)
- **Partly covered by a Season 2 lab** -- Lab 6.3: Model Metrics Configuration -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
- **Partly covered by a Season 2 lab** -- Lab 6.4: Alertmanager and SNS Integration -- [Alertmanager Configuration](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)

**Labs still to cover**

- Lab 6.3: Model Metrics Configuration
- Lab 6.4: Alertmanager and SNS Integration

## Stage 2 -- AWS Cloud Infrastructure for ML

### Module 7 -- AWS Fundamentals for MLOps

I found 1 lesson page and 0 lab links in the dedicated Classes section.

**Topics still to cover**

- **AWS global infrastructure overview**
  - **Related lesson title** -- AWS fundamentals are listed. Global infrastructure details still need confirmation. [Episode2-AWS Fundamentals for MLOps](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/7/0>)
- **Regions, AZs, VPC basics**
  - **Partly covered in Season 2 labs** -- VPCs and subnets. The wider regions/AZ overview is unverified from lab evidence alone.
  - [Launch An Ec2 Instance In A Virtual Private Cloud (vpc)](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a97>) · [VPC with Public and Private Subnets, Route Tables, IGW, and NAT Gateway](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151196>)
  - **Related lesson title** -- VPC design is named. Regions and availability zones still need confirmation. [Designing and Defining a Virtual Private Cloud](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/0>)
- **IAM essentials (users, roles, policies, least privilege)**
- **Cost guardrails: Budgets, billing alerts, tagging strategies**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 7.1: AWS Account Setup and Configuration
- **Delivered equivalent in Season 2** -- Lab 7.2: VPC and Networking Basics -- [VPC with Public and Private Subnets, Route Tables, IGW, and NAT Gateway](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151196>)
- **No matching lab found in either reviewed catalog** -- Lab 7.3: IAM Policy Configuration
- **No matching lab found in either reviewed catalog** -- Lab 7.4: Cost Management Setup

**Labs still to cover**

- Lab 7.1: AWS Account Setup and Configuration
- Lab 7.3: IAM Policy Configuration
- Lab 7.4: Cost Management Setup

### Module 8 -- Compute & Storage for ML

I found 1 lesson page and 0 lab links in the dedicated Classes section.

**Topics still to cover**

- **EC2 instance types for ML workloads**
  - **Related lesson title** -- Compute and storage is a broad course-page listing. EC2 instance selection needs confirmation. [Episode2-Compute & Storage for ML](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/8/0>)
- **Configuring S3 buckets for ML data and artifacts**
  - **Partly covered in Season 2 labs** -- S3 integration for Airflow and MLflow artifacts. Bucket provisioning and data policy scope is unverified.
  - [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
  - Related catalog: [Market Value Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9b2c1b4ad99ed2a46b5e>)
- **S3 lifecycle policies & storage classes**
- **Using RDS (Postgres/MySQL) for ML metadata**
  - **Partly covered in Season 2 labs** -- PostgreSQL-backed MLflow tracking and registry deployment on EC2. Managed RDS use is unverified.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Deploying MLflow for Model Registry on an EC2 instance](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd136cd410bebefcab73>)
  - **Related lesson title** -- The class lists MySQL on EC2. RDS for model metadata remains open. [Deploying MySQL on EC2 Using Systemd -Lab-05 Part 1](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/12>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 8.1: EC2 Instance Selection and Setup -- [Launch An Ec2 Instance In A Virtual Private Cloud (vpc)](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a97>)
- **Partly covered by a Season 2 lab** -- Lab 8.2: S3 Bucket Configuration for ML -- [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **No matching lab found in either reviewed catalog** -- Lab 8.3: S3 Lifecycle Policies
- **Practice in the related catalog** -- Lab 8.4: RDS Setup for ML Metadata -- [Automated EC2 Deployment & PostgreSQL Management](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6822dd757915725355197cea/682434f593837864023a674b>)

**Labs still to cover**

- Lab 8.1: EC2 Instance Selection and Setup
- Lab 8.2: S3 Bucket Configuration for ML
- Lab 8.3: S3 Lifecycle Policies
- Lab 8.4: RDS Setup for ML Metadata

### Module 9 -- Networking for ML Systems

I found 12 lesson pages and 9 lab links in the dedicated Classes section.

**What we delivered**

- **VPC design for ML workloads**
  - **Covered in Season 2 labs** -- VPC design and deployment, including a three-tier network.
  - [VPC with Public and Private Subnets, Route Tables, IGW, and NAT Gateway](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151196>) · [Building a Three-Tier Network VPC](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93>)
  - **Related lesson title** -- The lesson explicitly names VPC design. [Designing and Defining a Virtual Private Cloud](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/0>)
- **Subnets (public vs private), route tables, NAT gateways**
  - **Covered in Season 2 labs** -- Public/private subnets, route tables, internet and NAT gateways.
  - [VPC with Public and Private Subnets, Route Tables, IGW, and NAT Gateway](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151196>)
  - **Related lesson title** -- Public/private subnets and a separate gateway/routing lesson are listed. NAT also appears in an attached IaC lab. [Public and Private Subnets](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/2>)

**Topics still to cover**

- **Security groups and NACLs**
  - **Partly covered in Season 2 labs** -- Secure VPC and security group practice. NACL scope is unverified.
  - [Creating and Configuring a Secure AWS VPC](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a9b>)
  - **Related lesson title** -- The title describes a secure VPC. Security-group and NACL treatment needs confirmation. [Creating and Configuring a Secure AWS VPC -Lab-03](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/8>)
- **PrivateLink and VPC endpoints for secure AWS service access**

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 9.1: VPC Architecture for ML -- [Building a Three-Tier Network VPC from Scratch in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93>)
- **Delivered equivalent in Season 2** -- Lab 9.2: Subnet and Routing Configuration -- [VPC with Public and Private Subnets, Route Tables, IGW, and NAT Gateway](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151196>)
- **Partly covered by a Season 2 lab** -- Lab 9.3: Security Groups and NACLs -- [Creating and Configuring a Secure AWS VPC](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a9b>)
- **No matching lab found in either reviewed catalog** -- Lab 9.4: VPC Endpoints Setup

**Labs still to cover**

- Lab 9.3: Security Groups and NACLs
- Lab 9.4: VPC Endpoints Setup

### Module 10 -- Load Balancing, Scaling & Reliability

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Elastic Load Balancing (ALB/NLB) for ML APIs**
  - **Partly covered in Season 2 labs** -- Layer 4 and Layer 7 load-balancing patterns with NGINX. AWS ALB and NLB are unverified.
  - [Background: Scaling FastAPI with Nginx Load Balancing](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Nginx Layer 4 Load Balancing To Kubernetes Worker Nodes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e32>) · [Installation of K3s and Nginx layer 7 load balancing on React-flask Application](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e34>)
- **Auto Scaling Groups for serving workloads**
- **Scaling policies for latency, CPU, or custom metrics**
  - **Related practice from the other catalog** -- Kubernetes deployment autoscaling. AWS policy types and latency/custom metrics are unverified.
  - Related catalog: Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))
- **High availability patterns in AWS**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 10.1: Load Balancer Configuration -- [Background: Scaling FastAPI with Nginx Load Balancing](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Practice in the related catalog** -- Lab 10.2: Auto Scaling Group Setup -- Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))
- **Partly covered by a Season 2 lab** -- Lab 10.3: Custom Scaling Policies -- [Deploying a Scalable ML Model Serving Application with FastAPI on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Partly covered by a Season 2 lab** -- Lab 10.4: High Availability Implementation -- [Building a Three-Tier Network VPC from Scratch in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93>)

**Labs still to cover**

- Lab 10.1: Load Balancer Configuration
- Lab 10.2: Auto Scaling Group Setup
- Lab 10.3: Custom Scaling Policies
- Lab 10.4: High Availability Implementation

### Module 11 -- Infrastructure as Code for AWS

I found 1 lesson page and 5 lab links in the dedicated Classes section.

**What we delivered**

- **CI/CD for IaC**
  - **Covered in Season 2 labs** -- Automated infrastructure provisioning and GitHub Actions.
  - [AWS Infrastructure with GitHub Actions and SSH Access](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a15119c>)
  - Related catalog: [AUTOMATED DEPLOYMENT OF K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2e>)

**Topics still to cover**

- **Terraform & Pulumi basics for AWS infra**
  - **Partly covered in Season 2 labs** -- Pulumi-based AWS provisioning. Terraform practice is unverified.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
  - Related catalog: [AUTOMATED DEPLOYMENT OF K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2e>)
  - **Related lesson title** -- AWS IaC is named. Specific Terraform and Pulumi workflows need confirmation. [Infrastructure as Code for AWS](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/11/0>)
- **Modular infrastructure patterns**
  - **Partly covered in Season 2 labs** -- Network and cluster provisioning patterns. Reusable IaC module design is unverified.
  - [VPC with Public and Private Subnets, Route Tables, IGW, and NAT Gateway](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151196>)
  - Related catalog: [AUTOMATED DEPLOYMENT OF K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2e>)
- **Using variables, workspaces, and state management**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 11.1: Terraform/Pulumi Setup -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
- **Partly covered by a Season 2 lab** -- Lab 11.2: Modular Infrastructure Patterns -- [AWS Infrastructure with GitHub Actions and SSH Access](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a15119c>)
- **No matching lab found in either reviewed catalog** -- Lab 11.3: State Management Configuration
- **Delivered equivalent in Season 2** -- Lab 11.4: CI/CD for Infrastructure -- [AWS Infrastructure with GitHub Actions and SSH Access](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a15119c>)

**Labs still to cover**

- Lab 11.1: Terraform/Pulumi Setup
- Lab 11.2: Modular Infrastructure Patterns
- Lab 11.3: State Management Configuration

### Module 12 -- Security, Compliance & Cost Optimization

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Encrypting data in transit & at rest (KMS, ACM)**
- **WAF & Shield for API security**
- **GuardDuty for threat detection**
- **Cost optimization strategies for EC2, S3, RDS**
- **Instance right-sizing & Spot Instances**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 12.1: KMS and ACM Configuration
- **No matching lab found in either reviewed catalog** -- Lab 12.2: WAF and Shield Setup
- **No matching lab found in either reviewed catalog** -- Lab 12.3: GuardDuty Implementation
- **No matching lab found in either reviewed catalog** -- Lab 12.4: Cost Optimization Strategies

**Labs still to cover**

- Lab 12.1: KMS and ACM Configuration
- Lab 12.2: WAF and Shield Setup
- Lab 12.3: GuardDuty Implementation
- Lab 12.4: Cost Optimization Strategies

## Stage 3 -- Docker & Containerization for MLOps

### Module 13 -- Docker Fundamentals for ML Workloads

I found 2 lesson pages and 0 lab links in the dedicated Classes section.

**What we delivered**

- **What is containerization and why it matters in MLOps**
  - **Covered in Season 2 labs** -- Containerizing MLflow and a model-serving API.
  - [Understanding Docker Architecture in ML Context](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>) · [Running an ML Model Serving API in a Docker Container](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>) · [Deploying a Machine Learning Model with FastAPI and Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d88641cd3b1c7d03416f3>)
  - **Related lesson title** -- The title explicitly connects Docker and MLOps. [Class 1 - Docker for MLOps](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/13/0>)
- **Installing and configuring Docker for development**
  - **Covered in Season 2 labs** -- Docker setup and image creation workflow.
  - [Create own Docker image](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
- **Understanding images, containers, layers, and registries**
  - **Covered in Season 2 labs** -- Pulling from a registry, running a container, and inspecting image layers and digests.
  - [Understanding Docker Architecture in ML Context](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>) · [Docker Search Command](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>) · [Docker image layer sharing and digest](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
  - Related catalog: [Running an NGINX Web Server in a Docker Container](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675ff1d7b4d4aa86d4812f7e/675ff2a5b4d4aa86d4812fa7>)
  - **Related lesson title** -- Docker architecture, images, layers, and registries are named. [Docker Architecture, Images, Layers, Registries](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/16/0>)

**Topics still to cover**

- **Comparing VMs and containers (pros, cons, resource usage)**
- **The role of containerization in reproducible ML experiments**
  - **Partly covered in Season 2 labs** -- The course catalog has environment setup and container fundamentals. The Docker and MLflow exercises in the related catalog show the tracking workflow.
  - [DL Environment Setup and Reproducibility](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101fe58c2d39b4479abd0a/6b101fe58c2d39b4479abd0e>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>) · [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 13.1: Docker Installation and Configuration -- [Create own Docker image](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
- **Partly covered by a Season 2 lab** -- Lab 13.2: Container vs VM Comparison -- [Understanding Docker Architecture in ML Context](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
- **Delivered equivalent in Season 2** -- Lab 13.3: Image and Container Management -- [Create own Docker image](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
- **Partly covered by a Season 2 lab** -- Lab 13.4: Reproducible ML Environment Setup -- [DL Environment Setup and Reproducibility](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101fe58c2d39b4479abd0a/6b101fe58c2d39b4479abd0e>)

**Labs still to cover**

- Lab 13.2: Container vs VM Comparison
- Lab 13.4: Reproducible ML Environment Setup

### Module 14 -- Writing Dockerfiles for ML Applications

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Multi-stage builds to reduce image size**
  - **Covered in Season 2 labs** -- Multi-stage Docker builds. The worked examples use Node.js.
  - [Multi-stage Builds with a Simple Node.js App](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbfa24994036527969ee>) · [Containerize a Single-Container App](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbfa24994036527969ee>)
  - **Related lesson title** -- Multi-stage builds are explicitly named in a different sidebar section. [Docker Networking, Multi Stage Builds, Compose - Part 1](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/18/0>)

**Topics still to cover**

- **Best practices for structuring Dockerfiles for Python/ML projects**
  - **Partly covered in Season 2 labs** -- The course catalog shows running an ML API in Docker. The related labs show packaging Python ML services. I still need coverage of the roadmap Dockerfile practices.
  - [Running an ML Model Serving API in a Docker Container](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>) · [Deploying a Machine Learning Model with FastAPI and Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d88641cd3b1c7d03416f3>)
- **Managing Python dependencies with pip, poetry, or conda in containers**
  - **Related practice from the other catalog** -- Python dependencies in a container. Poetry and Conda are unverified.
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)
- **Using .dockerignore to reduce build context size**
- **Incorporating system-level dependencies (OpenCV, CUDA libraries, etc.)**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 14.1: ML Dockerfile Best Practices -- [Running an ML Model Serving API in a Docker Container](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
- **Delivered equivalent in Season 2** -- Lab 14.2: Multi-Stage Build Implementation -- [Multi-stage Builds with a Simple Node.js App](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbfa24994036527969ee>)
- **Partly covered by a Season 2 lab** -- Lab 14.3: Dependency Management Strategies -- [Running an ML Model Serving API in a Docker Container](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
- **No matching lab found in either reviewed catalog** -- Lab 14.4: System Dependencies Integration

**Labs still to cover**

- Lab 14.1: ML Dockerfile Best Practices
- Lab 14.3: Dependency Management Strategies
- Lab 14.4: System Dependencies Integration

### Module 15 -- Containerizing ML APIs and Batch Jobs

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Packaging a FastAPI model-serving service into a container**
  - **Covered in Season 2 labs** -- Packaging and deploying FastAPI model serving with Docker.
  - [Deploying FastAPI ML Model on an EC2 Instance with Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69163402ef33274791595788>)
  - Related catalog: [Deploying a Machine Learning Model with FastAPI and Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d88641cd3b1c7d03416f3>)

**Topics still to cover**

- **Building containers for data preprocessing and ETL jobs**
- **Entrypoints and CMD for batch processing containers**
  - **Partly covered in Season 2 labs** -- Docker ENTRYPOINT practice. Application to an ML batch job is unverified.
  - [Create and Commit an Ubuntu Container with Git Installed](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbe924994036527969ce>)
- **Passing environment variables and secrets securely**
  - **Partly covered in Season 2 labs** -- Environment variables and Kubernetes Secrets are shown separately. Secure secrets in the Docker batch workflow are unverified.
  - [Containerize a Single-Container App](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbfa24994036527969ee>)
  - Related catalog: [Create a Secret in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e56>)
- **Performance considerations (CPU pinning, memory limits, caching layers)**
  - **Partly covered in Season 2 labs** -- Image layer and size management. CPU pinning and runtime memory controls are unverified.
  - [Exploring Docker Image Layers and Size Management](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbe924994036527969ce>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 15.1: FastAPI Service Containerization -- [Deploying FastAPI ML Model on an EC2 Instance with Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69163402ef33274791595788>)
- **Partly covered by a Season 2 lab** -- Lab 15.2: Batch Job Container Setup -- [The Lifecycle of an ML Training Container](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
- **Partly covered by a Season 2 lab** -- Lab 15.3: Environment Variables and Secrets -- [Containerize a Single-Container App](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbfa24994036527969ee>)
- **Partly covered by a Season 2 lab** -- Lab 15.4: Performance Optimization -- [Exploring Docker Image Layers and Size Management](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbe924994036527969ce>)

**Labs still to cover**

- Lab 15.2: Batch Job Container Setup
- Lab 15.3: Environment Variables and Secrets
- Lab 15.4: Performance Optimization

### Module 16 -- Managing Docker Images & Registries

I found 1 lesson page and 0 lab links in the dedicated Classes section.

**Topics still to cover**

- **Using Docker Hub, AWS ECR**
  - **Partly covered in Season 2 labs** -- Docker Hub search and image pull. ECR coverage is unverified.
  - [Docker Search Command](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
  - Related catalog: [Running an NGINX Web Server in a Docker Container](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675ff1d7b4d4aa86d4812f7e/675ff2a5b4d4aa86d4812fa7>)
  - **Related lesson title** -- Registries are named. Docker Hub and ECR both need content confirmation. [Docker Architecture, Images, Layers, Registries](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/16/0>)
- **Versioning ML service images for rollback and reproducibility**
  - **Partly covered in Season 2 labs** -- Immutable image digests and deployment rollback. Versioned ML images are unverified.
  - [Docker image layer sharing and digest](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
  - Related catalog: [Rolling Updates and Rollbacks](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e46>)
- **Image scanning for vulnerabilities (Trivy, Grype)**
- **Automating builds and pushes via CI/CD pipelines**
  - **Partly covered in Season 2 labs** -- CI/CD and Dockerized deployment. The image push workflow is unverified.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>) · [Dockerizing & Deploying ML Microservices in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
- **Cleaning up unused images and layers to reduce costs**
  - **Partly covered in Season 2 labs** -- Image deletion and layer size inspection. Automated or cost-aware cleanup is unverified.
  - [Create own Docker image](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>) · [Exploring Docker Image Layers and Size Management](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbe924994036527969ce>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 16.1: Docker Hub and ECR Setup -- [Docker Search Command](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
- **Partly covered by a Season 2 lab** -- Lab 16.2: Image Versioning Strategy -- [Docker image layer sharing and digest](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
- **No matching lab found in either reviewed catalog** -- Lab 16.3: Vulnerability Scanning
- **Delivered equivalent in Season 2** -- Lab 16.4: CI/CD Integration -- [GitHub Actions with Docker and Nginx](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)

**Labs still to cover**

- Lab 16.1: Docker Hub and ECR Setup
- Lab 16.2: Image Versioning Strategy
- Lab 16.3: Vulnerability Scanning

### Module 17 -- Multi-Container Architectures for ML Systems

I found 2 lesson pages and 0 lab links in the dedicated Classes section.

**What we delivered**

- **Networking containers together**
  - **Covered in Season 2 labs** -- Custom Docker network setup and communication between containers.
  - [Communication Between Containers in a Custom Bridge Network](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbd3d51b36f43c9895a7>) · [Exploring Bridge Networks in Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbd3d51b36f43c9895a7>)
  - **Related lesson title** -- Namespace bridge networking is listed. The Compose-networking examples are listed separately. [CN-lab-06BRIDGE NETWORKING AMONG NAMESPACES](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/6>)

**Topics still to cover**

- **Using Docker Compose for local multi-service ML stacks (API + DB + monitoring)**
  - **Partly covered in Season 2 labs** -- Docker Compose and a containerized MLflow stack. The complete API, database and monitoring stack is unverified.
  - [Intro to Docker Compose](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cc02d51b36f43c9895d1>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)
  - **Related lesson title** -- Docker Compose is named. The specific API/database/monitoring stack needs confirmation. [Docker Networking, Multi Stage Builds, Compose - Part 1](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/18/0>)
- **Defining service dependencies (e.g., FastAPI + Redis + MLflow + Kafka)**
  - **Partly covered in Season 2 labs** -- Compose services such as NGINX and Redis. The complete FastAPI, Redis, MLflow and Kafka stack is unverified.
  - [Intro to Docker Compose](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cc02d51b36f43c9895d1>)
- **Sharing volumes for feature stores and artifact storage**
  - **Partly covered in Season 2 labs** -- Persistent volumes and containerized tracking. The feature store and artifact shared-volume design is unverified.
  - [Working with Docker Volumes](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbc9d51b36f43c989590>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)
- **Local dev workflow for end-to-end pipelines**
  - **Partly covered in Season 2 labs** -- Local multi-service development patterns. The complete end-to-end ML pipeline is unverified.
  - [Intro to Docker Compose](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cc02d51b36f43c9895d1>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 17.1: Docker Compose ML Stack Setup -- [Deploy The Multi-Container App](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cc02d51b36f43c9895d1>)
- **Partly covered by a Season 2 lab** -- Lab 17.2: Service Dependencies Configuration -- [Intro to Docker Compose](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cc02d51b36f43c9895d1>)
- **Delivered equivalent in Season 2** -- Lab 17.3: Container Networking -- [Communication Between Containers in a Custom Bridge Network](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbd3d51b36f43c9895a7>)
- **Delivered equivalent in Season 2** -- Lab 17.4: Volume Management for ML Data -- [Working with Docker Volumes](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbc9d51b36f43c989590>)

**Labs still to cover**

- Lab 17.1: Docker Compose ML Stack Setup
- Lab 17.2: Service Dependencies Configuration

### Module 18 -- GPU-Accelerated Containers for ML/DL

I found 2 lesson pages and 0 lab links in the dedicated Classes section.

**Topics still to cover**

- **Installing NVIDIA Container Toolkit for GPU support**
- **Building CUDA-enabled images for PyTorch/TensorFlow**
  - **Related lesson title** -- GPU containers and production packaging are named. The listed title does not resolve framework or CUDA-image depth. [Gpu container, ML Environment, Production Packaging - Part 1](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/19/0>)
- **GPU resource isolation in Docker**
- **Testing and benchmarking GPU containers locally before cloud deployment**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 18.1: NVIDIA Container Toolkit Setup
- **No matching lab found in either reviewed catalog** -- Lab 18.2: CUDA-Enabled Image Building
- **No matching lab found in either reviewed catalog** -- Lab 18.3: GPU Resource Management
- **No matching lab found in either reviewed catalog** -- Lab 18.4: GPU Container Benchmarking

**Labs still to cover**

- Lab 18.1: NVIDIA Container Toolkit Setup
- Lab 18.2: CUDA-Enabled Image Building
- Lab 18.3: GPU Resource Management
- Lab 18.4: GPU Container Benchmarking

### Module 19 -- Debugging & Optimizing Containers

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Handling container crashes and restart policies**
  - **Covered in Season 2 labs** -- Restart policies and automatic container recovery.
  - [Docker Container Restart Policies for ML Workloads](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>) · [Automatic Restart of ML Training Containers](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
  - Related catalog: [Docker Container Restart Policies](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675ff1d7b4d4aa86d4812f7e/675ff2df7618d7967b750b50>) · [Automatic Restart of Docker Containers](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675ff1d7b4d4aa86d4812f7e/675ff323b4d4aa86d4812ffd>)

**Topics still to cover**

- **Inspecting running containers (logs, exec, stats)**
  - **Related practice from the other catalog** -- Container logs and lifecycle inspection. Exec and stats coverage is unverified.
  - Related catalog: [Running an NGINX Web Server in a Docker Container](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675ff1d7b4d4aa86d4812f7e/675ff2a5b4d4aa86d4812fa7>) · [The Lifecycle of a Container](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675ff1d7b4d4aa86d4812f7e/675ff2bab4d4aa86d4812fc1>)
- **Measuring container resource usage (CPU, memory, GPU, network)**
  - **Partly covered in Season 2 labs** -- Container-level monitoring. GPU and network resource measurement are unverified.
  - [Prometheus in Docker and Monitoring Containers](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Reducing cold-start latency for ML APIs**
- **Caching dependencies for faster builds**
  - **Partly covered in Season 2 labs** -- Image layers and multi-stage builds. Dependency cache optimization is unverified.
  - [Exploring Docker Image Layers and Size Management](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbe924994036527969ce>) · [Multi-stage Builds with a Simple Node.js App](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbfa24994036527969ee>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 19.1: Container Inspection and Debugging -- [The Lifecycle of an ML Training Container](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
- **Partly covered by a Season 2 lab** -- Lab 19.2: Resource Usage Monitoring -- [Prometheus in Docker and Monitoring Containers](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **No matching lab found in either reviewed catalog** -- Lab 19.3: Cold-Start Optimization
- **Delivered equivalent in Season 2** -- Lab 19.4: Restart Policy Configuration -- [Docker Container Restart Policies for ML Workloads](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)

**Labs still to cover**

- Lab 19.1: Container Inspection and Debugging
- Lab 19.2: Resource Usage Monitoring
- Lab 19.3: Cold-Start Optimization

## Stage 4 -- Data Engineering for MLOps (Kafka, Spark, Batch & Streaming Pipelines, Data Quality)

### Module 20 -- Data Engineering Concepts for MLOps

I found 1 lesson page and 0 lab links in the dedicated Classes section.

**What we delivered**

- **The role of data engineering in production ML systems**
  - **Covered in Season 2 labs** -- Data pipeline fundamentals and orchestration for ML.
  - [Data Pipeline Fundamentals](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f/6b101d24836f22710f6518d6>) · [ML Pipeline Orchestration with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac600d51b36f43c9d14f6>)
  - **Related lesson title** -- Data engineering for MLOps is explicitly named. [Data Engineering Concepts for MLOps](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/21/0>)
- **Batch vs streaming pipelines in ML use cases**
  - **Covered in Season 2 labs** -- Batch/streaming design trade-offs with a working streaming example.
  - [Batch vs Streaming Trade-offs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f/6b101d6a4531f1af02d2b36e>) · [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
  - **Related lesson title** -- Batch, online, and streaming predictions are named. Evidence for data-pipeline implementation remains open. [Types of Prediction Services-Batch-Online-Streaming {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/0>)

**Topics still to cover**

- **Latency, throughput, and freshness trade-offs**
  - **Partly covered in Season 2 labs** -- Streaming design trade-offs. Dedicated throughput and freshness measurements are unverified.
  - [Batch vs Streaming Trade-offs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f/6b101d6a4531f1af02d2b36e>) · [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **Data schema evolution and governance for ML**
- **Common pitfalls (e.g., train–serve skew, stale features, poor data quality)**
  - **Partly covered in Season 2 labs** -- Feature retrieval and data drift practice. A combined data quality, freshness and train–serve skew exercise is unverified.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 20.1: Data Engineering Architecture Design -- [Data Pipeline Fundamentals](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f/6b101d24836f22710f6518d6>)
- **Delivered equivalent in Season 2** -- Lab 20.2: Pipeline Trade-off Analysis -- [Batch vs Streaming Trade-offs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f/6b101d6a4531f1af02d2b36e>)

**Labs still to cover**

- Lab 20.1: Data Engineering Architecture Design

### Module 21 -- Event Streaming with Kafka

I found 2 lesson pages and 0 lab links in the dedicated Classes section.

**Topics still to cover**

- **Kafka architecture for ML: brokers, topics, partitions, replication**
  - **Partly covered in Season 2 labs** -- Kafka foundations and the consumer-group model. Broker replication configuration is unverified.
  - [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>) · [Consumer Groups in Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94511e23b200e2a42e52ec>)
  - **Related lesson title** -- Kafka is named. Architecture and replication depth need confirmation. [Event Streaming with Kafka](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/22/0>)
- **Kafka KRaft vs ZooKeeper mode**
- **Designing topics for ML use cases (keying, partitioning, retention)**
  - **Partly covered in Season 2 labs** -- Kafka topic and application fundamentals. ML-specific keys and retention design are unverified.
  - [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>) · [Kafka Node.js Application](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7>)
- **Installing Kafka (local + AWS EC2)**
  - **Partly covered in Season 2 labs** -- Introductory Kafka practice. An EC2 installation is unverified.
  - [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>)
- **Producers & consumers in Python (confluent-kafka, aiokafka)**
  - **Partly covered in Season 2 labs** -- Producer/consumer practice and groups. The published application uses Node.js.
  - [Kafka Node.js Application](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7>) · [Consumer Groups in Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94511e23b200e2a42e52ec>)
- **Kafka Connect for ingestion (S3 sink, JDBC sink)**
- **Schema Registry (Avro/Protobuf/JSON) for ML feature contracts**
- **Metrics & monitoring (lag, ISR, partition skew)**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 21.1: Kafka Installation and Configuration -- [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>)
- **Delivered equivalent in Season 2** -- Lab 21.2: Producer and Consumer Implementation -- [Kafka Node.js Application](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7>)
- **No matching lab found in either reviewed catalog** -- Lab 21.3: Schema Registry Setup
- **Practice in the related catalog** -- Lab 21.4: Monitoring Configuration -- [Service Discovery and Relabeling in Prometheus](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67f6670e684810ef1327a3e4/67f667c3fc4b7ce94c804d1b>)

**Labs still to cover**

- Lab 21.1: Kafka Installation and Configuration
- Lab 21.3: Schema Registry Setup
- Lab 21.4: Monitoring Configuration

### Module 22 -- Batch Processing with Apache Spark

I found 2 lesson pages and 0 lab links in the dedicated Classes section.

**What we delivered**

- **Transformations for ML (feature engineering in Spark)**
  - **Covered in Season 2 labs** -- Feature engineering and partitioning in Spark.
  - [Feature Engineering with Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94551d4a49372ba7a6f479>) · [Apache Spark for Data Partitioning](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a9454aa4a49372ba7a6f41d>)

**Topics still to cover**

- **Spark fundamentals (RDD vs DataFrame API)**
  - **Partly covered in Season 2 labs** -- Introductory Spark fundamentals. Explicit RDD versus DataFrame comparison is unverified.
  - [Introduction to Apache Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a945509bfa7b7946e3537f3>)
  - **Related lesson title** -- Spark foundations are named. DataFrame and RDD coverage needs confirmation. [Class 1 - Introduction to Spark](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/23/0>)
- **Reading from S3, JDBC, and Kafka**
  - **Partly covered in Season 2 labs** -- Spark with Kafka and independent Airflow S3 practice. Spark S3 and JDBC ingestion are unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **Writing partitioned Parquet to S3 for offline ML training**
- **Spark on AWS EMR vs standalone cluster on EC2**
- **Optimization techniques (partitioning, bucketing, caching)**
  - **Partly covered in Season 2 labs** -- Partitioning practice. Bucketing and caching are unverified.
  - [Apache Spark for Data Partitioning](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a9454aa4a49372ba7a6f41d>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 22.1: Spark Environment Setup -- [Introduction to Apache Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a945509bfa7b7946e3537f3>)
- **Delivered equivalent in Season 2** -- Lab 22.2: DataFrame Operations for ML -- [Feature Engineering with Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94551d4a49372ba7a6f479>)
- **Partly covered by a Season 2 lab** -- Lab 22.3: S3 Integration -- [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **Partly covered by a Season 2 lab** -- Lab 22.4: Performance Optimization -- [Apache Spark for Data Partitioning](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a9454aa4a49372ba7a6f41d>)

**Labs still to cover**

- Lab 22.1: Spark Environment Setup
- Lab 22.3: S3 Integration
- Lab 22.4: Performance Optimization

### Module 23 -- Streaming Feature Pipelines

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Use cases for streaming in ML (fraud detection, recommender freshness, real-time personalization)**
  - **Partly covered in Season 2 labs** -- A streaming ML use case and real-time inference. The listed fraud and recommendation examples are unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>)
- **Building sliding window aggregations with Kafka Streams & Faust**
  - **Partly covered in Season 2 labs** -- Builds a Kafka and Spark stream. Kafka Streams/Faust windows are unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **Joining real-time data with static reference datasets**
- **Handling late/out-of-order data**
- **Monitoring freshness & processing latency**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 23.1: Kafka Streams Aggregation -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **Partly covered by a Season 2 lab** -- Lab 23.2: Real-Time Feature Pipeline -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **Partly covered by a Season 2 lab** -- Lab 23.3: Latency Monitoring -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Labs still to cover**

- Lab 23.1: Kafka Streams Aggregation
- Lab 23.2: Real-Time Feature Pipeline
- Lab 23.3: Latency Monitoring

### Module 24 -- Data Quality for ML

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Why ML needs stricter data quality checks**
- **Great Expectations for batch pipelines**
- **Pandera for Python dataframe validation**
- **Detecting drift at the data layer (statistical checks pre-model)**
  - **Related practice from the other catalog** -- Data drift and model drift monitoring practice.
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>) · [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Automated quality gates in CI/CD pipelines**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 24.1: Great Expectations Setup
- **No matching lab found in either reviewed catalog** -- Lab 24.2: Pandera Validation
- **Practice in the related catalog** -- Lab 24.3: Drift Detection Implementation -- [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>)
- **Practice in the related catalog** -- Lab 24.4: CI/CD Quality Gates -- [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c91dbed4817b1e6be3ac24/68c920cfbafabfe2cbaff6a0>)

**Labs still to cover**

- Lab 24.1: Great Expectations Setup
- Lab 24.2: Pandera Validation
- Lab 24.3: Drift Detection Implementation
- Lab 24.4: CI/CD Quality Gates

### Module 25 -- Workflow Orchestration with Airflow

I found 3 lesson pages and 0 lab links in the dedicated Classes section.

**What we delivered**

- **Integrating batch feature engineering with Airflow DAGs**
  - **Covered in Season 2 labs** -- An Airflow feature-engineering pipeline and ML orchestration.
  - [Deploying a Feature Engineering Pipeline with Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>) · [ML Pipeline Orchestration with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac600d51b36f43c9d14f6>)
  - Related catalog: [Deploying a Feature Engineering Pipeline with Airflow on EC2](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888ca3c25dae610daf80901>)
  - **Related lesson title** -- An ML workflow orchestration lesson is listed. Its batch feature-engineering scope needs confirmation. [Class 3 - ML Workflow Orchestration with Airflow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/26/2>)

**Topics still to cover**

- **Airflow basics: DAGs, tasks, scheduling, retries**
  - **Partly covered in Season 2 labs** -- Airflow workflow basics and scheduling. Retry configuration is unverified.
  - [Introduction to Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac4c41a35130ee9b9dc9f>) · [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)
  - Related catalog: [AF7. Scheduling with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/677249a4b4d4aa86d4824cf2>)
  - **Related lesson title** -- Airflow orchestration is named. DAG, task, scheduler, and retry details need confirmation. [Workflow Orchestration with Airflow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/26/0>)
- **Setting up Airflow locally & on AWS EC2**
  - **Partly covered in Season 2 labs** -- The course has introductory Airflow and a feature engineering pipeline. The related catalog explicitly names EC2 deployment.
  - [Introduction to Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac4c41a35130ee9b9dc9f>) · [Deploying a Feature Engineering Pipeline with Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Deploying a Feature Engineering Pipeline with Airflow on EC2](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888ca3c25dae610daf80901>)
- **Sensors for data availability checks**
- **Airflow with KubernetesPodOperator for scalable ML jobs**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 25.1: Airflow Installation and Setup -- [Introduction to Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac4c41a35130ee9b9dc9f>)
- **Delivered equivalent in Season 2** -- Lab 25.2: DAG Creation for ML Pipelines -- [ML Pipeline Orchestration with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac600d51b36f43c9d14f6>)
- **Practice in the related catalog** -- Lab 25.3: KubernetesPodOperator Configuration -- [ML Pipeline Orchestration with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/67724896b4d4aa86d4824cc7>)

**Labs still to cover**

- Lab 25.1: Airflow Installation and Setup
- Lab 25.3: KubernetesPodOperator Configuration

### Module 26 -- Integration with Feature Stores

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Role of feature stores in MLOps**
  - **Covered in Season 2 labs** -- Feature servers and offline/online feature retrieval.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
  - **Related lesson title** -- Feature-store design is named under the foundations section. [High Level Designing of A Feature Store {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/1>)

**Topics still to cover**

- **Connecting Kafka/Spark outputs to Feast**
  - **Partly covered in Season 2 labs** -- Kafka/Spark and Feast practice in separate labs. The connection is unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Offline vs online stores (S3/Parquet vs Redis/Postgres)**
  - **Partly covered in Season 2 labs** -- The Feast introduction explains offline and online stores with Parquet and SQLite. The AWS lab title shows deployment. Redis and PostgreSQL as online backends still need explicit coverage.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>) · [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>)
- **TTL & freshness guarantees**
- **Example: ingesting Spark output to Feast for model training & real-time lookup**
  - **Partly covered in Season 2 labs** -- Spark feature engineering and Feast retrieval are separate. The end-to-end Spark-to-Feast example is unverified.
  - [Feature Engineering with Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94551d4a49372ba7a6f479>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 26.1: Kafka/Spark to Feast Integration -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **Delivered equivalent in Season 2** -- Lab 26.2: Feature Materialization Pipeline -- [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)

**Labs still to cover**

- Lab 26.1: Kafka/Spark to Feast Integration

## Stage 5 -- Fraud Detection Pipeline on AWS (End-to-End Real-Time ML Pipeline)

### Module 27 -- Project Scaffolding, Environment Setup & Cost Guardrails

I found 1 lesson page and 0 lab links in the dedicated Classes section.

**Topics still to cover**

- **Structuring the repository for an MLOps project (infra/, services/, features/, mlops/)**
  - **Partly covered in Season 2 labs** -- ML project layout and service architecture examples. Fraud-specific scaffolding is unverified.
  - [Understanding Microservice Architecture for Machine Learning Applications](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>) · [Microservice Architecture for ML Applications](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c91dbed4817b1e6be3ac24/68c91f35bafabfe2cbaff66c>)
  - **Related lesson title** -- Project scaffolding is named. Exact repository layout still needs confirmation. [Class 1 - Project Scaffolding, Environment Setup & Cost Guardrails](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/28/0>)
- **Setting up pre-commit hooks, linting, and tests (ruff, black, pytest)**
- **AWS CLI profiles, SSM Parameter Store for secrets**
- **AWS Budgets and cost alerts for student environments**
  - **Related lesson title** -- Cost guardrails are named. Budget and alert configuration still needs confirmation. [Class 1 - Project Scaffolding, Environment Setup & Cost Guardrails](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/28/0>)
- **Writing teardown scripts for resource cleanup**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 27.1: Repository Structure Setup -- [Understanding Microservice Architecture for Machine Learning Applications](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
- **Practice in the related catalog** -- Lab 27.2: Development Environment Configuration -- [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)
- **Practice in the related catalog** -- Lab 27.3: AWS Secrets Management -- [Create a Secret in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e56>)
- **No matching lab found in either reviewed catalog** -- Lab 27.4: Cost Guardrails Implementation

**Labs still to cover**

- Lab 27.1: Repository Structure Setup
- Lab 27.2: Development Environment Configuration
- Lab 27.3: AWS Secrets Management
- Lab 27.4: Cost Guardrails Implementation

### Module 28 -- Streaming Infrastructure with Kafka on AWS EC2

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Deploying a 3-broker Kafka cluster on EC2 with schema registry**
  - **Partly covered in Season 2 labs** -- Kafka fundamentals. The EC2 three-broker and schema registry setup is unverified.
  - [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>)
- **Setting replication factor and ISR settings for fault tolerance**
- **Creating topics for transactions, scores, and dead letters**
  - **Partly covered in Season 2 labs** -- Generic Kafka topics and consumer groups. The three fraud-project topics are unverified.
  - [Kafka Node.js Application](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7>) · [Consumer Groups in Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94511e23b200e2a42e52ec>)
- **Adding Kafka exporters for monitoring**
- **Schema evolution and compatibility tests**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 28.1: Kafka Cluster Deployment -- [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>)
- **Partly covered by a Season 2 lab** -- Lab 28.2: Topic Configuration -- [Kafka Node.js Application](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7>)
- **Practice in the related catalog** -- Lab 28.3: Monitoring Setup -- [Monitoring EC2 Instances](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67f6670e684810ef1327a3e4/67f668016eb8ab59b4dc37d9>)
- **No matching lab found in either reviewed catalog** -- Lab 28.4: Schema Registry Configuration

**Labs still to cover**

- Lab 28.1: Kafka Cluster Deployment
- Lab 28.2: Topic Configuration
- Lab 28.3: Monitoring Setup
- Lab 28.4: Schema Registry Configuration

### Module 29 -- Raw Event Storage (S3 + MongoDB)

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Streaming data ingestion from Kafka to S3 in partitioned Parquet format**
  - **Partly covered in Season 2 labs** -- Kafka-to-Spark streaming and S3 integration in separate labs. Partitioned S3 Parquet is unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **Setting up MongoDB replica set for low-latency recent lookups**
  - **Partly covered in Season 2 labs** -- MongoDB on EC2 and storing data. Replication and latency targets are unverified.
  - [Deploying MongoDB in EC2 Instance as a Data Store](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Deploying MongoDB on AWS EC2 and Storing Local Data](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888c96d6d078b57f0edb8c8>)
- **Configuring Kafka Connect S3 and Mongo sinks**
- **TTL indexes in Mongo for cost control**
- **Verifying data freshness and schema compliance**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 29.1: S3 Parquet Storage Setup -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **Partly covered by a Season 2 lab** -- Lab 29.2: MongoDB Replica Set Configuration -- [Deploying MongoDB in EC2 Instance as a Data Store](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
- **No matching lab found in either reviewed catalog** -- Lab 29.3: Kafka Connect Sinks
- **No matching lab found in either reviewed catalog** -- Lab 29.4: Data Freshness Verification

**Labs still to cover**

- Lab 29.1: S3 Parquet Storage Setup
- Lab 29.2: MongoDB Replica Set Configuration
- Lab 29.3: Kafka Connect Sinks
- Lab 29.4: Data Freshness Verification

### Module 30 -- Experiment Tracking & Model Registry with MLflow

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Logging metrics, parameters, and artifacts from experiments**
  - **Covered in Season 2 labs** -- Experiment metrics, parameters and artifacts in MLflow.
  - [Deployment of a Model Training Pipeline and Tracking System with MLflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>) · [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>)
  - **Partial video evidence** -- The technique is demonstrated on regression runs. Its use in the fraud pipeline needs confirmation. [Class-2 Experiment Tracking with MLFlow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/2>)
- **Registering and versioning models in the MLflow Model Registry**
  - **Covered in Season 2 labs** -- Model registration and versioning with MLflow.
  - [Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd>) · [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Deploying MLflow for Model Registry on an EC2 instance](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd136cd410bebefcab73>)
  - **Partial video evidence** -- The tracking UI is visible. Registration and promotion in the fraud project remain open. [Class-2 Experiment Tracking with MLFlow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/2>)

**Topics still to cover**

- **Deploying MLflow on EC2 with RDS (PostgreSQL) backend and S3 artifact store**
  - **Partly covered in Season 2 labs** -- EC2 registry plus PostgreSQL/S3-backed tracking practice. The exact RDS setup is unverified.
  - [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>) · [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Deploying MLflow for Model Registry on an EC2 instance](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd136cd410bebefcab73>) · [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>)
- **Enabling TLS and authentication via Nginx reverse proxy**
- **Integrating Prometheus metrics from MLflow**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 30.1: MLflow Deployment on EC2 -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
- **Practice in the related catalog** -- Lab 30.2: RDS and S3 Backend Configuration -- [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>)
- **Delivered equivalent in Season 2** -- Lab 30.3: Model Registry Setup -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
- **Partly covered by a Season 2 lab** -- Lab 30.4: Prometheus Integration -- [Understanding Application Instrumentation](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)

**Labs still to cover**

- Lab 30.1: MLflow Deployment on EC2
- Lab 30.2: RDS and S3 Backend Configuration
- Lab 30.4: Prometheus Integration

### Module 31 -- Baseline Model Training & Logging

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Loading IEEE-CIS fraud dataset from S3**
- **Performing time-based train-test splits to avoid leakage**
- **Handling class imbalance (class weights, resampling)**
- **Evaluating with PR-AUC, ROC-AUC, calibration curves**
- **Logging all runs to MLflow with reproducibility artifacts**
  - **Partly covered in Season 2 labs** -- The course lists experiment tracking. The related examples use other datasets. I still need evidence of logging the fraud project runs and their reproducibility artifacts.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>)

**Planned lab matches**

- **Practice in the related catalog** -- Lab 31.1: Dataset Loading and Preparation -- [Deploying a Training Pipeline using Airflow on AWS EC2](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd9325dae610daf8094e>)
- **No matching lab found in either reviewed catalog** -- Lab 31.2: Time-Based Splitting
- **No matching lab found in either reviewed catalog** -- Lab 31.3: Imbalance Handling
- **Partly covered by a Season 2 lab** -- Lab 31.4: Model Evaluation and Logging -- [MLflow Model Evaluation](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd>)

**Labs still to cover**

- Lab 31.1: Dataset Loading and Preparation
- Lab 31.2: Time-Based Splitting
- Lab 31.3: Imbalance Handling
- Lab 31.4: Model Evaluation and Logging

### Module 32 -- Feature Store with Feast

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Materializing features and performing online lookups**
  - **Covered in Season 2 labs** -- Materialization and online lookup.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)

**Topics still to cover**

- **Defining entities, features, and TTL policies**
  - **Partly covered in Season 2 labs** -- Feast entities and features. The project's TTL policy is unverified.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Using S3 for offline storage, Redis for online storage**
  - **Partly covered in Season 2 labs** -- AWS Feast and separate offline/online storage practice. S3/Redis pairing needs evidence.
  - [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Integrating feature freshness and hit/miss metrics into Prometheus**

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 32.1: Feast Configuration -- [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>)
- **Delivered equivalent in Season 2** -- Lab 32.2: Feature Definition -- [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Delivered equivalent in Season 2** -- Lab 32.3: Materialization Pipeline -- [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Partly covered by a Season 2 lab** -- Lab 32.4: Monitoring Integration -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Labs still to cover**

- Lab 32.4: Monitoring Integration

### Module 33 -- Real-Time Feature Aggregation

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Implementing streaming aggregations (e.g., 5-min, 30-min transaction counts) with Kafka Streams or Faust**
- **Backfilling features for historical data**
- **Ensuring idempotency and correctness in streaming updates**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 33.1: Kafka Streams Aggregation -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **No matching lab found in either reviewed catalog** -- Lab 33.2: Feature Backfilling
- **No matching lab found in either reviewed catalog** -- Lab 33.3: Idempotency Implementation

**Labs still to cover**

- Lab 33.1: Kafka Streams Aggregation
- Lab 33.2: Feature Backfilling
- Lab 33.3: Idempotency Implementation

### Module 34 -- Model Serving — Streaming Scoring Service

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Building a Kafka consumer service to: Fetch features from Feast, Score using MLflow model, Publish scores to Kafka and S3, Handle failed events with a dead-letter topic**
  - **Partly covered in Season 2 labs** -- Streaming inference, Feast lookups and registry serving in separate labs. The complete fraud service and dead-letter flow are unverified.
  - [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>) · [Deploying a ML Model from MLflow Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69a1dff26ca8bb65731ae99f>)
- **Performance tuning for p95 latency under 150ms**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 34.1: Kafka Consumer Service -- [Consumer Groups in Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94511e23b200e2a42e52ec>)
- **Partly covered by a Season 2 lab** -- Lab 34.2: Feature Fetching and Scoring -- [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>)
- **No matching lab found in either reviewed catalog** -- Lab 34.3: Dead-Letter Topic Handling
- **Partly covered by a Season 2 lab** -- Lab 34.4: Latency Optimization -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Labs still to cover**

- Lab 34.1: Kafka Consumer Service
- Lab 34.2: Feature Fetching and Scoring
- Lab 34.3: Dead-Letter Topic Handling
- Lab 34.4: Latency Optimization

### Module 35 -- Ad-hoc Prediction API with FastAPI

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Exposing Prometheus metrics for API health**
  - **Covered in Season 2 labs** -- Exposing API health instrumentation to Prometheus.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [FastAPI Observability](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/683995ee3496c0a4989f6f79>)

**Topics still to cover**

- **Implementing an API for investigation teams**
  - **Partly covered in Season 2 labs** -- Inference API practice. An investigation-team API is unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
- **Single and batch prediction endpoints**
  - **Partly covered in Season 2 labs** -- Inference API and deployment patterns. The combined single and batch fraud endpoints are unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>) · [Deploying a Scalable ML Model Serving Application with FastAPI on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
- **API key authentication and rate limiting**
  - **Partly covered in Season 2 labs** -- JWT-backed gateway. The API key and rate-limiting scheme is unverified.
  - [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 35.1: FastAPI Endpoint Implementation -- [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Partly covered by a Season 2 lab** -- Lab 35.2: Authentication and Rate Limiting -- [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Partly covered by a Season 2 lab** -- Lab 35.3: Batch Prediction Endpoint -- [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Delivered equivalent in Season 2** -- Lab 35.4: Metrics Exposure -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Labs still to cover**

- Lab 35.2: Authentication and Rate Limiting
- Lab 35.3: Batch Prediction Endpoint

### Module 36 -- Containerization & Deployment to AWS

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Containerizing all services with Docker**
  - **Partly covered in Season 2 labs** -- Dockerized AWS ML services. The full fraud-service stack is unverified.
  - [Dockerizing & Deploying ML Microservices in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
  - Related catalog: [Deploying a FastAPI Churn Prediction App on AWS EC2 with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/67ced0c68dacb107992737eb>)
- **Multi-arch builds (ARM/x86) for EC2 Graviton**
  - **Partly covered in Season 2 labs** -- Multi-architecture image digests. The Graviton build workflow is unverified.
  - [Docker image layer sharing and digest](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
- **Pushing to AWS ECR with automated scans**
- **Deploying scoring service and API in an Auto Scaling Group with ALB**
  - **Partly covered in Season 2 labs** -- Scaling/deployment pattern examples. AWS ASG and ALB use is unverified.
  - [Deploying a Scalable ML Model Serving Application with FastAPI on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>) · [Background: Scaling FastAPI with Nginx Load Balancing](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 36.1: Docker Containerization -- [Dockerizing & Deploying ML Microservices in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
- **Partly covered by a Season 2 lab** -- Lab 36.2: Multi-Arch Builds -- [Docker image layer sharing and digest](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6933cbbb1a35130ee9b560dd>)
- **Practice in the related catalog** -- Lab 36.3: ECR Push and Scanning -- [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c91dbed4817b1e6be3ac24/68c920cfbafabfe2cbaff6a0>)
- **Partly covered by a Season 2 lab** -- Lab 36.4: Auto Scaling Group Deployment -- [Deploying a Scalable ML Model Serving Application with FastAPI on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 36.2: Multi-Arch Builds
- Lab 36.3: ECR Push and Scanning
- Lab 36.4: Auto Scaling Group Deployment

### Module 37 -- CI/CD for Fraud Detection Services

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Building GitHub Actions workflows for building, testing, and deploying services**
  - **Covered in Season 2 labs** -- GitHub Actions CI/CD and multiple jobs in a workflow.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>) · [Github Actions Multiple Jobs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)

**Topics still to cover**

- **Canary and blue/green deployments with AWS CodeDeploy**
  - **Partly covered in Season 2 labs** -- Both release patterns are taught. CodeDeploy-specific implementation is unverified.
  - [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)
- **Rollback strategies on latency/accuracy regression**
  - **Partly covered in Season 2 labs** -- Rollback and latency measurement are taught separately. Metric-triggered rollback is unverified.
  - [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>) · [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 37.1: GitHub Actions Workflow -- [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
- **No matching lab found in either reviewed catalog** -- Lab 37.2: Canary Deployment
- **Delivered equivalent in Season 2** -- Lab 37.3: Blue-Green Deployment -- [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)
- **Delivered equivalent in Season 2** -- Lab 37.4: Rollback Implementation -- [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)

**Labs still to cover**

- Lab 37.2: Canary Deployment

### Module 38 -- Monitoring & Observability

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Setting up Prometheus on EC2 to scrape exporters from all components**
  - **Partly covered in Season 2 labs** -- EC2 scraping and Node Exporter. The complete project exporter set is unverified.
  - [Monitoring EC2 Instances](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Prometheus Monitoring with Node Exporter](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Grafana dashboards for: Inference latency, Kafka consumer lag, Feature freshness, Model health metrics**
  - **Partly covered in Season 2 labs** -- Dashboard foundations and monitoring examples. Kafka lag and feature freshness panels are unverified.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>) · [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>)
- **Alerting on SLO violations with Alertmanager + SNS/Slack**
  - **Partly covered in Season 2 labs** -- SLO concepts and alert configuration. SNS/Slack delivery is unverified.
  - [Introduction to Observability and SLI/SLO/SLA](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Alertmanager Configuration](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Grafana Alerting: Rules, Contact Points, and Notification Policies](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 38.1: Prometheus Setup -- [Monitoring EC2 Instances](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Delivered equivalent in Season 2** -- Lab 38.2: Grafana Dashboard Creation -- [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)
- **Delivered equivalent in Season 2** -- Lab 38.3: Alert Configuration -- [Alertmanager Configuration](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Practice in the related catalog** -- Lab 38.4: SNS/Slack Integration -- [Alertmanager Configuration](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67f6670e684810ef1327a3e4/67f667f8684810ef1327a4e1>)

**Labs still to cover**

- Lab 38.4: SNS/Slack Integration

### Module 39 -- Load Testing & Latency Optimization

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Running load tests with Locust or k6**
  - **Covered in Season 2 labs** -- Locust load generation and monitored ML API testing.
  - [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
  - Related catalog: [Load Testing of a Machine Learning Model Application](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/683996453496c0a4989f6f80>)

**Topics still to cover**

- **Identifying bottlenecks in feature lookup, model scoring, or Kafka**
  - **Partly covered in Season 2 labs** -- ML service load measurements. Isolated feature-store and Kafka bottleneck analysis is unverified.
  - [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
- **Tuning workers, connection pools, and caching layers**

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 39.1: Load Testing Setup -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
- **Partly covered by a Season 2 lab** -- Lab 39.2: Bottleneck Identification -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
- **Partly covered by a Season 2 lab** -- Lab 39.3: Performance Optimization -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Labs still to cover**

- Lab 39.2: Bottleneck Identification
- Lab 39.3: Performance Optimization

### Module 40 -- Continual Learning & Drift Detection

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Implementing Evidently AI for concept drift detection**
  - **Related practice from the other catalog** -- Evidently-based model drift monitoring.
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Triggering retraining pipelines on drift events**
  - **Partly covered in Season 2 labs** -- Drift detection and scheduled retraining in separate labs. Drift-triggered retraining is unverified.
  - [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>) · [AF7. Scheduling with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/677249a4b4d4aa86d4824cf2>)
- **Automating model evaluation gates before promotion**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 40.1: Evidently AI Setup -- [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Practice in the related catalog** -- Lab 40.2: Drift Detection Implementation -- [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Partly covered by a Season 2 lab** -- Lab 40.3: Automated Retraining Pipeline -- [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)

**Labs still to cover**

- Lab 40.1: Evidently AI Setup
- Lab 40.2: Drift Detection Implementation
- Lab 40.3: Automated Retraining Pipeline

## Stage 6 -- Kubernetes for MLOps (Poridhi k8s Cluster, EKS)

### Module 41 -- Kubernetes Fundamentals for MLOps

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Why Kubernetes is essential for modern ML pipelines**
  - **Related practice from the other catalog** -- Kubernetes-based MLOps workflow.
  - Related catalog: [MLOps Workflow in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68dfbec7d4817b1e6be5a837>)
- **Kubernetes architecture: API server, scheduler, controller manager, kubelet, etcd**
- **Pods, ReplicaSets, Deployments, Services, and Ingress**
  - **Related practice from the other catalog** -- Pods, ReplicaSets, Deployments, and Services. An Ingress exercise is unverified.
  - Related catalog: [DEPLOY A SIMPLE FLASK APPLICATION IN KUBERNETES](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e28>) · [Create a ReplicaSet in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e3e>) · [Create a Deployment in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e40>) · Kubernetes Service Using NodePort ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))
- **Kubernetes vs Docker Compose for ML workloads**
- **Local development with K3s**
  - **Related practice from the other catalog** -- K3s setup on EC2. Local setup is unverified.
  - Related catalog: [DEPLOYING K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2c>) · [AUTOMATED DEPLOYMENT OF K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2e>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 41.1: Deploy FastAPI ML Service to K3s with LoadBalancer -- [Self Hosted GitHub Actions in K3s Cluster](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)

**Labs still to cover**

- Lab 41.1: Deploy FastAPI ML Service to K3s with LoadBalancer

### Module 42 -- Setting Up Kubernetes Environments (K3s & AWS EKS)

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Installing K3s locally with Helm support**
  - **Related practice from the other catalog** -- K3s deployment. Local Helm installation is unverified.
  - Related catalog: [DEPLOYING K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2c>) · [AUTOMATED DEPLOYMENT OF K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2e>)
- **Creating an EKS cluster with Terraform (IaC approach)**
- **Understanding EKS networking (VPC, CNI, security groups, IAM roles)**
- **kubectl configuration & context switching between clusters**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 42.1: Deploy ML API on K3s and EKS -- [Self Hosted GitHub Actions in K3s Cluster](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)
- **Partly covered by a Season 2 lab** -- Lab 42.2: Verify Load Balancing -- [Background: Scaling FastAPI with Nginx Load Balancing](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 42.1: Deploy ML API on K3s and EKS
- Lab 42.2: Verify Load Balancing

### Module 43 -- Kubernetes Resource Management for ML

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **CPU, GPU, and memory requests & limits**
- **GPU scheduling in Kubernetes (NVIDIA device plugin)**
- **Node affinity, taints, and tolerations for ML workloads**
  - **Related practice from the other catalog** -- Node affinity, taints and tolerations in Kubernetes.
  - Related catalog: [Taints and Tolerations in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e5c>) · [NodeAffinity in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e7a>)
- **Autoscaling: HPA (Horizontal Pod Autoscaler) & VPA (Vertical Pod Autoscaler)**
  - **Related practice from the other catalog** -- Deployment autoscaling. VPA is unverified.
  - Related catalog: Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))

**Planned lab matches**

- **Practice in the related catalog** -- Lab 43.1: Deploy GPU-based Inference Service with Autoscaling -- Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))

**Labs still to cover**

- Lab 43.1: Deploy GPU-based Inference Service with Autoscaling

### Module 44 -- Storage & Data in Kubernetes

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Persistent Volumes (PV) and Persistent Volume Claims (PVC) for ML**
  - **Related practice from the other catalog** -- PersistentVolume and claim configuration.
  - Related catalog: [Understading Persistent Volumes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e64>) · [Detail setup of storage in Kubernetes using PersistentVolume](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e66>)
- **Mounting S3 buckets to pods (S3 CSI driver)**
- **Connecting PVCs to ML training jobs**
  - **Related practice from the other catalog** -- Persistent storage and Kubernetes jobs in separate exercises. A PVC-backed training job is unverified.
  - Related catalog: [Detail setup of storage in Kubernetes using PersistentVolume](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e66>) · [Jobs in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e82>)
- **Managing feature store data in Feast with Kubernetes storage**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 44.1: Run ML Pipeline Reading/Writing from PVC/S3 -- [Detail setup of storage in Kubernetes using PersistentVolume](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e66>)

**Labs still to cover**

- Lab 44.1: Run ML Pipeline Reading/Writing from PVC/S3

### Module 45 -- Networking & Service Exposure

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **ClusterIP, NodePort, LoadBalancer, and Ingress for ML services**
  - **Related practice from the other catalog** -- Service types are practiced. Ingress is unverified.
  - Related catalog: Kubernetes Service Using NodePort ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>)) · Kubernetes Service Using ClusterIP ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>)) · [Kubernetes Service Using LoadBalancer](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e62>)
- **NGINX ingress controller setup**
  - **Related practice from the other catalog** -- NGINX load balancing for a K3s application. Ingress-controller installation is unverified.
  - Related catalog: [Installation of K3s and Nginx layer 7 load balancing on React-flask Application](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e34>)
- **Securing ML endpoints with TLS and authentication**
  - **Partly covered in Season 2 labs** -- Authentication and TLS are covered in separate settings. A Kubernetes inference ingress is unverified.
  - [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>) · [Prometheus HTTPS Setup for Secure Scraping](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Internal vs public-facing ML APIs**
  - **Related practice from the other catalog** -- Internal ClusterIP and external LoadBalancer exposure.
  - Related catalog: Kubernetes Service Using ClusterIP ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>)) · [Kubernetes Service Using LoadBalancer](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e62>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 45.1: Deploy MLflow Tracking Server behind NGINX Ingress with TLS -- [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 45.1: Deploy MLflow Tracking Server behind NGINX Ingress with TLS

### Module 46 -- Configurations, Secrets, and Environment Management

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **ConfigMaps for environment-specific configs**
  - **Related practice from the other catalog** -- ConfigMaps as environment variables and mounted files.
  - Related catalog: [Create a ConfigMap in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e50>) · [Mount configmap as Environment Variable](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e52>) · [Mount configmap as Volume](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e54>)
- **Secrets management with Kubernetes Secrets and AWS Secrets Manager**
  - **Related practice from the other catalog** -- Kubernetes Secret creation and mounting. AWS Secrets Manager is unverified.
  - Related catalog: [Create a Secret in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e56>) · [Mount Secret as Volume](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e58>)
- **Rolling updates with zero downtime for ML models**
  - **Related practice from the other catalog** -- Rolling updates for a generic Kubernetes workload. The roadmap applies the pattern to models.
  - Related catalog: [Rolling Updates and Rollbacks](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e46>)
- **Versioning model configurations**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 46.1: Deploy Versioned ML Model Service Loading Configs from ConfigMap -- [Mount configmap as Environment Variable](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e52>)

**Labs still to cover**

- Lab 46.1: Deploy Versioned ML Model Service Loading Configs from ConfigMap

### Module 47 -- Observability for ML Workloads in Kubernetes

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Integrating Prometheus & Grafana with Kubernetes metrics**
  - **Partly covered in Season 2 labs** -- Prometheus monitoring, ServiceMonitors and alerting in Kubernetes. Grafana integration in this configuration is unverified.
  - [Introduction to Monitoring Kubernetes](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Deploying Demo Applications and Service Monitors with Prometheus](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Adding Rules and Alertmanager Rules in Kubernetes](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Collecting ML-specific metrics from pods (latency, throughput, drift)**
  - **Partly covered in Season 2 labs** -- Application and drift instrumentation. An integrated ML pod metrics example is unverified.
  - [Deploying Demo Applications and Service Monitors with Prometheus](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>)
- **Logging with Loki or EFK stack**
  - **Related practice from the other catalog** -- Kubernetes log troubleshooting. Loki/EFK deployment is unverified.
  - Related catalog: [Troubleshoot-Logs](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e74>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 47.1: Create Grafana Dashboard for ML Inference Service on EKS -- [Deploying Demo Applications and Service Monitors with Prometheus](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)

**Labs still to cover**

- Lab 47.1: Create Grafana Dashboard for ML Inference Service on EKS

### Module 48 -- CI/CD for Kubernetes MLOps

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **GitHub Actions → EKS deploy pipeline**
  - **Partly covered in Season 2 labs** -- GitHub Actions deployment with Kubernetes or K3s. An EKS-specific workflow is unverified.
  - [Self Hosted GitHub Actions in K3s Cluster](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)
  - Related catalog: [Github Actions with Nginx, K8s and Load Balancer](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6814d93d7915725355189f05/6814d93d7915725355189f0d>) · [Self Hosted Runner in K3s Cluster](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6814d93d7915725355189f05/6814d93d7915725355189f15>)
- **Canary and Blue/Green deployments for ML models**
  - **Partly covered in Season 2 labs** -- Both general release patterns are available. Kubernetes ML-specific automation is unverified.
  - [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)
- **Rollbacks on performance degradation**
  - **Partly covered in Season 2 labs** -- Rollback mechanisms. A performance-based trigger is unverified.
  - [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)
  - Related catalog: [Rolling Updates and Rollbacks](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e46>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 48.1: Build CI/CD Pipeline Deploying New Model Version to EKS with Rollback on SLO Violation -- [Self Hosted Runner in Kubernetes](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)

**Labs still to cover**

- Lab 48.1: Build CI/CD Pipeline Deploying New Model Version to EKS with Rollback on SLO Violation

## Stage 7 -- Kubeflow Pipelines for End-to-End Orchestration on Kubernetes

### Module 49 -- Introduction to Kubeflow for MLOps

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **What is Kubeflow? Why it matters for production ML**
- **Core components: Pipelines, KFServing, Katib, Metadata**
- **Kubeflow vs Airflow vs Argo Workflows**
- **Real-world use cases of Kubeflow in ML teams**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 49.1: Install Kubeflow locally (MiniKF) and explore the central dashboard

**Labs still to cover**

- Lab 49.1: Install Kubeflow locally (MiniKF) and explore the central dashboard

### Module 50 -- Setting Up Kubeflow on Kubernetes

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Deploying Kubeflow on AWS EKS using manifests/Helm**
- **Configuring authentication (Dex, OIDC)**
- **Integrating with AWS S3 for artifact storage**
- **Connecting Kubeflow to an external MLflow tracking server**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 50.1: Deploy Kubeflow on AWS EKS with S3 as artifact store

**Labs still to cover**

- Lab 50.1: Deploy Kubeflow on AWS EKS with S3 as artifact store

### Module 51 -- Creating Your First ML Pipeline

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Pipeline structure: components, DAGs, parameters**
  - **Partly covered in Season 2 labs** -- DAG/task structure in Airflow. Kubeflow pipeline components and parameters are unverified.
  - [Introduction to Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac4c41a35130ee9b9dc9f>) · [ML Pipeline Orchestration with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/695ac600d51b36f43c9d14f6>)
- **Writing Kubeflow components in Python**
- **Passing data and artifacts between pipeline steps**
- **Versioning pipelines and tracking executions**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 51.1: Create pipeline that loads data, trains model, and logs metrics to MLflow -- [Deployment of a Model Training Pipeline and Tracking System with MLflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)

**Labs still to cover**

- Lab 51.1: Create pipeline that loads data, trains model, and logs metrics to MLflow

### Module 52 -- Advanced Pipeline Patterns

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Parallelism and conditional execution**
- **Caching and skipping steps for faster reruns**
- **Reusable components and shared libraries**
- **Multi-model pipelines (ensembles, experiments)**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 52.1: Build pipeline that trains multiple models in parallel and selects the best one -- [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>)

**Labs still to cover**

- Lab 52.1: Build pipeline that trains multiple models in parallel and selects the best one

### Module 53 -- Hyperparameter Tuning with Katib

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Katib architecture and integration with Kubeflow Pipelines**
- **Defining search spaces and objectives**
  - **Related practice from the other catalog** -- Hyperparameter search with RandomizedSearchCV. Defining a Katib search remains unverified.
  - Related catalog: [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>)
- **Distributed hyperparameter tuning**
- **Logging Katib results to MLflow**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 53.1: Run Katib experiments for model tuning on EKS

**Labs still to cover**

- Lab 53.1: Run Katib experiments for model tuning on EKS

### Module 54 -- Continuous Training & Deployment Pipelines

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Automating retraining with new data triggers**
  - **Partly covered in Season 2 labs** -- Scheduled training. Event-driven retraining and Kubeflow deployment are unverified.
  - [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>) · [Deployment of a Model Training Pipeline and Tracking System with MLflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [AF7. Scheduling with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/677249a4b4d4aa86d4824cf2>) · [Deploying a Training Pipeline using Airflow on AWS EC2](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd9325dae610daf8094e>)
- **CI/CD for pipelines using GitHub Actions and ArgoCD**
- **Canary and blue/green deployments with KFServing**
  - **Partly covered in Season 2 labs** -- Generic deployment strategies. KFServing implementation is unverified.
  - [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>)
- **Integrating model registry (MLflow/Kubeflow)**
  - **Partly covered in Season 2 labs** -- MLflow registry practice. Integrating it into Kubeflow is unverified.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [Deploying a ML Model from MLflow Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69a1dff26ca8bb65731ae99f>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 54.1: Build continuous training pipeline with KFServing model deployment -- [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)

**Labs still to cover**

- Lab 54.1: Build continuous training pipeline with KFServing model deployment

### Module 55 -- Serving Models with KFServing

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **KFServing architecture and model serving patterns**
- **Deploying models as REST and gRPC endpoints**
  - **Partly covered in Season 2 labs** -- REST inference with FastAPI. GRPC and KFServing coverage are unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
- **Scaling inference services with autoscaling**
- **A/B testing models in production**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 55.1: Deploy trained model using KFServing with canary rollout

**Labs still to cover**

- Lab 55.1: Deploy trained model using KFServing with canary rollout

### Module 56 -- Monitoring & Observability in Kubeflow

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Pipeline run metadata tracking**
- **Exporting pipeline metrics to Prometheus/Grafana**
- **Model performance monitoring in production**
  - **Related practice from the other catalog** -- Drift and serving observability use cases. Kubeflow deployment scope is unverified.
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>) · [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Drift detection integration with Evidently**
  - **Related practice from the other catalog** -- Evidently drift exercise. Integration with Kubeflow is unverified.
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 56.1: Build Grafana dashboards for Kubeflow Pipelines and model health -- [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Labs still to cover**

- Lab 56.1: Build Grafana dashboards for Kubeflow Pipelines and model health

### Module 57 -- Best Practices & Cost Optimization

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Designing modular pipelines for reusability**
- **Securing Kubeflow in multi-tenant environments**
- **Reducing cloud costs with spot instances and caching**
- **Backup and disaster recovery for pipeline metadata**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 57.1: Implement cost-optimized pipeline execution with spot nodes and caching

**Labs still to cover**

- Lab 57.1: Implement cost-optimized pipeline execution with spot nodes and caching

## Stage 8 -- Distributed Computing for ML with Ray

### Module 58 -- Introduction to Ray for MLOps

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Why Ray? Scaling beyond single-node training**
  - **Related practice from the other catalog** -- Running Ray on a cluster and distributing training.
  - Related catalog: [Ray Cluster Deployment In AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c4281bbafabfe2cbaf5c9d>) · [Distributed XGBoost Training with Ray Train](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbabe862d42124e3cd13c>)
- **Ray architecture: head node, worker nodes, object store**
  - **Related practice from the other catalog** -- Cluster provisioning and external object storage. The internal Ray object store is unverified.
  - Related catalog: [Ray Cluster Deployment In AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c4281bbafabfe2cbaf5c9d>) · [Ray Cluster with Object Storage](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba66bafabfe2cbb1f507>)
- **Ray vs Spark for ML workloads**
- **Ray ecosystem: Ray Core, Ray Data, Ray Train, Ray Tune, Ray Serve, RLlib**
  - **Related practice from the other catalog** -- Ray Data, Ray Train and Ray Serve examples. Ray Core, Tune and RLlib breadth is unverified.
  - Related catalog: [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>) · [Distributed XGBoost Training with Ray Train](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbabe862d42124e3cd13c>) · [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)

**Planned lab matches**

- **Practice in the related catalog** -- Lab 58.1: Install Ray locally and run a distributed Hello World example -- [Ray Cluster Deployment In AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c4281bbafabfe2cbaf5c9d>)

**Labs still to cover**

- Lab 58.1: Install Ray locally and run a distributed Hello World example

### Module 59 -- Running Ray on Cloud & on Kubernetes

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Setting up Ray on AWS with multiple workers**
  - **Related practice from the other catalog** -- Ray cluster setup and AWS deployment automation.
  - Related catalog: [Ray Cluster Deployment In AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c4281bbafabfe2cbaf5c9d>) · [Ray Cluster Deployment Automation](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429d7862d42124e3a33f6>)
- **Deploying Ray cluster on Kubernetes (Helm chart)**
  - **Related practice from the other catalog** -- Ray cluster deployment on Kubernetes with KubeRay. Helm installation is unverified.
  - Related catalog: [Ray Cluster on AWS with KubeRay](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba83d4817b1e6be5a709>)
- **Connecting Ray cluster to AWS S3 and other cloud storage**
  - **Related practice from the other catalog** -- Object storage and MinIO. Exact AWS S3 integration is unverified from these sources.
  - Related catalog: [Ray Cluster with Object Storage](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba66bafabfe2cbb1f507>) · [Distributed Ray Pipeline: PostgreSQL to MinIO](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba75862d42124e3cd0f4>)
- **Scaling up/down Ray workers dynamically**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 59.1: Deploy Ray cluster on EKS and verify distributed task execution -- [Ray Cluster on AWS with KubeRay](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba83d4817b1e6be5a709>)

**Labs still to cover**

- Lab 59.1: Deploy Ray cluster on EKS and verify distributed task execution

### Module 60 -- Distributed Data Processing with Ray Data

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Reading/writing large datasets in parallel**
  - **Related practice from the other catalog** -- Distributed processing and a Ray storage pipeline.
  - Related catalog: [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>) · [Distributed Ray Pipeline: PostgreSQL to MinIO](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba75862d42124e3cd0f4>)
- **Preprocessing pipelines for ML (feature engineering at scale)**
  - **Related practice from the other catalog** -- Feature engineering with Ray and distributed data processing.
  - Related catalog: [Feature Engineering With Ray And AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429e0862d42124e3a33fd>) · [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>)
- **Integrating Ray Data with Feature Stores (Feast, Redis)**
- **Streaming vs batch data ingestion**
  - **Related practice from the other catalog** -- Distributed data ingestion. Streaming-specific ingest is unverified.
  - Related catalog: [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>) · [Distributed Ray Pipeline: PostgreSQL to MinIO](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba75862d42124e3cd0f4>)

**Planned lab matches**

- **Practice in the related catalog** -- Lab 60.1: Ingest and preprocess 10M+ records using Ray Data on Kubernetes -- [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>)

**Labs still to cover**

- Lab 60.1: Ingest and preprocess 10M+ records using Ray Data on Kubernetes

### Module 61 -- Distributed Training with Ray Train

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Training ML/DL models across multiple GPUs/nodes**
  - **Related practice from the other catalog** -- Multi-worker XGBoost with Ray Train. Multi-GPU deep learning is unverified.
  - Related catalog: [Distributed XGBoost Training with Ray Train](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbabe862d42124e3cd13c>)
- **Distributed PyTorch & TensorFlow training with Ray**
- **Fault tolerance & checkpointing**
- **Using Spot Instances with Ray**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 61.1: Train ResNet model with distributed PyTorch using Ray Train -- [Distributed XGBoost Training with Ray Train](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbabe862d42124e3cd13c>)

**Labs still to cover**

- Lab 61.1: Train ResNet model with distributed PyTorch using Ray Train

### Module 62 -- Hyperparameter Tuning with Ray Tune

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Defining search spaces and schedulers (ASHA, PBT, HyperBand)**
- **Integrating with MLflow for experiment tracking**
  - **Related practice from the other catalog** -- Ray experiment tracking with MLflow. The Ray Tune scheduler integration is unverified.
  - Related catalog: [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)
- **Distributed tuning on heterogeneous hardware**
- **Early stopping strategies for cost savings**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 62.1: Run distributed hyperparameter search on AWS EKS with Ray Tune + MLflow -- [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)

**Labs still to cover**

- Lab 62.1: Run distributed hyperparameter search on AWS EKS with Ray Tune + MLflow

### Module 63 -- Serving Models with Ray Serve

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Serving multiple models on a single Ray cluster**
  - **Related practice from the other catalog** -- Ray Serve deployment and monitoring. Co-serving multiple models is unverified.
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Scaling inference endpoints dynamically**
- **Deploying ensemble models**
- **Integrating Ray Serve with FastAPI and Kubernetes ingress**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 63.1: Deploy Ray Serve model endpoint behind NGINX Ingress on EKS -- [Background: Scaling FastAPI with Nginx Load Balancing](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 63.1: Deploy Ray Serve model endpoint behind NGINX Ingress on EKS

### Module 64 -- Ray for Reinforcement Learning

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Intro to RLlib for distributed reinforcement learning**
- **Multi-agent RL workflows**
- **Logging RL experiments with MLflow**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 64.1: Train CartPole RL agent using Ray RLlib on Kubernetes

**Labs still to cover**

- Lab 64.1: Train CartPole RL agent using Ray RLlib on Kubernetes

### Module 65 -- Monitoring & Debugging Ray Workloads

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Ray Dashboard for cluster observability**
- **Integrating Ray metrics into Prometheus/Grafana**
  - **Related practice from the other catalog** -- Prometheus and Grafana monitoring for Ray Serve.
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Profiling distributed ML workloads**
- **Debugging failed Ray tasks**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 65.1: Create Grafana dashboard tracking Ray cluster health and ML workload performance -- [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Labs still to cover**

- Lab 65.1: Create Grafana dashboard tracking Ray cluster health and ML workload performance

### Module 66 -- CI/CD for Ray Pipelines

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Automating Ray pipeline deployments to Kubernetes**
  - **Related practice from the other catalog** -- Ray on Kubernetes and AWS setup automation. CI/CD for the full Ray pipeline is unverified.
  - Related catalog: [Ray Cluster on AWS with KubeRay](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba83d4817b1e6be5a709>) · [Ray Cluster Deployment Automation](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429d7862d42124e3a33f6>)
- **Canary deployment for distributed inference**
  - **Related practice from the other catalog** -- Canary release and Ray serving are covered separately. Canary routing for Ray is unverified.
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Rollbacks & scaling policies**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 66.1: Deploy updated Ray Serve model to EKS using GitHub Actions -- [Self Hosted Runner in Kubernetes](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)

**Labs still to cover**

- Lab 66.1: Deploy updated Ray Serve model to EKS using GitHub Actions

## Stage 9 -- Building a Scalable Recommender System Pipeline

### Module 67 -- Problem Definition & System Architecture

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Understanding recommendation problem types (content-based, collaborative filtering, hybrid)**
- **Business and ML requirements for recommender systems**
- **High-level architecture on Kubernetes (data → features → model → serving → monitoring)**
- **Components: Kubeflow Pipelines, Ray, Feast, KFServing, Prometheus/Grafana**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 67.1: Design recommender system architecture diagram and define data flows

**Labs still to cover**

- Lab 67.1: Design recommender system architecture diagram and define data flows

### Module 68 -- Data Ingestion & Processing

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Sources: user interactions, item metadata, transaction history**
- **Batch vs streaming ingestion in Kubernetes**
  - **Partly covered in Season 2 labs** -- Batch and streaming trade-offs. A Kubernetes recommender ingestion setup is unverified.
  - [Batch vs Streaming Trade-offs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f/6b101d6a4531f1af02d2b36e>)
  - Related catalog: [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>)
- **Ingestion pipeline with Kafka for streaming events and Spark for batch**
  - **Partly covered in Season 2 labs** -- Kafka/Spark practice. Recommender-specific event ingestion is unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Introduction to Apache Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a945509bfa7b7946e3537f3>)
- **Schema design for recommendation datasets**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 68.1: Build Kafka + Spark ingestion pipeline into S3 -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)

**Labs still to cover**

- Lab 68.1: Build Kafka + Spark ingestion pipeline into S3

### Module 69 -- Feature Engineering with Feast

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Setting up Feast in Kubernetes (Redis + S3)**
  - **Partly covered in Season 2 labs** -- Feast setup and deployment on AWS. Kubernetes with Redis and S3 is unverified.
  - [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Defining entities, features, and feature views for recommendations**
  - **Partly covered in Season 2 labs** -- Feast feature definitions. Recommender entities and views are unverified.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Materializing offline → online store**
  - **Partly covered in Season 2 labs** -- Introduction to Feast covers materialization. I still need the recommendation feature pipeline for this project.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Handling TTL and freshness in real-time features**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 69.1: Create Feast repository for recommender system and perform online feature lookups -- [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)

**Labs still to cover**

- Lab 69.1: Create Feast repository for recommender system and perform online feature lookups

### Module 70 -- Distributed Training with Ray on Kubernetes

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Ray cluster setup on Kubernetes**
  - **Related practice from the other catalog** -- KubeRay cluster setup.
  - Related catalog: [Ray Cluster on AWS with KubeRay](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba83d4817b1e6be5a709>)
- **Parallelizing model training (matrix factorization, deep learning-based recommenders)**
  - **Related practice from the other catalog** -- Ray distributed training using XGBoost. Parallel recommender training is unverified.
  - Related catalog: [Distributed XGBoost Training with Ray Train](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbabe862d42124e3cd13c>)
- **Ray Tune for hyperparameter optimization**
- **Integrating Ray with MLflow for experiment tracking**
  - **Related practice from the other catalog** -- Ray experiment logging in MLflow.
  - Related catalog: [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)

**Planned lab matches**

- **Practice in the related catalog** -- Lab 70.1: Train collaborative filtering model with Ray on Kubernetes and log runs to MLflow -- [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)

**Labs still to cover**

- Lab 70.1: Train collaborative filtering model with Ray on Kubernetes and log runs to MLflow

### Module 71 -- Orchestrating the Pipeline with Kubeflow

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Writing Kubeflow components for data ingestion, feature generation, model training, evaluation, and deployment**
- **Defining pipeline parameters (dataset, hyperparameters, model type)**
- **Scheduling periodic runs**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 71.1: Build and deploy full Kubeflow Pipeline for recommender system

**Labs still to cover**

- Lab 71.1: Build and deploy full Kubeflow Pipeline for recommender system

### Module 72 -- Model Evaluation & A/B Testing

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Offline evaluation metrics: precision@k, recall@k, MAP, NDCG**
- **Online evaluation: A/B tests with live traffic**
- **Canary deployments and traffic splitting with KFServing**
  - **Related practice from the other catalog** -- Canary deployment for ML microservices. KFServing traffic splitting is unverified.

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 72.1: Deploy two model versions and run A/B test with KFServing

**Labs still to cover**

- Lab 72.1: Deploy two model versions and run A/B test with KFServing

### Module 73 -- Real-Time Serving with KFServing

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Deploying recommendation models as scalable REST endpoints**
  - **Partly covered in Season 2 labs** -- REST model serving and Ray Serve monitoring. KFServing recommender deployment is unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>) · [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Handling feature lookups in real-time requests**
  - **Partly covered in Season 2 labs** -- Online feature lookup in Feast. Integration into the live recommender endpoint is unverified.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Scaling inference with Ray Serve**
  - **Related practice from the other catalog** -- Ray Serve deployment monitoring. Recommender autoscaling is unverified.
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)

**Planned lab matches**

- **Practice in the related catalog** -- Lab 73.1: Deploy recommender system inference service with KFServing and Ray Serve -- [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)

**Labs still to cover**

- Lab 73.1: Deploy recommender system inference service with KFServing and Ray Serve

### Module 74 -- Monitoring & Observability

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Tracking latency, throughput, and error rates for inference services**
  - **Covered in Season 2 labs** -- Instrumentation for API traffic, errors, and latency metrics.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>) · [Monitoring Requests and Errors with Counters](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Prometheus Histograms and Summaries](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)

**Topics still to cover**

- **Monitoring model performance drift in recommendation quality**
  - **Related practice from the other catalog** -- Evidently drift practice. Recommendation quality metrics are unverified.
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Creating Grafana dashboards for user engagement metrics**
  - **Partly covered in Season 2 labs** -- Grafana dashboard setup. Engagement metrics are unverified.
  - [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 74.1: Implement Prometheus/Grafana dashboards for pipeline and serving metrics -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Labs still to cover**

- Lab 74.1: Implement Prometheus/Grafana dashboards for pipeline and serving metrics

### Module 75 -- Cost Optimization & Scaling

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Scaling Ray workers on spot instances**
- **Optimizing Kubernetes autoscaling for batch and inference workloads**
  - **Related practice from the other catalog** -- Kubernetes deployment autoscaling. Separate tuning for batch and inference is unverified.
  - Related catalog: Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))
- **Reducing pipeline execution costs**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 75.1: Configure Kubernetes cluster autoscaler for cost-effective scaling of Ray workers -- Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))

**Labs still to cover**

- Lab 75.1: Configure Kubernetes cluster autoscaler for cost-effective scaling of Ray workers

## Stage 10 -- Deep Learning Pipelines & Model Serving

### Module 76 -- Deep Learning Fundamentals in the MLOps Context

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Understanding compute requirements: CPU vs GPU vs TPU**
  - **Covered in Season 2 labs** -- CPU, GPU and TPU compute planning.
  - [CPU vs GPU vs TPU Compute Planning](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f>)
- **Batch vs online inference**
  - **Covered in Season 2 labs** -- Batch versus online inference trade-offs.
  - [Batch vs Online Inference Trade-offs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f>)
- **Data dependencies and versioning for DL workloads**
  - **Covered in Season 2 labs** -- Data dependencies and versioning for DL.
  - [Data Dependencies and Versioning for DL](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f>)

**Topics still to cover**

- **Why deep learning in production differs from academic DL**
- **Reproducibility in DL pipelines (seed setting, deterministic ops, containerized environments)**
  - **Partly covered in Season 2 labs** -- The course lists environment setup and reproducibility. I still need explicit coverage of seed setting, deterministic operations and the containerized DL workflow together.
  - [DL Environment Setup and Reproducibility](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101fe58c2d39b4479abd0a/6b101fe58c2d39b4479abd0e>) · [Reproducibility in DL Pipelines](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101fe58c2d39b4479abd0a/6b101fe58c2d39b4479abd18>)
  - Related catalog: [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 76.1: DL Environment Setup and Reproducibility Configuration -- [DL Environment Setup and Reproducibility](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101fe58c2d39b4479abd0a/6b101fe58c2d39b4479abd0e>)

**Labs still to cover**

I found equivalents for the planned labs in this module.

### Module 77 -- Data Preprocessing Pipelines for DL

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Scalable preprocessing with Spark or Ray Data**
  - **Covered in Season 2 labs** -- Scalable feature processing examples using Spark and Ray.
  - [Feature Engineering with Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94551d4a49372ba7a6f479>)
  - Related catalog: [Feature Engineering With Ray And AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429e0862d42124e3a33fd>)

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Augmentation strategies for CV, NLP, and audio tasks**
- **Ensuring consistent preprocessing in training & serving (feature parity)**
- **Caching preprocessed datasets for speed and cost optimization**
- **Using tf.data pipelines or PyTorch DataLoader for efficient streaming**

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 77.1: Scalable Preprocessing Pipeline Implementation -- [Feature Engineering with Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94551d4a49372ba7a6f479>)

**Labs still to cover**

I found equivalents for the planned labs in this module.

### Module 78 -- Training Deep Learning Models at Scale

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Multi-GPU training (Data Parallelism, Model Parallelism)**
- **Mixed precision training for performance gains**
- **Distributed training with Ray Train or PyTorch DDP**
  - **Related practice from the other catalog** -- Distributed Ray Train use. PyTorch DDP is unverified.
  - Related catalog: [Distributed XGBoost Training with Ray Train](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbabe862d42124e3cd13c>)
- **Hyperparameter tuning for DL (Ray Tune, Optuna)**
- **Logging metrics, losses, and model artifacts in MLflow**
  - **Related practice from the other catalog** -- Ray and MLflow tracking. Deep learning loss and artifact logging in this workflow is unverified.
  - Related catalog: [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>) · [Machine Learning Model Development and Training with MLFlow Monitoring](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/67cecc5461df213d70b0e0b2>)
- **Handling large datasets with streaming ingestion**
  - **Partly covered in Season 2 labs** -- Streaming and distributed data processing. Streaming DL training ingestion is unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
  - Related catalog: [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 78.1: Distributed DL Training Setup with MLflow Integration -- [Deployment of a Model Training Pipeline and Tracking System with MLflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)

**Labs still to cover**

- Lab 78.1: Distributed DL Training Setup with MLflow Integration

### Module 79 -- Model Packaging & Versioning

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Storing and managing versions in MLflow Model Registry**
  - **Covered in Season 2 labs** -- Versioned artifacts in the MLflow Model Registry.
  - [Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd>) · [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Deploying MLflow for Model Registry on an EC2 instance](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd136cd410bebefcab73>)

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Exporting models in multiple formats: PyTorch (.pt or TorchScript), TensorFlow (SavedModel, TF Lite), ONNX for cross-framework compatibility**
- **Model signatures and schema validation**
- **Automated CI tests for model compatibility before deployment**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 79.1: Model Export and Versioning in MLflow Registry -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)

**Labs still to cover**

- Lab 79.1: Model Export and Versioning in MLflow Registry

### Module 80 -- Serving Deep Learning Models

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Integrating Prometheus metrics for inference performance**
  - **Covered in Season 2 labs** -- Prometheus instrumentation for FastAPI and Ray Serve inference workloads.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)

**Topics still to cover**

- **FastAPI + Uvicorn/Gunicorn for DL inference APIs**
  - **Partly covered in Season 2 labs** -- Deep learning service and FastAPI practice. Uvicorn/Gunicorn details are unverified.
  - [Production ML Pipeline: Image Classification Service on AWS Part 1](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>) · [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Batch vs real-time endpoints**
  - **Partly covered in Season 2 labs** -- Inference modes and serving practice. The two endpoint implementations are unverified.
  - [Batch vs Online Inference Trade-offs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6b101bd3836f22710f65188f>) · [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Using Ray Serve or TorchServe for scaling inference**
  - **Related practice from the other catalog** -- Ray Serve deployment and monitoring. Inference scaling configuration is unverified.
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **GPU scheduling & resource allocation**
- **Handling large models with lazy loading and warmup strategies**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 80.1: DL Model Serving with Ray Serve and Prometheus Integration -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Labs still to cover**

- Lab 80.1: DL Model Serving with Ray Serve and Prometheus Integration

### Module 81 -- GPU Inference Optimization

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **TensorRT optimization**
- **Quantization (dynamic, post-training, quantization-aware)**
- **Model pruning and distillation for latency reduction**
- **Profiling inference performance with NVIDIA Nsight and PyTorch profiler**
- **Serving optimized models in production**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 81.1: TensorRT Optimization and Performance Profiling

**Labs still to cover**

- Lab 81.1: TensorRT Optimization and Performance Profiling

### Module 82 -- CI/CD for Deep Learning Pipelines

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Building inference images with GPU base containers**
- **Testing model performance in staging before promotion**
- **Canary releases for DL models**
  - **Related practice from the other catalog** -- Canary deployment pattern. A GPU/DL-specific implementation is unverified.
- **Automating redeployment when a new model version passes benchmarks**
  - **Partly covered in Season 2 labs** -- CI/CD and registry serving. Benchmark-gated redeployment is unverified.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>) · [Deploying a ML Model from MLflow Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69a1dff26ca8bb65731ae99f>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 82.1: CI/CD Pipeline for DL Models with Canary Deployment -- [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)

**Labs still to cover**

- Lab 82.1: CI/CD Pipeline for DL Models with Canary Deployment

### Module 83 -- Monitoring DL Models in Production

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Latency, throughput, and GPU utilization tracking**
  - **Partly covered in Season 2 labs** -- API/Ray performance instrumentation. GPU utilization is unverified.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Concept drift detection for DL models**
  - **Related practice from the other catalog** -- Evidently drift exercise. Application to DL models is unverified.
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Logging prediction explanations (e.g., Grad-CAM, SHAP for CNNs)**
- **Triggering retraining workflows for DL models**
  - **Partly covered in Season 2 labs** -- Scheduled training. DL drift-triggered retraining is unverified.
  - [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>) · [Deployment of a Model Training Pipeline and Tracking System with MLflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [AF7. Scheduling with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/677249a4b4d4aa86d4824cf2>) · [Deploying a Training Pipeline using Airflow on AWS EC2](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd9325dae610daf8094e>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 83.1: DL Model Monitoring and Drift Detection Setup -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Labs still to cover**

- Lab 83.1: DL Model Monitoring and Drift Detection Setup

## Stage 11 -- Anomaly Detection in Production

### Module 84 -- Project Scaffolding, Environment Setup & Cost Guardrails

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Repository structure for streaming anomaly detection (infra/, services/, features/, mlops/)**
- **Pre-commit hooks, linting, testing (ruff, black, pytest)**
- **AWS CLI profiles, SSM Parameter Store for secrets**
- **AWS Budgets and SNS alerts for infra spend**
- **Automated teardown scripts for all AWS resources**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 84.1: Repository Structure Setup -- [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)
- **Practice in the related catalog** -- Lab 84.2: Development Environment Configuration -- [Containerizing MLFlow Tracking Server with Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a98791b4ad99ed2a46af7>)
- **Practice in the related catalog** -- Lab 84.3: AWS Secrets Management -- [Create a Secret in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e56>)
- **No matching lab found in either reviewed catalog** -- Lab 84.4: Cost Guardrails Implementation

**Labs still to cover**

- Lab 84.1: Repository Structure Setup
- Lab 84.2: Development Environment Configuration
- Lab 84.3: AWS Secrets Management
- Lab 84.4: Cost Guardrails Implementation

### Module 85 -- Streaming Infrastructure with Kafka on AWS EC2

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Deploy 3-broker Kafka cluster with schema registry**
  - **Partly covered in Season 2 labs** -- Kafka introduction. The AWS three-broker and schema registry setup is unverified.
  - [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>)
- **Configure replication factor, ISR, and retention for time-series workloads**
- **Topics: raw_events, anomaly_scores, alerts, dead_letters**
  - **Partly covered in Season 2 labs** -- Kafka application and topics. The project's four named topics are unverified.
  - [Kafka Node.js Application](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7>)
- **Enable Kafka JMX exporter for monitoring**
- **Schema evolution and backward compatibility testing**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 85.1: Kafka Cluster Deployment -- [Introduction to Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94510bbfa7b7946e3536b4>)
- **Partly covered by a Season 2 lab** -- Lab 85.2: Topic Configuration -- [Kafka Node.js Application](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7>)
- **No matching lab found in either reviewed catalog** -- Lab 85.3: Monitoring Setup

**Labs still to cover**

- Lab 85.1: Kafka Cluster Deployment
- Lab 85.2: Topic Configuration
- Lab 85.3: Monitoring Setup

### Module 86 -- Raw Event Storage & Historical Store

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Stream ingestion from Kafka to S3 in partitioned Parquet format (for batch retraining)**
  - **Partly covered in Season 2 labs** -- Kafka streaming and S3 separately. The exact Kafka-to-S3 Parquet pipeline is unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **MongoDB or PostgreSQL for low-latency lookup of recent events**
  - **Partly covered in Season 2 labs** -- MongoDB and PostgreSQL service integration. An anomaly-event lookup benchmark is unverified.
  - [Deploying MongoDB in EC2 Instance as a Data Store](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Deploying MongoDB on AWS EC2 and Storing Local Data](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888c96d6d078b57f0edb8c8>) · [Deployment of FastAPI Application with PostgreSQL Integration](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682736a79acdab3bc50a1f62>)
- **Kafka Connect S3/Mongo/Postgres sinks**
- **TTL indexes for storage cost optimization**
- **Data freshness verification pipelines**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 86.1: S3 Parquet Storage Setup -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **Delivered equivalent in Season 2** -- Lab 86.2: MongoDB/PostgreSQL Configuration -- [Deploying MongoDB in EC2 Instance as a Data Store](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
- **No matching lab found in either reviewed catalog** -- Lab 86.3: Kafka Connect Sinks

**Labs still to cover**

- Lab 86.1: S3 Parquet Storage Setup
- Lab 86.3: Kafka Connect Sinks

### Module 87 -- Experiment Tracking & Model Registry with MLflow

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Version models in MLflow Model Registry**
  - **Covered in Season 2 labs** -- Model registration and versioning in MLflow.
  - [Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd>) · [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Deploying MLflow for Model Registry on an EC2 instance](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd136cd410bebefcab73>)

**Topics still to cover**

- **Deploy MLflow on EC2 with RDS + S3 backend**
  - **Partly covered in Season 2 labs** -- PostgreSQL/S3 tracking and EC2 registry deployment. Managed RDS configuration is unverified.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>) · [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Deploying MLflow for Model Registry on an EC2 instance](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888cd136cd410bebefcab73>)
- **Secure with TLS + Nginx reverse proxy**
- **Log anomaly detection experiments (Isolation Forest, Autoencoders, LSTM, etc.)**
  - **Partly covered in Season 2 labs** -- Experiment logging patterns. Anomaly model training and logging are unverified.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)
- **Expose metrics from MLflow to Prometheus**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 87.1: MLflow Deployment -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)
- **Delivered equivalent in Season 2** -- Lab 87.2: Model Registry Configuration -- [Deploying an MLflow Model Registry on AWS with Pulumi to Store Trained Models](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)

**Labs still to cover**

- Lab 87.1: MLflow Deployment

### Module 88 -- Baseline Model Training & Evaluation

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Use simulated IoT/financial/log data for anomalies**
- **Handle extreme class imbalance**
- **Evaluate with precision-recall curves, F1@fixed recall, anomaly score distributions**
- **Log parameters, metrics, and artifacts to MLflow**
  - **Partly covered in Season 2 labs** -- The course has MLflow experiment tracking practice. The examples use other datasets. I still need this step in the anomaly project.
  - [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)
  - Related catalog: [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>) · [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 88.1: Model Training and Evaluation -- [Deployment of a Model Training Pipeline and Tracking System with MLflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/692c4f681a35130ee9b456fa>)

**Labs still to cover**

- Lab 88.1: Model Training and Evaluation

### Module 89 -- Feature Store with Feast

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Define entities (device_id, account_id) and anomaly-relevant features**
  - **Partly covered in Season 2 labs** -- Feast entities and feature definitions. Anomaly-specific features are unverified.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Use S3 for offline store, Redis for online store**
  - **Partly covered in Season 2 labs** -- AWS Feast and offline/online storage. The exact S3 and Redis pairing is unverified.
  - [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Materialize real-time features for streaming scoring**
  - **Partly covered in Season 2 labs** -- Online materialization and lookup. Integration into real-time anomaly scoring is unverified.
  - [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Monitor feature hit/miss ratio with Prometheus**

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 89.1: Feast Configuration -- [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>)
- **Delivered equivalent in Season 2** -- Lab 89.2: Feature Materialization -- [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)

**Labs still to cover**

I found equivalents for the planned labs in this module.

### Module 90 -- Real-Time Feature Aggregation

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Compute rolling statistics (mean, std dev, min/max) over multiple windows (5 min, 1 hr, 24 hr)**
- **Implement aggregations using Kafka Streams / Faust**
- **Backfill missing features from historical store**
- **Ensure consistency between batch and streaming pipelines**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 90.1: Kafka Streams Aggregation -- [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>)
- **No matching lab found in either reviewed catalog** -- Lab 90.2: Feature Backfilling

**Labs still to cover**

- Lab 90.1: Kafka Streams Aggregation
- Lab 90.2: Feature Backfilling

### Module 91 -- Model Serving — Streaming Anomaly Detection Service

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Kafka consumer fetches features from Feast**
  - **Partly covered in Season 2 labs** -- Consumer groups and Feast lookup are covered separately. The connection is unverified.
  - [Consumer Groups in Apache Kafka](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a9450f523b200e2a42e52c7/6a94511e23b200e2a42e52ec>) · [Introduction to Feast](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61>)
- **Scores events using deployed MLflow model**
  - **Partly covered in Season 2 labs** -- Registry serving and streaming inference are covered separately.
  - [Deploying a ML Model from MLflow Model Registry](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69a1dff26ca8bb65731ae99f>) · [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>)
- **Publishes anomaly scores to Kafka + writes to S3 for audit**
  - **Partly covered in Season 2 labs** -- Real-time scoring and S3 integration in different labs. Kafka publication and S3 auditing together are unverified.
  - [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>) · [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **Dead-letter handling for invalid events**
- **Maintain p95 latency < 200ms**
  - **Partly covered in Season 2 labs** -- ML API load measurement. The specific 200 ms streaming target is unverified.
  - [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 91.1: Kafka Consumer Service -- [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>)
- **Partly covered by a Season 2 lab** -- Lab 91.2: Latency Optimization -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Labs still to cover**

- Lab 91.1: Kafka Consumer Service
- Lab 91.2: Latency Optimization

### Module 92 -- Alerting API with FastAPI

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Expose REST API for on-demand anomaly checks**
  - **Partly covered in Season 2 labs** -- FastAPI model serving. The anomaly-check implementation is unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
- **Endpoint for batch investigation**
  - **Partly covered in Season 2 labs** -- Model prediction API. A batch investigation endpoint is unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
- **API key auth + rate limiting**
  - **Partly covered in Season 2 labs** -- JWT authentication. API keys and rate limiting are unverified.
  - [JWT Authentication with FastAPI and PostgreSQL](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>) · [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Prometheus metrics for API health & anomaly counts**
  - **Partly covered in Season 2 labs** -- API health instrumentation. Anomaly-specific counters are unverified.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 92.1: FastAPI Endpoint Implementation -- [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Partly covered by a Season 2 lab** -- Lab 92.2: Authentication and Metrics -- [Secure ML Inference Gateway with Nginx + JWT + FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 92.2: Authentication and Metrics

### Module 93 -- Containerization & Deployment

I found no dedicated lesson section in the Classes sidebar.

**What we delivered**

- **Containerize services with Docker**
  - **Covered in Season 2 labs** -- Dockerized ML serving and multi-service deployment.
  - [Dockerizing & Deploying ML Microservices in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
  - Related catalog: [Deploying a Machine Learning Model with FastAPI and Docker](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d88641cd3b1c7d03416f3>)

**Topics still to cover**

- **Optimize images for low cold-start latency**
- **Push to ECR with vulnerability scans**
- **Deploy on EC2 Auto Scaling Group or EKS**
  - **Partly covered in Season 2 labs** -- EC2 and K3s deployment. EKS and the EC2 Auto Scaling Group are unverified.
  - [Deploying FastAPI ML Model on an EC2 Instance with Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69163402ef33274791595788>)
  - Related catalog: [DEPLOYING K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2c>)
- **Load balancing via ALB/NLB**
  - **Related practice from the other catalog** -- NGINX Layer 4 and Layer 7 balancing patterns. ALB and NLB are unverified.
  - Related catalog: [Nginx Layer 4 Load Balancing To Kubernetes Worker Nodes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e32>) · [Installation of K3s and Nginx layer 7 load balancing on React-flask Application](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e34>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 93.1: Docker Containerization -- [Dockerizing & Deploying ML Microservices in AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
- **Partly covered by a Season 2 lab** -- Lab 93.2: ECR and Deployment -- [Deploying FastAPI ML Model on an EC2 Instance with Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69163402ef33274791595788>)

**Labs still to cover**

- Lab 93.2: ECR and Deployment

### Module 94 -- CI/CD for Anomaly Detection

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **GitHub Actions workflows for test → build → deploy**
  - **Partly covered in Season 2 labs** -- The course has CI/CD for ML microservices. I still need evidence that the anomaly detection workflow runs its test, build and deploy stages.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>) · [Github Actions Multiple Jobs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69ec9cedbfa7b7946e1e2eda>)
- **Canary deploys with AWS CodeDeploy**
  - **Related practice from the other catalog** -- Canary practice. AWS CodeDeploy integration is unverified.
- **Automated rollback on regression in latency or alert volume**
  - **Partly covered in Season 2 labs** -- Rollback and load measurement. Regression-triggered rollback is unverified.
  - [Instant Model Rollback with Nginx Blue-Green Deployment](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69b083454a49372ba7880564/69b083cd23b200e2a40f94cf>) · [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 94.1: GitHub Actions Workflow -- [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
- **No matching lab found in either reviewed catalog** -- Lab 94.2: Canary Deployment

**Labs still to cover**

- Lab 94.2: Canary Deployment

### Module 95 -- Monitoring & Observability

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Prometheus to scrape metrics from all services**
  - **Partly covered in Season 2 labs** -- Scraping and service discovery are covered. The full anomaly-service target set is unverified.
  - [Prometheus Monitoring with Node Exporter](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>) · [Service Discovery and Relabeling in Prometheus](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Grafana dashboards for: Anomaly detection rate, Consumer lag, Feature freshness, Model scoring latency**
  - **Partly covered in Season 2 labs** -- Dashboarding and FastAPI metrics. Project-specific consumer lag and freshness metrics are unverified.
  - [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>) · [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
- **Alertmanager rules for anomaly spikes & system failures**
  - **Partly covered in Season 2 labs** -- Alertmanager configuration. Anomaly spikes and service rules are unverified.
  - [Alertmanager Configuration](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Adding Rules and Alertmanager Rules in Kubernetes](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 95.1: Prometheus Setup -- [Installing Prometheus with Binary and systemd](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>)
- **Delivered equivalent in Season 2** -- Lab 95.2: Grafana Dashboard Creation -- [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Labs still to cover**

I found equivalents for the planned labs in this module.

### Module 96 -- Load Testing & Latency Optimization

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Simulate high event throughput with Locust/k6**
  - **Partly covered in Season 2 labs** -- Locust load generation for an ML API. Streaming event throughput is unverified.
  - [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
- **Identify bottlenecks in feature lookup, scoring, and Kafka consumers**
  - **Partly covered in Season 2 labs** -- ML application load testing. Kafka and Feast bottleneck isolation is unverified.
  - [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
- **Optimize workers, concurrency, and batch processing**

**Planned lab matches**

- **Delivered equivalent in Season 2** -- Lab 96.1: Load Testing Setup -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
- **Partly covered by a Season 2 lab** -- Lab 96.2: Performance Optimization -- [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)

**Labs still to cover**

- Lab 96.2: Performance Optimization

### Module 97 -- Continual Learning & Drift Detection

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Use Evidently AI for detecting concept drift & data drift**
  - **Related practice from the other catalog** -- Evidently model drift and a separate data drift lab. Evidently for both needs evidence.
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>) · [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>)
- **Retrain model automatically on confirmed drifts**
  - **Partly covered in Season 2 labs** -- Detection and scheduled retraining are covered separately. The trigger is unverified.
  - [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>) · [AF7. Scheduling with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/677249a4b4d4aa86d4824cf2>)
- **Validate retrained model before promotion to production**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 97.1: Evidently AI Setup -- [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Partly covered by a Season 2 lab** -- Lab 97.2: Automated Retraining Pipeline -- [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)

**Labs still to cover**

- Lab 97.1: Evidently AI Setup
- Lab 97.2: Automated Retraining Pipeline

### Module 98 -- Governance, Explainability & Cost Intelligence

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Implement feature contract tests to detect schema drift**
- **Use SHAP/Integrated Gradients for explainability**
- **Track cost per 1K anomaly checks and optimize infrastructure**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 98.2: Explainability Implementation

**Labs still to cover**

- Lab 98.2: Explainability Implementation

## Stage 12 -- Computer Vision Pipeline with Distributed Training & Deployment

### Module 99 -- Problem Definition & Use Cases

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Common CV tasks: image classification, object detection, segmentation**
  - **Partly covered in Season 2 labs** -- Image classification service. Object detection and segmentation are unverified.
  - [Production ML Pipeline: Image Classification Service on AWS Part 1](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Use case selection (e.g., real-time defect detection, product tagging)**
- **Business KPIs vs ML metrics**
- **High-level architecture: ingestion → preprocessing → training → deployment → monitoring**
  - **Partly covered in Season 2 labs** -- CV service and serving observability examples. Complete CV pipeline architecture is unverified.
  - [Production ML Pipeline: Image Classification Service on AWS Part 1](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 99.1: Draft architecture diagram for chosen CV application -- [Production ML Pipeline: Image Classification Service on AWS Part 1](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 99.1: Draft architecture diagram for chosen CV application

### Module 100 -- Data Acquisition & Storage

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Sources: datasets (ImageNet, COCO), customer uploads, camera streams**
- **Batch ingestion from S3 and streaming ingestion with Kafka**
  - **Partly covered in Season 2 labs** -- Kafka streaming and S3 access are covered separately. The CV ingestion pipeline is unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Integration of S3 with Apache Airflow](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **Data storage strategy in cloud (S3 bucket partitioning, lifecycle policies)**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 100.1: Set up S3-based image dataset repository with metadata indexing in PostgreSQL

**Labs still to cover**

- Lab 100.1: Set up S3-based image dataset repository with metadata indexing in PostgreSQL

### Module 101 -- Distributed Training with Ray

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Ray cluster setup for distributed deep learning**
  - **Related practice from the other catalog** -- Ray cluster and distributed XGBoost training. Distributed DL is unverified.
  - Related catalog: [Ray Cluster on AWS with KubeRay](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfba83d4817b1e6be5a709>) · [Distributed XGBoost Training with Ray Train](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbabe862d42124e3cd13c>)
- **Integrating PyTorch DistributedDataParallel (DDP) with Ray**
- **Ray Tune for hyperparameter search (learning rate, batch size, augmentations)**
- **Tracking experiments with MLflow**
  - **Related practice from the other catalog** -- Ray experiment tracking with MLflow.
  - Related catalog: [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 101.1: Train ResNet-based model with Ray on Kubernetes and log results to MLflow -- [Experiment Tracking](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd/68f136b99f04a10ff5138378>)

**Labs still to cover**

- Lab 101.1: Train ResNet-based model with Ray on Kubernetes and log results to MLflow

### Module 102 -- Model Evaluation

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Evaluation metrics for CV (accuracy, mAP, IoU)**
- **Error analysis and confusion matrix interpretation**
- **Logging evaluation artifacts to MLflow**
  - **Related practice from the other catalog** -- MLflow experimentation and evaluation logging in other domains. CV-specific artifacts are unverified.
  - Related catalog: [Saleprice Prediction with XGBoost Regressor and Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a9ab51b4ad99ed2a46b4c>) · [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 102.1: Evaluate trained model and upload confusion matrix & sample predictions to MLflow -- [MLflow Model Evaluation](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68f135569f04a10ff51382bd>)

**Labs still to cover**

- Lab 102.1: Evaluate trained model and upload confusion matrix & sample predictions to MLflow

### Module 103 -- Model Optimization with TensorRT

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Introduction to model compression (quantization, pruning)**
- **Converting PyTorch/TensorFlow models to TensorRT**
- **Benchmarking latency & throughput improvements**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 103.1: Optimize trained model with TensorRT and measure performance gains

**Labs still to cover**

- Lab 103.1: Optimize trained model with TensorRT and measure performance gains

### Module 104 -- Deployment with KFServing

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Containerizing the optimized model**
- **KFServing deployment for scalable inference**
- **GPU scheduling in Kubernetes**
- **Canary deployments for new CV model versions**
  - **Related practice from the other catalog** -- Canary release pattern. CV and KFServing implementation are unverified.

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 104.1: Deploy TensorRT-optimized model on KFServing with GPU autoscaling

**Labs still to cover**

- Lab 104.1: Deploy TensorRT-optimized model on KFServing with GPU autoscaling

### Module 105 -- Real-Time Inference

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Streaming inference pipeline**
  - **Partly covered in Season 2 labs** -- Real-time ML inference with Kafka and Spark. Video/image-specific inference is unverified.
  - [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>)
- **Handling variable versions and resolution**
- **Scaling inference workloads in Kubernetes**
  - **Related practice from the other catalog** -- Kubernetes scaling and application serving. CV inference scaling is unverified.
  - Related catalog: Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>)) · [DEPLOY A SIMPLE FLASK APPLICATION IN KUBERNETES](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e28>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 105.1: Deploy FastAPI service for real-time video object detection with WebSocket streaming -- [Production ML Pipeline: Image Classification Service on AWS Part 1](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 105.1: Deploy FastAPI service for real-time video object detection with WebSocket streaming

### Module 106 -- Monitoring & Drift Detection

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Monitoring inference latency, FPS, and GPU utilization**
  - **Partly covered in Season 2 labs** -- Latency monitoring patterns. FPS and GPU utilization are unverified.
  - [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
  - Related catalog: [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Detecting data distribution drift in images**
  - **Related practice from the other catalog** -- Statistical drift monitoring. Drift detection for images is unverified.
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>)
- **Integrating EvidentlyAI with Prometheus/Grafana**
  - **Related practice from the other catalog** -- Both toolsets have practice. A combined Evidently–Prometheus–Grafana integration is unverified.
  - Related catalog: [Data Drift Monitoring Using Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/682737a71cd3b1c7d0338a2c>) · [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 106.1: Build Grafana dashboards for GPU metrics and drift monitoring -- [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Labs still to cover**

- Lab 106.1: Build Grafana dashboards for GPU metrics and drift monitoring

### Module 107 -- Continuous Training & Automation

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Automating model retraining when drift or degradation is detected**
  - **Partly covered in Season 2 labs** -- Drift monitoring and scheduled training are separate. Automated drift-triggered training is unverified.
  - [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>) · [AF7. Scheduling with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/677249a4b4d4aa86d4824cf2>)
- **Updating TensorRT optimizations in retraining**
- **Kubeflow Pipelines for automated retraining cycles**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 107.1: Create Kubeflow retraining pipeline triggered by drift alerts -- [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)

**Labs still to cover**

- Lab 107.1: Create Kubeflow retraining pipeline triggered by drift alerts

## Stage 13 -- NLP & LLM Engineering at Scale

### Module 108 -- NLP Pipeline Infrastructure

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Design NLP data pipelines**
  - **Partly covered in Season 2 labs** -- NLP text summarization service on AWS. The wider data-pipeline design is unverified.
  - [Production NLP Pipeline: Text Summarization Service on AWS Part 1](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Implement text preprocessing at scale**
- **Handle multilingual data**
- **Build tokenization pipelines**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 108.1: NLP Data Pipeline Design -- [Production NLP Pipeline: Text Summarization Service on AWS Part 1](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Practice in the related catalog** -- Lab 108.2: Scalable Preprocessing -- [Distributed Data Processing with Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbaab862d42124e3cd135>)
- **No matching lab found in either reviewed catalog** -- Lab 108.3: Multilingual Processing
- **No matching lab found in either reviewed catalog** -- Lab 108.4: Tokenization Pipeline

**Labs still to cover**

- Lab 108.1: NLP Data Pipeline Design
- Lab 108.2: Scalable Preprocessing
- Lab 108.3: Multilingual Processing
- Lab 108.4: Tokenization Pipeline

### Module 109 -- Embedding and Vector Store Management

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Generate and manage embeddings**
- **Set up vector databases**
- **Implement embedding updates**
- **Optimize vector search performance**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 109.1: Embedding Generation Pipeline
- **No matching lab found in either reviewed catalog** -- Lab 109.2: Vector Database Setup
- **No matching lab found in either reviewed catalog** -- Lab 109.3: Embedding Update Strategy
- **No matching lab found in either reviewed catalog** -- Lab 109.4: Search Optimization

**Labs still to cover**

- Lab 109.1: Embedding Generation Pipeline
- Lab 109.2: Vector Database Setup
- Lab 109.3: Embedding Update Strategy
- Lab 109.4: Search Optimization

### Module 110 -- RAG Pipeline Architecture

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Design RAG system architecture**
- **Implement retrieval components**
- **Build generation pipelines**
- **Optimize RAG performance**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 110.1: RAG Architecture Design
- **No matching lab found in either reviewed catalog** -- Lab 110.2: Retrieval Component Implementation
- **No matching lab found in either reviewed catalog** -- Lab 110.3: Generation Pipeline
- **No matching lab found in either reviewed catalog** -- Lab 110.4: Performance Optimization

**Labs still to cover**

- Lab 110.1: RAG Architecture Design
- Lab 110.2: Retrieval Component Implementation
- Lab 110.3: Generation Pipeline
- Lab 110.4: Performance Optimization

### Module 111 -- RAG Pipeline Deployment

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Deploy RAG systems to production**
- **Implement caching strategies**
- **Handle RAG system monitoring**
- **Build RAG evaluation frameworks**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 111.1: Production RAG Deployment
- **No matching lab found in either reviewed catalog** -- Lab 111.2: Caching Implementation
- **No matching lab found in either reviewed catalog** -- Lab 111.3: RAG Monitoring Setup
- **No matching lab found in either reviewed catalog** -- Lab 111.4: Evaluation Framework

**Labs still to cover**

- Lab 111.1: Production RAG Deployment
- Lab 111.2: Caching Implementation
- Lab 111.3: RAG Monitoring Setup
- Lab 111.4: Evaluation Framework

### Module 112 -- LLM Fine-Tuning Pipelines

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Set up LLM fine-tuning infrastructure**
  - **Related practice from the other catalog** -- LoRA fine-tuning exercise. Dedicated deployment and pipeline infrastructure are unverified.
  - Related catalog: [Parameter-Efficient Fine-Tuning (PEFT) with LoRA](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c433d1d4817b1e6be314fc/68c433f9862d42124e3a36d4>)
- **Implement parameter-efficient fine-tuning**
  - **Related practice from the other catalog** -- Parameter-efficient fine-tuning with LoRA.
  - Related catalog: [Parameter-Efficient Fine-Tuning (PEFT) with LoRA](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c433d1d4817b1e6be314fc/68c433f9862d42124e3a36d4>)
- **Build training data pipelines**
- **Track fine-tuning experiments**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 112.1: Fine-Tuning Infrastructure
- **Practice in the related catalog** -- Lab 112.2: LoRA/QLoRA Implementation -- [Parameter-Efficient Fine-Tuning (PEFT) with LoRA](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c433d1d4817b1e6be314fc/68c433f9862d42124e3a36d4>)
- **No matching lab found in either reviewed catalog** -- Lab 112.3: Training Data Pipeline
- **Practice in the related catalog** -- Lab 112.4: Experiment Tracking -- [Experiment Tracking with MLflow in Ray](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68dfbacbbafabfe2cbb1f55a>)

**Labs still to cover**

- Lab 112.1: Fine-Tuning Infrastructure
- Lab 112.2: LoRA/QLoRA Implementation
- Lab 112.3: Training Data Pipeline
- Lab 112.4: Experiment Tracking

### Module 113 -- LLM Serving and Inference

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Deploy LLMs with vLLM/TGI**
- **Implement efficient batching**
- **Configure model quantization**
- **Optimize inference performance**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 113.1: vLLM Deployment
- **No matching lab found in either reviewed catalog** -- Lab 113.2: TGI Configuration
- **No matching lab found in either reviewed catalog** -- Lab 113.3: Quantization Setup
- **No matching lab found in either reviewed catalog** -- Lab 113.4: Performance Tuning

**Labs still to cover**

- Lab 113.1: vLLM Deployment
- Lab 113.2: TGI Configuration
- Lab 113.3: Quantization Setup
- Lab 113.4: Performance Tuning

### Module 114 -- LLM Monitoring and Evaluation

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Implement LLM output monitoring**
- **Build evaluation pipelines**
- **Track model quality metrics**
- **Handle prompt drift detection**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 114.1: Output Monitoring Setup
- **No matching lab found in either reviewed catalog** -- Lab 114.2: Evaluation Pipeline
- **No matching lab found in either reviewed catalog** -- Lab 114.3: Quality Metrics Tracking
- **Practice in the related catalog** -- Lab 114.4: Drift Detection -- [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)

**Labs still to cover**

- Lab 114.1: Output Monitoring Setup
- Lab 114.2: Evaluation Pipeline
- Lab 114.3: Quality Metrics Tracking
- Lab 114.4: Drift Detection

## Stage 14 -- Time Series Prediction Pipeline in Edge Deployment

### Module 115 -- Time Series Data Infrastructure

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Design time series data pipelines**
  - **Partly covered in Season 2 labs** -- Streaming and batch pipeline patterns. A time-series-specific pipeline is unverified.
  - [Building a Real-Time Streaming Pipeline with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94552e4a49372ba7a6f487>) · [Airflow for ETL and Data Lake Management](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc>)
- **Handle temporal data quality**
- **Implement data resampling strategies**
- **Build feature engineering for time series**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 115.1: Time Series Data Pipeline -- [Airflow for ETL and Data Lake Management](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/6772492f7618d7967b762348>)
- **No matching lab found in either reviewed catalog** -- Lab 115.2: Temporal Data Quality
- **No matching lab found in either reviewed catalog** -- Lab 115.3: Resampling Strategies
- **Practice in the related catalog** -- Lab 115.4: Feature Engineering -- [Deploying a Feature Engineering Pipeline with Airflow on EC2](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888ca3c25dae610daf80901>)

**Labs still to cover**

- Lab 115.1: Time Series Data Pipeline
- Lab 115.2: Temporal Data Quality
- Lab 115.3: Resampling Strategies
- Lab 115.4: Feature Engineering

### Module 116 -- Time Series Model Development

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Build forecasting models at scale**
- **Implement multiple forecasting approaches**
- **Handle seasonality and trends**
- **Evaluate forecast accuracy**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 116.1: Scalable Model Training
- **Practice in the related catalog** -- Lab 116.2: Multi-Model Implementation -- [Customer Churn Prediction Tracking with MLflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675a962f1b4ad99ed2a46abc/675a97cd1b4ad99ed2a46adf>)
- **No matching lab found in either reviewed catalog** -- Lab 116.3: Seasonality Handling
- **Practice in the related catalog** -- Lab 116.4: Accuracy Evaluation -- [Machine Learning Model Development and Training with MLFlow Monitoring](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/67cecc5461df213d70b0e0b2>)

**Labs still to cover**

- Lab 116.1: Scalable Model Training
- Lab 116.2: Multi-Model Implementation
- Lab 116.3: Seasonality Handling
- Lab 116.4: Accuracy Evaluation

### Module 117 -- Time Series Model Deployment

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Deploy forecasting models**
  - **Partly covered in Season 2 labs** -- Model-serving deployment pattern. Forecast-specific deployment is unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>) · [Deploying FastAPI ML Model on an EC2 Instance with Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69163402ef33274791595788>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)
- **Implement real-time predictions**
  - **Partly covered in Season 2 labs** -- Real-time ML prediction pattern. Forecasts are unverified.
  - [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>)
- **Handle forecast updates**
- **Build prediction APIs**
  - **Partly covered in Season 2 labs** -- Prediction API pattern. Forecasting-specific API design is unverified.
  - [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
  - Related catalog: [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/682d85919acdab3bc50aafcb/682d87309acdab3bc50aaff3>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 117.1: Model Deployment Pipeline -- [Deploying a Scalable ML Model Serving Application with FastAPI on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)
- **Partly covered by a Season 2 lab** -- Lab 117.2: Real-Time Prediction Service -- [Real-Time ML Inference with Kafka and Spark](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6a945485bfa7b7946e3537a4/6a94554323b200e2a42e54b3>)
- **No matching lab found in either reviewed catalog** -- Lab 117.3: Forecast Update Strategy
- **Partly covered by a Season 2 lab** -- Lab 117.4: API Implementation -- [Production-Ready ML Model Serving with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed>)

**Labs still to cover**

- Lab 117.1: Model Deployment Pipeline
- Lab 117.2: Real-Time Prediction Service
- Lab 117.3: Forecast Update Strategy
- Lab 117.4: API Implementation

### Module 118 -- Time Series Monitoring and Retraining

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Monitor forecast quality**
- **Detect concept drift**
  - **Related practice from the other catalog** -- Concept drift monitoring in other model contexts. Time-series drift is unverified.
  - Related catalog: [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Implement automated retraining**
  - **Partly covered in Season 2 labs** -- Scheduled retraining pattern. Forecasting implementation is unverified.
  - [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)
  - Related catalog: [AF7. Scheduling with Apache Airflow](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6772464f7618d7967b76231e/677249a4b4d4aa86d4824cf2>)
- **Build forecast dashboards**
  - **Partly covered in Season 2 labs** -- Dashboard setup. Forecast error and performance dashboards are unverified.
  - [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 118.1: Forecast Quality Monitoring
- **Practice in the related catalog** -- Lab 118.2: Drift Detection Setup -- [Model Drift Monitoring with Evidently AI](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/6827386e3496c0a4989e4081>)
- **Partly covered by a Season 2 lab** -- Lab 118.3: Automated Retraining Pipeline -- [Scheduling with Apache Airflow/Scheduled Model Retraining and Batch Prediction](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695ac3b8d51b36f43c9d14dc/6a45372623b200e2a424e5cd>)
- **Partly covered by a Season 2 lab** -- Lab 118.4: Dashboard Creation -- [Getting Started with Grafana and Your First Dashboard](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Labs still to cover**

- Lab 118.1: Forecast Quality Monitoring
- Lab 118.2: Drift Detection Setup
- Lab 118.3: Automated Retraining Pipeline
- Lab 118.4: Dashboard Creation

## Stage 15 -- Advanced Operational MLOps Practices

### Module 119 -- Self-Healing ML Pipelines

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Design self-healing architecture**
- **Implement automatic failure recovery**
  - **Partly covered in Season 2 labs** -- Container restart and rollback patterns. Pipeline-wide automatic recovery is unverified.
  - [Docker Container Restart Policies for ML Workloads](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
  - Related catalog: [Docker Container Restart Policies](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/675ff1d7b4d4aa86d4812f7e/675ff2df7618d7967b750b50>) · [Rolling Updates and Rollbacks](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e46>)
- **Build adaptive data pipelines**
- **Create self-monitoring systems**
  - **Related practice from the other catalog** -- Monitoring examples for application and Ray serving. A self-monitoring pipeline remains unverified.
  - Related catalog: [Deploying a FastAPI App with Monitoring on AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67ceca928dacb1079927373b/67d55c758dacb1079927dae6>) · [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 119.1: Self-Healing Architecture Design
- **Partly covered by a Season 2 lab** -- Lab 119.2: Failure Recovery Implementation -- [Automatic Restart of ML Training Containers](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6958eb5724994036527d9471>)
- **No matching lab found in either reviewed catalog** -- Lab 119.3: Adaptive Pipeline Development
- **Partly covered by a Season 2 lab** -- Lab 119.4: Self-Monitoring Setup -- [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)

**Labs still to cover**

- Lab 119.1: Self-Healing Architecture Design
- Lab 119.2: Failure Recovery Implementation
- Lab 119.3: Adaptive Pipeline Development
- Lab 119.4: Self-Monitoring Setup

### Module 120 -- Multi-Model Systems

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Design multi-model architectures**
  - **Partly covered in Season 2 labs** -- ML microservices and Ray Serve patterns. A multi-model system design is unverified.
  - [Understanding Microservice Architecture for Machine Learning Applications](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
  - Related catalog: [Microservice Architecture for ML Applications](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c91dbed4817b1e6be3ac24/68c91f35bafabfe2cbaff66c>) · [Monitoring for Ray Serve Deployment with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c4279e862d42124e3a32c5/68c429f9d4817b1e6be3125f>)
- **Implement model ensemble serving**
- **Build model routing systems**
- **Handle model dependency management**

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 120.1: Multi-Model System Design -- [Understanding Microservice Architecture for Machine Learning Applications](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0>)
- **No matching lab found in either reviewed catalog** -- Lab 120.2: Ensemble Serving Implementation
- **No matching lab found in either reviewed catalog** -- Lab 120.3: Model Routing Logic
- **No matching lab found in either reviewed catalog** -- Lab 120.4: Dependency Management

**Labs still to cover**

- Lab 120.1: Multi-Model System Design
- Lab 120.2: Ensemble Serving Implementation
- Lab 120.3: Model Routing Logic
- Lab 120.4: Dependency Management

### Module 121 -- Enterprise ML Platform Design

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Design enterprise ML platforms**
- **Implement multi-tenancy**
- **Build governance frameworks**
- **Create platform abstractions**

**Planned lab matches**

- **Practice in the related catalog** -- Lab 121.1: Platform Architecture Design -- [Microservice Architecture for ML Applications](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68c91dbed4817b1e6be3ac24/68c91f35bafabfe2cbaff66c>)
- **No matching lab found in either reviewed catalog** -- Lab 121.2: Multi-Tenancy Implementation
- **No matching lab found in either reviewed catalog** -- Lab 121.3: Governance Framework
- **No matching lab found in either reviewed catalog** -- Lab 121.4: Platform API Design

**Labs still to cover**

- Lab 121.1: Platform Architecture Design
- Lab 121.2: Multi-Tenancy Implementation
- Lab 121.3: Governance Framework
- Lab 121.4: Platform API Design

### Module 122 -- Cost Optimization for ML

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

I found no class sample, lesson-title lead or lab activity for the topics below.

- **Implement cost tracking for ML**
- **Optimize compute resource usage**
- **Build cost-aware scheduling**
- **Design cost allocation systems**

**Planned lab matches**

- **No matching lab found in either reviewed catalog** -- Lab 122.1: Cost Tracking Implementation
- **Practice in the related catalog** -- Lab 122.2: Resource Optimization -- Autoscaling a Deployment in Kubernetes ([module listing](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24>))
- **No matching lab found in either reviewed catalog** -- Lab 122.3: Cost-Aware Scheduling
- **No matching lab found in either reviewed catalog** -- Lab 122.4: Cost Allocation System

**Labs still to cover**

- Lab 122.1: Cost Tracking Implementation
- Lab 122.2: Resource Optimization
- Lab 122.3: Cost-Aware Scheduling
- Lab 122.4: Cost Allocation System

### Module 123 -- ML System Reliability

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Design for high availability**
  - **Partly covered in Season 2 labs** -- Redundant network/service exposure building blocks. End-to-end ML high availability is unverified.
  - [Building a Three-Tier Network VPC](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93>)
  - Related catalog: [Nginx Layer 4 Load Balancing To Kubernetes Worker Nodes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e32>)
- **Implement disaster recovery**
- **Build chaos engineering for ML**
- **Create SLA management systems**
  - **Partly covered in Season 2 labs** -- SLI/SLO/SLA concepts and alerting. SLA management workflows are unverified.
  - [Introduction to Observability and SLI/SLO/SLA](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df8526bfa7b7946e1c7190>) · [Grafana Alerting: Rules, Contact Points, and Notification Policies](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69df84b8bfa7b7946e1c7163>)

**Planned lab matches**

- **Practice in the related catalog** -- Lab 123.1: High Availability Design -- [Nginx Layer 4 Load Balancing To Kubernetes Worker Nodes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e32>)
- **No matching lab found in either reviewed catalog** -- Lab 123.2: Disaster Recovery Setup
- **No matching lab found in either reviewed catalog** -- Lab 123.3: Chaos Engineering Implementation
- **Practice in the related catalog** -- Lab 123.4: SLA Management -- [Introduction to Observability and SLI/SLO/SLA](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/67f6670e684810ef1327a3e4/67f66720684810ef1327a3eb>)

**Labs still to cover**

- Lab 123.1: High Availability Design
- Lab 123.2: Disaster Recovery Setup
- Lab 123.3: Chaos Engineering Implementation
- Lab 123.4: SLA Management

### Module 124 -- Capstone: Enterprise ML System

I found no dedicated lesson section in the Classes sidebar.

**Topics still to cover**

- **Design complete enterprise ML system**
- **Implement all MLOps best practices**
  - **Partly covered in Season 2 labs** -- End-to-end Kubernetes workflow and CI/CD practice. Enterprise capstone practices are unverified as a whole.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
  - Related catalog: [MLOps Workflow in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68dfbec7d4817b1e6be5a837>)
- **Build production-ready infrastructure**
  - **Partly covered in Season 2 labs** -- IaC and cluster deployment. Complete production enterprise infrastructure is unverified.
  - [AWS Infrastructure with GitHub Actions and SSH Access](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a15119c>)
  - Related catalog: [AUTOMATED DEPLOYMENT OF K3S ON AWS](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68daba57bafabfe2cbb18e2e>)
- **Demonstrate end-to-end capabilities**
  - **Partly covered in Season 2 labs** -- Existing workflow exercises can support the capstone. A matching capstone lab is unverified.
  - [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)
  - Related catalog: [MLOps Workflow in Kubernetes](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/68daba57bafabfe2cbb18e24/68dfbec7d4817b1e6be5a837>)

**Planned lab matches**

- **Partly covered by a Season 2 lab** -- Lab 124.1: System Architecture Design -- [Capstone Exam: ModelServe (Blank)](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69eb91d3bfa7b7946e1e1175/69eb92104a49372ba78f8315>)
- **Practice in the related catalog** -- Lab 124.2: Infrastructure Implementation -- [AWS Infrastructure with GitHub Actions and SSH Access](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/683596d89acdab3bc50b22aa/68359ab59acdab3bc50b2323>)
- **Practice in the related catalog** -- Lab 124.3: Pipeline Development -- [Deploying a Feature Engineering Pipeline with Airflow on EC2](<https://poridhi.io/lab-group-modules/675a86c21b4ad99ed2a466ec/6888c91f6d078b57f0edb8c2/6888ca3c25dae610daf80901>)
- **Partly covered by a Season 2 lab** -- Lab 124.4: Production Deployment -- [Capstone Exam: ModelServe (Blank)](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69eb91d3bfa7b7946e1e1175/69eb92104a49372ba78f8315>)
- **No matching lab found in either reviewed catalog** -- Lab 124.5: Documentation and Presentation

**Labs still to cover**

- Lab 124.1: System Architecture Design
- Lab 124.2: Infrastructure Implementation
- Lab 124.3: Pipeline Development
- Lab 124.4: Production Deployment
- Lab 124.5: Documentation and Presentation

## Uncategorized and cross-cutting material

- **ML System Design and Container Networking** -- I found nine class links in these two sidebar sections outside the 124 roadmap modules.
- **Additional lab material** -- The official catalog has supporting ML refreshers, challenges and network namespace exercises that may support several topics without matching one roadmap lab number.
- **Canary deployment** -- The card title says canary deployment. Its detail description describes Docker restart policies. I kept the canary deliverables open. [Canary Deployment for ML Microservices](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5cc>)
- **Capstone** -- I found a ModelServe exam placeholder. The enterprise architecture, deployment, pipeline and presentation deliverables remain open. [Capstone Exam: ModelServe (Blank)](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/69eb91d3bfa7b7946e1e1175/69eb92104a49372ba78f8315>)
- **Class coverage evidence** -- The remaining 66 lesson pages are listed by title. Additional coverage may be visible in their recordings.
