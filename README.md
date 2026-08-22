# Live Scoring System for Taekwondo

An automated **Taekwondo Poomsae scoring system** that uses **MediaPipe Pose** and an **LSTM model** to recognize Poomsae steps and calculate a score.

The system extracts body landmarks from video frames, analyzes the movement sequence, and identifies whether each step is performed correctly, missed, or performed out of order.

Separate models are used for:

- Front View
- Back View
- Left View
- Right View

---

## System Architecture

```text
Video / Camera
      ↓
MediaPipe Pose
      ↓
33 Body Landmarks
      ↓
Pose Normalization
      ↓
40-Frame Sequences
      ↓
LSTM Model
      ↓
Step Prediction
      ↓
Poomsae Scoring
```

---

## Project Structure

```text
Live_Scoring_system_for_Taekwondo/
│
├── Back_View/
├── Front_View/
├── Left_View/
├── Right_View/
│
└── README.md
```

Each view contains the main scripts:

```text
frame_found.py
prepare_dataset_clean_3.py
train_model_2.py
runrealtime_3.py
```

---

## Model Training

### `train_model_2.py`

Trains the LSTM model to recognize Poomsae steps.

### Model Architecture

| Layer   | Configuration       |
| ------- | ------------------- |
| LSTM    | 128 units           |
| Dropout | 0.6                 |
| LSTM    | 128 units           |
| Dropout | 0.6                 |
| Dense   | 64, ReLU            |
| Output  | 22 classes, Softmax |

Total parameters: **258,006**

### Data Split

- Training: Videos 1–10
- Validation: Videos 11–13
- Testing: Videos 14–15

### Back View Results

| Metric             |    Result |
| ------------------ | --------: |
| Test Accuracy      | **96.4%** |
| Weighted Precision | **97.4%** |
| Weighted Recall    | **96.4%** |
| Weighted F1 Score  | **96.5%** |

---

## Main Challenges

### Different Video FPS

Videos were recorded at 30, 60, and 120 FPS.

**Solution:** All videos are converted to 30 FPS before processing.

### Different Performer Heights

People have different heights and may stand at different distances from the camera.

**Solution:** Hip-centering and height normalization are applied.

### Small Dataset

The dataset contains a limited number of training videos.

**Solution:** Noise augmentation, dropout, and early stopping are used to reduce overfitting.

### Jetson Nano Deployment

MediaPipe is not directly supported by the Jetson Nano environment using JetPack 4.6.1 and Python 3.6.9.

Because of this limitation, cloud-based processing using **AWS** was considered for MediaPipe and TensorFlow inference.

---

## Technologies

- Python
- MediaPipe Pose
- OpenCV
- TensorFlow / Keras
- LSTM
- NumPy
- Pandas
- Scikit-learn
- AWS
- Docker

---

## Run the Project

Choose the required camera view:

```bash
cd Back_View
```

Then run:

```bash
python frame_found.py
python prepare_dataset_clean_3.py
python train_model_2.py
python runrealtime_3.py
```

---

## Summary

This project uses **pose estimation and LSTM-based sequence recognition** to automate Taekwondo Poomsae scoring.

The Back View model achieved **96.4% test accuracy**, showing that MediaPipe pose landmarks combined with an LSTM model can effectively recognize and evaluate Taekwondo movements.
