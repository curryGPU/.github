# curryGPU

**English** | [中文](README_ZH.md)

Full-stack GPU architecture, simulators, compilers, and chip engineering infrastructure — [currygpu.com](https://currygpu.com/) · [ripplesilicon.ai](https://ripplesilicon.ai/)

We build an end-to-end GPU hardware and software stack spanning ISA specification, RTL design, cycle-accurate & multi-fidelity simulation, compiler/runtime toolchains, and multi-machine verification workflows. Selected foundational components and engineering documentation are open-sourced below.

## Open-Source Projects

| Repository | Focus | License |
| :--- | :--- | :--- |
| **[memory](https://github.com/curryGPU/memory)** | Zero-dependency pure-Rust multi-fidelity event-driven GPU & AI accelerator memory subsystem (HBM2–4, GDDR6/7, DDR5, LPDDR5/X) and host-interconnect (PCIe 4–6, CXL 3.0, C2C) timing simulator | MIT |
| **[curryFlow](https://github.com/curryGPU/curryFlow)** | Pure-Docker topology-aware multi-machine pool scheduler, staged `ci/accept` framework, and single-source docs workflow | MIT |
| **[chip-backend-doc](https://github.com/curryGPU/chip-backend-doc)** | Open-source digital IC backend design (RTL → GDSII) textbook (30 chapters) & reproducible OpenROAD/ORFS labs ([Online Reader](https://currygpu.github.io/chip-backend-doc/)) | CC BY-SA 4.0 / MIT |

## Links

- Project Website: [currygpu.com](https://currygpu.com/)
- Company Website: [ripplesilicon.ai](https://ripplesilicon.ai/)
- Zhihu Column (Chinese): [https://www.zhihu.com/column/c_2045062272595318728](https://www.zhihu.com/column/c_2045062272595318728)
