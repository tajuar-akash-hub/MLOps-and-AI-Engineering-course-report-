# Poridhi AI Engineering — Available Class Recordings

**22 recordings across 6 sections · 35 hours 47 minutes of listed runtime**

**Review scope.** This report comes from 77 sampled positions across all 22 playable recordings in the **Classes** tab. The notes describe what was visible in slides, whiteboards, lab guides, and code demonstrations. None of the players exposed a caption track during review. Spoken-only topics and material between the sampled points may be missing.

Orientation introduces future curriculum areas such as agents and multi-agent coordination. The Classes tab currently provides recordings for the six sections below. The separate Triton Programming, Transformer Architecture, Serving Infrastructure, and production MLOps entries were locked in the reviewed view. [Poridhi AI Engineering course](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/0)

| Classes section | Recordings | Topics observed |
| --- | ---: | --- |
| [Introduction to Deep Learning with PyTorch](#introduction-to-deep-learning-with-pytorch) | 8 | Orientation, PyTorch tensors, gradients, network architecture, training, regression, and transfer learning. |
| [Mathematical Foundations and Scalar Operations](#mathematical-foundations-and-scalar-operations) | 2 | MiniTorch scalar operators, functional composition, property-based testing, and parameter registration. |
| [Autodifferentiation](#autodifferentiation) | 2 | Central differences, computation history, the chain rule, and forward and backward scalar functions. |
| [Tensor Fundamentals and Storage](#tensor-fundamentals-and-storage) | 4 | Tensor storage and broadcasting, Numba parallelism, GPU offloading, and a MiniTorch CNN. |
| [CUDA Programming Fundamentals](#cuda-programming-fundamentals) | 4 | CUDA launches and indexing, warps, GPU memory hierarchy, and streams. |
| [Advanced CUDA Techniques](#advanced-cuda-techniques) | 2 | Shared-memory bank conflicts, vector-add timing, and masks for partial blocks. |

## Introduction to Deep Learning with PyTorch

### Orientation Class

**Runtime** 1:42:08 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/0)

- **8:19** — The instructor previews the curriculum, including ReAct agents, tool and API integration, planning, and multi-agent coordination. These topics appear in the course outline.
- **49:10** — A course-flow diagram shows live and recorded classes, learning materials, hands-on labs, module assignments, and end-of-episode coding exams.
- **1:24:55** — The whiteboard maps ML operations and research across image, video, audio, and text. Examples include CNNs, YOLO, diffusion models, transformers, BERT, and multimodal models.

### Class 1 — Understanding Arrays and Tensors

**Runtime** 2:07:34 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/1)

- **23:05** — A network sketch connects linear layers and ReLU to softmax class probabilities.
- **58:51** — The lesson presents `torch.Tensor` as the representation for input data, model parameters, and gradients. It connects tensors to GPU execution and autograd and shows scalar and vector examples.
- **1:39:39** — TensorCode demonstrates random normal tensors and `torch.arange` with default, integer, and floating-point steps. The guide also introduces `torch.linspace`.

### Class 2 — Understanding Automatic Differentiation

**Runtime** 1:46:23 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/2)

- **32:01** — A regression example ties prediction errors to the loss function and the choice of model parameters.
- **49:05** — A loss curve illustrates gradient descent, the negative-gradient update direction, and the learning rate.
- **1:14:35** — A computation graph shows how `loss.backward()` populates gradients for the weight and bias.
- **1:35:51** — The instructor points to follow-up NumPy material on data summaries, vectorized operations, and broadcasting.

### Class 3 — PyTorch Foundations (Building Your First Neural Network and Network Architecture)

**Runtime** 2:36:14 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/3)

- **28:51** — A fully connected layer diagram shows input, weights, biases, and two outputs. Each output is a weighted input plus a bias in the example.
- **1:12:04** — The whiteboard compares a simple network with one that has hidden layers and places activation functions, the forward pass, loss, and backpropagation in the workflow.
- **2:02:02** — TensorCode illustrates ReLU as `max(0, x)` with a graph and an array example.

### Class 4 — PyTorch Foundations (Forward Propagation and Training Pipeline)

**Runtime** 2:38:23 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/4)

- **28:40** — The TensorCode example runs a forward pass through a 4 → 3 → 2 network, computes loss, calls `loss.backward()`, and reads layer gradients via `.grad`.
- **1:13:04** — A tabular example distinguishes feature columns from target values while discussing model weights and biases.
- **2:03:43** — A Jacobian–vector product sketch shows the cost of repeating forward-mode differentiation across many parameters.

### Class 5 — Machine Learning Modeling with PyTorch Regression

**Runtime** 1:55:59 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/5)

