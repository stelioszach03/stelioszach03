# Stelios Zacharioudakis

**Machine Learning Engineer · Applied AI and ML Systems · New York**

I build systems that make predictions, test them against later outcomes and let people inspect where they failed. My recent work covers subway forecasts, coding agents and language model inference.

[Portfolio](https://stelioszach.com/) · [Project timeline](https://stelioszach.com/projects/) · [CV](https://stelioszach.com/cv/) · [LinkedIn](https://www.linkedin.com/in/stelios-zach) · [Email](mailto:stelios@stelioszach.com)

## Featured work

### [MTA-Scan](https://github.com/stelioszach03/NYC-Subway-Anomaly-Detection) · Real-time forecasting

How far apart will the next two arrival estimates be? I compared ten methods across **214 platforms** on four New York subway lines. At 15 minutes, Graph WaveNet reduced mean absolute error from 116.76 to 97.53 seconds against a historical median. At 30 minutes the median won on seven of the 14 test days.

[Live map](https://stelioszach.com/demos/mta-scan/) · [Replay a day](https://stelioszach.com/demos/mta-scan/?view=history) · [Compare models](https://stelioszach.com/demos/mta-scan/?view=stations#results) · [Study and data](https://github.com/stelioszach03/NYC-Subway-Anomaly-Detection/releases/tag/platform-study-v1.0.0)

### [ForgeRL](https://github.com/stelioszach03/forgerl) · Coding agent evaluation

When a patch passes the visible tests, will it survive a hidden test? I built a sandboxed repair harness and compared six routing policies across **162 episodes and 27 tasks**. The explorer shows the proposed patch, verification outcome and cost for each run.

[Inspect a repair](https://stelioszach.com/demos/forgerl/) · [Pilot report](https://github.com/stelioszach03/forgerl/blob/main/artifacts/forgebench/v0.3-pilot1/report/pilot-report.md) · [Follow-up study](https://github.com/stelioszach03/forgerl/blob/main/artifacts/forgebench/exposed-replication-v1/RESULTS.md)

### [Speculative Decoding in Practice](https://github.com/stelioszach03/speculative-decoding-benchmarks) · Inference evaluation

Across **288 timed generations**, EAGLE-3 reduced elapsed time by 49.9% in the vLLM comparison. The external draft in Transformers took 80.0% longer. Both methods sometimes changed the generated tokens, so the report pairs timing with output agreement.

[Interactive results](https://stelioszach.com/#inference-systems) · [Read the paper](https://stelioszach.com/documents/speculative-decoding-in-practice.pdf) · [Reproduce the analysis](https://github.com/stelioszach03/speculative-decoding-benchmarks/blob/main/docs/REPRODUCIBILITY.md)

## More projects

| Project | Question | Explore |
| --- | --- | --- |
| [DeID Privacy Studio](https://github.com/stelioszach03/deid-privacy-studio) | Which identifiers can the detector miss in a synthetic document? | [Review text](https://stelioszach.com/demos/deid/) |
| [LLM verification with Z3](https://github.com/stelioszach03/llm-smt-verifiable-reasoning) | Does solver feedback help a language model repair a candidate? | [Check a candidate](https://stelioszach.com/demos/smt-verify/) |
| [TrustQueryNet](https://github.com/stelioszach03/TrustQueryNet) | Does targeted label repair outperform random selection under the same budget? | [See the pilot](https://github.com/stelioszach03/TrustQueryNet/blob/main/artifacts/feature-repair-pilot/v1-2026-09-24/REPORT.md) |

[![Recorded milestones for eight projects from April 2025 to December 2026. Open the timeline for dated source links.](milestones.svg)](https://stelioszach.com/projects/)

[Portfolio source](https://github.com/stelioszach03/stelioszach-portfolio) · [Browse all project milestones](https://stelioszach.com/projects/) · [Evidence index](https://github.com/stelioszach03/stelioszach-portfolio/blob/main/docs/EVIDENCE_INDEX.md)

## Experience and research

### AsklepiosMed — Applied AI and production engineering

Led architecture and delivery of a production platform unifying member services, publishing and association administration. Engineered React interfaces, Express APIs and PostgreSQL workflows with role-based access controls; owned application deployment and service operations. **Head Engineer: June 2022–July 2026.**

The current project includes **multilingual NLP workflows** for announcement drafting, email preparation, proofreading, text improvement and Greek-to-English, Russian and Simplified Chinese translation. Structured JSON outputs, terminology and integrity checks, bounded retries, fallback handling, editorial review and usage controls support the application. These capabilities describe continued project work after July 2026.

[Engineering case study](https://github.com/stelioszach03/stelioszach-portfolio/blob/main/case-studies/asklepiosmed.md) · [Public platform](https://asklepiosmed.org/)

### MRI reconstruction — PyTorch and generative models

Reimplemented a published score-based reconstruction method, converted a pretrained Flax checkpoint and evaluated uncertainty and retrospective domain shift. The thesis reports reference PSNR agreement **within 0.15 dB on 256 BraTS slices** at 4×, 8× and 24× undersampling. The evidence companion adds reproducible tables, plots and independent CPU ensemble diagnostics. Original method and prior credited; no clinical validation.

[Thesis and methods](https://stelioszach.com/#mri) · [Evidence and diagnostics](https://github.com/stelioszach03/mri-reconstruction-evidence)

## Background

**BSc in Computer Science — National and Kapodistrian University of Athens, June 2026.** Degree: Very Good. BSc thesis: Excellent, **10/10**; deposited September 2026.

Ongoing independent research explores verifier-guided self-improvement and continual learning for coding agents, including task selection, procedural memory, retention and transfer. My world-model work studies imagination horizons, critic stability and policy evaluation. These research directions are unpublished; controlled evaluations and failed hypotheses remain part of the record.

I work with Python, PyTorch, FastAPI, React, PostgreSQL, Redis and Docker. I’m interested in roles where I can own a system from the first experiment through deployment and monitoring.

[Profile history](TIMELINE.md) · [Contact me](mailto:stelios@stelioszach.com)
