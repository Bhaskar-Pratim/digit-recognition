# Handwritten Digit Recognition

A beginner machine learning project that reads handwritten digits (0–9) from small 8×8 pictures.

## Data
The `load_digits` dataset from scikit-learn: 1,797 labelled images. 80% were used for training and 20% (360 images) for testing, with `random_state=42`.

## Results

| Model | Test accuracy | Correct out of 360 |
|---|---|---|
| Logistic Regression | 97.5% | 351 |
| K-Nearest Neighbours | 98.6% | 355 |
| Support Vector Machine | 98.6% | 355 |

## Mistakes
Logistic Regression got 9 images wrong. In 4 of them, it guessed 5 when the true digit was 3, 6, 7 or 8. Some of these images are unclear at such a low resolution.

## Limitations
This is a small, clean dataset and the results come from a single train/test split. A difference of 4 images is too small to say which model is truly better.

## How to run
Open `digits.ipynb` in Google Colab and run the cells from top to bottom.

## Acknowledgement
Built as a learning project with help from Claude.
