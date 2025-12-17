# Crowd Counter & Demographics Analysis

Machine Learning project for age/gender classification and crowd counting using computer vision.

## Project Overview
- **Part 1:** Age group and gender classification using UTKFace dataset
- **Part 2:** Crowd counting and face detection using WIDER FACE dataset

## Models
- Random Forest (Classical ML with HOG features)
- Convolutional Neural Network (Deep Learning)

## Requirements
```
tensorflow
opencv-python
scikit-learn
numpy
pandas
matplotlib
seaborn
pillow
```

## Installation
```bash
pip install -r requirements.txt
```

## Datasets
- **UTKFace:** Download from [UTKFace Dataset](https://susanqq.github.io/UTKFace/)
- **WIDER FACE:** Download from [WIDER FACE](http://shuoyang1213.me/WIDERFACE/)

Place datasets in `dataset/` folder:
```
dataset/
  UTKFace/
  wider_face/
    WIDER_val/
    wider_face_split/
```

## Usage
Open and run `CCCCrowd_Counter_Demographics_PRODUCTION.ipynb` in Jupyter Notebook or VS Code.

## Results
- Gender classification: ~90%+ accuracy
- Age group classification: ~70%+ accuracy
- Face detection with Haar Cascade on WIDER FACE dataset

## Author
ML Project 2025
