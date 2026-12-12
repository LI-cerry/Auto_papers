## **一、项目整体与 `RL/` 架构概览**

这是一个面向 **4 主动自由度下肢外骨骼（左/右髋、左/右膝）** 的任务无关强化学习控制项目：利用 **200 Hz IMU + 编码器** 下采样到 **50 Hz**，经 **因果 TCN** 预测未来 100 ms / 200 ms 运动增量，再输入 **PPO Actor** 输出 4 路归一化助力力矩。

RL/ 目录中同时保留了研发历程中的 **4 条技术路线**，主次关系如下（见 RL/README.md）：

|路线|对应目录/入口|状态|说明|
|---|---|---|---|
|**主线：MyoAssist 22 肌肉**|RL/env/myoassist/、train_myoassist_gexo.py|**当前主线**|冻结 22 肌肉二维人体 + 4 路髋膝执行器（支持动态 URDF 绑带），训练 160 维 PPO 外骨骼策略|
|**支线：Kinesis 86 肌肉**|RL/env/kinesis/、train_kinesis_exo.py|已降级/只读审计|冻结 86 肌肉 MoE 人体策略，仅作对比与 Sim2Sim 审计|
|**支线：MyoSuite + DepRL**|RL/env/myosuite/、assist_demo.py|早期阶段产物|基于 `myoLegWalk-v0`（80 肌肉）的早期 Demo（产出在 RL/output/demo_7_27/）|
|**历史原型**|RL/legacy/opensim/、RL/temporarysim/|已废弃|早期 OpenSim 与临时 MuJoCo PD 残差脚本（`temporarysim/env.py` 含 `Mjmodel` 拼写笔误）|

---

## **二、`RL/` 核心子目录逐层解析**

### **1. 共享契约与底层基础设施（与后端解耦）**

- **观测协议 actor_observation.py**：
    - 统一 32 维传感器帧 `gexo_sensor32_runtime_v1`：`[q4, dq4, gyro12(4×3), specific_force12(4×3)]`，关节固定顺序 `[left_hip, left_knee, right_hip, right_knee]`。
    - `runtime32_to_phase12_interleaved()` 处理运行时顺序与 Phase 1/2 数据集交错顺序 `phase12_tcn32_interleaved_v1` 的转换。
    - `ActorObservationBuilder` 拼接 `4 帧 × (32 传感器 + 4 上步动作) = 144 维历史` + `16 维 TCN 归一化 delta(q4, dq4 @ +5/+10 步)` = **160 维 Actor 输入**；重置后强制执行 **150 步零助力预滚动**（`gexo_zero_assist_preroll150_v1`）。
- **传感器与安全执行器**：
    - sensors.py：`SensorReader` 限幅/噪声/偏置注入。
    - torque.py：`TorqueActuator` 统一执行链路：`动作∈[-1,1] × action_scale → 变化率限幅(20 Nm/s) → 一阶低通 → 硬限矩(8 Nm)`。
- **后端无关生理指标与优化契约**：
    - contracts.py：纯 NumPy `MuscleSnapshot`。
    - physiology.py：`compute_physiology_metrics()` 计算肌肉激活平方、非抵消力矩负载（`gross_cost`）、拮抗共收缩指数与局部过载。
    - trajectory.py：约束时间拉伸 DTW 轨迹误差（`constrained_dtw_rmse`）。
- **通用 PPO 训练器 RL/train.py**：
    - 基于 Stable-Baselines3 `PPO` + `SubprocVecEnv` / `DummyVecEnv`，默认双层 MLP `[128, 64]`、`log_std_init=-2.0`，带完整 TensorBoard 指标回调 `TrainingMetricsCallback`。

### **2. TCN 时序预测管线（Phase 1/2 监督学习）**

- **数据清单与预处理**：dataset_manifest.py（划分 BT15–BT17 验证、BT18–BT24 Phase 3 冻结测试）、preprocess_tcn.py（200 Hz 4 帧块平均降至 50 Hz）、tcn_dataset.py（切分 `[50, 32]` 历史窗口与 `+5/+10` 步 `[2, 12]` 目标）。
- **网络与运行时**：
    - tcn.py：`MotionTCN`（5 层膨胀因果卷积 `dilation=(1,2,4,8,16)`、`hidden_dim=64`）。
    - tcn_runtime.py：`FrozenTCNRuntime` 在线缓存 50 帧、应用标定变换并输出 `delta16`。
    - **非 RL 备用阻抗控制器**：tcn_impedance.py（`TCNImpedanceController` 将 TCN 预测直接转低增益 PD 力矩）。

### **3. MyoAssist 主线环境与 Runner 管线**

