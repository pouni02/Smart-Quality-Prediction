# Smart Quality Prediction

This repository showcases two AI projects focused on industrial quality and predictive maintenance:

1. **Tabular Data Analysis**
   - Models: Random Forest, XGBoost, Neural Networks  
   - Pipeline: preprocessing, feature engineering, stratified split  
   - Evaluation: accuracy, F1-score, precision, recall  
   - Visualization: feature importance, performance metrics  
   - Goal: predict product quality and detect potential faults using structured datasets.

2. **Image-Based Defect Detection**  
   - Models: Convolutional Neural Network (CNN)  
   - Data augmentation: rotation, horizontal flip, rescaling  
   - Evaluation: accuracy, confusion matrix, per-class metrics  
   - Goal: classify parts as 'ok' or 'defect' using grayscale images, even for unseen orientations or rotations.

## How it works

- **Tabular data**: Clean and preprocess numerical & categorical features, handle missing values and outliers, then train classical ML models or neural networks.  
- **Image data**: Load images via `ImageDataGenerator`, augment for robustness, train a CNN, and evaluate with accuracy & confusion matrix.  

## Usage

- Clone the repo.
- For tabular models: place your CSV in `dataset/` and run `tabular_model.ipynb`.  
- For image models: structure folders as `dataset/train/{ok,defect}` and `dataset/test/{ok,defect}`, then run `Predicting defect mechanical parts thanks to AI.ipynb`.  
- Individual predictions: call `predict_image(path, model)`.

## Results

- Tabular: high accuracy & F1-score on test set, important features identified via Random Forest.  (~70% accuracy)
- Images: robust classification for both seen and rotated parts, visual feedback with confusion matrix and training curves. (~80% accuracy)

## Conclusion

These projects demonstrate how AI can assist in industrial quality assurance, combining structured data and computer vision to predict and detect defects efficiently.
