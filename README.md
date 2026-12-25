# Haoze Wu

Computer Science undergraduate at **Wenzhou-Kean University** · Class of 2028

I study what information models retain when they compress an input or shorten a reasoning process. My work spans visual reasoning, quantum machine learning, and medical imaging.

## Selected publication

**[Perception-Grounded Latent Reasoning for Visual Abstract Problems](https://doi.org/10.1109/ISPML71546.2026.11782546)**  
**Haoze Wu** and Yuzhen Ruan · Equal contribution · IEEE ISPML 2026, pp. 398–401

We developed **LatentCog** to help a vision-language model retain visual details as it reasons in hidden states. A frozen linear probe tracked attributes such as object count and position. Across seven I-RAVEN configurations, removing probe supervision reduced accuracy from **70.8% to 66.8%**.

| I-RAVEN method | Mean accuracy | Inference latency |
|---|---:|---:|
| Text chain-of-thought + RL | 69.5% | 472 ms |
| LatentCog | 70.8% | 338 ms |

## Research projects 

### Quantum autoencoders for molecular data

**Kean University** · Advisor: Prof. Kuan Huang · Manuscript in preparation

Can a smaller quantum circuit preserve the information needed to predict molecular properties? I compared five encoder designs on **20,000 QM9 molecules** and tested whether their latent features could predict energy gaps and dipole moments.

- **Circuit design.** Sparse30 retained all 30 rotation layers and halved the logical CX count across the encoder and decoder, from 420 to 210.
- **Hardware.** I ran 1,800 measurement circuits on IBM Kingston for 40 molecules at 512 shots per circuit and repeated measurements on 30 of those molecules. Sparse30 averaged **564 native two-qubit gates** per measurement circuit, compared with **1,035** for Full30.
- **Evaluation.** A fixed state that ignored the test molecule reached 0.835 mean reconstruction fidelity, close to Sparse30’s 0.834. On a separate 2,000-molecule holdout, exact Sparse30 features beat a constant predictor on both properties, but PCA with 12 components achieved lower errors.

### [Visual field prediction from fundus images](https://github.com/zezewu/FundusVF-Predictor)

I built a hybrid CNN–Mamba model to predict visual field maps from retinal photographs and automated the comparison of prediction errors across experiments.

## Tools

**Research** · Python, PyTorch, Hugging Face Transformers, Qiskit, NumPy  
**Engineering** · Go, Java, SQL, FastAPI, Docker, Linux, Git
