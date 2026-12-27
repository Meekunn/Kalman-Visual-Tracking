# Kalman Filter-Based Visual Pedestrian Tracking Under Sparse Observations

An experimental study of single- and multi-object pedestrian tracking using Kalman filtering, uncertainty modelling and data association. The project investigates how reliable tracking remains when visual measurements become less frequent, particularly during occlusion and changes in pedestrian motion.

Worked on as a project for the **Multimodal Sensor Fusion** course at Pázmány Péter Catholic University (PPKE), as part of the Erasmus Mundus IPCVai master's programme.

## Overview

Visual detections are noisy, may be missing during occlusion, and do not maintain object identities across frames. This project explores how a constant-velocity Kalman filter can combine motion predictions with available detections to estimate pedestrian positions and maintain tracks.

The experiments progress from controlled position estimation to real single-object tracking, covariance tuning and multi-object tracking. Rather than training a new detector, the project uses the public Faster R-CNN detections supplied with MOT17.

## Research Questions

### Phase 1 — Single-object tracking

1. Can Kalman filter prediction and correction reduce position estimation error?
2. How do pedestrian visibility, measurement gating and data association affect tracking performance?
3. How does reducing the observation frequency through frame skipping affect tracking robustness?
4. Can covariance tuning improve tracking performance under the same observation conditions?

### Phase 2 — Multi-object tracking

5. Do the covariance improvements identified during single-object tracking also improve multi-object tracking performance?
6. How robust is multi-object tracking under reduced observation frequencies?

## Dataset

