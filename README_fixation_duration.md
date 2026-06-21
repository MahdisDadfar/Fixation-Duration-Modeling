# Predicting Fixation Duration From Eye-Tracking Features

This project uses fixation-level eye-tracking data to predict how long a person maintains a visual fixation. It compares regression and classification models, then tests whether clustering fixation patterns before modeling improves held-out performance.

## What the project does

- Predicts log-transformed fixation duration with linear regression and random forest regression.
- Classifies fixations as short, medium, or long with logistic regression and an MLP classifier.
- Uses K-means clustering on training data and compares cluster-specific models with full-data models.
- Reports permutation importance for the random forest instead of making unsupported claims about which features matter.

## Data

The analysis uses de-identified fixation-level observations from Pupil Labs eye-tracking recordings. Each row represents a fixation and includes gaze position, gaze stability, gaze direction, head movement, prior saccade features, and blink context.

The notebook downloads the data automatically from a shared Google Drive link. You do not need to upload the CSV to GitHub. The downloaded copy is stored locally at `data/eye_tracking_fixations.csv` and is excluded by `.gitignore`.

The CSV needs the following columns:

```text
fix_duration_ms
fix_x
fix_y
screen_zone
gaze_disp_x
gaze_disp_y
gaze_vel_mean_pxs
mean_azimuth_deg
mean_elevation_deg
mean_pitch_deg
mean_roll_deg
mean_yaw_deg
head_gyro_mean_degs
prev_sacc_duration_ms
prev_sacc_amplitude_deg
prev_sacc_mean_vel_pxs
blink_before_500ms
blink_after_500ms
```

If the file also includes a participant or session identifier such as `participant_id`, `subject_id`, `session_id`, or `recording_id`, the notebook uses a grouped train-test split. Otherwise, it uses a reproducible row-level split.

## Important modeling choices

- Fixations are limited to positive durations up to 1,000 ms, matching the original project rule.
- Predictor-wide percentile trimming is not used. Large gaze or head-movement values can be meaningful behavior, not necessarily errors.
- `n_gaze_samples` is intentionally excluded. It is closely tied to the time span of a fixation and can behave like a direct proxy for the outcome being predicted.
- Scaling, categorical encoding, duration-class cutoffs, and distance-zone cutoffs are fit from training data only.
- `screen_zone`, blink context, and the engineered fixation-distance zone are encoded as categorical variables.

## Setup

```bash
python -m venv .venv
```

Activate the environment, then install the packages:

```bash
pip install -r requirements.txt
```

Open and run the notebook from the repository root:

```bash
jupyter lab notebooks/fixation_duration_modeling.ipynb
```

## Repository layout

```text
.
├── data/
│   └── README.md
├── notebooks/
│   └── fixation_duration_modeling.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Interpretation

Regression is evaluated with MAE, RMSE, and R². Classification is evaluated with accuracy and macro F1. The K-means section is an empirical comparison, not an assumption that clustering should help. If cluster-specific models score lower on the held-out test set, the simpler full-data models are preferable.

The notebook does not claim that a model will generalize to new participants unless the data include identifiers that make grouped validation possible.
