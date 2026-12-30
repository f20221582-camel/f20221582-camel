### Hi, I'm Deepanshu

Final-year dual-degree student at BITS Pilani (Electronics & Instrumentation + M.Sc. Chemistry).
I build and test systems end to end, from ML models on edge hardware to data pipelines and chips, and I care most about proving the result is actually right.

**What I can help with**

- **AI and ML engineering:** reproducing, training and benchmarking PyTorch models; running them on edge hardware like NVIDIA Jetson
- **AI evaluation:** writing hard problems with verified solutions and judging model answers (ML, electronics, chemistry; English and Hindi)
- **Data and automation:** Python and SQL pipelines that clean, check and analyse data
- **Hardware:** RTL design and verification, circuit simulation, technical research write-ups

#### Open source

I fix bugs in scientific Python libraries. Each pull request has tests and says where I used AI.

| Project | What I fixed | Status |
|---|---|---|
| [lcapy](https://github.com/mph-/lcapy/pulls?q=is%3Apr+author%3Af20221582-camel) (circuit analysis) | Wrong inverse Laplace transforms for repeated poles, eigenvalue order, two-port formulas, T to pi conversion | 4 merged |
| [scikit-rf](https://github.com/scikit-rf/scikit-rf/pulls?q=is%3Apr+author%3Af20221582-camel) (RF engineering) | Numerical accuracy in calibration, clearer argument names, zooming in on a time range | 2 merged, 1 in review |
| [PyRTL](https://github.com/UCSBarchlab/PyRTL/pull/522) (hardware design) | Active-low reset in the generated Verilog | 1 in review |

#### Start here

| Project | Area | What it shows |
|---|---|---|
| [CR3DT: Camera-Radar 3D Detection](https://github.com/f20221582-camel/CR3DT-Project) | AI / perception | Team project: reproduced a camera-radar 3D detection model on the 300 GB nuScenes dataset (35.1% mAP, 45.6% NDS) and added two fusion modules in PyTorch. |
| [Decentralised Federated Learning](https://github.com/f20221582-camel/DFL-Project) | AI / edge | Peer-to-peer training on two NVIDIA Jetson Orin Nano boards; 4 CNNs benchmarked for accuracy, sync time and bandwidth (about 89% peak accuracy). |
| [Jane Street ASIC Puzzle 2026](https://github.com/f20221582-camel/Jane-Street-ASIC-Puzzle-2026) | Automation / verification | Pure-Python tool that turned a stripped chip layout (GDSII) back into a circuit, then proved the answer with SAT-based model checking. |
| [SignalHunt](https://github.com/AaditS04/signalhunt) | AI agents | Two-person hackathon project: a Python agent that finds freight customers and checks every fact against its source. I built the matching, buyer-trust and reply-check parts. |
| [Lead-to-Revenue SQL](https://github.com/f20221582-camel/OlistLeadToRevenue) | Data | Funnel analysis of 8,000 sales leads in DuckDB, data checks first. [Live dashboard](https://f20221582-camel.github.io/OlistLeadToRevenue/dashboard.html) |
| [Multicycle RISC-V CPU](https://github.com/f20221582-camel/RISCV-Multicycle-CPU) | Hardware | Microcoded RV32I CPU in Verilog, checked with testbenches and waveforms. |
| [GFET Nanobiosensor (TCAD)](https://github.com/f20221582-camel/GFET-Nanobiosensors) | Device simulation | 3D Sentaurus device model, and why it did not show ambipolar conduction. |

**Tools:** Python (PyTorch, Pandas, NumPy, python-sat), SQL (DuckDB), C/C++, Bash, Git, Linux · **AI tooling:** Claude Code, Cursor, NVIDIA Jetson · **Hardware:** Verilog, Icarus Verilog, LTspice, Cadence Virtuoso, Sentaurus TCAD

**Contact:** [LinkedIn](https://www.linkedin.com/in/deepanshu-jain-675751192/)
