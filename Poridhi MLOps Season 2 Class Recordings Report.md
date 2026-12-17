# Poridhi MLOps Season 2 — Class recordings and linked labs

**21 sidebar sections · 69 lesson pages · 25 linked lab pages**

The full inventory was read from the signed-in Classes sidebar. Playback was sampled in **three lessons at four positions**. The browser connection interrupted the wider video review. Lesson titles and links are the available evidence for the remaining 66 lesson pages, and playback or spoken coverage may still need confirmation. [Poridhi course page](https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/0)

## Section overview

| Section | Lesson pages | Linked labs | Coverage visible in the listing |
| --- | ---: | ---: | --- |
| EXPERIMENT TRACKING & MODEL METADATA MANAGEMENT (MLFLOW) | 3 | 0 | Orientation, MLOps practice and metadata, MLflow experiment tracking. |
| DATA & PIPELINE VERSIONING (DVC, GIT-LFS) | 12 | 0 | Project structure, data ingestion, DVC, EDA, transformation, MLflow tuning, training/prediction pipelines, and Flask deployment. |
| FEATURE STORES & DATABASES (FEAST, REDIS, POSTGRES) | 4 | 1 | Batch, online, and streaming prediction, feature-store design and reuse, Feast, and an AWS Feast lab. |
| API DEVELOPMENT WITH FASTAPI FOR MODEL SERVING | 9 | 7 | API concepts and routing, PostgreSQL and SQLAlchemy, Alembic, async MongoDB, JWT, model serving, and Docker/EC2 labs. |
| CI/CD FOR ML SERVICES | 0 | 1 | GitHub Actions, Pulumi, and Grafana in a linked exercise. |
| MONITORING & OBSERVABILITY FOR ML SYSTEMS | 1 | 2 | Monitoring lesson plus Prometheus/Grafana and Locust exercises. |
| ML SYSTEM DESIGN | 2 | 0 | Two live ML system-design lessons. Additional sidebar section. |
| AWS FUNDAMENTALS FOR MLOPS | 1 | 0 | AWS fundamentals. |
| COMPUTE & STORAGE FOR ML | 1 | 0 | Compute and storage for ML. |
| NETWORKING FOR ML SYSTEMS | 12 | 9 | VPC design and routing, subnets, bastions, private SSH, EC2, MySQL, MongoDB, and NGINX. |
| INFRASTRUCTURE AS CODE FOR AWS | 1 | 5 | IaC introduction and AWS VPC, subnet, NAT, EC2, SSH, and GitHub Actions exercises. |
| DOCKER FUNDAMENTALS FOR ML WORKLOADS | 2 | 0 | Docker for MLOps and Docker exam office hours. |
| MANAGING DOCKER IMAGES & REGISTRIES | 1 | 0 | Docker architecture, images, layers, and registries. |
| CONTAINER NETWORKING | 7 | 0 | Linux network namespaces, root/host links, egress, and bridge networking. Additional sidebar section. |
| MULTI-CONTAINER ARCHITECTURES FOR ML SYSTEMS | 2 | 0 | Docker networking, multi-stage builds, and Compose. |
| GPU-ACCELERATED CONTAINERS FOR ML/DL | 2 | 0 | GPU containers, ML environments, and production packaging. |
| DATA ENGINEERING CONCEPTS FOR MLOPS | 1 | 0 | Data engineering concepts for MLOps. |
| EVENT STREAMING WITH KAFKA | 2 | 0 | Two Kafka event-streaming lessons. |
| BATCH PROCESSING WITH APACHE SPARK | 2 | 0 | Two introductory Spark lessons. |
| WORKFLOW ORCHESTRATION WITH AIRFLOW | 3 | 0 | Airflow orchestration and ML workflows. |
| PROJECT SCAFFOLDING, ENVIRONMENT SETUP & COST GUARDRAILS | 1 | 0 | Fraud-project scaffolding, environment setup, and cost guardrails. |

## EXPERIMENT TRACKING & MODEL METADATA MANAGEMENT (MLFLOW)

