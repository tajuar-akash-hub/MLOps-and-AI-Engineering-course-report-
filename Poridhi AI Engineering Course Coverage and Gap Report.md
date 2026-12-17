# Poridhi AI Engineering -- Delivery and remaining work

**17 December 2026**

**What we delivered** -- I found 22 recordings and 29 S1 catalog entries, including one capstone placeholder. I counted core coverage for **16 topics**, including **7** with matching lab and class evidence.

**What we still need to deliver** -- I found **107 topics** still open. For **29** of these, we already have part of the lesson or practical work. I named the outstanding topics under each module.

**Hands-on delivery** -- I found **12** roadmap lab assignments with a thematic S1 counterpart. I listed **87** remaining assignments by their exact roadmap number and title.

**Scope** -- I excluded the standalone gradient fundamentals topic as a prerequisite. I kept using gradients and the chain rule to build an autodiff engine, and implementing matrix operations in MiniTorch. These are course implementations that build on the prerequisites.

**Evidence** -- I used 77 sampled positions across the 22 recordings and the 29 checked S1 detail pages. The lab pages showed a shared overview, so I used the specific titles and the class demos where available to assess the match.

[Full syllabus](Poridhi%20AI%20Engineering%20Career%20Track%20Syllabus.md) · [Class recordings](Poridhi%20AI%20Engineering%20Class%20Recordings%20Report.md) · [S1 lab inventory](Poridhi%20AI%20Engineering%20S1%20Lab%20Coverage.md)

## Delivery by stage

| Stage | Topics with core coverage | Partially covered topics still open | Topics still to cover | Lab equivalents | Labs still to cover |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1. Deep Learning Framework Foundations | 12 | 10 | 11 | 12 | 7 |
| 2. GPU Programming and Acceleration | 4 | 5 | 12 | 0 | 12 |
| 3. Transformer Architecture and Language Models | 0 | 4 | 24 | 0 | 21 |
| 4. Inference Optimization and Model Serving | 0 | 6 | 20 | 0 | 17 |
| 5. Advanced AI Systems and Agents | 0 | 0 | 20 | 0 | 15 |
| 6. Production AI Engineering and MLOps | 0 | 4 | 20 | 0 | 15 |

## Stage 1 -- Deep Learning Framework Foundations

### Module 1 -- Mathematical Foundations and Scalar Operations

**Recording evidence** -- [Mathematical Foundations and Scalar Operations (51:12)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/1/0) · [Class 1 — MiniTorch Module 1: Autodifferentiation (1:00:03)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/2/0) · [Class 2 — Autodifferentiation Part 2 (37:23 and 59:48)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/2/1)

**What we delivered**

- **Implement scalar automatic differentiation from scratch**
  - **Covered in S1 labs** -- The MiniTorch lab aligns with the scalar autodiff implementation demonstrated in class. [Autodifferentiation](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69860da50034fb95192d6e57>)
  - **Observed in video** -- The MiniTorch code shows scalar forward/backward methods and operation history.
- **Understand computational graphs and the chain rule**
  - **Covered in S1 labs** -- The lab connects operation history, computation graphs and reverse gradient propagation. [Autodifferentiation](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69860da50034fb95192d6e57>)
  - **Observed in video** -- A worked x → y → z graph shows reverse gradients through the chain rule.
- **Build foundation for tensor operations**
  - **Partly covered in S1 labs** -- Scalar operators provide a starting point for tensor operations. [Project Scaffolding & Mathematical Operators](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69860709e5a342aec873234e>)
  - **Observed in video** -- Scalar operators, list map/zip/reduce, and backward helpers supply the starting point for tensor operations.

**Topics still to cover**

I found core coverage for the topics in this module.

**Planned lab matches**

- **Thematic match** · Lab 1.1: Scalar Class Implementation — The Autodifferentiation lab aligns with the Scalar history and ScalarFunction demos.
- **Thematic match** · Lab 1.2: Autodiff Engine Development — The Autodifferentiation lab aligns with computation history and backward propagation.
- **Partial match** · Lab 1.3: Gradient Testing Framework — Operator property tests and autodiff test files appear in recordings. A complete gradient-checking exercise remains unverified.

**Labs still to cover**

- Lab 1.3: Gradient Testing Framework

### Module 2 -- Tensor Fundamentals and Storage

**Recording evidence** -- [Class 1 — MiniTorch Tensors (1:27:27 and 1:38:22)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/0) · [Class 3 — MiniTorch GPUs and Parallel Programming Part 2 (54:42)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/2)

**What we delivered**

- **Implement efficient tensor storage and indexing**
  - **Covered in S1 labs** -- The lab aligns with the TensorData storage and indexing demonstrated in class. [Tensors](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69b29c1f23b200e2a40fdc9a>)
  - **Observed in video** -- tensor_data.py maps multidimensional indices to flat storage using strides.
- **Understand memory layout, strides, and broadcasting**
  - **Covered in S1 labs** -- The lab aligns with the strides and broadcasting demonstration. [Tensors](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69b29c1f23b200e2a40fdc9a>)
  - **Observed in video** -- The class diagrams shape, stride-based storage, and broadcasting.

**Topics still to cover**

