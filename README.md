# 🚀 Adaptive Multi-Objective TinyML Compression Framework

<p align="center">
  <img src="https://img.shields.io/badge/Domain-TinyML-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Deep%20Learning-Edge%20AI-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Framework-TensorFlow-FF8C00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Optimization-PPO-059669?style=for-the-badge" />
</p>

<p align="center">
  <b>Intelligent Model Compression for Sustainable Edge Intelligence</b>
  <br>
  Knowledge Distillation • Magnitude Pruning • Quantization • Pareto Optimization • Reinforcement Learning
</p>

---

## 🧠 01. Project Overview

This research project proposes an adaptive multi-objective TinyML compression framework that combines deep learning and reinforcement-learning-based configuration selection to optimize neural networks for resource-constrained edge intelligence.

The framework investigates the trade-offs between classification performance, model size, and inference latency using a 10-class waste classification dataset.

<table>
<tr>
<th align="left" width="30%">Project Information</th>
<th align="left">Details</th>
</tr>
<tr><td>Project Title</td><td><b>Adaptive Multi-Objective TinyML Compression Framework</b></td></tr>
<tr><td>Domain</td><td> TinyML | Deep Learning | Edge AI</td></tr>
<tr><td>Application</td><td>10-Class Waste Classification</td></tr>
<tr><td>Teacher Architecture</td><td>ResNet50</td></tr>
<tr><td>Selected Student</td><td>MobileNetV3-Small</td></tr>
<tr><td>Knowledge Distillation</td><td>Teacher–Student Learning</td></tr>
<tr><td>Pruning Technique</td><td>Global Magnitude Pruning</td></tr>
<tr><td>Quantization</td><td>FP32 | FP16 | INT8</td></tr>
<tr><td>Optimization</td><td>Pareto Analysis + PPO-based Selection</td></tr>
<tr><td>Deployment Format</td><td>TensorFlow Lite</td></tr>
<tr><td>Evaluation Environment</td><td>Kaggle CPU</td></tr>
<tr><td>Final Configuration</td><td><b>20% Pruning + FP16</b></td></tr>
</table>

---


## 🏗️ 02. Proposed Framework Architecture

The proposed framework consists of five major stages: dataset preparation, knowledge distillation, model compression, multi-objective optimization, and final model evaluation.

```mermaid
flowchart TD

    A([Waste Classification Dataset])
    B[Dataset Preparation]
    C[Baseline Model Evaluation]

    D[ResNet50 Teacher Model]
    E[Knowledge Distillation]
    F[Student Model Comparison]
    G[MobileNetV3-Small Student]

    H[Global Magnitude Pruning]
    I[TFLite Quantization]
    J[FP32 - FP16 - INT8]

    K[Multi-Objective Evaluation]
    L[Pareto Front Analysis]
    M[PPO Configuration Selection]

    N([Selected Configuration: prune_20_FP16])
    O[Final Optimized TFLite Model]
    P([Final Test Evaluation])

    A --> B --> C --> D
    D --> E --> F --> G
    G --> H --> I --> J
    J --> K
    K --> L
    K --> M
    L --> N
    M --> N
    N --> O --> P

    classDef dataset fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef learning fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef compression fill:#FFEDD5,stroke:#EA580C,color:#9A3412
    classDef optimization fill:#D1FAE5,stroke:#059669,color:#065F46
    classDef final fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A,B,C dataset
    class D,E,F,G learning
    class H,I,J compression
    class K,L,M optimization
    class N,O,P final
```


---

## 📊 03. Selected Configuration & Final Results

The final configuration selected by the PPO-based selection component was `prune_20_FP16`.

<table>
<tr>
<th align="center">Evaluation Metric</th>
<th align="center">Final Result</th>
</tr>
<tr><td>Student Architecture</td><td align="center">MobileNetV3-Small</td></tr>
<tr><td>Pruning Rate</td><td align="center">20%</td></tr>
<tr><td>Quantization</td><td align="center">FP16</td></tr>
<tr><td>Selected Configuration</td><td align="center"><code>prune_20_FP16</code></td></tr>
<tr><td>Test Accuracy</td><td align="center"><b>87.28%</b></td></tr>
<tr><td>Macro-F1 Score</td><td align="center"><b>86.61%</b></td></tr>
<tr><td>Model Size</td><td align="center"><b>1.8239 MB</b></td></tr>
<tr><td>Mean Inference Latency</td><td align="center">1.5179 ms</td></tr>
<tr><td>95th Percentile Latency</td><td align="center">1.8440 ms</td></tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/Test%20Accuracy-87.28%25-16A34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Macro--F1-86.61%25-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Model%20Size-1.8239%20MB-7C3AED?style=for-the-badge" />
</p>

*Latency measurements were obtained in the Kaggle CPU environment and may vary with profiling conditions and hardware.*

---

## 📈 04. Research Visualizations

### 🔹 Final Confusion Matrix

The confusion matrix illustrates the classification performance of the final optimized model across the ten waste categories.

<p align="center">
  <img src="visualizations/13_final_confusion_matrix.png" width="85%" alt="Final Confusion Matrix"/>
</p>

### 🔹 Final Research Dashboard

The consolidated research dashboard presents the key experimental findings and performance metrics of the proposed framework.

<p align="center">
  <img src="visualizations/15_final_research_dashboard.png" width="100%" alt="Final Research Dashboard"/>
</p>

---

## 📁 05. Repository Structure

```text
Adaptive-TinyML-Compression-Framework/
│
├── models/
├── results/
├── rl_agent/
├── visualizations/
├── tinyml-project.ipynb
└── README.md
```

---

## ⚙️ 06. Technologies Used

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
  <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/>
</p>

---

## 💡 07. Research Contributions

1. Comparative evaluation of baseline deep-learning architectures.
2. Knowledge distillation from ResNet50 to lightweight student architectures.
3. Evaluation of multiple magnitude-pruning and quantization configurations.
4. Multi-objective analysis of accuracy, model size, and inference latency.
5. Pareto-based analysis of compression trade-offs.
6. PPO-based compression configuration selection.
7. Final TFLite model evaluation using classification, robustness, and resource profiling.

---

## ⚠️ 08. Experimental Limitations

- Latency measurements were obtained in the Kaggle CPU environment, not on physical edge hardware.
- Physical-device energy consumption was not measured.
- Unstructured pruning does not necessarily reduce dense TFLite model size or inference latency.
- INT8 quantization showed lower classification performance than FP16 in these experiments.

---

## 🏆 9. Final Outcome

The selected `prune_20_FP16` configuration achieved:

- **87.28% Test Accuracy**
- **86.61% Macro-F1**
- **1.8239 MB Model Size**

The results demonstrate the potential of combining compression techniques and intelligent configuration selection for lightweight TinyML-oriented applications.

---

<p align="center">
  <b>Developed By</b>
  <br>
  <strong>AAYUSHI NAYAK</strong>
</p>
