<div align="center">

# Toward an Action-Centric Understanding of World Models: A Survey
Zhiqi Zhang, Tianyi Liu, Junjie Gao, Zhihan Fu, Sifan Xiang, Hanlin Kong, Jianzhe Gao, Tianyu Shen*, Zhiwei Li, Yongming Han, Zhiying Jiang, Wenguan Wang, Huaping Liu and Kunfeng Wang

**Papers · Models · Datasets · Benchmarks · Open-Source Resources**

</div>

> Companion resource collection organized according to the survey's action-centric taxonomy.

World models increasingly combine prediction, planning, control, and interaction. This collection follows the final survey's three complementary, non-exclusive action functions: **action-conditioned dynamics modeling**, **action-oriented decision-making**, and **action-mediated agent coordination**. Taking action as a unifying thread, it connects architectural designs and functional purposes to downstream uses across robotics, autonomous driving, virtual interaction, and representative industrial systems and products.

**Manuscript:** `World_Model_Survey_versefinal.pdf` · **References:** 157 · **Literature cutoff:** October 2026

## Table of Contents

- [Overview](#overview)
- [Reading the Tables](#reading-the-tables)
- [Foundations and Related Surveys](#foundations)
- [Action-Conditioned Dynamics Modeling](#dynamics)
  - [Observation-Space Dynamics Modeling](#observation)
  - [Latent-Space Dynamics Modeling](#latent)
- [Action-Oriented Decision Making](#decisions)
  - [Modular: Search-Based Online Planning](#planning)
  - [Modular: Imagination-Based Policy Learning](#imagination)
  - [Integrated Decision Architectures](#integrated)
  - [Feedback: Online Iterative Inference](#online-feedback)
  - [Feedback: Offline Model Refinement](#offline-feedback)
- [Action-Mediated Agent Coordination](#coordination)
  - [Shared World Models](#shared)
  - [Distributed World Models](#distributed)
  - [Coordination-Related Systems](#coordination-context)
- [Foundation World Models](#foundation-models)
- [Scenario-Specific World Models](#scenarios)
  - [Robotic Manipulation](#robotics)
  - [Autonomous Driving](#driving)
  - [Virtual Simulation and Interaction](#virtual)
- [Industrial Systems and Products](#industrial-systems)
- [Datasets and Benchmarks](#datasets)
  - [Egocentric Human Data](#human-data)
  - [Robot Data and Embodied Benchmarks](#robot-data)
  - [Autonomous Driving Data and Benchmarks](#driving-data)
  - [General World-Model and Interactive Benchmarks](#wm-benchmarks)
- [Model Checkpoints](#checkpoints)
- [Action Representations](#action-representations)
- [Challenges and Future Directions](#challenges)
- [Reference Index](#reference-index)
- [Contributing](#contributing)
- [Citation](#citation)

<a id="overview"></a>

## Framework Overview
<a id="fig-1"></a>

![Figure 1: Survey organization and action-centric analytical framework](assets/figures/fig-01-survey-overview.png)

**Figure 1.** Overview of the action-centric analytical framework and the organization of this survey. Background concepts establish action role as the primary organizing axis and action representation as a complementary dimension. The framework connects action-conditioned dynamics modeling, action-oriented decision making, and action-mediated agent coordination to data sources, foundation and scenario-specific world models, and cross-cutting challenges and future directions.

| Action role | Main question | Main branches |
| --- | --- | --- |
| Action-conditioned dynamics modeling | What will happen under a given action? | Observation-space and latent-space prediction |
| Action-oriented decision making | Which action should be selected or generated? | Modular and integrated architectures; execution feedback can inform either |
| Action-mediated agent coordination | How can action-related predictions support joint behavior? | Shared and distributed world models |

Action representation is a complementary axis rather than a fourth role. Discrete commands, continuous controls, trajectories, language instructions, latent actions, and joint actions can serve different functions across the three roles.

<a id="fig-2"></a>
![Figure 2: timeline](assets/figures/fig-02-timeline.png)

**Figure 2.** Timeline of representative world models from 2018 to 2026, organized by action-conditioned dynamics modeling, action-oriented decision-making, and action-mediated coordination. The categories are non-exclusive and provide an action-centric perspective rather than a strict taxonomy. Within action-oriented decision-making, dark-blue boxes denote methods that incorporate feedback from execution.

<a id="fig-3"></a>

[![Figure 3: action centered framework](assets/figures/fig-03-action-centered-framework.png)](assets/figures/fig-03-action-centered-framework.pdf)

**Figure 3.** Overview of the action-centric analytical framework. Actions condition state transitions in dynamics modeling, serve as decision variables or generated outputs in modular or integrated decision architectures, with execution feedback applicable to either, and act as coordination signals among agents using shared or distributed world models. Together, these non-exclusive roles connect world prediction, action optimization, and multi-agent coordination.

[View original PDF](assets/figures/fig-03-action-centered-framework.pdf)

## Reading the Tables

- **Ref.** preserves the 157 numbered references in `versefinal`; click a number to see the reference index.
- **Paper / Report** metadata primarily follows the manuscript. Selected publication-year corrections and updated release notes are recorded in [LINK_AUDIT.md](LINK_AUDIT.md).
- **Project**, **Code**, **Data / Toolkit**, and **Weights** identify different resource types. A project page or paper does not imply released code or weights.
- **-** means that a corresponding public resource link has not been confirmed for this collection. It does not mean that no resource exists.

<a id="foundations"></a>
## Foundations and Related Surveys

Background and context from Sections I-II. VLA-only papers are included as context rather than labeled as world models.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [3](#ref-3) | 1991 | SIGART Bulletin | **Dyna** | [Dyna, an integrated architecture for learning, planning, and reacting](https://doi.org/10.1145/122344.122377) | - | - |
| [5](#ref-5) | 2018 | NeurIPS | **World Models** | [Recurrent World Models Facilitate Policy Evolution](https://arxiv.org/abs/1803.10122) | [Project](https://worldmodels.github.io/) | - |
| [2](#ref-2) | 2019 | ICML | **PlaNet** | [Learning latent dynamics for planning from pixels](https://proceedings.mlr.press/v97/hafner19a.html) | - | [Code](https://github.com/google-research/planet) |
| [4](#ref-4) | 2020 | Nature | **MuZero** | [Mastering atari, go, chess and shogi by planning with a learned model](https://www.nature.com/articles/s41586-020-03051-4) | - | - |
| [8](#ref-8) | 2023 | CoRL | **RT-2** | [Rt-2: Vision-language-action models transfer web knowledge to robotic control](https://proceedings.mlr.press/v229/zitkovich23a.html) | - | - |
| [1](#ref-1) | 2024 | IEEE T-IV | **Driving World Models Survey** | [World models for autonomous driving: An initial survey](https://arxiv.org/abs/2403.02622) | - | - |
| [6](#ref-6) | 2024 | CoRL | **OpenVLA** | [Openvla: An open-source vision-language-action model](https://proceedings.mlr.press/v270/kim25c.html) | - | - |
| [16](#ref-16) | 2025 | ACM CSUR | **Comprehensive WM Survey** | [Understanding world or predicting future? a comprehensive survey of world models](https://doi.org/10.1145/3746449) | - | - |
| [7](#ref-7) | 2026 | arXiv | **World Action Models Survey** | [World action models: A survey](https://arxiv.org/abs/2606.20781) | - | - |
| [17](#ref-17) | 2026 | TechRxiv | **Learning to Model the World** | [Learning to model the world: A survey of world models in artificial intelligence](https://www.techrxiv.org/doi/abs/10.36227/techrxiv.177274570.09578608/v1) | - | - |
| [21](#ref-21) | 2026 | TechRxiv | **World Models for VLA Agents** | [Towards generalist embodied ai: a survey on world models for vla agents](https://www.techrxiv.org/doi/abs/10.36227/techrxiv.176948355.54623875/v1) | - | - |
| [22](#ref-22) | 2024 | Technical report | **Sora Technical Report** | [Video generation models as world simulators](https://openai.com/index/video-generation-models-as-world-simulators/) | - | - |
| [18](#ref-18) | 2026 | IEEE TPAMI | **Multimodal Generative Models Survey** | [Simulating the real world: A unified survey of multimodal generative models](https://arxiv.org/abs/2503.04641) | - | - |
| [19](#ref-19) | 2025 | arXiv | **World Models Like a Child** | [World models in artificial intelligence: Sensing, learning, and reasoning like a child](https://arxiv.org/abs/2503.15168) | - | - |
| [20](#ref-20) | 2026 | TechRxiv | **Specialist to Generalist Survey** | [From specialist to generalist: A comprehensive survey on world models](https://doi.org/10.36227/techrxiv.176800434.49068726/v2) | - | - |

<a id="dynamics"></a>

## Action-Conditioned Dynamics Modeling

Section III-A asks how supplied actions condition future prediction.
<a id="fig-4"></a>

[![Figure 4: dynamics modeling](assets/figures/fig-04-dynamics-modeling.png)](assets/figures/fig-04-dynamics-modeling.pdf)

**Figure 4.** Action-conditioned dynamics modeling in observation and latent spaces. (a) Observation-space models predict directly renderable outcomes, such as multi-view observations, 3D/4D scenes, or pixel-level videos. (b) Latent-space models encode observations into compact representations and predict control-relevant latent states or tokens more efficiently. In both cases, actions condition the predicted world evolution.

[View original PDF](assets/figures/fig-04-dynamics-modeling.pdf)

Section III-A.4 also discusses [causally-inspired evolving world modeling for VLN-CE](#ref-54) as a related direction for causal representations and adaptation under environmental change; its resource entry is collected under [Challenges and Future Directions](#challenges).

<a id="observation"></a>

### Observation-Space Dynamics Modeling

Section III-A.1: image, video, and structured geometric predictions, including models with latent internal computation.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [28](#ref-28) | 2024 | ICLR | **UniSim** | [Learning interactive real-world simulators](https://proceedings.iclr.cc/paper_files/paper/2024/hash/c4d66eae503694424123b93ac0fbaf17-Abstract-Conference.html) | [Project](https://universal-simulator.github.io/unisim/) | Not confirmed |
| [31](#ref-31) | 2024 | Report / preprint | **Genie 2** | [Genie 2: A large-scale foundation world model](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/) | - | Not confirmed |
| [10](#ref-10) | 2024 | NeurIPS | **Vista** | [Vista: a generalizable driving world model with high fidelity and versatile controllability](https://arxiv.org/abs/2405.17398) | [Project](https://opendrivelab.com/Vista/) | [Code](https://github.com/OpenDriveLab/Vista) |
| [9](#ref-9) | 2024 | CVPR | **Drive-WM** | [Driving into the future: multiview visual forecasting and planning with world model for autonomous driving](https://arxiv.org/abs/2311.17918) | [Project](https://drive-wm.github.io/) | [Code](https://github.com/BraveGroup/Drive-WM) |
| [36](#ref-36) | 2024 | NeurIPS | **DIAMOND** | [Diffusion for world modeling: Visual details matter in Atari](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html) | - | [Code](https://github.com/eloialonso/diamond) |
| [37](#ref-37) | 2024 | NeurIPS | **iVideoGPT** | [iVideoGPT: interactive VideoGPTs are scalable world models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7dbb5bfab324e3b86af9bd0df15498dd-Abstract-Conference.html) | - | [Code](https://github.com/thuml/iVideoGPT) |
| [30](#ref-30) | 2025 | NeurIPS | **Interactive Video World Models** | [Learning world models for interactive video generation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e32310c3acb058d563a6a9e54d0e9000-Abstract-Conference.html) | - | [Code](https://github.com/yeyutaihan/vrag) |
| [39](#ref-39) | 2025 | arXiv | **DeepVerse** | [DeepVerse: 4D autoregressive video generation as a world model](https://arxiv.org/abs/2506.01103v1) | - | [Code](https://github.com/SOTAMak1r/DeepVerse) |
| [35](#ref-35) | 2025 | arXiv | **Cosmos** | [Cosmos world foundation model platform for physical AI](https://arxiv.org/abs/2501.03575v1) | - | [Code](https://github.com/NVIDIA/cosmos) / [Predict1](https://github.com/nvidia-cosmos/cosmos-predict1) |
| [29](#ref-29) | 2025 | ICCV | **GWM** | [GWM: towards scalable Gaussian world models for robotic manipulation](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_GWM_Towards_Scalable_Gaussian_World_Models_for_Robotic_Manipulation_ICCV_2025_paper.html) | [Project](https://gaussian-world-model.github.io/) | [Code](https://github.com/Gaussian-World-Model/gaussianwm) |
| [38](#ref-38) | 2025 | NeurIPS | **SAMPO** | [SAMPO: scale-wise autoregression with motion prompt for generative world models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/829609778426c334d005d5ab235c2301-Abstract-Conference.html) | [Project](https://sanmumumu.github.io/SAMPO/) | [Code](https://github.com/SanMumumu/SAMPO) |
| [34](#ref-34) | 2026 | arXiv | **CausalWM** | [CausalWM: causal chain-of-thought reasoning for embodied world model](https://arxiv.org/abs/2609.23184) | [Project](https://aetherlabsai.github.io/CausalWM/) | [Code](https://github.com/AetherLabsAI/CausalWM) |
| [32](#ref-32) | 2026 | arXiv | **Infinite Worlds** | [Infinite worlds with versatile interactions](https://arxiv.org/abs/2607.07534) | [Project](https://technology.robbyant.com/lingbot-world-v2) | [Code](https://github.com/Robbyant/lingbot-world-v2) |
| [42](#ref-42) | 2026 | arXiv | **RynnWorld-Teleop** | [RynnWorld-Teleop: an action-conditioned world model for digital teleoperation](https://arxiv.org/abs/2607.06558) | [Project](https://alibaba-damo-academy.github.io/RynnWorld-Teleop.github.io/) | [Code](https://github.com/alibaba-damo-academy/RynnWorld-Teleop) |
| [41](#ref-41) | 2026 | ECCV | **Transferable Dynamics Priors** | [Learning transferable dynamics priors from action to world modeling](https://arxiv.org/abs/2606.29501) | [Project](https://logosintelligencelab.github.io/A2World/) | [Code](https://github.com/LogosIntelligenceLab/A2World) |
| [26](#ref-26) | 2026 | arXiv | **DreamX-Phi 1.0** | [DreamX-Phi 1.0: action-conditioned video world model for robotic manipulation](https://arxiv.org/abs/2608.13489) | [Release status](https://github.com/AMAP-ML/DreamX-Phi) | Pending release |
| [33](#ref-33) | 2023 | CVPR | **UniSim (Sensor Simulation)** | Unisim: a neural closed-loop sensor simulator | - | - |
| [40](#ref-40) | 2026 | CVPR | **VerseCrafter** | [VerseCrafter: Dynamic realistic video world model with 4D geometric control](https://arxiv.org/abs/2601.05138) | - | [Code](https://github.com/TencentARC/VerseCrafter) |
| [43](#ref-43) | 2026 | IEEE TPAMI (early access) | **SAMPO++** | [Action-Controlled Scale-Wise Flow Matching for Embodied World Models](https://doi.org/10.1109/TPAMI.2026.3727986) | [Project](https://sanmumumu.github.io/SAMPO_plus_plus/) | [Code](https://github.com/SanMumumu/SAMPO_plus_plus) |




<a id="latent"></a>

### Latent-Space Dynamics Modeling

Section III-A.2: predictive dynamics in compact, task-relevant, or object-centric latent states.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [2](#ref-2) | 2019 | ICML | **PlaNet** | [Learning latent dynamics for planning from pixels](https://proceedings.mlr.press/v97/hafner19a.html) | - | [Code](https://github.com/google-research/planet) |
| [23](#ref-23) | 2020 | ICLR | **Dreamer** | [Dream to control: Learning behaviors by latent imagination](https://openreview.net/forum?id=S1lOTC4tDS) | - | [Code](https://github.com/danijar/dreamer) |
| [44](#ref-44) | 2021 | ICLR | **DreamerV2** | [Mastering atari with discrete world models](https://openreview.net/forum?id=0oabwyZbOu) | - | [Code](https://github.com/danijar/dreamerv2) |
| [46](#ref-46) | 2023 | CoRL | **DayDreamer** | [DayDreamer: world models for physical robot learning](https://proceedings.mlr.press/v205/wu23c.html) | - | [Code](https://github.com/danijar/daydreamer) |
| [51](#ref-51) | 2023 | ICLR | **IRIS** | [Transformers are Sample-Efficient World Models](https://openreview.net/forum?id=vhFu1Acb0xb) | - | [Code](https://github.com/eloialonso/iris) |
| [52](#ref-52) | 2023 | NeurIPS | **STORM** | [STORM: efficient stochastic transformer based world models for reinforcement learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/5647763d4245b23e6a1cb0a8947b38c9-Abstract.html) | - | [Code](https://github.com/weipu-zhang/STORM) |
| [11](#ref-11) | 2024 | ICML | **Genie** | [Genie: generative interactive environments](https://proceedings.mlr.press/v235/bruce24a.html) | - | Not confirmed |
| [47](#ref-47) | 2024 | ICLR | **TD-MPC2** | [TD-MPC2: scalable, robust world models for continuous control](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html) | [Project](https://www.tdmpc2.com/) | [Code](https://github.com/nicklashansen/tdmpc2) |
| [45](#ref-45) | 2025 | Nature | **DreamerV3** | [Mastering diverse control tasks through world models](https://www.nature.com/articles/s41586-025-08744-2) | - | [Code](https://github.com/danijar/dreamerv3) |
| [24](#ref-24) | 2025 | arXiv | **V-JEPA 2 / V-JEPA 2-AC** | [V-JEPA 2: self-supervised video models enable understanding, prediction and planning](https://arxiv.org/abs/2506.09985v1) | - | [Code](https://github.com/facebookresearch/vjepa2) |
| [12](#ref-12) | 2025 | ICML | **AdaWorld** | [AdaWorld: learning adaptable world models with latent actions](https://proceedings.mlr.press/v267/gao25u.html) | [Project](https://adaptable-world-model.github.io/) | [Code](https://github.com/Little-Podi/AdaWorld) |
| [48](#ref-48) | 2025 | ICML | **DINO-WM** | [DINO-WM: world models on pre-trained visual features enable zero-shot planning](https://proceedings.mlr.press/v267/zhou25t.html) | [Project](https://dino-wm.github.io/) | [Code](https://github.com/gaoyuezhou/dino_wm) |
| [49](#ref-49) | 2025 | ICML | **SOLD** | [SOLD: slot object-centric latent dynamics models for relational manipulation learning from pixels](https://proceedings.mlr.press/v267/mosbach25a.html) | - | [Code](https://github.com/maltemosbach/sold) |
| [53](#ref-53) | 2025 | ICLR | **TWISTER** | [Learning transformer-based world models with contrastive predictive coding](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html) | - | [Code](https://github.com/burchim/TWISTER) |
| [54](#ref-54) | 2025 | ICLR | **Drama** | [Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html) | - | [Code](https://github.com/realwenlongwang/Drama) |
| [58](#ref-58) | 2026 | TMLR | **JEPA-WMs** | [What drives success in physical planning with joint-embedding predictive world models?](https://arxiv.org/abs/2512.24497) | - | [Code](https://github.com/facebookresearch/jepa-wms) |
| [59](#ref-59) | 2026 | arXiv | **AdaJEPA** | [Adajepa: An adaptive latent world model](https://arxiv.org/abs/2606.32026) | [Project](https://agenticlearning.ai/adajepa/) | [Code](https://github.com/agentic-learning-ai-lab/adajepa) |
| [60](#ref-60) | 2026 | arXiv | **LeWorldModel** | [Leworldmodel: stable end-to-end joint-embedding predictive architecture from pixels](https://arxiv.org/abs/2603.19312) | [Project](https://le-wm.github.io/) | [Code](https://github.com/lucas-maes/le-wm) |
| [50](#ref-50) | 2025 | Frontiers in Neurorobotics | **FOCUS** | [Focus: object-centric world models for robotic manipulation](https://doi.org/10.3389/fnbot.2025.1585386) | [Project](https://focus-manipulation.github.io/) | [Code](https://github.com/StefanoFerraro/FOCUS) |
| [144](#ref-144) | 2026 | arXiv | **Simulus (formerly M³)** | [Simulus: Combining Improvements in Sample-Efficient World Model Agents](https://arxiv.org/abs/2502.11537) | - | [Code](https://github.com/leor-c/Simulus) |



<a id="decisions"></a>

## Action-Oriented Decision Making

Section III-B asks how predicted consequences support action selection, generation, and adaptation.

<a id="fig-5"></a>

[![Figure 5: decision architectures](assets/figures/fig-05-decision-architectures.png)](assets/figures/fig-05-decision-architectures.pdf)

**Figure 5.** Three action-oriented decision architectures. Modular architectures separate world prediction from online planning or policy learning; integrated world-action models jointly model future prediction and action generation; and feedback-informed architectures use execution outcomes to refine subsequent predictions and decisions.

[View original PDF](assets/figures/fig-05-decision-architectures.pdf)

<a id="planning"></a>

### Search-Based Online Planning

Section III-B.1(a): candidate actions are evaluated and optimized at decision time.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [4](#ref-4) | 2020 | Nature | **MuZero** | [Mastering atari, go, chess and shogi by planning with a learned model](https://www.nature.com/articles/s41586-020-03051-4) | - | - |
| [57](#ref-57) | 2022 | ICML | **TD-MPC** | [Temporal difference learning for model predictive control](https://proceedings.mlr.press/v162/hansen22a.html) | - | [Code](https://github.com/nicklashansen/tdmpc) |
| [47](#ref-47) | 2024 | ICLR | **TD-MPC2** | [TD-MPC2: scalable, robust world models for continuous control](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html) | [Project](https://www.tdmpc2.com/) | [Code](https://github.com/nicklashansen/tdmpc2) |
| [27](#ref-27) | 2024 | NeurIPS | **PIVOT-R** | [Pivot-r: primitive-driven waypoint-aware world model for robotic manipulation](https://proceedings.neurips.cc/paper_files/paper/2024/file/6164b6e5352c139e9ddc1a98c09e4e4a-Paper-Conference.pdf) | - | [Code](https://github.com/abliao/PIVOT-R) |
| [24](#ref-24) | 2025 | arXiv | **V-JEPA 2 / V-JEPA 2-AC** | [V-JEPA 2: self-supervised video models enable understanding, prediction and planning](https://arxiv.org/abs/2506.09985v1) | - | [Code](https://github.com/facebookresearch/vjepa2) |
| [48](#ref-48) | 2025 | ICML | **DINO-WM** | [DINO-WM: world models on pre-trained visual features enable zero-shot planning](https://proceedings.mlr.press/v267/zhou25t.html) | [Project](https://dino-wm.github.io/) | [Code](https://github.com/gaoyuezhou/dino_wm) |
| [60](#ref-60) | 2026 | arXiv | **LeWorldModel** | [Leworldmodel: stable end-to-end joint-embedding predictive architecture from pixels](https://arxiv.org/abs/2603.19312) | [Project](https://le-wm.github.io/) | [Code](https://github.com/lucas-maes/le-wm) |
| [58](#ref-58) | 2026 | TMLR | **JEPA-WMs** | [What drives success in physical planning with joint-embedding predictive world models?](https://arxiv.org/abs/2512.24497) | - | [Code](https://github.com/facebookresearch/jepa-wms) |
| [59](#ref-59) | 2026 | arXiv | **AdaJEPA** | [Adajepa: An adaptive latent world model](https://arxiv.org/abs/2606.32026) | [Project](https://agenticlearning.ai/adajepa/) | [Code](https://github.com/agentic-learning-ai-lab/adajepa) |
| [62](#ref-62) | 2026 | arXiv | **Planning Limits of Latent World Models** | [The planning limits of latent world models](https://arxiv.org/abs/2609.39235) | - | - |
| [61](#ref-61) | 2026 | arXiv | **MoWM** | [MoWM: mixture-of-world-models for embodied planning via latent-to-pixel feature modulation](https://arxiv.org/abs/2509.21797) | - | [Code](https://github.com/tsinghua-fib-lab/MoWM) |



<a id="imagination"></a>

### Imagination-Based Policy Learning

Section III-B.1(b): imagined experience is used to train a policy.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [5](#ref-5) | 2018 | NeurIPS | **World Models** | [Recurrent World Models Facilitate Policy Evolution](https://arxiv.org/abs/1803.10122) | [Project](https://worldmodels.github.io/) | - |
| [23](#ref-23) | 2020 | ICLR | **Dreamer** | [Dream to control: Learning behaviors by latent imagination](https://openreview.net/forum?id=S1lOTC4tDS) | - | [Code](https://github.com/danijar/dreamer) |
| [44](#ref-44) | 2021 | ICLR | **DreamerV2** | [Mastering atari with discrete world models](https://openreview.net/forum?id=0oabwyZbOu) | - | [Code](https://github.com/danijar/dreamerv2) |
| [51](#ref-51) | 2023 | ICLR | **IRIS** | [Transformers are Sample-Efficient World Models](https://openreview.net/forum?id=vhFu1Acb0xb) | - | [Code](https://github.com/eloialonso/iris) |
| [52](#ref-52) | 2023 | NeurIPS | **STORM** | [STORM: efficient stochastic transformer based world models for reinforcement learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/5647763d4245b23e6a1cb0a8947b38c9-Abstract.html) | - | [Code](https://github.com/weipu-zhang/STORM) |
| [36](#ref-36) | 2024 | NeurIPS | **DIAMOND** | [Diffusion for world modeling: Visual details matter in Atari](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html) | - | [Code](https://github.com/eloialonso/diamond) |
| [45](#ref-45) | 2025 | Nature | **DreamerV3** | [Mastering diverse control tasks through world models](https://www.nature.com/articles/s41586-025-08744-2) | - | [Code](https://github.com/danijar/dreamerv3) |
| [53](#ref-53) | 2025 | ICLR | **TWISTER** | [Learning transformer-based world models with contrastive predictive coding](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html) | - | [Code](https://github.com/burchim/TWISTER) |
| [54](#ref-54) | 2025 | ICLR | **Drama** | [Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html) | - | [Code](https://github.com/realwenlongwang/Drama) |
| [64](#ref-64) | 2025 | arXiv | **WMPO** | [Wmpo: world model-based policy optimization for vision-language-action models](https://arxiv.org/abs/2511.09515) | - | [Code](https://github.com/WM-PO/WMPO) |
| [65](#ref-65) | 2025 | CVPR | **MoSim** | [Neural motion simulator pushing the limit of world models in reinforcement learning](https://arxiv.org/abs/2504.07095) | [Project](https://oamics.github.io/mosim_page/) | [Code](https://github.com/OamIcs/MoSim) |
| [66](#ref-66) | 2025 | arXiv | **DreamGen** | [Dreamgen: Unlocking generalization in robot learning through video world models](https://arxiv.org/abs/2505.12705) | [Project](https://research.nvidia.com/labs/gear/dreamgen/) | [Code](https://github.com/NVIDIA/GR00T-Dreams) |
| [67](#ref-67) | 2026 | ICRA | **Dream2Flow** | [Dream2flow: Bridging video generation and open-world manipulation with 3d object flow](https://doi.org/10.1109/ICRA57385.2026.11697043) | [Project](https://dream2flow.github.io/) | [Code](https://github.com/KDharmarajanDev/Dream2Flow) |
| [68](#ref-68) | 2025 | arXiv | **NORA-1.5** | [NORA-1.5: a vision-language-action model trained using world model- and action-based preference rewards](https://arxiv.org/abs/2511.14659v1) | [Project](https://declare-lab.github.io/nora-1.5) | [Code](https://github.com/declare-lab/nora-1.5) |
| [63](#ref-63) | 2024 | IEEE TPAMI | **Iso-Dream++** | [Model-based reinforcement learning with isolated imaginations](https://doi.org/10.1109/TPAMI.2023.3335263) | - | [Code](https://github.com/panmt/MBRL_with_Isolated_Imaginations) |




<a id="integrated"></a>

### Integrated Decision Architectures

Section III-B.2: world prediction and action generation share an architecture, representations, or learning objectives.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project                               | Code |
| --- | --- | --- | --- | --- |---------------------------------------| --- |
| [69](#ref-69) | 2025 | arXiv | **RynnVLA-002** | [Rynnvla-002: a unified vision-language-action and world model](https://arxiv.org/abs/2511.17502) | -                                     | [Code](https://github.com/alibaba-damo-academy/RynnVLA-002) |
| [70](#ref-70) | 2026 | arXiv | **τ0-WM** | [τ0-WM: A Unified Video-Action World Model for Robotic Manipulation](https://arxiv.org/abs/2606.01027) | [Project](https://tau0-wm.github.io/) | [Code](https://github.com/sii-research/tau-0-wm) |
| [72](#ref-72) | 2026 | arXiv | **LingBot-VA** | [Causal world modeling for robot control](https://arxiv.org/abs/2601.21998) | [Project](https://technology.robbyant.com/lingbot-va) | [Code](https://github.com/Robbyant/lingbot-va) |
| [74](#ref-74) | 2026 | arXiv | **OpenWAM** | [Openwam: an open, modular exploration towards systematic world-action model pretraining](https://arxiv.org/abs/2609.07398) | [Project](https://openwam-official.github.io/) | [Code](https://github.com/OpenWAM-Official/OpenWAM) |
| [75](#ref-75) | 2026 | arXiv | **ABot-M0.5** | [Abot-m0.5: unified mobility-and-manipulation world action model](https://arxiv.org/abs/2607.00678) | -                                     | [Code](https://github.com/amap-cvlab/ABot-Manipulation) |
| [76](#ref-76) | 2026 | arXiv | **LiLa-WAM** | [LiLa-WAM: Lightweight Latent Reasoning World-Action Model for Robotic Manipulation](https://arxiv.org/abs/2608.03701) | [Project](https://teee000.github.io/LiLa-WAM-page) | [Code](https://github.com/teee000/LiLa-WAM) |
| [77](#ref-77) | 2026 | arXiv | **InternW0-Δ** | [InternW0-Δ: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data](https://arxiv.org/abs/2609.31394) | [Project](https://internrobotics.github.io/InternW0-Delta/) | [Code](https://github.com/InternRobotics/InternW0-Delta) |
| [78](#ref-78) | 2026 | arXiv | **Fast-WAM** | [Fast-wam: do world action models need test-time future imagination?](https://arxiv.org/abs/2603.16666) | [Project](https://yuantianyuan01.github.io/FastWAM/) | [Code](https://github.com/yuantianyuan01/FastWAM) |
| [71](#ref-71) | 2026 | CVPR | **Motus** | [Motus: A unified latent action world model](https://arxiv.org/abs/2512.13030) | [Project](https://motus-robotics.github.io/motus) | [Code](https://github.com/thu-ml/Motus) |
| [25](#ref-25) | 2025 | arXiv | **WorldVLA** | [Worldvla: towards autoregressive action world model](https://arxiv.org/abs/2506.21539) | - | - |
| [73](#ref-73) | 2026 | arXiv | **LingBot-VA 2.0** | [Native video-action pretraining for generalizable robot control](https://arxiv.org/abs/2607.08639) | - | - |
| [126](#ref-126) | 2025 | ICLR | **LAW** | [Enhancing end-to-end autonomous driving with latent world model](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d019-Abstract-Conference.html) | - | [Code](https://github.com/BraveGroup/LAW) |



<a id="online-feedback"></a>

### Online Feedback for Iterative Inference

Section III-B.3(a): realized action outcomes explicitly update a persistent predictive state, memory or context, correct an unexecuted action, or adapt predictive parameters. Merely rerunning a fixed predictor or planner from the latest observation is treated as ordinary closed-loop inference rather than a distinct feedback mechanism.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [72](#ref-72) | 2026 | arXiv | **LingBot-VA** | [Causal world modeling for robot control](https://arxiv.org/abs/2601.21998) | [Project](https://technology.robbyant.com/lingbot-va) | [Code](https://github.com/Robbyant/lingbot-va) |
| [79](#ref-79) | 2026 | arXiv | **Feedback World Model** | [Feedback world model enables precise guidance of diffusion policy](https://arxiv.org/abs/2605.15705) | - | - |
| [59](#ref-59) | 2026 | arXiv | **AdaJEPA** | [Adajepa: An adaptive latent world model](https://arxiv.org/abs/2606.32026) | [Project](https://agenticlearning.ai/adajepa/) | [Code](https://github.com/agentic-learning-ai-lab/adajepa) |
| [80](#ref-80) | 2026 | arXiv | **Motus2** | [Motus2: A self-evolving general world model for dexterous manipulation](https://arxiv.org/abs/2608.30237) | [Project](https://motus-robotics.github.io/motus2/) | [Code](https://github.com/shengshu-ai/Motus2) |

Motus2 uses the latest tactile observations to refine short action sub-chunks immediately before execution, providing contact-aware online feedback without updating the backbone parameters.


<a id="offline-feedback"></a>

### Offline Feedback for Iterative Model Refinement

Section III-B.3(b): collected real trajectories support iterative world-model or policy updates.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [81](#ref-81) | 2025 | ICLR | **AdaWM** | [Adawm: Adaptive world model based planning for autonomous driving](https://proceedings.iclr.cc/paper_files/paper/2025/file/d4c745dcbaf8ef0d7e145754e31b1516-Paper-Conference.pdf) | - | - |
| [82](#ref-82) | 2026 | arXiv | **VLAW** | [Vlaw: iterative co-improvement of vision-language-action policy and world model](https://arxiv.org/abs/2602.12063) | [Project](https://sites.google.com/view/vlaw-arxiv) | [Code (WM post-training)](https://github.com/Robert-gyj/Ctrl-World) |
| [83](#ref-83) | 2026 | arXiv | **World-VLA-Loop** | [World-vla-loop: closed-loop learning of video world model and vla policy](https://arxiv.org/abs/2602.06508) | - | - |
| [84](#ref-84) | 2026 | arXiv | **WoVR** | [Wovr: world models as reliable simulators for post-training vla policies with rl](https://arxiv.org/abs/2602.13977) | - | - |

<a id="coordination"></a>

## Action-Mediated Agent Coordination

Section III-C examines how action-related predictions and information support coordinated behavior.

<a id="fig-6"></a>

[![Figure 6: agent coordination](assets/figures/fig-06-agent-coordination.png)](assets/figures/fig-06-agent-coordination.pdf)

**Figure 6.** Action-mediated coordination architectures: (a) a shared world model aggregates observations and actions for joint prediction and planning; (b) distributed models coordinate local predictions through exchanged plans or intentions. Both incorporate execution feedback.

[View original PDF](assets/figures/fig-06-agent-coordination.pdf)

<a id="shared"></a>

### Coordination with Shared World Models

Section III-C.1: independently controlled agents interact with a common predictive world.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [85](#ref-85) | 2026 | arXiv | **Khora** | [Population-Scalable Multi-Agent World Modeling](https://arxiv.org/abs/2608.08600) | [Project](https://ophilus.ai/blog/khora) | - |
| [86](#ref-86) | 2026 | arXiv | **γ-World** | [Gamma-world: generative multi-agent world modeling beyond two players](https://arxiv.org/abs/2605.28816) | - | [Code](https://github.com/nv-tlabs/Gamma-World) |
| [87](#ref-87) | 2026 | arXiv | **ME-World** | [Multi-agent egocentric world model with fine-grained embodied interaction](https://arxiv.org/abs/2610.12299) | [Project](https://cvlab-kaist.github.io/ME-World/) | [Code](https://github.com/cvlab-kaist/ME-World) |


<a id="distributed"></a>

### Coordination with Distributed World Models

Section III-C.2: local predictors or representations coordinate through plans, intentions, or interaction effects.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project                                                   | Code                                           |
| --- | --- | --- | --- | --- |-----------------------------------------------------------|------------------------------------------------|
| [15](#ref-15) | 2025 | Report / preprint | **Communicating Plans, Not Percepts** | [Communicating plans, not percepts: Scalable multi-agent coordination with embodied world models](https://openreview.net/forum?id=yKmzcP83II) | -                                                         | -                                              |
| [88](#ref-88) | 2025 | Report / preprint | **IWoL** | [Learning to interact in world latent for team coordination](https://arxiv.org/abs/2509.25550) | [Project](https://dongsuleetech.github.io/projects/IWoL/) | [Code](https://github.com/DongsuLeeTech/IWoL)  |
| [13](#ref-13) | 2026 | ICLR | **SeqWM** | [Empowering multi-robot cooperation via sequential world models](https://proceedings.iclr.cc/paper_files/paper/2026/file/16415eed5a0a121bfce79924db05d3fe-Paper-Conference.pdf) | [Project](https://zhaozijie2022.github.io/seqwm/)         | [Code](https://github.com/zhaozijie2022/seqwm) |
| [14](#ref-14) | 2026 | ICML | **DMAWM** | [Learning disentangled multi-agent world model for decentralized control](https://proceedings.mlr.press/v306/xue26e.html) | -                                                         | [Code](https://github.com/DiXue98/DMAWM)       |

<a id="coordination-context"></a>

### Coordination-Related Systems

CoVLA is discussed as an environment-mediated coordination example, not as a distributed world model.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [89](#ref-89) | 2026 | arXiv | **MARS / CoVLA** | [Advances and innovations in the multi-agent robotic system (mars) challenge](https://arxiv.org/abs/2601.18733) | - | - |

<a id="foundation-models"></a>

## Foundation World Models

Section IV-B: scalable predictive models and world-action foundations. Some entries are technical reports or product announcements.

<a id="fig-7"></a>

[![Figure 7: data to applications](assets/figures/fig-07-data-to-applications.png)](assets/figures/fig-07-data-to-applications.pdf)

**Figure 7.** Progression from diverse data sources to foundation and scenario-specific world models. Foundation models learn transferable world knowledge for downstream services, while specialized models support robotics, autonomous driving, and virtual interaction.

[View original PDF](assets/figures/fig-07-data-to-applications.pdf)

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [31](#ref-31) | 2024 | Report / preprint | **Genie 2** | [Genie 2: A large-scale foundation world model](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/) | - | Not confirmed |
| [11](#ref-11) | 2024 | ICML | **Genie** | [Genie: generative interactive environments](https://proceedings.mlr.press/v235/bruce24a.html) | - | Not confirmed |
| [24](#ref-24) | 2025 | arXiv | **V-JEPA 2 / V-JEPA 2-AC** | [V-JEPA 2: self-supervised video models enable understanding, prediction and planning](https://arxiv.org/abs/2506.09985v1) | - | [Code](https://github.com/facebookresearch/vjepa2) |
| [35](#ref-35) | 2025 | arXiv | **Cosmos** | [Cosmos world foundation model platform for physical AI](https://arxiv.org/abs/2501.03575v1) | - | [Code](https://github.com/NVIDIA/cosmos) / [Predict1](https://github.com/nvidia-cosmos/cosmos-predict1) |
| [103](#ref-103) | 2025 | arXiv | **GigaWorld-0** | [Gigaworld-0: world models as data engine to empower embodied ai](https://arxiv.org/abs/2511.19861) | [Project (404 at last check)](https://gigaworld0.github.io/) | [Code](https://github.com/open-gigaai/giga-world-0) |
| [152](#ref-152) | 2025 | Report / preprint | **GR00T N1.5** | [Gr00t n1.5: an improved open foundation model for generalist humanoid robots](https://research.nvidia.com/labs/gear/gr00t-n1_5/) | - | [Code](https://github.com/NVIDIA/Isaac-GR00T) |
| [98](#ref-98) | 2026 | arXiv | **Kairos** | [Kairos: A regret-aware native world-action model stack for physical ai](https://arxiv.org/abs/2606.16533) | - | [Code](https://github.com/DAXIAORobotics/kairos) |
| [100](#ref-100) | 2026 | Report / preprint | **Cosmos 3** | [Nvidia launches cosmos 3, the open frontier foundation model for physical ai](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai) | - | - |
| [101](#ref-101) | 2026 | arXiv | **Qwen-RobotWorld** | [Qwen-robotworld technical report: Unifying embodied world modeling through language-conditioned video generation](https://arxiv.org/abs/2606.17030) | - | - |
| [102](#ref-102) | 2026 | arXiv | **Xiaomi-Robotics-U0** | [Xiaomi-robotics-u0: Unified embodied synthesis with world foundation model](https://arxiv.org/abs/2607.11643) | - | [Code](https://github.com/XiaomiRobotics/Xiaomi-Robotics-U0) |
| [106](#ref-106) | 2026 | arXiv | **Magic-W0** | [Magic-W0: A Structured World-Action Foundation Model for Physical Intelligence](https://arxiv.org/abs/2609.39870) | [Project](https://embodied.magiclab.top/works/wam/magic-w0/index.html) | [Code](https://github.com/MagiclabRobotics/Magic-W0) |
| [107](#ref-107) | 2026 | arXiv | **InternW0** | [Internw0: A foundational physical world model for efficient real-world interactions](https://arxiv.org/abs/2609.27656) | - | - |
| [22](#ref-22) | 2024 | Technical report | **Sora Technical Report** | [Video generation models as world simulators](https://openai.com/index/video-generation-models-as-world-simulators/) | - | - |
| [99](#ref-99) | 2025 | NeurIPS | **RLVR-World** | [RLVR-World: training world models with reinforcement learning](https://arxiv.org/abs/2505.13934) | - | [Code](https://github.com/thuml/RLVR-World) |


<a id="scenarios"></a>

## Scenario-Specific World Models

<a id="robotics"></a>

### Robotic Manipulation

Section IV-C.1: action-conditioned simulation, structured dynamics, and policy support for manipulation.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project                                                    | Code |
| --- | --- | --- | --- | --- |------------------------------------------------------------| --- |
| [46](#ref-46) | 2023 | CoRL | **DayDreamer** | [DayDreamer: world models for physical robot learning](https://proceedings.mlr.press/v205/wu23c.html) | -                                                          | [Code](https://github.com/danijar/daydreamer) |
| [29](#ref-29) | 2025 | ICCV | **GWM** | [GWM: towards scalable Gaussian world models for robotic manipulation](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_GWM_Towards_Scalable_Gaussian_World_Models_for_Robotic_Manipulation_ICCV_2025_paper.html) | [Project](https://gaussian-world-model.github.io/)         | [Code](https://github.com/Gaussian-World-Model/gaussianwm) |
| [48](#ref-48) | 2025 | ICML | **DINO-WM** | [DINO-WM: world models on pre-trained visual features enable zero-shot planning](https://proceedings.mlr.press/v267/zhou25t.html) | [Project](https://dino-wm.github.io/)                      | [Code](https://github.com/gaoyuezhou/dino_wm) |
| [49](#ref-49) | 2025 | ICML | **SOLD** | [SOLD: slot object-centric latent dynamics models for relational manipulation learning from pixels](https://proceedings.mlr.press/v267/mosbach25a.html) | -                                                          | [Code](https://github.com/maltemosbach/sold) |
| [69](#ref-69) | 2025 | arXiv | **RynnVLA-002** | [Rynnvla-002: a unified vision-language-action and world model](https://arxiv.org/abs/2511.17502) | -                                                          | [Code](https://github.com/alibaba-damo-academy/RynnVLA-002) |
| [109](#ref-109) | 2025 | arXiv | **WristWorld** | [Wristworld: generating wrist-views via 4d world models for robotic manipulation](https://arxiv.org/abs/2510.07313) | -                                                          | - |
| [110](#ref-110) | 2025 | NeurIPS | **Dyn-O** | [Dyn-o: building structured world models with object-centric representations](https://proceedings.neurips.cc/paper_files/paper/2025/file/b03b9ec80fc599bb5161746edff0f322-Paper-Conference.pdf) | -                                                          | - |
| [42](#ref-42) | 2026 | arXiv | **RynnWorld-Teleop** | [RynnWorld-Teleop: an action-conditioned world model for digital teleoperation](https://arxiv.org/abs/2607.06558) | [Project](https://alibaba-damo-academy.github.io/RynnWorld-Teleop.github.io/) | [Code](https://github.com/alibaba-damo-academy/RynnWorld-Teleop) |
| [26](#ref-26) | 2026 | arXiv | **DreamX-Phi 1.0** | [DreamX-Phi 1.0: action-conditioned video world model for robotic manipulation](https://arxiv.org/abs/2608.13489) | [Release status](https://github.com/AMAP-ML/DreamX-Phi)    | Pending release |
| [70](#ref-70) | 2026 | arXiv | **τ0-WM** | [τ0-WM: A Unified Video-Action World Model for Robotic Manipulation](https://arxiv.org/abs/2606.01027) | [Project](https://tau0-wm.github.io/)                      | [Code](https://github.com/sii-research/tau-0-wm) |
| [72](#ref-72) | 2026 | arXiv | **LingBot-VA** | [Causal world modeling for robot control](https://arxiv.org/abs/2601.21998) | [Project](https://technology.robbyant.com/lingbot-va)      | [Code](https://github.com/Robbyant/lingbot-va) |
| [74](#ref-74) | 2026 | arXiv | **OpenWAM** | [Openwam: an open, modular exploration towards systematic world-action model pretraining](https://arxiv.org/abs/2609.07398) | [Project](https://openwam-official.github.io/)             | [Code](https://github.com/OpenWAM-Official/OpenWAM) |
| [75](#ref-75) | 2026 | arXiv | **ABot-M0.5** | [Abot-m0.5: unified mobility-and-manipulation world action model](https://arxiv.org/abs/2607.00678) | -                                                          | [Code](https://github.com/amap-cvlab/ABot-Manipulation) |
| [76](#ref-76) | 2026 | arXiv | **LiLa-WAM** | [LiLa-WAM: Lightweight Latent Reasoning World-Action Model for Robotic Manipulation](https://arxiv.org/abs/2608.03701) | [Project](https://teee000.github.io/LiLa-WAM-page)         | [Code](https://github.com/teee000/LiLa-WAM) |
| [77](#ref-77) | 2026 | arXiv | **InternW0-Δ** | [InternW0-Δ: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data](https://arxiv.org/abs/2609.31394) | [Project](https://internrobotics.github.io/InternW0-Delta/) | [Code](https://github.com/InternRobotics/InternW0-Delta) |
| [78](#ref-78) | 2026 | arXiv | **Fast-WAM** | [Fast-wam: do world action models need test-time future imagination?](https://arxiv.org/abs/2603.16666) | [Project](https://yuantianyuan01.github.io/FastWAM/)       | [Code](https://github.com/yuantianyuan01/FastWAM) |
| [82](#ref-82) | 2026 | arXiv | **VLAW** | [Vlaw: iterative co-improvement of vision-language-action policy and world model](https://arxiv.org/abs/2602.12063) | [Project](https://sites.google.com/view/vlaw-arxiv)        | [Code (WM post-training)](https://github.com/Robert-gyj/Ctrl-World) |
| [83](#ref-83) | 2026 | arXiv | **World-VLA-Loop** | [World-vla-loop: closed-loop learning of video world model and vla policy](https://arxiv.org/abs/2602.06508) | -                                                          | - |
| [84](#ref-84) | 2026 | arXiv | **WoVR** | [Wovr: world models as reliable simulators for post-training vla policies with rl](https://arxiv.org/abs/2602.13977) | -                                                          | - |
| [104](#ref-104) | 2026 | arXiv | **GE-Sim 2.0** | [Ge-sim 2.0: a roadmap towards comprehensive closed-loop video world simulators for robotic manipulation](https://arxiv.org/abs/2605.27491) | -                                                          | - |
| [105](#ref-105) | 2026 | arXiv | **BWM** | [Bwm: a low-cost high-fidelity world simulator for robot learning](https://arxiv.org/abs/2607.29302) | -                                                          | - |
| [108](#ref-108) | 2026 | RA-L | **FlowDreamer** | [Flowdreamer: a rgb-d world model with flow-based motion representations for robot manipulation](https://arxiv.org/abs/2505.10075) | [Project](https://sharinka0715.github.io/FlowDreamer/)     | [Code](https://github.com/sharinka0715/FlowDreamer) |
| [111](#ref-111) | 2026 | arXiv | **WorldScape Policy 2.0** | [Worldscape policy 2.0: empowering steerable world action modeling with reasoning-augmented memory](https://arxiv.org/abs/2607.18840) | -                                                          | - |
| [66](#ref-66) | 2025 | arXiv | **DreamGen** | [Dreamgen: Unlocking generalization in robot learning through video world models](https://arxiv.org/abs/2505.12705) | [Project](https://research.nvidia.com/labs/gear/dreamgen/) | [Code](https://github.com/NVIDIA/GR00T-Dreams) |
| [67](#ref-67) | 2026 | ICRA | **Dream2Flow** | [Dream2flow: Bridging video generation and open-world manipulation with 3d object flow](https://doi.org/10.1109/ICRA57385.2026.11697043) | [Project](https://dream2flow.github.io/)                   | [Code](https://github.com/KDharmarajanDev/Dream2Flow) |
| [71](#ref-71) | 2026 | CVPR | **Motus** | [Motus: A unified latent action world model](https://arxiv.org/abs/2512.13030) | [Project](https://motus-robotics.github.io/motus)          | [Code](https://github.com/thu-ml/Motus) |
| [50](#ref-50) | 2025 | Frontiers in Neurorobotics | **FOCUS** | [Focus: object-centric world models for robotic manipulation](https://doi.org/10.3389/fnbot.2025.1585386) | [Project](https://focus-manipulation.github.io/) | [Code](https://github.com/StefanoFerraro/FOCUS) |
| [61](#ref-61) | 2026 | arXiv | **MoWM** | [MoWM: mixture-of-world-models for embodied planning via latent-to-pixel feature modulation](https://arxiv.org/abs/2509.21797) | - | [Code](https://github.com/tsinghua-fib-lab/MoWM) |
| [68](#ref-68) | 2025 | arXiv | **NORA-1.5** | [NORA-1.5: a vision-language-action model trained using world model- and action-based preference rewards](https://arxiv.org/abs/2511.14659v1) | [Project](https://declare-lab.github.io/nora-1.5) | [Code](https://github.com/declare-lab/nora-1.5) |
| [25](#ref-25) | 2025 | arXiv | **WorldVLA** | [Worldvla: towards autoregressive action world model](https://arxiv.org/abs/2506.21539) | - | - |
| [73](#ref-73) | 2026 | arXiv | **LingBot-VA 2.0** | [Native video-action pretraining for generalizable robot control](https://arxiv.org/abs/2607.08639) | - | - |
| [43](#ref-43) | 2026 | IEEE TPAMI (early access) | **SAMPO++** | [Action-Controlled Scale-Wise Flow Matching for Embodied World Models](https://doi.org/10.1109/TPAMI.2026.3727986) | [Project](https://sanmumumu.github.io/SAMPO_plus_plus/) | [Code](https://github.com/SanMumumu/SAMPO_plus_plus) |




<a id="driving"></a>

### Autonomous Driving

Section IV-C.2: driving prediction, occupancy, simulation, adaptation, and action-related systems. Alpamayo-R1 is a reasoning-action system included for context.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [124](#ref-124) | 2023 | arXiv | **UniWorld** | [Uniworld: autonomous driving pre-training via world models](https://arxiv.org/abs/2308.07234) | - | - |
| [10](#ref-10) | 2024 | NeurIPS | **Vista** | [Vista: a generalizable driving world model with high fidelity and versatile controllability](https://arxiv.org/abs/2405.17398) | [Project](https://opendrivelab.com/Vista/) | [Code](https://github.com/OpenDriveLab/Vista) |
| [9](#ref-9) | 2024 | CVPR | **Drive-WM** | [Driving into the future: multiview visual forecasting and planning with world model for autonomous driving](https://arxiv.org/abs/2311.17918) | [Project](https://drive-wm.github.io/) | [Code](https://github.com/BraveGroup/Drive-WM) |
| [123](#ref-123) | 2024 | ICLR | **Copilot4D** | [Copilot4d: Learning unsupervised world models for autonomous driving via discrete diffusion](https://proceedings.iclr.cc/paper_files/paper/2024/file/1d41343cf93afd6456db3d1820ce1a58-Paper-Conference.pdf) | - | - |
| [125](#ref-125) | 2024 | ECCV | **DriveDreamer** | [DriveDreamer: towards real-world-driven world models for autonomous driving](https://mlanthology.org/eccv/2024/wang2024eccv-drivedreamer/) | - | [Code](https://github.com/JeffWang987/DriveDreamer) |
| [81](#ref-81) | 2025 | ICLR | **AdaWM** | [Adawm: Adaptive world model based planning for autonomous driving](https://proceedings.iclr.cc/paper_files/paper/2025/file/d4c745dcbaf8ef0d7e145754e31b1516-Paper-Conference.pdf) | - | - |
| [128](#ref-128) | 2025 | arXiv | **Alpamayo-R1** | [Alpamayo-r1: bridging reasoning and action prediction for generalizable autonomous driving in the long tail](https://arxiv.org/abs/2511.00088) | - | - |
| [129](#ref-129) | 2026 | arXiv | **NVIDIA OmniDreams** | [Nvidia omnidreams: Real-time generative world model for closed-loop autonomous vehicle simulation](https://arxiv.org/abs/2606.03159) | - | - |
| [130](#ref-130) | 2026 | Report / preprint | **Waymo World Model** | [The waymo world model: A new frontier for autonomous driving simulation](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation/) | - | - |
| [131](#ref-131) | 2026 | arXiv | **Xiaomi Auto World Model** | [Xiaomi auto world model: A joint world model integrating reconstruction and generation for autonomous driving](https://arxiv.org/abs/2605.18137) | - | - |
| [33](#ref-33) | 2023 | CVPR | **UniSim (Sensor Simulation)** | Unisim: a neural closed-loop sensor simulator | - | - |
| [119](#ref-119) | 2023 | arXiv | **GAIA-1** | [GAIA-1: A generative world model for autonomous driving](https://arxiv.org/abs/2309.17080) | - | - |
| [120](#ref-120) | 2025 | CVPR | **SceneDiffuser++** | [Scenediffuser++: city-scale traffic simulation via a generative world model](https://openaccess.thecvf.com/content/CVPR2025/html/Tan_SceneDiffuser_City-Scale_Traffic_Simulation_via_a_Generative_World_Model_CVPR_2025_paper.html) | - | - |
| [121](#ref-121) | 2025 | CVPR | **GaussianWorld** | [Gaussianworld: gaussian world model for streaming 3d occupancy prediction](https://arxiv.org/abs/2412.10373) | - | [Code](https://github.com/zuosc19/GaussianWorld) |
| [122](#ref-122) | 2024 | ECCV | **OccWorld** | [Occworld: learning a 3d occupancy world model for autonomous driving](https://arxiv.org/abs/2311.16038) | [Project](https://wzzheng.net/OccWorld/) | [Code](https://github.com/wzzheng/OccWorld) |
| [126](#ref-126) | 2025 | ICLR | **LAW** | [Enhancing end-to-end autonomous driving with latent world model](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d019-Abstract-Conference.html) | - | [Code](https://github.com/BraveGroup/LAW) |
| [127](#ref-127) | 2026 | IEEE TPAMI (early access) | **Hermes++** | [Hermes++: Toward a Unified Driving World Model for 3D Scene Understanding and Generation](https://doi.org/10.1109/TPAMI.2026.3735606) | - | [Code](https://github.com/H-EmbodVis/HERMESV2) |




<a id="virtual"></a>

### Virtual Simulation and Interaction

Section IV-C.3: interactive visual environments and agents trained with learned dynamics.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [147](#ref-147) | 2020 | ICLR | **SimPLe** | [Model-Based Reinforcement Learning for Atari](https://arxiv.org/abs/1903.00374) | - | - |
| [51](#ref-51) | 2023 | ICLR | **IRIS** | [Transformers are Sample-Efficient World Models](https://openreview.net/forum?id=vhFu1Acb0xb) | - | [Code](https://github.com/eloialonso/iris) |
| [31](#ref-31) | 2024 | Report / preprint | **Genie 2** | [Genie 2: A large-scale foundation world model](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/) | - | Not confirmed |
| [36](#ref-36) | 2024 | NeurIPS | **DIAMOND** | [Diffusion for world modeling: Visual details matter in Atari](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html) | - | [Code](https://github.com/eloialonso/diamond) |
| [37](#ref-37) | 2024 | NeurIPS | **iVideoGPT** | [iVideoGPT: interactive VideoGPTs are scalable world models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7dbb5bfab324e3b86af9bd0df15498dd-Abstract-Conference.html) | - | [Code](https://github.com/thuml/iVideoGPT) |
| [11](#ref-11) | 2024 | ICML | **Genie** | [Genie: generative interactive environments](https://proceedings.mlr.press/v235/bruce24a.html) | - | Not confirmed |
| [143](#ref-143) | 2024 | Report / preprint | **Oasis** | [Oasis: a universe in a transformer](https://oasis-model.github.io/) | [Project](https://oasis-model.github.io/) | [Code](https://github.com/etched-ai/open-oasis) |
| [30](#ref-30) | 2025 | NeurIPS | **Interactive Video World Models** | [Learning world models for interactive video generation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e32310c3acb058d563a6a9e54d0e9000-Abstract-Conference.html) | - | [Code](https://github.com/yeyutaihan/vrag) |
| [12](#ref-12) | 2025 | ICML | **AdaWorld** | [AdaWorld: learning adaptable world models with latent actions](https://proceedings.mlr.press/v267/gao25u.html) | [Project](https://adaptable-world-model.github.io/) | [Code](https://github.com/Little-Podi/AdaWorld) |
| [53](#ref-53) | 2025 | ICLR | **TWISTER** | [Learning transformer-based world models with contrastive predictive coding](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html) | - | [Code](https://github.com/burchim/TWISTER) |
| [54](#ref-54) | 2025 | ICLR | **Drama** | [Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html) | - | [Code](https://github.com/realwenlongwang/Drama) |
| [142](#ref-142) | 2025 | ICLR | **GameNGen** | [Diffusion models are real-time game engines](https://arxiv.org/abs/2408.14837) | - | - |
| [145](#ref-145) | 2025 | Report / preprint | **Genie 3** | [Genie 3: a new frontier for world models](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) | - | - |
| [32](#ref-32) | 2026 | arXiv | **Infinite Worlds** | [Infinite worlds with versatile interactions](https://arxiv.org/abs/2607.07534) | [Project](https://technology.robbyant.com/lingbot-world-v2) | [Code](https://github.com/Robbyant/lingbot-world-v2) |
| [144](#ref-144) | 2026 | arXiv | **Simulus (formerly M³)** | [Simulus: Combining Improvements in Sample-Efficient World Model Agents](https://arxiv.org/abs/2502.11537) | - | [Code](https://github.com/leor-c/Simulus) |
| [146](#ref-146) | 2026 | arXiv | **HY-World 2.0** | [Hy-world 2.0: a multi-modal world model for reconstructing, generating, and simulating 3d worlds](https://arxiv.org/abs/2604.14268) | - | - |

<a id="industrial-systems"></a>

## Industrial Systems and Products

Section IV-D links world-model functions and action interfaces to roles in simulation, synthetic data generation, policy learning, control, and evaluation. The table describes intended system roles rather than independently validated deployment performance.

Section IV-D summarizes representative systems released by industrial laboratories. These entries reuse works catalogued above and distinguish their world-model function, action interface, and deployment-oriented role.

| Ref. | System | Category | World-model function | Action interface | Deployment-oriented role |
| --- | --- | --- | --- | --- | --- |
| [100](#ref-100) | **Cosmos 3** | Foundation platform | Multimodal world understanding and controllable generation | Text, video, and control conditions | Synthetic data and reusable simulation infrastructure |
| [101](#ref-101) | **Qwen-RobotWorld** | Foundation model | Language-conditioned embodied video generation | Language instructions and embodied actions | Robot-data generation and action-conditioned simulation |
| [102](#ref-102) | **Xiaomi-Robotics-U0** | Foundation model | Multi-view, embodiment-consistent scene synthesis | Robot embodiment and control conditions | Scalable data generation for robotic learning |
| [152](#ref-152) | **GR00T N1.5** | Robotics system | Downstream policy component in a physical-AI model ecosystem | Humanoid robot actions | Generalist humanoid control and policy development |
| [98](#ref-98) | **Kairos 3.1** | World-action model | Multimodal prediction with regret-aware action generation | Robot actions and multimodal feedback | Adaptive embodied decision-making |
| [111](#ref-111) | **WorldScape Policy 2.0** | Robotic manipulation | Visual prediction, action generation, and reasoning-augmented memory | Manipulation actions | Long-horizon policy execution |
| [72](#ref-72) | **LingBot-VA** | Robotic manipulation | Joint autoregressive prediction of future video and actions | Robot action sequences | Closed-loop robot control |
| [128](#ref-128) | **Alpamayo-R1** | Autonomous driving | Causal reasoning coupled with trajectory prediction | Meta-actions and trajectories | Interpretable driving decision-making |
| [129](#ref-129) | **OmniDreams with AlpaSim** | Autonomous driving | Action-conditioned future sensor simulation | Simulator states and driving actions | Closed-loop policy training and evaluation |
| [130](#ref-130) | **Waymo World Model** | Autonomous driving | Transformation of recorded events into interactive scenarios | Controllable driving scenarios | Rare-event simulation and policy evaluation |
| [131](#ref-131) | **Xiaomi Auto World Model** | Autonomous driving | Joint 3D reconstruction and causal video generation | Driving actions and scene conditions | Geometrically consistent online simulation |

<a id="datasets"></a>

## Datasets and Benchmarks

Training data, policy benchmarks, and world-model evaluation suites are listed separately by use. Human-video datasets do not necessarily provide executable robot actions. Policy benchmarks are useful for downstream evaluation but are not automatically world-model fidelity benchmarks.

<a id="human-data"></a>

### Egocentric Human Data

| Ref.          | Resource              | Type / Content                                     | Use in the Survey                                 | Paper / Report                                            | Data / Toolkit                                                                                                           |
| ------------- | --------------------- | -------------------------------------------------- | ------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [90](#ref-90) | **Ego4D**             | Egocentric video and activity annotations          | Human activity and visual pretraining             | [Source](https://arxiv.org/abs/2110.07058)                | [Access](https://ego4d-data.org/)                                                                                        |
| [91](#ref-91) | **EgoDex**            | Egocentric video with hand/head motion supervision | Dexterous manipulation learning                   | [Source](https://arxiv.org/abs/2505.11709)                | [Access](https://github.com/apple-aiml-research/ml-egodex)                                                               |
| [92](#ref-92) | **EPIC-KITCHENS-100** | Egocentric kitchen activities                      | Action recognition and anticipation               | [Source](https://doi.org/10.1007/s11263-021-01531-2)      | [Annotations](https://github.com/epic-kitchens/epic-kitchens-100-annotations) / [Data](https://epic-kitchens.github.io/) |
| [93](#ref-93) | **Ego-Exo4D**         | Synchronized first- and third-person views         | Cross-view understanding of skilled activity      | [Source](https://arxiv.org/abs/2311.18259)                | [Access](https://ego-exo4d-data.org/)                                                                                    |
| [94](#ref-94) | **HOI4D**             | 4D egocentric human-object interaction             | Geometry and manipulation-related interaction     | [Source](https://arxiv.org/abs/2203.01577)                | [Access](https://hoi4d.github.io/)                                                                                       |
| [95](#ref-95) | **Xperience-10M**     | Human experience data                              | Embodied learning; refer to release documentation | [Source](https://ropedia.com/blog/20260316_xperience_10m) | [Data](https://huggingface.co/datasets/ropedia-ai/xperience-10m)                                                         |
| [96](#ref-96) | **EgoLive**           | Real-world egocentric tasks                        | Human-task video pretraining                      | [Source](https://arxiv.org/abs/2604.23570)                | -                                                                                                                        |
| [97](#ref-97) | **EgoLife**           | Long-duration multimodal daily-life recordings     | Long-context understanding and memory             | [Source](https://arxiv.org/abs/2503.03803)                | [Access](https://egolife-ai.github.io/)                                                                                  |

<a id="robot-data"></a>

### Robot Data and Embodied Benchmarks

| Ref. | Resource | Type / Content | Use in the Survey | Paper / Report | Data / Toolkit |
| --- | --- | --- | --- | --- | --- |
| [112](#ref-112) | **WorldArena** | World-model benchmark | Perception and functional utility | [Source](https://www.sciencedirect.com/science/article/pii/S2666651026000136) / [arXiv](https://arxiv.org/abs/2602.08971) | [Code](https://github.com/tsinghua-fib-lab/WorldArena) / [Data](https://huggingface.co/datasets/WorldArena/WorldArena_Robotwin2.0) |
| [113](#ref-113) | **WorldArena 2.0** | Multimodal and interactive WM benchmark | Visuotactile evaluation, online RL, sim-to-real | [Source](https://arxiv.org/abs/2605.17912) | [Access](https://huggingface.co/datasets/WorldArena/WorldArena2.0/tree/main) |
| [114](#ref-114) | **RoboChallenge** | Real-robot policy benchmark | Embodied-policy evaluation | [Source](https://arxiv.org/abs/2510.17950) | [Evaluation examples](https://github.com/RoboChallenge/RoboChallengeInference) |
| [115](#ref-115) | **RoboCasa365** | Simulation framework and demonstrations | Generalist robot training and evaluation | [Source](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) | [Access](https://github.com/robocasa/robocasa) |
| [116](#ref-116) | **LIBERO-Plus** | VLA robustness benchmark | Perturbed observation, instruction, and environment conditions | [Source](https://www.openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) / [arXiv](https://arxiv.org/abs/2510.13626) | [Access](https://github.com/sylvestf/LIBERO-plus) |
| [117](#ref-117) | **RoboTwin 2.0** | Bimanual simulator, data generator, benchmark | Domain randomization and manipulation | [Source](https://arxiv.org/abs/2506.18088) | [Access](https://robotwin-platform.github.io/) |
| [65](#ref-65) | **MoSim** | Physical motion data and learned simulator | State prediction and model-based RL | [Source](https://arxiv.org/abs/2504.07095) | [Access](https://huggingface.co/datasets/wujiss1/MoSim_Dataset) |

<a id="driving-data"></a>

### Autonomous Driving Data and Benchmarks

| Ref. | Resource | Type / Content | Use in the Survey | Paper / Report | Data / Toolkit |
| --- | --- | --- | --- | --- | --- |
| [132](#ref-132) | **nuScenes** | Multimodal driving dataset | Perception and future-scene modeling | [Source](https://arxiv.org/abs/1903.11027) | [Access](https://www.nuscenes.org/) |
| [133](#ref-133) | **Waymo Open Motion Dataset** | Interactive motion dataset | Multi-agent trajectory forecasting | [Source](https://arxiv.org/abs/2104.10133) | [Access](https://waymo.com/open/) |
| [140](#ref-140) | **nuPlan** | Closed-loop planning dataset and toolkit | Planning and simulation | [Source](https://arxiv.org/abs/2106.11810) | [Access](https://github.com/NVlabs/nuplan-devkit) |
| [141](#ref-141) | **LingoQA** | Driving video question answering | Language-grounded driving understanding | [Source](https://arxiv.org/abs/2312.14115) | [Access](https://github.com/wayveai/LingoQA) |
| [139](#ref-139) | **CARLA Leaderboard 2.0** | Closed-loop driving leaderboard | Driving score, infractions, route completion | [Source](https://leaderboard.carla.org/evaluation_v2_0/) | [Access](https://leaderboard.carla.org/evaluation_v2_0/) |
| [136](#ref-136) | **DrivingGen** | Generative driving-video benchmark | Visual quality, temporal consistency, trajectory alignment | [Source](https://arxiv.org/abs/2601.01528) | [Access](https://drivinggen-bench.github.io/) |
| [137](#ref-137) | **WorldLens** | Driving world-model evaluation suite | Generation, reconstruction, action following, downstream utility, human preference | [Source](https://arxiv.org/abs/2512.10958) | [Access](https://github.com/worldbench/WorldLens) |
| [134](#ref-134) | **Occ3D** | 3D occupancy dataset and benchmark | Occupancy estimation; not direct action-conditioned simulation evaluation | [Source](https://arxiv.org/abs/2304.14365) | [Access](https://tsinghua-mars-lab.github.io/Occ3D/) |
| [135](#ref-135) | **UniOcc** | Unified occupancy prediction and forecasting benchmark | Occupancy, flow, and cooperative forecasting | [Source](https://uniocc.github.io/) | [Access](https://uniocc.github.io/) |
| [138](#ref-138) | **CARLA Simulator** | Open urban driving simulator | Simulation infrastructure for training and closed-loop evaluation | [Source](https://proceedings.mlr.press/v78/dosovitskiy17a.html) | - |


<a id="wm-benchmarks"></a>

### General World-Model and Interactive Benchmarks

| Ref. | Resource | Type / Content | Use in the Survey | Paper / Report | Data / Toolkit |
| --- | --- | --- | --- | --- | --- |
| [55](#ref-55) | **4DWorldBench** | 3D/4D generation benchmark | Visual quality, alignment, physical realism, consistency | [Source](https://arxiv.org/abs/2511.19836) | [Project](https://yeppp27.github.io/4DWorldBench.github.io/) / [Code](https://github.com/yeppp27/4dworldbench_code) |
| [118](#ref-118) | **WorldModelBench** | Video world-model benchmark | Instruction following, common sense, physical adherence | [Source](https://arxiv.org/abs/2502.20694) | [Access](https://github.com/WorldModelBench-Team/WorldModelBench) |
| [148](#ref-148) | **iWorld-Bench** | Interactive world-model benchmark | Action-conditioned interaction and task performance | [Source](https://proceedings.mlr.press/v306/fang26l.html) | [Access](https://huggingface.co/datasets/EmbodiedCity/iWorld-Bench-Dataset) |
| [149](#ref-149) | **WorldRoamBench** | Open-world interactive benchmark | Long-horizon stability | [Source](https://arxiv.org/abs/2606.31672) | [Project](https://worldroam.amap.com/) |
| [150](#ref-150) | **PlayWorld** | Agent-player benchmark | Long-horizon objectives | [Source](https://arxiv.org/abs/2608.13552) | [Access](https://github.com/hku-sail/PlayWorld) |
| [151](#ref-151) | **Craftax** | Open-ended RL environment | Exploration, progression, and control | [Source](https://proceedings.mlr.press/v235/matthews24a.html) | [Access](https://github.com/MichaelTMatthews/Craftax) |

<a id="checkpoints"></a>

## Model Checkpoints

These are selected, confirmed checkpoint entry points. Use the official repository to match architecture, preprocessing, task split, and action normalization. A base video encoder is not interchangeable with an action-conditioned planner or a robot policy.

| Ref. | Model | Checkpoint Entry | Code | Selection Note |
| --- | --- | --- | --- | --- |
| [24](#ref-24) | **V-JEPA 2 / V-JEPA 2-AC** | [Encoder weights](https://huggingface.co/collections/facebook/v-jepa-2) / [2-AC weights](https://github.com/facebookresearch/vjepa2#v-jepa-2-ac) | [Code](https://github.com/facebookresearch/vjepa2) | The HF collection lists encoders/classification models; use the separate official 2-AC entry for the action-conditioned checkpoint. |
| [12](#ref-12) | **AdaWorld** | [Weights](https://huggingface.co/Little-Podi/AdaWorld) | [Code](https://github.com/Little-Podi/AdaWorld) | Latent-action world-model checkpoint. |
| [47](#ref-47) | **TD-MPC2** | [Weights](https://www.tdmpc2.com/models) | [Code](https://github.com/nicklashansen/tdmpc2) | Official single-task and multi-task model catalogue. |
| [69](#ref-69) | **RynnVLA-002** | [Weights](https://huggingface.co/Alibaba-DAMO-Academy/RynnVLA-002/tree/main/World_model_512/libero_goal) | [Code](https://github.com/alibaba-damo-academy/RynnVLA-002) | Linked entry is the world model for LIBERO-Goal; the same release also contains VLA and joint models. |
| [72](#ref-72) | **LingBot-VA** | [Weights](https://huggingface.co/robbyant/lingbot-va-base) | [Code](https://github.com/Robbyant/lingbot-va) | Base checkpoint; task-specific post-training weights are separate. |
| [78](#ref-78) | **Fast-WAM** | [Weights](https://huggingface.co/yuanty/fastwam) | [Code](https://github.com/yuantianyuan01/FastWAM) | Released checkpoints and normalization statistics; variants have different inference interfaces. |
| [80](#ref-80) | **Motus2** | [Stage 1 weights](https://huggingface.co/motus-robotics/Motus2_stage1) | [Code](https://github.com/shengshu-ai/Motus2) | The November 2026 release includes the Stage 1 checkpoint and code for video pretraining, video-action pretraining, supervised fine-tuning, and memory training/inference; MBRL and tactile components remain on the release roadmap. |
| [143](#ref-143) | **Oasis** | [Weights](https://huggingface.co/Etched/oasis-500m) | [Code](https://github.com/etched-ai/open-oasis) | Released 500M checkpoint; separate from the larger hosted demonstration. |
| [84](#ref-84) | **WoVR** | [Weights](https://huggingface.co/collections/RLinf/wovr) | - | The supplied Hugging Face URL is a collection of WoVR model checkpoints, not a source-code repository. |

**Pending release:** the [InternW0-Δ project page](https://internrobotics.github.io/InternW0-Delta/) lists its code and checkpoints as forthcoming on the check date. Other models may provide weights through their repositories; the table above is a selected index rather than an exhaustive availability claim.


### Additional Verified Resources (October 24, 2026)

| Work | Weights | Data / Toolkit |
| --- | --- | --- |
| JEPA-WMs | [Weights](https://github.com/facebookresearch/jepa-wms#-pretrained-models) | [Data / Toolkit](https://github.com/facebookresearch/jepa-wms) |
| AdaJEPA | [Weights](https://github.com/agentic-learning-ai-lab/adajepa#released-checkpoints-and-eval-data) | [Data / Toolkit](https://github.com/agentic-learning-ai-lab/adajepa#released-checkpoints-and-eval-data) |
| LeWorldModel | [Weights](https://huggingface.co/collections/quentinll/lewm) | [Data / Toolkit](https://huggingface.co/collections/quentinll/lewm) |
| Motus | [Stage 2 weights](https://huggingface.co/motus-robotics/Motus) | [Demo data](https://huggingface.co/datasets/motus-robotics/DatasetDemo) |


<a id="action-representations"></a>

## Action Representations

This cross-index follows the survey's complementary representation axis. A language instruction can specify a goal rather than an executable control; latent actions and robot actuator commands should likewise be distinguished.

| Representation                  | Typical Interface                                                         | Representative References                                                 |
| ------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Discrete actions                | Game buttons or finite control commands                                   | Genie [11](#ref-11), IRIS [51](#ref-51), DIAMOND [36](#ref-36) |
| Continuous controls             | Joint, end-effector, or other actuator-related controls                   | PlaNet [2](#ref-2), TD-MPC2 [47](#ref-47), DayDreamer [46](#ref-46) |
| Trajectories and waypoints      | Planned paths, subgoals, or control sequences                             | PIVOT-R [27](#ref-27), Vista [10](#ref-10), Drive-WM [9](#ref-9) |
| Language-conditioned interfaces | Task or goal instructions that condition prediction or action generation  | UniSim [28](#ref-28), RynnVLA-002 [69](#ref-69), OpenWAM [74](#ref-74) |
| Latent actions                  | Learned transition variables inferred from observations                   | Genie [11](#ref-11), AdaWorld [12](#ref-12) |
| Joint and agent-indexed actions | Concurrent interventions and agent-specific action streams                | Khora [85](#ref-85), Gamma-World [86](#ref-86) |
| Plans and interaction latents   | Coordination-relevant future behavior or compressed local representations | Communicating Plans, Not Percepts [15](#ref-15), SeqWM [13](#ref-13), DMAWM [14](#ref-14), IWoL [88](#ref-88) |

<a id="challenges"></a>

## Challenges and Future Directions

Section V connects four challenges to reliable downstream task execution:

| Challenge | Implication for downstream use |
| --- | --- |
| Efficient and physically grounded interaction | Assess end-to-end decision latency and feasible control, not generation throughput alone. |
| Generalization and interpretability | Test transfer across tasks and embodiments and examine whether predictive knowledge actually informs actions. |
| Uncertainty, safety, and recovery | Evaluate calibrated uncertainty, hazardous actions, rare failures, and recovery alongside average success. |
| Multi-agent world modeling | Assess joint task performance under changing populations, communication constraints, and inconsistent beliefs or plans. |

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [156](#ref-156) | 2026 | arXiv | **XeWorld** | [Xeworld: can actionconditioned world models generalize to unseen robot embodiments?](https://arxiv.org/abs/2608.05799) | - | - |
| [154](#ref-154) | 2026 | CVPR | **RehearseVLA** | [Rehearsevla: simulated post-training for vlas with physically-consistent world model](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_RehearseVLA_Simulated_Post-Training_for_VLAs_with_Physically-Consistent_World_Model_CVPR_2026_paper.html) | - | - |
| [155](#ref-155) | 2026 | arXiv | **WorldSample** | [Worldsample: closed-loop real-robot rl with world modelling](https://arxiv.org/abs/2607.02431v1) | - | - |
| [157](#ref-157) | 2026 | arXiv | **Embodied AI Safety Survey** | [Safety in embodied ai: a survey of risks, attacks, and defenses](https://arxiv.org/abs/2605.02900) | - | - |
| [62](#ref-62) | 2026 | arXiv | **Planning Limits of Latent World Models** | [The planning limits of latent world models](https://arxiv.org/abs/2609.39235) | - | - |
| [153](#ref-153) | 2024 | CVPR | **NeRF2Physics** | [Physical Property Understanding from Language-Embedded Feature Fields](https://openaccess.thecvf.com/content/CVPR2024/html/Zhai_Physical_Property_Understanding_from_Language-Embedded_Feature_Fields_CVPR_2024_paper.html) | [Project](https://ajzhai.github.io/NeRF2Physics/) | [Code](https://github.com/ajzhai/NeRF2Physics) |
| [56](#ref-56) | 2026 | IEEE TPAMI | **Causally-Inspired Evolving World Model (VLN-CE)** | [Toward a Causally-Inspired Evolving World Model for Vision-and-Language Navigation in Continuous Environments](https://doi.org/10.1109/TPAMI.2026.3728426) | - | - |




<a id="reference-index"></a>

## Reference Index

All **157 entries** follow the numbering in `versefinal`. The three action functions are non-exclusive, so a reference may appear in multiple section tables.

<a id="ref-1"></a>

**[1] Driving World Models Survey** (2024, IEEE T-IV). [World models for autonomous driving: An initial survey](https://arxiv.org/abs/2403.02622).

<a id="ref-2"></a>

**[2] PlaNet** (2019, ICML). [Learning latent dynamics for planning from pixels](https://proceedings.mlr.press/v97/hafner19a.html).

<a id="ref-3"></a>

**[3] Dyna** (1991, SIGART Bulletin). [Dyna, an integrated architecture for learning, planning, and reacting](https://doi.org/10.1145/122344.122377).

<a id="ref-4"></a>

**[4] MuZero** (2020, Nature). [Mastering Atari, Go, chess and shogi by planning with a learned model](https://www.nature.com/articles/s41586-020-03051-4).

<a id="ref-5"></a>

**[5] World Models** (2018, NeurIPS). [Recurrent world models facilitate policy evolution](https://arxiv.org/abs/1803.10122).

<a id="ref-6"></a>

**[6] OpenVLA** (2024, CoRL). [Openvla: An open-source vision-language-action model](https://proceedings.mlr.press/v270/kim25c.html).

<a id="ref-7"></a>

**[7] World Action Models Survey** (2026, arXiv). [World action models: A survey](https://arxiv.org/abs/2606.20781).

<a id="ref-8"></a>

**[8] RT-2** (2023, CoRL). [RT-2: Vision-language-action models transfer web knowledge to robotic control](https://proceedings.mlr.press/v229/zitkovich23a.html).

<a id="ref-9"></a>

**[9] Drive-WM** (2024, CVPR). [Driving into the future: multiview visual forecasting and planning with world model for autonomous driving](https://arxiv.org/abs/2311.17918).

<a id="ref-10"></a>

**[10] Vista** (2024, NeurIPS). [Vista: a generalizable driving world model with high fidelity and versatile controllability](https://arxiv.org/abs/2405.17398).

<a id="ref-11"></a>

**[11] Genie** (2024, ICML). [Genie: generative interactive environments](https://proceedings.mlr.press/v235/bruce24a.html).

<a id="ref-12"></a>

**[12] AdaWorld** (2025, ICML). [AdaWorld: learning adaptable world models with latent actions](https://proceedings.mlr.press/v267/gao25u.html).

<a id="ref-13"></a>

**[13] SeqWM** (2026, ICLR). [Empowering multi-robot cooperation via sequential world models](https://proceedings.iclr.cc/paper_files/paper/2026/file/16415eed5a0a121bfce79924db05d3fe-Paper-Conference.pdf).

<a id="ref-14"></a>

**[14] DMAWM** (2026, ICML). [Learning disentangled Multi-Agent world model for decentralized control](https://proceedings.mlr.press/v306/xue26e.html).

<a id="ref-15"></a>

**[15] Communicating Plans, Not Percepts** (2025, Report / preprint). [Communicating plans, not percepts: Scalable Multi-Agent coordination with embodied world models](https://openreview.net/forum?id=yKmzcP83II).

<a id="ref-16"></a>

**[16] Comprehensive WM Survey** (2025, ACM CSUR). [Understanding world or predicting future? a comprehensive survey of world models](https://doi.org/10.1145/3746449).

<a id="ref-17"></a>

**[17] Learning to Model the World** (2026, TechRxiv). [Learning to model the world: A survey of world models in artificial intelligence](https://www.techrxiv.org/doi/abs/10.36227/techrxiv.177274570.09578608/v1).

<a id="ref-18"></a>

**[18] Multimodal Generative Models Survey** (2026, IEEE TPAMI). [Simulating the real world: A unified survey of multimodal generative models](https://arxiv.org/abs/2503.04641).

<a id="ref-19"></a>

**[19] World Models Like a Child** (2025, arXiv). [World models in artificial intelligence: Sensing, learning, and reasoning like a child](https://arxiv.org/abs/2503.15168).

<a id="ref-20"></a>

**[20] Specialist to Generalist Survey** (2026, TechRxiv). [From specialist to generalist: A comprehensive survey on world models](https://doi.org/10.36227/techrxiv.176800434.49068726/v2).

<a id="ref-21"></a>

**[21] World Models for VLA Agents** (2026, TechRxiv). [Towards generalist embodied ai: a survey on world models for vla agents](https://www.techrxiv.org/doi/abs/10.36227/techrxiv.176948355.54623875/v1).

<a id="ref-22"></a>

**[22] Sora Technical Report** (2024, Technical report). [Video generation models as world simulators](https://openai.com/index/video-generation-models-as-world-simulators/).

<a id="ref-23"></a>

**[23] Dreamer** (2020, ICLR). [Dream to control: Learning behaviors by latent imagination](https://openreview.net/forum?id=S1lOTC4tDS).

<a id="ref-24"></a>

**[24] V-JEPA 2 / V-JEPA 2-AC** (2025, arXiv). [V-JEPA 2: self-supervised video models enable understanding, prediction and planning](https://arxiv.org/abs/2506.09985v1).

<a id="ref-25"></a>

**[25] WorldVLA** (2025, arXiv). [Worldvla: towards autoregressive action world model](https://arxiv.org/abs/2506.21539).

<a id="ref-26"></a>

**[26] DreamX-Phi 1.0** (2026, arXiv). [DreamX-Phi 1.0: action-conditioned video world model for robotic manipulation](https://arxiv.org/abs/2608.13489).

<a id="ref-27"></a>

**[27] PIVOT-R** (2024, NeurIPS). [Pivot-r: primitive-driven waypoint-aware world model for robotic manipulation](https://proceedings.neurips.cc/paper_files/paper/2024/file/6164b6e5352c139e9ddc1a98c09e4e4a-Paper-Conference.pdf).

<a id="ref-28"></a>

**[28] UniSim** (2024, ICLR). [Learning interactive real-world simulators](https://proceedings.iclr.cc/paper_files/paper/2024/hash/c4d66eae503694424123b93ac0fbaf17-Abstract-Conference.html).

<a id="ref-29"></a>

**[29] GWM** (2025, ICCV). [GWM: towards scalable Gaussian world models for robotic manipulation](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_GWM_Towards_Scalable_Gaussian_World_Models_for_Robotic_Manipulation_ICCV_2025_paper.html).

<a id="ref-30"></a>

**[30] Interactive Video World Models** (2025, NeurIPS). [Learning world models for interactive video generation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e32310c3acb058d563a6a9e54d0e9000-Abstract-Conference.html).

<a id="ref-31"></a>

**[31] Genie 2** (2024, Report / preprint). [Genie 2: A large-scale foundation world model](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/).

<a id="ref-32"></a>

**[32] Infinite Worlds** (2026, arXiv). [Infinite worlds with versatile interactions](https://arxiv.org/abs/2607.07534).

<a id="ref-33"></a>

**[33] UniSim (Sensor Simulation)** (2023, CVPR). Unisim: a neural closed-loop sensor simulator.

<a id="ref-34"></a>

**[34] CausalWM** (2026, arXiv). [CausalWM: causal chain-of-thought reasoning for embodied world model](https://arxiv.org/abs/2609.23184).

<a id="ref-35"></a>

**[35] Cosmos** (2025, arXiv). [Cosmos world foundation model platform for physical AI](https://arxiv.org/abs/2501.03575v1).

<a id="ref-36"></a>

**[36] DIAMOND** (2024, NeurIPS). [Diffusion for world modeling: Visual details matter in Atari](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html).

<a id="ref-37"></a>

**[37] iVideoGPT** (2024, NeurIPS). [iVideoGPT: interactive VideoGPTs are scalable world models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7dbb5bfab324e3b86af9bd0df15498dd-Abstract-Conference.html).

<a id="ref-38"></a>

**[38] SAMPO** (2025, NeurIPS). [SAMPO: scale-wise autoregression with motion prompt for generative world models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/829609778426c334d005d5ab235c2301-Abstract-Conference.html).

<a id="ref-39"></a>

**[39] DeepVerse** (2025, arXiv). [DeepVerse: 4D autoregressive video generation as a world model](https://arxiv.org/abs/2506.01103v1).

<a id="ref-40"></a>

**[40] VerseCrafter** (2026, CVPR). [VerseCrafter: Dynamic realistic video world model with 4D geometric control](https://arxiv.org/abs/2601.05138).

<a id="ref-41"></a>

**[41] Transferable Dynamics Priors** (2026, ECCV). [Learning transferable dynamics priors from action to world modeling](https://arxiv.org/abs/2606.29501).

<a id="ref-42"></a>

**[42] RynnWorld-Teleop** (2026, arXiv). [RynnWorld-Teleop: an action-conditioned world model for digital teleoperation](https://arxiv.org/abs/2607.06558).

<a id="ref-43"></a>

**[43] SAMPO++** (2026, IEEE TPAMI). [Action-Controlled Scale-Wise Flow Matching for Embodied World Models](https://doi.org/10.1109/TPAMI.2026.3727986). Early access, 2026-08-26. DOI: 10.1109/TPAMI.2026.3727986.

<a id="ref-44"></a>

**[44] DreamerV2** (2021, ICLR). [Mastering atari with discrete world models](https://openreview.net/forum?id=0oabwyZbOu).

<a id="ref-45"></a>

**[45] DreamerV3** (2025, Nature). [Mastering diverse control tasks through world models](https://www.nature.com/articles/s41586-025-08744-2).

<a id="ref-46"></a>

**[46] DayDreamer** (2023, CoRL). [DayDreamer: world models for physical robot learning](https://proceedings.mlr.press/v205/wu23c.html).

<a id="ref-47"></a>

**[47] TD-MPC2** (2024, ICLR). [TD-MPC2: scalable, robust world models for continuous control](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html).

<a id="ref-48"></a>

**[48] DINO-WM** (2025, ICML). [DINO-WM: world models on pre-trained visual features enable zero-shot planning](https://proceedings.mlr.press/v267/zhou25t.html).

<a id="ref-49"></a>

**[49] SOLD** (2025, ICML). [SOLD: slot object-centric latent dynamics models for relational manipulation learning from pixels](https://proceedings.mlr.press/v267/mosbach25a.html).

<a id="ref-50"></a>

**[50] FOCUS** (2025, Frontiers in Neurorobotics). [Focus: object-centric world models for robotic manipulation](https://doi.org/10.3389/fnbot.2025.1585386).

<a id="ref-51"></a>

**[51] IRIS** (2023, ICLR). [Transformers are sampleefficient world models](https://openreview.net/forum?id=vhFu1Acb0xb).

<a id="ref-52"></a>

**[52] STORM** (2023, NeurIPS). [STORM: efficient stochastic transformer based world models for reinforcement learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/5647763d4245b23e6a1cb0a8947b38c9-Abstract.html).

<a id="ref-53"></a>

**[53] TWISTER** (2025, ICLR). [Learning transformer-based world models with contrastive predictive coding](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html).

<a id="ref-54"></a>

**[54] Drama** (2025, ICLR). [Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html).

<a id="ref-55"></a>

**[55] 4DWorldBench** (2026, CVPR). [4DWorldBench: a comprehensive evaluation framework for 3D/4D world generation models](https://arxiv.org/abs/2511.19836).

<a id="ref-56"></a>

**[56] Causally-Inspired Evolving World Model (VLN-CE)** (2026, IEEE TPAMI). [Toward a Causally-Inspired Evolving World Model for Vision-and-Language Navigation in Continuous Environments](https://doi.org/10.1109/TPAMI.2026.3728426). Vol. 48, no. 11, pp. 15648-15664. DOI: 10.1109/TPAMI.2026.3728426.

<a id="ref-57"></a>

**[57] TD-MPC** (2022, ICML). [Temporal difference learning for model predictive control](https://proceedings.mlr.press/v162/hansen22a.html).

<a id="ref-58"></a>

**[58] JEPA-WMs** (2026, TMLR). [What drives success in physical planning with Joint-Embedding predictive world models?](https://arxiv.org/abs/2512.24497).

<a id="ref-59"></a>

**[59] AdaJEPA** (2026, arXiv). [AdaJEPA: An adaptive latent world model](https://arxiv.org/abs/2606.32026).

<a id="ref-60"></a>

**[60] LeWorldModel** (2026, arXiv). [LeWorldModel: stable end-to-end joint-embedding predictive architecture from pixels](https://arxiv.org/abs/2603.19312).

<a id="ref-61"></a>

**[61] MoWM** (2026, arXiv). [MoWM: mixture-of-world-models for embodied planning via latent-to-pixel feature modulation](https://arxiv.org/abs/2509.21797).

<a id="ref-62"></a>

**[62] Planning Limits of Latent World Models** (2026, arXiv). [The planning limits of latent world models](https://arxiv.org/abs/2609.39235).

<a id="ref-63"></a>

**[63] Iso-Dream++** (2024, IEEE TPAMI). [Model-based reinforcement learning with isolated imaginations](https://doi.org/10.1109/TPAMI.2023.3335263).

<a id="ref-64"></a>

**[64] WMPO** (2025, arXiv). [WMPO: world model-based policy optimization for vision-language-action models](https://arxiv.org/abs/2511.09515).

<a id="ref-65"></a>

**[65] MoSim** (2025, CVPR). [Neural motion simulator pushing the limit of world models in reinforcement learning](https://arxiv.org/abs/2504.07095).

<a id="ref-66"></a>

**[66] DreamGen** (2025, arXiv). [DreamGen: Unlocking generalization in robot learning through video world models](https://arxiv.org/abs/2505.12705).

<a id="ref-67"></a>

**[67] Dream2Flow** (2026, ICRA). [Dream2Flow: Bridging video generation and Open-World manipulation with 3D object flow](https://doi.org/10.1109/ICRA57385.2026.11697043).

<a id="ref-68"></a>

**[68] NORA-1.5** (2025, arXiv). [NORA-1.5: a vision-language-action model trained using world model- and action-based preference rewards](https://arxiv.org/abs/2511.14659v1).

<a id="ref-69"></a>

**[69] RynnVLA-002** (2025, arXiv). [RynnVLA-002: a unified vision-language-action and world model](https://arxiv.org/abs/2511.17502).

<a id="ref-70"></a>

**[70] τ0-WM** (2026, arXiv). [τ 0-WM: a unified video-action world model for robotic manipulation](https://arxiv.org/abs/2606.01027).

<a id="ref-71"></a>

**[71] Motus** (2026, CVPR). [Motus: A unified latent action world model](https://arxiv.org/abs/2512.13030).

<a id="ref-72"></a>

**[72] LingBot-VA** (2026, arXiv). [Causal world modeling for robot control](https://arxiv.org/abs/2601.21998).

<a id="ref-73"></a>

**[73] LingBot-VA 2.0** (2026, arXiv). [Native video-action pretraining for generalizable robot control](https://arxiv.org/abs/2607.08639).

<a id="ref-74"></a>

**[74] OpenWAM** (2026, arXiv). [OpenW AM: an open, modular exploration towards systematic world-action model pretraining](https://arxiv.org/abs/2609.07398).

<a id="ref-75"></a>

**[75] ABot-M0.5** (2026, arXiv). [ABot-M0.5: unified mobility-and-manipulation world action model](https://arxiv.org/abs/2607.00678).

<a id="ref-76"></a>

**[76] LiLa-WAM** (2026, arXiv). [LiLa-W AM: lightweight latent reasoning world-action model for robotic manipulation](https://arxiv.org/abs/2608.03701).

<a id="ref-77"></a>

**[77] InternW0-Δ** (2026, arXiv). [InternW0-δ: a world action model bridging predictive dynamics and actions with 20K+ hours of open data](https://arxiv.org/abs/2609.31394).

<a id="ref-78"></a>

**[78] Fast-WAM** (2026, arXiv). [Fast-W AM: do world action models need test-time future imagination?](https://arxiv.org/abs/2603.16666).

<a id="ref-79"></a>

**[79] Feedback World Model** (2026, arXiv). [Feedback world model enables precise guidance of diffusion policy](https://arxiv.org/abs/2605.15705).

<a id="ref-80"></a>

**[80] Motus2** (2026, arXiv). [Motus2: A self-evolving general world model for dexterous manipulation](https://arxiv.org/abs/2608.30237). [Project](https://motus-robotics.github.io/motus2/) · [Code](https://github.com/shengshu-ai/Motus2) · [Stage 1 weights](https://huggingface.co/motus-robotics/Motus2_stage1).

<a id="ref-81"></a>

**[81] AdaWM** (2025, ICLR). [AdaWM: Adaptive world model based planning for autonomous driving](https://proceedings.iclr.cc/paper_files/paper/2025/file/d4c745dcbaf8ef0d7e145754e31b1516-Paper-Conference.pdf).

<a id="ref-82"></a>

**[82] VLAW** (2026, arXiv). [Vlaw: iterative co-improvement of vision-language-action policy and world model](https://arxiv.org/abs/2602.12063).

<a id="ref-83"></a>

**[83] World-VLA-Loop** (2026, arXiv). [World-vlaloop: closed-loop learning of video world model and vla policy](https://arxiv.org/abs/2602.06508).

<a id="ref-84"></a>

**[84] WoVR** (2026, arXiv). [Wovr: world models as reliable simulators for posttraining vla policies with rl](https://arxiv.org/abs/2602.13977).

<a id="ref-85"></a>

**[85] Khora** (2026, arXiv). [Population-scalable multi-agent world modeling](https://arxiv.org/abs/2608.08600).

<a id="ref-86"></a>

**[86] γ-World** (2026, arXiv). [Gamma-world: generative multi-agent world modeling beyond two players](https://arxiv.org/abs/2605.28816).

<a id="ref-87"></a>

**[87] ME-World** (2026, arXiv). [Multi-Agent egocentric world model with FineGrained embodied interaction](https://arxiv.org/abs/2610.12299).

<a id="ref-88"></a>

**[88] IWoL** (2025, Report / preprint). [Learning to interact in world latent for team coordination](https://arxiv.org/abs/2509.25550).

<a id="ref-89"></a>

**[89] MARS / CoVLA** (2026, arXiv). [Advances and innovations in the multi-agent robotic system (mars) challenge](https://arxiv.org/abs/2601.18733).

<a id="ref-90"></a>

**[90] Ego4D** (2022, CVPR). [Ego4D: around the world in 3,000 hours of egocentric video](https://arxiv.org/abs/2110.07058).

<a id="ref-91"></a>

**[91] EgoDex** (2025, arXiv). [EgoDex: learning dexterous manipulation from large-scale egocentric video](https://arxiv.org/abs/2505.11709).

<a id="ref-92"></a>

**[92] EPIC-KITCHENS-100** (2022, IJCV). [Rescaling egocentric vision: collection, pipeline and challenges for epic-kitchens-100](https://doi.org/10.1007/s11263-021-01531-2).

<a id="ref-93"></a>

**[93] Ego-Exo4D** (2024, CVPR). [Ego-Exo4D: understanding skilled human activity from first- and third-person perspectives](https://arxiv.org/abs/2311.18259).

<a id="ref-94"></a>

**[94] HOI4D** (2022, CVPR). [Hoi4d: a 4d egocentric dataset for category-level humanobject interaction](https://arxiv.org/abs/2203.01577).

<a id="ref-95"></a>

**[95] Xperience-10M** (2026, Report / preprint). [Xperience-10M: the largest human Xperience dataset](https://ropedia.com/blog/20260316_xperience_10m).

<a id="ref-96"></a>

**[96] EgoLive** (2026, arXiv). [Egolive: a large-scale egocentric dataset from real-world human tasks](https://arxiv.org/abs/2604.23570).

<a id="ref-97"></a>

**[97] EgoLife** (2025, CVPR). [Egolife: towards egocentric life assistant](https://arxiv.org/abs/2503.03803).

<a id="ref-98"></a>

**[98] Kairos** (2026, arXiv). [Kairos: A regret-aware native world-action model stack for physical ai](https://arxiv.org/abs/2606.16533).

<a id="ref-99"></a>

**[99] RLVR-World** (2025, NeurIPS). [RLVR-World: training world models with reinforcement learning](https://arxiv.org/abs/2505.13934).

<a id="ref-100"></a>

**[100] Cosmos 3** (2026, Report / preprint). [NVIDIA launches Cosmos 3, the open frontier foundation model for physical AI](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai).

<a id="ref-101"></a>

**[101] Qwen-RobotWorld** (2026, arXiv). [Qwen-robotworld technical report: Unifying embodied world modeling through language-conditioned video generation](https://arxiv.org/abs/2606.17030).

<a id="ref-102"></a>

**[102] Xiaomi-Robotics-U0** (2026, arXiv). [Xiaomi-robotics-u0: Unified embodied synthesis with world foundation model](https://arxiv.org/abs/2607.11643).

<a id="ref-103"></a>

**[103] GigaWorld-0** (2025, arXiv). [Gigaworld-0: world models as data engine to empower embodied ai](https://arxiv.org/abs/2511.19861).

<a id="ref-104"></a>

**[104] GE-Sim 2.0** (2026, arXiv). [Ge-sim 2.0: a roadmap towards comprehensive closed-loop video world simulators for robotic manipulation](https://arxiv.org/abs/2605.27491).

<a id="ref-105"></a>

**[105] BWM** (2026, arXiv). [Bwm: a low-cost high-fidelity world simulator for robot learning](https://arxiv.org/abs/2607.29302).

<a id="ref-106"></a>

**[106] Magic-W0** (2026, arXiv). [Magic-w0: A structured world-action foundation model for physical intelligence](https://arxiv.org/abs/2609.39870).

<a id="ref-107"></a>

**[107] InternW0** (2026, arXiv). [Internw0: A foundational physical world model for efficient real-world interactions](https://arxiv.org/abs/2609.27656).

<a id="ref-108"></a>

**[108] FlowDreamer** (2026, RA-L). [Flowdreamer: a rgb-d world model with flow-based motion representations for robot manipulation](https://arxiv.org/abs/2505.10075).

<a id="ref-109"></a>

**[109] WristWorld** (2025, arXiv). [Wristworld: generating wrist-views via 4d world models for robotic manipulation](https://arxiv.org/abs/2510.07313).

<a id="ref-110"></a>

**[110] Dyn-O** (2025, NeurIPS). [Dyn-O: building structured world models with object-centric representations](https://proceedings.neurips.cc/paper_files/paper/2025/file/b03b9ec80fc599bb5161746edff0f322-Paper-Conference.pdf).

<a id="ref-111"></a>

**[111] WorldScape Policy 2.0** (2026, arXiv). [WorldScape policy 2.0: empowering steerable world action modeling with reasoning-augmented memory](https://arxiv.org/abs/2607.18840).

<a id="ref-112"></a>

**[112] WorldArena** (2026, AI Open). [Worldarena: A unified benchmark for evaluating perception and functional utility of embodied world models](https://www.sciencedirect.com/science/article/pii/S2666651026000136).

<a id="ref-113"></a>

**[113] WorldArena 2.0** (2026, arXiv). [WorldArena 2.0: extending embodied world model benchmarking on modality, functionality and platform](https://arxiv.org/abs/2605.17912).

<a id="ref-114"></a>

**[114] RoboChallenge** (2025, arXiv). [Robochallenge: large-scale real-robot evaluation of embodied policies](https://arxiv.org/abs/2510.17950).

<a id="ref-115"></a>

**[115] RoboCasa365** (2026, ICLR). [Robocasa365: a large-scale simulation framework for training and benchmarking generalist robots](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html).

<a id="ref-116"></a>

**[116] LIBERO-Plus** (2026, CVPR). [Libero-plus: a progressive robustness benchmark for visual-language-action models](https://www.openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html).

<a id="ref-117"></a>

**[117] RoboTwin 2.0** (2025, arXiv). [Robotwin 2.0: A scalable data generator and benchmark with strong domain randomization for robust bimanual robotic manipulation](https://arxiv.org/abs/2506.18088).

<a id="ref-118"></a>

**[118] WorldModelBench** (2025, NeurIPS). [WorldModelBench: judging video generation models as world models](https://arxiv.org/abs/2502.20694).

<a id="ref-119"></a>

**[119] GAIA-1** (2023, arXiv). [GAIA-1: A generative world model for autonomous driving](https://arxiv.org/abs/2309.17080).

<a id="ref-120"></a>

**[120] SceneDiffuser++** (2025, CVPR). [Scenediffuser++: city-scale traffic simulation via a generative world model](https://openaccess.thecvf.com/content/CVPR2025/html/Tan_SceneDiffuser_City-Scale_Traffic_Simulation_via_a_Generative_World_Model_CVPR_2025_paper.html).

<a id="ref-121"></a>

**[121] GaussianWorld** (2025, CVPR). [Gaussianworld: gaussian world model for streaming 3d occupancy prediction](https://arxiv.org/abs/2412.10373).

<a id="ref-122"></a>

**[122] OccWorld** (2024, ECCV). [Occworld: learning a 3d occupancy world model for autonomous driving](https://arxiv.org/abs/2311.16038).

<a id="ref-123"></a>

**[123] Copilot4D** (2024, ICLR). [Copilot4D: Learning unsupervised world models for autonomous driving via discrete diffusion](https://proceedings.iclr.cc/paper_files/paper/2024/file/1d41343cf93afd6456db3d1820ce1a58-Paper-Conference.pdf).

<a id="ref-124"></a>

**[124] UniWorld** (2023, arXiv). [Uniworld: autonomous driving pre-training via world models](https://arxiv.org/abs/2308.07234).

<a id="ref-125"></a>

**[125] DriveDreamer** (2024, ECCV). [DriveDreamer: towards real-world-driven world models for autonomous driving](https://mlanthology.org/eccv/2024/wang2024eccv-drivedreamer/).

<a id="ref-126"></a>

**[126] LAW** (2025, ICLR). [Enhancing end-to-end autonomous driving with latent world model](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d019-Abstract-Conference.html).

<a id="ref-127"></a>

**[127] Hermes++** (2026, IEEE TPAMI). [Hermes++: Toward a Unified Driving World Model for 3D Scene Understanding and Generation](https://doi.org/10.1109/TPAMI.2026.3735606). Early access, 2026-09-18. DOI: 10.1109/TPAMI.2026.3735606.

<a id="ref-128"></a>

**[128] Alpamayo-R1** (2025, arXiv). [Alpamayo-R1: bridging reasoning and action prediction for generalizable autonomous driving in the long tail](https://arxiv.org/abs/2511.00088).

<a id="ref-129"></a>

**[129] NVIDIA OmniDreams** (2026, arXiv). [Nvidia omnidreams: Real-time generative world model for closed-loop autonomous vehicle simulation](https://arxiv.org/abs/2606.03159).

<a id="ref-130"></a>

**[130] Waymo World Model** (2026, Report / preprint). [The Waymo World Model: A new frontier for autonomous driving simulation](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation/).

<a id="ref-131"></a>

**[131] Xiaomi Auto World Model** (2026, arXiv). [Xiaomi auto world model: A joint world model integrating reconstruction and generation for autonomous driving](https://arxiv.org/abs/2605.18137).

<a id="ref-132"></a>

**[132] nuScenes** (2020, CVPR). [nuScenes: A multimodal dataset for autonomous driving](https://arxiv.org/abs/1903.11027).

<a id="ref-133"></a>

**[133] Waymo Open Motion Dataset** (2021, arXiv). [Large scale interactive motion forecasting for autonomous driving : The waymo open motion dataset](https://arxiv.org/abs/2104.10133).

<a id="ref-134"></a>

**[134] Occ3D** (2023, NeurIPS). [Occ3d: a large-scale 3d occupancy prediction benchmark for autonomous driving](https://arxiv.org/abs/2304.14365).

<a id="ref-135"></a>

**[135] UniOcc** (2025, ICCV). [Uniocc: a unified benchmark for occupancy forecasting and prediction in autonomous driving](https://uniocc.github.io/).

<a id="ref-136"></a>

**[136] DrivingGen** (2026, ICLR). [DrivingGen: a comprehensive benchmark for generative video world models in autonomous driving](https://arxiv.org/abs/2601.01528).

<a id="ref-137"></a>

**[137] WorldLens** (2026, CVPR). [WorldLens: full-spectrum evaluations of driving world models in real world](https://arxiv.org/abs/2512.10958).

<a id="ref-138"></a>

**[138] CARLA Simulator** (2017, CoRL). [CARLA: an open urban driving simulator](https://proceedings.mlr.press/v78/dosovitskiy17a.html).

<a id="ref-139"></a>

**[139] CARLA Leaderboard 2.0** (2026, Report / preprint). [Evaluation criteria for the leaderboard 2.0](https://leaderboard.carla.org/evaluation_v2_0/).

<a id="ref-140"></a>

**[140] nuPlan** (2022, arXiv). [NuPlan: a closed-loop ML-based planning benchmark for autonomous vehicles](https://arxiv.org/abs/2106.11810).

<a id="ref-141"></a>

**[141] LingoQA** (2024, ECCV). [LingoQA: visual question answering for autonomous driving](https://arxiv.org/abs/2312.14115).

<a id="ref-142"></a>

**[142] GameNGen** (2025, ICLR). [Diffusion models are real-time game engines](https://arxiv.org/abs/2408.14837).

<a id="ref-143"></a>

**[143] Oasis** (2024, Report / preprint). [Oasis: a universe in a transformer](https://oasis-model.github.io/).

<a id="ref-144"></a>

**[144] Simulus (formerly M³)** (2026, arXiv). [Simulus: Combining Improvements in Sample-Efficient World Model Agents](https://arxiv.org/abs/2502.11537). Originally released as M³ in 2025; the Simulus title follows the 2026 revision.

<a id="ref-145"></a>

**[145] Genie 3** (2025, Report / preprint). [Genie 3: a new frontier for world models](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/).

<a id="ref-146"></a>

**[146] HY-World 2.0** (2026, arXiv). [Hy-world 2.0: a multi-modal world model for reconstructing, generating, and simulating 3d worlds](https://arxiv.org/abs/2604.14268).

<a id="ref-147"></a>

**[147] SimPLe** (2020, ICLR). [Model-based reinforcement learning for Atari](https://arxiv.org/abs/1903.00374).

<a id="ref-148"></a>

**[148] iWorld-Bench** (2026, ICML). [iWorld-Bench: A benchmark for interactive world models with a unified action generation framework](https://proceedings.mlr.press/v306/fang26l.html).

<a id="ref-149"></a>

**[149] WorldRoamBench** (2026, arXiv). [WorldRoamBench: an open-world benchmark for long-horizon stability of interactive world models](https://arxiv.org/abs/2606.31672).

<a id="ref-150"></a>

**[150] PlayWorld** (2026, arXiv). [PlayWorld: benchmarking world models with agent players over long-horizon objectives](https://arxiv.org/abs/2608.13552).

<a id="ref-151"></a>

**[151] Craftax** (2024, ICML). [Craftax: a lightning-fast benchmark for open-ended reinforcement learning](https://proceedings.mlr.press/v235/matthews24a.html).

<a id="ref-152"></a>

**[152] GR00T N1.5** (2025, Report / preprint). [GR00T N1.5: an improved open foundation model for generalist humanoid robots](https://research.nvidia.com/labs/gear/gr00t-n1_5/).

<a id="ref-153"></a>

**[153] NeRF2Physics** (2024, CVPR). [Physical Property Understanding from Language-Embedded Feature Fields](https://openaccess.thecvf.com/content/CVPR2024/html/Zhai_Physical_Property_Understanding_from_Language-Embedded_Feature_Fields_CVPR_2024_paper.html).

<a id="ref-154"></a>

**[154] RehearseVLA** (2026, CVPR). [RehearseVLA: simulated post-training for VLAs with physically-consistent world model](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_RehearseVLA_Simulated_Post-Training_for_VLAs_with_Physically-Consistent_World_Model_CVPR_2026_paper.html).

<a id="ref-155"></a>

**[155] WorldSample** (2026, arXiv). [Worldsample: closed-loop real-robot rl with world modelling](https://arxiv.org/abs/2607.02431v1).

<a id="ref-156"></a>

**[156] XeWorld** (2026, arXiv). [Xeworld: can action-conditioned world models generalize to unseen robot embodiments?](https://arxiv.org/abs/2608.05799).

<a id="ref-157"></a>

**[157] Embodied AI Safety Survey** (2026, arXiv). [Safety in embodied AI: a survey of risks, attacks, and defenses](https://arxiv.org/abs/2605.02900).

<a id="contributing"></a>

## Contributing

Suggestions and corrections are welcome. For a new resource, provide its full title, publication year and venue, paper or technical-report URL, official project or author-repository URL, and the relevant survey section. Identify whether the submission adds code, model weights, a dataset, an evaluation toolkit, or a demonstration.

Please keep multiple roles explicit, distinguish author implementations from third-party reproductions, and mark unreleased resources accurately.

<a id="citation"></a>

## Citation

The companion survey is titled **Toward an Action-Centric Understanding of World Models: A Survey**. Its author list in `versefinal` is Zhiqi Zhang, Tianyi Liu, Junjie Gao, Zhihan Fu, Sifan Xiang, Hanlin Kong, Jianzhe Gao, Tianyu Shen, Zhiwei Li, Yongming Han, Zhiying Jiang, Wenguan Wang, Huaping Liu, and Kunfeng Wang.

A public paper link and archival BibTeX entry can be added when available. No publication venue, acceptance announcement, DOI, or repository URL is implied by this resource collection.
