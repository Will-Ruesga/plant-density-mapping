# Tello Grid Scan & Coverage Mapping

This repository controls a DJI Tello drone to fly a lawn‑mower/grid pattern, capture frames from the video stream, and post‑process them into a stitched coverage heatmap. Images are rectified for camera tilt, segmented in HSV space (targeting green hues by default), and aggregated into a colorized mask.

> Files included in this repo:
>
> - `run.py` — connects to the Tello, flies the grid, captures frames, then stitches/visualizes the analyzed masks.
> - `utils.py` — image rectification and HSV‑based segmentation utilities.

---

## Features

- **Autonomous grid flight** with `djitellopy.Tello` (configurable lines, moves, distances, rotations).
- **Live frame capture** during flight (saved as `./imgs/grid_frame_{line}_{move}.png`).
- **Image rectification** to compensate camera tilt and FOV.
- **HSV segmentation** to estimate surface coverage (`analyse_image`).
- **Mosaic/heatmap generation** with colorized LUT outputs:
  - `stitched_output.png` (stitched mask, single-overlay)
  - `stitched_output2.png` (accumulated mask, downsampled + blurred)
  - `colorized_mask.png` (heatmap visualization)

---

## Quick Start

1. **Connect to the Tello Wi‑Fi** from your computer.
2. **Prepare folders:**
   ```bash
   mkdir -p imgs rgb rectified
   ```
3. **Run the grid mission:**
   ```bash
   python run.py
   ```

The drone will:

- Connect (`tello.connect()`), start the video stream, and **take off**.
- Fly a grid defined by `NUM_LINES`, `NUM_MOVES`, `MOVE_DISTANCE`, etc.
- Save frames to `./imgs/` at each grid step.
- Land, then post‑process all `grid_frame_*.png` into stitched heatmaps.
