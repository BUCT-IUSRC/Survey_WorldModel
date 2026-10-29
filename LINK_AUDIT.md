# Update to verse3.5 (October 29, 2026)

All 132 previous entries are retained and remapped to the manuscript numbering; 18 entries are added, for 150 numbered entries. README, JSON, and CSV share the same IDs. Existing artwork is preserved. Kunfeng Wang is added to the author list, following the manuscript.

Selected primary-source checks cover new papers, publisher records, author projects and repositories; unconfirmed code/data links remain blank. Existing link verification dates remain historical. Years generally follow the manuscript; OccWorld uses ECCV 2024 with its 2025 proceedings year explained below.

M3 [49] and Simulus [138] share one arXiv identifier under different title/version records; they remain separately indexed to preserve the manuscript bibliography. Plain legacy reference numbers in the action-representation summary were corrected by work identity. Section V is aligned with the four current challenge subsections.

Publisher HTML fetches for SceneDiffuser++ and NeRF2Physics returned 403, and the FOCUS DOI timed out. Their bibliographic details are supported by the publisher PDFs or author repositories; these HTML/DOI links are not reported as successfully fetched.

## Added entries

- [19] **Sora Technical Report** (foundations, foundation-models): Background on video world simulation; not evidence of an executable action interface. Sources: https://openai.com/index/video-generation-models-as-world-simulators/
- [36] **VerseCrafter** (observation): 4D geometric control over camera and object motion. Sources: https://arxiv.org/abs/2601.05138, https://github.com/TencentARC/VerseCrafter
- [44] **FOCUS** (latent, robotics): Object-centric dynamics for manipulation and exploration. Sources: https://doi.org/10.3389/fnbot.2025.1585386, https://github.com/StefanoFerraro/FOCUS, https://focus-manipulation.github.io/
- [49] **M3** (latent): Earlier title/version of the work also cited as Simulus [138]; preserved as a separate numbered bibliography entry. Sources: https://arxiv.org/abs/2502.11537, https://github.com/leor-c/M3
- [56] **MoWM** (planning, robotics): Manuscript year is 2026; initial arXiv identifier is from 2025. Sources: https://arxiv.org/abs/2509.21797, https://github.com/tsinghua-fib-lab/MoWM
- [62] **NORA-1.5** (imagination, robotics): Uses world-model- and action-based preference rewards; distinct from learning only from imagined returns. Sources: https://arxiv.org/abs/2511.14659v1, https://github.com/declare-lab/nora-1.5, https://declare-lab.github.io/nora-1.5
- [63] **WorldVLA** (integrated, robotics): Original WorldVLA paper; distinguish from its successor RynnVLA-002. Sources: https://arxiv.org/abs/2506.21539
- [68] **LingBot-VA 2.0** (integrated, robotics): Native video-action pretraining; official code link not independently confirmed in this update. Sources: https://arxiv.org/abs/2607.08639
- [93] **RLVR-World** (foundation-models): Training paradigm: optimizes world-model predictions with verifiable rewards; not execution-feedback policy refinement. Sources: https://arxiv.org/abs/2505.13934, https://github.com/thuml/RLVR-World
- [114] **GAIA-1** (driving): Generative driving world model. Sources: https://arxiv.org/abs/2309.17080
- [115] **SceneDiffuser++** (driving): City-scale traffic simulation. Distinct from the CVPR 2023 SceneDiffuser project. Sources: https://openaccess.thecvf.com/content/CVPR2025/html/Tan_SceneDiffuser_City-Scale_Traffic_Simulation_via_a_Generative_World_Model_CVPR_2025_paper.html
- [116] **GaussianWorld** (driving): Streaming 3D occupancy prediction; distinct from the robotic Gaussian world model GWM. Sources: https://arxiv.org/abs/2412.10373, https://github.com/zuosc19/GaussianWorld
- [117] **OccWorld** (driving): ECCV 2024 conference; manuscript bibliography lists the proceedings publication year as 2025. Sources: https://arxiv.org/abs/2311.16038, https://github.com/wzzheng/OccWorld, https://wzzheng.net/OccWorld/
- [121] **LAW** (driving, integrated): Latent world modeling for end-to-end autonomous driving. Sources: https://proceedings.iclr.cc/paper_files/paper/2025/hash/6aa4967920e495e90aeeaa3acf18d019-Abstract-Conference.html, https://github.com/BraveGroup/LAW
- [126] **Occ3D** (driving-data): 3D occupancy prediction benchmark; not by itself an action-conditioned simulation fidelity benchmark. Sources: https://arxiv.org/abs/2304.14365, https://tsinghua-mars-lab.github.io/Occ3D/
- [127] **UniOcc** (driving-data): Unified occupancy prediction and forecasting benchmark. Sources: https://uniocc.github.io/, https://uniocc.github.io/
- [130] **CARLA Simulator** (driving-data): Simulator paper; separate from CARLA Leaderboard 2.0 [131]. Sources: https://proceedings.mlr.press/v78/dosovitskiy17a.html
- [146] **NeRF2Physics** (challenges): Physical-property estimation as supporting context, rather than an action-conditioned dynamics model. Sources: https://openaccess.thecvf.com/content/CVPR2024/html/Zhai_Physical_Property_Understanding_from_Language-Embedded_Feature_Fields_CVPR_2024_paper.html, https://github.com/ajzhai/NeRF2Physics, https://ajzhai.github.io/NeRF2Physics/

