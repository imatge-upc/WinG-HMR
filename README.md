# WinG-HMR: Modeling Inter-Person Relationships via Windowed Graph Attention for Human Mesh Recovery from Monocular Videos

**Accepted to *Neurocomputing* (Elsevier), 2026**

[Jorge Pueyo](mailto:jorge.pueyo@upc.edu)<sup>1</sup>, [Albert Mosella-Montoro](mailto:albert.mosella@upc.edu), [Javier Ruiz-Hidalgo](mailto:j.ruiz@upc.edu)<sup>1</sup>

<sup>1</sup>Universitat Politècnica de Catalunya (UPC), Department of Signal Theory and Communications, Barcelona, Spain

[![Project Page](https://img.shields.io/badge/Project%20Page-WinG--HMR-2563eb?style=flat-square)](https://imatge-upc.github.io/WinG-HMR/)
[![Paper](https://img.shields.io/badge/Neurocomputing-ScienceDirect-f97316?style=flat-square)](https://www.sciencedirect.com/science/article/pii/S092523122603362X)

---

## Overview

**WinG-HMR** is a joint multi-person 3D human mesh recovery framework for monocular videos. By combining a **Windowed Graph Attention** pathway with a temporal transformer and an **Inter-Person Root Distance (IPRD)** loss, WinG-HMR explicitly models spatio-temporal inter-person interactions across overlapping temporal windows.

### Highlights
- **−30.3%** Inter-Person Root Distance Error (IPRDE) compared to independent single-person recovery.
- **−35.0%** Mean Mesh Interpenetration in crowded multi-person scenes.
- **State-of-the-art** single-person and multi-person accuracy across **BEDLAM**, **3DPW**, and **MuPoTS-3D**.

Interactive 3D visualizations, qualitative comparisons, and the overview video are available on the [project webpage](https://imatge-upc.github.io/WinG-HMR/).

---

## Code Release

> **Status: Coming soon.**
> The full training, evaluation, and inference code—along with pretrained model checkpoints—is currently being cleaned up and will be released in this repository shortly.

- [ ] Inference pipeline & demo scripts
- [ ] Pretrained weights
- [ ] Training & evaluation code (BEDLAM, 3DPW, MuPoTS-3D)

---

## Citation

If you find WinG-HMR useful in your research, please consider citing our paper:

```bibtex
@article{pueyo2026winghmr,
  title     = {WinG-HMR: Modeling Inter-Person Relationships via Windowed Graph Attention for Human Mesh Recovery from Monocular Videos},
  author    = {Pueyo, Jorge and Mosella-Montoro, Albert and Ruiz-Hidalgo, Javier},
  journal   = {Neurocomputing},
  year      = {2026},
  publisher = {Elsevier},
  url       = {https://www.sciencedirect.com/science/article/pii/S092523122603362X}
}
```

## Acknowledgments

This work was developed as part of PID2024-161868OB-I00 [C3DRUM] research project funded by MCIN/AEI 10.13039/501100011033 and FEDER, EU. This research is also supported by the AGAUR FI-SDUR predoctoral program (grant 2023-FISDU-00320) of the Secretariat for Universities and Research of the Ministry of Research and Universities of the Government of Catalonia and the European Social Fund Plus.
