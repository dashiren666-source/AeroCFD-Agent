# MiMo Token Plan Application Text

## Project Name

AeroCFD-Agent: 面向 Star-CCM+ 的汽车气动与翼型仿真智能体

## Description for Application Form

我正在建设 AeroCFD-Agent：一个面向汽车气动、翼型绕流和 Star-CCM+ 仿真的智能 Agent 项目。项目痛点是 CFD 学习和工程仿真流程非常长，涉及几何处理、网格划分、边界条件、湍流模型选择、残差判断、升阻力监控、Cp 曲线绘制、流线/压力云图后处理以及报告/PPT 撰写，学生和工程师很容易在重复设置和结果判断中出错。

项目核心逻辑是让 Agent 读取仿真任务书、Star-CCM+ 截图、网格参数、后处理图片和已有实验/文献数据，自动生成完整仿真方案、操作步骤、Java Macro 脚本、Field Function、后处理模板和报告结论。多 Agent 分工包括：Planner 负责任务拆解，CFD Expert 负责物理模型和边界条件，Mesh Strategy 负责网格参数建议，Macro Coder 负责 Star-CCM+ 自动化脚本，Verifier 负责残差、升阻力和 Cp 曲线自检，Report Writer 负责生成中文实验报告和 PPT 汇报内容。

首个落地场景是二维 NACA0012 翼型 0° 攻角绕流验证，比较 SST、S-A、k-ω、k-ε 等 RANS 模型，并自动生成速度云图、压力云图、流线图、Cp-x/c 曲线和升阻力系数分析。后续将扩展到 Ahmed body、汽车底盘气动优化、尾翼参数化设计和中国气研仿真大赛训练流程。项目计划开源 README、流程图、Prompt 模板、Star-CCM+ 宏脚本、案例截图和测试记录。由于每个完整案例都需要长上下文读取、多轮推理、代码生成、图像理解、结果自检和报告生成，单个案例会消耗大量 Credits；后续还会批量覆盖多翼型、多网格密度、多湍流模型、多工况组合，因此希望申请 Max 档 Token Plan，用于持续开发和真实场景验证。

## Proof Materials to Upload

1. GitHub repository link.
2. Star-CCM+ screenshots: mesh, velocity contour, pressure contour, Cp curve, residual plot.
3. Agent workflow diagram.
4. AI coding / prompt usage screenshots.
5. PPT or report screenshots generated from the CFD workflow.
