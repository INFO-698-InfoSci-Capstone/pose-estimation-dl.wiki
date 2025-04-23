<!-- 00_Landing.md -->
---

title:  Welcome to the SLEAP + DeepLabCut Container Suite
nav_order: 1
---

# 👋 Welcome to **Fast Track**
Your **hassle-free, one-stop shop** for all things **pose estimation**, built for researchers, students, and scientists who just want to get results—fast.

---

## 🎯 Why You’re Here

You’re probably working on a **pose estimation project**—maybe it’s part of a research lab, a capstone course, or your own deep-dive into computer vision and animal behavior.

Whether you're under the guidance of a PI or figuring it out solo, you're in the right place.

Pose estimation by hand is slow, error-prone, and frankly, a waste of your time in 2025.
That’s why deep learning tools like [**DeepLabCut (DLC)**](https://www.deeplabcut.org/) and [**SLEAP**](https://sleap.ai/) exist—to automate frame-by-frame labeling so you can focus on insights, not annotation.

---

## 😬 The Problem

Installing and configuring these tools from scratch is a **nightmare**, especially if:

- You're new to Docker, Conda, Python, or Linux
- Your computer lacks GPU support
- You’ve lost hours to error messages like `qt.qpa.plugin: Could not load the Qt platform plugin`

We’ve been there. That’s why **Fast Track** exists.

---

## 🚀 The Fast Track Solution

**Fast Track** is your curated, cloud-ready ecosystem for pose estimation, bundled into clean, reproducible containers with zero setup hassle.

**What We Provide:**

- 📦 Pre-built Docker containers for DLC and SLEAP
- ☁️ Cloud environment options via **CyVerse** and **Jetstream2**
- 🧠 Step-by-step guides for:
  - Importing and preprocessing your videos
  - Training a pose estimation model
  - Running inference (including **batch mode**)
  - Exporting labeled data and trained models
- 🔒 Best practices for reproducibility, backup, and collaboration

You don’t need to be a computer science wiz—we’ll get you up and running without the headaches.

---

## 🤔 Which Tool or Platform Should I Use?

We walk you through both decisions below—with real, practical tradeoffs.

### 🧩 CyVerse vs Jetstream2

| Feature               | CyVerse (Atmosphere/KASM) | Jetstream2 (OpenStack)   |
|----------------------|---------------------------|---------------------------|
| Beginner-Friendly    | ✅ Yes                     | ⚠️ Intermediate            |
| GUI Access           | ✅ KASM Desktop            | ✅ Web-based Desktop       |
| GPU Availability     | ⚠️ Limited slots           | ✅ Greater availability    |
| Persistent Storage   | ✅ Cloud Data Store        | ✅ Volume Mounting         |
| Best For             | Students & Beginners      | Labs & Advanced Users     |

---

### 🐭 DeepLabCut vs SLEAP

| Feature               | DeepLabCut (DLC)           | SLEAP                      |
|----------------------|----------------------------|----------------------------|
| Best For             | High-precision labeling     | Multi-animal, fast tracking|
| GUI                  | ✅ Yes (Tkinter/Qt)         | ✅ Yes (PyQt5)              |
| Multi-Animal Support | ⚠️ Yes (with config)        | ✅ Native support           |
| Training Flexibility | ✅ Highly customizable       | ✅ Streamlined workflow     |
| Learning Curve       | 🧠 Steeper                  | 🎯 Beginner-friendly        |


---


## 💡 Built for Reproducibility

Every workflow on Fast Track is:

- 📚 Fully documented
- 🔁 Reproducible
- 🧪 Tested on real research (bees, ants, mice, etc.)
- 🛠️ Expandable for classrooms and labs

Fast Track accelerates your research. No bloated installs, no outdated tutorials—just results.

---

## 🧵 Want to Contribute?

This is an evolving open-source project. If you're a developer, researcher, or TA and want to help, [contribute on GitHub](https://github.com/your-repo/wiki).

---

## ✅ Ready to Start?

Check out the [**Quick Start Guide**](/getting-started) and let’s get tracking!


| Quick jump | Purpose |
|------------|---------|
| **[[Cyverse-Account-Setup]]** | Get a free CyVerse account & GPU hours |
| **[[Jetstream-Account-Setup]]** | Request an ACCESS allocation on Jetstream2 |
| **[[Use-SLEAP-App]]** | Launch, label, train, infer, save |
| **[[Use-DLC-App]]** | Same, but with DeepLabCut |
| **[[FAQ--Contacts]]** | Common pain points, who to ping |

## Why containers?

* Same code, same dependencies, same results → **reproducible research**
* GPU support baked in, no local CUDA snow‑flakery
* Easy to archive exact Docker image SHA alongside your paper / dataset


---

_Continue to **[[Cyverse-Account-Setup]] →**_
