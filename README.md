# Cao Duy Minh

I build apps for real users and train the models inside them. Most of my recent work is on-device driving perception for Vietnamese roads: collision warning, lanes, signs, 3D occupancy and world models. My app **Gap Cat** runs these models on iPhone and is live on the [App Store](https://apps.apple.com/vn/app/gap-cat/id6817267633).

Every project below is published with its code, results against a baseline, a demo video and how to run it. Failed experiments are published too, with what went wrong.

## Collision warning (dashcam)

| Repo | What it is | Headline |
|---|---|---|
| [collision-anticipation-jepa](https://github.com/workcaominh-gif/collision-anticipation-jepa) | ViT-S with V-JEPA-style latent "imagination" pretraining | 0.911 / 0.902 mAP on the Nexar test vs BADAS-Open 0.908 / 0.900 |
| [vietnam-collision-finetune](https://github.com/workcaominh-gif/vietnam-collision-finetune) | Adapting the model to Vietnamese traffic | crash AP 0.60 → 0.91 on held-out Vietnamese clips |
| [dashcam-collision-model-zoo](https://github.com/workcaominh-gif/dashcam-collision-model-zoo) | Seven models on one split + comparison site | 0.593 (TTC rule) → 0.891 (distilled ViT-S) AP |
| [ttc-collision-rule](https://github.com/workcaominh-gif/ttc-collision-rule) | Time-to-collision rule baseline | 0.593 AP |
| [single-frame-collision-baseline](https://github.com/workcaominh-gif/single-frame-collision-baseline) | One-frame CNN baseline | 0.740 AP |
| [riskprop-collision](https://github.com/workcaominh-gif/riskprop-collision) | RiskProp-style model | 0.819 AP |
| [gru-collision-anticipation](https://github.com/workcaominh-gif/gru-collision-anticipation) | GRU over frame features | 0.844 AP |
| [vits-video-collision-scratch](https://github.com/workcaominh-gif/vits-video-collision-scratch) | ViT-S video model, no teacher | 0.857 AP |
| [two-frame-collision-horizons](https://github.com/workcaominh-gif/two-frame-collision-horizons) | Two-frame model with horizon heads, on iPhone | 0.882 AP, 17 ms on iPhone 15 Pro |
| [vits-badas-distilled-student](https://github.com/workcaominh-gif/vits-badas-distilled-student) | ViT-S distilled from BADAS-Open | 0.891 AP |
| [tiny-collision-students](https://github.com/workcaominh-gif/tiny-collision-students) | FastViT / X3D / MoViNet students (failed goal) | best 0.82 / 0.86 vs goal 0.90 |
| [badas3-vietnam-transfer](https://github.com/workcaominh-gif/badas3-vietnam-transfer) | BADAS-3 on Nexar vs Vietnamese clips | 0.947 on Nexar, 0.573 on Vietnamese crashes |
| [vlm-collision-alerts-negative](https://github.com/workcaominh-gif/vlm-collision-alerts-negative) | VLM alert head and reasoning VLM (negative) | do not beat the small video model |

## 3D perception and world models

| Repo | What it is | Headline |
|---|---|---|
| [mono-occupancy-world-model](https://github.com/workcaominh-gif/mono-occupancy-world-model) | 3D occupancy from one camera on nuScenes, +3 s forecast | 20.38 mIoU (97% of 6-camera GaussianWorld on the same view); forecast 36.1 vs 11.5 copy-last |
| [multihead-driving-vit](https://github.com/workcaominh-gif/multihead-driving-vit) | One ViT-S trunk, many driving heads, Waymo + BDD | per-head scoreboard across V2–V7.5 |
| [reality-view-splats](https://github.com/workcaominh-gif/reality-view-splats) | Tesla-style chase view from one dashcam (did not reach the target) | Gaussian splats + diffusion fixer, honest failure notes |
| [vn-wm-bench](https://github.com/workcaominh-gif/vn-wm-bench) | Spec for a Vietnamese dashcam world-model benchmark | 329 candidate clips tagged |

## Lanes, signs, distance

| Repo | What it is | Headline |
|---|---|---|
| [lane-departure-openpilot](https://github.com/workcaominh-gif/lane-departure-openpilot) | Lane-departure warning from openpilot lane lines | 81% of crossings at 7.3 other warnings/h (comma2k19, held out) |
| [vn-speed-sign-reader](https://github.com/workcaominh-gif/vn-speed-sign-reader) | Vietnamese speed-limit sign detection + reading | read accuracy 0.782 |
| [openpilot-coreml-iphone](https://github.com/workcaominh-gif/openpilot-coreml-iphone) | comma.ai's openpilot driving model on iPhone via Core ML | 4.1 ms p50 on iPhone 15 Pro |
| [monocular-lead-distance](https://github.com/workcaominh-gif/monocular-lead-distance) | Distance to the car ahead from one camera + Vietnam's following-distance rule | method; accuracy not yet measured |

## Apps, assistant, data

| Repo | What it is |
|---|---|
| [gapcat-ios-showcase](https://github.com/workcaominh-gif/gapcat-ios-showcase) | Gap Cat iPhone app: architecture, models, latency, Swift alert pipeline |
| [mimi-driving-assistant](https://github.com/workcaominh-gif/mimi-driving-assistant) | On-phone Vietnamese voice assistant: 93% tool / 63% fact accuracy on 44 cases |
| [driver-anomaly-vits](https://github.com/workcaominh-gif/driver-anomaly-vits) | In-cabin driver anomaly detection (trained on the wrong data first; lesson + fix) |
| [gapcat-android-port](https://github.com/workcaominh-gif/gapcat-android-port) | Android port: Kotlin, Jetpack Compose, NCNN with PyTorch parity checks |
| [collision-negative-experiments](https://github.com/workcaominh-gif/collision-negative-experiments) | Seven small dead ends from the collision work, each with its number |
| [name-that-llm-kaggle](https://github.com/workcaominh-gif/name-that-llm-kaggle) | Kaggle "Name That LLM": style features, small-LM probes, stacking (0.721 public LB) |
| [dashcam-crash-mining-tools](https://github.com/workcaominh-gif/dashcam-crash-mining-tools) | Tools to build a crash / near-miss dataset: 142 videos, 95 own-car crashes, 1,013 near-misses labelled |

Earlier: [gtsrb-1layer-mlp-edge-features](https://github.com/workcaominh-gif/gtsrb-1layer-mlp-edge-features) (95–96% on GTSRB with a one-hidden-layer MLP).

Contact: cduyminh@gmail.com
