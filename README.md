# Historical Document Restoration

AI375 - Digital Image Processing  
Jordan University of Science and Technology (JUST)  
First Semester 2026/2027

## Project Overview

This project aims to restore degraded historical documents
using classical digital image processing techniques.

The main goal is to improve document readability, correct
uneven illumination, reduce noise, and preserve text details.

## Dataset

[DIBCO Dataset - Kaggle](https://www.kaggle.com/datasets/shreyatiwari18/dibco-dataset)

The dataset contains 5,188 image-ground truth pairs
with a resolution of 256 x 256 pixels.

| Split | Images |
|---|---:|
| Training | 3,631 |
| Validation | 520 |
| Testing | 1,037 |
| Total | 5,188 |

## Phase 1 - Completed

- Dataset loading and preparation
- Image and ground truth matching
- Gaussian background estimation
- Illumination correction
- Mean filtering
- Median filtering
- Adaptive filtering
- Otsu thresholding
- Histogram analysis
- Quantitative evaluation
- Interactive demonstration

## Results

The methods were evaluated on 924 test patches
containing text.

| Method | PSNR (dB) | Precision | Recall | F-measure |
|---|---:|---:|---:|---:|
| Baseline Otsu | 16.8347 | 0.8190 | 0.8996 | 0.8190 |
| Illumination + Otsu | 16.8310 | 0.9201 | 0.7915 | 0.8313 |
| Mean + Otsu | 17.5171 | 0.9123 | 0.8301 | 0.8519 |
| Median + Otsu | 17.0851 | 0.9275 | 0.7970 | 0.8388 |
| Adaptive + Otsu | 17.1178 | 0.9318 | 0.7900 | 0.8382 |

The best overall results among the tested methods were
obtained using illumination correction, mean filtering,
and Otsu thresholding.

## Project Files

- [Phase 1 Notebook](./Phase1.ipynb)
- [Google Colab Notebook and Demo](https://colab.research.google.com/drive/1SsfxqG3ctv3z-FvgMvad_XT0VZ7w_tv7)
- [Phase 1 Progress Report](https://docs.google.com/document/d/1BeeQHP9QOYXnDq1GzSJDkA3uXXo0yRlj/edit) (restricted access)

## How to Run

1. Download the DIBCO dataset from Kaggle.
2. Open Phase1.ipynb in Google Colab.
3. Upload DIBCO_dataset.zip to /content/.
4. Run all notebook cells.
5. Change PATCH_INDEX to test different document images.

## Tools and Libraries

- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Phase 2 - Future Work

- Gamma correction
- Image sharpening
- Filter parameter analysis
- Comparison across degradation types
- Arabic document restoration
- Complete restoration pipeline
- Final quantitative evaluation

## Project Status

- [x] Phase 1
- [ ] Phase 2
