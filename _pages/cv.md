---
layout: "archive"
title: "CV"
permalink: "/cv/"
author_profile: true
generated: lab-assistant-cv
---
{% include base_path %}

[Download CV (PDF)]({{ base_path }}/files/cv.pdf)


Education
======
* **Daegu Gyeongbuk Institute of Science and Technology (DGIST)** — B.S., Mechanical Engineering & Electrical Engineering (GPA 3.74/4.30), 2021.02 – 2028.02 (expected)

Research Experience
======
* **Undergraduate Researcher**, ROBIN Lab, Department of Robotics and Mechatronics Engineering, DGIST (2026.04 – present)
  * Advisor: Yongseok Lee
  * Defined the problem of part-wise physical property identification for articulated objects and proposed a human-in-the-loop measurement loop for PIVOT.
  * Formulated the measurement model, identifiability analysis, and information-gain-based joint configuration selection, and implemented the estimator.
  * Ran the simulation chain experiments, analyzed the density results, and generated sim-ready assets through URDF export.
  * Wrote the problem statement for BARS-RL and the part-wise density identification section of a KSME conference paper.
* **Undergraduate Researcher**, Bio-integrated Robotics Lab (BiRL), Department of Robotics and Mechatronics Engineering, DGIST (2026.02 – 2026.04)
  * Advisor: Sukho Song
  * Reviewed the state of the art in next-generation humanoid hand mechanisms and end-effector types.
  * Proposed a magnetism-based simulation pipeline to predict the kinematic behavior of soft robotic grippers.
* **Undergraduate Researcher**, Undergraduate Group Research Program (UGRP), DGIST (2026.01 – 2026.12)
  * Advisor: Sukho Song, Sang-Chul Lee
  * Contributed to the Isaac Sim virtual environment, the fine-tuning dataset, and the OpenVLA LoRA fine-tuning code for the MyCobot 280 M5.
  * Installed and operated the MyCobot 280 M5 hardware for the project.
  * Designed a Fin Ray gripper and a flange adapter plate in CAD for the MyCobot 280 M5.
  * Contributed to a team project on compressing a vision-language-action (VLA) model to 1.58 bits for real-time use on a Jetson Orin, and to the related quantized VLA papers.
* **Undergraduate Researcher**, Camera Culture Group (CCG), Division of Intelligent Robotics, DGIST (2025.10 – 2026.06)
  * Advisor: Hyunki Lee
  * Built a randomized virtual environment in Unity and generated a 15,000-image synthetic dataset for YOLO training, used in a paper under review.
  * Annotated real-world video data to build ground-truth datasets for vision-based control.
  * Designed symmetric 3D object models in CAD to validate vision-based object detection.
  * Implemented camera-robot calibration and ROS2 control pipelines.

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

<small>* Equal contribution</small>

Honors & Awards
======
* DGIST Dean's List, DGIST (2021 Spring, 2025 Fall)

Activities
======
* **Teaching Assistant, AI School Basic Course**, DGIST AI School (2026.08 – 2026.12)
  * Prepared and demonstrated SO-101 teleoperation, dataset collection, and LeRobot ACT policy training for the course.
  * Prepared and demonstrated SLAM with an Intel RealSense D455 for the course.
* **Exchange Student**, University of California, Los Angeles (UCLA), DGIST FGLP (2022.06 – 2022.08)
  * Participated in the DGIST FGLP summer exchange program at UCLA.

Skills
======
* **Programming**: Python, C++, C#, MATLAB
* **Robotics**: ROS 2, URDF, camera-robot calibration, force/torque sensing, physical property identification
* **Control**: Position, velocity, PID, force/torque, hybrid position/force, and operational space control (OSC)
* **Robot Platforms**: RB5-850E, Franka Panda, Franka FR3, MyCobot 280, SO-101
* **Machine Learning**: PyTorch, reinforcement learning (PPO), VLA fine-tuning (OpenVLA, LoRA), imitation learning (LeRobot ACT), YOLO
* **Simulation**: Isaac Sim, Isaac Lab, Unity
* **Hardware & Design**: SolidWorks, Intel RealSense D455
* **Tools**: Adobe Illustrator, Adobe Premiere Pro
