# Video Stabilization Using Optical Flow and Affine Motion Estimation

## Overview

This project implements a video stabilization system using OpenCV to reduce unwanted camera shake and produce smoother video playback. The approach tracks feature points across consecutive frames, estimates camera motion, smooths the estimated trajectory, and reconstructs the video using the corrected transformations.

The stabilization process improves visual quality while preserving the original scene content, making it suitable for handheld recordings and mobile camera footage.

## Processing Pipeline

The stabilization algorithm follows three primary stages:

### 1. Motion Estimation

* Detect reliable feature points in each video frame.
* Track these points between consecutive frames using optical flow.
* Estimate the camera motion by computing an affine transformation that describes the movement between frames.

### 2. Motion Smoothing

* Accumulate the estimated transformations to generate the camera trajectory.
* Apply a moving average filter to smooth abrupt changes caused by camera shake.
* Compute corrected transformations based on the smoothed trajectory.

### 3. Video Reconstruction

* Warp each frame using the corrected transformation matrices.
* Reduce unwanted motion while maintaining the natural movement of the scene.
* Produce a stabilized video with improved visual consistency.

## OpenCV Functions Used

### `cv2.calcOpticalFlowPyrLK()`

Tracks sparse feature points between successive frames using the pyramidal Lucas–Kanade optical flow algorithm.

**Key Outputs**

* **nextPts** – Updated positions of tracked feature points.
* **status** – Indicates whether each feature was successfully tracked.
* **err** – Tracking error associated with each feature point.

### `cv2.estimateAffinePartial2D()`

Computes a partial affine transformation between two sets of corresponding feature points. The transformation estimates translation, rotation, and uniform scaling while remaining robust to outliers.

**Parameters**

* **from** – Feature points from the previous frame.
* **to** – Corresponding feature points in the current frame.
* **inliers** – Mask identifying valid feature correspondences.

> **Note:** For OpenCV versions earlier than 3.0, `estimateRigidTransform()` is commonly used instead of `estimateAffinePartial2D()`.

## Features

* Automatic feature tracking
* Optical flow-based motion estimation
* Affine transformation modeling
* Camera trajectory smoothing
* Reduction of frame-to-frame jitter
* Stabilized video reconstruction
* Compatible with OpenCV and Python

## Requirements

* Python 3.x
* OpenCV (`opencv-python`)
* NumPy

## Output

The application processes an input video containing camera shake and generates a stabilized version with smoother motion and reduced jitter while preserving the overall scene structure.
