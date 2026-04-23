# Awesome PDE Foundation Models [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of papers, repositories, benchmarks, and related resources on **PDE foundation models**, **neural operators**, **multi-operator learning**, **in-context operator learning**, and **scientific machine learning**.

This list focuses on research directions including:

- Foundation models for PDEs
- Neural / Fourier / physics-informed operators
- Multi-operator learning
- In-context learning for operators
- Pretraining and transfer learning for scientific machine learning
- Benchmarks and datasets for PDE learning

---

## Table of Contents

- [Awesome Paper List](#awesome-paper-list)
- [Contributing](#contributing)
- [Foundation Models for PDEs](#foundation-models-for-pdes)
- [Neural Operators](#neural-operators)
- [Multi-Operator Learning](#multi-operator-learning)
- [In-Context Operator Learning](#in-context-operator-learning)
- [Physics-Informed Learning](#physics-informed-learning)
- [Benchmarks and Datasets](#benchmarks-and-datasets)
- [Related Resources](#related-resources)
- [Thanks](#thanks)

---

## Awesome Paper List

### Foundation Models for PDEs

- **Poseidon: Efficient Foundation Models for PDEs**  
  Efficient foundation-model style architecture for PDE solution operators, based on multiscale operator transformers and time-conditioned mechanisms. :contentReference[oaicite:0]{index=0}

- **Unisolver: PDE-Conditional Transformers Are Universal PDE Solvers**  
  A Transformer-based universal PDE solver that conditions on PDE components such as symbolic equations, coefficients, and boundary/initial conditions.  
  - Paper: `https://arxiv.org/abs/2405.17527`
  - Code: [thuml/Unisolver](https://github.com/thuml/Unisolver)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/thuml/Unisolver?style=social)  
  :contentReference[oaicite:1]{index=1}

- **UPS: Towards Building Foundation Models for PDE Solving via Cross-Modal Adaptation**  
  A unified PDE solver that aligns pretrained LLM representations with PDE data and reports strong performance with less data and compute.  
  - Paper: `https://arxiv.org/abs/2403.07187`
  - Code: [sjunhongshen/UnifiedPDESolvers](https://github.com/sjunhongshen/UnifiedPDESolvers)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/sjunhongshen/UnifiedPDESolvers?style=social)  
  :contentReference[oaicite:2]{index=2}

---

### Neural Operators

- **Fourier Neural Operator for Parametric PDEs**  
  The classic FNO paper introducing Fourier layers for operator learning on PDE families.  
  - Project: [Neural Operator project page](https://zongyi-li.github.io/neural-operator/)
  - Library: [neuraloperator/neuraloperator](https://github.com/neuraloperator/neuraloperator)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/neuraloperator/neuraloperator?style=social)  
  :contentReference[oaicite:3]{index=3}

- **Geo-FNO**  
  Geometry-aware extension of FNO for irregular domains and geometry-aware PDE learning.  
  - Code: [neuraloperator/Geo-FNO](https://github.com/neuraloperator/Geo-FNO)  
  :contentReference[oaicite:4]{index=4}

- **Codomain Attention Neural Operators (CoDA-NO)**  
  Attention-based operator architecture for adaptation across single- and multi-physics PDE settings.  
  - Paper/Code: [neuraloperator/CoDA-NO](https://github.com/neuraloperator/CoDA-NO)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/neuraloperator/CoDA-NO?style=social)  
  :contentReference[oaicite:5]{index=5}

- **Physics-Informed Neural Operator (PINO)**  
  Combines operator learning and physics-informed optimization to improve convergence and accuracy.  
  - Code: [neuraloperator/physics_informed](https://github.com/neuraloperator/physics_informed)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/neuraloperator/physics_informed?style=social)  
  :contentReference[oaicite:6]{index=6}

---

### Multi-Operator Learning

- **PROSE: Predicting Multiple Operators and Symbolic Expressions using Multimodal Transformers**  
  One of the central repositories for multiple operator learning and PDE foundation-model style experiments.  
  - Code: [felix-lyx/prose](https://github.com/felix-lyx/prose)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/felix-lyx/prose?style=social)  
  :contentReference[oaicite:7]{index=7}

- **Towards a Foundation Model for Partial Differential Equations: Multi-Operator Learning and Extrapolation**  
  Included in the PROSE repository; focuses on learning across multiple operators and extrapolation settings.  
  - Code: [felix-lyx/prose](https://github.com/felix-lyx/prose)  
  :contentReference[oaicite:8]{index=8}

---

### In-Context Operator Learning

- **ICON: In-Context Operator Networks**  
  In-context operator learning framework where operator behavior is inferred from context examples.  
  - Code: [LiuYangMage/in-context-operator-networks](https://github.com/liuyangmage/in-context-operator-networks)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/liuyangmage/in-context-operator-networks?style=social)  
  :contentReference[oaicite:9]{index=9}

- **Data-Efficient Operator Learning via Unsupervised Pretraining and In-Context Learning**  
  Connects operator learning with unsupervised pretraining and in-context adaptation.  
  - Paper: `https://arxiv.org/abs/2402.15734`

- **Continuum Transformers Perform In-Context Learning by Operator Gradient Descent**  
  Explores in-context learning in operator spaces with continuum-transformer style models.  
  - Code: [yashpatel5400/opicl](https://github.com/yashpatel5400/opicl)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/yashpatel5400/opicl?style=social)  
  :contentReference[oaicite:10]{index=10}

---

### Physics-Informed Learning

- **Physics-informed neural networks (PINNs)**  
  Foundational PINN paper for solving forward and inverse PDE problems.

- **GPT-PINN: Generative Pre-trained Physics-Informed Neural Networks**  
  Connects PINNs with pretraining and meta-learning for parametric PDEs.

- **Physics-informed DeepONets**  
  Extends operator learning with physics-informed constraints.

- **Physics-informed Neural Operator (PINO)**  
  Bridges data-driven neural operators and physics-informed training. :contentReference[oaicite:11]{index=11}

---

### Benchmarks and Datasets

- **PDEBench**  
  A major benchmark suite for scientific machine learning with diverse PDE tasks, datasets, baselines, and evaluation tools.  
  - Code: [pdebench/PDEBench](https://github.com/pdebench/PDEBench)
  - GitHub: ![GitHub Repo stars](https://img.shields.io/github/stars/pdebench/PDEBench?style=social)  
  - Approx. stars shown by GitHub search: about **1.1k** as of recent indexed results. :contentReference[oaicite:12]{index=12}

---

## Foundation Models for PDEs

This section collects work aiming to build **general-purpose PDE solvers** or **pretrained models** that can transfer across:

- equation families
- coefficients
- resolutions
- geometries
- downstream scientific tasks

Representative themes include:

- PDE-conditioned transformers
- cross-modal adaptation
- pretraining on diverse PDE datasets
- transfer learning and fine-tuning for scientific ML  
  :contentReference[oaicite:13]{index=13}

---

## Neural Operators

Neural operators learn mappings between function spaces, typically:

\[
u \mapsto G(u)
\]

instead of finite-dimensional vector-to-vector regression.

Typical methods:

- Fourier Neural Operator (FNO)
- Geo-FNO
- DeepONet
- PINO
- attention-based neural operators  
  :contentReference[oaicite:14]{index=14}

---

## Multi-Operator Learning

Multi-operator learning aims to train a single model to approximate a family of operators rather than one fixed operator.

Typical directions:

- operator-conditioned architectures
- symbolic conditioning
- multimodal transformers
- extrapolation across PDE families  
  :contentReference[oaicite:15]{index=15}

---

## In-Context Operator Learning

In-context operator learning uses a context set of example input-output pairs to infer operator behavior at inference time.

Typical directions:

- context-conditioned transformers
- operator prompts / support sets
- unsupervised pretraining + in-context adaptation  
  :contentReference[oaicite:16]{index=16}

---

## Physics-Informed Learning

Physics-informed learning injects PDE structure into training using:

- PDE residual losses
- boundary / initial condition losses
- weak-form constraints
- hybrid operator + physics training

Typical methods:

- PINN
- Physics-informed DeepONet
- PINO

---

## Related Resources

- [neuraloperator/neuraloperator](https://github.com/neuraloperator/neuraloperator) — official neural operator library, including FNO-related tooling. :contentReference[oaicite:17]{index=17}
- [bitzhangcy/Neural-PDE-Solver](https://github.com/bitzhangcy/Neural-PDE-Solver) — literature/resource collection for neural PDE solvers. :contentReference[oaicite:18]{index=18}
- [pdebench/PDEBench](https://github.com/pdebench/PDEBench) — benchmark datasets and baselines. :contentReference[oaicite:19]{index=19}

---

## Contributing

Contributions are welcome.

You can contribute by:

- adding missing papers
- adding official repositories
- fixing broken links
- updating venue / year / code availability
- improving categorization

Please open a pull request or issue.

Suggested format:

```md
- **Paper Title**
  - Authors:
  - Venue/Year:
  - Paper:
  - Code:
  - Keywords:
  - Notes: