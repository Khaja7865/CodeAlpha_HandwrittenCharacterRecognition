# Handwritten Character Recognition

## Project Overview
This project recognizes handwritten English letters using deep learning models trained on the EMNIST Letters dataset.

## Objectives
- Recognize handwritten English alphabets (A–Z).
- Preprocess handwritten images for model prediction.
- Compare MLP and CNN performance.
- Predict letters from unseen handwritten images.

## Dataset
**EMNIST Letters Dataset** – 26 alphabet classes.

Dataset split:
- Training: 71,040 images
- Validation: 8,880 images
- Testing: 8,880 images

## Models Used
1. Multi-Layer Perceptron (MLP)
2. Convolutional Neural Network (CNN)

## Results

| Model | Training Accuracy | Validation Accuracy |
|---|---:|---:|
| MLP | 91.30% | 90.80% |
| CNN | 93.32% | 93.28% |

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Project Workflow
1. Dataset loading
2. Image preprocessing
3. Train-validation-test splitting
4. MLP model training
5. CNN model training
6. Model performance comparison
7. Unseen image prediction

## How to Run
1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in order.
4. Upload a handwritten image when prompted for prediction.

## Disclaimer
This project is developed for educational and internship purposes.