## Reference numbering changes

| verse2.5 | verse3.5 | Work |
| --- | --- | --- |
| 1 | 1 | Driving World Models Survey |
| 2 | 2 | PlaNet |
| 3 | 3 | Dyna |
| 4 | 4 | MuZero |
| 5 | 5 | World Models |
| 6 | 6 | OpenVLA |
| 7 | 7 | World Action Models Survey |
| 8 | 8 | RT-2 |
| 9 | 9 | Drive-WM |
| 10 | 10 | Vista |
| 11 | 11 | Genie |
| 12 | 12 | AdaWorld |
| 13 | 13 | SeqWM |
| 14 | 14 | DMAWM |
| 15 | 15 | Communicating Plans, Not Percepts |
| 16 | 16 | Comprehensive WM Survey |
| 17 | 17 | Learning to Model the World |
| 18 | 18 | World Models for VLA Agents |
| 19 | 20 | Dreamer |
| 20 | 21 | TD-MPC2 |
| 21 | 22 | DreamX-Phi 1.0 |
| 22 | 23 | PIVOT-R |
| 23 | 24 | UniSim |
| 24 | 25 | GWM |
| 25 | 26 | Interactive Video World Models |
| 26 | 27 | Genie 2 |
| 27 | 28 | UniSim (Sensor Simulation) |
| 28 | 29 | CausalWM |
| 29 | 30 | Infinite Worlds |
| 30 | 31 | Cosmos |
| 31 | 32 | DIAMOND |
| 32 | 33 | iVideoGPT |
| 33 | 34 | SAMPO |
| 34 | 35 | DeepVerse |
| 35 | 37 | RynnWorld-Teleop |
| 36 | 38 | Transferable Dynamics Priors |
| 37 | 39 | DayDreamer |
| 38 | 40 | DreamerV2 |
| 39 | 41 | DreamerV3 |
| 40 | 42 | DINO-WM |
| 41 | 43 | SOLD |
| 42 | 45 | IRIS |
| 43 | 46 | STORM |
| 44 | 47 | TWISTER |
| 45 | 48 | Drama |
| 46 | 50 | V-JEPA 2 / V-JEPA 2-AC |
| 47 | 51 | 4DWorldBench |
| 48 | 52 | TD-MPC |
| 49 | 53 | JEPA-WMs |
| 50 | 54 | AdaJEPA |
| 51 | 55 | LeWorldModel |
| 52 | 57 | Planning Limits of Latent World Models |
| 53 | 58 | DreamGen |
| 54 | 59 | Dream2Flow |
| 55 | 60 | WMPO |
| 56 | 61 | MoSim |
| 57 | 64 | RynnVLA-002 |
| 58 | 65 | τ0-WM |
| 59 | 66 | Motus |
| 60 | 67 | LingBot-VA |
| 61 | 69 | OpenWAM |
| 62 | 70 | ABot-M0.5 |
| 63 | 71 | LiLa-WAM |
| 64 | 72 | InternW0-Δ |
| 65 | 73 | Fast-WAM |
| 66 | 74 | Feedback World Model |
| 67 | 75 | AdaWM |
| 68 | 76 | VLAW |
| 69 | 77 | World-VLA-Loop |
| 70 | 78 | WoVR |
| 71 | 79 | Khora |
| 72 | 80 | γ-World |
| 73 | 81 | ME-World |
| 74 | 82 | IWoL |
| 75 | 83 | MARS / CoVLA |
| 76 | 84 | Ego4D |
| 77 | 85 | EgoDex |
| 78 | 86 | EPIC-KITCHENS-100 |
| 79 | 87 | Ego-Exo4D |
| 80 | 88 | HOI4D |
| 81 | 89 | Xperience-10M |
| 82 | 90 | EgoLive |
| 83 | 91 | EgoLife |
| 84 | 92 | Kairos |
| 85 | 94 | Cosmos 3 |
| 86 | 95 | Qwen-RobotWorld |
| 87 | 96 | Xiaomi-Robotics-U0 |
| 88 | 97 | GigaWorld-0 |
| 89 | 98 | Magic-W0 |
| 90 | 99 | InternW0 |
| 91 | 100 | GR00T N1.5 |
| 92 | 101 | GE-Sim 2.0 |
| 93 | 102 | BWM |
| 94 | 103 | FlowDreamer |
| 95 | 104 | WristWorld |
| 96 | 105 | Dyn-O |
| 97 | 106 | WorldScape Policy 2.0 |
| 98 | 107 | WorldArena |
| 99 | 108 | WorldArena 2.0 |
| 100 | 109 | RoboChallenge |
| 101 | 110 | RoboCasa365 |
| 102 | 111 | LIBERO-Plus |
| 103 | 112 | RoboTwin 2.0 |
| 104 | 113 | WorldModelBench |
| 105 | 118 | Copilot4D |
| 106 | 119 | UniWorld |
| 107 | 120 | DriveDreamer |
| 108 | 122 | Alpamayo-R1 |
| 109 | 123 | NVIDIA OmniDreams |
| 110 | 124 | Waymo World Model |
| 111 | 125 | Xiaomi Auto World Model |
| 112 | 128 | DrivingGen |
| 113 | 129 | WorldLens |
| 114 | 131 | CARLA Leaderboard 2.0 |
| 115 | 132 | nuPlan |
| 116 | 133 | LingoQA |
| 117 | 134 | nuScenes |
| 118 | 135 | Waymo Open Motion Dataset |
| 119 | 136 | GameNGen |
| 120 | 137 | Oasis |
| 121 | 138 | Simulus |
| 122 | 139 | Genie 3 |
| 123 | 140 | HY-World 2.0 |
| 124 | 141 | SimPLe |
| 125 | 142 | iWorld-Bench |
| 126 | 143 | WorldRoamBench |
| 127 | 144 | PlayWorld |
| 128 | 145 | Craftax |
| 129 | 147 | RehearseVLA |
| 130 | 148 | WorldSample |
| 131 | 149 | XeWorld |
| 132 | 150 | Embodied AI Safety Survey |

