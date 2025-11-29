# README

## High-Performance Computing Coursework

This repository contains advanced coursework from a graduate-level HPC systems course (CS491/591) focusing on performance optimization, parallel computing paradigms, and distributed systems architecture.

### Overview

The collection comprises three technical documents demonstrating mastery of:

**1. CPU Vector Operations & SIMD Architectures** (`CS491_HW2_Vector_Operations.pdf`)
- Empirical analysis of SIMD instruction set evolution (SSE through AVX-512)
- Comparative benchmarking across heterogeneous cluster architectures (Team, Hopper, Xena)
- Performance characterization revealing 6-18× speedups from vectorization, with modern architectures (Hopper/Xena) achieving superior cache efficiency
- Practical implementation of Intel intrinsics for floating-point arithmetic, demonstrating the criticality of loop increment alignment to data width

**2. Systems Infrastructure & Linux Internals** (`CS591_HW3_Systems_Fasulo.pdf`)
- Comprehensive examination of system-level abstractions: device management (iDRAC, LVM), network protocol stacks (ARP/IP), and filesystem metadata structures (inodes, GPT)
- Kernel-level analysis including systemd service orchestration, process lifecycle management (fork/exec), and compiler optimization strategies
- Strong-scaling verification of firewalld hypothesis through controlled cross-machine network experiments
- Extra credit kernel development: VGA framebuffer manipulation in protected mode using QEMU

**3. HPL Benchmarking & Scaling Laws** (`HPL_Benchmarking_Optimization_Report.pdf`)
- Rigorous performance tuning methodology for High-Performance Linpack across CPU (Team Cluster, Hopper) and GPU (Easley H100 NVL) platforms
- Achieved 73.1 TFLOPS on dual-GPU configuration (61% of theoretical peak) with near-perfect weak scaling efficiency (100.14%)
- Nsight Systems profiling revealing compute-dominated execution (86.2%) and identifying kernel jitter (CV > 460%) as primary throughput oscillation driver
- Empirical validation of Amdahl's Law through strong-scaling saturation analysis and Gustafson's Law via weak-scaling linear regression

### Key Technical Contributions

**Architectural Performance Modeling**: Demonstrated that AVX2's 256-bit integer capability creates distinct performance inflection points versus AVX's asymmetric floating-point/integer widths, with cache effects dominating at -O3 optimization levels.

**Distributed Systems Debugging**: Confirmed firewalld as blocking mechanism for inter-cluster communication via systematic ncat echo server testing, exemplifying hypothesis-driven systems troubleshooting.

**GPU Performance Analysis**: Isolated algorithmic communication patterns (trailing updates vs. panel broadcasts) as root cause of GFLOPS oscillations through temporal kernel decomposition, despite NCCL overhead representing only 5% of total runtime.

### Methodological Rigor

All experiments employ:
- Controlled variable isolation (fixed N for strong scaling, √p-proportional N for weak scaling)
- Statistical validation (linear regression for Gustafson fit: Speedup = 0.88 + 0.12p)
- Reproducible configurations (Slurm job scripts, HPL.dat parameter sweeps)
- Multi-system validation to separate algorithmic from architectural effects

---

*This work represents applied research in computational performance engineering, combining theoretical models (Amdahl/Gustafson scaling laws) with empirical system characterization to optimize real-world HPC workloads.*
