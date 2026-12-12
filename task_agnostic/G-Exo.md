##GPT

| 关卡         | 要完成的事                                    | 通过标准                                             |
| ---------- | ---------------------------------------- | ------------------------------------------------ |
| 0. 核对目录与环境 | 确认代码入口、数据解压层级、Python 依赖                  | 能找到 `RL/data/dataset_manifest.py` 和 `Parsed/BT*` |
| 1. 建立数据清单  | 扫描 Phase 1/2 CSV，按受试者划分训练、验证             | 清单中训练和验证 trial 均大于 0，没有关键列缺失                     |
| 2. 复现 TCN  | 转换为 50 Hz NPZ；先评估仓库公开权重，再自行训练            | 流水线检查通过，得到验证集预测报告                                |
| 3. 建立人体基座  | 配置匹配版本的 MyoAssist 22 肌肉模型及人体策略，必要时做零助力适配 | 多个速度下人体能稳定行走，四路外骨骼力矩为零                           |
| 4. 接入外骨骼环境 | 校准仿真传感器与 TCN；采集零助力 baseline 和运动参考        | 环境可重置、可施加髋膝力矩，输入输出维度正确                           |
| 5. 训练 PPO  | 先短程冒烟，再正式训练四路外骨骼策略                       | 能保存、加载策略，力矩有限幅，行走不因助力失稳                          |
| 6. 配对评估    | 相同速度、种子和初始条件下比较零助力与策略助力                  | 报告跌倒率、速度、肌肉激活、人体关节力矩及外骨骼力矩                       |
主要缺少作者适配后的人体 checkpoint，以及外骨骼 PPO 的原始训练 checkpoint。你已有的 `D:\Myoassist` 还存在版本和目录结构不匹配的问题。

实际系统包含三部分：人体策略控制肌肉，TCN 预测运动，外骨骼 PPO 输出四关节助力


| 资源                                          | 本地检查结果                                       | 对复现的影响                          |
| ------------------------------------------- | -------------------------------------------- | ------------------------------- |
| TCN：`RL/evidence/tcn/seed_43/best_model.pt` | **存在，真实权重文件，哈希匹配**                           | 可以直接冻结复用                        |
| TCN：`RL/deploy/models/tcn.onnx`             | **存在**                                       | 可以验证部署推理                        |
| MyoAssist 原始人体策略：`model_119832576.zip`      | **在 `D:\Myoassist` 的 Git 历史中找到，哈希完全匹配**，尚未恢复 | 有可用的人体适配起点                      |
| G-Exo 特化人体策略：`adapted_human_final.zip`      | **缺失**                                       | 无法直接使用作者配套资产运行原实验               |
| G-Exo 外骨骼 PPO：`best_model.zip`              | **缺失**                                       | 无法直接加载原 PPO 评估或续训；可以重新训练外骨骼 PPO |
| 外骨骼策略：`bbbRL/deploy/models/actor.onnx`      | **存在，配置记录的来源哈希与最终 PPO 评估记录一致**               | 有推理导出，但不能替代 SB3 训练 checkpoint   |
|顺序|工作内容|项目入口与完成条件|
|---|---|---|
|1|对齐旧版 MyoAssist、资源路径和 Python 依赖|人体模型、参考步态、原始人体 checkpoint 能正常加载|
|2|验证并冻结现有 TCN|`check_tcn_pipeline`、`evaluate_tcn`；跳过 `pretrain_tcn`|
|3|获取或重新适配人体策略|`train_myoassist_human`；验证同一策略在裸人体、穿戴动态 URDF 两种条件下稳定行走，然后冻结|
|4|为该人体策略生成配套资产|`collect_myoassist_baseline`、`collect_myoassist_motion_reference`、`calibrate_myoassist_tcn`|
|5|训练外骨骼 PPO|`train_myoassist_gexo`；先短程验证，再正式训练，只更新外骨骼策略和 Critic|
|6|配对评估与部署导出|`evaluate_myoassist_gexo` → `RL/deploy/tools/export_model_package.py` → ONNX 回放验证|

其中有几个需要明确的细节：

- **第 2 步已有本机成功记录。** [TCN 验证报告 (line 2)](/D:/DATA01/task_agnostic/G-Exo-main/G-Exo-main/RL/outputs/repro/tcn_validation.json:2) 记录了现有权重在本机数据上的 CPU 验证：14,115 个样本，归一化 MSE 约 `0.0744462`。这是已有记录，不是本次重新运行的结果。
- **第 3 步可以重新适配人体，但不保证固定训练步数就能成功。** 当前可用入口支持 `--model-variant urdf_dynamic --joint-physics`；应先通过稳定性评估，再开展外骨骼 PPO。
- **第 4 步不是重训 TCN。** 它重新计算传感器映射、输出校正和特征统计，TCN 网络权重保持冻结。
- **更换人体策略后，不能直接沿用作者的标定和基线。** 程序会严格检查人体权重、物理模型、TCN 的哈希是否匹配，见 [训练协议校验 (line 192)](/D:/DATA01/task_agnostic/G-Exo-main/G-Exo-main/RL/runners/myoassist_training.py:192)。
![](./assets/G-Exo/file-20261212154454205.png)![](../file-20261212154849531.png)