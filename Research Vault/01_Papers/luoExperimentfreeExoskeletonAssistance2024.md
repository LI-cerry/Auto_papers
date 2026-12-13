---
type: literature-note
citekey: luoExperimentfreeExoskeletonAssistance2024
title: Experiment-free exoskeleton assistance via learning in simulation
authors: Shuzhen Luo, Menghan Jiang, Sainan Zhang, Junxi Zhu, Shuangyue Yu, Israel Dominguez Silva, Tian Wang, Elliott Rouse, Bolei Zhou, Hyunwoo Yuk, Xianlian Zhou, Hao Su
year: 2024
journal: Nature
doi: 10.1038/s41586-024-07382-4
zotero: zotero://select/library/items/BZUX5SYL
status: unread
projects: []
last-updated: <% tp.file.creation_date() %>
created: 2026-12-13
aliases: []
tags:
  - literature-note
  - flashcards/literature
cssclasses:
---

# Experiment-free exoskeleton assistance via learning in simulation

> [!abstract]- Abstract
> A learning-in-simulation framework for wearable robots uses dynamics-aware musculoskeletal and exoskeleton models and data-driven reinforcement learning to bridge the gap between simulation and reality without human experiments&nbsp;to assist versatile activities.

**Authors:** Shuzhen Luo, Menghan Jiang, Sainan Zhang, Junxi Zhu, Shuangyue Yu, Israel Dominguez Silva, Tian Wang, Elliott Rouse, Bolei Zhou, Hyunwoo Yuk, Xianlian Zhou, Hao Su · **Year:** 2024 · **Journal:** Nature
**DOI:** [10.1038/s41586-024-07382-4](https://doi.org/10.1038/s41586-024-07382-4) · **Zotero:** [Open in Zotero](zotero://select/library/items/BZUX5SYL)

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

Q: What is the main finding of Experiment-free exoskeleton assistance via learning in simulation? :: A: [The core result or contribution]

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




> [!quote]+ Key-Claim — p. 
> lengthy human tests and handcrafted control laws

>
> **↳** 漫长的人体试验和手工设计的控制律。






> [!quote]+ Key-Claim — p. 
> dynamics-aware musculoskeletal and exoskeleton models and data-driven reinforcement learning to bridge the gap between simulation and reality without human experiments

>
> **↳** 动力学感知的肌肉骨骼和外骨骼模型以及数据驱动的强化学习，在没有人体实验的情况下弥合仿真与现实之间的差距。






> [!quote]+ Key-Claim — p. 
> However, their control strategies typically use either a predefined assistance profile or hours-long human tests for each participant, even when only developing strategies for walking1 (Fig. 1a).

>
> **↳** 目前控制策略采用预定义轮廓，对于个体的迁移和其他运动模式的迁移任务较艰巨






> [!quote]+ Key-Claim — p. 
> Moreover, handcrafted control laws for each activity are often required for several activities. This further complicates the controller design as the number of activities increases, making it impractical for the widespread adoption of wearable robots2

>
> **↳** 每个活动需要单独设置控制律






> [!quote]+ Key-Claim — p. 
> One challenge which impedes controller development is the substantial labour and time required for human subjects.

>
> **↳** 阻碍控制器发展的一个挑战是人类受试者所需的大量劳动和时间。






> [!quote]+ Key-Claim — p. 
> Although these methods have shown remarkable reductions in energy expenditure, they still require substantial human tests.






> [!quote]+ Key-Claim — p. 
> One recent control method10 took less than 10 min to tune control parameters for tracking a predefined hip joint position trajectory, without reductions of metabolic rate






> [!quote]+ Critique — p. 
> however, no simulation has demonstrated their benefits in experiments with a physical

>
> **↳** 然而，在实体机器人的实验中，没有模拟能证明这些方法的益处，因为它们要么没有包含控制器设计11,12，要么在模拟中没有考虑人机交互13,14。






> [!quote]+ Critique — p. 
> robot because they either do not incorporate controller design11,12 or do not consider human–robot interaction13,14 in the simulation.






> [!quote]+ Key-Claim — p. 
> A second challenge of controller development pertains to accommodating the distinct biomechanics of multigait human locomotion.

>
> **↳** 控制器开发的第二个挑战是适应多步态人体运动的独特生物力学。






> [!quote]+ Method — p. 
> each control law requires manual tuning of control parameters.






> [!quote]+ Method — p. 
> However, these methods are tailored for discrete locomotion activities and require human training data for each activity.






> [!quote]+ Critique — p. 
> In addition, assistive torque produced by these methods can be uncomfortable because they are unable to handle transitions among locomotion activities.

>
> **↳** 此外，这些方法产生的辅助力矩可能是不舒适的，因为它们无法处理运动活动之间的转换。






> [!quote]+ Key-Claim — p. 
> However, it is primarily studied for robot control19–21 and does not involve humans, which poses unique challenges for controller design.

>
> **↳** 它主要是针对机器人控制






> [!quote]+ Method — p. 2
> First, to enable experiment-free learning, the data-driven components of our approach consist of three interconnected multilayer perceptron neural networks for motion imitation, muscle coordination and exoskeleton control (Fig. 2)

>
> **↳** 首先，为了实现无实验学习，我们方法的数据驱动组件由3个相互关联的多层感知器神经网络组成，用于运动模仿、肌肉协调和外骨骼控制(图2 )。






> [!quote]+ Key-Claim — p. 2
> Our control framework learns from human kinematic trajectory data for walking, running and stair climbing, obtained from a motion capture dataset25 (10 s reference data for each activity from one representative subject).

>
> **↳** 我们的控制框架从运动捕捉数据集25 (每个活动10s的参考数据来自一个有代表性的课题)中获得的用于行走、跑步和爬楼梯的人体运动学轨迹数据中学习。






> [!quote]+ Method — p. 2
> Second, to improve simulation fidelity and training data-efficiency, the dynamics-aware components of our approach incorporate a 50 d.f. full-body musculoskeletal model with 208 skeletal muscles of lower and upper limbs (Fig. 2a) and the mechanical model of a custom hip exoskeleton used in this study (Fig. 2b).






> [!quote]+ Method — p. 2
> Third, we use a linear elastic model27 to simulate realistic human–robot contact to facilitate controller design.






> [!quote]+ Key-Claim — p. 2
> accommodates three activities and transitions automatically without handcrafted control (Figs. 1d and 2d).

>
> **↳** 在不需要手动控制(图。1d和2d)的情况下，可以自动地容纳三种活动和转换。






> [!quote]+ Method — p. 3
> The assistance torque is generated in real-time at each time step (100 Hz, namely, 0.01 s) using the current thigh angle and thigh angular velocity plus the history data from the past 0.03 s (corresponding to three time steps).

>
> **↳** 利用当前大腿角度和大腿角速度加上过去0时刻的历史数据，在每个时间步长( 100 Hz ,即0 . 01s)实时生成助力力矩。03 s (对应3个时间步) .




%% end annotations %%

%% Import Date: 2026-12-13T16:17:23.916+08:00 %%


## 关联研究主题

- [[任务无关型控制]]
- [[人机耦合肌骨动力学]]
- [[Sim-to-Real]]

## 关联技术方法

- [[PPO]]
- [[MuJoCo]]

## 关联科研项目

- [[硕士课题]]
- [[Experiment-free论文复现]]
