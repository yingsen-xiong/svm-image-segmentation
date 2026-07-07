# SVM Image Segmentation Project

This project explores image segmentation using Support Vector Machines (SVM) with RGB/NRG imagery, mask data, HOG features, and scikit-learn pipelines.

## Project Structure

```text
.
├── USA_segmentation/
│   ├── RGB_images/
│   ├── NRG_images/
│   └── masks/
├── svm_segmentation.ipynb.ipynb
├── Untitled.ipynb
├── Untitled1.ipynb
├── trained_svm_model.joblib
├── svm_enhanced.joblib
└── svm_hog_model.joblib
```

## Main Files

- `svm_segmentation.ipynb.ipynb`: main notebook for SVM-based segmentation experiments.
- `Untitled.ipynb` and `Untitled1.ipynb`: additional experiment notebooks.
- `USA_segmentation/`: image and mask dataset used by the notebooks.
- `*.joblib`: trained SVM model artifacts.

## Requirements

Install the Python dependencies with:

```bash
pip install -r requirements.txt
```

The notebooks were built around common computer vision and machine learning libraries:

- OpenCV
- NumPy
- Matplotlib
- scikit-learn
- scikit-image
- joblib

## GitHub Notes

This repository contains large model and image files. Use Git LFS before pushing:

```bash
git lfs install
git lfs track "*.joblib"
git lfs track "*.png"
```

The `.gitattributes` file in this repository already tracks those file types with Git LFS.

## How to Run

1. Clone the repository.
2. Install dependencies from `requirements.txt`.
3. Open the notebooks in Jupyter Notebook or JupyterLab.
4. Run the cells using the dataset folders under `USA_segmentation/`.

