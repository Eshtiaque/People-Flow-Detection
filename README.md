# Object Counting and Heatmap Generation for People Flow

This project utilizes **computer vision** techniques (YOLOv8 and ByteTrack) to detect, track, and count pedestrian movement across defined virtual lines, culminating in the generation of a **heatmap** that visualizes traffic density.

---

## 1. Detection and Tracking Method

The system employs a strong, two-step pipeline for reliable object identification and persistent tracking.

### **Detection (YOLOv8)**

* **Model:** `YOLOv8n (yolov8n.pt)` is used for fast and efficient object detection.
* **Target Class:** The system filters results to **only track the “person” class** (COCO class ID: `0`).

### **Tracking (ByteTrack)**

* **Algorithm:** ByteTrack assigns a **unique `tracker_id`** to each detected person across frames.
* **Purpose:** Ensures consistent tracking and prevents the same person from being counted multiple times as they cross virtual lines.

---

## 2. Line Coordinates and Setup

Two **horizontal virtual lines** are defined on a standard `1280 × 720` video frame to monitor pedestrian flow.

| Line               | Purpose             | Y-Coordinate | Coordinates (Start → End) | Color |
| ------------------ | ------------------- | ------------ | ------------------------- | ----- |
| **Line 1 (Upper)** | IN Counter Trigger  | Y = 250      | (0, 250) → (1280, 250)    | Blue  |
| **Line 2 (Lower)** | OUT Counter Trigger | Y = 550      | (0, 550) → (1280, 550)    | Red   |

### **Triggering Anchors**

The `LineZone` monitors all four corners (**TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT**) of each bounding box.
A count is triggered when **any of these anchors** crosses a defined line.

---

## 3. IN/OUT Counting Logic

The counting logic is implemented using `supervision.LineZone`, which tracks the **directional movement** of each unique `tracker_id`.

| Counter       | Line Monitored | Direction of Movement | Description                                                                  |
| ------------- | -------------- | --------------------- | ---------------------------------------------------------------------------- |
| **IN Count**  | Line 1 (Upper) | **Downward**          | Registers an entry when a tracked person crosses Line 1 from above to below. |
| **OUT Count** | Line 2 (Lower) | **Upward**            | Registers an exit when a tracked person crosses Line 2 from below to above.  |

---

## 4. Heatmap Generation

A **final heatmap (`final_heatmap.png`)** is generated to visualize areas of highest pedestrian activity.

* The system collects the **center point (`sv.Position.CENTER`)** of each detected person in every frame.
* The `HeatMapAnnotator` aggregates this positional data across frames.
* The result is a **color-coded heatmap** where **hotter colors represent higher traffic density** or areas where people spent more time.

---
<!-- 
**In summary**, this project integrates detection, tracking, directional counting, and spatial analysis into a cohesive visual analytics tool for understanding pedestrian flow. -->
