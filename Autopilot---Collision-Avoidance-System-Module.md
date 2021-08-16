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

Control System includes:
* text panel "_" for ISAN
* text panel "dd" for autopilot debugging (optional)
* progress bar "aa" for target coordinates
* hybrid button "nav" for autopilot
* hybrid button "cas" for collision avoidance system


I have also included a [blueprint](https://github.com/fixerid/sb-projects/blob/7baf1afe7d626f4ce13e0107224985d59b695c83/NavCas/NavCas.fbe) with the module viewed below.

![](https://github.com/fixerid/sb-projects/blob/d16acabccf31205f84220f953bb24848a9c47460/NavCas/images/NAVCAS-module01.PNG)

# Setup

The easiest way would be to import this [blueprint](https://github.com/fixerid/sb-projects/blob/7baf1afe7d626f4ce13e0107224985d59b695c83/NavCas/NavCas.fbe) then either create a module to add to your own designs or buy spaceship and then pilot your current ship to the ship designer workspace and modify manually.

## Navigation Receivers and ISAN modification

The three navigation receivers must be in a single plane from the front to back and then below. The two top receivers must be on the same level respective to the ship. And then 2 back receivers must be vertical respective to the ship. Think an "L" facing downwards. 

![](https://github.com/fixerid/sb-projects/blob/d16acabccf31205f84220f953bb24848a9c47460/NavCas/images/NAVCAS-module02e.PNG)

Set the front receiver, ISAN code, and progress panel as below:

![](https://github.com/fixerid/sb-projects/blob/280d8f49848a7327f988dd99cf7a4b6c18d9f6f6/NavCas/images/NAVCAS-module03.PNG)
![](https://github.com/fixerid/sb-projects/blob/280d8f49848a7327f988dd99cf7a4b6c18d9f6f6/NavCas/images/NAVCAS-module04.PNG)