The experiments use the [MOT17 benchmark](https://motchallenge.net/data/MOT17/), specifically the **MOT17-09-FRCNN** training sequence.

| Property | Value |
|---|---|
| Frames | 525 |
| Original frame rate | 30 FPS |
| Image resolution | 1920 × 1080 |
| Valid annotated pedestrian identities | 26 |
| Detections | Public Faster R-CNN bounding boxes |

Two pedestrians (ID 1 and ID 12) are selected for single-object tracking to study different visibility and occlusion conditions. The multi-object experiments use the full sequence.

## Methodology

- **State estimation:** A linear Kalman filter with a constant-velocity state `[x, y, vx, vy]` estimates bounding-box centre positions and velocities.
- **Prediction and correction:** The tracker predicts the state at every frame and incorporates detections when reliable measurements are available.
- **Measurement gating:** Squared Mahalanobis distance measures the innovation relative to predicted uncertainty.
- **Data association:** Single-object tracking selects the closest valid detection; multi-object tracking uses the Hungarian algorithm for one-to-one assignment.
- **Covariance tuning:** Initial velocity uncertainty and process noise are varied to investigate tracking failures and improve the baseline configuration.
- **Sparse observations:** Detections are supplied every 1st, 2nd, 3rd, 5th or 10th frame. Predictions and evaluation remain at 30 FPS; only the measurement frequency changes.

The multi-object tracker is inspired by SORT, but uses Mahalanobis-distance association instead of SORT's original IoU-based association. It does not use appearance embeddings or re-identification.

## Experiments and Results

### 1. Controlled noise experiment

Gaussian noise with a standard deviation of 10 pixels per coordinate was added to the annotated positions of a pedestrian. The Kalman filter reduced the position estimation error when measurements were correctly associated.

| Measurement | Position RMSE |
|---|---:|
| Noisy measurements | 14.02 px |
| Kalman-filtered estimates | 9.59 px |

**Error reduction: 31.60%.**

### 2. Single-object tracking and covariance tuning

The baseline experiments revealed two different failure modes: incorrect association during extended occlusion and rejection of valid detections when the motion prediction and uncertainty model were inadequate.

A shared covariance configuration was selected after varying initial velocity uncertainty and process noise.

| Parameter | Baseline | Improved |
|---|---:|---:|
| Initial velocity standard deviation (px/s) | 100 | 600 |
| Process acceleration standard deviation (px/s²) | 100 | 300 |
| Measurement standard deviation (px) | 10 | 10 |

At the original 30 FPS observation rate:

| Target | Baseline RMSE | Improved RMSE |
|---|---:|---:|
| Pedestrian ID 1 | 443.14 px | 140.27 px |
| Pedestrian ID 12 | 462.54 px | 20.74 px |
| **Mean** | **452.84 px** | **80.51 px** |

The selected configuration reduced mean single-object tracking RMSE by **82.22%**. The frame-skipping experiments also showed that performance depends on the individual target and the sampled detections, not simply the observation rate.

![Single-object frame-skipping comparison](results/improved_v2/frame_skipping/baseline_vs_improved.png)

### 3. Multi-object tracking

The baseline and improved covariance configurations were transferred unchanged to the multi-object tracker and evaluated across five observation frequencies.

| Observation rate | Baseline MOTA (%) | Improved MOTA (%) | Baseline IDF1 (%) | Improved IDF1 (%) |
|---:|---:|---:|---:|---:|
| 30 FPS | 8.51 | 39.12 | 37.62 | 51.41 |
| 15 FPS | 9.88 | 40.43 | 36.04 | **52.38** |
| 10 FPS | -1.16 | **45.99** | 32.09 | 52.00 |
| 6 FPS | 13.80 | 43.44 | 36.42 | 45.47 |
| 3 FPS | 21.03 | 32.64 | 32.72 | 42.27 |

![Multi-object frame-skipping comparison](results/multi_object/mot_frame_skipping_comparison.png)

The improved configuration achieved higher MOTA and IDF1 at every tested observation frequency. At 10 FPS, compared with the baseline at the same rate, identity switches decreased from 157 to 52, and false positives decreased from 3,494 to 1,145.

The best observed MOTA was obtained at 10 FPS rather than 30 FPS. This is a result for the selected sequence, not evidence that reducing observations universally improves tracking.

### Summary of findings

| Research question | Key finding |
|---|---|
| RQ1 | Kalman filtering reduced position RMSE by 31.60% in the controlled experiment. |
| RQ2 | Occlusion, incorrect associations and inappropriate gating contributed to tracking failures. |
| RQ3 | Single-object robustness depended on observation frequency, target visibility and motion characteristics. |
| RQ4 | Covariance tuning reduced mean single-object RMSE from 452.84 to 80.51 px at 30 FPS. |
| RQ5 | The selected covariance configuration improved MOTA and IDF1 at all tested observation rates on this sequence. |
| RQ6 | Moderate observation sparsity remained viable, but severe sparsity at 3 FPS introduced significant challenges. |

## Qualitative Results

The most informative video demonstrations compare the baseline and improved multi-object trackers at 10 FPS, and show the limitations of tracking at 3 FPS. Full-length videos can be found below 

- [Baseline multi-object tracking (10 fps)](https://drive.google.com/file/d/1pKTVLS6l6QNl367NpO08J9-490Qd9q9a/view?usp=drive_link)
- [Improved multi-object tracking (10 fps)](https://drive.google.com/file/d/1uXAgSF5TmdlKys9Poo0aPMEQLtGh81mu/view?usp=drive_link) 
- [Improved multi-object tracking (3 fps)](https://drive.google.com/file/d/1Jz9fYdQEUimgSRjXBMlDzPWrdBX2EciZ/view?usp=drive_link)

## Repository Structure

```text
kalman-visual-tracking/
├── notebooks/
│   ├── 01_Single_Object_Tracking.ipynb
│   └── 02_Multi_Object_Tracking.ipynb
├── results/
│   ├── baseline_v1/
│   ├── improved_v2/
│   │   ├── experiment_A/
│   │   ├── experiment_B/
│   │   ├── experiment_C/
│   │   └── frame_skipping/
│   └── multi_object/
├── report/
│   └── Kalman_Visual_Tracking_Report.pdf
|   └── Kalman_Visual_Tracking_Report.tex
├── .gitignore
└── README.md
```

The results directories correspond to the output paths already used in the notebooks. Only selected figures and summary tables are available here; detailed predictions and video outputs can be regenerated by running the experiments or check out the [this folders](https://drive.google.com/drive/folders/1BcrbIFJsAnI-H3sONPcH_CqdekshVrLh?usp=sharing)

## Reproducing the Experiments

Both notebooks were developed in Google Colab using Python, NumPy, pandas, SciPy, Matplotlib, Seaborn and OpenCV. Multi-object evaluation uses `motmetrics`; video encoding also requires FFmpeg.

1. Download MOT17 from the [official MOTChallenge website](https://motchallenge.net/data/MOT17/).
2. Extract the `MOT17-09-FRCNN` training sequence into the project's `data/` directory, following this layout:

   ```text
   data/
   └── MOT17-09-FRCNN/
       ├── det/
       │   └── det.txt
       ├── gt/
       │   └── gt.txt
       ├── img1/
       └── seqinfo.ini
   ```

3. Open the notebooks in Google Colab and mount Google Drive. Install any missing dependencies:

   ```python
   %pip install numpy pandas scipy matplotlib seaborn opencv-python motmetrics
   ```

4. Update the `PROJECT_DIR` variable in both notebooks to point to your project folder. Ensure FFmpeg is installed if generating videos.
5. Run [Notebook 1 — Single-object tracking](notebooks/01_Single_Object_Tracking.ipynb) to reproduce the baseline, covariance tuning and frame-skipping experiments.
6. Run [Notebook 2 — Multi-object tracking](notebooks/02_Multi_Object_Tracking.ipynb) to evaluate the baseline and improved configurations on the full sequence.

The dataset is not uploaded in this repository. Please follow the dataset provider's terms when downloading or sharing footage and derived visualisations.

## Limitations and Future Work

- Experiments use a single training sequence, with covariance parameters selected on two pedestrians from that same sequence.
- Single-object initialization uses ground truth to identify the initial detection.
- The motion-only tracker can associate the wrong identity during prolonged occlusion or crowded interactions.
- The simplified evaluation does not reproduce the official MOTChallenge benchmark protocol.
- Computational speed and energy savings were not measured.

Potential next steps include evaluating held-out sequences, testing multiple frame-sampling offsets, improving track lifecycle management and incorporating appearance-assisted association inspired by Deep SORT.

## Technical Report

For experimental methodology, detailed results and discussion, see the [technical report](report/Kalman_Visual_Tracking_Report.pdf).
