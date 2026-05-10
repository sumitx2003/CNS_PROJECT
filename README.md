# Robustifying ML-powered Network Classifiers with PANTS

---

# End-To-End Framework

PANTS is a practical white-box adversarial framework that combines Adversarial Machine Learning (AML) techniques with SMT (Satisfiability Modulo Theories) solvers to generate realistic adversarial network traffic inputs while preserving protocol semantics and realizability.

---

# Abstract

Multiple network management tasks, from resource allocation to intrusion detection, rely on some form of ML-based network traffic classification (MNC). Despite their potential, MNCs are vulnerable to adversarial inputs, which can lead to outages, poor decision-making, and security violations, among other issues.

The goal of this paper is to help network operators assess and enhance the robustness of their MNC against adversarial inputs. The most critical step for this is generating inputs that can fool the MNC while being realizable under various threat models. Compared to other ML models, finding adversarial inputs against MNCs is more challenging due to the existence of non-differentiable components e.g., traffic engineering and the need to constrain inputs to preserve semantics and ensure reliability. These factors prevent the direct use of well-established gradient-based methods developed in adversarial ML (AML).

To address these challenges, we introduce PANTS, a practical white-box framework that uniquely integrates AML techniques with Satisfiability Modulo Theories (SMT) solvers to generate adversarial inputs for MNCs. We also embed PANTS into an iterative adversarial training process that enhances the robustness of MNCs against adversarial inputs.

PANTS is 70% and 2x more likely in median to find adversarial inputs against target MNCs compared to state-of-the-art baselines, namely Amoeba and BAP. PANTS improves the robustness of the target MNCs by 52.7% (even against attackers outside of what is considered during robustification) without sacrificing their accuracy.

---

# Novel Mechanism

PANTS introduces a novel mechanism that integrates:

- Adversarial Machine Learning (AML)
- Feature Engineering
- SMT Solvers
- Constraint Validation
- Adversarial Robustification

Unlike traditional AML attacks, PANTS ensures that generated adversarial network flows remain:

- Realizable
- Protocol-valid
- Semantically meaningful
- Practically deployable

---

# Workflow of PANTS

## 1. Feature Extraction
Network traffic flows are transformed into feature vectors for classification.

## 2. Adversarial Perturbation
AML techniques generate perturbations to maximize model loss.

## 3. Important Feature Selection
Critical features are identified for efficient optimization.

## 4. SMT Solver Validation
SMT solvers ensure generated perturbations satisfy protocol and network constraints.

## 5. Robustification
Generated adversarial samples are used in iterative adversarial training to improve robustness.

---

# Artifact Introduction

This artifact includes all the necessary code and scripts for PANTS, along with supplementary resources such as datasets and well-trained models including both vanilla and robustified ones.

Additionally, it provides a comprehensive roadmap for effectively utilizing PANTS.

---

# Project Structure

```bash
cns2/
│── CODE/
│── README.md
│── ppt.pptx
```

---

# CODE Directory Structure

```bash
CODE/
│── asset/
│── figures/
│── figures-reference/
│── logs/
│── plot/
│── scripts/
│── src/
│── requirements-app-vpn.txt
│── requirements-vca.txt
│── setup.sh
```

---

# Artifact Setup

We provide a CloudLab instance with pre-configured environments.

For local setup, follow the steps below.

---

# System Requirements

As PANTS heavily relies on SMT solvers, please use systems with strong CPU performance.

Recommended testbeds:

- CloudLab d430
- CloudLab c220g5

---

# Step 1: Install Conda

Make sure Conda is correctly installed.

Reference:

https://docs.conda.io/

---

# Step 2: Download Assets

Download and extract the asset package:

```bash
tar -xvf asset.tar.gz
```

After extraction, move the asset directory into:

```bash
PANTS/asset
```

---

# Step 3: Create Environments

## APP-VPN Environment

