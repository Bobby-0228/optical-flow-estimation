# Optical Flow Estimation

Implementation and comparison of traditional and deep learning approaches for optical flow estimation.

This project explores motion estimation in image sequences using both classical computer vision algorithms and CNN (FlowNet). We implemented multiple optical flow methods and evaluated their efficiency and accuracy.

---

## Project Overview

Optical flow describes the motion of objects between consecutive image frames. Each pixel is assigned a motion vector representing its displacement between frames.

This project implements and compares multiple approaches for estimating optical flow.

---

## Methods

### 1. Traditional Methods

#### Lucas–Kanade (Sparse Optical Flow)

- Computes motion vectors only for selected feature points
- Assumes motion is constant within a small window
- Efficient for tracking keypoints

#### Farneback (Dense Optical Flow)

- Computes motion vectors for every pixel
- Uses polynomial expansion to model pixel intensity variations
- More detailed but computationally expensive

---

### 2. Deep Learning Approach

#### FlowNet

We implemented CNN-based optical flow estimation using FlowNet.

Two variants were tested:

- **FlowNetSimple**
![](assets/flownet-simple.png)
- **FlowNetCorrelation**
![](assets/flownet-corr.png)

where the refinement part is a decoder ensuring that during refining, each layer can incorporate detailed information from earlier stages, accordingly, enhance the accuracy of the optical flow estimation.
![](assets/refinement.png)

The network takes two consecutive frames as input and predicts a dense motion field.

---

## Dataset

Training optical flow models requires ground truth motion labels.  
We used the [**FlyingChairs dataset**](https://lmb.informatik.uni-freiburg.de/resources/datasets/FlyingChairs.en.html), which contains synthetic image pairs with ground truth optical flow.


---

## Evaluation Metric

We evaluated optical flow accuracy using **Endpoint Error (EPE)**:
EPE = sqrt((u_pred - u_gt)^2 + (v_pred - v_gt)^2)


Where:

- `(u_pred, v_pred)` = predicted flow
- `(u_gt, v_gt)` = ground truth flow

Lower EPE indicates higher accuracy.

---

## Model Training

Training configuration:

| Parameter | Value |
|----------|------|
| Optimizer | Adam |
| Epochs | 300 |
| Epoch size | 1000 |
| Batch size | 8 |
| Learning rate | 0.0001 |
| GPU | RTX 4090 |

Training time for each model was approximately **19.5 hours**.

![](assets/learning-curves.png)
---

## Optimization

We observed that optical flow models are sensitive to background noise when there is little motion.

To address this issue, we introduced a **motion detection module**:

- Optical flow is computed only when motion is detected between frames
- Reduces unnecessary computation
- Improves result stability



---

## Performance Comparison

| Method | Computation Time (ms) | Normalized |
|------|------|------|
| Our FlowNetS | 6.00 | 0.13 |
| Our FlowNetC | 6.59 | 0.14 |
| Pretrained FlowNetS | 7.75 | 0.17 |
| Pretrained FlowNetC | 8.56 | 0.19 |
| Farneback | 45.77 | 1.0 |

Deep learning models significantly outperformed traditional dense optical flow in computation speed.
![](assets/calc-time.png)

---

## Tech Stack

- Python
- PyTorch
- OpenCV
- NumPy

---

## Results Visualization

Optical flow results are visualized using color encoding:

- **Hue (color)** → motion direction
- **Brightness** → motion magnitude

| Farneback | FlowNetC | FlowNetS |
|------|------|------|
| ![](assets/farneback.gif) | ![](assets/our_flownet_c.gif) | ![](assets/our_flownet_s.gif) |
|
