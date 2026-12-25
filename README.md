# Haoze Wu

Computer Science undergraduate at **Wenzhou-Kean University** · Class of 2028

I study what models remember when they compress information. My work spans visual reasoning, quantum machine learning, and medical imaging. Across these projects, I use prediction tasks to test which details survive compression.

[LatentCog](https://github.com/zezewu/LatentCog) · [QM9 Quantum Autoencoder](https://github.com/zezewu/QM9-Quantum-Autoencoder) · [FundusVF-Predictor](https://github.com/zezewu/FundusVF-Predictor)

## Published research

### LatentCog · Visual reasoning in continuous latent space

**[Perception-Grounded Latent Reasoning for Visual Abstract Problems](https://doi.org/10.1109/ISPML71546.2026.11782546)**  
**Haoze Wu** and Yuzhen Ruan · Equal contribution · IEEE ISPML 2026, pp. 398–401

Can a vision-language model solve a matrix puzzle without spelling out every reasoning step? We trained Qwen3.5-9B to reason in hidden states and used a frozen linear probe to check whether it retained visual details such as object count and position.

| Method | I-RAVEN accuracy | Generated positions | Latency |
|:---|---:|---:|---:|
| Text chain-of-thought + RL | 69.5% | 58 | 472 ms |
| Latent RL without probe | 66.8% | 12 | 329 ms |
| **LatentCog** | **70.8%** | **12** | **338 ms** |

At the same 12 generated positions, probe supervision improved mean accuracy by **4.0 percentage points** across seven puzzle configurations. Compared with text reasoning, LatentCog reduced latency by **28.4%** on a single A100 at batch size one.

[Prototype](https://github.com/zezewu/LatentCog) · [Published results](https://github.com/zezewu/LatentCog/tree/main/results) · [Implementation notes](https://github.com/zezewu/LatentCog/blob/main/docs/implementation.md)

## Ongoing research

### [QM9 Quantum Autoencoder](https://github.com/zezewu/QM9-Quantum-Autoencoder) · Molecular representation learning

*Kean University · Advised by Prof. Kuan Huang · Manuscript in preparation*

Can a quantum autoencoder preserve the molecular information needed for prediction on real hardware? I compare reconstruction quality and compiled circuit costs, then evaluate the measured features against classical baselines. I also repeat measurements on IBM Quantum hardware to study how much predictions vary between runs.

The public preview includes a [two-qubit example](https://github.com/zezewu/QM9-Quantum-Autoencoder/blob/main/demo/compression.py) and a [worked derivation](https://github.com/zezewu/QM9-Quantum-Autoencoder/blob/main/docs/example.md). Both use synthetic states. This preview excludes the study code and results.

### [FundusVF-Predictor](https://github.com/zezewu/FundusVF-Predictor) · Medical imaging

Can a retinal photograph predict where a person has reduced visual sensitivity? I built a CNN–Mamba model that combines local retinal features with information from across the image to predict a visual field map. I automated PDF reports to compare prediction errors across experiments.

## Tools I use

**Modeling** · Python, PyTorch, Hugging Face Transformers, NumPy  
**Quantum computing** · Qiskit, IBM Quantum  
**Engineering** · Go, Java, SQL, FastAPI, Docker, Linux, Git