- **Build tensor operations with proper memory management**
  - **Partly covered in S1 labs** -- Storage and indexing are available. I still need the complete memory-aware operations exercise. [Tensors](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69b29c1f23b200e2a40fdc9a>)
  - **Partial video evidence** -- Storage and indexing are demonstrated. Full memory-aware tensor-operation implementation remains unverified.
- **Create tensor automatic differentiation**
  - **Partly covered in S1 labs** -- Both foundations are available. I still need the exercise that joins tensor operations and backward propagation. [Tensors](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69b29c1f23b200e2a40fdc9a>) · [Autodifferentiation](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69860da50034fb95192d6e57>)
  - **Partial video evidence** -- The recordings show scalar backward logic and discuss tensor or batch gradients. Tensor-level backward implementation remains unverified.

**Planned lab matches**

- **Thematic match** · Lab 2.1: TensorData Implementation — The Tensors lab aligns with the TensorData storage and indexing demo.
- **Thematic match** · Lab 2.2: Tensor Broadcasting System — The Tensors lab aligns with the broadcast-shape example.
- **Partial match** · Lab 2.3: Tensor Autodiff Integration — Tensors and Autodifferentiation are available as separate labs. The exercise that joins tensor operations to backward propagation remains unverified.

**Labs still to cover**

- Lab 2.3: Tensor Autodiff Integration

### Module 3 -- Core Mathematical Operations

**Recording evidence** -- [Mathematical Foundations and Scalar Operations (51:12 and 1:21:55)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/1/0) · [Class 3 — MiniTorch GPUs and Parallel Programming Part 2 (54:42)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/2)

**What we delivered**

- **Implement fundamental mathematical operations**
  - **Covered in S1 labs** -- The lab aligns with the scalar operators and derivative helpers in the recorded implementation. [Project Scaffolding & Mathematical Operators](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69860709e5a342aec873234e>)
  - **Observed in video** -- Scalar math operators and derivative helpers are shown in the implementation.
- **Build element-wise and reduction operations**
  - **Partly covered in S1 labs** -- The recorded examples cover map, zip and reduce. I still need complete tensor reduction practice. [Project Scaffolding & Mathematical Operators](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69860709e5a342aec873234e>) · [Tensors](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69b29c1f23b200e2a40fdc9a>)
  - **Observed in video** -- List operations and reductions are implemented. MiniTorch fast tensor map, zip, and reduce are introduced.

**Topics still to cover**

- **Create matrix operations and linear algebra primitives**
  - **Partly covered in S1 labs** -- The companion lesson introduces matrix multiplication. The full set of linear algebra primitives still needs an exercise. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Partial video evidence** -- The Numba fast-ops lesson introduces matrix multiplication. Construction of a broader set of linear algebra primitives remains unverified.
- **Optimize operations for performance**
  - **Partly covered in S1 labs** -- Parallel operations provide the starting point. I still need measured framework optimization. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Partial video evidence** -- The class introduces Numba acceleration. A measured optimization exercise for the framework operations remains unverified.

**Planned lab matches**

- **Thematic match** · Lab 3.1: Element-wise Operations — The mathematical-operators and Tensors labs align with element-wise operations.
- **Partial match** · Lab 3.2: Reduction Operations — List reductions and tensor-reduction code structure appear in recordings. Complete tensor-reduction practice remains unverified.
- **Partial match** · Lab 3.3: Matrix Operations — The parallel-computing lesson names accelerated matrix multiplication. A complete matrix-operations lab exercise remains unverified.

**Labs still to cover**

- Lab 3.2: Reduction Operations
- Lab 3.3: Matrix Operations

### Module 4 -- Neural Network Building Blocks

**Recording evidence** -- [Mathematical Foundations and Scalar Operations — Part 2 (56:28)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/1/1) · [Class 3 — PyTorch Foundations (Building Your First Neural Network and Network Architecture) (1:12:04 and 2:02:02)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/3) · [Class 4 — PyTorch Foundations (Forward Propagation and Training Pipeline) (28:40)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/4) · [Class 5 — Machine Learning Modeling with PyTorch Regression (20:59)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/5) · [Class 4 — Training a Deep Learning Network with MiniTorch (1:05:34)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/3)

**What we delivered**

- **Implement activation functions and layers**
  - **Covered in S1 labs** -- The ReLU activity and network lab align with the activation and layer examples in class. [Adding Non-Linearity (ReLU)](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/694a4fe01a35130ee9b7cbdb/694a532f1a35130ee9b7cc61>) · [Deep Learning Networks](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91cabbfa7b7946e196158>)
  - **Observed in video** -- The lessons implement ReLU and demonstrate fully connected and convolutional layers.

**Topics still to cover**

- **Build neural network module system**
  - **Partly covered in S1 labs** -- The network lab supports this topic. I still need a complete module-system implementation. [Deep Learning Networks](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91cabbfa7b7946e196158>)
  - **Partial video evidence** -- The framework guide introduces a module system and shows named parameter traversal. The full module implementation remains unverified.
- **Create loss functions and training utilities**
  - **Partly covered in S1 labs** -- The PyTorch training exercise demonstrates the flow. I still need the reusable MiniTorch implementation. [Training Engine](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/696c9538e5a342aec86fbb3a/696c9538e5a342aec86fbb40>)
  - **Partial video evidence** -- Loss, backward propagation, and a PyTorch training loop are shown. Building reusable MiniTorch loss and training utilities remains unverified.
