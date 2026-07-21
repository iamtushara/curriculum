# Phase 1 - AI & Deep Learning Foundations

## Phase Goal

This phase establishes the intellectual and engineering foundations required for the rest of the program. Students learn how modern AI systems work internally rather than merely consuming APIs or frameworks. The objective is to build strong computational thinking, mathematical intuition, and Python engineering discipline.

## Duration
60 Hours

## Why This Phase Comes First
Most AI courses immediately introduce frameworks and model APIs. That approach creates shallow understanding and weak engineering skills. This phase is intentionally designed to create deep intuition around:
- data flow,
- neural representations,
- embeddings,
- optimization,
- GPU computation,
- training mechanics,
- and scalable Python engineering.

Students who complete this phase will be capable of understanding the internals of transformers, RAG systems, and agents later in the curriculum.


## Required Math Topics

### Linear Algebra

- vectors
- matrices
- tensor intuition
- matrix multiplication
- dot products
- eigenvectors (basic intuition)

### Calculus

- derivatives
- chain rule
- gradients
- partial derivatives

### Probability & Statistics

- probability distributions
- conditional probability
- entropy intuition
- variance
- expectation

### Optimization

- convexity intuition
- learning rates
- exploding/vanishing gradients

---

# Modules

## Module 0 - Mathematical Foundations for AI

### Module Goal

Build deep mathematical intuition for modern AI systems. This module is designed to eliminate “black-box learning” by helping students understand the mathematical foundations behind:

- neural networks,
- embeddings,
- transformers,
- optimization,
- probability-driven language models,
- and deep learning systems.

Students will learn to reason mathematically about how AI systems learn, represent information, optimize behavior, and scale.

### Why This Module Comes First

Most students struggle with advanced AI topics because they attempt to learn:

- transformers,
- embeddings,
- fine-tuning,
- and optimization

without understanding the underlying mathematics.

This module establishes the conceptual foundation required for:

- representation learning,
- gradient-based optimization,
- attention mechanisms,
- vector retrieval,
- probabilistic reasoning,
- and deep learning engineering.

The goal is not academic theorem-heavy mathematics.

The goal is:

- engineering intuition,
- visual understanding,
- implementation ability,
- and practical reasoning.

Students should leave this module capable of understanding WHY AI systems work internally.

### Topics

#### 1. Linear Algebra for AI Systems

##### Core Concepts

- Scalars, vectors, matrices, and tensors
- Vector dimensions and shape intuition
- Matrix multiplication
- Dot products
- Orthogonality
- Vector projections
- Basis vectors
- Norms and distances
- Cosine similarity
- Matrix transformations
- Eigenvectors and eigenvalues (intuitive understanding)
- Singular Value Decomposition (high-level intuition)

##### AI Relevance

Students learn:

- how embeddings represent meaning,
- how similarity search works,
- how attention scores are computed,
- and why vector spaces are foundational to AI systems.

##### Hands-On Labs

- Visualize vectors and transformations
- Build cosine similarity systems
- Implement semantic similarity calculations
- Visualize embeddings in 2D and 3D
- Explore dimensionality reduction intuitively

---

#### 2. Calculus for Deep Learning

##### Core Concepts

- Functions and curves
- Derivatives
- Partial derivatives
- Gradients
- Chain rule
- Multivariable optimization
- Gradient descent intuition
- Learning rate behavior
- Loss surfaces
- Local minima and saddle points

##### AI Relevance

Students learn:

- how neural networks learn,
- how backpropagation works,
- why gradients matter,
- and how optimization drives model training.

##### Hands-On Labs

- Visualize gradients on graphs
- Implement numerical differentiation
- Build gradient descent from scratch
- Plot optimization trajectories
- Simulate exploding and vanishing gradients

---

#### 3. Probability & Statistics for AI

##### Core Concepts

- Probability fundamentals
- Conditional probability
- Bayes intuition
- Random variables
- Probability distributions
- Gaussian distribution
- Variance and standard deviation
- Sampling intuition
- Correlation vs causation
- Entropy intuition
- Information gain
- KL divergence (high-level intuition)

##### AI Relevance

Students learn:

- how language models predict tokens,
- why uncertainty matters,
- how sampling works,
- and how probabilistic reasoning powers modern AI systems.

##### Hands-On Labs

- Simulate probability distributions
- Build token sampling visualizations
- Explore entropy in language prediction
- Compare deterministic vs probabilistic outputs
- Implement softmax intuition experiments

#### 4. Optimization & Learning Dynamics

##### Core Concepts

- Convex vs non-convex optimization

- Loss functions
- Mean Squared Error
- Cross-Entropy Loss
- Optimization landscapes
- SGD
- Momentum
- Adam optimizer intuition
- Overfitting and underfitting
- Bias-variance tradeoff
- Regularization intuition

##### AI Relevance

Students learn:

