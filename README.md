# Machine Learning for Galaxy Morphology

An independent data analysis project exploring whether machine learning can distinguish smooth and featured galaxy morphologies using astronomical images.

## Project Overview

This project uses data from the **Galaxy Zoo 2 (GZ2) Hart et al. (2016) catalogue** and galaxy images retrieved from the **Sloan Digital Sky Survey (SDSS)**.

The goal is to build and evaluate baseline machine learning models for binary galaxy morphology classification.

## Dataset

- Source: Galaxy Zoo 2, Hart et al. (2016), Full Catalogue
- Image source: SDSS DR18
- Initial catalogue: 239,695 galaxies
- Image sample: 999 galaxies
- Classes: Smooth and Featured

Galaxy labels were derived from debiased vote fractions using predefined thresholds. Ambiguous cases were excluded.

## Methods

Two approaches were explored:

1. **Logistic Regression** using flattened grayscale image pixels.
2. **HOG + SVM**, using Histogram of Oriented Gradients for feature extraction and a Support Vector Machine for classification.

The dataset was divided into training and test sets, and five-fold cross-validation was used to further examine model performance.

## Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 57.0% |
| HOG + SVM | 66.5% |

The HOG + SVM model achieved a mean cross-validation accuracy of approximately 67.5%.

These results are preliminary and should not be interpreted as evidence of strong generalization.

## Limitations

- The image sample contains only 999 galaxies.
- Galaxy Zoo labels are based on human classifications and threshold-based binarization.
- Images were retrieved from SDSS using catalogue coordinates.
- The evaluation uses a single train-test split and five-fold cross-validation.
- The test set was used during model comparison, so it is not a fully independent final evaluation.

## Tools and Technologies

Python, NumPy, Pandas, Matplotlib, Scikit-learn, Scikit-image, Jupyter Notebook.

## Project Status

Exploratory independent project. Further validation, documentation, and analysis are ongoing.

## Acknowledgements

Galaxy Zoo 2 and the Sloan Digital Sky Survey (SDSS) for providing the astronomical data and images.

## Author

Yegane Rohollahi
