# DWT-SVD-CLAHE for Medical Image Enhancement

A Python implementation of a hybrid **Discrete Wavelet Transform (DWT)**, **Singular Value Decomposition (SVD)**, and **Contrast Limited Adaptive Histogram Equalization (CLAHE)** algorithm for enhancing grayscale medical images. The proposed method improves image contrast while preserving structural details, making it suitable for preprocessing in medical image analysis.

---

## Overview

Medical images often suffer from low contrast and poor visibility, which can affect diagnosis and subsequent image analysis tasks. This project implements a hybrid enhancement framework that combines:

- **Discrete Wavelet Transform (DWT)** for multi-resolution decomposition.
- **Singular Value Decomposition (SVD)** for illumination enhancement.
- **Contrast Limited Adaptive Histogram Equalization (CLAHE)** for local contrast improvement.

The combination of these techniques enhances image quality while minimizing noise amplification and preserving important anatomical structures.

---

## Features

- Hybrid DWT-SVD-CLAHE enhancement algorithm
- Improves local and global image contrast
- Preserves structural and edge information
- Supports grayscale medical images
- Simple Python implementation
- Suitable for preprocessing in AI-based medical image analysis

---

## Algorithm Workflow

1. Read the grayscale medical image.
2. Apply **Discrete Wavelet Transform (DWT)** to decompose the image into approximation and detail coefficients.
3. Perform **Singular Value Decomposition (SVD)** on the approximation coefficients.
4. Modify singular values to improve illumination.
5. Reconstruct the enhanced approximation coefficients.
6. Apply **CLAHE** for local contrast enhancement.
7. Perform inverse DWT to reconstruct the enhanced image.
8. Save and display the enhanced image.

---

## Project Structure

```text
DWT-SVD-CLAHE/
│
├── main.py
├── dwt_svd_clahe.py
├── utils.py
├── metrics.py
├── requirements.txt
├── README.md
│
├── input_images/
│   ├── CT/
│   ├── MRI/
│   └── Xray/
│
├── output_images/
│
└── sample_results/
```

---

## Requirements

- Python 3.9 or later

### Required Libraries

```text
numpy
opencv-python
pywavelets
scikit-image
matplotlib
scipy
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install numpy opencv-python pywavelets scikit-image matplotlib scipy
```

---

## Input

The program accepts grayscale medical images such as:

- CT
- MRI
- X-ray

Supported image formats:

- PNG
- JPG
- JPEG
- BMP
- TIFF

---

## Output

The program generates:

- Enhanced medical image
- Image quality metrics (optional)
- Visual comparison between original and enhanced images

---

## Evaluation Metrics

The enhancement performance can be evaluated using:

- Entropy
- PSNR (Peak Signal-to-Noise Ratio)
- SSIM (Structural Similarity Index)
- AMBE (Absolute Mean Brightness Error)
- RMSE (Root Mean Square Error)
- MSE (Mean Square Error)
- Standard Deviation
- Edge Preservation Index (EPI)

---

## Running the Project

Run the main script:

```bash
python main.py
```

or

```bash
python dwt_svd_clahe.py
```

---

## Applications

- Medical image preprocessing
- Computer-Aided Diagnosis (CAD)
- CT image enhancement
- MRI image enhancement
- Chest X-ray enhancement
- Biomedical image analysis
- Deep learning data preprocessing

---

## Sample Workflow

```
Input Image
      │
      ▼
Discrete Wavelet Transform (DWT)
      │
      ▼
Approximation Coefficients
      │
      ▼
Singular Value Decomposition (SVD)
      │
      ▼
Modify Singular Values
      │
      ▼
Reconstruct Approximation
      │
      ▼
CLAHE Enhancement
      │
      ▼
Inverse DWT
      │
      ▼
Enhanced Image
```

---

## Future Improvements

- Adaptive CLAHE parameter selection
- Multi-objective optimization using evolutionary algorithms
- GPU acceleration
- Color medical image enhancement
- Integration with deep learning models
- Batch image processing

---

## Citation

If you use this project in your research, please cite the corresponding publication or acknowledge this repository.

---

## License

This project is intended for academic and research purposes. You may modify and use the code with proper attribution.

---

## Author

**Mrs. Sanhita Manna**

Assistant Professor  
Department of Electronics and Communication Engineering  
GITAM (Deemed to be University), Bengaluru

**Research Interests**

- Medical Image Processing
- Biomedical Signal Processing
- Image Enhancement
- Computer Vision
- Artificial Intelligence
- Evolutionary Optimization