- **环境组装 RL/env/myoassist/**：
    - model_builder.py + urdf_attachment.py：在 22 肌肉人体模型上注入 4 路外骨骼关节/刚体/柔性绑带（`cuff`）和虚拟 IMU，已生成静态 XML 保存在 RL/assets/myoassist/。
    - human_runtime.py + policy_transfer.py + human_adaptation.py：迁移旧 24 维 checkpoint 中的 22 路肌肉策略，在零外骨骼力矩下短程微调并冻结。
    - gexo_leg_env.py：`GexoMyoAssistEnv` 整合冻结人体、TCN、传感器/肌肉适配器、域随机化、速度课程和基线对比奖励（reward.py）。
    - 注意：`GexoMyoAssistEnv._validate_artifacts()` 和 myoassist_training.py 对 `human_checkpoint`、`physical_model`、`tcn_checkpoint`、`baseline`、`motion_reference` 做 **SHA-256 严格一致校验**。
- **标准训练/评估入口（RL/runners/）**：
    - TCN 侧：`pretrain_tcn.py` → `check_tcn_pipeline.py` → `evaluate_tcn.py` → `aggregate_tcn_runs.py`
    - MyoAssist 人体侧：`train_myoassist_human.py` → `validate_myoassist_urdf.py` → `collect_myoassist_baseline.py` → `collect_myoassist_motion_reference.py` → `calibrate_myoassist_tcn.py`
    - MyoAssist 外骨骼侧：train_myoassist_gexo.py → evaluate_myoassist_gexo.py → audit_myoassist_policy.py

### **4. 资产、证据与部署包（仓库里“已有”和“缺少”的文件）**

- **仓库已附带的关键权重与资产**：
    - 预训练 TCN 权重：RL/evidence/tcn/seed_43/best_model.pt（已实测 SHA-256 `fc6f552a...` 与标定文件 myoassist_urdf_dynamic_stiff_cuff_v5.json 一致）。
    - 导出的 ONNX 部署模型包：RL/deploy/models/actor.onnx、tcn.onnx、model_config.json、reference_replay.json（以及备用 PD 包 RL/deploy_tcn_pd/）。
    - 评估证据：RL/evidence/ppo/final_urdf_phasefree_dr/randomized_holdout_best_10seed.json（10/10 成功，人体力矩省力均值 13.6%，但激活仅降 0.43%，未达 5% 目标）。
- **仓库未分发（被 `.gitignore` 排除或外置）的文件**：
    - `RL/outputs/` 下的特化人体 checkpoint `adapted_human_final.zip`（SHA-256 `4ffc0761...`）和 PPO 策略 `.zip`
    - Georgia Tech EPIC Lab 原始数据集（`GEXO_DATA_ROOT`）
    - 外部依赖目录 `../third_party/myoassist` 与 `../third_party/Kinesis`

---

## **三、`RL01` 环境实测体检结果**

在 `D:\Anaconda\envs\RL01` 中实测检查了依赖、单测与冒烟脚本，结果如下：

### **1. `RL01` 环境包与运行注意事项**

- **核心库已齐备**：`torch 2.15.0+cu132`（`cuda: True`）、`mujoco 4.0.1`、`MyoSuite 2.8.4`、`gymnasium 0.29.1`、`stable_baselines3 2.9.2`、`onnxruntime 1.20.1`、`MyoAssist 1.1.0`（editable 指向 `D:\Myoassist`）、`assist_sim 1.1.0`、`myo_sim 0.2.5`。
- **实测发现的两个 Windows 运行前置条件**：
    1. **必须激活 Conda 环境**：直接调用 `D:\Anaconda\envs\RL01\python.exe` 而不经 Conda 激活（缺少 `RL01\Library\bin` 等路径）会导致 `np.cov` / `@` 矩阵运算触发 `Windows fatal exception: code 0xc06d007f`。使用 `conda activate RL01` 或 `conda run -n RL01` 可解决。
    2. **需规避 OpenMP 重复加载**：同时引入 `torch` 与 `numpy/scipy`（如 `test_oracle_phase.py`）会触发 `OMP: Error #15: Initializing libomp.dll, but found libiomp5md.dll already initialized`。在 PowerShell 中设置 `$env:KMP_DUPLICATE_LIB_OK="TRUE"` 后通过。

### **2. 实测哪些已经能跑通，哪些报错阻塞**

- **已验证 100% 通过**：
    - ppo_smoke.py：`conda run -n RL01 python -m RL.runners.ppo_smoke` 在 CUDA 上顺利跑完 4096 步并保存模型。
    - RL/runners/tests/：**20 / 20 通过**。
    - RL/tests/（`conda run -n RL01` + `KMP_DUPLICATE_LIB_OK=TRUE`）：**64 / 64 通过**。
    - RL/env/myoassist/tests/：**29 / 35 通过**（所有纯逻辑、Reward、TCN 标定契约测试通过）。
- **实测报错阻塞（共 6 个测试 Error，集中在仿真加载层）**：
    1. **缺少 `third_party/myoassist` 且与本机 `D:\Myoassist` 架构代际不一致（核心阻塞）**：
        - human_runtime.py、model_builder.py、policy_transfer.py 硬编码读取 `d:\DATA01\task_agnostic\G-Exo-main\third_party\myoassist`（该目录不存在）。
        - 静态 XML（如 myoLeg22_2D_GEXO.xml）内部硬编码引用 `../../../../third_party/myoassist/models/mesh/*.stl` 和 `terrain_config.xml`，MuJoCo 加载时报 `Error opening file`。
        - 本机 `D:\Myoassist` 虽包含配置文件 `imitation_tutorial_22_separated_net_speed_control.json` 和 `short_reference_gait.npz`，但它是 **MyoAssist 1.1.0（已升级为 `assist_sim` + `myo_sim` 动态组合模型，`msk_key="myolegs22"`）**，已不再包含旧版的 `models/22muscle_2D/myoLeg22_2D_BASELINE.xml` 以及教程权重 `model_119832576.zip`。
    2. **缺少特化 22 肌肉人体 Checkpoint**：
        - 仓库内标定文件与基线文件绑定的 `adapted_human_final.zip`（`4ffc0761...`）未随仓库分发，需要重新适配训练或重采基线。
    3. **其余不可在当前 Windows/`RL01` 直接运行的支线**：
        - **Kinesis 路线**：缺少 `../third_party/Kinesis` 及 86 肌肉预训练权重。
        - **Gazebo Sim2Sim**（RL/env/gazebo/ros_backend.py）：硬编码 Linux `/opt/ros/noetic` 与 `os.killpg`，仅支持 Ubuntu + ROS Noetic + Gazebo 11。
        - **OpenSim legacy**：`RL01` 未安装 `opensim`。
        - **版本兼容留意**：原训练环境 before_deprl.txt 为 Linux + `mujoco==3.6.0` + `MyoSuite==2.12.2` + `gymnasium==1.2.3`，而 `RL01` 为 Windows + `mujoco==4.0.1` + `MyoSuite==2.8.4` + `gymnasium==0.29.1`。

---

## **四、如何在 `RL01` 上逐步跑通（可执行方案）**

### **阶段 1：立即可跑通的基线验证（不需新增任何外部文件）**

在 PowerShell 中激活环境并执行：

powershell

conda activate RL01

$env:KMP_DUPLICATE_LIB_OK = "TRUE"

# 1. 验证全部共享协议、TCN运行时、生理指标与控制器单测（64项）

python -m unittest discover -s RL/tests -v

# 2. 验证 Runner 契约测试（20项）

python -m unittest discover -s RL/runners/tests -v

# 3. 验证 SB3 PPO + CUDA 完整训练保存流程（Pendulum 冒烟）

python -m RL.runners.ppo_smoke

> 提示：如果只想直接跑部署模型验证，RL/deploy/models/ 下已有 `tcn.onnx` 和 `actor.onnx`，可用 `RL01` 中的 `onnxruntime` 直接对照 reference_replay.json 做推理对齐测试。

### **阶段 2：打通 MyoAssist 主线仿真与 PPO 训练（二选一解决资产缺失）**

#### **方案 A：补齐旧版 `third_party/myoassist`（最推荐，零改 G-Exo 业务代码）**

1. 在 `D:\DATA01\task_agnostic\G-Exo-main\third_party\myoassist` 放入原仓库适配的那一版 MyoAssist（需包含 `models/22muscle_2D/myoLeg22_2D_BASELINE.xml`、`models/mesh/`、`models/terrain_config.xml` 及 `docs/assets/tutorial_rl_models/train_session_20250804-235817_speed_control/trained_models/model_119832576.zip`）。
2. 若不想覆盖 `RL01` 中原有的 `D:\Myoassist`，运行前在终端临时设置 `PYTHONPATH` 优先指向旧版目录即可。
3. 验证 `python -m unittest discover -s RL/env/myoassist/tests -v` 全部 35 项通过。

#### **方案 B：适配复用本机现有的 `D:\Myoassist`（1.1.0 + `assist_sim`）**

如果无法获取旧版 MyoAssist，可按以下 3 点做最小适配：

1. **模型源与路径修复**：利用 `RL01` 已有的 `myoassist_utils.env_spec.EnvSpec(msk="myolegs22", device=...)`（或 `assist_sim`）导出裸人 XML 作为 model_builder.py 的底模，并修正 RL/assets/myoassist/*.xml 中失效的 mesh/terrain 相对路径。
2. **运行时配置路径修复**：将 human_runtime.py 的 `MYOASSIST_ROOT` 指向 `D:\Myoassist`，并在 `load_runtime_config()` 中置空 `config.env_params.msk_key = None`、`device_key = None`（因为新版 `EnvironmentHandler` 在设置这两个 key 时会走 `compose` 而非 `model_path`）。
3. **人体起点策略**：本机 `D:\Myoassist` 中没有 `model_119832576.zip`，需另外下载该预训练权重，或用 `D:\Myoassist\rl_train\run_train.py` 重新训练一个 22 肌肉人体模型作为 `adapted_human` 起点。

### **阶段 3：MyoAssist 完整训练到导出闭环执行顺序**

当阶段 2 就绪且 `RL/env/myoassist/tests` 全绿后，**不需要下载几十 GB 数据集重训 TCN**（直接复用仓库内的 RL/evidence/tcn/seed_43/best_model.pt 即可），按如下顺序跑通全链路：

1. **适配人体策略**（生成自己的 `adapted_human_final.zip`）：
    
    powershell
    
    python -m RL.runners.train_myoassist_human --timesteps 100000 --workers 4 --device cpu
    
2. **验证 URDF 装配与 4 关节脉冲力矩方向**：
    
    powershell
    
    python -m RL.runners.validate_myoassist_urdf --human-checkpoint RL/outputs/myoassist_human_adaptation/adapted_human_final.zip --require-pass
    
3. **重采裸人基线与穿戴 URDF 零助力运动参考**（因上一步改变了 `human_checkpoint_sha256`，必须重采以通过 `GexoMyoAssistEnv` 的 SHA-256 校验）：
    
    powershell
    
    python -m RL.runners.collect_myoassist_baseline --human-checkpoint RL/outputs/myoassist_human_adaptation/adapted_human_final.zip --output RL/outputs/artifacts/baseline.json --overwrite
    
    python -m RL.runners.collect_myoassist_motion_reference --human-checkpoint RL/outputs/myoassist_human_adaptation/adapted_human_final.zip --output RL/outputs/artifacts/motion_ref.json --overwrite
    
4. **重新标定冻结的 TCN**（不传 `--phase-root` 时会自动回退读取 `best_model.pt` 内冻结的统计量，不依赖原始数据集）：
    
    powershell
    
    python -m RL.runners.calibrate_myoassist_tcn --human-checkpoint RL/outputs/myoassist_human_adaptation/adapted_human_final.zip --physical-model RL/assets/myoassist/myoLeg22_2D_GEXO_URDF_DYNAMIC.xml --tcn-checkpoint RL/evidence/tcn/seed_43/best_model.pt --output RL/outputs/artifacts/tcn_calib.json --overwrite
    
5. **启动 4 关节外骨骼 PPO 训练**（建议先 `--timesteps 8192 --workers 2` 冒烟，再跑长程）：
    
    powershell
    
    python -m RL.runners.train_myoassist_gexo --human-checkpoint RL/outputs/myoassist_human_adaptation/adapted_human_final.zip --baseline RL/outputs/artifacts/baseline.json --motion-reference RL/outputs/artifacts/motion_ref.json --tcn-checkpoint RL/evidence/tcn/seed_43/best_model.pt --tcn-calibration RL/outputs/artifacts/tcn_calib.json --model-variant urdf_dynamic --timesteps 8192 --workers 2 --device cpu --output RL/outputs/myoassist_exo_smoke
    
6. **配对评估与导出 ONNX 部署包**：训练完成后分别调用 evaluate_myoassist_gexo.py 和 export_model_package.py。

> **阶段 4（仅当需要从零重训 TCN 时）**：从 Georgia Tech EPIC Lab 下载数据集后设置 `GEXO_DATA_ROOT`，再按 TCN_PIPELINE.md 依次执行 `dataset_manifest.py` → `preprocess_tcn.py` → `pretrain_tcn.py`。

---

如果你希望我继续往下推进，请告诉我你的选择：

1. 你电脑上是否有旧版 `third_party/myoassist`（或希望我把当前仓库直接适配到本机 `D:\Myoassist` 1.1.0，使 `RL/env/myoassist/tests` 和训练入口在 `RL01` 下直接跑通）？
2. 或者先让我帮你验证 `RL/deploy/models/` 下现成 `tcn.onnx` + `actor.onnx` 的 Python 推理对齐测试？