- **Develop parameter management system**
  - **Partly covered in S1 labs** -- The lab supports network construction. I still need the complete parameter registration and update behavior. [Deep Learning Networks](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91cabbfa7b7946e196158>)
  - **Partial video evidence** -- Named weights and biases appear as Parameter objects. Full parameter registration and update behavior remains unverified.

**Planned lab matches**

- **Thematic match** · Lab 4.1: Module System Design — The Project Scaffolding guide shown in class identifies the module system as a lab task.
- **Thematic match** · Lab 4.2: Activation Functions — The Adding Non-Linearity lab and ReLU implementation address the activation theme.
- **Thematic match** · Lab 4.3: Neural Network Layers — The Deep Learning Networks lab aligns with the demonstrated CNN layers.
- **Partial match** · Lab 4.4: Training Infrastructure — The Training Engine lab and training-loop demo support the theme. A reusable MiniTorch training-infrastructure exercise remains unverified.

**Labs still to cover**

- Lab 4.4: Training Infrastructure

### Module 5 -- Convolutional Operations

**Recording evidence** -- [Class 4 — Training a Deep Learning Network with MiniTorch (16:27, 40:59 and 1:05:34)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/3)

**What we delivered**

- **Implement convolution operations from scratch**
  - **Partly covered in S1 labs** -- The PyTorch CNN exercise applies convolution. The from-scratch implementation is evidenced by the recording. [CNN & Model Comparison](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/695ba85124994036527e00d8/695ba85124994036527e00e0>)
  - **Observed in video** -- The class traces padded 2D convolution through input and weight strides.
- **Build pooling layers and CNN components**
  - **Partly covered in S1 labs** -- The labs support assembling CNNs. The pooling and component lesson supplies the core evidence. [CNN & Model Comparison](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/695ba85124994036527e00d8/695ba85124994036527e00e0>) · [Deep Learning Networks](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91cabbfa7b7946e196158>)
  - **Observed in video** -- The MNIST example assembles convolution, pooling, linear, dropout, and softmax components.

**Topics still to cover**

- **Create efficient convolution algorithms**
  - **Partly covered in S1 labs** -- The labs provide parallelism and CNN practice. I still need optimized convolution algorithms. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>) · [Deep Learning Networks](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91cabbfa7b7946e196158>)
  - **Partial video evidence** -- Stride-aware convolution loops are shown. A measured optimization or efficient alternative remains unverified.
- **Optimize for different input sizes**
  - **Partial video evidence** -- The sampled assessment shows a fixed MNIST input shape. Optimization across input sizes remains unverified.

**Planned lab matches**

- **Thematic match** · Lab 5.1: Basic Convolution — The Deep Learning Networks lab guide and code demo show padded 2D convolution.
- **Partial match** · Lab 5.2: Advanced Convolution Features — The convolution demo includes padding and strides. Further advanced features and optimization are unverified.
- **Thematic match** · Lab 5.3: Pooling Operations — The Deep Learning Networks lab guide includes pooling in its MNIST CNN.

**Labs still to cover**

- Lab 5.2: Advanced Convolution Features

### Module 6 -- Performance Optimization

**Recording evidence** -- [Class 2 — MiniTorch GPUs and Parallel Programming (16:26 and 40:56)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/1) · [Class 3 — MiniTorch GPUs and Parallel Programming Part 2 (54:42)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/2) · [Advanced CUDA Techniques (32:31 and 36:35)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/0)

**What we delivered**

- **Add parallel processing capabilities**
  - **Covered in S1 labs** -- The lab aligns with the parallel-processing implementation shown in class. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Observed in video** -- The class demonstrates JIT and prange and introduces the accelerated FastOps backend.
- **Introduce GPU computing concepts**
  - **Observed in video** -- The recordings show host–device offload, GPU architecture, and kernel execution hierarchy.

**Topics still to cover**

- **Implement vectorized operations**
  - **Partly covered in S1 labs** -- The lab supports vectorized operations. I still need the full framework implementation. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Partial video evidence** -- Vectorized operations are referenced in follow-up material. MiniTorch tensor acceleration is shown, with a dedicated vectorization implementation unverified.
- **Profile and optimize performance**
  - **Partly covered in S1 labs** -- Parallel computation is available. I still need a profiling and optimization exercise with measurements. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Partial video evidence** -- The recordings discuss overhead and time a standalone CUDA kernel. A profiling-driven optimization cycle for the framework remains unverified.

**Planned lab matches**

- **Thematic match** · Lab 6.1: Fast Operations Implementation — The Parallel Computing lab aligns with the FastOps demo.
- **Thematic match** · Lab 6.2: Parallel Processing — The Parallel Computing lab aligns with JIT and prange coverage.
- **Partial match** · Lab 6.3: GPU Introduction — GPU offload is taught in recordings. The S1 listing leaves the depth of the GPU exercise unclear.

**Labs still to cover**

- Lab 6.3: GPU Introduction

## Stage 2 -- GPU Programming and Acceleration

### Module 7 -- CUDA Programming Fundamentals

**Recording evidence** -- [Introductory Class — GPU Programming with CUDA and Triton (2:08:43 and 2:24:47)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/0) · [Class 2 — CUDA Programming Fundamentals (15:43 and 39:09)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/1) · [Class 4 — Memory Hierarchy and Memory Optimization Part 2 (40:33 and 1:12:58)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/3) · [Advanced CUDA Techniques (32:31 and 36:35)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/0)

