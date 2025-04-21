<!-- 03_Use_SLEAP.md -->
---

title: Use SLEAP Container
nav_order: 4
parent: Landing
---

← **[[Home]]** • **[[Cyverse-Account-Setup]]** • **[[Jetstream-Account-Setup]]**

# SLEAP: Label → Train → Infer

> **Official docs & videos first – skim or deep‑dive as needed**
>
> * Docs: <https://sleap.ai/> :contentReference[oaicite:3]{index=3}
> * Tutorial playlist: <https://www.youtube.com/playlist?list=PLwElhFbHA8zjl6X4_GBhf8K5WCRMQuivx> :contentReference[oaicite:4]{index=4}

## A. Pull data into the session

| Source | Command / Action |
|--------|------------------|
| Local laptop | `scp` / drag‑and‑drop into DE “Data” panel |
| Cloud bucket | `rclone copy s3://bucket/path ./data` |
| OneDrive / Google Drive | Login via browser in the container, mount with `rclone` if you want CLI |

## B. Recommended project structure