- **Video sampled** · [MLOps Season 2 - Orientation Class](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/0>)
  - **Runtime** 1:46:41
  - **34:08** — The instructor opens the draft season outline and introduces the foundations and AWS infrastructure episodes as planned curriculum.
- **Lesson title verified** · [Class 1 - MLOps Practices in Industry and Model Metadata Management](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/1>)
- **Video sampled** · [Class-2 Experiment Tracking with MLFlow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/0/2>)
  - **Runtime** 1:37:13
  - **47:38** — The code trains a regression model inside an MLflow run, logs hyperparameters and mean squared error, and saves a text summary as an artifact.
  - **1:13:53** — The experiment UI compares mean squared error across multiple regression runs.

## DATA & PIPELINE VERSIONING (DVC, GIT-LFS)

- **Lesson title verified** · [1. ML Pipeline and Project Context](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/0>)
- **Lesson title verified** · [2. Project Repository and Code Setup](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/1>)
- **Lesson title verified** · [3. Automating The Project Structure and File Setup](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/2>)
- **Lesson title verified** · [4. Implementing Logging and Exception Handling with the Pipeline](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/3>)
- **Lesson title verified** · [5.1 Data Ingestion Concepts and Common Data Sources](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/4>)
- **Lesson title verified** · [5.2 Data Ingestion Module](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/5>)
- **Video sampled** · [5.3 Data Version Control and Tracking with DVC](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/6>)
  - **Runtime** 13:20
  - **13:06** — The repository shows a raw CSV tracked with a DVC pointer containing its path, hash, and size, alongside the local DVC cache.
- **Lesson title verified** · [6. EDA and Model Training Experiments on Notebooks](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/7>)
- **Lesson title verified** · [7. Data Transformation and Initiate the Feature Store](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/8>)
- **Lesson title verified** · [8. Model Training, Hyperparameter Tuning and Experiment Tracking with MLFlow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/9>)
- **Lesson title verified** · [9. The Training Pipeline and The Predictive Pipeline](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/10>)
- **Lesson title verified** · [10. Basic Model Deployment with Flask](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/1/11>)

## FEATURE STORES & DATABASES (FEAST, REDIS, POSTGRES)

