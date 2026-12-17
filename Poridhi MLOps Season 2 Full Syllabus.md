# Poridhi MLOps Season 2 — Full syllabus

**15 stages · 124 expanded modules · 511 topics · 307 planned lab groups**

The Roadmap header displays **88 modules**. Opening all 15 milestones produced **124 module cards**. The counts below use the expanded cards and their displayed topic and lab lists. [Poridhi course page](https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/0)

| Stage | Modules | Topics | Planned lab groups |
| --- | ---: | ---: | ---: |
| [1. MLOps & Cloud Foundations](<#stage-1--mlops--cloud-foundations>) | 6 | 26 | 24 |
| [2. AWS Cloud Infrastructure for ML](<#stage-2--aws-cloud-infrastructure-for-ml>) | 6 | 25 | 24 |
| [3. Docker & Containerization for MLOps](<#stage-3--docker--containerization-for-mlops>) | 7 | 34 | 28 |
| [4. Data Engineering for MLOps (Kafka, Spark, Batch & Streaming Pipelines, Data Quality)](<#stage-4--data-engineering-for-mlops-kafka-spark-batch--streaming-pipelines-data-quality>) | 7 | 39 | 22 |
| [5. Fraud Detection Pipeline on AWS (End-to-End Real-Time ML Pipeline)](<#stage-5--fraud-detection-pipeline-on-aws-end-to-end-real-time-ml-pipeline>) | 14 | 54 | 53 |
| [6. Kubernetes for MLOps (Poridhi k8s Cluster, EKS)](<#stage-6--kubernetes-for-mlops-poridhi-k8s-cluster-eks>) | 8 | 31 | 9 |
| [7. Kubeflow Pipelines for End-to-End Orchestration on Kubernetes](<#stage-7--kubeflow-pipelines-for-end-to-end-orchestration-on-kubernetes>) | 9 | 36 | 9 |
| [8. Distributed Computing for ML with Ray](<#stage-8--distributed-computing-for-ml-with-ray>) | 9 | 34 | 9 |
| [9. Building a Scalable Recommender System Pipeline](<#stage-9--building-a-scalable-recommender-system-pipeline>) | 9 | 31 | 9 |
| [10. Deep Learning Pipelines & Model Serving](<#stage-10--deep-learning-pipelines--model-serving>) | 8 | 40 | 8 |
| [11. Anomaly Detection in Production](<#stage-11--anomaly-detection-in-production>) | 15 | 63 | 34 |
| [12. Computer Vision Pipeline with Distributed Training & Deployment](<#stage-12--computer-vision-pipeline-with-distributed-training--deployment>) | 9 | 30 | 9 |
| [13. NLP & LLM Engineering at Scale](<#stage-13--nlp--llm-engineering-at-scale>) | 7 | 28 | 28 |
| [14. Time Series Prediction Pipeline in Edge Deployment](<#stage-14--time-series-prediction-pipeline-in-edge-deployment>) | 4 | 16 | 16 |
| [15. Advanced Operational MLOps Practices](<#stage-15--advanced-operational-mlops-practices>) | 6 | 24 | 25 |

## Stage 1 — MLOps & Cloud Foundations

### Module 1 — Experiment Tracking & Model Metadata Management (MLflow)

**Subtopics**

- MLflow components: tracking, registry, models, projects
- Deploy MLflow on AWS EC2 with RDS (Postgres) and S3 artifact storage
- Authentication and TLS setup with Nginx reverse proxy
- Logging metrics, parameters, and artifacts
- Integrating MLflow with scikit-learn, PyTorch, TensorFlow

**Planned lab groups**

- Lab 1.1: MLflow Server Setup on AWS EC2
- Lab 1.2: RDS and S3 Backend Configuration
- Lab 1.3: Nginx Reverse Proxy with TLS
- Lab 1.4: Experiment Logging with Multiple Frameworks

### Module 2 — Data & Pipeline Versioning (DVC, git-lfs)

**Subtopics**

- Versioning datasets alongside code
- Using DVC with S3 remote storage
- Git LFS for large file handling
- Data lineage and reproducibility with DVC
- Integrating DVC with MLflow

**Planned lab groups**

- Lab 2.1: DVC Installation and S3 Configuration
- Lab 2.2: Dataset Versioning Workflow
- Lab 2.3: Git LFS Setup for Large Files
- Lab 2.4: DVC-MLflow Integration

### Module 3 — Feature Stores & Databases (Feast, Redis, Postgres)

**Subtopics**

- Feature store fundamentals: entities, feature views, materialization
- Deploy Feast with S3 offline store and Redis online store on AWS
- Freshness metrics and monitoring feature health
- Online/offline feature consistency

**Planned lab groups**

- Lab 3.1: Feast Installation and Configuration
- Lab 3.2: S3 Offline Store Setup
- Lab 3.3: Redis Online Store Configuration
- Lab 3.4: Feature Freshness Monitoring

### Module 4 — API Development with FastAPI for Model Serving

**Subtopics**

- Designing inference APIs for ML models
- Loading and serving MLflow-registered models in FastAPI
- Securing endpoints with API keys and rate limiting
- Instrumentation with Prometheus metrics endpoints

**Planned lab groups**

- Lab 4.1: FastAPI Project Setup
- Lab 4.2: MLflow Model Integration
- Lab 4.3: API Security Implementation
- Lab 4.4: Prometheus Metrics Integration

### Module 5 — CI/CD for ML Services

**Subtopics**

- GitHub Actions workflows for ML model CI
- Docker build & push to AWS ECR
- Canary and blue/green deployment strategies overview
- Connecting CI/CD with MLFlow model promotion

**Planned lab groups**

- Lab 5.1: GitHub Actions Workflow Setup
- Lab 5.2: Docker Build and ECR Push
- Lab 5.3: Deployment Strategy Implementation
- Lab 5.4: MLflow Model Promotion Pipeline

### Module 6 — Monitoring & Observability for ML Systems

**Subtopics**

- Metrics: infra, application, model
- Deploy Prometheus & Grafana on AWS EC2
- Dashboarding model accuracy, latency, drift indicators
- Alerting with Alertmanager + SNS

**Planned lab groups**

- Lab 6.1: Prometheus Deployment on EC2
- Lab 6.2: Grafana Dashboard Creation
- Lab 6.3: Model Metrics Configuration
- Lab 6.4: Alertmanager and SNS Integration

## Stage 2 — AWS Cloud Infrastructure for ML

### Module 7 — AWS Fundamentals for MLOps

**Subtopics**

- AWS global infrastructure overview
- Regions, AZs, VPC basics
- IAM essentials (users, roles, policies, least privilege)
- Cost guardrails: Budgets, billing alerts, tagging strategies

**Planned lab groups**

- Lab 7.1: AWS Account Setup and Configuration
- Lab 7.2: VPC and Networking Basics
- Lab 7.3: IAM Policy Configuration
- Lab 7.4: Cost Management Setup

### Module 8 — Compute & Storage for ML

**Subtopics**

- EC2 instance types for ML workloads
- Configuring S3 buckets for ML data and artifacts
- S3 lifecycle policies & storage classes
- Using RDS (Postgres/MySQL) for ML metadata

**Planned lab groups**

- Lab 8.1: EC2 Instance Selection and Setup
- Lab 8.2: S3 Bucket Configuration for ML
- Lab 8.3: S3 Lifecycle Policies
- Lab 8.4: RDS Setup for ML Metadata

### Module 9 — Networking for ML Systems

**Subtopics**

- VPC design for ML workloads
- Subnets (public vs private), route tables, NAT gateways
- Security groups and NACLs
- PrivateLink and VPC endpoints for secure AWS service access

**Planned lab groups**

- Lab 9.1: VPC Architecture for ML
- Lab 9.2: Subnet and Routing Configuration
- Lab 9.3: Security Groups and NACLs
- Lab 9.4: VPC Endpoints Setup

### Module 10 — Load Balancing, Scaling & Reliability

**Subtopics**

- Elastic Load Balancing (ALB/NLB) for ML APIs
- Auto Scaling Groups for serving workloads
- Scaling policies for latency, CPU, or custom metrics
- High availability patterns in AWS

**Planned lab groups**

- Lab 10.1: Load Balancer Configuration
- Lab 10.2: Auto Scaling Group Setup
- Lab 10.3: Custom Scaling Policies
- Lab 10.4: High Availability Implementation

### Module 11 — Infrastructure as Code for AWS

**Subtopics**

- Terraform & Pulumi basics for AWS infra
- Modular infrastructure patterns
- Using variables, workspaces, and state management
- CI/CD for IaC

**Planned lab groups**

- Lab 11.1: Terraform/Pulumi Setup
- Lab 11.2: Modular Infrastructure Patterns
- Lab 11.3: State Management Configuration
- Lab 11.4: CI/CD for Infrastructure

### Module 12 — Security, Compliance & Cost Optimization

**Subtopics**

- Encrypting data in transit & at rest (KMS, ACM)
- WAF & Shield for API security
- GuardDuty for threat detection
- Cost optimization strategies for EC2, S3, RDS
- Instance right-sizing & Spot Instances

**Planned lab groups**

- Lab 12.1: KMS and ACM Configuration
- Lab 12.2: WAF and Shield Setup
- Lab 12.3: GuardDuty Implementation
- Lab 12.4: Cost Optimization Strategies

## Stage 3 — Docker & Containerization for MLOps

### Module 13 — Docker Fundamentals for ML Workloads

**Subtopics**

- What is containerization and why it matters in MLOps
- Comparing VMs and containers (pros, cons, resource usage)
- Installing and configuring Docker for development
- Understanding images, containers, layers, and registries
- The role of containerization in reproducible ML experiments

**Planned lab groups**

- Lab 13.1: Docker Installation and Configuration
- Lab 13.2: Container vs VM Comparison
- Lab 13.3: Image and Container Management
- Lab 13.4: Reproducible ML Environment Setup

### Module 14 — Writing Dockerfiles for ML Applications

**Subtopics**

- Best practices for structuring Dockerfiles for Python/ML projects
- Multi-stage builds to reduce image size
- Managing Python dependencies with pip, poetry, or conda in containers
- Using .dockerignore to reduce build context size
- Incorporating system-level dependencies (OpenCV, CUDA libraries, etc.)

**Planned lab groups**

- Lab 14.1: ML Dockerfile Best Practices
- Lab 14.2: Multi-Stage Build Implementation
- Lab 14.3: Dependency Management Strategies
- Lab 14.4: System Dependencies Integration

### Module 15 — Containerizing ML APIs and Batch Jobs

**Subtopics**

- Packaging a FastAPI model-serving service into a container
- Building containers for data preprocessing and ETL jobs
- Entrypoints and CMD for batch processing containers
- Passing environment variables and secrets securely
- Performance considerations (CPU pinning, memory limits, caching layers)

**Planned lab groups**

- Lab 15.1: FastAPI Service Containerization
- Lab 15.2: Batch Job Container Setup
- Lab 15.3: Environment Variables and Secrets
- Lab 15.4: Performance Optimization

### Module 16 — Managing Docker Images & Registries

**Subtopics**

- Using Docker Hub, AWS ECR
- Versioning ML service images for rollback and reproducibility
- Image scanning for vulnerabilities (Trivy, Grype)
- Automating builds and pushes via CI/CD pipelines
- Cleaning up unused images and layers to reduce costs

**Planned lab groups**

- Lab 16.1: Docker Hub and ECR Setup
- Lab 16.2: Image Versioning Strategy
- Lab 16.3: Vulnerability Scanning
- Lab 16.4: CI/CD Integration

### Module 17 — Multi-Container Architectures for ML Systems

**Subtopics**

- Using Docker Compose for local multi-service ML stacks (API + DB + monitoring)
- Defining service dependencies (e.g., FastAPI + Redis + MLflow + Kafka)
- Networking containers together
- Sharing volumes for feature stores and artifact storage
- Local dev workflow for end-to-end pipelines

**Planned lab groups**

- Lab 17.1: Docker Compose ML Stack Setup
- Lab 17.2: Service Dependencies Configuration
- Lab 17.3: Container Networking
- Lab 17.4: Volume Management for ML Data

### Module 18 — GPU-Accelerated Containers for ML/DL

**Subtopics**

- Installing NVIDIA Container Toolkit for GPU support
- Building CUDA-enabled images for PyTorch/TensorFlow
- GPU resource isolation in Docker
- Testing and benchmarking GPU containers locally before cloud deployment

**Planned lab groups**

- Lab 18.1: NVIDIA Container Toolkit Setup
- Lab 18.2: CUDA-Enabled Image Building
- Lab 18.3: GPU Resource Management
- Lab 18.4: GPU Container Benchmarking

### Module 19 — Debugging & Optimizing Containers

**Subtopics**

- Inspecting running containers (logs, exec, stats)
- Measuring container resource usage (CPU, memory, GPU, network)
- Reducing cold-start latency for ML APIs
- Caching dependencies for faster builds
- Handling container crashes and restart policies

**Planned lab groups**

- Lab 19.1: Container Inspection and Debugging
- Lab 19.2: Resource Usage Monitoring
- Lab 19.3: Cold-Start Optimization
- Lab 19.4: Restart Policy Configuration

## Stage 4 — Data Engineering for MLOps (Kafka, Spark, Batch & Streaming Pipelines, Data Quality)

### Module 20 — Data Engineering Concepts for MLOps

**Subtopics**

- The role of data engineering in production ML systems
- Batch vs streaming pipelines in ML use cases
- Latency, throughput, and freshness trade-offs
- Data schema evolution and governance for ML
- Common pitfalls (e.g., train–serve skew, stale features, poor data quality)

**Planned lab groups**

- Lab 20.1: Data Engineering Architecture Design
- Lab 20.2: Pipeline Trade-off Analysis

### Module 21 — Event Streaming with Kafka

**Subtopics**

- Kafka architecture for ML: brokers, topics, partitions, replication
- Kafka KRaft vs ZooKeeper mode
- Designing topics for ML use cases (keying, partitioning, retention)
- Installing Kafka (local + AWS EC2)
- Producers & consumers in Python (confluent-kafka, aiokafka)
- Kafka Connect for ingestion (S3 sink, JDBC sink)
- Schema Registry (Avro/Protobuf/JSON) for ML feature contracts
- Metrics & monitoring (lag, ISR, partition skew)

**Planned lab groups**

- Lab 21.1: Kafka Installation and Configuration
- Lab 21.2: Producer and Consumer Implementation
- Lab 21.3: Schema Registry Setup
- Lab 21.4: Monitoring Configuration

### Module 22 — Batch Processing with Apache Spark

**Subtopics**

- Spark fundamentals (RDD vs DataFrame API)
- Reading from S3, JDBC, and Kafka
- Transformations for ML (feature engineering in Spark)
- Writing partitioned Parquet to S3 for offline ML training
- Spark on AWS EMR vs standalone cluster on EC2
- Optimization techniques (partitioning, bucketing, caching)

**Planned lab groups**

- Lab 22.1: Spark Environment Setup
- Lab 22.2: DataFrame Operations for ML
- Lab 22.3: S3 Integration
- Lab 22.4: Performance Optimization

### Module 23 — Streaming Feature Pipelines

**Subtopics**

- Use cases for streaming in ML (fraud detection, recommender freshness, real-time personalization)
- Building sliding window aggregations with Kafka Streams & Faust
- Joining real-time data with static reference datasets
- Handling late/out-of-order data
- Monitoring freshness & processing latency

**Planned lab groups**

- Lab 23.1: Kafka Streams Aggregation
- Lab 23.2: Real-Time Feature Pipeline
- Lab 23.3: Latency Monitoring

### Module 24 — Data Quality for ML

**Subtopics**

- Why ML needs stricter data quality checks
- Great Expectations for batch pipelines
- Pandera for Python dataframe validation
- Detecting drift at the data layer (statistical checks pre-model)
- Automated quality gates in CI/CD pipelines

**Planned lab groups**

- Lab 24.1: Great Expectations Setup
- Lab 24.2: Pandera Validation
- Lab 24.3: Drift Detection Implementation
- Lab 24.4: CI/CD Quality Gates

### Module 25 — Workflow Orchestration with Airflow

**Subtopics**

- Airflow basics: DAGs, tasks, scheduling, retries
- Setting up Airflow locally & on AWS EC2
- Integrating batch feature engineering with Airflow DAGs
- Sensors for data availability checks
- Airflow with KubernetesPodOperator for scalable ML jobs

**Planned lab groups**

- Lab 25.1: Airflow Installation and Setup
- Lab 25.2: DAG Creation for ML Pipelines
- Lab 25.3: KubernetesPodOperator Configuration

### Module 26 — Integration with Feature Stores

**Subtopics**

- Role of feature stores in MLOps
- Connecting Kafka/Spark outputs to Feast
- Offline vs online stores (S3/Parquet vs Redis/Postgres)
- TTL & freshness guarantees
- Example: ingesting Spark output to Feast for model training & real-time lookup

**Planned lab groups**

- Lab 26.1: Kafka/Spark to Feast Integration
- Lab 26.2: Feature Materialization Pipeline

## Stage 5 — Fraud Detection Pipeline on AWS (End-to-End Real-Time ML Pipeline)

### Module 27 — Project Scaffolding, Environment Setup & Cost Guardrails

**Subtopics**

- Structuring the repository for an MLOps project (infra/, services/, features/, mlops/)
- Setting up pre-commit hooks, linting, and tests (ruff, black, pytest)
- AWS CLI profiles, SSM Parameter Store for secrets
- AWS Budgets and cost alerts for student environments
- Writing teardown scripts for resource cleanup

**Planned lab groups**

- Lab 27.1: Repository Structure Setup
- Lab 27.2: Development Environment Configuration
- Lab 27.3: AWS Secrets Management
- Lab 27.4: Cost Guardrails Implementation

### Module 28 — Streaming Infrastructure with Kafka on AWS EC2

**Subtopics**

- Deploying a 3-broker Kafka cluster on EC2 with schema registry
- Setting replication factor and ISR settings for fault tolerance
- Creating topics for transactions, scores, and dead letters
- Adding Kafka exporters for monitoring
- Schema evolution and compatibility tests

**Planned lab groups**

- Lab 28.1: Kafka Cluster Deployment
- Lab 28.2: Topic Configuration
- Lab 28.3: Monitoring Setup
- Lab 28.4: Schema Registry Configuration

### Module 29 — Raw Event Storage (S3 + MongoDB)

**Subtopics**

- Streaming data ingestion from Kafka to S3 in partitioned Parquet format
- Setting up MongoDB replica set for low-latency recent lookups
- Configuring Kafka Connect S3 and Mongo sinks
- TTL indexes in Mongo for cost control
- Verifying data freshness and schema compliance

**Planned lab groups**

- Lab 29.1: S3 Parquet Storage Setup
- Lab 29.2: MongoDB Replica Set Configuration
- Lab 29.3: Kafka Connect Sinks
- Lab 29.4: Data Freshness Verification

### Module 30 — Experiment Tracking & Model Registry with MLflow

**Subtopics**

- Deploying MLflow on EC2 with RDS (PostgreSQL) backend and S3 artifact store
- Enabling TLS and authentication via Nginx reverse proxy
- Logging metrics, parameters, and artifacts from experiments
- Registering and versioning models in the MLflow Model Registry
- Integrating Prometheus metrics from MLflow

**Planned lab groups**

- Lab 30.1: MLflow Deployment on EC2
- Lab 30.2: RDS and S3 Backend Configuration
- Lab 30.3: Model Registry Setup
- Lab 30.4: Prometheus Integration

### Module 31 — Baseline Model Training & Logging

**Subtopics**

- Loading IEEE-CIS fraud dataset from S3
- Performing time-based train-test splits to avoid leakage
- Handling class imbalance (class weights, resampling)
- Evaluating with PR-AUC, ROC-AUC, calibration curves
- Logging all runs to MLflow with reproducibility artifacts

**Planned lab groups**

- Lab 31.1: Dataset Loading and Preparation
- Lab 31.2: Time-Based Splitting
- Lab 31.3: Imbalance Handling
- Lab 31.4: Model Evaluation and Logging

### Module 32 — Feature Store with Feast

**Subtopics**

- Defining entities, features, and TTL policies
- Using S3 for offline storage, Redis for online storage
- Materializing features and performing online lookups
- Integrating feature freshness and hit/miss metrics into Prometheus

**Planned lab groups**

- Lab 32.1: Feast Configuration
- Lab 32.2: Feature Definition
- Lab 32.3: Materialization Pipeline
- Lab 32.4: Monitoring Integration

### Module 33 — Real-Time Feature Aggregation

**Subtopics**

- Implementing streaming aggregations (e.g., 5-min, 30-min transaction counts) with Kafka Streams or Faust
- Backfilling features for historical data
- Ensuring idempotency and correctness in streaming updates

**Planned lab groups**

- Lab 33.1: Kafka Streams Aggregation
- Lab 33.2: Feature Backfilling
- Lab 33.3: Idempotency Implementation

### Module 34 — Model Serving — Streaming Scoring Service

**Subtopics**

- Building a Kafka consumer service to: Fetch features from Feast, Score using MLflow model, Publish scores to Kafka and S3, Handle failed events with a dead-letter topic
- Performance tuning for p95 latency under 150ms

**Planned lab groups**

- Lab 34.1: Kafka Consumer Service
- Lab 34.2: Feature Fetching and Scoring
- Lab 34.3: Dead-Letter Topic Handling
- Lab 34.4: Latency Optimization

### Module 35 — Ad-hoc Prediction API with FastAPI

**Subtopics**

- Implementing an API for investigation teams
- Single and batch prediction endpoints
- API key authentication and rate limiting
- Exposing Prometheus metrics for API health

**Planned lab groups**

- Lab 35.1: FastAPI Endpoint Implementation
- Lab 35.2: Authentication and Rate Limiting
- Lab 35.3: Batch Prediction Endpoint
- Lab 35.4: Metrics Exposure

### Module 36 — Containerization & Deployment to AWS

**Subtopics**

- Containerizing all services with Docker
- Multi-arch builds (ARM/x86) for EC2 Graviton
- Pushing to AWS ECR with automated scans
- Deploying scoring service and API in an Auto Scaling Group with ALB

**Planned lab groups**

- Lab 36.1: Docker Containerization
- Lab 36.2: Multi-Arch Builds
- Lab 36.3: ECR Push and Scanning
- Lab 36.4: Auto Scaling Group Deployment

### Module 37 — CI/CD for Fraud Detection Services

**Subtopics**

- Building GitHub Actions workflows for building, testing, and deploying services
- Canary and blue/green deployments with AWS CodeDeploy
- Rollback strategies on latency/accuracy regression

**Planned lab groups**

- Lab 37.1: GitHub Actions Workflow
- Lab 37.2: Canary Deployment
- Lab 37.3: Blue-Green Deployment
- Lab 37.4: Rollback Implementation

### Module 38 — Monitoring & Observability

**Subtopics**

- Setting up Prometheus on EC2 to scrape exporters from all components
- Grafana dashboards for: Inference latency, Kafka consumer lag, Feature freshness, Model health metrics
- Alerting on SLO violations with Alertmanager + SNS/Slack

**Planned lab groups**

- Lab 38.1: Prometheus Setup
- Lab 38.2: Grafana Dashboard Creation
- Lab 38.3: Alert Configuration
- Lab 38.4: SNS/Slack Integration

### Module 39 — Load Testing & Latency Optimization

**Subtopics**

- Running load tests with Locust or k6
- Identifying bottlenecks in feature lookup, model scoring, or Kafka
- Tuning workers, connection pools, and caching layers

**Planned lab groups**

- Lab 39.1: Load Testing Setup
- Lab 39.2: Bottleneck Identification
- Lab 39.3: Performance Optimization

### Module 40 — Continual Learning & Drift Detection

**Subtopics**

- Implementing Evidently AI for concept drift detection
- Triggering retraining pipelines on drift events
- Automating model evaluation gates before promotion

**Planned lab groups**

- Lab 40.1: Evidently AI Setup
- Lab 40.2: Drift Detection Implementation
- Lab 40.3: Automated Retraining Pipeline

## Stage 6 — Kubernetes for MLOps (Poridhi k8s Cluster, EKS)

### Module 41 — Kubernetes Fundamentals for MLOps

**Subtopics**

- Why Kubernetes is essential for modern ML pipelines
- Kubernetes architecture: API server, scheduler, controller manager, kubelet, etcd
- Pods, ReplicaSets, Deployments, Services, and Ingress
- Kubernetes vs Docker Compose for ML workloads
- Local development with K3s

**Planned lab groups**

- Lab 41.1: Deploy FastAPI ML Service to K3s with LoadBalancer

### Module 42 — Setting Up Kubernetes Environments (K3s & AWS EKS)

**Subtopics**

- Installing K3s locally with Helm support
- Creating an EKS cluster with Terraform (IaC approach)
- Understanding EKS networking (VPC, CNI, security groups, IAM roles)
- kubectl configuration & context switching between clusters

**Planned lab groups**

- Lab 42.1: Deploy ML API on K3s and EKS
- Lab 42.2: Verify Load Balancing

### Module 43 — Kubernetes Resource Management for ML

**Subtopics**

- CPU, GPU, and memory requests & limits
- GPU scheduling in Kubernetes (NVIDIA device plugin)
- Node affinity, taints, and tolerations for ML workloads
- Autoscaling: HPA (Horizontal Pod Autoscaler) & VPA (Vertical Pod Autoscaler)

**Planned lab groups**

- Lab 43.1: Deploy GPU-based Inference Service with Autoscaling

### Module 44 — Storage & Data in Kubernetes

**Subtopics**

- Persistent Volumes (PV) and Persistent Volume Claims (PVC) for ML
- Mounting S3 buckets to pods (S3 CSI driver)
- Connecting PVCs to ML training jobs
- Managing feature store data in Feast with Kubernetes storage

**Planned lab groups**

- Lab 44.1: Run ML Pipeline Reading/Writing from PVC/S3

### Module 45 — Networking & Service Exposure

**Subtopics**

- ClusterIP, NodePort, LoadBalancer, and Ingress for ML services
- NGINX ingress controller setup
- Securing ML endpoints with TLS and authentication
- Internal vs public-facing ML APIs

**Planned lab groups**

- Lab 45.1: Deploy MLflow Tracking Server behind NGINX Ingress with TLS

### Module 46 — Configurations, Secrets, and Environment Management

**Subtopics**

- ConfigMaps for environment-specific configs
- Secrets management with Kubernetes Secrets and AWS Secrets Manager
- Rolling updates with zero downtime for ML models
- Versioning model configurations

**Planned lab groups**

- Lab 46.1: Deploy Versioned ML Model Service Loading Configs from ConfigMap

### Module 47 — Observability for ML Workloads in Kubernetes

**Subtopics**

- Integrating Prometheus & Grafana with Kubernetes metrics
- Collecting ML-specific metrics from pods (latency, throughput, drift)
- Logging with Loki or EFK stack

**Planned lab groups**

- Lab 47.1: Create Grafana Dashboard for ML Inference Service on EKS

### Module 48 — CI/CD for Kubernetes MLOps

**Subtopics**

- GitHub Actions → EKS deploy pipeline
- Canary and Blue/Green deployments for ML models
- Rollbacks on performance degradation

**Planned lab groups**

- Lab 48.1: Build CI/CD Pipeline Deploying New Model Version to EKS with Rollback on SLO Violation

## Stage 7 — Kubeflow Pipelines for End-to-End Orchestration on Kubernetes

### Module 49 — Introduction to Kubeflow for MLOps

**Subtopics**

- What is Kubeflow? Why it matters for production ML
- Core components: Pipelines, KFServing, Katib, Metadata
- Kubeflow vs Airflow vs Argo Workflows
- Real-world use cases of Kubeflow in ML teams

**Planned lab groups**

- Lab 49.1: Install Kubeflow locally (MiniKF) and explore the central dashboard

### Module 50 — Setting Up Kubeflow on Kubernetes

**Subtopics**

- Deploying Kubeflow on AWS EKS using manifests/Helm
- Configuring authentication (Dex, OIDC)
- Integrating with AWS S3 for artifact storage
- Connecting Kubeflow to an external MLflow tracking server

**Planned lab groups**

- Lab 50.1: Deploy Kubeflow on AWS EKS with S3 as artifact store

### Module 51 — Creating Your First ML Pipeline

**Subtopics**

- Pipeline structure: components, DAGs, parameters
- Writing Kubeflow components in Python
- Passing data and artifacts between pipeline steps
- Versioning pipelines and tracking executions

**Planned lab groups**

- Lab 51.1: Create pipeline that loads data, trains model, and logs metrics to MLflow

### Module 52 — Advanced Pipeline Patterns

**Subtopics**

- Parallelism and conditional execution
- Caching and skipping steps for faster reruns
- Reusable components and shared libraries
- Multi-model pipelines (ensembles, experiments)

**Planned lab groups**

- Lab 52.1: Build pipeline that trains multiple models in parallel and selects the best one

### Module 53 — Hyperparameter Tuning with Katib

**Subtopics**

- Katib architecture and integration with Kubeflow Pipelines
- Defining search spaces and objectives
- Distributed hyperparameter tuning
- Logging Katib results to MLflow

**Planned lab groups**

- Lab 53.1: Run Katib experiments for model tuning on EKS

### Module 54 — Continuous Training & Deployment Pipelines

**Subtopics**

- Automating retraining with new data triggers
- CI/CD for pipelines using GitHub Actions and ArgoCD
- Canary and blue/green deployments with KFServing
- Integrating model registry (MLflow/Kubeflow)

**Planned lab groups**

- Lab 54.1: Build continuous training pipeline with KFServing model deployment

### Module 55 — Serving Models with KFServing

**Subtopics**

- KFServing architecture and model serving patterns
- Deploying models as REST and gRPC endpoints
- Scaling inference services with autoscaling
- A/B testing models in production

**Planned lab groups**

- Lab 55.1: Deploy trained model using KFServing with canary rollout

### Module 56 — Monitoring & Observability in Kubeflow

**Subtopics**

- Pipeline run metadata tracking
- Exporting pipeline metrics to Prometheus/Grafana
- Model performance monitoring in production
- Drift detection integration with Evidently

**Planned lab groups**

- Lab 56.1: Build Grafana dashboards for Kubeflow Pipelines and model health

### Module 57 — Best Practices & Cost Optimization

**Subtopics**

- Designing modular pipelines for reusability
- Securing Kubeflow in multi-tenant environments
- Reducing cloud costs with spot instances and caching
- Backup and disaster recovery for pipeline metadata

**Planned lab groups**

- Lab 57.1: Implement cost-optimized pipeline execution with spot nodes and caching

## Stage 8 — Distributed Computing for ML with Ray

### Module 58 — Introduction to Ray for MLOps

**Subtopics**

- Why Ray? Scaling beyond single-node training
- Ray architecture: head node, worker nodes, object store
- Ray vs Spark for ML workloads
- Ray ecosystem: Ray Core, Ray Data, Ray Train, Ray Tune, Ray Serve, RLlib

**Planned lab groups**

- Lab 58.1: Install Ray locally and run a distributed Hello World example

### Module 59 — Running Ray on Cloud & on Kubernetes

**Subtopics**

- Setting up Ray on AWS with multiple workers
- Deploying Ray cluster on Kubernetes (Helm chart)
- Connecting Ray cluster to AWS S3 and other cloud storage
- Scaling up/down Ray workers dynamically

**Planned lab groups**

- Lab 59.1: Deploy Ray cluster on EKS and verify distributed task execution

### Module 60 — Distributed Data Processing with Ray Data

**Subtopics**

- Reading/writing large datasets in parallel
- Preprocessing pipelines for ML (feature engineering at scale)
- Integrating Ray Data with Feature Stores (Feast, Redis)
- Streaming vs batch data ingestion

**Planned lab groups**

- Lab 60.1: Ingest and preprocess 10M+ records using Ray Data on Kubernetes

### Module 61 — Distributed Training with Ray Train

**Subtopics**

- Training ML/DL models across multiple GPUs/nodes
- Distributed PyTorch & TensorFlow training with Ray
- Fault tolerance & checkpointing
- Using Spot Instances with Ray

**Planned lab groups**

- Lab 61.1: Train ResNet model with distributed PyTorch using Ray Train

### Module 62 — Hyperparameter Tuning with Ray Tune

**Subtopics**

- Defining search spaces and schedulers (ASHA, PBT, HyperBand)
- Integrating with MLflow for experiment tracking
- Distributed tuning on heterogeneous hardware
- Early stopping strategies for cost savings

**Planned lab groups**

- Lab 62.1: Run distributed hyperparameter search on AWS EKS with Ray Tune + MLflow

### Module 63 — Serving Models with Ray Serve

**Subtopics**

- Serving multiple models on a single Ray cluster
- Scaling inference endpoints dynamically
- Deploying ensemble models
- Integrating Ray Serve with FastAPI and Kubernetes ingress

**Planned lab groups**

- Lab 63.1: Deploy Ray Serve model endpoint behind NGINX Ingress on EKS

### Module 64 — Ray for Reinforcement Learning

**Subtopics**

- Intro to RLlib for distributed reinforcement learning
- Multi-agent RL workflows
- Logging RL experiments with MLflow

**Planned lab groups**

- Lab 64.1: Train CartPole RL agent using Ray RLlib on Kubernetes

### Module 65 — Monitoring & Debugging Ray Workloads

**Subtopics**

- Ray Dashboard for cluster observability
- Integrating Ray metrics into Prometheus/Grafana
- Profiling distributed ML workloads
- Debugging failed Ray tasks

**Planned lab groups**

- Lab 65.1: Create Grafana dashboard tracking Ray cluster health and ML workload performance

### Module 66 — CI/CD for Ray Pipelines

**Subtopics**

- Automating Ray pipeline deployments to Kubernetes
- Canary deployment for distributed inference
- Rollbacks & scaling policies

**Planned lab groups**

- Lab 66.1: Deploy updated Ray Serve model to EKS using GitHub Actions

## Stage 9 — Building a Scalable Recommender System Pipeline

### Module 67 — Problem Definition & System Architecture

**Subtopics**

- Understanding recommendation problem types (content-based, collaborative filtering, hybrid)
- Business and ML requirements for recommender systems
- High-level architecture on Kubernetes (data → features → model → serving → monitoring)
- Components: Kubeflow Pipelines, Ray, Feast, KFServing, Prometheus/Grafana

**Planned lab groups**

- Lab 67.1: Design recommender system architecture diagram and define data flows

### Module 68 — Data Ingestion & Processing

**Subtopics**

- Sources: user interactions, item metadata, transaction history
- Batch vs streaming ingestion in Kubernetes
- Ingestion pipeline with Kafka for streaming events and Spark for batch
- Schema design for recommendation datasets

**Planned lab groups**

- Lab 68.1: Build Kafka + Spark ingestion pipeline into S3

### Module 69 — Feature Engineering with Feast

**Subtopics**

- Setting up Feast in Kubernetes (Redis + S3)
- Defining entities, features, and feature views for recommendations
- Materializing offline → online store
- Handling TTL and freshness in real-time features

**Planned lab groups**

- Lab 69.1: Create Feast repository for recommender system and perform online feature lookups

### Module 70 — Distributed Training with Ray on Kubernetes

**Subtopics**

- Ray cluster setup on Kubernetes
- Parallelizing model training (matrix factorization, deep learning-based recommenders)
- Ray Tune for hyperparameter optimization
- Integrating Ray with MLflow for experiment tracking

**Planned lab groups**

- Lab 70.1: Train collaborative filtering model with Ray on Kubernetes and log runs to MLflow

### Module 71 — Orchestrating the Pipeline with Kubeflow

**Subtopics**

- Writing Kubeflow components for data ingestion, feature generation, model training, evaluation, and deployment
- Defining pipeline parameters (dataset, hyperparameters, model type)
- Scheduling periodic runs

**Planned lab groups**

- Lab 71.1: Build and deploy full Kubeflow Pipeline for recommender system

### Module 72 — Model Evaluation & A/B Testing

**Subtopics**

- Offline evaluation metrics: precision@k, recall@k, MAP, NDCG
- Online evaluation: A/B tests with live traffic
- Canary deployments and traffic splitting with KFServing

**Planned lab groups**

- Lab 72.1: Deploy two model versions and run A/B test with KFServing

### Module 73 — Real-Time Serving with KFServing

**Subtopics**

- Deploying recommendation models as scalable REST endpoints
- Handling feature lookups in real-time requests
- Scaling inference with Ray Serve

**Planned lab groups**

- Lab 73.1: Deploy recommender system inference service with KFServing and Ray Serve

### Module 74 — Monitoring & Observability

**Subtopics**

- Tracking latency, throughput, and error rates for inference services
- Monitoring model performance drift in recommendation quality
- Creating Grafana dashboards for user engagement metrics

**Planned lab groups**

- Lab 74.1: Implement Prometheus/Grafana dashboards for pipeline and serving metrics

### Module 75 — Cost Optimization & Scaling

**Subtopics**

- Scaling Ray workers on spot instances
- Optimizing Kubernetes autoscaling for batch and inference workloads
- Reducing pipeline execution costs

**Planned lab groups**

- Lab 75.1: Configure Kubernetes cluster autoscaler for cost-effective scaling of Ray workers

## Stage 10 — Deep Learning Pipelines & Model Serving

### Module 76 — Deep Learning Fundamentals in the MLOps Context

**Subtopics**

- Why deep learning in production differs from academic DL
- Brief overview of CNNs, RNNs, and Transformer-based architectures
- Understanding compute requirements: CPU vs GPU vs TPU
- Batch vs online inference
- Data dependencies and versioning for DL workloads
- Reproducibility in DL pipelines (seed setting, deterministic ops, containerized environments)

**Planned lab groups**

- Lab 76.1: DL Environment Setup and Reproducibility Configuration

### Module 77 — Data Preprocessing Pipelines for DL

**Subtopics**

- Scalable preprocessing with Spark or Ray Data
- Augmentation strategies for CV, NLP, and audio tasks
- Ensuring consistent preprocessing in training & serving (feature parity)
- Caching preprocessed datasets for speed and cost optimization
- Using tf.data pipelines or PyTorch DataLoader for efficient streaming

**Planned lab groups**

- Lab 77.1: Scalable Preprocessing Pipeline Implementation

### Module 78 — Training Deep Learning Models at Scale

**Subtopics**

- Multi-GPU training (Data Parallelism, Model Parallelism)
- Mixed precision training for performance gains
- Distributed training with Ray Train or PyTorch DDP
- Hyperparameter tuning for DL (Ray Tune, Optuna)
- Logging metrics, losses, and model artifacts in MLflow
- Handling large datasets with streaming ingestion

**Planned lab groups**

- Lab 78.1: Distributed DL Training Setup with MLflow Integration

### Module 79 — Model Packaging & Versioning

**Subtopics**

- Exporting models in multiple formats: PyTorch (.pt or TorchScript), TensorFlow (SavedModel, TF Lite), ONNX for cross-framework compatibility
- Model signatures and schema validation
- Storing and managing versions in MLflow Model Registry
- Automated CI tests for model compatibility before deployment

**Planned lab groups**

- Lab 79.1: Model Export and Versioning in MLflow Registry

### Module 80 — Serving Deep Learning Models

**Subtopics**

- FastAPI + Uvicorn/Gunicorn for DL inference APIs
- Batch vs real-time endpoints
- Using Ray Serve or TorchServe for scaling inference
- GPU scheduling & resource allocation
- Handling large models with lazy loading and warmup strategies
- Integrating Prometheus metrics for inference performance

**Planned lab groups**

- Lab 80.1: DL Model Serving with Ray Serve and Prometheus Integration

### Module 81 — GPU Inference Optimization

**Subtopics**

- TensorRT optimization
- Quantization (dynamic, post-training, quantization-aware)
- Model pruning and distillation for latency reduction
- Profiling inference performance with NVIDIA Nsight and PyTorch profiler
- Serving optimized models in production

**Planned lab groups**

- Lab 81.1: TensorRT Optimization and Performance Profiling

### Module 82 — CI/CD for Deep Learning Pipelines

**Subtopics**

- Building inference images with GPU base containers
- Testing model performance in staging before promotion
- Canary releases for DL models
- Automating redeployment when a new model version passes benchmarks

**Planned lab groups**

- Lab 82.1: CI/CD Pipeline for DL Models with Canary Deployment

### Module 83 — Monitoring DL Models in Production

**Subtopics**

- Latency, throughput, and GPU utilization tracking
- Concept drift detection for DL models
- Logging prediction explanations (e.g., Grad-CAM, SHAP for CNNs)
- Triggering retraining workflows for DL models

**Planned lab groups**

- Lab 83.1: DL Model Monitoring and Drift Detection Setup

## Stage 11 — Anomaly Detection in Production

### Module 84 — Project Scaffolding, Environment Setup & Cost Guardrails

**Subtopics**

- Repository structure for streaming anomaly detection (infra/, services/, features/, mlops/)
- Pre-commit hooks, linting, testing (ruff, black, pytest)
- AWS CLI profiles, SSM Parameter Store for secrets
- AWS Budgets and SNS alerts for infra spend
- Automated teardown scripts for all AWS resources

**Planned lab groups**

- Lab 84.1: Repository Structure Setup
- Lab 84.2: Development Environment Configuration
- Lab 84.3: AWS Secrets Management
- Lab 84.4: Cost Guardrails Implementation

### Module 85 — Streaming Infrastructure with Kafka on AWS EC2

**Subtopics**

- Deploy 3-broker Kafka cluster with schema registry
- Configure replication factor, ISR, and retention for time-series workloads
- Topics: raw_events, anomaly_scores, alerts, dead_letters
- Enable Kafka JMX exporter for monitoring
- Schema evolution and backward compatibility testing

**Planned lab groups**

- Lab 85.1: Kafka Cluster Deployment
- Lab 85.2: Topic Configuration
- Lab 85.3: Monitoring Setup

### Module 86 — Raw Event Storage & Historical Store

**Subtopics**

- Stream ingestion from Kafka to S3 in partitioned Parquet format (for batch retraining)
- MongoDB or PostgreSQL for low-latency lookup of recent events
- Kafka Connect S3/Mongo/Postgres sinks
- TTL indexes for storage cost optimization
- Data freshness verification pipelines

**Planned lab groups**

- Lab 86.1: S3 Parquet Storage Setup
- Lab 86.2: MongoDB/PostgreSQL Configuration
- Lab 86.3: Kafka Connect Sinks

### Module 87 — Experiment Tracking & Model Registry with MLflow

**Subtopics**

- Deploy MLflow on EC2 with RDS + S3 backend
- Secure with TLS + Nginx reverse proxy
- Log anomaly detection experiments (Isolation Forest, Autoencoders, LSTM, etc.)
- Version models in MLflow Model Registry
- Expose metrics from MLflow to Prometheus

**Planned lab groups**

- Lab 87.1: MLflow Deployment
- Lab 87.2: Model Registry Configuration

### Module 88 — Baseline Model Training & Evaluation

**Subtopics**

- Use simulated IoT/financial/log data for anomalies
- Handle extreme class imbalance
- Evaluate with precision-recall curves, F1@fixed recall, anomaly score distributions
- Log parameters, metrics, and artifacts to MLflow
- Store train/test splits in DVC for reproducibility

**Planned lab groups**

- Lab 88.1: Model Training and Evaluation
- Lab 88.2: DVC Integration

### Module 89 — Feature Store with Feast

**Subtopics**

- Define entities (device_id, account_id) and anomaly-relevant features
- Use S3 for offline store, Redis for online store
- Materialize real-time features for streaming scoring
- Monitor feature hit/miss ratio with Prometheus

**Planned lab groups**

- Lab 89.1: Feast Configuration
- Lab 89.2: Feature Materialization

### Module 90 — Real-Time Feature Aggregation

**Subtopics**

- Compute rolling statistics (mean, std dev, min/max) over multiple windows (5 min, 1 hr, 24 hr)
- Implement aggregations using Kafka Streams / Faust
- Backfill missing features from historical store
- Ensure consistency between batch and streaming pipelines

**Planned lab groups**

- Lab 90.1: Kafka Streams Aggregation
- Lab 90.2: Feature Backfilling

### Module 91 — Model Serving — Streaming Anomaly Detection Service

**Subtopics**

- Kafka consumer fetches features from Feast
- Scores events using deployed MLflow model
- Publishes anomaly scores to Kafka + writes to S3 for audit
- Dead-letter handling for invalid events
- Maintain p95 latency < 200ms

**Planned lab groups**

- Lab 91.1: Kafka Consumer Service
- Lab 91.2: Latency Optimization

### Module 92 — Alerting API with FastAPI

**Subtopics**

- Expose REST API for on-demand anomaly checks
- Endpoint for batch investigation
- API key auth + rate limiting
- Prometheus metrics for API health & anomaly counts

**Planned lab groups**

- Lab 92.1: FastAPI Endpoint Implementation
- Lab 92.2: Authentication and Metrics

### Module 93 — Containerization & Deployment

**Subtopics**

- Containerize services with Docker
- Optimize images for low cold-start latency
- Push to ECR with vulnerability scans
- Deploy on EC2 Auto Scaling Group or EKS
- Load balancing via ALB/NLB

**Planned lab groups**

- Lab 93.1: Docker Containerization
- Lab 93.2: ECR and Deployment

### Module 94 — CI/CD for Anomaly Detection

**Subtopics**

- GitHub Actions workflows for test → build → deploy
- Canary deploys with AWS CodeDeploy
- Automated rollback on regression in latency or alert volume

**Planned lab groups**

- Lab 94.1: GitHub Actions Workflow
- Lab 94.2: Canary Deployment

### Module 95 — Monitoring & Observability

**Subtopics**

- Prometheus to scrape metrics from all services
- Grafana dashboards for: Anomaly detection rate, Consumer lag, Feature freshness, Model scoring latency
- Alertmanager rules for anomaly spikes & system failures

**Planned lab groups**

- Lab 95.1: Prometheus Setup
- Lab 95.2: Grafana Dashboard Creation

### Module 96 — Load Testing & Latency Optimization

**Subtopics**

- Simulate high event throughput with Locust/k6
- Identify bottlenecks in feature lookup, scoring, and Kafka consumers
- Optimize workers, concurrency, and batch processing

**Planned lab groups**

- Lab 96.1: Load Testing Setup
- Lab 96.2: Performance Optimization

### Module 97 — Continual Learning & Drift Detection

**Subtopics**

- Use Evidently AI for detecting concept drift & data drift
- Retrain model automatically on confirmed drifts
- Validate retrained model before promotion to production

**Planned lab groups**

- Lab 97.1: Evidently AI Setup
- Lab 97.2: Automated Retraining Pipeline

### Module 98 — Governance, Explainability & Cost Intelligence

**Subtopics**

- Version all datasets and pipelines with DVC
- Implement feature contract tests to detect schema drift
- Use SHAP/Integrated Gradients for explainability
- Track cost per 1K anomaly checks and optimize infrastructure

**Planned lab groups**

- Lab 98.1: DVC Versioning
- Lab 98.2: Explainability Implementation

## Stage 12 — Computer Vision Pipeline with Distributed Training & Deployment

### Module 99 — Problem Definition & Use Cases

**Subtopics**

- Common CV tasks: image classification, object detection, segmentation
- Use case selection (e.g., real-time defect detection, product tagging)
- Business KPIs vs ML metrics
- High-level architecture: ingestion → preprocessing → training → deployment → monitoring

**Planned lab groups**

- Lab 99.1: Draft architecture diagram for chosen CV application

### Module 100 — Data Acquisition & Storage

**Subtopics**

- Sources: datasets (ImageNet, COCO), customer uploads, camera streams
- Batch ingestion from S3 and streaming ingestion with Kafka
- Data storage strategy in cloud (S3 bucket partitioning, lifecycle policies)

**Planned lab groups**

- Lab 100.1: Set up S3-based image dataset repository with metadata indexing in PostgreSQL

### Module 101 — Distributed Training with Ray

**Subtopics**

- Ray cluster setup for distributed deep learning
- Integrating PyTorch DistributedDataParallel (DDP) with Ray
- Ray Tune for hyperparameter search (learning rate, batch size, augmentations)
- Tracking experiments with MLflow

**Planned lab groups**

- Lab 101.1: Train ResNet-based model with Ray on Kubernetes and log results to MLflow

### Module 102 — Model Evaluation

**Subtopics**

- Evaluation metrics for CV (accuracy, mAP, IoU)
- Error analysis and confusion matrix interpretation
- Logging evaluation artifacts to MLflow

**Planned lab groups**

- Lab 102.1: Evaluate trained model and upload confusion matrix & sample predictions to MLflow

### Module 103 — Model Optimization with TensorRT

**Subtopics**

- Introduction to model compression (quantization, pruning)
- Converting PyTorch/TensorFlow models to TensorRT
- Benchmarking latency & throughput improvements

**Planned lab groups**

- Lab 103.1: Optimize trained model with TensorRT and measure performance gains

### Module 104 — Deployment with KFServing

**Subtopics**

- Containerizing the optimized model
- KFServing deployment for scalable inference
- GPU scheduling in Kubernetes
- Canary deployments for new CV model versions

**Planned lab groups**

- Lab 104.1: Deploy TensorRT-optimized model on KFServing with GPU autoscaling

### Module 105 — Real-Time Inference

**Subtopics**

- Streaming inference pipeline
- Handling variable versions and resolution
- Scaling inference workloads in Kubernetes

**Planned lab groups**

- Lab 105.1: Deploy FastAPI service for real-time video object detection with WebSocket streaming

### Module 106 — Monitoring & Drift Detection

**Subtopics**

- Monitoring inference latency, FPS, and GPU utilization
- Detecting data distribution drift in images
- Integrating EvidentlyAI with Prometheus/Grafana

**Planned lab groups**

- Lab 106.1: Build Grafana dashboards for GPU metrics and drift monitoring

### Module 107 — Continuous Training & Automation

**Subtopics**

- Automating model retraining when drift or degradation is detected
- Updating TensorRT optimizations in retraining
- Kubeflow Pipelines for automated retraining cycles

**Planned lab groups**

- Lab 107.1: Create Kubeflow retraining pipeline triggered by drift alerts

## Stage 13 — NLP & LLM Engineering at Scale

### Module 108 — NLP Pipeline Infrastructure

**Subtopics**

- Design NLP data pipelines
- Implement text preprocessing at scale
- Handle multilingual data
- Build tokenization pipelines

**Planned lab groups**

- Lab 108.1: NLP Data Pipeline Design
- Lab 108.2: Scalable Preprocessing
- Lab 108.3: Multilingual Processing
- Lab 108.4: Tokenization Pipeline

### Module 109 — Embedding and Vector Store Management

**Subtopics**

- Generate and manage embeddings
- Set up vector databases
- Implement embedding updates
- Optimize vector search performance

**Planned lab groups**

- Lab 109.1: Embedding Generation Pipeline
- Lab 109.2: Vector Database Setup
- Lab 109.3: Embedding Update Strategy
- Lab 109.4: Search Optimization

### Module 110 — RAG Pipeline Architecture

**Subtopics**

- Design RAG system architecture
- Implement retrieval components
- Build generation pipelines
- Optimize RAG performance

**Planned lab groups**

- Lab 110.1: RAG Architecture Design
- Lab 110.2: Retrieval Component Implementation
- Lab 110.3: Generation Pipeline
- Lab 110.4: Performance Optimization

### Module 111 — RAG Pipeline Deployment

**Subtopics**

- Deploy RAG systems to production
- Implement caching strategies
- Handle RAG system monitoring
- Build RAG evaluation frameworks

**Planned lab groups**

- Lab 111.1: Production RAG Deployment
- Lab 111.2: Caching Implementation
- Lab 111.3: RAG Monitoring Setup
- Lab 111.4: Evaluation Framework

### Module 112 — LLM Fine-Tuning Pipelines

**Subtopics**

- Set up LLM fine-tuning infrastructure
- Implement parameter-efficient fine-tuning
- Build training data pipelines
- Track fine-tuning experiments

**Planned lab groups**

- Lab 112.1: Fine-Tuning Infrastructure
- Lab 112.2: LoRA/QLoRA Implementation
- Lab 112.3: Training Data Pipeline
- Lab 112.4: Experiment Tracking

### Module 113 — LLM Serving and Inference

**Subtopics**

- Deploy LLMs with vLLM/TGI
- Implement efficient batching
- Configure model quantization
- Optimize inference performance

**Planned lab groups**

- Lab 113.1: vLLM Deployment
- Lab 113.2: TGI Configuration
- Lab 113.3: Quantization Setup
- Lab 113.4: Performance Tuning

### Module 114 — LLM Monitoring and Evaluation

**Subtopics**

- Implement LLM output monitoring
- Build evaluation pipelines
- Track model quality metrics
- Handle prompt drift detection

**Planned lab groups**

- Lab 114.1: Output Monitoring Setup
- Lab 114.2: Evaluation Pipeline
- Lab 114.3: Quality Metrics Tracking
- Lab 114.4: Drift Detection

## Stage 14 — Time Series Prediction Pipeline in Edge Deployment

### Module 115 — Time Series Data Infrastructure

**Subtopics**

- Design time series data pipelines
- Handle temporal data quality
- Implement data resampling strategies
- Build feature engineering for time series

**Planned lab groups**

- Lab 115.1: Time Series Data Pipeline
- Lab 115.2: Temporal Data Quality
- Lab 115.3: Resampling Strategies
- Lab 115.4: Feature Engineering

### Module 116 — Time Series Model Development

**Subtopics**

- Build forecasting models at scale
- Implement multiple forecasting approaches
- Handle seasonality and trends
- Evaluate forecast accuracy

**Planned lab groups**

- Lab 116.1: Scalable Model Training
- Lab 116.2: Multi-Model Implementation
- Lab 116.3: Seasonality Handling
- Lab 116.4: Accuracy Evaluation

### Module 117 — Time Series Model Deployment

**Subtopics**

- Deploy forecasting models
- Implement real-time predictions
- Handle forecast updates
- Build prediction APIs

**Planned lab groups**

- Lab 117.1: Model Deployment Pipeline
- Lab 117.2: Real-Time Prediction Service
- Lab 117.3: Forecast Update Strategy
- Lab 117.4: API Implementation

### Module 118 — Time Series Monitoring and Retraining

**Subtopics**

- Monitor forecast quality
- Detect concept drift
- Implement automated retraining
- Build forecast dashboards

**Planned lab groups**

- Lab 118.1: Forecast Quality Monitoring
- Lab 118.2: Drift Detection Setup
- Lab 118.3: Automated Retraining Pipeline
- Lab 118.4: Dashboard Creation

## Stage 15 — Advanced Operational MLOps Practices

### Module 119 — Self-Healing ML Pipelines

**Subtopics**

- Design self-healing architecture
- Implement automatic failure recovery
- Build adaptive data pipelines
- Create self-monitoring systems

**Planned lab groups**

- Lab 119.1: Self-Healing Architecture Design
- Lab 119.2: Failure Recovery Implementation
- Lab 119.3: Adaptive Pipeline Development
- Lab 119.4: Self-Monitoring Setup

### Module 120 — Multi-Model Systems

**Subtopics**

- Design multi-model architectures
- Implement model ensemble serving
- Build model routing systems
- Handle model dependency management

**Planned lab groups**

- Lab 120.1: Multi-Model System Design
- Lab 120.2: Ensemble Serving Implementation
- Lab 120.3: Model Routing Logic
- Lab 120.4: Dependency Management

### Module 121 — Enterprise ML Platform Design

**Subtopics**

- Design enterprise ML platforms
- Implement multi-tenancy
- Build governance frameworks
- Create platform abstractions

**Planned lab groups**

- Lab 121.1: Platform Architecture Design
- Lab 121.2: Multi-Tenancy Implementation
- Lab 121.3: Governance Framework
- Lab 121.4: Platform API Design

### Module 122 — Cost Optimization for ML

**Subtopics**

- Implement cost tracking for ML
- Optimize compute resource usage
- Build cost-aware scheduling
- Design cost allocation systems

**Planned lab groups**

- Lab 122.1: Cost Tracking Implementation
- Lab 122.2: Resource Optimization
- Lab 122.3: Cost-Aware Scheduling
- Lab 122.4: Cost Allocation System

### Module 123 — ML System Reliability

**Subtopics**

- Design for high availability
- Implement disaster recovery
- Build chaos engineering for ML
- Create SLA management systems

**Planned lab groups**

- Lab 123.1: High Availability Design
- Lab 123.2: Disaster Recovery Setup
- Lab 123.3: Chaos Engineering Implementation
- Lab 123.4: SLA Management

### Module 124 — Capstone: Enterprise ML System

**Subtopics**

- Design complete enterprise ML system
- Implement all MLOps best practices
- Build production-ready infrastructure
- Demonstrate end-to-end capabilities

**Planned lab groups**

- Lab 124.1: System Architecture Design
- Lab 124.2: Infrastructure Implementation
- Lab 124.3: Pipeline Development
- Lab 124.4: Production Deployment
- Lab 124.5: Documentation and Presentation

## Additional Classes sections

The Classes sidebar also lists **ML System Design** and **Container Networking**. Their lesson links and relationship to the roadmap are in the [class recordings report](Poridhi%20MLOps%20Season%202%20Class%20Recordings%20Report.md).
