# EigenFaces and FisherFaces for Face Recognition

This project implements face recognition using **PCA (Eigenfaces)** and **Fisher Discriminant Analysis (Fisherfaces)** with k-NN classifiers on frontal face images.

## Repository contents

- `Discriminant_Analysis.rmd`  
  R Markdown with the full implementation:
  - PCA/Eigenfaces and Fisherfaces feature extraction.
  - k-NN classifiers in the low-dimensional spaces.
  - Comparison with a classifier built on the original pixel space.
  - Discussion of parameter choices (variance retained, k, similarity metric, threshold).

- `Discriminant_Analysis.html`  
  Compiled HTML report with methodology, experiments, and results.  
  If GitHub cannot render it due to size, **download and open it locally** in a browser.

## Face images and privacy

The facial image datasets used in this project are not included in the repository for privacy reasons.  
However, similar frontal face datasets (e.g., standard Eigenfaces/Fisherfaces benchmark sets) can be easily obtained from public sources on the Internet and plugged into the same code structure.