- **20:59** — The straight-line regression workflow walks through preparing tensors, choosing a loss and optimizer, building a training loop, fitting, predicting, evaluating, and saving the model.
- **53:31** — The Training Loop lab shows Python virtual-environment setup and notebook kernel selection in VS Code.
- **1:30:36** — The recording also opens a binary classification notebook on circular data. It introduces ReLU to learn curved decision boundaries.

### Class 6 — Transfer Learning with PyTorch and Tracking

**Runtime** 2:13:01 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/6)

- **26:44** — A whiteboard introduces reusing visual features learned on a larger dataset, with classification and segmentation among the examples.
- **1:06:36** — The EfficientNet feature extractor is drawn as MBConv blocks and average pooling followed by a linear classifier. The original head has 1,000 ImageNet outputs.
- **1:33:15** — The notebook downloads and unpacks pizza, steak, and sushi images and organizes the train and test directories.
- **1:46:33** — The notebook prepares image transforms, loads EfficientNet-B0, freezes the base, replaces the classifier with a three-class head, checks output shapes, and counts trainable parameters.
- **1:59:51** — The evaluation notebook displays predictions and class probabilities on held-out food images. Experiment-tracking software remains unverified in the reviewed excerpts.

### Building an ML Framework from Scratch — Scaffolding

**Runtime** 56:12 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/0/7)

- **11:18** — The framework sketch connects variables, functions, a directed acyclic computation graph, and autodiff to `TensorData`, shape, strides, and storage.
- **28:08** — The architecture links tensor operations to a neural-network API, the training stack, and execution backends. Examples include module parameters, the forward pass, loss, SGD, Adam, and CPU, JIT, and GPU acceleration.
- **45:01** — The implementation plan sequences the chain rule and topological ordering, storage and indexing, broadcasting and reductions, tensor autograd, an MLP training API, and performance optimization.

## Mathematical Foundations and Scalar Operations

### Mathematical Foundations and Scalar Operations

**Runtime** 1:42:16 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/1/0)

- **20:33** — The MiniTorch Module 0 guide covers project setup, mathematical operators, property-based tests, functional programming, a module system, and visualization.
- **51:12** — The code implements scalar operators and derivative helpers for logarithm, reciprocal, and ReLU. Each backward helper receives an incoming gradient.
- **1:21:55** — The demo composes `map`, `zipWith`, and `reduce` into list negation, pairwise addition, sum, and product.

### Mathematical Foundations and Scalar Operations — Part 2

**Runtime** 1:10:29 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/1/1)

- **14:10** — The lab motivates understanding operators and gradient propagation through examples of slow inference, backward-pass memory use, incorrect gradients, and custom operators.
- **35:18** — A pytest and Hypothesis demonstration checks sigmoid bounds and symmetry, and comparison transitivity.
- **56:28** — A module example shows how `named_parameters()` exposes named weights and biases from multiple layers as `Parameter` objects.

## Autodifferentiation

### Class 1 — MiniTorch Module 1: Autodifferentiation

**Runtime** 1:14:59 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/2/0)

- **15:04** — The lab connects scalar operators and gradient helpers to an autodiff engine. Its displayed objectives include central differences, computation history, and the chain rule for composed functions.
- **37:32** — The project organizes the autodiff implementation and corresponding scalar and autodiff tests in separate files.
- **1:00:03** — A `Scalar` history diagram tracks the last operation, saved context values, and input scalars. The examples are multiplication, addition, and sigmoid.

### Class 2 — Autodifferentiation Part 2

**Runtime** 1:14:40 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/2/1)

- **15:00** — A whiteboard estimates the cost of central-difference gradients at two forward passes per parameter.
- **37:23** — An x → y → z graph shows forward evaluation and reverse gradient flow through the chain rule.
- **59:48** — The code introduces `ScalarFunction.forward`, `ScalarFunction.backward`, and `apply()`, which wraps raw inputs and records computation history.

## Tensor Fundamentals and Storage

### Class 1 — MiniTorch Tensors

**Runtime** 1:49:10 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/0)

- **21:57** — A network sketch connects batched activations to gradients and weight updates.
- **32:52** — A 2D whiteboard example shows how multidimensional indices identify cells in tensor storage.
- **1:27:27** — The `tensor_data.py` demo maps a multidimensional index to a flat storage position using strides and introduces the reverse conversion from a flat ordinal to an index.
- **1:38:22** — An element-wise multiplication diagram shows how broadcasting determines the output shape.

### Class 2 — MiniTorch GPUs and Parallel Programming

**Runtime** 1:21:45 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/1)

