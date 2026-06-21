# Predicting Fixation Duration From Eye-Tracking Features

This project uses de-identified fixation-level eye-tracking data to examine whether gaze behavior, head movement, saccade characteristics, blink context, and spatial features can predict how long a visual fixation lasts.

The analysis compares regression and classification models and also tests whether grouping similar fixation patterns with K-means clustering improves prediction.

## Data

The dataset contains fixation-level observations from Pupil Labs eye-tracking recordings. Each row represents one fixation and includes gaze position, gaze stability, gaze direction, head movement, previous-saccade features, and blink context.

The de-identified dataset is available here:

[Download the data from Google Drive](https://drive.google.com/file/d/1vnAi6Ui03feffcGGy3YlqwR5K3wZgtZA/view?usp=drive_link)

The notebook downloads the CSV automatically when it is first run. The data file does not need to be uploaded to this repository.

## Models

The notebook includes:

* Linear regression and random forest regression for continuous fixation-duration prediction
* Logistic regression, random forest, and multilayer perceptron classification for short, medium, and long fixations
* K-means clustering followed by cluster-specific modeling
* Permutation importance for examining which features contribute most to random forest predictions

## Important Modeling Choices

`n_gaze_samples` is excluded because it can act as a close proxy for fixation duration and could artificially inflate model performance.

Preprocessing is learned from the training data only. This includes feature scaling, categorical encoding, duration-category cutoffs, and fixation-distance zones. This prevents information from the test set from influencing model training.

Screen zones, blink variables, and fixation-distance zones are treated as categorical variables rather than continuous measurements.

## Running the Notebook

Install the required packages:

```bash
pip install -r requirements.txt
```

Then open and run:

```bash
jupyter notebook fixation_duration_modeling.ipynb
```

The notebook downloads the dataset automatically and saves a local copy in a `data` folder.

## Interpretation

This is an exploratory machine-learning project. Model performance reflects patterns within this dataset and should not be interpreted as a causal explanation of fixation behavior. Generalization to entirely new participants should be evaluated with participant-level validation when participant identifiers are available.