```bash
cd CODE/

conda create -n py39-app-vpn python=3.9
conda activate py39-app-vpn

pip3 install -r requirements-app-vpn.txt
```

---

## VCA Environment

```bash
conda create -n py39-vca python=3.9
conda activate py39-vca

pip3 install -r requirements-vca.txt
```

---

# Environment Testing

Run:

```bash
cd scripts/
bash test-env.sh
```

---

# Expected Output

```bash
Summary: ASR: 1.0, speed: 2.0500868564283423

Summary: ASR: 1.0, speed: 0.5714318749236006
```

---

# Artifact Evaluation

To run the complete evaluation:

```bash
cd scripts/
bash test-all.sh
```

The script:

- Runs all experiments
- Generates results automatically
- Creates figures inside `figures/`

---

# Important Note

It is highly recommended to use:

- tmux
- nohup

because the evaluation process may take more than one day.

---

# Generated Figures

| Figure in Paper | Generated Figure |
|---|---|
| Fig. 5 | important_features_end-host.pdf, important_features_in-host.pdf |
| Fig. 6 | app_end_host_vanilla.pdf, app_in_path_vanilla.pdf, vpn_end_host_vanilla.pdf, vpn_in_path_vanilla.pdf, vca_end_host_vanilla.pdf, vca_in_path_vanilla.pdf |
| Fig. 7 | adv_train.pdf |
| Fig. 8 | robustfication_end-host.pdf |
| Fig. 9 | netshare_mlp.pdf, netshare_rf.pdf, netshare_tf.pdf, netshare_cnn.pdf |
| Fig. 10 | app_end_host_robustified.pdf, app_in_path_robustified.pdf, vpn_end_host_robustified.pdf, vpn_in_path_robustified.pdf, vca_end_host_robustified.pdf, vca_in_path_robustified.pdf |
| Fig. 11 | threat.pdf |
| Fig. 12 | Refer to logs/{app,vpn,vca}/..._vanilla/results.txt |
| Fig. 13 | transferability.pdf |

---

# Features

- White-box adversarial attack framework
- ML-powered network traffic classification
- SMT-based constraint validation
- Realizable adversarial packet generation
- Adversarial training and robustification
- Automatic result generation
- Automated figure plotting

---

# Technologies Used

- Python 3.9
- Conda
- Machine Learning
- Adversarial Machine Learning
- SMT Solver
- Network Traffic Classification

---

# Commands Used

## Activate APP-VPN Environment

```bash
conda activate py39-app-vpn
```

## Activate VCA Environment

```bash
conda activate py39-vca
```

## Run Environment Test

```bash
cd scripts
bash test-env.sh
```

## Run Complete Evaluation

```bash
bash test-all.sh
```

---

# Results

- 70% higher success rate compared to existing baselines
- 2x better adversarial input generation efficiency
- 52.7% improvement in classifier robustness
- Maintains original classification accuracy

---


## Project Structure

```markdown
![Project Structure](screenshots/project-structure.png)
```

---

## Running test-env.sh

```markdown
![Running test-env](screenshots/test-env-output.png)
```

---

# Screenshots

## Screenshot 1

![Screenshot 1](screenshots/1.png)

---

## Screenshot 2

![Screenshot 2](screenshots/2.png)

---

## Screenshot 3

![Screenshot 3](screenshots/3.png)

---

## Screenshot 4

![Screenshot 4](screenshots/4.png)

---

## Screenshot 5

![Screenshot 5](screenshots/5.png)

---

## Screenshot 6

![Screenshot 6](screenshots/6.png)

---

## Screenshot 7

![Screenshot 7](screenshots/7.png)

---

## Screenshot 8

![Screenshot 8](screenshots/8.png)

---

## Screenshot 9

![Screenshot 9](screenshots/9.png)

# References

- PANTS Research Paper
- USENIX Security '25
- Arxiv Publication
- SMT Solver Documentation
- Adversarial ML Research