**What we delivered**

- **Understand GPU architecture and memory hierarchy**
  - **Observed in video** -- The classes show streaming multiprocessors, warps, registers, caches, shared memory, and global memory.
- **Write basic CUDA kernels**
  - **Observed in video** -- TensorCode demonstrates basic CUDA kernel launches and 2D thread indexing.
- **Manage GPU memory efficiently**
  - **Observed in video** -- Memory hierarchy, pinned memory, stream overlap, allocation, and host–device transfer costs are shown.

**Topics still to cover**

- **Debug and profile CUDA code**
  - **Partial video evidence** -- A diagnostic kernel and kernel timing are shown. A dedicated debugging and profiling workflow remains unverified.

**Planned lab matches**

- **No S1 match identified** · Lab 7.1: First CUDA Kernels — A first CUDA kernel appears in TensorCode during class. The S1 catalog has no identified counterpart for this CUDA exercise.
- **No S1 match identified** · Lab 7.2: Memory Management — Recorded demos cover memory concepts and transfers. No dedicated S1 CUDA memory-management exercise was identified.
- **No S1 match identified** · Lab 7.3: Shared Memory Optimization — Shared memory is taught in class. A matching S1 shared-memory optimization exercise was not identified.

**Labs still to cover**

- Lab 7.1: First CUDA Kernels
- Lab 7.2: Memory Management
- Lab 7.3: Shared Memory Optimization

### Module 8 -- Advanced CUDA Techniques

**Recording evidence** -- [Class 3 — MiniTorch GPUs and Parallel Programming Part 2 (54:42)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/2) · [Advanced CUDA Techniques (8:10 and 32:31)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/0) · [Advanced CUDA Techniques — Part 2 (23:58 and 38:20)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/1)

**What we delivered**

- **Optimize memory access patterns**
  - **Observed in video** -- Bank conflicts, stride-dependent access patterns, and explicit bounds handling appear in the recordings.

**Topics still to cover**

- **Implement reduction operations on GPU**
  - **Partial video evidence** -- The materials show CPU tensor reduction and GPU vector addition. A GPU reduction implementation remains unverified.
- **Build matrix multiplication kernels**
  - **Partly covered in S1 labs** -- This supports matrix multiplication practice. I still need the dedicated CUDA matrix multiplication kernel. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Partial video evidence** -- Numba fast operations mention CPU matrix multiplication. A native CUDA matrix-multiplication kernel remains unverified.
- **Use CUDA libraries effectively**
  - **Partial video evidence** -- A CUDA library integration workflow remains unverified.

**Planned lab matches**

- **Partial match** · Lab 8.1: Reduction Kernels — Parallel Computing and its recordings give CPU reduction practice or context. A GPU reduction exercise remains unverified.
- **Partial match** · Lab 8.2: Matrix Multiplication — Parallel Computing provides related matrix-operation context. A native CUDA matmul exercise remains unverified.
- **No S1 match identified** · Lab 8.3: Library Integration — No S1 CUDA library integration counterpart was identified.

**Labs still to cover**

- Lab 8.1: Reduction Kernels
- Lab 8.2: Matrix Multiplication
- Lab 8.3: Library Integration

### Module 9 -- Triton Programming

**Recording evidence** -- [Advanced CUDA Techniques — Part 2 (38:20 and 43:07)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/1)

**Topics still to cover**

- **Understand Triton programming model**
  - **Partial video evidence** -- A block-style program and mask illustrate the tail of a five-element input. A complete Triton program was not verified.
- **Write Triton kernels for ML operations**
- **Compare Triton vs CUDA approaches**
- **Optimize kernels for specific hardware**

**Planned lab matches**

- **No S1 match identified** · Lab 9.1: Triton Basics
- **No S1 match identified** · Lab 9.2: Advanced Triton Operations
- **No S1 match identified** · Lab 9.3: Performance Comparison

**Labs still to cover**

- Lab 9.1: Triton Basics
- Lab 9.2: Advanced Triton Operations
- Lab 9.3: Performance Comparison

### Module 10 -- GPU-Accelerated Framework Integration

**Recording evidence** -- [Class 3 — MiniTorch GPUs and Parallel Programming Part 2 (21:58 and 54:42)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/2) · [Class 4 — Memory Hierarchy and Memory Optimization Part 2 (1:12:58)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/3)

**Topics still to cover**

- **Integrate GPU kernels with Minitorch**
- **Build efficient data transfer pipelines**
  - **Partly covered in S1 labs** -- The parallel work provides context for offloading. The full transfer pipeline still needs coverage. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Partial video evidence** -- CUDA stream diagrams show overlapped host–device transfers and compute. An integrated pipeline remains unverified.
- **Implement mixed CPU/GPU operations**
  - **Partly covered in S1 labs** -- This supports the GPU implementation. I still need coordinated CPU/GPU behavior in the framework. [Parallel Computing](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/698605d50034fb95192d6c6c/69c91c944a49372ba78adc55>)
  - **Partial video evidence** -- The recordings show host/device offload and CPU-accelerated MiniTorch operations. A mixed-execution framework path remains unverified.
- **Create production-ready GPU backend**

**Planned lab matches**

