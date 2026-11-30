# INTERNATIONAL GUEST LECTURE: FEDERATED LEARNING

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24677076.svg)](https://doi.org/10.5281/zenodo.24677076)


> **📌 Please cite this work if you use it.** If you use, adapt or redistribute these slides or lab notebooks in teaching, research or publications, please cite:
>
> Hasan, M. K. (2026). *Fundamentals & Architectures of Federated Learning: International Guest Lecture (Slides)* (v1.2). Zenodo. https://doi.org/10.5281/zenodo.24677076
>
> Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): reuse is allowed with attribution. Use GitHub's **"Cite this repository"** button for BibTeX/APA.

## Fundamentals & Architectures of Federated Learning
*From FedAvg to privacy-preserving, decentralized and foundation-model FL: theory, architectures, applications and code*

**Ts. Dr. Mohammad Kamrul Hasan**
Associate Professor · Head, Network and Communication Technology Lab
Centre for Cyber Security, Faculty of Information Science and Technology (FTSM), Universiti Kebangsaan Malaysia (UKM)
mkhasan@ukm.edu.my · hasankamrul@ieee.org · 27 November 2026

---

## Slides and labs

**Download the slides and open the labs from the lecture page:**
### 👉 https://kamrul-ukm.github.io/International-Guest-Lecture-Federated-Learning/

A short feedback and acknowledgement form unlocks the 5 lab notebooks and their Google Colab links.

**🔐 Slides: by request only.** The lecture slides are not stored in this public repository. Request access through the form on the lecture page (or on the [Zenodo record](https://doi.org/10.5281/zenodo.24677076)); after the author approves, access is given by email or as a read-only collaborator on a private GitHub repository.

**Tip:** in Colab choose *Runtime → Change runtime type → GPU*. Labs 2–4 run 30 rounds per experiment; set `QUICK_MODE = True` for a 10-round first pass.

## Lab exercises
1. Run the Flower PyTorch quickstart with 10 clients.
2. Switch to a Dirichlet α = 0.1 partition.
3. Compare FedAvg and FedProx (μ = 0.1, 0.5) over 30 rounds and plot accuracy.
4. Add DP clipping and report the accuracy cost.

## Requirements
- Python 3.10+, PyTorch and torchvision (preinstalled in Colab)
- `flwr[simulation]==1.44.0`, `flwr-datasets[vision]==0.6.1` (installed by the first cell of each notebook)
- Dataset: CIFAR-10, downloaded automatically via Flower Datasets

The notebooks use Flower's current Message API (`ClientApp` / `ServerApp` / `strategy.start`).

## Lecture outline
- **Part A · Fundamentals:** motivation, optimization objective and loss, FedAvg, worked tutorials, non-IID data, evaluation, poisoning, big picture
- **Part B · Architectures:** client–server, hierarchical (autonomous vehicles), peer-to-peer (V2V platoons, industrial IoT), blockchain-enabled, split learning
- **Part C · Advanced topics:** heterogeneity, communication efficiency, privacy and security, personalization, research frontiers
- **Part D · Applications & practice:** autonomous vehicles, healthcare, industrial IoT, smart grid; frameworks, Flower code, deployment, labs

## Citation
**Please cite this work if you use it:**
> Hasan, M. K. (2026). *Fundamentals & Architectures of Federated Learning: International Guest Lecture (Slides)*. Zenodo. https://doi.org/10.5281/zenodo.24677076

**BibTeX**
```bibtex
@misc{hasan2026federated,
  author    = {Hasan, Mohammad Kamrul},
  title     = {Fundamentals \& Architectures of Federated Learning: International Guest Lecture (Slides)},
  year      = {2026},
  version   = {v1.2},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24677076},
  url       = {https://doi.org/10.5281/zenodo.24677076}
}
```
