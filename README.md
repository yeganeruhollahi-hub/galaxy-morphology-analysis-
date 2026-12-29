# Machine Learning for Galaxy Morphology

An independent exploratory data analysis project investigating whether machine learning models can distinguish smooth and featured galaxy morphologies using astronomical images.

## Project Overview

This project uses the **Galaxy Zoo 2 (GZ2) catalogue** published by Hart et al. (2016), together with galaxy images retrieved from the **Sloan Digital Sky Survey (SDSS)**.

The objective is to build and evaluate baseline machine learning models for binary galaxy morphology classification.

## Dataset

- Catalogue: Galaxy Zoo 2, Hart et al. (2016), Full Catalogue
- Image source: SDSS Data Release 18 (DR18)
- Original catalogue: 239,695 galaxies
- Image sample: 999 galaxies
- Classes: Smooth and Featured

Galaxy labels were derived from debiased vote fractions using predefined thresholds. Ambiguous cases were excluded.

## Methodology

Two machine learning approaches were investigated:

1. **Logistic Regression:** Classification using flattened grayscale image pixels.
2. **HOG + SVM:** Histogram of Oriented Gradients (HOG) for feature extraction, followed by a Support Vector Machine (SVM) classifier.

The image dataset was divided into training and test sets using stratified sampling. Five-fold cross-validation was also performed on the training data.

## Results

| Model | Test Accuracy |
|---|---:|
| Logistic Regression | 57.0% |
| HOG + SVM | 66.5% |

The HOG + SVM model achieved a mean cross-validation accuracy of approximately 67.5% (± 6.1%).

These preliminary results suggest that image-based machine learning can identify some galaxy morphology patterns, although further validation is necessary.

## Limitations

- The image sample contains only 999 galaxies.
- Galaxy labels are based on human classifications and threshold-based binarization.
- Images were retrieved from SDSS using catalogue coordinates.
- The evaluation uses a single train-test split.
- The test set was used during model comparison and is therefore not a fully independent final evaluation.

## Tools and Technologies

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Scikit-image, Jupyter Notebook.

## Project Structure

- `notebooks/`: Data exploration, image processing, model training and evaluation.
- `data/`: Image samples and metadata.
- `results/`: Model comparison tables and evaluation figures.
- `requirements.txt`: Python dependencies.

## Installation

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter Notebook or Visual Studio Code to explore the analysis.

## Project Status

Independent exploratory project. Further validation and documentation are ongoing.

## Acknowledgements

This project uses data from Galaxy Zoo 2 and images from the Sloan Digital Sky Survey (SDSS).

## Author

Yeganeh Ruhollahi