- **No S1 match identified** · Lab 10.1: Minitorch GPU Backend
- **No S1 match identified** · Lab 10.2: Mixed Execution
- **No S1 match identified** · Lab 10.3: Production Integration

**Labs still to cover**

- Lab 10.1: Minitorch GPU Backend
- Lab 10.2: Mixed Execution
- Lab 10.3: Production Integration

## Stage 3 -- Transformer Architecture and Language Models

### Module 11 -- Language Model Foundations

**Topics still to cover**

- **Understand text tokenization strategies**
- **Implement embedding layers with Minitorch**
- **Build vocabulary management systems**
- **Create text preprocessing pipelines**

**Planned lab matches**

- **No S1 match identified** · Lab 11.1: Tokenizer Implementation
- **No S1 match identified** · Lab 11.2: Embedding Layers
- **No S1 match identified** · Lab 11.3: Text Processing Pipeline

**Labs still to cover**

- Lab 11.1: Tokenizer Implementation
- Lab 11.2: Embedding Layers
- Lab 11.3: Text Processing Pipeline

### Module 12 -- Attention Mechanisms

**Topics still to cover**

- **Implement attention from mathematical foundations**
- **Build self-attention and cross-attention**
- **Create multi-head attention in Minitorch**
- **Optimize attention for efficiency**

**Planned lab matches**

- **No S1 match identified** · Lab 12.1: Basic Attention
- **No S1 match identified** · Lab 12.2: Multi-Head Attention
- **No S1 match identified** · Lab 12.3: Causal Attention
- **No S1 match identified** · Lab 12.4: Attention Visualization

**Labs still to cover**

- Lab 12.1: Basic Attention
- Lab 12.2: Multi-Head Attention
- Lab 12.3: Causal Attention
- Lab 12.4: Attention Visualization

### Module 13 -- Transformer Architecture

**Recording evidence** -- [Orientation Class (1:24:55)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/0)

**Topics still to cover**

- **Build complete transformer blocks**
- **Implement layer normalization and residuals**
- **Create position encodings**
- **Assemble full transformer model**

**Planned lab matches**

- **No S1 match identified** · Lab 13.1: Layer Normalization
- **No S1 match identified** · Lab 13.2: Transformer Block
- **No S1 match identified** · Lab 13.3: Position Encodings
- **No S1 match identified** · Lab 13.4: Full Transformer Assembly

**Labs still to cover**

- Lab 13.1: Layer Normalization
- Lab 13.2: Transformer Block
- Lab 13.3: Position Encodings
- Lab 13.4: Full Transformer Assembly

### Module 14 -- Training Infrastructure

**Recording evidence** -- [Building an ML Framework from Scratch — Scaffolding (28:08)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/7)

**Topics still to cover**

- **Implement advanced optimizers (AdamW)**
  - **Partly covered in S1 labs** -- A training loop is available. I still need AdamW implemented and exercised in the transformer training stack. [Training Engine](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/696c9538e5a342aec86fbb3a/696c9538e5a342aec86fbb40>)
  - **Partial video evidence** -- Scaffolding names SGD and Adam. An AdamW implementation remains unverified.
- **Build learning rate scheduling**
- **Create gradient accumulation**
- **Add training stability features**

**Planned lab matches**

- **No S1 match identified** · Lab 14.1: AdamW Implementation
- **No S1 match identified** · Lab 14.2: Learning Rate Scheduling
- **No S1 match identified** · Lab 14.3: Training Stability

**Labs still to cover**

- Lab 14.1: AdamW Implementation
- Lab 14.2: Learning Rate Scheduling
- Lab 14.3: Training Stability

### Module 15 -- Model Training and Evaluation

**Recording evidence** -- [Class 6 — Transfer Learning with PyTorch and Tracking (1:46:33 and 1:59:51)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/6)

**Topics still to cover**

- **Train transformer models on real datasets**
- **Implement proper evaluation metrics**
  - **Partly covered in S1 labs** -- Classifier evaluation offers practice. I still need language-model metrics and evaluation. [Training & Evaluating a Transfer Learning Model](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/6964f9350034fb951928eace/6964f9350034fb951928ead4>)
  - **Partial video evidence** -- The transfer-learning recording shows prediction checks on held-out images. Language-model evaluation metrics remain unverified.
- **Build text generation capabilities**
- **Analyze model behavior and performance**
  - **Partly covered in S1 labs** -- Model comparison provides practice. I still need analysis of language-model performance and behavior. [Model Architecture Comparison](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/696d2fa10034fb95192a1f66/696d2fa10034fb95192a1f6e>)
  - **Partial video evidence** -- The lesson inspects classifier predictions and probabilities. Language-model behavior analysis remains unverified.
- **Implement various fine-tuning strategies**
  - **Partly covered in S1 labs** -- Classifier adaptation is available. I still need language-model fine-tuning workflows. [Training & Evaluating a Transfer Learning Model](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/6964f9350034fb951928eace/6964f9350034fb951928ead4>)
  - **Partial video evidence** -- The class freezes an image model’s base and trains a replacement classifier. Transformer fine-tuning strategies remain unverified.
- **Build parameter-efficient fine-tuning methods**
- **Create domain adaptation techniques**
- **Develop continual learning systems**

**Planned lab matches**

