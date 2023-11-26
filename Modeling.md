# Modeling

## Table of Content
* [Introduction](#introduction)
* [Shell Modeling](#shell-modeling)
* [Arm Modeling](#arm-modeling)
* [Arm-Body Union Modeling](#union-modeling)
* [Links](#links)
---

## Introduction
This section of the wiki focus mainly in the structure and technical specifications of the robot modeling. This section is also closely related with the section of [materials](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Materials), as it explains the technical aspects of the materials and configuration used for the construction of the robot, as is it mainly composed of 3D printer material.

As the amphibious robot is going to be propelled by water propellers in order to reach the proposed goals and the general purpose, the robot modeling is focused mainly in the achievement of the following 4 requirements:

1. **Lightness**: The total weight of the robot needs to be reasonably low, since we need to guarantee the buoyancy of the robot both in repose and movement. Also, we need a considerable fast motion, independently of the terrain type we are in.
2. **Safety**: The robot "brain" and main electronic devices must be protected in a safety way to reduce the impact of water splash, dust and rain.
3. **Robutness**: The mechanical structure of the robot should allow a different angle for the propellers to allow different configurations depending on the terrain (ground, water, mud) and velocity (repose, low, medium, high).
4. **Operability**: Communications The materials and mechanical structural form can not block the communication between the robot and the operator.

## Shell Modeling
The shell is considered the robot brain covering. Is the main and central mechanical part of the robot. It contains all the main electronic devices and components, and its center is the mass center of the full robot.

### First Idea
The initial model of the shell was a quadrangular prism. Taking in consider the dimensions of the electronic devices and also the potential future addition of others sensors, we created a model of **100x180x45cm **. The initial thickness of the walls of this prism were around 10mm, as we wanted to ensure the hardness of the shell in case of some impacts during its movement:











