---
type: literature-note
citekey: "molinaroTaskagnosticExoskeletonControl2024"
title: "Task-agnostic exoskeleton control via biological joint moment estimation"
authors: "Dean D. Molinaro, Keaton L. Scherpereel, Ethan B. Schonhaut, Georgios Evangelopoulos, Max K. Shepherd, Aaron J. Young"
year: 2024
journal: "Nature"
doi: "10.1038/s41586-024-08157-7"
zotero: "zotero://select/library/items/TTGHIBZN"
status: unread
projects: []
last-updated: <% tp.file.creation_date() %>
created: "2026-12-13"
aliases: []
tags:
  - literature-note
  - flashcards/literature
  - "topic/biomedical-engineering"
  - "topic/mechanical-engineering"
  - "topic/physiology"

---

# Task-agnostic exoskeleton control via biological joint moment estimation

> [!abstract]- Abstract
> A task-agnostic controller assists the user on the basis of instantaneous estimates of lower-limb biological joint moments from a deep neural network so exoskeletons can aid users across a broad spectrum of human activities.

**Authors:** Dean D. Molinaro, Keaton L. Scherpereel, Ethan B. Schonhaut, Georgios Evangelopoulos, Max K. Shepherd, Aaron J. Young · **Year:** 2024 · **Journal:** Nature
**DOI:** [10.1038/s41586-024-08157-7](https://doi.org/10.1038/s41586-024-08157-7) · **Zotero:** [Open in Zotero](zotero://select/library/items/TTGHIBZN)

---

## Summary
> [!faq]- FAQ
> 3–5 sentences in your own words. Write this AFTER reading.


%% begin summary %%


%% end summary %%

---

## Key Contributions
> [!faq]- FAQ
> What does this paper add that did not exist before?

%% begin contributions %%


%% end contributions %%

---

## Methodology
> [!faq]- FAQ
> How was the work done? What assumptions are baked in?

%% begin methodology %%


%% end methodology %%

---

## Findings
> [!faq]- FAQ
> Main results. Be specific — numbers and comparisons matter.

%% begin findings %%


%% end findings %%

---

## Limitations & Critiques
> [!faq]- FAQ
> What did the authors not address? What would you push back on?

%% begin limitations %%


%% end limitations %%

---

## Connections
> [!faq]- FAQ
> Link to related literature notes, permanent notes, MOCs, or ideas.

%% begin connections %%


%% end connections %%

---

## Questions & Follow-Ups
> [!faq]- FAQ
> Things to chase down, or open questions this paper raised. Use the tagged paragraph for ideas and questions that should be captured later.

%% begin follow-ups %%


%% end follow-ups %%

---

## Flashcards

> [!tip]- How to add flashcards
> Add 1-3 flashcards for key findings, methodology, or limitations to review later.
> Format: `Q: question :: A: answer`
> These will appear in your weekly spaced repetition review.

Q: What is the main finding of Task-agnostic exoskeleton control via biological joint moment estimation? :: A: [The core result or contribution]

Q: What methodology did the authors use? :: A: [Key approach or technique]

Q: What is the main limitation of this work? :: A: [Gap or weakness you noticed]

%% begin questions %%
- #idea/emerging 
- #idea/questions

%% end questions %%

---

## Annotations
%% begin annotations %%


### Imported 2026-12-13




> [!quote]+ Critique — p. 
> cyclic and predictable to transitory and unstructured






> [!quote]+ Method — p. 
> nstantaneous estimates of lower-limb biological joint moments from a deep neural network






> [!quote]+ Critique — p. 
> the controllers—which in many cases were optimized through extensive experimentation—only work for a single task or small set of tasks, offering little adaptability beyond passive devices1

>
> **↳** 1、高层负责分类，中层负责计算所需要的辅组力矩；
2、离散化的控制框架与人体自然流畅的运动存在矛盾；
3、把分层控制架构涵盖所有非结构任务，工程上几乎无法实现；






> [!quote]+ Key-Claim — p. 
> requires a ‘high-level’ task classification






> [!quote]+ Critique — p. 
> which is often tuned on a user- and task-specific basis






> [!quote]+ Method — p. 
> designed as a function of time or phase






> [!quote]+ Key-Claim — p. 
> gravity-fighting non-cyclic tasks






> [!quote]+ Critique — p. 
> his highly constrained discretization contrasts with the fluidity of natural human movement






> [!quote]+ Method — p. 
> by basing assistance on a fundamental, continuous physiological state: the human’s biological joint moment






> [!quote]+ Key-Claim — p. 
> Biological moment can be calculated using optical motion capture and high-fidelity force plates to measure interactions with the ground30 but cannot be measured or solved for analytically through available wearable sensors, owing to sensor noise and incomplete information (particularly shear forces with the ground)

>
> **↳** 由于传感器噪音以及信息缺少，难以获得生物关节力矩；






> [!quote]+ Key-Claim — p. 2
> the potential for generalizability across the broad spectrum of human movement.

>
> **↳** 之前的实时生物关节力矩估计控制为有效发挥其泛化能力；






> [!quote]+ Method — p. 2
> By training the network on a diverse dataset of time-synced exoskeleton sensor data and ground-truth joint moments,






> [!quote]+ Key-Claim — p. 3
> Six inertial measurement units (IMUs), joint encoders on the hips and knees, and a pair of wireless force-sensitive insoles provided real-time human movement data for the joint moment estimator (Fig. 1b) with the IMUs being the most important for joint moment estimation






> [!quote]+ Method — p. 3
> we collected exoskeleton sensor data time-synced with motion capture and ground reaction forces






> [!quote]+ Method — p. 3
> Standard OpenSim inverse dynamics (detailed in the Supplementary Information) were used to calculate hip and knee moments

>
> **↳** 采用标准Open Sim逆动力学(详见补充资料)计算髋、膝关节力矩。






> [!quote]+ Key-Claim — p. 3
> To achieve both task generalizability and user-independence, our extensive dataset consisted of 15 healthy participants performing 28 different activities consisting of 66 total conditions (Extended Data Fig. 2). We categorized the 28 activities as cyclic (Supplementary Video 2), impedance-like (Supplementary Video 3) or unstructured (Supplementary Video 4) on the basis of normative joint biomechanics43 (Fig. 2b)






> [!quote]+ Method — p. 3
> with the 19 tasks chosen by a forward selection

>
> **↳** 前向选择算法筛选特征；






> [!quote]+ Critique — p. 3
> The most helpful data for model generalization (aside from the seed task of level-ground walking whose importance cannot be assessed) was a series of static standing poses, allowing the model to learn the static characteristics of the human body (for example, standing upright requires near zero moment), which is critical for generalization (Extended Data Fig. 3b). Other critical tasks, such as jump and cut, are extremely high-effort tasks that probably helped establish the bounds of the system dynamics and thus are also important for generalization.

>
> **↳** 1、静态站立对提升泛化能力非常重要；
2、跳跃、变向等高负荷关键动作，帮助模型建立系统动力学的边界约束，同样对泛化能力意义重大；






> [!quote]+ Key-Claim — p. 3
> These previously understudied activities in the exoskeleton domain, many of which are not suitable for gait phase or impedance control, were the most critical for training a model to infer joint moments across real-world tasks.






> [!quote]+ Method — p. 3
> The joint moment estimates were mapped to applied exoskeleton torque by a continuous transformation

>
> **↳** 通过连续变换，将关节力矩估计值映射为外骨骼实际输出力矩






> [!quote]+ Key-Claim — p. 3
> Hip and knee moments were scaled to 20 and 15% of the total estimated biological moments, respectively.






> [!quote]+ Critique — p. 3
> on the basis of single-blinded pairwise preference tuning45 during pilot testing

>
> **↳** 基于预实验单盲成对偏好调参






> [!quote]+ Key-Claim — p. 3
> Finally, the delayed joint moment estimates were lowpass filtered to better match the frequency content of human movement46 and increase user comfort






> [!quote]+ Key-Claim — p. 3
> No user-specific data were included in training to keep the tests user-independent.






> [!quote]+ Critique — p. 3
> we developed a best-case baseline method based on current state-of-the-art exoskeleton control to compare against our joint moment estimator






> [!quote]+ Key-Claim — p. 3
> We implemented the baseline method post hoc with perfect gait phase estimates and task classification (that is, a perfectly accurate classifier of 28 classes), thus representing the theoretical best possible performance achievable by this type of control architecture.

>
> **↳** 基准方法是事后实现，给定完美步态相位、完美任务分类；






> [!quote]+ Key-Claim — p. 3
> Given the black box nature of our approach it is possible that the neural network could generate large, erroneous joint moments leading to undesirable exoskeleton assistance.

>
> **↳** 黑盒模型可能产生较大力矩；






> [!quote]+ Method — p. 3
> Of the 28 evaluated activities, nine were withheld from the training set (details in Methods). The average R2 of our estimator on these held-out tasks was 0.83 and 0.85 for the hip and knee, respectively, demonstrating the ability of the network to generalize to the hold-out tasks.

>
> **↳** 模型在这 9 项未见过任务上预测；






> [!quote]+ Critique — p. 4
> eight completely new tasks, described in Extended Data Table 2, that had not been previously tested or analysed






> [!quote]+ Key-Claim — p. 4
> Lower-limb joint moment labels were calculated in OpenSim






> [!quote]+ Method — p. 4
> the estimates were transformed into commanded exoskeleton torque through a continuous function consisting of a scale, delay and a lowpass filter. est., estimate






> [!quote]+ Method — p. 4
> were selected using a forward selection algorithm to maximize the relative improvement in model generalization across tasks






> [!quote]+ Key-Claim — p. 6
> (ABCCBA)






> [!quote]+ Key-Claim — p. 7
> relocating knee actuators more proximal to the body




%% end annotations %%

%% Import Date: 2026-12-13T16:22:00.636+08:00 %%