- **Partial match** · Lab 15.1: Dataset Training — The transfer-learning lab provides small-model dataset training. Transformer dataset training remains unverified.
- **No S1 match identified** · Lab 15.2: Text Generation
- **Partial match** · Lab 15.3: Model Analysis — Model Architecture Comparison offers small-model comparison practice. Language-model analysis remains unverified.
- **Partial match** · Lab 15.4: Fine-tuning and Adaptation Techniques — Image transfer learning offers a related adaptation example. Transformer fine-tuning practice remains unverified.
- **No S1 match identified** · Lab 15.5: Parameter-Efficient Fine-tuning
- **No S1 match identified** · Lab 15.6: Domain Adaptation
- **No S1 match identified** · Lab 15.7: Continual Learning

**Labs still to cover**

- Lab 15.1: Dataset Training
- Lab 15.2: Text Generation
- Lab 15.3: Model Analysis
- Lab 15.4: Fine-tuning and Adaptation Techniques
- Lab 15.5: Parameter-Efficient Fine-tuning
- Lab 15.6: Domain Adaptation
- Lab 15.7: Continual Learning

## Stage 4 -- Inference Optimization and Model Serving

### Module 16 -- Inference Optimization Fundamentals

**Recording evidence** -- [Class 5 — Machine Learning Modeling with PyTorch Regression (20:59)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/5) · [Class 6 — Transfer Learning with PyTorch and Tracking (1:59:51)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/6)

**Topics still to cover**

- **Understand inference vs training differences**
  - **Partial video evidence** -- PyTorch training and held-out inference are shown as separate steps. Inference-specific throughput, latency, and resource trade-offs remain unverified.
- **Implement KV-cache for transformers**
- **Build batched inference systems**
- **Optimize memory usage patterns**

**Planned lab matches**

- **No S1 match identified** · Lab 16.1: KV-Cache Implementation
- **No S1 match identified** · Lab 16.2: Dynamic Batching
- **No S1 match identified** · Lab 16.3: Memory Optimization

**Labs still to cover**

- Lab 16.1: KV-Cache Implementation
- Lab 16.2: Dynamic Batching
- Lab 16.3: Memory Optimization

### Module 17 -- PagedAttention and Advanced Memory

**Topics still to cover**

- **Implement PagedAttention algorithm**
- **Build virtual memory concepts for GPU**
- **Create sophisticated memory management**
- **Optimize for variable sequence lengths**

**Planned lab matches**

- **No S1 match identified** · Lab 17.1: PagedAttention Core
- **No S1 match identified** · Lab 17.2: Virtual Memory System
- **No S1 match identified** · Lab 17.3: Advanced Memory Pool
- **No S1 match identified** · Lab 17.4: Variable Length Optimization

**Labs still to cover**

- Lab 17.1: PagedAttention Core
- Lab 17.2: Virtual Memory System
- Lab 17.3: Advanced Memory Pool
- Lab 17.4: Variable Length Optimization

### Module 18 -- Custom CUDA Kernels for Inference

**Recording evidence** -- [Class 3 — Memory Hierarchy and Memory Optimization (39:11)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/2) · [Advanced CUDA Techniques (32:31 and 36:35)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/0) · [Advanced CUDA Techniques — Part 2 (43:07)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/1)

**Topics still to cover**

- **Write specialized inference kernels**
- **Implement fused operations**
  - **Partial video evidence** -- A diagram shows separate add and scale kernels with an intermediate buffer. A fused inference kernel remains unverified.
- **Optimize for specific hardware**
  - **Partial video evidence** -- The class discusses A100 precision formats and CUDA hardware considerations. Hardware-specific inference tuning remains unverified.
- **Profile and tune kernel performance**
  - **Partial video evidence** -- Vector-add kernel timing is shown. Profiling and tuning an inference kernel remains unverified.

**Planned lab matches**

- **No S1 match identified** · Lab 18.1: Inference Kernels
- **No S1 match identified** · Lab 18.2: Fused Operations
- **No S1 match identified** · Lab 18.3: Hardware Optimization
- **No S1 match identified** · Lab 18.4: Performance Profiling

**Labs still to cover**

- Lab 18.1: Inference Kernels
- Lab 18.2: Fused Operations
- Lab 18.3: Hardware Optimization
- Lab 18.4: Performance Profiling

### Module 19 -- Serving Infrastructure

**Topics still to cover**

- **Build HTTP API for model serving**
  - **Partly covered in S1 labs** -- The Gradio app exposes inference. I still need the dedicated HTTP serving API. [Crafting and Launching Gradio Applications](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/6979a8280034fb95192bd308/6979a8280034fb95192bd30e>)
- **Implement request queuing and scheduling**
- **Create monitoring and logging systems**
- **Handle concurrent requests efficiently**

**Planned lab matches**

- **No S1 match identified** · Lab 19.1: API Server
- **No S1 match identified** · Lab 19.2: Request Scheduling
- **No S1 match identified** · Lab 19.3: Monitoring System

**Labs still to cover**

- Lab 19.1: API Server
- Lab 19.2: Request Scheduling
- Lab 19.3: Monitoring System

### Module 20 -- Production Features

**Topics still to cover**

- **Implement model parallelism**
- **Add quantization support**
- **Build auto-scaling capabilities**
- **Create deployment pipelines**
  - **Partly covered in S1 labs** -- Launching an app shows a deployment step. I still need the production deployment pipeline. [Crafting and Launching Gradio Applications](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/6979a8280034fb95192bd308/6979a8280034fb95192bd30e>)

