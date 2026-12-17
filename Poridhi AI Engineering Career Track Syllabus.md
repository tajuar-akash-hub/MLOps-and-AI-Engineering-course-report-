# Poridhi AI Engineering Career Track Syllabus

**6 milestones · 30 modules · 124 topics · 99 lab groups**

Source: [Poridhi AI Engineering course page](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/0). Open **Roadmap** to view the milestones or **Classes** to view the listed lessons.

| Milestone | Modules | Topics | Lab groups |
| --- | ---: | ---: | ---: |
| [Stage 1 — Deep Learning Framework Foundations](#stage-1--deep-learning-framework-foundations) | 6 | 24 | 19 |
| [Stage 2 — GPU Programming and Acceleration](#stage-2--gpu-programming-and-acceleration) | 4 | 16 | 12 |
| [Stage 3 — Transformer Architecture and Language Models](#stage-3--transformer-architecture-and-language-models) | 5 | 24 | 21 |
| [Stage 4 — Inference Optimization and Model Serving](#stage-4--inference-optimization-and-model-serving) | 5 | 20 | 17 |
| [Stage 5 — Advanced AI Systems and Agents](#stage-5--advanced-ai-systems-and-agents) | 5 | 20 | 15 |
| [Stage 6 — Production AI Engineering and MLOps](#stage-6--production-ai-engineering-and-mlops) | 5 | 20 | 15 |

[Classes and lesson links](#classes-and-lesson-links)

## Stage 1 — Deep Learning Framework Foundations

### Module 1 — Mathematical Foundations and Scalar Operations

**Topics**

- Implement scalar automatic differentiation from scratch
- Understand computational graphs and the chain rule
- Build foundation for tensor operations
- Master gradient computation concepts

**Lab groups**

- Lab 1.1: Scalar Class Implementation
- Lab 1.2: Autodiff Engine Development
- Lab 1.3: Gradient Testing Framework

### Module 2 — Tensor Fundamentals and Storage

**Topics**

- Implement efficient tensor storage and indexing
- Understand memory layout, strides, and broadcasting
- Build tensor operations with proper memory management
- Create tensor automatic differentiation

**Lab groups**

- Lab 2.1: TensorData Implementation
- Lab 2.2: Tensor Broadcasting System
- Lab 2.3: Tensor Autodiff Integration

### Module 3 — Core Mathematical Operations

**Topics**

- Implement fundamental mathematical operations
- Build element-wise and reduction operations
- Create matrix operations and linear algebra primitives
- Optimize operations for performance

**Lab groups**

- Lab 3.1: Element-wise Operations
- Lab 3.2: Reduction Operations
- Lab 3.3: Matrix Operations

### Module 4 — Neural Network Building Blocks

**Topics**

- Build neural network module system
- Implement activation functions and layers
- Create loss functions and training utilities
- Develop parameter management system

**Lab groups**

- Lab 4.1: Module System Design
- Lab 4.2: Activation Functions
- Lab 4.3: Neural Network Layers
- Lab 4.4: Training Infrastructure

### Module 5 — Convolutional Operations

**Topics**

- Implement convolution operations from scratch
- Build pooling layers and CNN components
- Create efficient convolution algorithms
- Optimize for different input sizes

**Lab groups**

- Lab 5.1: Basic Convolution
- Lab 5.2: Advanced Convolution Features
- Lab 5.3: Pooling Operations

### Module 6 — Performance Optimization

**Topics**

- Implement vectorized operations
- Add parallel processing capabilities
- Introduce GPU computing concepts
- Profile and optimize performance

**Lab groups**

- Lab 6.1: Fast Operations Implementation
- Lab 6.2: Parallel Processing
- Lab 6.3: GPU Introduction

## Stage 2 — GPU Programming and Acceleration

### Module 7 — CUDA Programming Fundamentals

**Topics**

- Understand GPU architecture and memory hierarchy
- Write basic CUDA kernels
- Manage GPU memory efficiently
- Debug and profile CUDA code

**Lab groups**

- Lab 7.1: First CUDA Kernels
- Lab 7.2: Memory Management
- Lab 7.3: Shared Memory Optimization

### Module 8 — Advanced CUDA Techniques

**Topics**

- Implement reduction operations on GPU
- Build matrix multiplication kernels
- Optimize memory access patterns
- Use CUDA libraries effectively

**Lab groups**

- Lab 8.1: Reduction Kernels
- Lab 8.2: Matrix Multiplication
- Lab 8.3: Library Integration

### Module 9 — Triton Programming

**Topics**

- Understand Triton programming model
- Write Triton kernels for ML operations
- Compare Triton vs CUDA approaches
- Optimize kernels for specific hardware

**Lab groups**

- Lab 9.1: Triton Basics
- Lab 9.2: Advanced Triton Operations
- Lab 9.3: Performance Comparison

### Module 10 — GPU-Accelerated Framework Integration

**Topics**

- Integrate GPU kernels with Minitorch
- Build efficient data transfer pipelines
- Implement mixed CPU/GPU operations
- Create production-ready GPU backend

**Lab groups**

- Lab 10.1: Minitorch GPU Backend
- Lab 10.2: Mixed Execution
- Lab 10.3: Production Integration

## Stage 3 — Transformer Architecture and Language Models

### Module 11 — Language Model Foundations

**Topics**

- Understand text tokenization strategies
- Implement embedding layers with Minitorch
- Build vocabulary management systems
- Create text preprocessing pipelines

**Lab groups**

- Lab 11.1: Tokenizer Implementation
- Lab 11.2: Embedding Layers
- Lab 11.3: Text Processing Pipeline

### Module 12 — Attention Mechanisms

**Topics**

- Implement attention from mathematical foundations
- Build self-attention and cross-attention
- Create multi-head attention in Minitorch
- Optimize attention for efficiency

**Lab groups**

- Lab 12.1: Basic Attention
- Lab 12.2: Multi-Head Attention
- Lab 12.3: Causal Attention
- Lab 12.4: Attention Visualization

### Module 13 — Transformer Architecture

**Topics**

- Build complete transformer blocks
- Implement layer normalization and residuals
- Create position encodings
- Assemble full transformer model

**Lab groups**

- Lab 13.1: Layer Normalization
- Lab 13.2: Transformer Block
- Lab 13.3: Position Encodings
- Lab 13.4: Full Transformer Assembly

### Module 14 — Training Infrastructure

**Topics**

- Implement advanced optimizers (AdamW)
- Build learning rate scheduling
- Create gradient accumulation
- Add training stability features

**Lab groups**

- Lab 14.1: AdamW Implementation
- Lab 14.2: Learning Rate Scheduling
- Lab 14.3: Training Stability

### Module 15 — Model Training and Evaluation

**Topics**

- Train transformer models on real datasets
- Implement proper evaluation metrics
- Build text generation capabilities
- Analyze model behavior and performance
- Implement various fine-tuning strategies
- Build parameter-efficient fine-tuning methods
- Create domain adaptation techniques
- Develop continual learning systems

**Lab groups**

- Lab 15.1: Dataset Training
- Lab 15.2: Text Generation
- Lab 15.3: Model Analysis
- Lab 15.4: Fine-tuning and Adaptation Techniques
- Lab 15.5: Parameter-Efficient Fine-tuning
- Lab 15.6: Domain Adaptation
- Lab 15.7: Continual Learning

## Stage 4 — Inference Optimization and Model Serving

### Module 16 — Inference Optimization Fundamentals

**Topics**

- Understand inference vs training differences
- Implement KV-cache for transformers
- Build batched inference systems
- Optimize memory usage patterns

**Lab groups**

- Lab 16.1: KV-Cache Implementation
- Lab 16.2: Dynamic Batching
- Lab 16.3: Memory Optimization

### Module 17 — PagedAttention and Advanced Memory

**Topics**

- Implement PagedAttention algorithm
- Build virtual memory concepts for GPU
- Create sophisticated memory management
- Optimize for variable sequence lengths

**Lab groups**

- Lab 17.1: PagedAttention Core
- Lab 17.2: Virtual Memory System
- Lab 17.3: Advanced Memory Pool
- Lab 17.4: Variable Length Optimization

### Module 18 — Custom CUDA Kernels for Inference

**Topics**

- Write specialized inference kernels
- Implement fused operations
- Optimize for specific hardware
- Profile and tune kernel performance

**Lab groups**

- Lab 18.1: Inference Kernels
- Lab 18.2: Fused Operations
- Lab 18.3: Hardware Optimization
- Lab 18.4: Performance Profiling

### Module 19 — Serving Infrastructure

**Topics**

- Build HTTP API for model serving
- Implement request queuing and scheduling
- Create monitoring and logging systems
- Handle concurrent requests efficiently

**Lab groups**

- Lab 19.1: API Server
- Lab 19.2: Request Scheduling
- Lab 19.3: Monitoring System

### Module 20 — Production Features

**Topics**

- Implement model parallelism
- Add quantization support
- Build auto-scaling capabilities
- Create deployment pipelines

**Lab groups**

- Lab 20.1: Model Parallelism
- Lab 20.2: Quantization Integration
- Lab 20.3: Production Deployment

## Stage 5 — Advanced AI Systems and Agents

### Module 21 — Chain-of-Thought and Advanced Reasoning

**Topics**

- Implement chain-of-thought prompting techniques
- Build multi-step reasoning systems
- Create self-consistency mechanisms
- Develop synthetic reasoning patterns

**Lab groups**

- Lab 21.1: CoT Implementation
- Lab 21.2: Self-Consistency Framework
- Lab 21.3: Advanced Reasoning Patterns

### Module 22 — RAG Systems and Vector Databases

**Topics**

- Build retrieval-augmented generation systems
- Implement vector databases and indexing
- Create embedding-based search systems
- Optimize retrieval performance

**Lab groups**

- Lab 22.1: Vector Database Implementation
- Lab 22.2: RAG Pipeline Development
- Lab 22.3: Advanced Retrieval Optimization

### Module 23 — Memory Architectures and Caching

**Topics**

- Design episodic and long-term memory systems
- Implement semantic caching mechanisms
- Build memory recall and storage systems
- Create memory-augmented reasoning

**Lab groups**

- Lab 23.1: Memory Architecture Design
- Lab 23.2: Semantic Caching
- Lab 23.3: Memory-Augmented Reasoning

### Module 24 — Agent Architecture and Tool Use

**Topics**

- Implement ReAct and tool-using agents
- Build agent planning and execution systems
- Create tool integration frameworks
- Develop autonomous agent behaviors

**Lab groups**

- Lab 24.1: ReAct Agent Implementation
- Lab 24.2: Tool Integration Framework
- Lab 24.3: Agent Planning Systems

### Module 25 — Multi-Agent Coordination and Orchestration

**Topics**

- Implement agent coordination protocols
- Build multi-agent orchestration systems
- Create collaborative planning mechanisms
- Handle distributed agent communication

**Lab groups**

- Lab 25.1: Multi-Agent Orchestration
- Lab 25.2: Collaborative Planning
- Lab 25.3: Role-Based Agent Systems

## Stage 6 — Production AI Engineering and MLOps

### Module 26 — System Design for AI-Powered Products

**Topics**

- Design end-to-end AI systems architecture
- Integrate LLMs with data pipelines and APIs
- Build modular and scalable AI systems
- Optimize for latency and performance

**Lab groups**

- Lab 26.1: AI System Architecture
- Lab 26.2: API Integration and Design
- Lab 26.3: Performance Optimization

### Module 27 — Model Serving and Deployment

**Topics**

- Deploy models using inference frameworks
- Implement autoscaling and load balancing
- Build production serving infrastructure
- Optimize serving performance

**Lab groups**

- Lab 27.1: Production Model Serving
- Lab 27.2: Autoscaling Implementation
- Lab 27.3: Advanced Serving Optimization

### Module 28 — Observability and Monitoring

**Topics**

- Implement comprehensive system monitoring
- Build observability pipelines
- Create alerting and incident response
- Track AI system performance metrics

**Lab groups**

- Lab 28.1: Monitoring Infrastructure
- Lab 28.2: AI-Specific Observability
- Lab 28.3: Alerting and Incident Response

### Module 29 — Safety, Security, and Guardrails

**Topics**

- Implement AI safety and security measures
- Build output moderation and guardrails
- Create safety monitoring systems
- Ensure responsible AI deployment

**Lab groups**

- Lab 29.1: Safety Guardrails
- Lab 29.2: Security Implementation
- Lab 29.3: Compliance and Governance

### Module 30 — MLOps and Production Pipelines

**Topics**

- Build CI/CD pipelines for AI systems
- Implement model versioning and management
- Create feedback loops and continuous improvement
- Automate deployment and monitoring

**Lab groups**

- Lab 30.1: CI/CD Pipeline
- Lab 30.2: Model Management
- Lab 30.3: Feedback and Optimization

## Classes and lesson links

The Classes sidebar lists 22 lessons in six sections, including **Introduction to Deep Learning with PyTorch** and **Autodifferentiation**, which are additional to the 30 roadmap modules.

### Introduction to Deep Learning with PyTorch

- [ORIENTATION CLASS](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/0)
- [Class 1 - Understanding Arrays and Tensors](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/1)
- [Class 2 - Understanding Automatic Differentiation](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/2)
- [Class 3 - PyTorch Foundations (Building Your First Neural Network and Network Architecture)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/3)
- [Class 4 - PyTorch Foundations (Forward Propagation and Training Pipeline)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/4)
- [Class 5 Machine Learning Modeling with PyTorch Regression,](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/5)
- [Class 6 - Transfer Learning with PyTorch and Tracking](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/6)
- [Building a ML Framework from Scratch-Scaffolding](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/7)

### Mathematical Foundations and Scalar Operations

- [Mathematical Foundations and Scalar Operations](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/1/0)
- [Mathematical Foundations and Scalar Operations-Part 2](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/1/1)

### Autodifferentiation

- [Class 1 Minitorch Module 1 -Autodifferentiation](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/2/0)
- [Class 2 - Autodifferentiation Part 2](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/2/1)

### Tensor Fundamentals and Storage

- [Class 1 - Minitorch  Tensors](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/0)
- [Class 2 - Minitorch - GPUs and Parallel Programming](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/1)
- [Class 3 - Minitorch - GPUs and Parallel Programming Part 2](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/2)
- [Clsss 4 - Training a Deep Learning Network with Minitorch](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/3)

### CUDA Programming Fundamentals

- [Introductory Class - GPU Programming with CUDA and Triton](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/0)
- [Classs 2 - CUDA Programming Fundamentals](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/1)
- [Class 3 - Memory Hierarchy and Memory Optimization](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/2)
- [Class 4- Memory Hierarchy and Memory Optimization - Part 2](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/3)

### Advanced CUDA Techniques

- [Advanced CUDA Techniques](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/0)
- [Advanced CUDA Techniques - Part 2](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/1)
