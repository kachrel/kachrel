### 👋 Hello, I'm Xiyue Zhang (张曦月)

**Open to 2027 Summer Quantitative Research Internships (Mid/High-Frequency Equity · Multi-Factor ML) & AI4Science Collaborations!**

A researcher and developer working at the intersection of **AI for Science (AI4Polymer)**, **Graph Neural Networks**, **Quantitative Multi-Factor Modeling**, and **GPU Kernel Optimization**.  
I'm currently an M.S. student in Polymer Condensed Matter Physics at **Fudan University** ([Polyorder Lab](https://www.yxliu.group/), advised by Prof. Yi-Xin Liu), building physics-grounded machine learning models for block copolymer statistical field theory and execution-constrained alpha systems.

🌐 **Homepage:** [kachrel.github.io](https://kachrel.github.io/) · ⚡ **Interactive RPA Demo:** [kachrel.github.io/demos.html](https://kachrel.github.io/demos.html) · 📄 **Web CV:** [kachrel.github.io/cv.html](https://kachrel.github.io/cv.html)

---

### 🎓 Education

- **M.S. in Polymer Condensed Matter Physics**  
  *Fudan University*, Department of Macromolecular Science (2025 – 2028, Expected)  
  GPA: 3.55 / 4.00 · Graduate Excellence Scholarship  
  Advisor: Prof. Yi-Xin Liu ([Polyorder Lab](https://www.yxliu.group/))  
  Research: AI for Polymer Physics, Graph Neural Networks (GNNs), Physics-Informed Neural Networks (PINNs), RPA / SCFT

- **B.Eng. in Polymer Materials and Engineering**  
  *Fudan University* (2021 – 2025)  
  2nd & 3rd Prize Undergraduate Scholarships · CUMCM Shanghai Second Prize

---

### 🔬 Research Interests

- **AI for Polymer Physics**: Graph representation learning (GINE) for multi-block copolymer architectures and phase behavior
- **Physics-Informed ML & Field Theory**: Variational residual-constrained neural surrogates (PINN-DFT) for SCFT acceleration
- **Quantitative Finance & Multi-Factor ML**: Cross-sectional alpha modeling, GP+EI Bayesian HPO, lower-tail risk control, execution-constrained backtesting
- **High-Performance Computing**: Custom GPU kernel optimization (SUPA / WGMMA / TMA pipelining)

---

### 🛠️ Technical Skills

**Programming & Systems**  
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![C++](https://img.shields.io/badge/-C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Julia](https://img.shields.io/badge/-Julia-9558B2?style=flat&logo=julia&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Swift](https://img.shields.io/badge/-Swift-F05138?style=flat&logo=swift&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)

**Quantitative & ML**  
PyTorch Geometric (GINE/GAT), LightGBM, XGBoost, Transformer, GRU, Genetic Programming Alphas, Bayesian HPO (GP+EI), Qlib, DolphinDB

**Scientific Computing & Hardware**  
Polyorder.jl (RPA / SCFT), SUPA GPU Kernels (WGMMA/TMA double buffering, active-cycle profiling)

**Languages**  
Mandarin Chinese (Native), English (CET-6: 566)

---

### 📌 Featured Projects

| Project | Description | Tech Stack |
|---------|-------------|------------|
| **[Block Copolymer GNN (RPA Instability)](https://arxiv.org/abs/2610.20374)** · [Live Demo](https://kachrel.github.io/demos.html) | 100k-topology 5-layer GINE encoder achieving **0.42% ± 0.09%** 5-seed MAPE and **R² = 0.80** zero-shot 6–10 block OOD extrapolation | PyTorch, PyG, Analytical RPA |
| **PINN-DFT Surrogate for SCFT** | Variational residual-constrained neural free-energy surrogate cutting Polyorder.jl SCFT iterations from ~2,750 to ~1,650 | PyTorch, PINN, Julia |
| **Multi-Factor Alpha & Sector ETF Rotation** | 10:00 AM 1,913-feature A-share alpha pipeline (+225.70% net, Sharpe 1.158 w/ lower-tail Transformer) & 64-sector ETF GRU rotation (+30.52% ann., IR +2.08) | Python, LightGBM, Transformer, GRU |
| **[BIREN SUPA GPU Kernels](https://www.birentech.com/news/wt7ai73vylhdotina0w9np0f/)** | 29/3,000+ on-site SUPA hackathon finalist; independently accelerated Complex GEMM **17.50×**, MoE Dispatch **4.43×**, C2C FFT **1.83×** | SUPA, C++, PyTorch Extension |
| **[Campus Electricity Forecasting](https://github.com/kachrel/Electricity_Consumption_Forecast)** | Production PostgreSQL + weather + calendar daily load forecasting pipeline for Fudan OIT (**R² 0.856, MAPE 4.53%**) | Python, PostgreSQL, Ensemble ML |
| **[DanXi-swift](https://github.com/kachrel/DanXi-swift)** | Native SwiftUI reimplementation of Fudan University's open-source campus app | Swift, SwiftUI |

---

### 📄 Publications & Thesis

- **Zhang, X.**, Wu, Y., & Liu, Y.-X. (2026).  
  *Effective Graph Neural Representation of Chain Architectures of Block Copolymers Tested by Predicting RPA Instability Limits.*  
  *Journal of Chemical Information and Modeling* (Under Review) · [arXiv:2610.20374](https://arxiv.org/abs/2610.20374)  
  *(First Author)*

- **Zhang, X.** (2025).  
  *Physics-Informed Neural Network Prediction of Equilibrium Domain Spacing in Block Copolymers.*  
  B.Eng. Thesis, Department of Macromolecular Science, Fudan University.

---

### 💼 Experience

- **Gaowei Private Fund** – Quantitative Research Intern, Shanghai (2026.08 – 2026.11)  
  *10:00 AM first-window 1,913-feature alpha modeling, execution-constrained Top-50 backtesting, lower-tail Transformer & GP+EI Bayesian HPO*
- **Lianghan Technology** – Quantitative Research Intern, Shanghai (2026.05 – 2026.08)  
  *90-config sector ETF rotation (16-feature causal GRU, +30.52% ann.), extreme stress testing, 1,540-ETF survivor-free index deduplication*
- **Fudan University OIT** – Research Engineering Assistant, Shanghai (2026.03 – 2026.06)  
  *Campus digital-twin daily electricity forecasting production pipeline across 4 campuses*

---

### 🏆 Selected Honors

- **BIREN On-Site SUPA Hackathon** – Popularity Award (29/3,000+ Finalist), 2026.09 ([Official Report](https://www.birentech.com/news/wt7ai73vylhdotina0w9np0f/))
- **BIREN GPU Model & Operator Challenge** – Third Prize, 2026.07 ([Competition](https://ai4scompetition.intern-ai.org.cn/detail/operator))
- **Graduate Excellence Scholarship**, Fudan University, 2025
- **CUMCM** – Shanghai Second Prize, 2023.09

---

### 📊 GitHub Stats

![Xiyue's GitHub Stats](https://github-readme-stats.vercel.app/api?username=kachrel&show_icons=true&theme=default&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=kachrel&layout=compact&theme=default)

---

### 📫 Get In Touch

- 🌐 Homepage: [kachrel.github.io](https://kachrel.github.io/)
- ⚡ Interactive Demo: [kachrel.github.io/demos.html](https://kachrel.github.io/demos.html)
- 📄 Web CV: [kachrel.github.io/cv.html](https://kachrel.github.io/cv.html)
- 📧 Email: [25210440034@m.fudan.edu.cn](mailto:25210440034@m.fudan.edu.cn)
- 🏛️ Research Group: [Polyorder Lab (yxliu.group)](https://www.yxliu.group/)
- 💻 GitHub: [github.com/kachrel](https://github.com/kachrel)

---

⭐️ From [kachrel](https://github.com/kachrel)
