As a disclaimer I am an amateur coder at best and this is just my attempt at documentation for my autopilot system based on vector comparison for the starbase community.

# Concept

This module uses [ISAN](https://github.com/Collective-SB/ISAN)'s coordinate system to determine ship vectors in relation to a target vector determined by target coordinates.

# Design and Requirements

Below is a numbered image of the basic setup:
1. 3 Navigation Receivers including hardpoints
2. 3 ISAN Mono Yolol Advanced Chip setups with associated progress panels to share respective xyz coordinates
3. Autopilot Yolol Advanced Chip setup
4. Collision Avoidance System Basic or Advanced Chip Setup
5. Control System and Informative Panels

I have also included a [blueprint](https://github.com/fixerid/sb-projects/blob/7baf1afe7d626f4ce13e0107224985d59b695c83/NavCas/NavCas.fbe) with the module viewed below.

![](https://github.com/fixerid/sb-projects/blob/7baf1afe7d626f4ce13e0107224985d59b695c83/NavCas/NAVCAS-module01.PNG)

