# AeroCFD-Agent Workflow

## 1. 输入层

Agent 接收以下输入：

- CFD 作业任务书。
- Star-CCM+ 截图。
- 网格参数截图。
- 后处理图片。
- 已有文献或实验参考数据。
- 用户目标，例如“跑通 SST 模型”“比较四种 RANS 模型”“生成 PPT 汇报”。

---

## 2. 任务规划层

Planner Agent 将任务拆解为：

1. 几何与计算域。
2. 网格策略。
3. 物理模型。
4. 边界条件。
5. 求解器与收敛监控。
6. 后处理。
7. 结果验证。
8. 报告与 PPT。

---

## 3. CFD 知识层

CFD Expert Agent 负责判断：

- 是否使用稳态 RANS。
- 湍流模型选择是否合理。
- 边界条件是否满足外流绕流问题。
- 参考速度、参考面积、参考长度是否一致。
- 空气密度和动力黏度是否符合标准大气条件。
- 残差、升力、阻力是否达到稳定。

---

## 4. 自动化代码层

Macro Coder Agent 生成：

- Java Macro 框架。
- Field Function 定义。
- Report 自动创建逻辑。
- Scene 和 Plot 创建逻辑。
- 批量模型切换模板。

---

## 5. 后处理层

系统输出：

- Velocity Contour。
- Pressure Contour。
- Streamline。
- Cp Contour。
- Residual Plot。
- Lift / Drag Coefficient Plot。
- Cp-x/c Plot。

---

## 6. 验证层

Verifier Agent 检查：

1. 残差是否下降并趋于稳定。
2. 阻力系数是否达到稳定平台。
3. 升力系数在 0° 对称翼型下是否接近 0。
4. Cp 曲线上下表面是否基本对称。
5. 前缘压力峰值和后缘恢复趋势是否合理。
6. 流线是否出现非物理振荡或边界影响。

---

## 7. 报告层

Report Writer Agent 生成：

- 实验目的。
- 仿真模型。
- 网格策略。
- 物理模型。
- 结果展示。
- 模型对比。
- 误差分析。
- 结论与改进方向。
