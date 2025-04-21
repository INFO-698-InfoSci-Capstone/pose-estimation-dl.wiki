<!-- 04_Use_DLC.md -->
---
title: Use DeepLabCut Container
nav_order: 5
parent: Landing
---

← **[[Landing]]**

# DeepLabCut 3.x (PyTorch)

Core reference docs: <https://deeplabcut.github.io/DeepLabCut/> :contentReference[oaicite:5]{index=5}  
YouTube channel: <https://www.youtube.com/channel/UC2HEbWpC_1v6i9RnDMy-dfA> :contentReference[oaicite:6]{index=6}

## Typical session

<!-- keep table narrow for GitHub mobile -->
| Phase | Command / GUI |
|-------|---------------|
| Create project | `python -m deeplabcut.create_new_project ...` |
| Label frames | GUI or `labeling_tool` |
| Train network | `deeplabcut.train_network ...` |
| Evaluate | `deeplabcut.evaluate_network` |
| Batch predict | `deeplabcut.analyze_videos ...` |
| Plot & export | `deeplabcut.create_labeled_video ...` |

Everything else (data sync, shutdown) is identical to **[[Use SLEAP]]**.

➡️ **[[FAQ + Contacts]]**