- **16:26** — An MNIST example separates Python loops, index computation, and data movement from arithmetic, and introduces the Global Interpreter Lock.
- **40:56** — The whiteboard traces Numba JIT and `prange` from Python through LLVM IR to optimized machine code on CPU cores.
- **1:05:29** — A GPU hardware diagram introduces streaming multiprocessors, CUDA cores, and Tensor Cores.

### Class 3 — MiniTorch GPUs and Parallel Programming Part 2

**Runtime** 1:49:15 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/2)

- **21:58** — The hardware diagram shows CPU-launched GPU kernels, device global memory, parallel threads, and copying results to CPU memory.
- **54:42** — The `fast_ops.py` demo introduces CPU-accelerated tensor map, zip, reduction, and matrix multiplication using Numba `njit` and `prange`, with indexing and broadcasting helpers.
- **1:27:30** — The whiteboard diagrams a grid of launched threads as part of the GPU execution hierarchy.

### Class 4 — Training a Deep Learning Network with MiniTorch

**Runtime** 1:21:51 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/3/3)

- **16:27** — The Deep Learning Networks lab introduces shared convolution filters, pooling, and softmax for handwritten-digit classification.
- **40:59** — The instructor traces padded 2D convolution across batches, channels, spatial positions, and filter offsets using input and weight strides.
- **1:05:34** — The MNIST assessment shows a complete CNN with two convolution and pooling stages, followed by a linear layer, dropout, and softmax.

## CUDA Programming Fundamentals

### Introductory Class — GPU Programming with CUDA and Triton

**Runtime** 2:40:41 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/0)

- **32:18** — A host–device diagram shows system RAM, GPU global memory, data transfers, and CPU-launched kernels.
- **1:20:27** — The GPU architecture lesson covers streaming multiprocessors, 32-thread warps, high-bandwidth memory, and parallelism for hiding latency.
- **2:08:43** — An SM diagram includes the instruction cache, register file, warp schedulers, CUDA cores, ALUs, and L1/shared memory.
- **2:24:47** — A TensorCode demo writes a first CUDA kernel with `__global__` and launches two blocks of four threads.

### Class 2 — CUDA Programming Fundamentals

**Runtime** 1:18:12 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/1)

- **15:43** — A 2D CUDA kernel uses `dim3`, `blockIdx`, `blockDim`, and `threadIdx` to map threads to x and y positions.
- **39:09** — A diagnostic kernel prints grid and block dimensions using CUDA built-ins and restricts logging to a single thread.
- **1:02:38** — The warp lesson introduces groups of 32 threads, how thread counts affect utilization, and warp divergence.

### Class 3 — Memory Hierarchy and Memory Optimization

**Runtime** 1:18:15 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/2)

- **15:44** — Thread blocks and scheduling are mapped to SM resources, including registers and L1/shared memory.
- **39:11** — An NVIDIA Ampere slide explains A100 Tensor Core arithmetic using TF32 with FP32 accumulation, alongside FP16 and BF16 examples.
- **1:02:41** — A 256-thread block illustrates per-thread register usage and per-block shared-memory usage.

### Class 4 — Memory Hierarchy and Memory Optimization Part 2

**Runtime** 1:20:59 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/8/3)

- **40:33** — A memory-hierarchy diagram compares L1/shared memory, L2 cache, and HBM global memory, including their relative latencies.
- **1:04:52** — The instructor diagrams shared memory inside the SM and shows its per-block scope.
- **1:12:58** — A CUDA streams timeline shows how host-to-device copies, kernel execution, and device-to-host copies can overlap.

## Advanced CUDA Techniques

### Advanced CUDA Techniques

**Runtime** 40:36 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/0)

- **8:10** — Stride-32 and stride-8 shared-memory examples show how competing accesses to the same bank serialize requests.
- **20:20** — The whiteboard shows pageable versus pinned host memory and a CUDA streams timeline for pipelining data transfer and execution.
- **32:31** — A TensorCode demo compares CPU and CUDA vector addition using a bounds-checked kernel and kernel execution timing.
- **36:35** — The guide distinguishes kernel-only timing from end-to-end GPU time, which also includes allocation and host–device copies. It shows why transfer overhead matters for small vectors.

### Advanced CUDA Techniques — Part 2

**Runtime** 47:51 · [Open the recording on Poridhi](https://poridhi.io/course-content/v2/68e73986d003e09048a93a71/9/1)

- **9:37** — The whiteboard uses sequential CPU vector addition as the baseline for assigning independent elements to GPU workers.
- **23:58** — The lab explains vector-add performance through parallelism and bandwidth and calls out costs beyond kernel execution time.
- **38:20** — With five input elements and a block size of four, the diagram shows how a mask protects the final partial block from out-of-bounds access.
- **43:07** — A second diagram shows an addition kernel writing a temporary result that a separate scaling kernel reads.
