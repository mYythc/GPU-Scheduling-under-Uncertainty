# GPU Scheduling under Uncertainty

不确定需求下的 GPU 集群资源调度。面向 Applied Scientist / Optimization Scientist 的学习与实践项目，结合运筹优化、机器学习与 AI 基础设施。

## Tutorials

### 1. GPU 集群与工业调度问题 · 学习中

以下三篇已按入门教程的要求重写。

- [1.1 GPU、服务器与集群的工作机制](Tutorials/1.1-GPU-Cluster-Fundamentals.md)
- [1.2 深度学习与分布式训练](Tutorials/1.2-Distributed-Training.md)
- [1.3 资源管理、任务调度与工业挑战](Tutorials/1.3-Scheduling-and-Industrial-Challenges.md)

### 2. 数学建模与经典调度算法 · 初稿，待内容重审

- [2.1 GPU 调度的数学建模](Tutorials/2.1-Mathematical-Model.md)
- [2.2 经典调度算法](Tutorials/2.2-Classical-Scheduling.md)
- [2.3 在线调度与公平性](Tutorials/2.3-Online-Scheduling-and-Fairness.md)

### 3. 不确定性与机器学习方法 · 初稿，待内容重审

- [3.1 不确定性建模与随机优化](Tutorials/3.1-Uncertainty-and-Stochastic-Optimization.md)
- [3.2 鲁棒优化与风险感知调度](Tutorials/3.2-Robust-Optimization-and-Risk.md)
- [3.3 基于机器学习的运行时间预测](Tutorials/3.3-Runtime-Prediction.md)
- [3.4 预测辅助调度](Tutorials/3.4-Learning-Augmented-Scheduling.md)

### 4. 真实数据与代码实现 · 初稿，待内容重审

- [4.1 Alibaba GPU Cluster Trace 数据分析](Tutorials/4.1-Alibaba-Trace.md)
- [4.2 GPU 集群离散事件仿真](Tutorials/4.2-Discrete-Event-Simulator.md)
- [4.3 调度实验与性能评估](Tutorials/4.3-Experiments-and-Evaluation.md)

### 5. 经典论文阅读与复现 · 初稿，待内容重审

- [5.1 Tiresias](Tutorials/5.1-Tiresias.md)
- [5.2 Themis](Tutorials/5.2-Themis.md)
- [5.3 Gavel](Tutorials/5.3-Gavel.md)
- [5.4 Pollux](Tutorials/5.4-Pollux.md)
- [5.5 论文复现](Tutorials/5.5-Paper-Reproduction.md)

### 6. 独立项目与就业成果 · 待发布

算法设计、完整系统实现、实验验收、英文技术报告与简历。

## Learning Workflow

阅读 GitHub 教程 → 对话答疑 → 理解检查 → 更新原教程与学习进度。

教程面向具有运筹优化与机器学习基础、从零学习计算机系统的读者。先交代工业背景及概念的用途，再解释机制、数学定义、公式与例子。使用权威资料中的标准术语，核心概念提供中英文名称。行文采用自然的技术教程风格，以连贯段落展开。

**质量标准：易于入门、有足够的技术深度、值得长期回顾。**

每次发布检查 Markdown、数学公式、代码块及参考链接；实践代码在对应环境运行并记录结果。

## Core References

- [Microsoft AI-System](https://github.com/microsoft/AI-System)，第 7 章。
- [Alibaba GPU Cluster Trace 2020](https://github.com/alibaba/clusterdata/tree/master/cluster-trace-gpu-v2020)。
- [Themis: Fair and Efficient GPU Cluster Scheduling](https://www.usenix.org/conference/nsdi20/presentation/mahajan)。

## Final Deliverable

基于真实工业数据的 GPU 集群调度仿真系统，包含经典算法、优化模型、预测辅助调度、可复现实验和英文技术报告。
