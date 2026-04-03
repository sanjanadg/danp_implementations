# DANP implementation

This code is based on **Algorithm 1: Decorrelated activity-based node perturbation (DANP)** from:

> Sander Dalm, Marcel van Gerven, Nasir Ahmad, *Node Perturbation Can Effectively Train Multi-Layer Neural Networks*, arXiv:2310.00965v7 (2023).  
> PDF: [https://arxiv.org/pdf/2310.00965v7](https://arxiv.org/pdf/2310.00965v7) · Abstract: [https://arxiv.org/abs/2310.00965v7](https://arxiv.org/abs/2310.00965v7) · DOI: [10.48550/arXiv.2310.00965](https://doi.org/10.48550/arXiv.2310.00965)

In that paper, the original formulation alternates a **clean forward pass** and a **noisy forward pass** (Gaussian perturbations on pre-activations), forms a scalar **loss change** \(\Delta\mathcal{L}\) between the two, and uses that signal for a **node-perturbation-style weight update**. It also maintains a **decorrelation matrix** \(R_l\) per layer, applied to activations before the linear map, and updates \(R_l\) to reduce correlated activity (off-diagonal structure in the covariance of decorrelated features).
