# Smartphone Activity Recognition

This project uses a phone's accelerometer and gyroscope data to recognise six activities: walking, walking upstairs, walking downstairs, sitting, standing and laying.

![Confusion matrix for the six activities](images/confusion_matrix.png)

## Results

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline (always predicts the most common activity) | 18.2% | Not measured |
| Random Forest, 100 trees | **92.6%** | **92.4%** |

The people in the test set do not appear in the training set. This shows how the model performs on new users.

## Where it makes mistakes

- **Sitting and standing** are the hardest to separate. 50 sitting samples were predicted as standing, and 43 standing samples as sitting.
- **Walking upstairs** was predicted as normal walking 44 times.
- **Laying** was the easiest activity, with precision and recall of 1.00 after rounding.

## Data

The project uses the [UCI Human Activity Recognition Using Smartphones](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones) dataset.

- 7,352 training samples and 2,947 test samples
- 561 features per sample, already calculated from the sensor signals

## Run it

1. Open `smartphone_activity_recognition.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Choose **Runtime > Run all**. The notebook downloads the dataset itself.

## Limits and next steps

- The model uses ready-made features, not the raw sensor signals.
- Only one model type was compared with the baseline.
- A next step is to record new data from a phone or an IMU sensor and test the model on it.

Completed as part of the Elevvo Pathways Machine Learning Internship.
