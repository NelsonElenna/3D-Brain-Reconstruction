# 3D Brain Reconstruction

A Python program that stacks 2D MRI slices and reconstructs a 3D brain surface.

## How to run

Open the `.ipynb` notebook in Google Colab and run all the cells.

## Method

Otsu thresholding separates tissue from background, then the marching cubes algorithm builds a surface.

## Data

The MNI152 template provided by nilearn: an average of many adult brains, not a single patient. The slices are taken from this 3D volume and stacked again.

## Limitations

A learning project. A single threshold is not a full brain segmentation, and the volume figure is not a clinical measurement.
