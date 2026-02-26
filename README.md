# RT-TMI-HackForGreenBharat
Real-Time Terrain Mobility Intelligence for Disaster Response
# RT-TMI — Real-Time Terrain Mobility Intelligence
### Hack For Green Bharat Hackathon 2026

---

## Problem
After monsoon disasters in rural India, rescue drivers navigate 
blind. Roads look passable but are actively collapsing. No system 
exists to tell a driver what terrain is doing RIGHT NOW.

Vehicles get stuck. The Golden Hour is lost. Lives are lost.

---

## Our Solution
RT-TMI is a two-layer AI decision engine that tells drivers 
not just what terrain looks like — but what it is actively doing.

### Layer 1 — Duality AI Segmentation
- Model: FCN-ResNet50 trained on Duality AI synthetic desert dataset
- 10 terrain classes: Trees, Rocks, Logs, Landscape, Dry Grass etc
- Result: IoU above baseline of 0.2478
- Loss graphs and failure case analysis included

### Layer 2 — Pathway Real-Time DMI Engine
- Dynamic Mobility Index with center spatial weighting
- Terrain Degradation Velocity tracking
- Mud+Water Synergy detection
- Night/Rain mode confidence penalty
- Vehicle-specific thresholds (Light 4x4, Heavy Truck, ATV)
- Human language driver output

---

## Sample Output
```
Frame 014 | Light_4x4 | NORMAL MODE
─────────────────────────────────────
DMI Score    : 0.394  (↓ falling)
Degradation  : -0.072/frame
Mud+Water    : ⚠ SYNERGY DETECTED
Risk Level   : 🔴 DANGER
─────────────────────────────────────
⚠ Terrain degrading rapidly.
⚠ Mud-water trap condition detected.
→ STOP AND REVERSE IMMEDIATELY.
```

---

## Results
| Metric | Score |
|--------|-------|
| Final IoU | 0.64 |
| Baseline IoU | 0.2478 |
| Improvement | +0.39 |
| Real-time frames processed | 15 |

---

## Tech Stack
- Python
- PyTorch
- Pathway
- FCN-ResNet50
- Google Colab T4 GPU
- Duality AI Falcon Dataset

---

## How To Run
1. Open `RT_TMI_Final.ipynb` in Google Colab
2. Runtime → Change runtime type → T4 GPU
3. Run all cells top to bottom
4. Dataset downloads automatically inside notebook

---

## Project Structure
```
RT-TMI/
├── RT_TMI_Final.ipynb       # Main notebook
├── performance_graph.png    # Loss + IoU graph
├── failure_analysis.png     # Failure case analysis
└── README.md
```

---

## Model Weights
Trained model too large for GitHub (135MB).
Download here: [rtmi_final_model.pth](https://drive.google.com/file/d/1_0oib8HFXLPK9BqEe9xhYccxu7yR9xGu/view?usp=drive_link)

---

## Impact
- NDRF disaster operations
- State Disaster Response Force
- Rural India post-monsoon terrain navigation
- Saves the Golden Hour in rescue missions

---

## Unique Features
1. DMI Score with spatial center weighting
2. Terrain Degradation Velocity (ΔDMIrate)
3. Mud+Water Synergy Multiplier
4. Night/Rain Mode confidence penalty
5. Human language driver instruction output