**Planned lab matches**

- **No S1 match identified** · Lab 20.1: Model Parallelism
- **No S1 match identified** · Lab 20.2: Quantization Integration
- **Partial match** · Lab 20.3: Production Deployment — The catalog offers a Gradio app launch. A production deployment pipeline remains unverified.

**Labs still to cover**

- Lab 20.1: Model Parallelism
- Lab 20.2: Quantization Integration
- Lab 20.3: Production Deployment

## Stage 5 -- Advanced AI Systems and Agents

### Module 21 -- Chain-of-Thought and Advanced Reasoning

**Topics still to cover**

- **Implement chain-of-thought prompting techniques**
- **Build multi-step reasoning systems**
- **Create self-consistency mechanisms**
- **Develop synthetic reasoning patterns**

**Planned lab matches**

- **No S1 match identified** · Lab 21.1: CoT Implementation
- **No S1 match identified** · Lab 21.2: Self-Consistency Framework
- **No S1 match identified** · Lab 21.3: Advanced Reasoning Patterns

**Labs still to cover**

- Lab 21.1: CoT Implementation
- Lab 21.2: Self-Consistency Framework
- Lab 21.3: Advanced Reasoning Patterns

### Module 22 -- RAG Systems and Vector Databases

**Topics still to cover**

- **Build retrieval-augmented generation systems**
- **Implement vector databases and indexing**
- **Create embedding-based search systems**
- **Optimize retrieval performance**

**Planned lab matches**

- **No S1 match identified** · Lab 22.1: Vector Database Implementation
- **No S1 match identified** · Lab 22.2: RAG Pipeline Development
- **No S1 match identified** · Lab 22.3: Advanced Retrieval Optimization

**Labs still to cover**

- Lab 22.1: Vector Database Implementation
- Lab 22.2: RAG Pipeline Development
- Lab 22.3: Advanced Retrieval Optimization

### Module 23 -- Memory Architectures and Caching

**Topics still to cover**

- **Design episodic and long-term memory systems**
- **Implement semantic caching mechanisms**
- **Build memory recall and storage systems**
- **Create memory-augmented reasoning**

**Planned lab matches**

- **No S1 match identified** · Lab 23.1: Memory Architecture Design
- **No S1 match identified** · Lab 23.2: Semantic Caching
- **No S1 match identified** · Lab 23.3: Memory-Augmented Reasoning

**Labs still to cover**

- Lab 23.1: Memory Architecture Design
- Lab 23.2: Semantic Caching
- Lab 23.3: Memory-Augmented Reasoning

### Module 24 -- Agent Architecture and Tool Use

**Recording evidence** -- [Orientation Class (8:19)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/0)

**Topics still to cover**

- **Implement ReAct and tool-using agents**
- **Build agent planning and execution systems**
- **Create tool integration frameworks**
- **Develop autonomous agent behaviors**

**Planned lab matches**

- **No S1 match identified** · Lab 24.1: ReAct Agent Implementation
- **No S1 match identified** · Lab 24.2: Tool Integration Framework
- **No S1 match identified** · Lab 24.3: Agent Planning Systems

**Labs still to cover**

- Lab 24.1: ReAct Agent Implementation
- Lab 24.2: Tool Integration Framework
- Lab 24.3: Agent Planning Systems

### Module 25 -- Multi-Agent Coordination and Orchestration

**Recording evidence** -- [Orientation Class (8:19)](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/0)

**Topics still to cover**

- **Implement agent coordination protocols**
- **Build multi-agent orchestration systems**
- **Create collaborative planning mechanisms**
- **Handle distributed agent communication**

**Planned lab matches**

- **No S1 match identified** · Lab 25.1: Multi-Agent Orchestration
- **No S1 match identified** · Lab 25.2: Collaborative Planning
- **No S1 match identified** · Lab 25.3: Role-Based Agent Systems

**Labs still to cover**

- Lab 25.1: Multi-Agent Orchestration
- Lab 25.2: Collaborative Planning
- Lab 25.3: Role-Based Agent Systems

## Stage 6 -- Production AI Engineering and MLOps

### Module 26 -- System Design for AI-Powered Products

**Topics still to cover**

- **Design end-to-end AI systems architecture**
- **Integrate LLMs with data pipelines and APIs**
- **Build modular and scalable AI systems**
  - **Partly covered in S1 labs** -- Modular PyTorch code is available. I still need the scalable AI system implementation. [Complete Pipeline](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/696c9538e5a342aec86fbb3a/696c979ee5a342aec86fbbc8>)
- **Optimize for latency and performance**

**Planned lab matches**

- **No S1 match identified** · Lab 26.1: AI System Architecture
- **No S1 match identified** · Lab 26.2: API Integration and Design
- **No S1 match identified** · Lab 26.3: Performance Optimization

**Labs still to cover**

- Lab 26.1: AI System Architecture
- Lab 26.2: API Integration and Design
- Lab 26.3: Performance Optimization

### Module 27 -- Model Serving and Deployment

**Topics still to cover**

- **Deploy models using inference frameworks**
  - **Partly covered in S1 labs** -- A classifier and demo app are available. I still need deployment using the inference serving frameworks in this module. [PyTorch Model Deployment Fundamentals & Building an EfficientNetB2 Classifier](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/6979a8280034fb95192bd308/6979a8280034fb95192bd30c>) · [Crafting and Launching Gradio Applications](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/6979a8280034fb95192bd308/6979a8280034fb95192bd30e>)
