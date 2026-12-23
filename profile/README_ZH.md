# curryGPU

[English](README.md) | **中文**

全栈 GPU 架构、仿真器、编译器与芯片工程基础设施 — [currygpu.com](https://currygpu.com/) · [ripplesilicon.ai](https://ripplesilicon.ai/)

我们专注于端到端 GPU 软硬件全栈研发，涵盖 ISA 规范、RTL 设计、周期精确与多精度架构仿真、编译器/运行时工具链以及多机验证基础设施，并将部分独立的基础组件与工程文档开源如下。

## 开源项目

| 仓库 | 定位 | 协议 |
| :--- | :--- | :--- |
| **[memory](https://github.com/curryGPU/memory)** | 零依赖纯 Rust 多精度事件驱动 GPU / AI 加速器存储子系统（HBM2–4、GDDR6/7、DDR5、LPDDR5/X）与主机互联（PCIe 4–6、CXL 3.0、C2C）时序模拟器 | MIT |
| **[curryFlow](https://github.com/curryGPU/curryFlow)** | 纯 Docker 拓扑感知多机池调度器、分段 `ci/accept` 验收框架与单源文档工作流 | MIT |
| **[chip-backend-doc](https://github.com/curryGPU/chip-backend-doc)** | 芯片后端设计入门讲义（RTL → GDSII，30 章）与可复现 OpenROAD/ORFS 实验（[在线阅读](https://currygpu.github.io/chip-backend-doc/)） | CC BY-SA 4.0 / MIT |

## 链接

- 项目官网：[currygpu.com](https://currygpu.com/)
- 公司官网：[ripplesilicon.ai](https://ripplesilicon.ai/)
- 知乎专栏：[https://www.zhihu.com/column/c_2045062272595318728](https://www.zhihu.com/column/c_2045062272595318728)
