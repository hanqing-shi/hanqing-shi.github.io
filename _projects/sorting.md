---
layout: page
title: 6-DOF Robotic Arm Sorting
description: Pick and place task based on image processing and inverse kinematics.
img: assets/img/sorting1.png
importance: 7
year: Undergrad
category: robotics
related_publications: false
---

<div class="media-row">
    <div class="media-col">
        {% include video.liquid path="assets/video/6dof_sorting.mp4" controls=true autoplay=true %}
    </div>
</div>
<div class="caption">
    the darts sorting experiment video.
</div>


## 1. Task Description
- **Objective**: Implement a **pick-and-place** task based on image input.  
- **Scenario**: A 6-DOF robotic arm sorts objects placed in its workspace.  

<div class="media-row">
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting4.png" title="example image" %}
    </div>
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting1.png" title="example image" %}
    </div>
</div>
<div class="caption">
    A illustration of the project setup.
</div>

## 2. Key Highlight
- **Coordinate Transformation & Collision-Free Planning**  
- **Workspace analysis**
<div class="media-row">
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting2.jpg" title="example image" %}
    </div>
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting3.png" title="example image" %}
    </div>
</div>
<div class="caption">
    Modeling in Matlab.
</div>

- **Coordinates transformation**:  
  - Typical: **camera calibration**. Mapping from **2D image → 3D coordinates** usually needs **two images** (stereo vision).  
  - We use **perspective transformations to approximate a 2D-to-2D mapping**, simplifying computation.

<div class="media-row">
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting5.jpg" title="example image" %}
    </div>
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting6.jpg" title="example image" %}
    </div>
</div>
<div class="caption">
    Affine transformation.
</div>

## 3. Motion Planning
- **Steps**:  
  1. Define a **pre-grasp location** (safe approach pose before picking).  
  2. Add **constraints for end-effector pose** to avoid invalid orientations.  
  3. Apply **collision-free planning** to ensure safe arm trajectories.  

<div class="media-row">
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting7.png" title="example image" %}
    </div>
    <div class="media-col">
        {% include figure.liquid path="assets/img/sorting8.png" title="example image" %}
    </div>
</div>
<div class="caption">
    illustration of the joint constraint.
</div>


## 4. Issues
- **Geometry-based Inverse Kinematics (IK)**: Sometimes fails to provide a closed-form solution.  
- **Coordinate transformations**: are not exact → requires tolerance handling.  


## Summary:  
This project demonstrates how to complete the manipulation task based on **single image** input, and how to integrate **motion planning with constraints** for a 6-DOF robotic arm, bridging computer vision and robotics control techniques.

