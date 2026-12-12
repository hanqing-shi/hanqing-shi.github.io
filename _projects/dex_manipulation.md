---
layout: page
title: Dexterous Manipulation from Human Demonstrations
description: Turning a human demonstration into a dexterous skill.
year: 2026
importance: 1
category: robotics
---

Keywords: Dexterous Manipulation, Motion Retargeting, Reinforcement Learning, Goal-Conditioned Policy

<div class="media-row">
    <div class="media-col">
        {% include video.liquid path="assets/video/dex_grasp_pour.mp4" autoplay=true %}
    </div>
</div>
<div class="caption">
    Stage I: five-finger grasp and pour.
</div>

## Pipeline

1. **Retarget.** A human hand–object demonstration of grasping and pouring from a cup is retargeted to the robot hand with OmniRetarget [1], which keeps hand–object contacts and avoids penetration.
2. **Stage I: track the demo.** An RL policy learns to reproduce the retargeted motion in simulation. Over several iterations, the grasp went from the thumb passing through the cup, to a two-finger pinch that dropped it, to a stable five-finger grasp and pour.
3. **Stage II: adapt to new goals.** Following AdaDex [2], the policy is conditioned on object-pose goals, so the same skill can follow goals the demo never showed.
4. **Add the arm.** The hand is mounted on a YAM arm in MuJoCo with the real motor limits, and the arm-plus-hand policy is trained to track moving goals.

<div class="media-row">
    <div class="media-col">
        {% include video.liquid path="assets/video/dex_yam_moving_goal.mp4" autoplay=true %}
    </div>
</div>
<div class="caption">
    Stage II on the YAM arm: following a moving goal.
</div>

<div class="media-row">
    <div class="media-col">
        {% include video.liquid path="assets/video/dex_yam_goal_shapes.mp4" autoplay=true %}
    </div>
</div>
<div class="caption">
    Stage II on the YAM arm: figure-8, helix, wave and pour goals.
</div>

## References

1. L. Yang, X. Huang, Z. Wu, et al. [OmniRetarget: Interaction-Preserving Data Generation for Humanoid Whole-Body Loco-Manipulation and Scene Interaction](https://arxiv.org/abs/2509.26633). arXiv:2509.26633, 2025.
2. Y. Kuang, J. Wang, Y. Sun, Y. Ye, S. Park, U. Iqbal, K. Fragkiadaki, S. Tulsiani. [Learning Adaptable Dexterous Skills via Hybrid Dexterous Mimicking](https://yuxuank.com/AdaDex/) (AdaDex). 2026.
3. Y. Feng, N. Leung, J. Wang, L. Yang, H. Qi, P. Culbertson. [A Minimalist Retargeting-Guided Reinforcement Learning Recipe for Dexterous Manipulation](https://arxiv.org/abs/2607.11874) (REGRIND). arXiv:2607.11874, 2026.