- **Implement autoscaling and load balancing**
- **Build production serving infrastructure**
- **Optimize serving performance**

**Planned lab matches**

- **Partial match** · Lab 27.1: Production Model Serving — The catalog has a PyTorch classifier deployment and Gradio launch. Production inference serving remains unverified.
- **No S1 match identified** · Lab 27.2: Autoscaling Implementation
- **No S1 match identified** · Lab 27.3: Advanced Serving Optimization

**Labs still to cover**

- Lab 27.1: Production Model Serving
- Lab 27.2: Autoscaling Implementation
- Lab 27.3: Advanced Serving Optimization

### Module 28 -- Observability and Monitoring

**Topics still to cover**

- **Implement comprehensive system monitoring**
- **Build observability pipelines**
- **Create alerting and incident response**
- **Track AI system performance metrics**
  - **Partly covered in S1 labs** -- The lab tracks training metrics. I still need measurement of production AI system performance. [TensorBoard Fundamentals](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/696d2fa10034fb95192a1f66/696d2fa10034fb95192a1f6a>)

**Planned lab matches**

- **No S1 match identified** · Lab 28.1: Monitoring Infrastructure
- **Partial match** · Lab 28.2: AI-Specific Observability — The TensorBoard labs provide training-experiment tracking. Production AI system observability remains unverified.
- **No S1 match identified** · Lab 28.3: Alerting and Incident Response

**Labs still to cover**

- Lab 28.1: Monitoring Infrastructure
- Lab 28.2: AI-Specific Observability
- Lab 28.3: Alerting and Incident Response

### Module 29 -- Safety, Security, and Guardrails

**Topics still to cover**

- **Implement AI safety and security measures**
- **Build output moderation and guardrails**
- **Create safety monitoring systems**
- **Ensure responsible AI deployment**

**Planned lab matches**

- **No S1 match identified** · Lab 29.1: Safety Guardrails
- **No S1 match identified** · Lab 29.2: Security Implementation
- **No S1 match identified** · Lab 29.3: Compliance and Governance

**Labs still to cover**

- Lab 29.1: Safety Guardrails
- Lab 29.2: Security Implementation
- Lab 29.3: Compliance and Governance

### Module 30 -- MLOps and Production Pipelines

**Topics still to cover**

- **Build CI/CD pipelines for AI systems**
- **Implement model versioning and management**
  - **Partly covered in S1 labs** -- The lab saves and loads models. I still need model versioning and lifecycle management. [Save and Load Models](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/694a4faa24994036527bd67b/694a51021a35130ee9b7cc05>)
- **Create feedback loops and continuous improvement**
- **Automate deployment and monitoring**

**Planned lab matches**

- **No S1 match identified** · Lab 30.1: CI/CD Pipeline
- **Partial match** · Lab 30.2: Model Management — Saving and loading PyTorch models offers artifact persistence practice. Versioning and lifecycle management remain unverified.
- **No S1 match identified** · Lab 30.3: Feedback and Optimization

**Labs still to cover**

- Lab 30.1: CI/CD Pipeline
- Lab 30.2: Model Management
- Lab 30.3: Feedback and Optimization

## Uncategorized and cross-cutting material

The items below are available or visible in the evidence but lack a one-to-one roadmap module or lab group assignment. The topic and lab counts above already account for any applicable overlap.

| Material | What was available or observed |
| --- | --- |
| Linear regression | 3 introductory S1 labs covering data and model building, a training loop, and saving and loading a model. |
| Classification | 3 introductory S1 labs covering binary classification, ReLU, and multiclass classification. |
| PyTorch CNNs | 3 introductory S1 labs covering fashionMNIST, baseline and non-linear models, training functions, and CNN comparison. |
| Custom datasets | 4 introductory S1 labs covering data exploration, `ImageFolder`, DataLoaders, custom datasets, and TinyVGG. |
| Transfer learning | 2 introductory S1 labs covering transfer-learning fundamentals and training and evaluating an adapted classifier. |
| Modular operations | 3 introductory S1 labs covering separate data and model scripts, a training engine, and a complete small-model pipeline. |
| Experiment tracking | 3 introductory S1 labs covering tensorBoard fundamentals, experiment comparison, and model architecture comparison. |
| Model deployment demo | 2 introductory S1 labs covering efficientNetB2 classifier setup and a Gradio application launch. |
| TensorCode CUDA demos | Native CUDA launches, 2D indexing, shared-memory diagrams, vector addition, timing, and boundary masking appear in the recordings. Learner-facing access to those standalone exercises remains unverified in the reviewed S1 catalog. |
| Extra Classes material | The two extra sidebar sections contain 10 videos, including course orientation, specialist PyTorch examples, and MiniTorch autodiff. Orientation also previews agents, computer vision, and language models. Preview mentions do not count as implementation coverage. |
| Episode 1 capstone | The S1 catalog lists one intermediate capstone marked “Blank”. Its objectives and assessment tasks remain unverified. [Episode 1 Capstone Exam](<https://poridhi.io/lab-group-modules/694a3a53d51b36f43c9aff3d/69eb92b723b200e2a4170f3d/69eb92b723b200e2a4170f41>) |