- why training becomes unstable,
- how optimizers influence learning,
- and how models generalize to unseen data.

##### Hands-On Labs

- Compare optimizer behaviors
- Visualize learning-rate instability
- Train tiny models with different optimizers
- Simulate overfitting scenarios
- Explore regularization effects


#### 5. Information Theory for Modern AI

##### Core Concepts

- Information content
- Entropy
- Cross-entropy
- Compression intuition
- Token prediction intuition
- Perplexity
- Mutual information
- Signal vs noise intuition

##### AI Relevance

Students learn:
- why language modeling works,
- how transformers predict sequences,
- and why entropy minimization is central to AI systems.

##### Hands-On Labs

- Calculate entropy manually
- Compare language distributions
- Visualize perplexity changes
- Build toy token prediction systems

---


#### Mathematical Visualization Labs

This module heavily emphasizes visual intuition instead of symbolic memorization.

##### Visualization Exercises

- Vector-space visualization
- Loss-landscape plotting
- Gradient-flow animation
- Probability-distribution simulations
- Attention-score visualization
- Optimization trajectory plotting


Students should SEE:

- how gradients move,
- how embeddings cluster,
- how optimization converges,
- and how probability distributions behave.


---

### Mini Projects

#### 1. Embedding Geometry Explorer

Build an interactive visualization system for:

- embeddings,
- similarity search,
- and semantic clustering.

---

#### 2. Gradient Descent Simulator

Build a visual optimization simulator showing:

- learning rates,
- convergence,
- exploding gradients,
- and optimization failures.

---

#### 3. Probability-Based Text Generator

Build a toy probabilistic text generation engine using:

- token distributions,
- entropy,
- and sampling strategies.

---

## Module 1 - Python for AI Engineering

### Module Goal
Build production-grade Python engineering skills required for modern AI systems development.

### Topics
- Advanced Python
- Type Hints & Static Typing
- Object-Oriented Design
- Functional Programming Concepts
- Async Programming
- APIs & HTTP Systems
- Data Processing Pipelines
- Parallel Processing
- Concurrency
- File Systems & Streaming
- Logging & Debugging
- Performance Optimization
- Packaging & Environment Management

### Mini Projects
- PDF ingestion pipeline
- Async web scraper
- Multi-threaded file processor
- AI-ready ETL system
- Streaming inference prototype

### Module Project
Build a scalable enterprise-grade document ingestion and preprocessing framework.

### Why This Module Matters
AI engineers spend more time building pipelines and infrastructure than training models. This module ensures students become strong software engineers before progressing into AI systems.

### Learning Outcome
Students will:
- write scalable Python systems,
- manage async workflows,
- process large datasets,
- build reusable AI utilities,
- and create robust AI backend pipelines.

---

## Module 2 - Machine Learning Foundations

### Module Goal
Develop deep intuition around neural networks, embeddings, optimization, and representation learning.

### Topics
- Neural Networks
	- Backpropagation
	- Gradient Descent
	- Loss Functions
- Vector Spaces
	- Embeddings
	- Similarity Metrics
	- Representation Learning
- Attention Intuition
- Probability Basics
- Optimization Fundamentals

### Hands-On Labs
- Build embeddings from scratch
- Implement neural networks in NumPy
- Visualize vector spaces
- Build cosine similarity systems

### Mini Projects
- Semantic similarity engine
- Embedding visualizer
- Topic clustering system
- Semantic search prototype

### Module Project
Build a semantic document similarity engine from scratch.

### Why This Module Matters
Embeddings and vector spaces are the backbone of:
- RAG systems,
- search systems,
- recommendation engines,
- and agent memory systems.

Without these foundations, students struggle to understand modern AI architectures.

### Learning Outcome
Students will understand:
- how neural representations are formed,
- how similarity search works,
- and why embeddings power modern GenAI applications.

---

## Module 3 - Deep Learning & PyTorch Mastery

### Module Goal
Teach students how modern deep learning systems are trained, optimized, and deployed.

### Topics
- PyTorch Fundamentals
- Autograd
- GPU Acceleration
- Training Loops
- Datasets & DataLoaders
- Mixed Precision Training
- Distributed Training Basics
- Model Checkpointing
- Debugging Training Failures
- Performance Profiling

### Hands-On Labs
- Build CNNs
- Train text classifiers
- Train sequence models
- Implement transformer blocks

### Mini Projects
- Image classifier
- Text classifier
- Sequence prediction engine
- Mini transformer implementation

### Module Project
Train and evaluate a mini language model using PyTorch.

### Why This Module Matters
Students must understand:
- how models train,
- where bottlenecks occur,
- and how GPUs accelerate AI systems.

This creates the foundation for:
- fine-tuning,
- optimization,
- and large-scale model serving later.

### Learning Outcome
Students will:
- confidently use PyTorch,
- train deep learning systems,
- debug models,
- and understand training mechanics deeply.
