# Artificial Neural Networks and Deep Learning (ANNDL)

This repository contains a collection of files encompassing experimental code and academic documentation developed for the *Artificial Neural Networks and Deep Learning*. This exam was completed under the academic supervision of Prof. Johan A.K. Suykens.

The repository is structured around three main components: an empirical evaluation of various foundational deep learning architectures, a fully custom implementation of a Generative Diffusion Model, and a comprehensive final report detailing the methodology and results.

---

## 1. Repository Contents

### I. Architectural Evaluation (Modified Notebooks)
The majority of the repository consists of Jupyter Notebooks dedicated to the study and performance benchmarking of standard deep learning architectures. 
* **Objective:** These files originated as basic structural templates. The academic work consisted of modifying these baselines to evaluate different network topologies, tune hyperparameters, implement custom optimization strategies, and analyze their generalization capabilities.

### II. Generative Modeling: Basic Diffusion Model (Custom Implementation)
* **Objective:** Unlike the architectural evaluation files, the notebook focusing on **Diffusion Models** was designed and developed entirely from scratch. It encompasses the mathematical pipeline required for generative modeling, including the formulation of the forward Markovian noising process and the reverse denoising architecture, structured without reliance on predefined templates.

### III. Final Academic Report
* **Objective:** A comprehensive document summarizing the empirical findings, comparative analyses, and theoretical discussions concerning both the evaluated network architectures and the custom diffusion model. 

---

## 2. Technologies and Execution

The codebase is written in Python and structured via Jupyter Notebooks (`.ipynb`) to facilitate step-by-step mathematical execution, modular testing, and data visualization.

### Execution
To reproduce the experimental results, it is recommended to run the notebooks within an isolated virtual environment or through a cloud-based runtime to leverage GPU acceleration.

```bash
# Clone the repository
git clone [https://github.com/YourUsername/anndl-projects.git](https://github.com/YourUsername/anndl-projects.git)

# Navigate to the repository
cd anndl-projects

# Launch Jupyter Notebook
jupyter notebook
