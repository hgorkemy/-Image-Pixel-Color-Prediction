# Image Pixel Color Prediction using Machine Learning

This project demonstrates pixel color prediction from image coordinates using multiple supervised learning classifiers. Given training pixels extracted from images (with their coordinates and colors), the models predict the color of any arbitrary pixel in the image.

## Project Overview

**Objective:** Compare different classification algorithms for predicting pixel colors based on 2D coordinates, analyzing performance on both linearly and non-linearly separable data.

## Classifiers Used

| Classifier | Description |
|------------|-------------|
| **Decision Tree** | Tree-based classifier that creates orthogonal decision boundaries |
| **Artificial Neural Network (ANN)** | Multi-layer perceptron with backpropagation |
| **Gradient Boosting** | Ensemble method combining multiple weak learners |

## Project Structure

```
ml-project/
├── ML_Assesment_Formulation - DT.ipynb    # Decision Tree implementation
├── ML_Assesment_Formulation-ANN.ipynb     # ANN implementation
├── ML_Assesment_Boost.ipynb               # Gradient Boosting implementation
├── ML_Assesment_GridSearch.ipynb          # Hyperparameter optimization
├── ML_Assesment_Hypermeter_Tuning.ipynb   # Hyperparameter tuning variations
├── ML_Assesment_Sensitive.ipynb           # Sensitivity analysis
├── Lineer_bozuk1.png                      # Linear separable training data
├── nonlineer_bozuk.png                    # Non-linear separable training data
├── data12.png, data22.png                 # Alternative datasets for sensitivity study
├── predicted_*.png                        # Model prediction outputs
├── requirements.txt                       # Python dependencies
└── README.md                              # This file
```

## Results Summary

### Linear Data Performance

| Classifier | Test Accuracy | 5-Fold CV Mean |
|------------|---------------|----------------|
| Decision Tree | 100% | 94.89% |
| Gradient Boosting | 100% | 94.89% |
| ANN | 72.53% | 60.88% |

### Non-Linear Data Performance

| Classifier | Test Accuracy | 5-Fold CV Mean |
|------------|---------------|----------------|
| Decision Tree | 99.89% | 75.69% |
| Gradient Boosting | 99.18% | 75.09% |
| ANN | 79.43% | 69.38% |

## Key Findings

1. **Decision Tree and Gradient Boosting** excel at this task due to their ability to create axis-aligned decision boundaries that match image pixel structure
2. **ANN underperforms** on this specific task, likely due to the discrete nature of pixel classification
3. **Cross-validation scores** reveal potential overfitting, especially on non-linear data

## Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ml-image-pixel-prediction.git
cd ml-image-pixel-prediction

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

## Usage

1. Open any of the notebook files in Jupyter
2. Run cells sequentially to see the analysis
3. Modify input images to test with your own data

## Methodology

### Data Preprocessing
- RGB colors converted to integer format: `(R << 16) + (G << 8) + B`
- White pixels (background) filtered out
- 70/30 train-test split with random_state=42 for reproducibility

### Evaluation Metrics
- Accuracy Score
- Precision, Recall, F1-Score
- 5-Fold Cross-Validation

### Hyperparameter Tuning
- GridSearchCV for optimal parameter selection
- Manual tuning experiments for comparison

## Technologies Used

- Python 3.x
- scikit-learn
- NumPy
- Pillow (PIL)
- Jupyter Notebook

## License

This project is for educational purposes as part of a Machine Learning assessment.

## Author

Halil Görkem Yiğit