- **Lesson title verified** · [Types of Prediction Services-Batch-Online-Streaming {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/0>)
- **Lesson title verified** · [High Level Designing of A Feature Store {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/1>)
- **Lesson title verified** · [Sharing Features with Different ML Tasks {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/2>)
- **Lesson title verified** · [Overview of an Open Source Feature Store-Feast {Feature Stores & Databases}](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/2/3>)
- **Linked lab listing** · [Deploying a Scalable Feature Store with Feast on AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6907c02f824048d5e4b19a61/6907c054cf74ea3fea506028>)

## API DEVELOPMENT WITH FASTAPI FOR MODEL SERVING

- **Linked lab listing** · [FastAPI Fundamentals: Building and Validating APIs](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/690a48491696b9c20a1626c1>)
- **Linked lab listing** · [Database Integration with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/690a48c61696b9c20a1626cf>)
- **Linked lab listing** · [ML API Fundamentals with FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/691633c7ef33274791595779>)
- **Linked lab listing** · [FastAPI Advance Concepts](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/691633dfb5e680be14e94e16>)
- **Linked lab listing** · [Serving a Machine Learning System using FastAPI](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/691633f1b5e680be14e94e1d>)
- **Linked lab listing** · [Deploying a Machine Learning Model with FastAPI and Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/691633f8ef33274791595781>)
- **Linked lab listing** · [Deploying FastAPI ML Model on an EC2 Instance with Docker](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/690a4717824048d5e4b1daed/69163402ef33274791595788>)
- **Lesson title verified** · [0. Topics and Objectives of this Module](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/7>)
- **Lesson title verified** · [1. What is Application Programming Interface](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/8>)
- **Lesson title verified** · [2. FastAPI Core Achitecture](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/9>)
- **Lesson title verified** · [3. API Endpoints and Building Your First API](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/10>)
- **Lesson title verified** · [4.1 Understanding Connection Pools in SQLAlchemy and PostgreSQL for FastAPI](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/11>)
- **Lesson title verified** · [4.2 Create PostgreSQL-Powered APIs with SQLAlchemy](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/12>)
- **Lesson title verified** · [4.3 Database Migrations with Alembic](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/13>)
- **Lesson title verified** · [4.4 Async MongoDB Integration with FastAPI](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/14>)
- **Lesson title verified** · [4.5 JWT AUTH WITH FASTAPI AND POSTGRESQL](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/3/15>)

## CI/CD FOR ML SERVICES

- **Linked lab listing** · [MLOps CI/CD Pipeline with GitHub Actions, Pulumi, and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/695901d0d51b36f43c9cc5c0/695901d0d51b36f43c9cc5ca>)

## MONITORING & OBSERVABILITY FOR ML SYSTEMS

- **Linked lab listing** · [Basic Observability for FastAPI Applications with Prometheus and Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/69163893ef33274791595827>)
- **Linked lab listing** · [Load Testing a Machine Learning Application with Locust and Monitoring with Prometheus-Grafana](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6916384cb9829de70229b477/691638aeb5e680be14e94f2c>)
- **Lesson title verified** · [Class 1 - Monitoring & Observability](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/5/2>)

## ML SYSTEM DESIGN

- **Lesson title verified** · [Live Class 1 ML System Design](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/6/0>)
- **Lesson title verified** · [Live Class 2 ML System Design](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/6/1>)

## AWS FUNDAMENTALS FOR MLOPS

- **Lesson title verified** · [Episode2-AWS Fundamentals for MLOps](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/7/0>)

## COMPUTE & STORAGE FOR ML

- **Lesson title verified** · [Episode2-Compute & Storage for ML](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/8/0>)

## NETWORKING FOR ML SYSTEMS

- **Lesson title verified** · [Designing and Defining a Virtual Private Cloud](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/0>)
- **Lesson title verified** · [Internet Gateway and Routing Network Traffic](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/1>)
- **Lesson title verified** · [Public and Private Subnets](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/2>)
- **Linked lab listing** · [Public and Private Subnets In AWS](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/6900bb4d1696b9c20a150ea4>)
- **Lesson title verified** · [Launch An Ec2 Instance In A Virtual Private Cloud (VPC) -Lab-01](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/4>)
- **Linked lab listing** · [Launch An Ec2 Instance In A Virtual Private Cloud (vpc)](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a97>)
- **Lesson title verified** · [Deploying a Bastion Server in a Public Subnet -Lab-02](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/6>)
- **Linked lab listing** · [Deploying a Bastion Server in a Public Subnet](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a99>)
- **Lesson title verified** · [Creating and Configuring a Secure AWS VPC -Lab-03](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/8>)
- **Linked lab listing** · [Creating and Configuring a Secure AWS VPC](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a9b>)
- **Lesson title verified** · [Create a Secure SSH connection between a Bastion Server and a Private Instance -Lab-04](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/10>)
- **Linked lab listing** · [Create a Secure SSH connection between a Bastion Server and a Private Instance](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a9d>)
- **Lesson title verified** · [Deploying MySQL on EC2 Using Systemd -Lab-05 Part 1](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/12>)
- **Lesson title verified** · [Deploying MySQL on EC2 Using Systemd -Lab-05 Part 2](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/13>)
- **Linked lab listing** · [Deploying MySQL on EC2 Using Systemd](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00a9f>)
- **Lesson title verified** · [DEPLOY MONGODB IN EC2 USING SYSTEMD -Lab-06](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/15>)
- **Linked lab listing** · [DEPLOY MONGODB IN EC2 USING SYSTEMD](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00aa1>)
- **Lesson title verified** · [Deploying MySQL in a Private Subnet on AWS using Docker Compose -Lab-07](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/17>)
- **Linked lab listing** · [Deploying MySQL in a Private Subnet on AWS using Docker Compose](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00aa3>)
- **Lesson title verified** · [Deploy Nginx in EC2 using SystemD -Lab-08](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/9/19>)
- **Linked lab listing** · [Deploy Nginx in EC2 using systemd](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/68fb07a5824048d5e4b00a93/68fb07a6824048d5e4b00aa5>)

## INFRASTRUCTURE AS CODE FOR AWS

- **Lesson title verified** · [Infrastructure as Code for AWS](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/11/0>)
- **Linked lab listing** · [Setting Up a VPC](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151194>)
- **Linked lab listing** · [VPC with Public and Private Subnets, Route Tables, IGW, and NAT Gateway](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151196>)
- **Linked lab listing** · [Launch EC2 Instances in Public and Private Subnets](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a151198>)
- **Linked lab listing** · [SSH from Public Subnet Instance to Private Subnet Instance](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a15119a>)
- **Linked lab listing** · [AWS Infrastructure with GitHub Actions and SSH Access](<https://poridhi.io/lab-group-modules/68eb5ecf9f04a10ff512cbc4/6900c4061696b9c20a151190/6900c4061696b9c20a15119c>)

## DOCKER FUNDAMENTALS FOR ML WORKLOADS

- **Lesson title verified** · [Class 1 - Docker for MLOps](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/13/0>)
- **Lesson title verified** · [Docker Exam Discussion - Office Hours and Exam 1 Question Declaration](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/13/1>)

## MANAGING DOCKER IMAGES & REGISTRIES

- **Lesson title verified** · [Docker Architecture, Images, Layers, Registries](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/16/0>)

## CONTAINER NETWORKING

- **Lesson title verified** · [CN-lab-01 NETWORK NAMESPACE INSPECTING](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/0>)
- **Lesson title verified** · [CN-lab-02 CONNECT NETWORK NS TO HOST](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/1>)
- **Lesson title verified** · [CN-lab-03.1 CONNECT NETWORK NS TO ROOT](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/2>)
- **Lesson title verified** · [CN-lab-03.2 CONNECT NETWORK NS TO ROOT](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/3>)
- **Lesson title verified** · [CN-lab-04 EGRESS TRAFFIC](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/4>)
- **Lesson title verified** · [CN-lab-05 CONNECT TWO CUSTOM NETWORK NS](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/5>)
- **Lesson title verified** · [CN-lab-06BRIDGE NETWORKING AMONG NAMESPACES](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/17/6>)

## MULTI-CONTAINER ARCHITECTURES FOR ML SYSTEMS

- **Lesson title verified** · [Docker Networking, Multi Stage Builds, Compose - Part 1](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/18/0>)
- **Lesson title verified** · [Docker Networking, Multi Stage Builds, Compose - Part 2](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/18/1>)

## GPU-ACCELERATED CONTAINERS FOR ML/DL

- **Lesson title verified** · [Gpu container, ML Environment, Production Packaging - Part 1](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/19/0>)
- **Lesson title verified** · [GPU Container, ML Environment, Production Packaging Part 2](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/19/1>)

## DATA ENGINEERING CONCEPTS FOR MLOPS

- **Lesson title verified** · [Data Engineering Concepts for MLOps](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/21/0>)

## EVENT STREAMING WITH KAFKA

- **Lesson title verified** · [Event Streaming with Kafka](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/22/0>)
- **Lesson title verified** · [Event Streaming with Kafka - Part 2](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/22/1>)

## BATCH PROCESSING WITH APACHE SPARK

- **Lesson title verified** · [Class 1 - Introduction to Spark](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/23/0>)
- **Lesson title verified** · [Class 2 - Introduction to Spark](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/23/1>)

## WORKFLOW ORCHESTRATION WITH AIRFLOW

- **Lesson title verified** · [Workflow Orchestration with Airflow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/26/0>)
- **Lesson title verified** · [Class 2 - Workflow Orchestration with Airflow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/26/1>)
- **Lesson title verified** · [Class 3 - ML Workflow Orchestration with Airflow](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/26/2>)

## PROJECT SCAFFOLDING, ENVIRONMENT SETUP & COST GUARDRAILS

- **Lesson title verified** · [Class 1 - Project Scaffolding, Environment Setup & Cost Guardrails](<https://poridhi.io/course-content/v2/689c8df7a1f6c3e5abdfefba/28/0>)