---

# Update to verse2.5

Checked October 24, 2026. All 132 bibliography entries are indexed with the current manuscript numbers. Existing resource links retain their earlier verification status. New links were checked against author pages and repositories; repositories and downloads were not executed. A dash means unconfirmed.

The former 127-entry index contains three works absent from verse2.5 (OccWorld, the Sora report, and WorldVLA); eight entries are new, giving 132 total. UniSim sensor simulation is distinct from the older interactive real-world simulator.

## Added or updated resources

- [27] **UniSim (Sensor Simulation)**: Distinct from UniSim: Learning Interactive Real-World Simulators (reference 23). Imported from the manuscript; code not checked. Sources: 
- [49] **JEPA-WMs**: Official arXiv revision reports TMLR acceptance; first preprint appeared in December 2025. Repository provides data and checkpoint entry points. Sources: https://github.com/facebookresearch/jepa-wms, https://arxiv.org/abs/2512.24497, https://github.com/facebookresearch/jepa-wms#-pretrained-models
- [50] **AdaJEPA**: Updates latent predictive dynamics from executed transitions during MPC; this includes parameter adaptation, not only context updates. Sources: https://github.com/agentic-learning-ai-lab/adajepa, https://agenticlearning.ai/adajepa/, https://arxiv.org/abs/2606.32026, https://github.com/agentic-learning-ai-lab/adajepa#released-checkpoints-and-eval-data
- [51] **LeWorldModel**:  Sources: https://github.com/lucas-maes/le-wm, https://le-wm.github.io/, https://arxiv.org/abs/2603.19312, https://huggingface.co/collections/quentinll/lewm
- [52] **Planning Limits of Latent World Models**: Study of planning range, goal distance, and action ranking; official code not confirmed in this update. Sources: https://arxiv.org/abs/2609.39235
- [53] **DreamGen**: Generated videos are converted into pseudo-actions for synthetic policy training. Sources: https://github.com/NVIDIA/GR00T-Dreams, https://research.nvidia.com/labs/gear/dreamgen/, https://arxiv.org/abs/2505.12705
- [54] **Dream2Flow**: Placement follows verse2.5: generated 3D object flow supplies tracking targets or RL rewards; not a Dreamer-style latent policy learner. Sources: https://github.com/KDharmarajanDev/Dream2Flow, https://dream2flow.github.io/, https://doi.org/10.1109/ICRA57385.2026.11697043
- [59] **Motus**: CVPR 2026 metadata follows the manuscript; first preprint appeared in December 2025. DatasetDemo is a sample release, not the complete training corpus. Sources: https://github.com/thu-ml/Motus, https://motus-robotics.github.io/motus, https://arxiv.org/abs/2512.13030, https://huggingface.co/motus-robotics/Motus, https://huggingface.co/datasets/motus-robotics/DatasetDemo
- [73] **ME-World**: Official project labels the repository Code & Weights; a separate checkpoint download was not verified. Joint prediction consistency does not by itself establish better coordinated decisions. Sources: https://github.com/cvlab-kaist/ME-World, https://cvlab-kaist.github.io/ME-World/, https://arxiv.org/abs/2610.12299


