# 🚶 People Flow — Object Counting & Heatmap Generation

> A real-time pedestrian detection, tracking, and spatial analytics system powered by **YOLOv8** and **ByteTrack**.

---

## 📌 Overview

This project integrates computer vision techniques to detect, track, and count pedestrian movement across defined virtual lines — and generates a **heatmap** to visualize traffic density over time.

```
Input Video → YOLOv8 Detection → ByteTrack Tracking → Line Crossing Count → Heatmap Output
```

---

## 🔍 1. Detection & Tracking Pipeline

### 🧠 Detection — YOLOv8

| Property | Value |
|---|---|
| Model | `yolov8n.pt` (nano, fast & efficient) |
| Target Class | `person` (COCO class ID: `0`) |

### 🔗 Tracking — ByteTrack

ByteTrack assigns a **unique `tracker_id`** to each person across all frames, ensuring:
- No double-counting as a person crosses a virtual line
- Consistent identity even through brief occlusions

---

## 📐 2. Virtual Line Setup

Two **horizontal virtual lines** are drawn on a `1280 × 720` video frame:

| Line | Role | Y-Coordinate | Coordinates | Color |
|---|---|---|---|---|
| **Line 1 (Upper)** | IN Counter | `Y = 250` | `(0, 250) → (1280, 250)` | 🔵 Blue |
| **Line 2 (Lower)** | OUT Counter | `Y = 550` | `(0, 550) → (1280, 550)` | 🔴 Red |

**Triggering Anchors:** All four bounding box corners (`TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_RIGHT`) are monitored. A count triggers when **any anchor** crosses the line.

---

## 🔄 3. IN / OUT Counting Logic

Directional counting is handled by `supervision.LineZone`:

| Counter | Line | Direction | Trigger Condition |
|---|---|---|---|
| ✅ **IN Count** | Line 1 (Upper) | ⬇️ Downward | Person crosses Line 1 **from above to below** |
| 🚪 **OUT Count** | Line 2 (Lower) | ⬆️ Upward | Person crosses Line 2 **from below to above** |

---

## 🌡️ 4. Heatmap Generation

A heatmap (`final_heatmap.png`) is produced after processing the full video.

- **Position tracked:** `sv.Position.CENTER` of each bounding box, every frame
- **Aggregated by:** `HeatMapAnnotator` across all frames
- **Output:** Color-coded map where 🔴 **hot colors = high foot traffic density**

```
Low Activity  →  [Blue → Green → Yellow → Red]  →  High Activity
```

---

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| Object Detection | [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) |
| Multi-Object Tracking | [ByteTrack](https://github.com/ifzhang/ByteTrack) |
| Vision Utilities | [Supervision](https://github.com/roboflow/supervision) |
| Heatmap Rendering | `supervision.HeatMapAnnotator` |

---

## 📁 Output Files

| File | Description |
|---|---|
| `output_video.mp4` | Annotated video with tracking overlays and line counters |
| `final_heatmap.png` | Aggregated heatmap of pedestrian positions |

---

## 📊 Visual Summary

```
┌─────────────────────────────────────────┐
│                 Video Frame             │
│                                         │
│  ─────────────── LINE 1 (IN) ────────── │  ← Y=250 (Blue)
│                                         │
│        [Pedestrian bounding boxes]      │
│                                         │
│  ─────────────── LINE 2 (OUT) ───────── │  ← Y=550 (Red)
│                                         │
└─────────────────────────────────────────┘
```

---

<p align="center">
  Built with ❤️ using <strong>YOLOv8 - Eshtiaque Ahmed</strong>
</p>