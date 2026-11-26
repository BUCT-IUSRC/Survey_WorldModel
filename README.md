<div align="center">

# Toward an Action-Centric Understanding of World Models: A Survey
Zhiqi Zhang, Tianyi Liu, Junjie Gao, Zhihan Fu, Sifan Xiang, Hanlin Kong, Jianzhe Gao, Tianyu Shen*, Zhiwei Li, Yongming Han, Zhiying Jiang, Wenguan Wang, Huaping Liu and Kunfeng Wang

**Papers · Models · Datasets · Benchmarks · Open-Source Resources**

</div>

> Companion resource collection organized according to the survey's action-centric taxonomy.

World models increasingly combine prediction, planning, control, and interaction. This collection follows the final survey's three complementary, non-exclusive action functions: **action-conditioned dynamics modeling**, **action-oriented decision-making**, and **action-mediated agent coordination**. Taking action as a unifying thread, it connects architectural designs and functional purposes to downstream uses across robotics, autonomous driving, virtual interaction, and representative industrial systems and products.

 **References:** 157 · **Literature cutoff:** October 2026 ·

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
- [Research Themes](#fig-8)
- [Challenges and Future Directions](#challenges)
- [Reference Index](#reference-index)
- [Contributing](#contributing)
- [Citation](#citation)

<a id="overview"></a>

## Framework Overview
<a id="fig-1"></a>

[![Figure 1: survey overview](assets/figures/fig-01-survey-overview.png)](assets/figures/fig-01-survey-overview.pdf)

**Figure 1.** Overview of the action-centric framework and survey organization, connecting model architectures and action functions to data, applications, industrial systems, and shared challenges.

[View original PDF](assets/figures/fig-01-survey-overview.pdf)

| Action role | Main question | Main branches |
| --- | --- | --- |
| Action-conditioned dynamics modeling | What will happen under a given action? | Observation-space and latent-space prediction |
| Action-oriented decision making | Which action should be selected or generated? | Modular and integrated architectures; execution feedback can inform either |
| Action-mediated agent coordination | How can action-related predictions support joint behavior? | Shared and distributed world models |

Action representation is a complementary axis rather than a fourth role. Discrete commands, continuous controls, trajectories, language instructions, latent actions, and joint actions can serve different functions across the three roles.

<a id="fig-2"></a>

[![Figure 2: timeline](assets/figures/fig-02-timeline.png)](assets/figures/fig-02-timeline.pdf)

**Figure 2.** Timeline of representative world models organized by three non-exclusive action functions: action-conditioned dynamics modeling, action-oriented decision-making, and action-mediated coordination.

[View original PDF](assets/figures/fig-02-timeline.pdf)

<a id="fig-3"></a>

[![Figure 3: action centered framework](assets/figures/fig-03-action-centered-framework.png)](assets/figures/fig-03-action-centered-framework.pdf)

**Figure 3.** Action-centric framework linking dynamics prediction, decision-making, and agent coordination. Actions serve as prediction conditions, decision variables or generated outputs, and coordination signals; execution feedback can inform the decision process.

[View original PDF](assets/figures/fig-03-action-centered-framework.pdf)

## Reading the Tables

- **Ref.** preserves the 157 numbered references in `final`; click a number to see the reference index.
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

**Figure 4.** Action-conditioned dynamics in observation and latent spaces. Models predict renderable observations or compact representations under supplied actions; the prediction space is distinct from the action interface.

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
| [35](#ref-35) | 2024 | NeurIPS | **DIAMOND** | [Diffusion for world modeling: Visual details matter in Atari](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html) | - | [Code](https://github.com/eloialonso/diamond) |
| [36](#ref-36) | 2024 | NeurIPS | **iVideoGPT** | [iVideoGPT: interactive VideoGPTs are scalable world models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7dbb5bfab324e3b86af9bd0df15498dd-Abstract-Conference.html) | - | [Code](https://github.com/thuml/iVideoGPT) |
| [30](#ref-30) | 2025 | NeurIPS | **Interactive Video World Models** | [Learning world models for interactive video generation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e32310c3acb058d563a6a9e54d0e9000-Abstract-Conference.html) | - | [Code](https://github.com/yeyutaihan/vrag) |
| [38](#ref-38) | 2025 | arXiv | **DeepVerse** | [DeepVerse: 4D autoregressive video generation as a world model](https://arxiv.org/abs/2506.01103v1) | - | [Code](https://github.com/SOTAMak1r/DeepVerse) |
| [34](#ref-34) | 2025 | arXiv | **Cosmos** | [Cosmos world foundation model platform for physical AI](https://arxiv.org/abs/2501.03575v1) | - | [Code](https://github.com/NVIDIA/cosmos) / [Predict1](https://github.com/nvidia-cosmos/cosmos-predict1) |
| [29](#ref-29) | 2025 | ICCV | **GWM** | [GWM: towards scalable Gaussian world models for robotic manipulation](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_GWM_Towards_Scalable_Gaussian_World_Models_for_Robotic_Manipulation_ICCV_2025_paper.html) | [Project](https://gaussian-world-model.github.io/) | [Code](https://github.com/Gaussian-World-Model/gaussianwm) |
| [37](#ref-37) | 2025 | NeurIPS | **SAMPO** | [SAMPO: scale-wise autoregression with motion prompt for generative world models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/829609778426c334d005d5ab235c2301-Abstract-Conference.html) | [Project](https://sanmumumu.github.io/SAMPO/) | [Code](https://github.com/SanMumumu/SAMPO) |
| [33](#ref-33) | 2026 | arXiv | **CausalWM** | [CausalWM: causal chain-of-thought reasoning for embodied world model](https://arxiv.org/abs/2609.23184) | [Project](https://aetherlabsai.github.io/CausalWM/) | [Code](https://github.com/AetherLabsAI/CausalWM) |
| [32](#ref-32) | 2026 | arXiv | **Infinite Worlds** | [Infinite worlds with versatile interactions](https://arxiv.org/abs/2607.07534) | [Project](https://technology.robbyant.com/lingbot-world-v2) | [Code](https://github.com/Robbyant/lingbot-world-v2) |
| [41](#ref-41) | 2026 | arXiv | **RynnWorld-Teleop** | [RynnWorld-Teleop: an action-conditioned world model for digital teleoperation](https://arxiv.org/abs/2607.06558) | [Project](https://alibaba-damo-academy.github.io/RynnWorld-Teleop.github.io/) | [Code](https://github.com/alibaba-damo-academy/RynnWorld-Teleop) |
| [40](#ref-40) | 2026 | ECCV | **Transferable Dynamics Priors** | [Learning transferable dynamics priors from action to world modeling](https://arxiv.org/abs/2606.29501) | [Project](https://logosintelligencelab.github.io/A2World/) | [Code](https://github.com/LogosIntelligenceLab/A2World) |
| [26](#ref-26) | 2026 | arXiv | **DreamX-Phi 1.0** | [DreamX-Phi 1.0: action-conditioned video world model for robotic manipulation](https://arxiv.org/abs/2608.13489) | [Release status](https://github.com/AMAP-ML/DreamX-Phi) | Pending release |
| [39](#ref-39) | 2026 | CVPR | **VerseCrafter** | [VerseCrafter: Dynamic realistic video world model with 4D geometric control](https://arxiv.org/abs/2601.05138) | - | [Code](https://github.com/TencentARC/VerseCrafter) |
| [42](#ref-42) | 2026 | IEEE TPAMI (early access) | **SAMPO++** | [Action-Controlled Scale-Wise Flow Matching for Embodied World Models](https://doi.org/10.1109/TPAMI.2026.3727986) | [Project](https://sanmumumu.github.io/SAMPO_plus_plus/) | [Code](https://github.com/SanMumumu/SAMPO_plus_plus) |




<a id="latent"></a>

### Latent-Space Dynamics Modeling

Section III-A.2: predictive dynamics in compact, task-relevant, or object-centric latent states.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [2](#ref-2) | 2019 | ICML | **PlaNet** | [Learning latent dynamics for planning from pixels](https://proceedings.mlr.press/v97/hafner19a.html) | - | [Code](https://github.com/google-research/planet) |
| [23](#ref-23) | 2020 | ICLR | **Dreamer** | [Dream to control: Learning behaviors by latent imagination](https://openreview.net/forum?id=S1lOTC4tDS) | - | [Code](https://github.com/danijar/dreamer) |
| [43](#ref-43) | 2021 | ICLR | **DreamerV2** | [Mastering atari with discrete world models](https://openreview.net/forum?id=0oabwyZbOu) | - | [Code](https://github.com/danijar/dreamerv2) |
| [45](#ref-45) | 2023 | CoRL | **DayDreamer** | [DayDreamer: world models for physical robot learning](https://proceedings.mlr.press/v205/wu23c.html) | - | [Code](https://github.com/danijar/daydreamer) |
| [50](#ref-50) | 2023 | ICLR | **IRIS** | [Transformers are Sample-Efficient World Models](https://openreview.net/forum?id=vhFu1Acb0xb) | - | [Code](https://github.com/eloialonso/iris) |
| [51](#ref-51) | 2023 | NeurIPS | **STORM** | [STORM: efficient stochastic transformer based world models for reinforcement learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/5647763d4245b23e6a1cb0a8947b38c9-Abstract.html) | - | [Code](https://github.com/weipu-zhang/STORM) |
| [11](#ref-11) | 2024 | ICML | **Genie** | [Genie: generative interactive environments](https://proceedings.mlr.press/v235/bruce24a.html) | - | Not confirmed |
| [46](#ref-46) | 2024 | ICLR | **TD-MPC2** | [TD-MPC2: scalable, robust world models for continuous control](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html) | [Project](https://www.tdmpc2.com/) | [Code](https://github.com/nicklashansen/tdmpc2) |
| [44](#ref-44) | 2025 | Nature | **DreamerV3** | [Mastering diverse control tasks through world models](https://www.nature.com/articles/s41586-025-08744-2) | - | [Code](https://github.com/danijar/dreamerv3) |
| [24](#ref-24) | 2025 | arXiv | **V-JEPA 2 / V-JEPA 2-AC** | [V-JEPA 2: self-supervised video models enable understanding, prediction and planning](https://arxiv.org/abs/2506.09985v1) | - | [Code](https://github.com/facebookresearch/vjepa2) |
| [12](#ref-12) | 2025 | ICML | **AdaWorld** | [AdaWorld: learning adaptable world models with latent actions](https://proceedings.mlr.press/v267/gao25u.html) | [Project](https://adaptable-world-model.github.io/) | [Code](https://github.com/Little-Podi/AdaWorld) |
| [47](#ref-47) | 2025 | ICML | **DINO-WM** | [DINO-WM: world models on pre-trained visual features enable zero-shot planning](https://proceedings.mlr.press/v267/zhou25t.html) | [Project](https://dino-wm.github.io/) | [Code](https://github.com/gaoyuezhou/dino_wm) |
| [48](#ref-48) | 2025 | ICML | **SOLD** | [SOLD: slot object-centric latent dynamics models for relational manipulation learning from pixels](https://proceedings.mlr.press/v267/mosbach25a.html) | - | [Code](https://github.com/maltemosbach/sold) |
| [52](#ref-52) | 2025 | ICLR | **TWISTER** | [Learning transformer-based world models with contrastive predictive coding](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html) | - | [Code](https://github.com/burchim/TWISTER) |
| [53](#ref-53) | 2025 | ICLR | **Drama** | [Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html) | - | [Code](https://github.com/realwenlongwang/Drama) |
| [57](#ref-57) | 2026 | TMLR | **JEPA-WMs** | [What drives success in physical planning with joint-embedding predictive world models?](https://arxiv.org/abs/2512.24497) | - | [Code](https://github.com/facebookresearch/jepa-wms) |
| [58](#ref-58) | 2026 | arXiv | **AdaJEPA** | [Adajepa: An adaptive latent world model](https://arxiv.org/abs/2606.32026) | [Project](https://agenticlearning.ai/adajepa/) | [Code](https://github.com/agentic-learning-ai-lab/adajepa) |
| [59](#ref-59) | 2026 | arXiv | **LeWorldModel** | [Leworldmodel: stable end-to-end joint-embedding predictive architecture from pixels](https://arxiv.org/abs/2603.19312) | [Project](https://le-wm.github.io/) | [Code](https://github.com/lucas-maes/le-wm) |
| [49](#ref-49) | 2025 | Frontiers in Neurorobotics | **FOCUS** | [Focus: object-centric world models for robotic manipulation](https://doi.org/10.3389/fnbot.2025.1585386) | [Project](https://focus-manipulation.github.io/) | [Code](https://github.com/StefanoFerraro/FOCUS) |
| [144](#ref-144) | 2026 | arXiv | **Simulus (formerly M³)** | [Simulus: Combining Improvements in Sample-Efficient World Model Agents](https://arxiv.org/abs/2502.11537) | - | [Code](https://github.com/leor-c/Simulus) |



<a id="decisions"></a>

## Action-Oriented Decision Making

Section III-B asks how predicted consequences support action selection, generation, and adaptation.

<a id="fig-5"></a>

[![Figure 5: decision architectures](assets/figures/fig-05-decision-architectures.png)](assets/figures/fig-05-decision-architectures.pdf)

**Figure 5.** Modular and integrated decision architectures, together with execution-feedback mechanisms. Modular systems use predictions for online planning or imagination-based policy learning; integrated systems couple prediction and action generation. Feedback can refine either.

[View original PDF](assets/figures/fig-05-decision-architectures.pdf)

<a id="planning"></a>

### Search-Based Online Planning

Section III-B.1(a): candidate actions are evaluated and optimized at decision time.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [4](#ref-4) | 2020 | Nature | **MuZero** | [Mastering atari, go, chess and shogi by planning with a learned model](https://www.nature.com/articles/s41586-020-03051-4) | - | - |
| [56](#ref-56) | 2022 | ICML | **TD-MPC** | [Temporal difference learning for model predictive control](https://proceedings.mlr.press/v162/hansen22a.html) | - | [Code](https://github.com/nicklashansen/tdmpc) |
| [46](#ref-46) | 2024 | ICLR | **TD-MPC2** | [TD-MPC2: scalable, robust world models for continuous control](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html) | [Project](https://www.tdmpc2.com/) | [Code](https://github.com/nicklashansen/tdmpc2) |
| [27](#ref-27) | 2024 | NeurIPS | **PIVOT-R** | [Pivot-r: primitive-driven waypoint-aware world model for robotic manipulation](https://proceedings.neurips.cc/paper_files/paper/2024/file/6164b6e5352c139e9ddc1a98c09e4e4a-Paper-Conference.pdf) | - | [Code](https://github.com/abliao/PIVOT-R) |
| [24](#ref-24) | 2025 | arXiv | **V-JEPA 2 / V-JEPA 2-AC** | [V-JEPA 2: self-supervised video models enable understanding, prediction and planning](https://arxiv.org/abs/2506.09985v1) | - | [Code](https://github.com/facebookresearch/vjepa2) |
| [47](#ref-47) | 2025 | ICML | **DINO-WM** | [DINO-WM: world models on pre-trained visual features enable zero-shot planning](https://proceedings.mlr.press/v267/zhou25t.html) | [Project](https://dino-wm.github.io/) | [Code](https://github.com/gaoyuezhou/dino_wm) |
| [59](#ref-59) | 2026 | arXiv | **LeWorldModel** | [Leworldmodel: stable end-to-end joint-embedding predictive architecture from pixels](https://arxiv.org/abs/2603.19312) | [Project](https://le-wm.github.io/) | [Code](https://github.com/lucas-maes/le-wm) |
| [57](#ref-57) | 2026 | TMLR | **JEPA-WMs** | [What drives success in physical planning with joint-embedding predictive world models?](https://arxiv.org/abs/2512.24497) | - | [Code](https://github.com/facebookresearch/jepa-wms) |
| [58](#ref-58) | 2026 | arXiv | **AdaJEPA** | [Adajepa: An adaptive latent world model](https://arxiv.org/abs/2606.32026) | [Project](https://agenticlearning.ai/adajepa/) | [Code](https://github.com/agentic-learning-ai-lab/adajepa) |
| [61](#ref-61) | 2026 | arXiv | **Planning Limits of Latent World Models** | [The planning limits of latent world models](https://arxiv.org/abs/2609.39235) | - | - |
| [60](#ref-60) | 2026 | arXiv | **MoWM** | [MoWM: mixture-of-world-models for embodied planning via latent-to-pixel feature modulation](https://arxiv.org/abs/2509.21797) | - | [Code](https://github.com/tsinghua-fib-lab/MoWM) |



<a id="imagination"></a>

### Imagination-Based Policy Learning

Section III-B.1(b): imagined experience is used to train a policy.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [5](#ref-5) | 2018 | NeurIPS | **World Models** | [Recurrent World Models Facilitate Policy Evolution](https://arxiv.org/abs/1803.10122) | [Project](https://worldmodels.github.io/) | - |
| [23](#ref-23) | 2020 | ICLR | **Dreamer** | [Dream to control: Learning behaviors by latent imagination](https://openreview.net/forum?id=S1lOTC4tDS) | - | [Code](https://github.com/danijar/dreamer) |
| [43](#ref-43) | 2021 | ICLR | **DreamerV2** | [Mastering atari with discrete world models](https://openreview.net/forum?id=0oabwyZbOu) | - | [Code](https://github.com/danijar/dreamerv2) |
| [50](#ref-50) | 2023 | ICLR | **IRIS** | [Transformers are Sample-Efficient World Models](https://openreview.net/forum?id=vhFu1Acb0xb) | - | [Code](https://github.com/eloialonso/iris) |
| [51](#ref-51) | 2023 | NeurIPS | **STORM** | [STORM: efficient stochastic transformer based world models for reinforcement learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/5647763d4245b23e6a1cb0a8947b38c9-Abstract.html) | - | [Code](https://github.com/weipu-zhang/STORM) |
| [35](#ref-35) | 2024 | NeurIPS | **DIAMOND** | [Diffusion for world modeling: Visual details matter in Atari](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html) | - | [Code](https://github.com/eloialonso/diamond) |
| [44](#ref-44) | 2025 | Nature | **DreamerV3** | [Mastering diverse control tasks through world models](https://www.nature.com/articles/s41586-025-08744-2) | - | [Code](https://github.com/danijar/dreamerv3) |
| [52](#ref-52) | 2025 | ICLR | **TWISTER** | [Learning transformer-based world models with contrastive predictive coding](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html) | - | [Code](https://github.com/burchim/TWISTER) |
| [53](#ref-53) | 2025 | ICLR | **Drama** | [Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html) | - | [Code](https://github.com/realwenlongwang/Drama) |
| [63](#ref-63) | 2025 | arXiv | **WMPO** | [Wmpo: world model-based policy optimization for vision-language-action models](https://arxiv.org/abs/2511.09515) | - | [Code](https://github.com/WM-PO/WMPO) |
| [64](#ref-64) | 2025 | CVPR | **MoSim** | [Neural motion simulator pushing the limit of world models in reinforcement learning](https://arxiv.org/abs/2504.07095) | [Project](https://oamics.github.io/mosim_page/) | [Code](https://github.com/OamIcs/MoSim) |
| [65](#ref-65) | 2025 | arXiv | **DreamGen** | [Dreamgen: Unlocking generalization in robot learning through video world models](https://arxiv.org/abs/2505.12705) | [Project](https://research.nvidia.com/labs/gear/dreamgen/) | [Code](https://github.com/NVIDIA/GR00T-Dreams) |
| [66](#ref-66) | 2026 | ICRA | **Dream2Flow** | [Dream2flow: Bridging video generation and open-world manipulation with 3d object flow](https://doi.org/10.1109/ICRA57385.2026.11697043) | [Project](https://dream2flow.github.io/) | [Code](https://github.com/KDharmarajanDev/Dream2Flow) |
| [67](#ref-67) | 2025 | arXiv | **NORA-1.5** | [NORA-1.5: a vision-language-action model trained using world model- and action-based preference rewards](https://arxiv.org/abs/2511.14659v1) | [Project](https://declare-lab.github.io/nora-1.5) | [Code](https://github.com/declare-lab/nora-1.5) |
| [62](#ref-62) | 2024 | IEEE TPAMI | **Iso-Dream++** | [Model-based reinforcement learning with isolated imaginations](https://doi.org/10.1109/TPAMI.2023.3335263) | - | [Code](https://github.com/panmt/MBRL_with_Isolated_Imaginations) |




<a id="integrated"></a>

### Integrated Decision Architectures

Section III-B.2: world prediction and action generation share an architecture, representations, or learning objectives.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project                               | Code |
| --- | --- | --- | --- | --- |---------------------------------------| --- |
| [68](#ref-68) | 2025 | arXiv | **RynnVLA-002** | [Rynnvla-002: a unified vision-language-action and world model](https://arxiv.org/abs/2511.17502) | -                                     | [Code](https://github.com/alibaba-damo-academy/RynnVLA-002) |
| [69](#ref-69) | 2026 | arXiv | **τ0-WM** | [τ0-WM: A Unified Video-Action World Model for Robotic Manipulation](https://arxiv.org/abs/2606.01027) | [Project](https://tau0-wm.github.io/) | [Code](https://github.com/sii-research/tau-0-wm) |
| [71](#ref-71) | 2026 | arXiv | **LingBot-VA** | [Causal world modeling for robot control](https://arxiv.org/abs/2601.21998) | [Project](https://technology.robbyant.com/lingbot-va) | [Code](https://github.com/Robbyant/lingbot-va) |
| [73](#ref-73) | 2026 | arXiv | **OpenWAM** | [Openwam: an open, modular exploration towards systematic world-action model pretraining](https://arxiv.org/abs/2609.07398) | [Project](https://openwam-official.github.io/) | [Code](https://github.com/OpenWAM-Official/OpenWAM) |
| [74](#ref-74) | 2026 | arXiv | **ABot-M0.5** | [Abot-m0.5: unified mobility-and-manipulation world action model](https://arxiv.org/abs/2607.00678) | -                                     | [Code](https://github.com/amap-cvlab/ABot-Manipulation) |
| [75](#ref-75) | 2026 | arXiv | **LiLa-WAM** | [LiLa-WAM: Lightweight Latent Reasoning World-Action Model for Robotic Manipulation](https://arxiv.org/abs/2608.03701) | [Project](https://teee000.github.io/LiLa-WAM-page) | [Code](https://github.com/teee000/LiLa-WAM) |
| [76](#ref-76) | 2026 | arXiv | **InternW0-Δ** | [InternW0-Δ: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data](https://arxiv.org/abs/2609.31394) | [Project](https://internrobotics.github.io/InternW0-Delta/) | [Code](https://github.com/InternRobotics/InternW0-Delta) |
| [77](#ref-77) | 2026 | arXiv | **Fast-WAM** | [Fast-wam: do world action models need test-time future imagination?](https://arxiv.org/abs/2603.16666) | [Project](https://yuantianyuan01.github.io/FastWAM/) | [Code](https://github.com/yuantianyuan01/FastWAM) |
| [70](#ref-70) | 2026 | CVPR | **Motus** | [Motus: A unified latent action world model](https://arxiv.org/abs/2512.13030) | [Project](https://motus-robotics.github.io/motus) | [Code](https://github.com/thu-ml/Motus) |
| [25](#ref-25) | 2025 | arXiv | **WorldVLA** | [Worldvla: towards autoregressive action world model](https://arxiv.org/abs/2506.21539) | - | - |
| [72](#ref-72) | 2026 | arXiv | **LingBot-VA 2.0** | [Native video-action pretraining for generalizable robot control](https://arxiv.org/abs/2607.08639) | - | - |
| [126](#ref-126) | 2025 | ICLR | **LAW** | [Enhancing end-to-end autonomous driving with latent world model](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d019-Abstract-Conference.html) | - | [Code](https://github.com/BraveGroup/LAW) |



<a id="online-feedback"></a>

### Online Feedback for Iterative Inference

Section III-B.3(a): realized action outcomes explicitly update a persistent predictive state, memory or context, correct an unexecuted action, or adapt predictive parameters. Merely rerunning a fixed predictor or planner from the latest observation is treated as ordinary closed-loop inference rather than a distinct feedback mechanism.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [71](#ref-71) | 2026 | arXiv | **LingBot-VA** | [Causal world modeling for robot control](https://arxiv.org/abs/2601.21998) | [Project](https://technology.robbyant.com/lingbot-va) | [Code](https://github.com/Robbyant/lingbot-va) |
| [78](#ref-78) | 2026 | arXiv | **Feedback World Model** | [Feedback world model enables precise guidance of diffusion policy](https://arxiv.org/abs/2605.15705) | - | - |
| [58](#ref-58) | 2026 | arXiv | **AdaJEPA** | [Adajepa: An adaptive latent world model](https://arxiv.org/abs/2606.32026) | [Project](https://agenticlearning.ai/adajepa/) | [Code](https://github.com/agentic-learning-ai-lab/adajepa) |
| [79](#ref-79) | 2026 | arXiv | **Motus2** | [Motus2: A self-evolving general world model for dexterous manipulation](https://arxiv.org/abs/2608.30237) | [Project](https://motus-robotics.github.io/motus2/) | [Code](https://github.com/shengshu-ai/Motus2) |

Motus2 uses the latest tactile observations to refine short action sub-chunks immediately before execution, providing contact-aware online feedback without updating the backbone parameters.


<a id="offline-feedback"></a>

### Offline Feedback for Iterative Model Refinement

Section III-B.3(b): collected real trajectories support iterative world-model or policy updates.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [80](#ref-80) | 2025 | ICLR | **AdaWM** | [Adawm: Adaptive world model based planning for autonomous driving](https://proceedings.iclr.cc/paper_files/paper/2025/file/d4c745dcbaf8ef0d7e145754e31b1516-Paper-Conference.pdf) | - | - |
| [81](#ref-81) | 2026 | arXiv | **VLAW** | [Vlaw: iterative co-improvement of vision-language-action policy and world model](https://arxiv.org/abs/2602.12063) | [Project](https://sites.google.com/view/vlaw-arxiv) | [Code (WM post-training)](https://github.com/Robert-gyj/Ctrl-World) |
| [82](#ref-82) | 2026 | arXiv | **World-VLA-Loop** | [World-vla-loop: closed-loop learning of video world model and vla policy](https://arxiv.org/abs/2602.06508) | - | - |
| [83](#ref-83) | 2026 | arXiv | **WoVR** | [Wovr: world models as reliable simulators for post-training vla policies with rl](https://arxiv.org/abs/2602.13977) | - | - |

<a id="coordination"></a>

## Action-Mediated Agent Coordination

Section III-C examines how action-related predictions and information support coordinated behavior.

<a id="fig-6"></a>

[![Figure 6: agent coordination](assets/figures/fig-06-agent-coordination.png)](assets/figures/fig-06-agent-coordination.pdf)

**Figure 6.** Shared and distributed world-model architectures for multi-agent coordination, linking joint predictions or exchanged plans to local decisions, execution, and feedback.

[View original PDF](assets/figures/fig-06-agent-coordination.pdf)

<a id="shared"></a>

### Coordination with Shared World Models

Section III-C.1: independently controlled agents interact with a common predictive world.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [84](#ref-84) | 2026 | arXiv | **Khora** | [Population-Scalable Multi-Agent World Modeling](https://arxiv.org/abs/2608.08600) | [Project](https://ophilus.ai/blog/khora) | - |
| [85](#ref-85) | 2026 | arXiv | **γ-World** | [Gamma-world: generative multi-agent world modeling beyond two players](https://arxiv.org/abs/2605.28816) | - | [Code](https://github.com/nv-tlabs/Gamma-World) |
| [86](#ref-86) | 2026 | arXiv | **ME-World** | [Multi-agent egocentric world model with fine-grained embodied interaction](https://arxiv.org/abs/2610.12299) | [Project](https://cvlab-kaist.github.io/ME-World/) | [Code](https://github.com/cvlab-kaist/ME-World) |


<a id="distributed"></a>

### Coordination with Distributed World Models

Section III-C.2: local predictors or representations coordinate through plans, intentions, or interaction effects.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project                                                   | Code                                           |
| --- | --- | --- | --- | --- |-----------------------------------------------------------|------------------------------------------------|
| [15](#ref-15) | 2025 | Report / preprint | **Communicating Plans, Not Percepts** | [Communicating plans, not percepts: Scalable multi-agent coordination with embodied world models](https://openreview.net/forum?id=yKmzcP83II) | -                                                         | -                                              |
| [87](#ref-87) | 2025 | Report / preprint | **IWoL** | [Learning to interact in world latent for team coordination](https://arxiv.org/abs/2509.25550) | [Project](https://dongsuleetech.github.io/projects/IWoL/) | [Code](https://github.com/DongsuLeeTech/IWoL)  |
| [13](#ref-13) | 2026 | ICLR | **SeqWM** | [Empowering multi-robot cooperation via sequential world models](https://proceedings.iclr.cc/paper_files/paper/2026/file/16415eed5a0a121bfce79924db05d3fe-Paper-Conference.pdf) | [Project](https://zhaozijie2022.github.io/seqwm/)         | [Code](https://github.com/zhaozijie2022/seqwm) |
| [14](#ref-14) | 2026 | ICML | **DMAWM** | [Learning disentangled multi-agent world model for decentralized control](https://proceedings.mlr.press/v306/xue26e.html) | -                                                         | [Code](https://github.com/DiXue98/DMAWM)       |

<a id="coordination-context"></a>

### Coordination-Related Systems

CoVLA is discussed as an environment-mediated coordination example, not as a distributed world model.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [88](#ref-88) | 2026 | arXiv | **MARS / CoVLA** | [Advances and innovations in the multi-agent robotic system (mars) challenge](https://arxiv.org/abs/2601.18733) | - | - |

<a id="foundation-models"></a>

## Foundation World Models

Section IV-B: scalable predictive models and world-action foundations. Some entries are technical reports or product announcements.

<a id="fig-7"></a>

[![Figure 7: data to applications](assets/figures/fig-07-data-to-applications.png)](assets/figures/fig-07-data-to-applications.pdf)

**Figure 7.** Progression from observation and interaction data to foundation and scenario-specific world models, connecting learned world knowledge to data generation, simulation, policy learning, and evaluation.

[View original PDF](assets/figures/fig-07-data-to-applications.pdf)

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [31](#ref-31) | 2024 | Report / preprint | **Genie 2** | [Genie 2: A large-scale foundation world model](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/) | - | Not confirmed |
| [11](#ref-11) | 2024 | ICML | **Genie** | [Genie: generative interactive environments](https://proceedings.mlr.press/v235/bruce24a.html) | - | Not confirmed |
| [24](#ref-24) | 2025 | arXiv | **V-JEPA 2 / V-JEPA 2-AC** | [V-JEPA 2: self-supervised video models enable understanding, prediction and planning](https://arxiv.org/abs/2506.09985v1) | - | [Code](https://github.com/facebookresearch/vjepa2) |
| [34](#ref-34) | 2025 | arXiv | **Cosmos** | [Cosmos world foundation model platform for physical AI](https://arxiv.org/abs/2501.03575v1) | - | [Code](https://github.com/NVIDIA/cosmos) / [Predict1](https://github.com/nvidia-cosmos/cosmos-predict1) |
| [102](#ref-102) | 2025 | arXiv | **GigaWorld-0** | [Gigaworld-0: world models as data engine to empower embodied ai](https://arxiv.org/abs/2511.19861) | [Project (404 at last check)](https://gigaworld0.github.io/) | [Code](https://github.com/open-gigaai/giga-world-0) |
| [152](#ref-152) | 2025 | Report / preprint | **GR00T N1.5** | [Gr00t n1.5: an improved open foundation model for generalist humanoid robots](https://research.nvidia.com/labs/gear/gr00t-n1_5/) | - | [Code](https://github.com/NVIDIA/Isaac-GR00T) |
| [97](#ref-97) | 2026 | arXiv | **Kairos** | [Kairos: A regret-aware native world-action model stack for physical ai](https://arxiv.org/abs/2606.16533) | - | [Code](https://github.com/DAXIAORobotics/kairos) |
| [99](#ref-99) | 2026 | Report / preprint | **Cosmos 3** | [Nvidia launches cosmos 3, the open frontier foundation model for physical ai](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai) | - | - |
| [100](#ref-100) | 2026 | arXiv | **Qwen-RobotWorld** | [Qwen-robotworld technical report: Unifying embodied world modeling through language-conditioned video generation](https://arxiv.org/abs/2606.17030) | - | - |
| [101](#ref-101) | 2026 | arXiv | **Xiaomi-Robotics-U0** | [Xiaomi-robotics-u0: Unified embodied synthesis with world foundation model](https://arxiv.org/abs/2607.11643) | - | [Code](https://github.com/XiaomiRobotics/Xiaomi-Robotics-U0) |
| [105](#ref-105) | 2026 | arXiv | **Magic-W0** | [Magic-W0: A Structured World-Action Foundation Model for Physical Intelligence](https://arxiv.org/abs/2609.39870) | [Project](https://embodied.magiclab.top/works/wam/magic-w0/index.html) | [Code](https://github.com/MagiclabRobotics/Magic-W0) |
| [106](#ref-106) | 2026 | arXiv | **InternW0** | [Internw0: A foundational physical world model for efficient real-world interactions](https://arxiv.org/abs/2609.27656) | - | - |
| [22](#ref-22) | 2024 | Technical report | **Sora Technical Report** | [Video generation models as world simulators](https://openai.com/index/video-generation-models-as-world-simulators/) | - | - |
| [98](#ref-98) | 2025 | NeurIPS | **RLVR-World** | [RLVR-World: training world models with reinforcement learning](https://arxiv.org/abs/2505.13934) | - | [Code](https://github.com/thuml/RLVR-World) |


<a id="scenarios"></a>

## Scenario-Specific World Models

<a id="robotics"></a>

### Robotic Manipulation

Section IV-C.1: action-conditioned simulation, structured dynamics, and policy support for manipulation.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project                                                    | Code |
| --- | --- | --- | --- | --- |------------------------------------------------------------| --- |
| [45](#ref-45) | 2023 | CoRL | **DayDreamer** | [DayDreamer: world models for physical robot learning](https://proceedings.mlr.press/v205/wu23c.html) | -                                                          | [Code](https://github.com/danijar/daydreamer) |
| [29](#ref-29) | 2025 | ICCV | **GWM** | [GWM: towards scalable Gaussian world models for robotic manipulation](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_GWM_Towards_Scalable_Gaussian_World_Models_for_Robotic_Manipulation_ICCV_2025_paper.html) | [Project](https://gaussian-world-model.github.io/)         | [Code](https://github.com/Gaussian-World-Model/gaussianwm) |
| [47](#ref-47) | 2025 | ICML | **DINO-WM** | [DINO-WM: world models on pre-trained visual features enable zero-shot planning](https://proceedings.mlr.press/v267/zhou25t.html) | [Project](https://dino-wm.github.io/)                      | [Code](https://github.com/gaoyuezhou/dino_wm) |
| [48](#ref-48) | 2025 | ICML | **SOLD** | [SOLD: slot object-centric latent dynamics models for relational manipulation learning from pixels](https://proceedings.mlr.press/v267/mosbach25a.html) | -                                                          | [Code](https://github.com/maltemosbach/sold) |
| [68](#ref-68) | 2025 | arXiv | **RynnVLA-002** | [Rynnvla-002: a unified vision-language-action and world model](https://arxiv.org/abs/2511.17502) | -                                                          | [Code](https://github.com/alibaba-damo-academy/RynnVLA-002) |
| [108](#ref-108) | 2025 | arXiv | **WristWorld** | [Wristworld: generating wrist-views via 4d world models for robotic manipulation](https://arxiv.org/abs/2510.07313) | -                                                          | - |
| [109](#ref-109) | 2025 | NeurIPS | **Dyn-O** | [Dyn-o: building structured world models with object-centric representations](https://proceedings.neurips.cc/paper_files/paper/2025/file/b03b9ec80fc599bb5161746edff0f322-Paper-Conference.pdf) | -                                                          | - |
| [41](#ref-41) | 2026 | arXiv | **RynnWorld-Teleop** | [RynnWorld-Teleop: an action-conditioned world model for digital teleoperation](https://arxiv.org/abs/2607.06558) | [Project](https://alibaba-damo-academy.github.io/RynnWorld-Teleop.github.io/) | [Code](https://github.com/alibaba-damo-academy/RynnWorld-Teleop) |
| [26](#ref-26) | 2026 | arXiv | **DreamX-Phi 1.0** | [DreamX-Phi 1.0: action-conditioned video world model for robotic manipulation](https://arxiv.org/abs/2608.13489) | [Release status](https://github.com/AMAP-ML/DreamX-Phi)    | Pending release |
| [69](#ref-69) | 2026 | arXiv | **τ0-WM** | [τ0-WM: A Unified Video-Action World Model for Robotic Manipulation](https://arxiv.org/abs/2606.01027) | [Project](https://tau0-wm.github.io/)                      | [Code](https://github.com/sii-research/tau-0-wm) |
| [71](#ref-71) | 2026 | arXiv | **LingBot-VA** | [Causal world modeling for robot control](https://arxiv.org/abs/2601.21998) | [Project](https://technology.robbyant.com/lingbot-va)      | [Code](https://github.com/Robbyant/lingbot-va) |
| [73](#ref-73) | 2026 | arXiv | **OpenWAM** | [Openwam: an open, modular exploration towards systematic world-action model pretraining](https://arxiv.org/abs/2609.07398) | [Project](https://openwam-official.github.io/)             | [Code](https://github.com/OpenWAM-Official/OpenWAM) |
| [74](#ref-74) | 2026 | arXiv | **ABot-M0.5** | [Abot-m0.5: unified mobility-and-manipulation world action model](https://arxiv.org/abs/2607.00678) | -                                                          | [Code](https://github.com/amap-cvlab/ABot-Manipulation) |
| [75](#ref-75) | 2026 | arXiv | **LiLa-WAM** | [LiLa-WAM: Lightweight Latent Reasoning World-Action Model for Robotic Manipulation](https://arxiv.org/abs/2608.03701) | [Project](https://teee000.github.io/LiLa-WAM-page)         | [Code](https://github.com/teee000/LiLa-WAM) |
| [76](#ref-76) | 2026 | arXiv | **InternW0-Δ** | [InternW0-Δ: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data](https://arxiv.org/abs/2609.31394) | [Project](https://internrobotics.github.io/InternW0-Delta/) | [Code](https://github.com/InternRobotics/InternW0-Delta) |
| [77](#ref-77) | 2026 | arXiv | **Fast-WAM** | [Fast-wam: do world action models need test-time future imagination?](https://arxiv.org/abs/2603.16666) | [Project](https://yuantianyuan01.github.io/FastWAM/)       | [Code](https://github.com/yuantianyuan01/FastWAM) |
| [81](#ref-81) | 2026 | arXiv | **VLAW** | [Vlaw: iterative co-improvement of vision-language-action policy and world model](https://arxiv.org/abs/2602.12063) | [Project](https://sites.google.com/view/vlaw-arxiv)        | [Code (WM post-training)](https://github.com/Robert-gyj/Ctrl-World) |
| [82](#ref-82) | 2026 | arXiv | **World-VLA-Loop** | [World-vla-loop: closed-loop learning of video world model and vla policy](https://arxiv.org/abs/2602.06508) | -                                                          | - |
| [83](#ref-83) | 2026 | arXiv | **WoVR** | [Wovr: world models as reliable simulators for post-training vla policies with rl](https://arxiv.org/abs/2602.13977) | -                                                          | - |
| [103](#ref-103) | 2026 | arXiv | **GE-Sim 2.0** | [Ge-sim 2.0: a roadmap towards comprehensive closed-loop video world simulators for robotic manipulation](https://arxiv.org/abs/2605.27491) | -                                                          | - |
| [104](#ref-104) | 2026 | arXiv | **BWM** | [Bwm: a low-cost high-fidelity world simulator for robot learning](https://arxiv.org/abs/2607.29302) | -                                                          | - |
| [107](#ref-107) | 2026 | RA-L | **FlowDreamer** | [Flowdreamer: a rgb-d world model with flow-based motion representations for robot manipulation](https://arxiv.org/abs/2505.10075) | [Project](https://sharinka0715.github.io/FlowDreamer/)     | [Code](https://github.com/sharinka0715/FlowDreamer) |
| [110](#ref-110) | 2026 | arXiv | **WorldScape Policy 2.0** | [Worldscape policy 2.0: empowering steerable world action modeling with reasoning-augmented memory](https://arxiv.org/abs/2607.18840) | -                                                          | - |
| [65](#ref-65) | 2025 | arXiv | **DreamGen** | [Dreamgen: Unlocking generalization in robot learning through video world models](https://arxiv.org/abs/2505.12705) | [Project](https://research.nvidia.com/labs/gear/dreamgen/) | [Code](https://github.com/NVIDIA/GR00T-Dreams) |
| [66](#ref-66) | 2026 | ICRA | **Dream2Flow** | [Dream2flow: Bridging video generation and open-world manipulation with 3d object flow](https://doi.org/10.1109/ICRA57385.2026.11697043) | [Project](https://dream2flow.github.io/)                   | [Code](https://github.com/KDharmarajanDev/Dream2Flow) |
| [70](#ref-70) | 2026 | CVPR | **Motus** | [Motus: A unified latent action world model](https://arxiv.org/abs/2512.13030) | [Project](https://motus-robotics.github.io/motus)          | [Code](https://github.com/thu-ml/Motus) |
| [49](#ref-49) | 2025 | Frontiers in Neurorobotics | **FOCUS** | [Focus: object-centric world models for robotic manipulation](https://doi.org/10.3389/fnbot.2025.1585386) | [Project](https://focus-manipulation.github.io/) | [Code](https://github.com/StefanoFerraro/FOCUS) |
| [60](#ref-60) | 2026 | arXiv | **MoWM** | [MoWM: mixture-of-world-models for embodied planning via latent-to-pixel feature modulation](https://arxiv.org/abs/2509.21797) | - | [Code](https://github.com/tsinghua-fib-lab/MoWM) |
| [67](#ref-67) | 2025 | arXiv | **NORA-1.5** | [NORA-1.5: a vision-language-action model trained using world model- and action-based preference rewards](https://arxiv.org/abs/2511.14659v1) | [Project](https://declare-lab.github.io/nora-1.5) | [Code](https://github.com/declare-lab/nora-1.5) |
| [25](#ref-25) | 2025 | arXiv | **WorldVLA** | [Worldvla: towards autoregressive action world model](https://arxiv.org/abs/2506.21539) | - | - |
| [72](#ref-72) | 2026 | arXiv | **LingBot-VA 2.0** | [Native video-action pretraining for generalizable robot control](https://arxiv.org/abs/2607.08639) | - | - |
| [42](#ref-42) | 2026 | IEEE TPAMI (early access) | **SAMPO++** | [Action-Controlled Scale-Wise Flow Matching for Embodied World Models](https://doi.org/10.1109/TPAMI.2026.3727986) | [Project](https://sanmumumu.github.io/SAMPO_plus_plus/) | [Code](https://github.com/SanMumumu/SAMPO_plus_plus) |




<a id="driving"></a>

### Autonomous Driving

Section IV-C.2: driving prediction, occupancy, simulation, adaptation, and action-related systems. Alpamayo-R1 is a reasoning-action system included for context.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [123](#ref-123) | 2023 | arXiv | **UniWorld** | [Uniworld: autonomous driving pre-training via world models](https://arxiv.org/abs/2308.07234) | - | - |
| [10](#ref-10) | 2024 | NeurIPS | **Vista** | [Vista: a generalizable driving world model with high fidelity and versatile controllability](https://arxiv.org/abs/2405.17398) | [Project](https://opendrivelab.com/Vista/) | [Code](https://github.com/OpenDriveLab/Vista) |
| [9](#ref-9) | 2024 | CVPR | **Drive-WM** | [Driving into the future: multiview visual forecasting and planning with world model for autonomous driving](https://arxiv.org/abs/2311.17918) | [Project](https://drive-wm.github.io/) | [Code](https://github.com/BraveGroup/Drive-WM) |
| [122](#ref-122) | 2024 | ICLR | **Copilot4D** | [Copilot4d: Learning unsupervised world models for autonomous driving via discrete diffusion](https://proceedings.iclr.cc/paper_files/paper/2024/file/1d41343cf93afd6456db3d1820ce1a58-Paper-Conference.pdf) | - | - |
| [125](#ref-125) | 2024 | ECCV | **DriveDreamer** | [DriveDreamer: towards real-world-driven world models for autonomous driving](https://mlanthology.org/eccv/2024/wang2024eccv-drivedreamer/) | - | [Code](https://github.com/JeffWang987/DriveDreamer) |
| [80](#ref-80) | 2025 | ICLR | **AdaWM** | [Adawm: Adaptive world model based planning for autonomous driving](https://proceedings.iclr.cc/paper_files/paper/2025/file/d4c745dcbaf8ef0d7e145754e31b1516-Paper-Conference.pdf) | - | - |
| [128](#ref-128) | 2025 | arXiv | **Alpamayo-R1** | [Alpamayo-r1: bridging reasoning and action prediction for generalizable autonomous driving in the long tail](https://arxiv.org/abs/2511.00088) | - | - |
| [129](#ref-129) | 2026 | arXiv | **NVIDIA OmniDreams** | [Nvidia omnidreams: Real-time generative world model for closed-loop autonomous vehicle simulation](https://arxiv.org/abs/2606.03159) | - | - |
| [130](#ref-130) | 2026 | Report / preprint | **Waymo World Model** | [The waymo world model: A new frontier for autonomous driving simulation](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation/) | - | - |
| [131](#ref-131) | 2026 | arXiv | **Xiaomi Auto World Model** | [Xiaomi auto world model: A joint world model integrating reconstruction and generation for autonomous driving](https://arxiv.org/abs/2605.18137) | - | - |
| [124](#ref-124) | 2023 | CVPR | **UniSim (Sensor Simulation)** | Unisim: a neural closed-loop sensor simulator | - | - |
| [118](#ref-118) | 2023 | arXiv | **GAIA-1** | [GAIA-1: A generative world model for autonomous driving](https://arxiv.org/abs/2309.17080) | - | - |
| [119](#ref-119) | 2025 | CVPR | **SceneDiffuser++** | [Scenediffuser++: city-scale traffic simulation via a generative world model](https://openaccess.thecvf.com/content/CVPR2025/html/Tan_SceneDiffuser_City-Scale_Traffic_Simulation_via_a_Generative_World_Model_CVPR_2025_paper.html) | - | - |
| [120](#ref-120) | 2025 | CVPR | **GaussianWorld** | [Gaussianworld: gaussian world model for streaming 3d occupancy prediction](https://arxiv.org/abs/2412.10373) | - | [Code](https://github.com/zuosc19/GaussianWorld) |
| [121](#ref-121) | 2024 | ECCV | **OccWorld** | [Occworld: learning a 3d occupancy world model for autonomous driving](https://arxiv.org/abs/2311.16038) | [Project](https://wzzheng.net/OccWorld/) | [Code](https://github.com/wzzheng/OccWorld) |
| [126](#ref-126) | 2025 | ICLR | **LAW** | [Enhancing end-to-end autonomous driving with latent world model](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d019-Abstract-Conference.html) | - | [Code](https://github.com/BraveGroup/LAW) |
| [127](#ref-127) | 2026 | IEEE TPAMI (early access) | **Hermes++** | [Hermes++: Toward a Unified Driving World Model for 3D Scene Understanding and Generation](https://doi.org/10.1109/TPAMI.2026.3735606) | - | [Code](https://github.com/H-EmbodVis/HERMESV2) |




<a id="virtual"></a>

### Virtual Simulation and Interaction

Section IV-C.3: interactive visual environments and agents trained with learned dynamics.

| Ref. | Year | Venue / Type | Model / Work | Paper / Report | Project | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [147](#ref-147) | 2020 | ICLR | **SimPLe** | [Model-Based Reinforcement Learning for Atari](https://arxiv.org/abs/1903.00374) | - | - |
| [50](#ref-50) | 2023 | ICLR | **IRIS** | [Transformers are Sample-Efficient World Models](https://openreview.net/forum?id=vhFu1Acb0xb) | - | [Code](https://github.com/eloialonso/iris) |
| [31](#ref-31) | 2024 | Report / preprint | **Genie 2** | [Genie 2: A large-scale foundation world model](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/) | - | Not confirmed |
| [35](#ref-35) | 2024 | NeurIPS | **DIAMOND** | [Diffusion for world modeling: Visual details matter in Atari](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html) | - | [Code](https://github.com/eloialonso/diamond) |
| [36](#ref-36) | 2024 | NeurIPS | **iVideoGPT** | [iVideoGPT: interactive VideoGPTs are scalable world models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7dbb5bfab324e3b86af9bd0df15498dd-Abstract-Conference.html) | - | [Code](https://github.com/thuml/iVideoGPT) |
| [11](#ref-11) | 2024 | ICML | **Genie** | [Genie: generative interactive environments](https://proceedings.mlr.press/v235/bruce24a.html) | - | Not confirmed |
| [143](#ref-143) | 2024 | Report / preprint | **Oasis** | [Oasis: a universe in a transformer](https://oasis-model.github.io/) | [Project](https://oasis-model.github.io/) | [Code](https://github.com/etched-ai/open-oasis) |
| [30](#ref-30) | 2025 | NeurIPS | **Interactive Video World Models** | [Learning world models for interactive video generation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e32310c3acb058d563a6a9e54d0e9000-Abstract-Conference.html) | - | [Code](https://github.com/yeyutaihan/vrag) |
| [12](#ref-12) | 2025 | ICML | **AdaWorld** | [AdaWorld: learning adaptable world models with latent actions](https://proceedings.mlr.press/v267/gao25u.html) | [Project](https://adaptable-world-model.github.io/) | [Code](https://github.com/Little-Podi/AdaWorld) |
| [52](#ref-52) | 2025 | ICLR | **TWISTER** | [Learning transformer-based world models with contrastive predictive coding](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html) | - | [Code](https://github.com/burchim/TWISTER) |
| [53](#ref-53) | 2025 | ICLR | **Drama** | [Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html) | - | [Code](https://github.com/realwenlongwang/Drama) |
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
| [99](#ref-99) | **Cosmos 3** | Foundation platform | Multimodal world understanding and controllable generation | Text, video, and control conditions | Synthetic data and reusable simulation infrastructure |
| [100](#ref-100) | **Qwen-RobotWorld** | Foundation model | Language-conditioned embodied video generation | Language instructions and embodied actions | Robot-data generation and action-conditioned simulation |
| [101](#ref-101) | **Xiaomi-Robotics-U0** | Foundation model | Multi-view, embodiment-consistent scene synthesis | Robot embodiment and control conditions | Scalable data generation for robotic learning |
| [152](#ref-152) | **GR00T N1.5** | Robotics system | Downstream policy component in a physical-AI model ecosystem | Humanoid robot actions | Generalist humanoid control and policy development |
| [97](#ref-97) | **Kairos 3.1** | World-action model | Multimodal prediction with regret-aware action generation | Robot actions and multimodal feedback | Adaptive embodied decision-making |
| [110](#ref-110) | **WorldScape Policy 2.0** | Robotic manipulation | Visual prediction, action generation, and reasoning-augmented memory | Manipulation actions | Long-horizon policy execution |
| [71](#ref-71) | **LingBot-VA** | Robotic manipulation | Joint autoregressive prediction of future video and actions | Robot action sequences | Closed-loop robot control |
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
| [89](#ref-89) | **Ego4D**             | Egocentric video and activity annotations          | Human activity and visual pretraining             | [Source](https://arxiv.org/abs/2110.07058)                | [Access](https://ego4d-data.org/)                                                                                        |
| [90](#ref-90) | **EgoDex**            | Egocentric video with hand/head motion supervision | Dexterous manipulation learning                   | [Source](https://arxiv.org/abs/2505.11709)                | [Access](https://github.com/apple-aiml-research/ml-egodex)                                                               |
| [92](#ref-92) | **EPIC-KITCHENS-100** | Egocentric kitchen activities                      | Action recognition and anticipation               | [Source](https://doi.org/10.1007/s11263-021-01531-2)      | [Annotations](https://github.com/epic-kitchens/epic-kitchens-100-annotations) / [Data](https://epic-kitchens.github.io/) |
| [93](#ref-93) | **Ego-Exo4D**         | Synchronized first- and third-person views         | Cross-view understanding of skilled activity      | [Source](https://arxiv.org/abs/2311.18259)                | [Access](https://ego-exo4d-data.org/)                                                                                    |
| [91](#ref-91) | **HOI4D**             | 4D egocentric human-object interaction             | Geometry and manipulation-related interaction     | [Source](https://arxiv.org/abs/2203.01577)                | [Access](https://hoi4d.github.io/)                                                                                       |
| [94](#ref-94) | **Xperience-10M**     | Human experience data                              | Embodied learning; refer to release documentation | [Source](https://ropedia.com/blog/20260316_xperience_10m) | [Data](https://huggingface.co/datasets/ropedia-ai/xperience-10m)                                                         |
| [95](#ref-95) | **EgoLive**           | Real-world egocentric tasks                        | Human-task video pretraining                      | [Source](https://arxiv.org/abs/2604.23570)                | -                                                                                                                        |
| [96](#ref-96) | **EgoLife**           | Long-duration multimodal daily-life recordings     | Long-context understanding and memory             | [Source](https://arxiv.org/abs/2503.03803)                | [Access](https://egolife-ai.github.io/)                                                                                  |

<a id="robot-data"></a>

### Robot Data and Embodied Benchmarks

| Ref. | Resource | Type / Content | Use in the Survey | Paper / Report | Data / Toolkit |
| --- | --- | --- | --- | --- | --- |
| [111](#ref-111) | **WorldArena** | World-model benchmark | Perception and functional utility | [Source](https://www.sciencedirect.com/science/article/pii/S2666651026000136) / [arXiv](https://arxiv.org/abs/2602.08971) | [Code](https://github.com/tsinghua-fib-lab/WorldArena) / [Data](https://huggingface.co/datasets/WorldArena/WorldArena_Robotwin2.0) |
| [112](#ref-112) | **WorldArena 2.0** | Multimodal and interactive WM benchmark | Visuotactile evaluation, online RL, sim-to-real | [Source](https://arxiv.org/abs/2605.17912) | [Access](https://huggingface.co/datasets/WorldArena/WorldArena2.0/tree/main) |
| [113](#ref-113) | **RoboChallenge** | Real-robot policy benchmark | Embodied-policy evaluation | [Source](https://arxiv.org/abs/2510.17950) | [Evaluation examples](https://github.com/RoboChallenge/RoboChallengeInference) |
| [114](#ref-114) | **RoboCasa365** | Simulation framework and demonstrations | Generalist robot training and evaluation | [Source](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) | [Access](https://github.com/robocasa/robocasa) |
| [115](#ref-115) | **LIBERO-Plus** | VLA robustness benchmark | Perturbed observation, instruction, and environment conditions | [Source](https://www.openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) / [arXiv](https://arxiv.org/abs/2510.13626) | [Access](https://github.com/sylvestf/LIBERO-plus) |
| [116](#ref-116) | **RoboTwin 2.0** | Bimanual simulator, data generator, benchmark | Domain randomization and manipulation | [Source](https://arxiv.org/abs/2506.18088) | [Access](https://robotwin-platform.github.io/) |
| [64](#ref-64) | **MoSim** | Physical motion data and learned simulator | State prediction and model-based RL | [Source](https://arxiv.org/abs/2504.07095) | [Access](https://huggingface.co/datasets/wujiss1/MoSim_Dataset) |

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
| [54](#ref-54) | **4DWorldBench** | 3D/4D generation benchmark | Visual quality, alignment, physical realism, consistency | [Source](https://arxiv.org/abs/2511.19836) | [Project](https://yeppp27.github.io/4DWorldBench.github.io/) / [Code](https://github.com/yeppp27/4dworldbench_code) |
| [117](#ref-117) | **WorldModelBench** | Video world-model benchmark | Instruction following, common sense, physical adherence | [Source](https://arxiv.org/abs/2502.20694) | [Access](https://github.com/WorldModelBench-Team/WorldModelBench) |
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
| [46](#ref-46) | **TD-MPC2** | [Weights](https://www.tdmpc2.com/models) | [Code](https://github.com/nicklashansen/tdmpc2) | Official single-task and multi-task model catalogue. |
| [68](#ref-68) | **RynnVLA-002** | [Weights](https://huggingface.co/Alibaba-DAMO-Academy/RynnVLA-002/tree/main/World_model_512/libero_goal) | [Code](https://github.com/alibaba-damo-academy/RynnVLA-002) | Linked entry is the world model for LIBERO-Goal; the same release also contains VLA and joint models. |
| [71](#ref-71) | **LingBot-VA** | [Weights](https://huggingface.co/robbyant/lingbot-va-base) | [Code](https://github.com/Robbyant/lingbot-va) | Base checkpoint; task-specific post-training weights are separate. |
| [77](#ref-77) | **Fast-WAM** | [Weights](https://huggingface.co/yuanty/fastwam) | [Code](https://github.com/yuantianyuan01/FastWAM) | Released checkpoints and normalization statistics; variants have different inference interfaces. |
| [79](#ref-79) | **Motus2** | [Stage 1 weights](https://huggingface.co/motus-robotics/Motus2_stage1) | [Code](https://github.com/shengshu-ai/Motus2) | The November 2026 release includes the Stage 1 checkpoint and code for video pretraining, video-action pretraining, supervised fine-tuning, and memory training/inference; MBRL and tactile components remain on the release roadmap. |
| [143](#ref-143) | **Oasis** | [Weights](https://huggingface.co/Etched/oasis-500m) | [Code](https://github.com/etched-ai/open-oasis) | Released 500M checkpoint; separate from the larger hosted demonstration. |
| [83](#ref-83) | **WoVR** | [Weights](https://huggingface.co/collections/RLinf/wovr) | - | The supplied Hugging Face URL is a collection of WoVR model checkpoints, not a source-code repository. |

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
| Discrete actions                | Game buttons or finite control commands                                   | Genie [11](#ref-11), IRIS [50](#ref-50), DIAMOND [35](#ref-35) |
| Continuous controls             | Joint, end-effector, or other actuator-related controls                   | PlaNet [2](#ref-2), TD-MPC2 [46](#ref-46), DayDreamer [45](#ref-45) |
| Trajectories and waypoints      | Planned paths, subgoals, or control sequences                             | PIVOT-R [27](#ref-27), Vista [10](#ref-10), Drive-WM [9](#ref-9) |
| Language-conditioned interfaces | Task or goal instructions that condition prediction or action generation  | UniSim [28](#ref-28), RynnVLA-002 [68](#ref-68), OpenWAM [73](#ref-73) |
| Latent actions                  | Learned transition variables inferred from observations                   | Genie [11](#ref-11), AdaWorld [12](#ref-12) |
| Joint and agent-indexed actions | Concurrent interventions and agent-specific action streams                | Khora [84](#ref-84), Gamma-World [85](#ref-85) |
| Plans and interaction latents   | Coordination-relevant future behavior or compressed local representations | Communicating Plans, Not Percepts [15](#ref-15), SeqWM [13](#ref-13), DMAWM [14](#ref-14), IWoL [87](#ref-87) |

<a id="fig-8"></a>

### Research Themes

[![Figure 8: World-model research themes](assets/figures/fig-08-research-themes.png)](assets/figures/fig-08-research-themes.pdf)

**Figure 8.** Research themes grouped into models and methods, planning and applications, data and training, and consistency and efficiency. The graphic summarizes 40 keywords; it is a thematic overview rather than a count of the manuscript's 157 bibliography entries.

[View original PDF](assets/figures/fig-08-research-themes.pdf)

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
| [61](#ref-61) | 2026 | arXiv | **Planning Limits of Latent World Models** | [The planning limits of latent world models](https://arxiv.org/abs/2609.39235) | - | - |
| [153](#ref-153) | 2024 | CVPR | **NeRF2Physics** | [Physical Property Understanding from Language-Embedded Feature Fields](https://openaccess.thecvf.com/content/CVPR2024/html/Zhai_Physical_Property_Understanding_from_Language-Embedded_Feature_Fields_CVPR_2024_paper.html) | [Project](https://ajzhai.github.io/NeRF2Physics/) | [Code](https://github.com/ajzhai/NeRF2Physics) |
| [55](#ref-55) | 2026 | IEEE TPAMI | **Causally-Inspired Evolving World Model (VLN-CE)** | [Toward a Causally-Inspired Evolving World Model for Vision-and-Language Navigation in Continuous Environments](https://doi.org/10.1109/TPAMI.2026.3728426) | - | - |





<a id="reference-index"></a>

## Reference Index

All **157 entries** follow the numbering in `World_Model_Survey_Final.pdf`. Action functions are non-exclusive, so a reference may appear in multiple section tables. Bibliographic text follows the final manuscript; resource links are supplementary.

<a id="ref-1"></a>

**[1] Driving World Models Survey**

Y. Guan et al., “World models for autonomous driving: An initial survey,” IEEE Trans. Intell. Veh., pp. 1–17, 2024.

[Paper](https://arxiv.org/abs/2403.02622)

<a id="ref-2"></a>

**[2] PlaNet**

D. Hafner et al., “Learning latent dynamics for planning from pixels,” in Proc. Int. Conf. Mach. Learn. (ICML), Jun. 2019, pp. 2555–2565. [Online]. Available: https://proceedings.mlr.press/v97/hafner19a.html

[Paper](https://proceedings.mlr.press/v97/hafner19a.html) · [Code](https://github.com/google-research/planet)

<a id="ref-3"></a>

**[3] Dyna**

R. S. Sutton, “Dyna, an integrated architecture for learning, planning, and reacting,” SIGART Bull., vol. 2, no. 4, pp. 160–163, Jul. 1991.

[Paper](https://doi.org/10.1145/122344.122377)

<a id="ref-4"></a>

**[4] MuZero**

J. Schrittwieser et al., “Mastering Atari, Go, chess and shogi by planning with a learned model,” Nature, vol. 588, pp. 604–609, 2020. [Online]. Available: https://api.semanticscholar.org/CorpusID:

[Paper](https://www.nature.com/articles/s41586-020-03051-4)

<a id="ref-5"></a>

**[5] World Models**

D. Ha and J. Schmidhuber, “Recurrent world models facilitate policy evolution,” in Adv. Neural Inf. Process. Syst. (NeurIPS). Red Hook, NY, USA: Curran Associates Inc., Dec. 2018, pp. 2455–2467.

[Paper](https://arxiv.org/abs/1803.10122) · [Project](https://worldmodels.github.io/)

<a id="ref-6"></a>

**[6] OpenVLA**

M. J. Kim et al., “Openvla: An open-source vision-language-action model,” in Proc. Conf. Robot Learn. (CoRL), Nov. 2025, pp. 2679–2713. [Online]. Available: https://proceedings.mlr.press/v270/k im25c.html

[Paper](https://proceedings.mlr.press/v270/kim25c.html)

<a id="ref-7"></a>

**[7] World Action Models Survey**

Q. Shen et al., “World action models: A survey,” 2026, arXiv:2606.20781.

[Paper](https://arxiv.org/abs/2606.20781)

<a id="ref-8"></a>

**[8] RT-2**

B. Zitkovich et al., “RT-2: Vision-language-action models transfer web knowledge to robotic control,” in Proc. Conf. Robot Learn. (CoRL), Nov. 2023, pp. 2165–2183. [Online]. Available: https: //proceedings.mlr.press/v229/zitkovich23a.html

[Paper](https://proceedings.mlr.press/v229/zitkovich23a.html)

<a id="ref-9"></a>

**[9] Drive-WM**

Y. Wang, J. He, L. Fan, H. Li, Y. Chen, and Z. Zhang, “Driving into the future: multiview visual forecasting and planning with world model for autonomous driving,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2024, pp. 14 749–14 759. [Online]. Available: https://openaccess.thecvf.com/content/CVPR2024/html/Wa ng Driving into the Future Multiview Visual Forecasting and Pla nning with CVPR 2024 paper.html

[Paper](https://arxiv.org/abs/2311.17918) · [Project](https://drive-wm.github.io/) · [Code](https://github.com/BraveGroup/Drive-WM)

<a id="ref-10"></a>

**[10] Vista**

S. Gao et al., “Vista: a generalizable driving world model with high fidelity and versatile controllability,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2024, pp. 91 560–91 596.

[Paper](https://arxiv.org/abs/2405.17398) · [Project](https://opendrivelab.com/Vista/) · [Code](https://github.com/OpenDriveLab/Vista)

<a id="ref-11"></a>

**[11] Genie**

J. Bruce et al., “Genie: generative interactive environments,” in Proc. Int. Conf. Mach. Learn. (ICML), ser. Proceedings of Machine Learning Research, Jul. 2024, pp. 4603–4623. [Online]. Available: https://proceedings.mlr.press/v235/bruce24a.html

[Paper](https://proceedings.mlr.press/v235/bruce24a.html)

<a id="ref-12"></a>

**[12] AdaWorld**

S. Gao, S. Zhou, Y. Du, J. Zhang, and C. Gan, “AdaWorld: learning adaptable world models with latent actions,” in Proc. Int. Conf. Mach. Learn. (ICML), Jul. 2025, pp. 18 744–18 771. [Online]. Available: https://proceedings.mlr.press/v267/gao25u.html

[Paper](https://proceedings.mlr.press/v267/gao25u.html) · [Project](https://adaptable-world-model.github.io/) · [Code](https://github.com/Little-Podi/AdaWorld) · [Weights](https://huggingface.co/Little-Podi/AdaWorld)

<a id="ref-13"></a>

**[13] SeqWM**

Z. Zhao et al., “Empowering multi-robot cooperation via sequential world models,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2026, pp. 13 262–13 280. [Online]. Available: https://proceedings.iclr .cc/paper files/paper/2026/file/16415eed5a0a121bfce79924db05d3fe-P aper-Conference.pdf

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/16415eed5a0a121bfce79924db05d3fe-Paper-Conference.pdf) · [Code](https://github.com/zhaozijie2022/seqwm)

<a id="ref-14"></a>

**[14] DMAWM**

D. Xue et al., “Learning disentangled Multi-Agent world model for decentralized control,” in Proc. Int. Conf. Mach. Learn. (ICML). PMLR, Jul. 2026, pp. 143 194–143 215. [Online]. Available: https://proceedings.mlr.press/v306/xue26e.html

[Paper](https://proceedings.mlr.press/v306/xue26e.html) · [Code](https://github.com/DiXue98/DMAWM)

<a id="ref-15"></a>

**[15] Communicating Plans, Not Percepts**

B. Hill, M. K. E. Wei, and J. Thangavel, “Communicating plans, not percepts: Scalable Multi-Agent coordination with embodied world models,” in Proc. NeurIPS Workshop on Embodied World Models, Dec. 2025. [Online]. Available: https://openreview.net/forum?id=yK mzcP83II

[Paper](https://openreview.net/forum?id=yKmzcP83II)

<a id="ref-16"></a>

**[16] Comprehensive WM Survey**

J. Ding et al., “Understanding world or predicting future? a comprehensive survey of world models,” ACM Comput. Surv., vol. 58, no. 3, Sep. 2025.

[Paper](https://doi.org/10.1145/3746449)

<a id="ref-17"></a>

**[17] Learning to Model the World**

Q. Lyu et al., “Learning to model the world: A survey of world models in artificial intelligence,” 2026, techRxiv preprint, doi: 10.36227/techrxiv.177274570.09578608/v1.

[Paper](https://www.techrxiv.org/doi/abs/10.36227/techrxiv.177274570.09578608/v1)

<a id="ref-18"></a>

**[18] Multimodal Generative Models Survey**

Y. Hu et al., “Simulating the real world: A unified survey of multimodal generative models,” IEEE Trans. Pattern Anal. Mach. Intell., vol. 48, no. 9, pp. 11 007–11 026, 2026.

[Paper](https://arxiv.org/abs/2503.04641)

<a id="ref-19"></a>

**[19] World Models Like a Child**

J. Del Ser, J. L. Lobo, H. M¨uller, and A. Holzinger, “World models in artificial intelligence: Sensing, learning, and reasoning like a child,” 2025, arXiv:2503.15168.

[Paper](https://arxiv.org/abs/2503.15168)

<a id="ref-20"></a>

**[20] Specialist to Generalist Survey**

K. Xu et al., “From specialist to generalist: A comprehensive survey on world models,” 2026, techRxiv, version 2, Feb. 2, 2026.

[Paper](https://doi.org/10.36227/techrxiv.176800434.49068726/v2)

<a id="ref-21"></a>

**[21] World Models for VLA Agents**

W. Tan et al., “Towards generalist embodied ai: a survey on world models for vla agents,” 2026, techRxiv preprint, doi: 10.36227/techrxiv.176948355.54623875/v1.

[Paper](https://www.techrxiv.org/doi/abs/10.36227/techrxiv.176948355.54623875/v1)

<a id="ref-22"></a>

**[22] Sora Technical Report**

T. Brooks et al., “Video generation models as world simulators,” OpenAI, 2024, Accessed: Oct. 5, 2026. [Online]. Available: https: //openai.com/index/video-generation-models-as-world-simulators/

[Paper](https://openai.com/index/video-generation-models-as-world-simulators/)

<a id="ref-23"></a>

**[23] Dreamer**

D. Hafner, T. Lillicrap, J. Ba, and M. Norouzi, “Dream to control: Learning behaviors by latent imagination,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2020. [Online]. Available: https://openreview.net/forum?id=S1lOTC4tDS

[Paper](https://openreview.net/forum?id=S1lOTC4tDS) · [Code](https://github.com/danijar/dreamer)

<a id="ref-24"></a>

**[24] V-JEPA 2 / V-JEPA 2-AC**

M. Assran et al., “V-JEPA 2: self-supervised video models enable understanding, prediction and planning,” 2025, arXiv:2506.09985.

[Paper](https://arxiv.org/abs/2506.09985v1) · [Code](https://github.com/facebookresearch/vjepa2) · [Weights](https://huggingface.co/collections/facebook/v-jepa-2)

<a id="ref-25"></a>

**[25] WorldVLA**

J. Cen et al., “Worldvla: towards autoregressive action world model,” 2025, arXiv:2506.21539.

[Paper](https://arxiv.org/abs/2506.21539)

<a id="ref-26"></a>

**[26] DreamX-Phi 1.0**

DreamX Team et al., “DreamX-Phi 1.0: action-conditioned video world model for robotic manipulation,” 2026, arXiv:2608.13489.

[Paper](https://arxiv.org/abs/2608.13489) · [Project](https://github.com/AMAP-ML/DreamX-Phi)

<a id="ref-27"></a>

**[27] PIVOT-R**

K. Zhang et al., “PIVOT-R: primitive-driven waypoint-aware world model for robotic manipulation,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2024, pp. 54 105–54 136.

[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/6164b6e5352c139e9ddc1a98c09e4e4a-Paper-Conference.pdf) · [Code](https://github.com/abliao/PIVOT-R)

<a id="ref-28"></a>

**[28] UniSim**

S. Yang et al., “Learning interactive real-world simulators,” in Proc. Int. Conf. Learn. Represent. (ICLR), May 2024, pp. 45 210–45 234.

[Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/c4d66eae503694424123b93ac0fbaf17-Abstract-Conference.html) · [Project](https://universal-simulator.github.io/unisim/)

<a id="ref-29"></a>

**[29] GWM**

G. Lu et al., “GWM: towards scalable Gaussian world models for robotic manipulation,” in Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV), Oct. 2025, pp. 9263–9274. [Online]. Available: https://openaccess.thecvf.com/content/ICCV2025/html/Lu GWM T owards Scalable Gaussian World Models for Robotic Manipulatio n ICCV 2025 paper.html

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_GWM_Towards_Scalable_Gaussian_World_Models_for_Robotic_Manipulation_ICCV_2025_paper.html) · [Project](https://gaussian-world-model.github.io/) · [Code](https://github.com/Gaussian-World-Model/gaussianwm)

<a id="ref-30"></a>

**[30] Interactive Video World Models**

T. Chen, X. Hu, Z. Ding, and C. Jin, “Learning world models for interactive video generation,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2025, pp. 171 459–171 486.

[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e32310c3acb058d563a6a9e54d0e9000-Abstract-Conference.html) · [Code](https://github.com/yeyutaihan/vrag)

<a id="ref-31"></a>

**[31] Genie 2**

J. Parker-Holder et al., “Genie 2: A large-scale foundation world model,” Google DeepMind Blog, December 2024, accessed: Oct. 5, 2026. [Online]. Available: https://deepmind.google/blog/genie-2-a-lar ge-scale-foundation-world-model/

[Paper](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/)

<a id="ref-32"></a>

**[32] Infinite Worlds**

Z. Gao et al., “Infinite Worlds with Versatile Interactions,” 2026, arXiv:2607.07534.

[Paper](https://arxiv.org/abs/2607.07534) · [Project](https://technology.robbyant.com/lingbot-world-v2) · [Code](https://github.com/Robbyant/lingbot-world-v2)

<a id="ref-33"></a>

**[33] CausalWM**

Z. Xu et al., “CausalWM: causal chain-of-thought reasoning for embodied world model,” 2026, arXiv:2609.23184.

[Paper](https://arxiv.org/abs/2609.23184) · [Project](https://aetherlabsai.github.io/CausalWM/) · [Code](https://github.com/AetherLabsAI/CausalWM)

<a id="ref-34"></a>

**[34] Cosmos**

NVIDIA et al., “Cosmos world foundation model platform for physical AI,” 2025, arXiv:2501.03575.

[Paper](https://arxiv.org/abs/2501.03575v1) · [Code](https://github.com/NVIDIA/cosmos)

<a id="ref-35"></a>

**[35] DIAMOND**

E. Alonso et al., “Diffusion for world modeling: Visual details matter in Atari,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2024, pp. 58 757–58 791.

[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6bdde0373d53d4a501249547084bed43-Abstract-Conference.html) · [Code](https://github.com/eloialonso/diamond)

<a id="ref-36"></a>

**[36] iVideoGPT**

J. Wu et al., “iVideoGPT: interactive VideoGPTs are scalable world models,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2024, pp. 68 082–68 119.

[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7dbb5bfab324e3b86af9bd0df15498dd-Abstract-Conference.html) · [Code](https://github.com/thuml/iVideoGPT)

<a id="ref-37"></a>

**[37] SAMPO**

S. Wang et al., “SAMPO: scale-wise autoregression with motion prompt for generative world models,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2025, pp. 100 544–100 573.

[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/829609778426c334d005d5ab235c2301-Abstract-Conference.html) · [Project](https://sanmumumu.github.io/SAMPO/) · [Code](https://github.com/SanMumumu/SAMPO)

<a id="ref-38"></a>

**[38] DeepVerse**

J. Chen et al., “DeepVerse: 4D autoregressive video generation as a world model,” 2025, arXiv:2506.01103.

[Paper](https://arxiv.org/abs/2506.01103v1) · [Code](https://github.com/SOTAMak1r/DeepVerse)

<a id="ref-39"></a>

**[39] VerseCrafter**

S. Zheng, M. Yin, W. Hu, X. Li, Y. Shan, and Y. Fu, “VerseCrafter: Dynamic realistic video world model with 4D geometric control,” in Proc. of the IEEE/CVF Conf. on Comput. Vis. Pattern Recognit. (CVPR), Jun. 2026, pp. 40 277–40 290.

[Paper](https://arxiv.org/abs/2601.05138) · [Code](https://github.com/TencentARC/VerseCrafter)

<a id="ref-40"></a>

**[40] Transferable Dynamics Priors**

Z. Huang, J. Zhang, H. Liu, C. Zhang, R. Cheng, and L. Zhang, “Learning transferable dynamics priors from action to world modeling,” 2026, arXiv:2606.29501.

[Paper](https://arxiv.org/abs/2606.29501) · [Project](https://logosintelligencelab.github.io/A2World/) · [Code](https://github.com/LogosIntelligenceLab/A2World)

<a id="ref-41"></a>

**[41] RynnWorld-Teleop**

H. Zhao et al., “RynnWorld-Teleop: an action-conditioned world model for digital teleoperation,” 2026, arXiv:2607.06558.

[Paper](https://arxiv.org/abs/2607.06558) · [Project](https://alibaba-damo-academy.github.io/RynnWorld-Teleop.github.io/) · [Code](https://github.com/alibaba-damo-academy/RynnWorld-Teleop)

<a id="ref-42"></a>

**[42] SAMPO++**

S. Wang, S. Zhou, H. Dong, K. Xia, G. Hua, and L. Wang, “Actioncontrolled scale-wise flow matching for embodied world models,” IEEE Trans. Pattern Anal. Mach. Intell., Aug. 26, 2026, early access.

[Paper](https://doi.org/10.1109/TPAMI.2026.3727986) · [Project](https://sanmumumu.github.io/SAMPO_plus_plus/) · [Code](https://github.com/SanMumumu/SAMPO_plus_plus)

<a id="ref-43"></a>

**[43] DreamerV2**

D. Hafner, T. Lillicrap, M. Norouzi, and J. Ba, “Mastering atari with discrete world models,” in Proc. Int. Conf. Learn. Represent. (ICLR), May 2021. [Online]. Available: https://openreview.net/forum?id=0oab wyZbOu

[Paper](https://openreview.net/forum?id=0oabwyZbOu) · [Code](https://github.com/danijar/dreamerv2)

<a id="ref-44"></a>

**[44] DreamerV3**

D. Hafner, J. Pasukonis, J. Ba, and T. Lillicrap, “Mastering diverse control tasks through world models,” Nature, vol. 640, pp. 647–653, 2025.

[Paper](https://www.nature.com/articles/s41586-025-08744-2) · [Code](https://github.com/danijar/dreamerv3)

<a id="ref-45"></a>

**[45] DayDreamer**

P. Wu, A. Escontrela, D. Hafner, P. Abbeel, and K. Goldberg, “DayDreamer: world models for physical robot learning,” in Proc. Conf. Robot Learn. (CoRL), Dec. 2023, pp. 2226–2240. [Online]. Available: https://proceedings.mlr.press/v205/wu23c.html

[Paper](https://proceedings.mlr.press/v205/wu23c.html) · [Code](https://github.com/danijar/daydreamer)

<a id="ref-46"></a>

**[46] TD-MPC2**

N. Hansen, H. Su, and X. Wang, “TD-MPC2: scalable, robust world models for continuous control,” in Proc. Int. Conf. Learn. Represent. (ICLR), May 2024, pp. 47 376–47 405. [Online]. Available: https://proceedings.iclr.cc/paper files/paper/2024/hash/cf73d57b6dcda 32b293df7c2d5341f49-Abstract-Conference.html

[Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html) · [Project](https://www.tdmpc2.com/) · [Code](https://github.com/nicklashansen/tdmpc2) · [Weights](https://www.tdmpc2.com/models)

<a id="ref-47"></a>

**[47] DINO-WM**

G. Zhou, H. Pan, Y. LeCun, and L. Pinto, “DINO-WM: world models on pre-trained visual features enable zero-shot planning,” in Proc. Int. Conf. Mach. Learn. (ICML), Jul. 2025, pp. 79 115–79 135. [Online]. Available: https://proceedings.mlr.press/v267/zhou25t.html

[Paper](https://proceedings.mlr.press/v267/zhou25t.html) · [Project](https://dino-wm.github.io/) · [Code](https://github.com/gaoyuezhou/dino_wm)

<a id="ref-48"></a>

**[48] SOLD**

M. Mosbach, J. N. Ewertz, A. Villar-Corrales, and S. Behnke, “SOLD: slot object-centric latent dynamics models for relational manipulation learning from pixels,” in Proc. Int. Conf. Mach. Learn. (ICML), Jul. 2025, pp. 44 911–44 935. [Online]. Available: https://proceedings.mlr.press/v267/mosbach25a.html

[Paper](https://proceedings.mlr.press/v267/mosbach25a.html) · [Code](https://github.com/maltemosbach/sold)

<a id="ref-49"></a>

**[49] FOCUS**

S. Ferraro, P. Mazzaglia, T. Verbelen, and B. Dhoedt, “FOCUS: objectcentric world models for robotic manipulation,” Front. Neurorobot., vol. 19, 2025.

[Paper](https://doi.org/10.3389/fnbot.2025.1585386) · [Project](https://focus-manipulation.github.io/) · [Code](https://github.com/StefanoFerraro/FOCUS)

<a id="ref-50"></a>

**[50] IRIS**

V. Micheli, E. Alonso, and F. Fleuret, “Transformers are sampleefficient world models,” in Proc. Int. Conf. Learn. Represent. (ICLR), May 2023. [Online]. Available: https://openreview.net/forum?id=vhFu 1Acb0xb

[Paper](https://openreview.net/forum?id=vhFu1Acb0xb) · [Code](https://github.com/eloialonso/iris)

<a id="ref-51"></a>

**[51] STORM**

W. Zhang, G. Wang, J. Sun, Y. Yuan, and G. Huang, “STORM: efficient stochastic transformer based world models for reinforcement learning,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2023, pp. 27 147– 27 166.

[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/5647763d4245b23e6a1cb0a8947b38c9-Abstract.html) · [Code](https://github.com/weipu-zhang/STORM)

<a id="ref-52"></a>

**[52] TWISTER**

M. Burchi and R. Timofte, “Learning transformer-based world models with contrastive predictive coding,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2025, pp. 6949–6970. [Online]. Available: https://proceedings.iclr.cc/paper files/paper/2025/hash/148c0aeea1c5d a82f4fa86a09d4190da-Abstract-Conference.html

[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/148c0aeea1c5da82f4fa86a09d4190da-Abstract-Conference.html) · [Code](https://github.com/burchim/TWISTER)

<a id="ref-53"></a>

**[53] Drama**

W. Wang, I. Dusparic, Y. Shi, K. Zhang, and V. Cahill, “Drama: mamba-enabled model-based reinforcement learning is sample and parameter efficient,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2025, pp. 13 811–13 835. [Online]. Available: https://proceedings.iclr.cc/paper files/paper/2025/hash/bc968adbdff4a2 551649d464b83f264a-Abstract-Conference.html

[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc968adbdff4a2551649d464b83f264a-Abstract-Conference.html) · [Code](https://github.com/realwenlongwang/Drama)

<a id="ref-54"></a>

**[54] 4DWorldBench**

Y. Lu et al., “4DWorldBench: a comprehensive evaluation framework for 3D/4D world generation models,” in Proc. of the IEEE/CVF Conf. on Comput. Vis. Pattern Recognit. (CVPR), Jun. 2026, pp. 34 322– 34 332.

[Paper](https://arxiv.org/abs/2511.19836) · [Project](https://yeppp27.github.io/4DWorldBench.github.io/) · [Code](https://github.com/yeppp27/4dworldbench_code) · [Data / Toolkit](https://yeppp27.github.io/4DWorldBench.github.io/)

<a id="ref-55"></a>

**[55] Causally-Inspired Evolving World Model (VLN-CE)**

X. Yao, J. Gao, and C. Xu, “Toward a causally-inspired evolving world model for vision-and-language navigation in continuous environments,” IEEE Trans. Pattern Anal. Mach. Intell., vol. 48, no. 11, pp. 15 648– 15 664, 2026.

[Paper](https://doi.org/10.1109/TPAMI.2026.3728426)

<a id="ref-56"></a>

**[56] TD-MPC**

N. A. Hansen, H. Su, and X. Wang, “Temporal difference learning for model predictive control,” in Proc. Int. Conf. Mach. Learn. (ICML), Jul. 2022, pp. 8387–8406. [Online]. Available: https://proceedings.mlr.press/v162/hansen22a.html

[Paper](https://proceedings.mlr.press/v162/hansen22a.html) · [Code](https://github.com/nicklashansen/tdmpc)

<a id="ref-57"></a>

**[57] JEPA-WMs**

B. Terver, T.-Y. Yang, J. Ponce, A. Bardes, and Y. LeCun, “What drives success in physical planning with Joint-Embedding predictive world models?” 2026, arXiv:2512.24497.

[Paper](https://arxiv.org/abs/2512.24497) · [Code](https://github.com/facebookresearch/jepa-wms) · [Weights](https://github.com/facebookresearch/jepa-wms#-pretrained-models) · [Data / Toolkit](https://github.com/facebookresearch/jepa-wms)

<a id="ref-58"></a>

**[58] AdaJEPA**

Y. Wang, O. Bounou, Y. LeCun, and M. Ren, “AdaJEPA: An adaptive latent world model,” 2026, arXiv:2606.32026.

[Paper](https://arxiv.org/abs/2606.32026) · [Project](https://agenticlearning.ai/adajepa/) · [Code](https://github.com/agentic-learning-ai-lab/adajepa) · [Weights](https://github.com/agentic-learning-ai-lab/adajepa#released-checkpoints-and-eval-data) · [Data / Toolkit](https://github.com/agentic-learning-ai-lab/adajepa#released-checkpoints-and-eval-data)

<a id="ref-59"></a>

**[59] LeWorldModel**

L. Maes, Q. L. Lidec, D. Scieur, Y. LeCun, and R. Balestriero, “LeWorldModel: stable end-to-end joint-embedding predictive architecture from pixels,” 2026, arXiv:2603.19312.

[Paper](https://arxiv.org/abs/2603.19312) · [Project](https://le-wm.github.io/) · [Code](https://github.com/lucas-maes/le-wm) · [Weights](https://huggingface.co/collections/quentinll/lewm) · [Data / Toolkit](https://huggingface.co/collections/quentinll/lewm)

<a id="ref-60"></a>

**[60] MoWM**

Y. Yu et al., “MoWM: mixture-of-world-models for embodied planning via latent-to-pixel feature modulation,” 2026, arXiv:2509.21797.

[Paper](https://arxiv.org/abs/2509.21797) · [Code](https://github.com/tsinghua-fib-lab/MoWM)

<a id="ref-61"></a>

**[61] Planning Limits of Latent World Models**

A. Alrasheed, B. Azam, and N. Akhtar, “The planning limits of latent world models,” 2026, arXiv:2609.39235.

[Paper](https://arxiv.org/abs/2609.39235)

<a id="ref-62"></a>

**[62] Iso-Dream++**

M. Pan, X. Zhu, Y. Zheng, Y. Wang, and X. Yang, “Model-based reinforcement learning with isolated imaginations,” IEEE Trans. Pattern Anal. Mach. Intell., vol. 46, no. 5, pp. 2788–2803, 2024.

[Paper](https://doi.org/10.1109/TPAMI.2023.3335263) · [Code](https://github.com/panmt/MBRL_with_Isolated_Imaginations)

<a id="ref-63"></a>

**[63] WMPO**

F. Zhu, Z. Yan, Z. Hong, Q. Shou, X. Ma, and S. Guo, “WMPO: world model-based policy optimization for vision-language-action models,” 2025, arXiv:2511.09515.

[Paper](https://arxiv.org/abs/2511.09515) · [Code](https://github.com/WM-PO/WMPO)

<a id="ref-64"></a>

**[64] MoSim**

C. Hao, W. Lu, Y. Xu, and Y. Chen, “Neural motion simulator pushing the limit of world models in reinforcement learning,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2025, pp. 27 608–27 617. [Online]. Available: https://openaccess.thecvf.com/ content/CVPR2025/html/Hao Neural Motion Simulator Pushing the Limit of World Models in CVPR 2025 paper.html

[Paper](https://arxiv.org/abs/2504.07095) · [Project](https://oamics.github.io/mosim_page/) · [Code](https://github.com/OamIcs/MoSim) · [Data / Toolkit](https://huggingface.co/datasets/wujiss1/MoSim_Dataset)

<a id="ref-65"></a>

**[65] DreamGen**

J. Jang et al., “DreamGen: Unlocking generalization in robot learning through video world models,” 2025, arXiv:2505.12705.

[Paper](https://arxiv.org/abs/2505.12705) · [Project](https://research.nvidia.com/labs/gear/dreamgen/) · [Code](https://github.com/NVIDIA/GR00T-Dreams)

<a id="ref-66"></a>

**[66] Dream2Flow**

K. Dharmarajan, W. Huang, J. Wu, L. Fei-Fei, and R. Zhang, “Dream2Flow: Bridging video generation and Open-World manipulation with 3D object flow,” in Proc. IEEE Int. Conf. Robot. Autom. (ICRA), Jun. 2026, pp. 4951–4958, doi: 10.1109/ICRA57385.2026.11697043.

[Paper](https://doi.org/10.1109/ICRA57385.2026.11697043) · [Project](https://dream2flow.github.io/) · [Code](https://github.com/KDharmarajanDev/Dream2Flow)

<a id="ref-67"></a>

**[67] NORA-1.5**

C.-Y. Hung et al., “NORA-1.5: a vision-language-action model trained using world model- and action-based preference rewards,” 2025, arXiv:2511.14659.

[Paper](https://arxiv.org/abs/2511.14659v1) · [Project](https://declare-lab.github.io/nora-1.5) · [Code](https://github.com/declare-lab/nora-1.5)

<a id="ref-68"></a>

**[68] RynnVLA-002**

J. Cen et al., “RynnVLA-002: a unified vision-language-action and world model,” 2025, arXiv:2511.17502.

[Paper](https://arxiv.org/abs/2511.17502) · [Code](https://github.com/alibaba-damo-academy/RynnVLA-002) · [Weights](https://huggingface.co/Alibaba-DAMO-Academy/RynnVLA-002/tree/main/World_model_512/libero_goal)

<a id="ref-69"></a>

**[69] τ0-WM**

P. Zhou et al., “τ0-WM: a unified video-action world model for robotic manipulation,” 2026, arXiv:2606.01027.

[Paper](https://arxiv.org/abs/2606.01027) · [Code](https://github.com/sii-research/tau-0-wm)

<a id="ref-70"></a>

**[70] Motus**

H. Bi et al., “Motus: A unified latent action world model,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2026, pp. 35 101–35 113.

[Paper](https://arxiv.org/abs/2512.13030) · [Project](https://motus-robotics.github.io/motus) · [Code](https://github.com/thu-ml/Motus) · [Weights](https://huggingface.co/motus-robotics/Motus) · [Data / Toolkit](https://huggingface.co/datasets/motus-robotics/DatasetDemo)

<a id="ref-71"></a>

**[71] LingBot-VA**

L. Li et al., “Causal world modeling for robot control,” 2026, arXiv:2601.21998.

[Paper](https://arxiv.org/abs/2601.21998) · [Project](https://technology.robbyant.com/lingbot-va) · [Code](https://github.com/Robbyant/lingbot-va) · [Weights](https://huggingface.co/robbyant/lingbot-va-base)

<a id="ref-72"></a>

**[72] LingBot-VA 2.0**

Q. Zhang et al., “Native video-action pretraining for generalizable robot control,” 2026, arXiv:2607.08639.

[Paper](https://arxiv.org/abs/2607.08639)

<a id="ref-73"></a>

**[73] OpenWAM**

Y. Wang et al., “OpenWAM: an open, modular exploration towards systematic world-action model pretraining,” 2026, arXiv:2609.07398.

[Paper](https://arxiv.org/abs/2609.07398) · [Project](https://openwam-official.github.io/) · [Code](https://github.com/OpenWAM-Official/OpenWAM)

<a id="ref-74"></a>

**[74] ABot-M0.5**

R. Chen et al., “ABot-M0.5: unified mobility-and-manipulation world action model,” 2026, arXiv:2607.00678.

[Paper](https://arxiv.org/abs/2607.00678) · [Code](https://github.com/amap-cvlab/ABot-Manipulation)

<a id="ref-75"></a>

**[75] LiLa-WAM**

F. Yang et al., “LiLa-WAM: lightweight latent reasoning world-action model for robotic manipulation,” 2026, arXiv:2608.03701.

[Paper](https://arxiv.org/abs/2608.03701) · [Project](https://teee000.github.io/LiLa-WAM-page) · [Code](https://github.com/teee000/LiLa-WAM)

<a id="ref-76"></a>

**[76] InternW0-Δ**

X. Miao et al., “InternW0-∆: a world action model bridging predictive dynamics and actions with 20K+ hours of open data,” 2026, arXiv:2609.31394.

[Paper](https://arxiv.org/abs/2609.31394) · [Project](https://internrobotics.github.io/InternW0-Delta/) · [Code](https://github.com/InternRobotics/InternW0-Delta)

<a id="ref-77"></a>

**[77] Fast-WAM**

T. Yuan, Z. Dong, Y. Liu, and H. Zhao, “Fast-WAM: do world action models need test-time future imagination?” 2026, arXiv:2603.16666.

[Paper](https://arxiv.org/abs/2603.16666) · [Project](https://yuantianyuan01.github.io/FastWAM/) · [Code](https://github.com/yuantianyuan01/FastWAM) · [Weights](https://huggingface.co/yuanty/fastwam)

<a id="ref-78"></a>

**[78] Feedback World Model**

T. An et al., “Feedback world model enables precise guidance of diffusion policy,” 2026, arXiv:2605.15705.

[Paper](https://arxiv.org/abs/2605.15705)

<a id="ref-79"></a>

**[79] Motus2**

H. Bi et al., “Motus2: A self-evolving general world model for dexterous manipulation,” 2026, arXiv:2608.30237.

[Paper](https://arxiv.org/abs/2608.30237) · [Project](https://motus-robotics.github.io/motus2/) · [Code](https://github.com/shengshu-ai/Motus2) · [Weights](https://huggingface.co/motus-robotics/Motus2_stage1)

<a id="ref-80"></a>

**[80] AdaWM**

H. Wang et al., “AdaWM: Adaptive world model based planning for autonomous driving,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2025, pp. 85 591–85 615. [Online]. Available: https: //proceedings.iclr.cc/paper files/paper/2025/file/d4c745dcbaf8ef0d7e 145754e31b1516-Paper-Conference.pdf

[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/d4c745dcbaf8ef0d7e145754e31b1516-Paper-Conference.pdf)

<a id="ref-81"></a>

**[81] VLAW**

Y. Guo, T. Lee, L. X. Shi, J. Chen, P. Liang, and C. Finn, “Vlaw: iterative co-improvement of vision-language-action policy and world model,” 2026, arXiv:2602.12063.

[Paper](https://arxiv.org/abs/2602.12063) · [Project](https://sites.google.com/view/vlaw-arxiv) · [Code](https://github.com/Robert-gyj/Ctrl-World)

<a id="ref-82"></a>

**[82] World-VLA-Loop**

X. Liu, Z. Bai, H. Ci, K. Y. Ma, and M. Z. Shou, “World-vla-loop: closed-loop learning of video world model and vla policy,” 2026, arXiv:2602.06508.

[Paper](https://arxiv.org/abs/2602.06508)

<a id="ref-83"></a>

**[83] WoVR**

Z. Jiang et al., “Wovr: world models as reliable simulators for posttraining vla policies with rl,” 2026, arXiv:2602.13977.

[Paper](https://arxiv.org/abs/2602.13977) · [Weights](https://huggingface.co/collections/RLinf/wovr)

<a id="ref-84"></a>

**[84] Khora**

R. Zhao et al., “Population-scalable multi-agent world modeling,” 2026, arXiv:2608.08600.

[Paper](https://arxiv.org/abs/2608.08600) · [Project](https://ophilus.ai/blog/khora)

<a id="ref-85"></a>

**[85] γ-World**

F. Liu et al., “Gamma-world: generative multi-agent world modeling beyond two players,” 2026, arXiv:2605.28816.

[Paper](https://arxiv.org/abs/2605.28816) · [Code](https://github.com/nv-tlabs/Gamma-World)

<a id="ref-86"></a>

**[86] ME-World**

D. Chung et al., “Multi-Agent egocentric world model with FineGrained embodied interaction,” 2026, arXiv:2610.12299.

[Paper](https://arxiv.org/abs/2610.12299) · [Project](https://cvlab-kaist.github.io/ME-World/) · [Code](https://github.com/cvlab-kaist/ME-World)

<a id="ref-87"></a>

**[87] IWoL**

D. Lee, D. Lee, Y. Niu, H. Woo, A. Zhang, and D. Zhao, “Learning to interact in world latent for team coordination,” 2025, arXiv:2509.25550.

[Paper](https://arxiv.org/abs/2509.25550) · [Project](https://dongsuleetech.github.io/projects/IWoL/)

<a id="ref-88"></a>

**[88] MARS / CoVLA**

L. Kang et al., “Advances and innovations in the multi-agent robotic system (mars) challenge,” 2026, arXiv:2601.18733.

[Paper](https://arxiv.org/abs/2601.18733)

<a id="ref-89"></a>

**[89] Ego4D**

K. Grauman et al., “Ego4D: around the world in 3,000 hours of egocentric video,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2022, pp. 18 995–19 012.

[Paper](https://arxiv.org/abs/2110.07058) · [Project](https://ego4d-data.org/) · [Data / Toolkit](https://ego4d-data.org/)

<a id="ref-90"></a>

**[90] EgoDex**

R. Hoque, P. Huang, D. J. Yoon, M. Sivapurapu, and J. Zhang, “EgoDex: learning dexterous manipulation from large-scale egocentric video,” 2026, arXiv:2505.11709.

[Paper](https://arxiv.org/abs/2505.11709) · [Code](https://github.com/apple-aiml-research/ml-egodex) · [Data / Toolkit](https://github.com/apple-aiml-research/ml-egodex)

<a id="ref-91"></a>

**[91] HOI4D**

Y. Liu et al., “Hoi4d: a 4d egocentric dataset for category-level humanobject interaction,” in Proc. of the IEEE/CVF Conf. on Comput. Vis. Pattern Recognit. (CVPR), Jun. 2022, pp. 21 013–21 022.

[Paper](https://arxiv.org/abs/2203.01577) · [Project](https://hoi4d.github.io/) · [Data / Toolkit](https://hoi4d.github.io/)

<a id="ref-92"></a>

**[92] EPIC-KITCHENS-100**

D. Damen et al., “Rescaling egocentric vision: collection, pipeline and challenges for epic-kitchens-100,” Int. J. Comput. Vis. (IJCV), vol. 130, pp. 33–55, 2022. [Online]. Available: https://doi.org/10.100 7/s11263-021-01531-2

[Paper](https://doi.org/10.1007/s11263-021-01531-2) · [Code](https://github.com/epic-kitchens/epic-kitchens-100-annotations) · [Data / Toolkit](https://epic-kitchens.github.io/)

<a id="ref-93"></a>

**[93] Ego-Exo4D**

K. Grauman et al., “Ego-Exo4D: understanding skilled human activity from first- and third-person perspectives,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2024, pp. 19 383–19 400.

[Paper](https://arxiv.org/abs/2311.18259) · [Project](https://ego-exo4d-data.org/) · [Data / Toolkit](https://ego-exo4d-data.org/)

<a id="ref-94"></a>

**[94] Xperience-10M**

The Ropedia Team, “Xperience-10M: the largest human Xperience dataset,” Ropedia, 2026, accessed: Sep. 17, 2026. [Online]. Available: https://ropedia.com/blog/20260316 xperience 10m

[Paper](https://ropedia.com/blog/20260316_xperience_10m) · [Project](https://ropedia.com/blog/20260316_xperience_10m) · [Data / Toolkit](https://huggingface.co/datasets/ropedia-ai/xperience-10m)

<a id="ref-95"></a>

**[95] EgoLive**

Y. Li et al., “Egolive: a large-scale egocentric dataset from real-world human tasks,” 2026, arXiv:2604.23570.

[Paper](https://arxiv.org/abs/2604.23570)

<a id="ref-96"></a>

**[96] EgoLife**

J. Yang et al., “Egolife: towards egocentric life assistant,” in Proc. of the IEEE/CVF Conf. on Comput. Vis. Pattern Recognit. (CVPR), Jun. 2025, pp. 28 885–28 900.

[Paper](https://arxiv.org/abs/2503.03803) · [Project](https://egolife-ai.github.io/) · [Code](https://github.com/EvolvingLMMs-Lab/EgoLife) · [Data / Toolkit](https://egolife-ai.github.io/)

<a id="ref-97"></a>

**[97] Kairos**

Kairos Team et al., “Kairos: A regret-aware native world-action model stack for physical ai,” 2026, arXiv:2606.16533.

[Paper](https://arxiv.org/abs/2606.16533) · [Code](https://github.com/DAXIAORobotics/kairos)

<a id="ref-98"></a>

**[98] RLVR-World**

J. Wu, S. Yin, N. Feng, and M. Long, “RLVR-World: training world models with reinforcement learning,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2025, pp. 125 312–125 350, doi: 10.52202/0857134177.

[Paper](https://arxiv.org/abs/2505.13934) · [Code](https://github.com/thuml/RLVR-World)

<a id="ref-99"></a>

**[99] Cosmos 3**

NVIDIA, “NVIDIA launches Cosmos 3, the open frontier foundation model for physical AI,” NVIDIA Newsroom, 2026, accessed: Oct. 5, 2026. [Online]. Available: https://nvidianews.nvidia.com/news/nvidi a-launches-cosmos-3-the-open-frontier-foundation-model-for-physica l-ai

[Paper](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai)

<a id="ref-100"></a>

**[100] Qwen-RobotWorld**

J. Zhang et al., “Qwen-robotworld technical report: Unifying embodied world modeling through language-conditioned video generation,” 2026, arXiv:2606.17030.

[Paper](https://arxiv.org/abs/2606.17030)

<a id="ref-101"></a>

**[101] Xiaomi-Robotics-U0**

X. Li et al., “Xiaomi-robotics-u0: Unified embodied synthesis with world foundation model,” 2026, arXiv:2607.11643.

[Paper](https://arxiv.org/abs/2607.11643) · [Code](https://github.com/XiaomiRobotics/Xiaomi-Robotics-U0)

<a id="ref-102"></a>

**[102] GigaWorld-0**

GigaWorld Team et al., “Gigaworld-0: world models as data engine to empower embodied ai,” 2025, arXiv:2511.19861.

[Paper](https://arxiv.org/abs/2511.19861) · [Project](https://gigaworld0.github.io/) · [Code](https://github.com/open-gigaai/giga-world-0)

<a id="ref-103"></a>

**[103] GE-Sim 2.0**

B. Qiu et al., “Ge-sim 2.0: a roadmap towards comprehensive closed-loop video world simulators for robotic manipulation,” 2026, arXiv:2605.27491.

[Paper](https://arxiv.org/abs/2605.27491)

<a id="ref-104"></a>

**[104] BWM**

BWM Team, “Bwm: a low-cost high-fidelity world simulator for robot learning,” 2026, arXiv:2607.29302.

[Paper](https://arxiv.org/abs/2607.29302)

<a id="ref-105"></a>

**[105] Magic-W0**

X. Chen et al., “Magic-w0: A structured world-action foundation model for physical intelligence,” 2026, arXiv:2609.39870.

[Paper](https://arxiv.org/abs/2609.39870) · [Project](https://embodied.magiclab.top/works/wam/magic-w0/index.html) · [Code](https://github.com/MagiclabRobotics/Magic-W0)

<a id="ref-106"></a>

**[106] InternW0**

J. Cai et al., “Internw0: A foundational physical world model for efficient real-world interactions,” 2026, arXiv:2609.27656.

[Paper](https://arxiv.org/abs/2609.27656)

<a id="ref-107"></a>

**[107] FlowDreamer**

J. Guo, X. Ma, Y. Wang, M. Yang, H. Liu, and Q. Li, “Flowdreamer: a rgb-d world model with flow-based motion representations for robot manipulation,” IEEE Robot. Autom. Lett. (RAL), vol. 11, no. 3, pp. 2466–2473, 2026.

[Paper](https://arxiv.org/abs/2505.10075) · [Project](https://sharinka0715.github.io/FlowDreamer/) · [Code](https://github.com/sharinka0715/FlowDreamer)

<a id="ref-108"></a>

**[108] WristWorld**

Z. Qian et al., “Wristworld: generating wrist-views via 4d world models for robotic manipulation,” 2025, arXiv:2510.07313.

[Paper](https://arxiv.org/abs/2510.07313)

<a id="ref-109"></a>

**[109] Dyn-O**

Z. Wang, K. Wang, L. Zhao, P. Stone, and J. Bian, “Dyn-O: building structured world models with object-centric representations,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2025, pp. 121 788–121 812, doi: 10.52202/085713-4060.

[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/b03b9ec80fc599bb5161746edff0f322-Paper-Conference.pdf)

<a id="ref-110"></a>

**[110] WorldScape Policy 2.0**

H. Su et al., “WorldScape policy 2.0: empowering steerable world action modeling with reasoning-augmented memory,” 2026, arXiv:2607.18840.

[Paper](https://arxiv.org/abs/2607.18840)

<a id="ref-111"></a>

**[111] WorldArena**

Y. Shang et al., “Worldarena: A unified benchmark for evaluating perception and functional utility of embodied world models,” AI Open, vol. 7, pp. 208–226, 2026.

[Paper](https://www.sciencedirect.com/science/article/pii/S2666651026000136) · [Code](https://github.com/tsinghua-fib-lab/WorldArena) · [Data / Toolkit](https://huggingface.co/datasets/WorldArena/WorldArena_Robotwin2.0)

<a id="ref-112"></a>

**[112] WorldArena 2.0**

Y. Shang et al., “WorldArena 2.0: extending embodied world model benchmarking on modality, functionality and platform,” 2026, arXiv:2605.17912.

[Paper](https://arxiv.org/abs/2605.17912) · [Project](https://world-arena.ai/) · [Code](https://github.com/WorldArena2/WorldArena-2.0) · [Data / Toolkit](https://huggingface.co/datasets/WorldArena/WorldArena2.0/tree/main)

<a id="ref-113"></a>

**[113] RoboChallenge**

A. Yakefu et al., “Robochallenge: large-scale real-robot evaluation of embodied policies,” 2025, arXiv:2510.17950.

[Paper](https://arxiv.org/abs/2510.17950) · [Code](https://github.com/RoboChallenge/RoboChallengeInference) · [Data / Toolkit](https://github.com/RoboChallenge/RoboChallengeInference)

<a id="ref-114"></a>

**[114] RoboCasa365**

S. Nasiriany, S. Nasiriany, A. Maddukuri, and Y. Zhu, “Robocasa365: a large-scale simulation framework for training and benchmarking generalist robots,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2026, pp. 98 643–98 667. [Online]. Available: https://proceedings.iclr .cc/paper files/paper/2026/file/a05003fdb1e9562ab0c0a9719ea4de10 -Paper-Conference.pdf

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) · [Code](https://github.com/robocasa/robocasa) · [Data / Toolkit](https://github.com/robocasa/robocasa)

<a id="ref-115"></a>

**[115] LIBERO-Plus**

S. Fei et al., “Libero-plus: a progressive robustness benchmark for visual-language-action models,” in Proc. of the IEEE/CVF Conf. on Comput. Vis. Pattern Recognit. (CVPR), Jun. 2026, pp. 38 574–38 583.

[Paper](https://www.openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) · [Code](https://github.com/sylvestf/LIBERO-plus) · [Data / Toolkit](https://github.com/sylvestf/LIBERO-plus)

<a id="ref-116"></a>

**[116] RoboTwin 2.0**

T. Chen et al., “Robotwin 2.0: A scalable data generator and benchmark with strong domain randomization for robust bimanual robotic manipulation,” 2025, arXiv:2506.18088.

[Paper](https://arxiv.org/abs/2506.18088) · [Project](https://robotwin-platform.github.io/) · [Code](https://github.com/RoboTwin-Platform/RoboTwin) · [Data / Toolkit](https://robotwin-platform.github.io/)

<a id="ref-117"></a>

**[117] WorldModelBench**

D. Li et al., “WorldModelBench: judging video generation models as world models,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2025, pp. 61 064–61 088.

[Paper](https://arxiv.org/abs/2502.20694) · [Project](https://worldmodelbench-team.github.io/) · [Code](https://github.com/WorldModelBench-Team/WorldModelBench)

<a id="ref-118"></a>

**[118] GAIA-1**

A. Hu et al., “GAIA-1: A generative world model for autonomous driving,” 2023, arXiv:2309.17080.

[Paper](https://arxiv.org/abs/2309.17080)

<a id="ref-119"></a>

**[119] SceneDiffuser++**

S. Tan et al., “SceneDiffuser++: city-scale traffic simulation via a generative world model,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2025, pp. 1570–1580. [Online]. Available: https://openaccess.thecvf.com/content/CVPR2025/html/Ta n SceneDiffuser City-Scale Traffic Simulation via a Generative W orld Model CVPR 2025 paper.html

[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Tan_SceneDiffuser_City-Scale_Traffic_Simulation_via_a_Generative_World_Model_CVPR_2025_paper.html)

<a id="ref-120"></a>

**[120] GaussianWorld**

S. Zuo, W. Zheng, Y. Huang, J. Zhou, and J. Lu, “GaussianWorld: gaussian world model for streaming 3D occupancy prediction,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2025, pp. 6772–6781.

[Paper](https://arxiv.org/abs/2412.10373) · [Code](https://github.com/zuosc19/GaussianWorld)

<a id="ref-121"></a>

**[121] OccWorld**

W. Zheng, W. Chen, Y. Huang, B. Zhang, Y. Duan, and J. Lu, “OccWorld: learning a 3D occupancy world model for autonomous driving,” in Proc. Eur. Conf. Comput. Vis. (ECCV), Sep./Oct. 2024, pp. 55–72.

[Paper](https://arxiv.org/abs/2311.16038) · [Project](https://wzzheng.net/OccWorld/) · [Code](https://github.com/wzzheng/OccWorld)

<a id="ref-122"></a>

**[122] Copilot4D**

L. Zhang, Y. Xiong, Z. Yang, S. Casas, R. Hu, and R. Urtasun, “Copilot4D: Learning unsupervised world models for autonomous driving via discrete diffusion,” in Proc. Int. Conf. Learn. Represent. (ICLR), May 2024, pp. 7269–7299. [Online]. Available: https: //proceedings.iclr.cc/paper files/paper/2024/file/1d41343cf93afd6456 db3d1820ce1a58-Paper-Conference.pdf

[Paper](https://proceedings.iclr.cc/paper_files/paper/2024/file/1d41343cf93afd6456db3d1820ce1a58-Paper-Conference.pdf)

<a id="ref-123"></a>

**[123] UniWorld**

C. Min, D. Zhao, L. Xiao, Y. Nie, and B. Dai, “Uniworld: autonomous driving pre-training via world models,” 2023, arXiv:2308.07234.

[Paper](https://arxiv.org/abs/2308.07234)

<a id="ref-124"></a>

**[124] UniSim (Sensor Simulation)**

Z. Yang et al., “Unisim: a neural closed-loop sensor simulator,” in Proc. of the IEEE/CVF Conf. on Comput. Vis. Pattern Recognit. (CVPR), Jun. 2023, pp. 1389–1399.

<a id="ref-125"></a>

**[125] DriveDreamer**

X. Wang, Z. Zhu, G. Huang, C. Xinze, J. Zhu, and J. Lu, “DriveDreamer: towards real-world-driven world models for autonomous driving,” in Proc. Eur. Conf. Comput. Vis. (ECCV), Sep./Oct. 2024, pp. 55–72.

[Paper](https://mlanthology.org/eccv/2024/wang2024eccv-drivedreamer/) · [Code](https://github.com/JeffWang987/DriveDreamer)

<a id="ref-126"></a>

**[126] LAW**

Y. Li et al., “Enhancing end-to-end autonomous driving with latent world model,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2025, pp. 42 942–42 959. [Online]. Available: https://proceedings.iclr .cc/paper files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d01 9-Abstract-Conference.html

[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d019-Abstract-Conference.html) · [Code](https://github.com/BraveGroup/LAW)

<a id="ref-127"></a>

**[127] Hermes++**

X. Zhou et al., “Hermes++: Toward a unified driving world model for 3D scene understanding and generation,” IEEE Trans. Pattern Anal. Mach. Intell., Sep. 18, 2026, early access.

[Paper](https://doi.org/10.1109/TPAMI.2026.3735606) · [Code](https://github.com/H-EmbodVis/HERMESV2)

<a id="ref-128"></a>

**[128] Alpamayo-R1**

Y. Wang et al., “Alpamayo-R1: bridging reasoning and action prediction for generalizable autonomous driving in the long tail,” 2025, arXiv:2511.00088.

[Paper](https://arxiv.org/abs/2511.00088)

<a id="ref-129"></a>

**[129] NVIDIA OmniDreams**

A. Basant et al., “Nvidia omnidreams: Real-time generative world model for closed-loop autonomous vehicle simulation,” 2026, arXiv:2606.03159.

[Paper](https://arxiv.org/abs/2606.03159)

<a id="ref-130"></a>

**[130] Waymo World Model**

C. M. Jiang, X. Masotto, and B. Sun, “The Waymo World Model: A new frontier for autonomous driving simulation,” 2026, waymo. [Online]. Available: https://waymo.com/blog/2026/02/the-waymo-wor ld-model-a-new-frontier-for-autonomous-driving-simulation/

[Paper](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation/)

<a id="ref-131"></a>

**[131] Xiaomi Auto World Model**

L. Zhou et al., “Xiaomi auto world model: A joint world model integrating reconstruction and generation for autonomous driving,” 2026, arXiv:2605.18137.

[Paper](https://arxiv.org/abs/2605.18137)

<a id="ref-132"></a>

**[132] nuScenes**

H. Caesar et al., “nuScenes: A multimodal dataset for autonomous driving,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2020, pp. 11 621–11 631.

[Paper](https://arxiv.org/abs/1903.11027) · [Project](https://www.nuscenes.org/) · [Code](https://github.com/nutonomy/nuscenes-devkit) · [Data / Toolkit](https://www.nuscenes.org/)

<a id="ref-133"></a>

**[133] Waymo Open Motion Dataset**

S. Ettinger et al., “Large scale interactive motion forecasting for autonomous driving: The Waymo open motion dataset,” 2021, arXiv:2104.10133.

[Paper](https://arxiv.org/abs/2104.10133) · [Project](https://waymo.com/open/) · [Code](https://github.com/waymo-research/waymo-open-dataset) · [Data / Toolkit](https://waymo.com/open/)

<a id="ref-134"></a>

**[134] Occ3D**

X. Tian et al., “Occ3D: a large-scale 3D occupancy prediction benchmark for autonomous driving,” in Adv. Neural Inf. Process. Syst. (NeurIPS), Dec. 2023, pp. 64 318–64 330.

[Paper](https://arxiv.org/abs/2304.14365) · [Project](https://tsinghua-mars-lab.github.io/Occ3D/)

<a id="ref-135"></a>

**[135] UniOcc**

Y. Wang et al., “Uniocc: a Unified Benchmark for Occupancy Forecasting and Prediction in Autonomous Driving,” in Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV), Oct. 2025, pp. 25 560–25 570.

[Paper](https://uniocc.github.io/) · [Project](https://uniocc.github.io/)

<a id="ref-136"></a>

**[136] DrivingGen**

Y. Zhou, H. Shao, L. Wang, Z. Zong, H. Li, and S. Waslander, “DrivingGen: A comprehensive benchmark for generative video world models in autonomous driving,” in Proc. Int. Conf. Learn. Represent. (ICLR), Apr. 2026, pp. 103 502–103 524.

[Paper](https://arxiv.org/abs/2601.01528) · [Project](https://drivinggen-bench.github.io/)

<a id="ref-137"></a>

**[137] WorldLens**

A. Liang et al., “WorldLens: full-spectrum evaluations of driving world models in real world,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2026, pp. 36 385–36 399.

[Paper](https://arxiv.org/abs/2512.10958) · [Code](https://github.com/worldbench/WorldLens)

<a id="ref-138"></a>

**[138] CARLA Simulator**

A. Dosovitskiy, G. Ros, F. Codevilla, A. Lopez, and V. Koltun, “CARLA: an open urban driving simulator,” in Proc. Conf. Robot Learn. (CoRL), Nov. 2017, pp. 1–16. [Online]. Available: https://proceedings.mlr.press/v78/dosovitskiy17a.html

[Paper](https://proceedings.mlr.press/v78/dosovitskiy17a.html)

<a id="ref-139"></a>

**[139] CARLA Leaderboard 2.0**

CARLA Autonomous Driving Leaderboard, “Evaluation criteria for the leaderboard 2.0,” n.d., Accessed: Oct. 5, 2026. [Online]. Available: https://leaderboard.carla.org/evaluation v2 0/

[Paper](https://leaderboard.carla.org/evaluation_v2_0/) · [Project](https://leaderboard.carla.org/evaluation_v2_0/)

<a id="ref-140"></a>

**[140] nuPlan**

H. Caesar et al., “NuPlan: a closed-loop ML-based planning benchmark for autonomous vehicles,” 2022, arXiv:2106.11810.

[Paper](https://arxiv.org/abs/2106.11810) · [Code](https://github.com/NVlabs/nuplan-devkit) · [Data / Toolkit](https://github.com/NVlabs/nuplan-devkit)

<a id="ref-141"></a>

**[141] LingoQA**

A. Marcu et al., “LingoQA: visual question answering for autonomous driving,” in Proc. Eur. Conf. Comput. Vis. (ECCV), Sep./Oct. 2024, pp. 252–269.

[Paper](https://arxiv.org/abs/2312.14115) · [Code](https://github.com/wayveai/LingoQA) · [Data / Toolkit](https://github.com/wayveai/LingoQA)

<a id="ref-142"></a>

**[142] GameNGen**

D. Valevski, Y. Leviathan, M. Arar, and S. Fruchter, “Diffusion models are real-time game engines,” 2025, arXiv:2408.14837.

[Paper](https://arxiv.org/abs/2408.14837)

<a id="ref-143"></a>

**[143] Oasis**

Decart AI, “Oasis: a universe in a transformer,” Oasis Project, 2024, accessed: Oct. 5, 2026. [Online]. Available: https://oasis-model.githu b.io/

[Paper](https://oasis-model.github.io/) · [Project](https://oasis-model.github.io/) · [Code](https://github.com/etched-ai/open-oasis) · [Weights](https://huggingface.co/Etched/oasis-500m)

<a id="ref-144"></a>

**[144] Simulus (formerly M³)**

L. Cohen, K. Wang, B. Kang, U. Gadot, and S. Mannor, “Simulus: combining improvements in sample-efficient world model agents,” 2026, arXiv:2502.11537.

[Paper](https://arxiv.org/abs/2502.11537) · [Code](https://github.com/leor-c/Simulus)

<a id="ref-145"></a>

**[145] Genie 3**

Google DeepMind, “Genie 3: a new frontier for world models,” Google DeepMind, 2025, accessed: Oct. 5, 2026. [Online]. Available: https: //deepmind.google/blog/genie-3-a-new-frontier-for-world-models/

[Paper](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)

<a id="ref-146"></a>

**[146] HY-World 2.0**

T. HY-World et al., “Hy-world 2.0: a multi-modal world model for reconstructing, generating, and simulating 3d worlds,” 2026, arXiv:2604.14268.

[Paper](https://arxiv.org/abs/2604.14268)

<a id="ref-147"></a>

**[147] SimPLe**

L. Kaiser et al., “Model-based reinforcement learning for Atari,” 2024, arXiv:1903.00374.

[Paper](https://arxiv.org/abs/1903.00374)

<a id="ref-148"></a>

**[148] iWorld-Bench**

J. Fang et al., “iWorld-Bench: A benchmark for interactive world models with a unified action generation framework,” in Proc. Int. Conf. Mach. Learn. (ICML), Jul. 6–11, 2026, pp. 29 222–29 255. [Online]. Available: https://proceedings.mlr.press/v306/fang26l.html

[Paper](https://proceedings.mlr.press/v306/fang26l.html) · [Project](https://iworld-bench.com/) · [Code](https://github.com/EmbodiedCity/iWorld-Bench) · [Data / Toolkit](https://huggingface.co/datasets/EmbodiedCity/iWorld-Bench-Dataset)

<a id="ref-149"></a>

**[149] WorldRoamBench**

T.-B. Xu et al., “WorldRoamBench: an open-world benchmark for long-horizon stability of interactive world models,” 2026, arXiv:2606.31672.

[Paper](https://arxiv.org/abs/2606.31672) · [Data / Toolkit](https://worldroam.amap.com/)

<a id="ref-150"></a>

**[150] PlayWorld**

K. Ding et al., “PlayWorld: benchmarking world models with agent players over long-horizon objectives,” 2026, arXiv:2608.13552.

[Paper](https://arxiv.org/abs/2608.13552) · [Code](https://github.com/hku-sail/PlayWorld)

<a id="ref-151"></a>

**[151] Craftax**

M. Matthews et al., “Craftax: a lightning-fast benchmark for open-ended reinforcement learning,” in Proc. Int. Conf. Mach. Learn. (ICML), Jul. 2024, pp. 35 104–35 137. [Online]. Available: https://proceedings.mlr.press/v235/matthews24a.html

[Paper](https://proceedings.mlr.press/v235/matthews24a.html) · [Code](https://github.com/MichaelTMatthews/Craftax)

<a id="ref-152"></a>

**[152] GR00T N1.5**

NVIDIA, “GR00T N1.5: an improved open foundation model for generalist humanoid robots,” NVIDIA Research, 2025, accessed: Sep. 18, 2026. [Online]. Available: https://research.nvidia.com/labs/gear/gr 00t-n1 5/

[Paper](https://research.nvidia.com/labs/gear/gr00t-n1_5/) · [Code](https://github.com/NVIDIA/Isaac-GR00T)

<a id="ref-153"></a>

**[153] NeRF2Physics**

A. J. Zhai et al., “Physical property understanding from languageembedded feature fields,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2024, pp. 28 296–28 305. [Online]. Available: https://openaccess.thecvf.com/content/CVPR2024/html/Zh ai Physical Property Understanding from Language-Embedded Fea ture Fields CVPR 2024 paper.html

[Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhai_Physical_Property_Understanding_from_Language-Embedded_Feature_Fields_CVPR_2024_paper.html) · [Project](https://ajzhai.github.io/NeRF2Physics/) · [Code](https://github.com/ajzhai/NeRF2Physics)

<a id="ref-154"></a>

**[154] RehearseVLA**

J. Xiao et al., “RehearseVLA: simulated post-training for VLAs with physically-consistent world model,” in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Jun. 2026, pp. 20 867–20 877.

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_RehearseVLA_Simulated_Post-Training_for_VLAs_with_Physically-Consistent_World_Model_CVPR_2026_paper.html)

<a id="ref-155"></a>

**[155] WorldSample**

Y. Xue et al., “WorldSample: Closed-loop real-robot RL with world modelling,” 2026, arXiv:2607.02431.

[Paper](https://arxiv.org/abs/2607.02431v1)

<a id="ref-156"></a>

**[156] XeWorld**

Y. Chen et al., “Xeworld: can action-conditioned world models generalize to unseen robot embodiments?” 2026, arXiv:2608.05799.

[Paper](https://arxiv.org/abs/2608.05799)

<a id="ref-157"></a>

**[157] Embodied AI Safety Survey**

X. Li et al., “Safety in embodied AI: a survey of risks, attacks, and defenses,” 2026, arXiv:2605.02900.

[Paper](https://arxiv.org/abs/2605.02900)

<a id="contributing"></a>

## Contributing

Suggestions and corrections are welcome. For a new resource, provide its full title, publication year and venue, paper or technical-report URL, official project or author-repository URL, and the relevant survey section. Identify whether the submission adds code, model weights, a dataset, an evaluation toolkit, or a demonstration.

Please keep multiple roles explicit, distinguish author implementations from third-party reproductions, and mark unreleased resources accurately.

<a id="citation"></a>

## Citation

The companion survey is titled **Toward an Action-Centric Understanding of World Models: A Survey**. Its author list in `final` is Zhiqi Zhang, Tianyi Liu, Junjie Gao, Zhihan Fu, Sifan Xiang, Hanlin Kong, Jianzhe Gao, Tianyu Shen, Zhiwei Li, Yongming Han, Zhiying Jiang, Wenguan Wang, Huaping Liu, and Kunfeng Wang.

A public paper link and archival BibTeX entry can be added when available. No publication venue, acceptance announcement, DOI, or repository URL is implied by this resource collection.
