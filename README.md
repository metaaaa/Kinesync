# Kinesync

A Blender add-on that turns a single video into motion for your character.

Any video works — shot on a phone, or with a moving camera — as long as one person's whole body is in frame. Finger motion is estimated separately with a dedicated hand model.

**[Try the WebGL demo](https://kinesync.pages.dev/)**

## Features

- **Motion from video** — runs locally on your GPU. Your video is never uploaded anywhere.
- **Retargeting to different body types** — re-fits the motion so hands don't sink into the body or collide with each other, even on characters with narrow shoulders or short arms.
- **Automatic cleanup** — fixes foot sliding, floating, jitter and knees bending backwards before the motion is applied. Anything it can't fix is flagged with its location, so you know exactly where to look.
- Tested with Mixamo, VRM and Unity Humanoid–named rigs.

## Requirements

- Windows 10 / 11 (64-bit). macOS and Linux are not supported.
- Blender 4.5 or later (5.2 recommended)
- NVIDIA GPU: RTX 20 / GTX 16 series or newer, 8 GB VRAM or more, driver 580 or later
- About 30 GB of free disk space (about 20 GB of machine learning models are downloaded during installation)
- Internet connection during installation only

Motion estimation does not run on PCs that don't meet the GPU requirements. Please check your system before downloading.

## Download

Get the latest files from [Releases](../../releases):

- `Kinesync-addon.zip` — the Blender add-on
- `Kinesync-engine.zip` — the estimation engine (about 1 GB)
- `Kinesync-docs.zip` — install guide, manual and license texts

## Installation

1. In Blender, open **Edit > Preferences > Get Extensions**, click the **v** menu at the top right, choose **Install from Disk**, and select `Kinesync-addon.zip` (don't unzip it).
2. In the 3D Viewport, press **N**, open the **Kinesync** tab, click **Install the engine** and select `Kinesync-engine.zip`.
3. The engine is unpacked and the models (about 20 GB) are downloaded automatically. This can take an hour or more depending on your connection. If it stops, click the button again to resume.

See `INSTALL.en.md` in `Kinesync-docs.zip` for details.

## Usage

1. Import your character.
2. Pick a video and click **Estimate motion from a video**.
3. Under the character, click **Write a map** to register the rig (only needed once per rig type).
4. Click **Retarget + Fit**.

The first run takes about 10–20 minutes in total.

## Limitations

- Designed for videos of one person. Videos with 2–6 people are experimental.
- Motions where the performer isn't standing (handstands, cartwheels, etc.) may break down; the checks will tell you when this happens.
- Output quality depends on how the person appears in the video. Shooting tips are in the manual.

## License

Free for personal use, hobby, education and research, and for small businesses (fewer than 20 people, with less than JPY 100 million in combined revenue for the previous year and funding raised over the last 12 months) — including commercial work. Larger companies need a separate agreement; please contact us below. The motion you create is yours.

- Add-on: GPL-3.0-or-later
- Engine: Kinesync Noncommercial License 1.0 / Kinesync Small Business License 1.0 (your choice)

Redistributing the engine, offering it as a service, and decompiling it are prohibited. The full license texts are in `Kinesync-docs.zip` (the English version is authoritative).

## Contact

Bug reports and business inquiries: [contact form](https://docs.google.com/forms/d/e/1FAIpQLSeqo9ZAR6NX3T59MDbKONhsGBcgK6Rf4IsaZTD7jwSiWwf3SA/viewform)
