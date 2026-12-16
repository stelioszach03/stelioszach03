# Stelios Zacharioudakis

I study when limited or noisy observations support reliable decisions. I work on learning theory, efficient algorithms and uncertainty in machine learning.

[Research](https://stelioszach.com/#research) · [Research CV](https://stelioszach.com/cv/) · [LinkedIn](https://www.linkedin.com/in/stelios-zach/) · [Email](mailto:stelios@stelioszach.com)

## Selected research

### [BSc thesis | MRI reconstruction under distribution shift](https://pergamos.lib.uoa.gr/en/item/uoadl:5432472)

BSc in Computer Science, National and Kapodistrian University of Athens · September 2026

I reimplemented the score-based solver of Song et al. in PyTorch. After adapting the prior on 40 OASIS-1 subjects, I tested one slice each from 48 others. At 24× simulated undersampling, mean PSNR within the head mask improved by **6.38 dB over the unadapted prior**. This retrospective study had no clinical validation.

In a separate experiment on 32 BraTS slices, I gave uncertainty-guided and random sampling 20 extra k-space columns each. The paired difference was −0.06 dB (95% CI −0.48 to +0.36). I found no clear advantage. [Thesis, Table 5.4](https://stelioszach.com/documents/zacharioudakis-bsc-thesis-2026.pdf#page=36)

[Thesis, Table 7.5](https://stelioszach.com/documents/zacharioudakis-bsc-thesis-2026.pdf#page=51) · [Separate BraTS aggregate checks](https://github.com/stelioszach03/mri-reconstruction-evidence)

The repository checks recorded BraTS tables. It does not reproduce the OASIS-1 experiment or rerun the solver.

### [Risk Curves for Fourier-Sparse Boolean Models](https://stelioszach.com/research/fourier-risk-curves/)

Stylianos-Georgios Zacharioudakis and Eleftherios Zacharioudakis. Preprint submitted to the Journal of Machine Learning Research (JMLR).

I initiated the project and serve as corresponding author. We contributed comparably to the mathematics and writing.

Can two problems tie with one Fourier term and differ with four? We estimate the best achievable error across sparsity budgets under uniform inputs. At fixed accuracy, our membership-query bound is independent of dimension. Our estimator uses exhaustive search.

[Read the preprint](https://stelioszach.com/documents/fourier-risk-curves.pdf) · [Check the 32-input example](https://github.com/stelioszach03/stelioszach-portfolio/tree/main/research/fourier-risk-curves)

### [World Model Reliability Under Shift](https://stelioszach.com/world-model-reliability/)

Did learned timing help? I compared seven controllers on 20 simulated PointMaze maps under five conditions, for 700 episodes. With zero input, deflection or a camera shift, a geometric controller with known calibration, colors and motion parameters reached the goal in 60/60 episodes. With reduced search, HWM reached 40/60 and flat PLDM 11/60. Equal planning calls involved different amounts of computation. Learned timing did not improve success in this setup.

[Compare recorded paths](https://stelioszach.com/world-model-reliability/#Panel?map=08&shift=stall&a=visual&b=flat) · [All seven controllers](https://stelioszach.com/world-model-reliability/#breakdown) · [Separate grid illustration](https://stelioszach.com/world-model-reliability/#sandbox)

## Other experiments

### [ForgeRL](https://github.com/stelioszach03/forgerl)

When does a second attempt help? On 24 authored Python tasks, the 14B model solved 18 initially. Six retries added one solution. A fixed escalation rule solved 19 and a learned selector solved 17. The study recorded 192 responses across three model sizes, including eight public exercises scored separately. [Inspect the repairs](https://stelioszach.com/demos/forgerl/#transfer)

### [Speculative Decoding in Practice](https://github.com/stelioszach03/speculative-decoding-benchmarks)

I timed 288 generations in 144 pairs. In vLLM, EAGLE-3 cut mean latency by 49.9% and reproduced the baseline token sequence in 40 of 96 pairs. Exact token agreement alone cannot establish answer quality. [Read the preprint](https://stelioszach.com/documents/speculative-decoding-in-practice.pdf)

### [TrustQueryNet](https://github.com/stelioszach03/TrustQueryNet)

[Label repair](https://github.com/stelioszach03/TrustQueryNet) · On a two-seed frozen-feature pilot, calibrated MC-mean balanced accuracy was 0.5276 for BALD, 0.5275 for matched random repair and 0.5279 for no repair. The two repair arms each used 351 simulated queries per seed. The pilot showed no clear gain on this metric.

## Engineering

I led engineering for the Paphos Medical Association from June 2022 to July 2026. MTA-Scan covers 23 lines. Its controlled forecast study covers four lines. A separate [notice pilot](https://stelioszach.com/demos/mta-scan/data/notice-study.json) had sufficient data in 31 of 101 half-hour windows. It measures first receipt of a notice, which can differ from incident onset.

[Production case study](https://stelioszach.com/#asklepios) · [NYC subway forecasts](https://stelioszach.com/demos/mta-scan/) · [Review redactions](https://stelioszach.com/demos/deid/) · [Verify an answer with Z3](https://stelioszach.com/demos/smt-verify/)
