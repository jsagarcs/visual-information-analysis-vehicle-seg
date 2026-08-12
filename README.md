
# Visual Information Analysis: Image Splitting & Merging

## Overview
A Python-based image processing pipeline developed for my final-year BSc Computer Science module in Visual Information Analysis. The project applies a divide-and-conquer approach to image segmentation, enhancement, and object reconstruction, operating across both spatial and frequency domains.

The core objective is to process an input image containing multiple distinct vehicles, enhance the image quality, accurately segment the vehicles and their constituent parts, and subsequently reconstruct the vehicles. The pipeline also explores experimental modifications, such as swapping parts between different vehicles and replacing the underlying background context.

## Pipeline Architecture

### 1. Image Enhancement
- **Spatial Domain:** Utilizes techniques such as Histogram Equalization and Contrast Limited Adaptive Histogram Equalization (CLAHE) to improve local contrast.
- **Frequency Domain:** Employs Fourier Transform, performing High-frequency emphasis filtering in the frequency domain.
- **Fusion:** Merges the spatial and frequency domain outputs to maximize overall image quality and clarity prior to feature extraction.

### 2. Object and Part Segmentation
- **Vehicle Isolation:** Separates multiple vehicles from the complex original background using dedicated segmentation functions.
- **Part Extraction:** Performs fine-grained segmentation of each vehicle into its individual structural components, leveraging both spatial and frequency features to define part shapes.

### 3. Reconstruction & Fusion
- **Direct Reconstruction:** Merges the segmented parts back together to faithfully recreate the original vehicles.
- **Contour Analysis:** Implements advanced reconstruction models utilizing contour properties and squared error minimization.
- **Part Swapping:** Experiments with algorithmic fusion by exchanging segmented components between two different vehicles.
- **Background Replacement:** Composites the reconstructed foreground vehicles onto a completely new background design without disrupting the segmented subjects.

## Technical Implementation
- **Language:** Python using the OpenCV image processing library
- **Domain:** Computer Vision / Digital Image Processing
