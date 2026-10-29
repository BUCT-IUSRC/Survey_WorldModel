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