## October 26, 2026 corrections

Applied user-supplied links and the attached README correction list. Repeated table entries, the index, and catalogues are synchronized. Metadata in the attachment is user-supplied unless independently checked below. No code or weights were executed or downloaded.

Independently checked: official InternW0-Delta, Ctrl-World/VLAW, WMPO, tau-0-wm, Cosmos, GigaWorld-0, and Kairos repositories; WoVR Hugging Face collection; VLAW project page. Kairos redirects to DAXIAORobotics/kairos. GigaWorld-0 project returned HTTP 404. WoVR is indexed as weights, VLAW code as world-model post-training. Cosmos links both the platform and Predict1.

- [11] **Genie**: . 
- [21] **DreamX-Phi 1.0**: project: https://github.com/AMAP-ML/DreamX-Phi. 
- [22] **PIVOT-R**: code: https://github.com/abliao/PIVOT-R. 
- [23] **UniSim**: project: https://universal-simulator.github.io/unisim/. 
- [24] **GWM**: project: https://gaussian-world-model.github.io/; code: https://github.com/Gaussian-World-Model/gaussianwm. 
- [25] **Interactive Video World Models**: code: https://github.com/yeyutaihan/vrag. 
- [26] **Genie 2**: . 
- [27] **UniSim (Sensor Simulation)**: . Bibliographic identity unresolved in the supplied correction list; not assigned a guessed paper, year, or venue.
- [28] **CausalWM**: project: https://aetherlabsai.github.io/CausalWM/; code: https://github.com/AetherLabsAI/CausalWM. 
- [29] **Infinite Worlds**: project: https://technology.robbyant.com/lingbot-world-v2; code: https://github.com/Robbyant/lingbot-world-v2. 
- [30] **Cosmos**: code: https://github.com/NVIDIA/cosmos. 
- [33] **SAMPO**: project: https://sanmumumu.github.io/SAMPO/; code: https://github.com/SanMumumu/SAMPO. 
- [34] **DeepVerse**: code: https://github.com/SOTAMak1r/DeepVerse. 
- [35] **RynnWorld-Teleop**: project: https://alibaba-damo-academy.github.io/RynnWorld-Teleop.github.io/; code: https://github.com/alibaba-damo-academy/RynnWorld-Teleop. 
- [36] **Transferable Dynamics Priors**: project: https://logosintelligencelab.github.io/A2World/; code: https://github.com/LogosIntelligenceLab/A2World. 
- [44] **TWISTER**: code: https://github.com/burchim/TWISTER. 
- [45] **Drama**: code: https://github.com/realwenlongwang/Drama. 
- [46] **V-JEPA 2 / V-JEPA 2-AC**: code: https://github.com/facebookresearch/vjepa2; weights: https://huggingface.co/collections/facebook/v-jepa-2. The HF collection lists encoders/classification models; use the separate official 2-AC entry for the action-conditioned checkpoint.
- [47] **4DWorldBench**: project: https://yeppp27.github.io/4DWorldBench.github.io/; code: https://github.com/yeppp27/4dworldbench_code; dataset: https://yeppp27.github.io/4DWorldBench.github.io/. 
- [55] **WMPO**: code: https://github.com/WM-PO/WMPO. 
- [58] **τ0-WM**: code: https://github.com/sii-research/tau-0-wm. 
- [62] **ABot-M0.5**: code: https://github.com/amap-cvlab/ABot-Manipulation. 
- [63] **LiLa-WAM**: project: https://teee000.github.io/LiLa-WAM-page; code: https://github.com/teee000/LiLa-WAM. 
- [64] **InternW0-Δ**: project: https://internrobotics.github.io/InternW0-Delta/; code: https://github.com/InternRobotics/InternW0-Delta. Official source repository is now linked. The repository still labels Hugging Face weights as coming soon on October 26, 2026.
- [68] **VLAW**: project: https://sites.google.com/view/vlaw-arxiv; code: https://github.com/Robert-gyj/Ctrl-World. Ctrl-World repository includes the world-model post-training process used in VLAW; this link does not imply a complete release of the VLAW policy co-improvement pipeline.
- [70] **WoVR**: weights: https://huggingface.co/collections/RLinf/wovr. The supplied Hugging Face URL is a collection of WoVR model checkpoints, not a source-code repository.
- [78] **EPIC-KITCHENS-100**: code: https://github.com/epic-kitchens/epic-kitchens-100-annotations; dataset: https://epic-kitchens.github.io/. 
- [81] **Xperience-10M**: project: https://ropedia.com/blog/20260316_xperience_10m; dataset: https://huggingface.co/datasets/ropedia-ai/xperience-10m. 
- [84] **Kairos**: code: https://github.com/DAXIAORobotics/kairos. The supplied kairos-agi/kairos URL redirects to DAXIAORobotics/kairos; use the current canonical repository.
- [87] **Xiaomi-Robotics-U0**: code: https://github.com/XiaomiRobotics/Xiaomi-Robotics-U0. 
- [88] **GigaWorld-0**: project: https://gigaworld0.github.io/; code: https://github.com/open-gigaai/giga-world-0. Project page returned HTTP 404 during the October 26, 2026 check. Official source repository remains accessible.
- [89] **Magic-W0**: project: https://embodied.magiclab.top/works/wam/magic-w0/index.html; code: https://github.com/MagiclabRobotics/Magic-W0. 
- [91] **GR00T N1.5**: code: https://github.com/NVIDIA/Isaac-GR00T. 
- [98] **WorldArena**: code: https://github.com/tsinghua-fib-lab/WorldArena; dataset: https://huggingface.co/datasets/WorldArena/WorldArena_Robotwin2.0. The root project domain now shows WorldArena 2.0; follow its WorldArena 1.0 link for the original benchmark.
- [100] **RoboChallenge**: code: https://github.com/RoboChallenge/RoboChallengeInference; dataset: https://github.com/RoboChallenge/RoboChallengeInference. 
- [101] **RoboCasa365**: code: https://github.com/robocasa/robocasa; dataset: https://github.com/robocasa/robocasa. 
- [102] **LIBERO-Plus**: code: https://github.com/sylvestf/LIBERO-plus; dataset: https://github.com/sylvestf/LIBERO-plus. 
- [126] **WorldRoamBench**: dataset: https://worldroam.amap.com/. 
