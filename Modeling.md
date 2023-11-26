# Modeling

## Table of Content
* [Introduction](#introduction)
* [Shell Modeling](#shell-modeling)
* [Arm Modeling](#arm-modeling)
* [Arm-Body Union Modeling](#union-modeling)
* [Links](#links)
---

## Introduction
This section of the wiki focus mainly in the structure and technical specifications of the robot modeling. All the modeling, except for the screws, had been modeled using the software **FreeCAD**. This section is also closely related with the section of [materials](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Materials), as it explains the technical aspects of the materials and configuration used for the construction of the robot, as is it mainly composed of 3D printer material.

As the amphibious robot is going to be propelled by water propellers in order to reach the proposed goals and the general purpose, the robot modeling is focused mainly in the achievement of the following 4 requirements:

1. **Lightness**: The total weight of the robot needs to be reasonably low, since we need to guarantee the buoyancy of the robot both in repose and movement. Also, we need a considerable fast motion, independently of the terrain type we are in.
2. **Safety**: The robot "brain" and main electronic devices must be protected in a safety way to reduce the impact of water splash, dust and rain.
3. **Robutness**: The mechanical structure of the robot should allow a different angle for the propellers to allow different configurations depending on the terrain (ground, water, mud) and velocity (repose, low, medium, high).
4. **Operability**: Communications The materials and mechanical structural form can not block the communication between the robot and the operator.

## Shell Modeling
The shell is considered the robot brain covering. Is the main and central mechanical part of the robot. It contains all the main electronic devices and components, and its center is the mass center of the full robot.

### First Idea
The initial model of the shell was a quadrangular prism. Taking in consider the dimensions of the electronic devices and also the potential future addition of others sensors, we created a model of **100x180x45cm **. The initial thickness of the walls of this prism were around 10mm, as we wanted to ensure the hardness of the shell in case of some impacts during its movement:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources/concepto-inicial.png" alt="Concepto inicial de carcasa" width="600" height="500">
</p>
<p align="center">
  <em>Initial Shell Model</em>
</p>

In the image we can see that the prism has 4 ramp form pieces in the bottom. This pieces are the connection between the shell and the floating tanks, that is explained in the buoyancy section of this wiki.

The 2 big tubes in the upper left and right side of the shell are the mechanical system to adjust the height of the arms. This system allows us to set a configurable angle and height to the arms and propellers, depending on the terrain and velocity commanded to the robot.

### Height/Angle configurable system
The system is based on a small cylindrical rod inside a semi-circular tube joined with the lateral walls of the shell. The rod is merged with a drilled rectagular piece, that joins with the arm.

The semi-circular tube has a small empty section in the outer-upper part, that allow the insertion of 2 small screws that pressure the inner rod and fix the angle to a specific value.

### Shell indoor distribution
The electronic devices that the shell contains are the following ones:

1. Arduino: the initial idea was to use an Arduino UNO (68.6x53.4mm)
2. Lipo Battery of 1350 mAh (73x35x17mm).
3. PDB-XT60 Power Distribution Board (52x36x3mm).
4. RC Reciever (42x24x2mm).

As the space is limited, we need to distribute the components as all fits in the shell. For the Power Distribution Board and Arduino, we used model cases for them to fit them properly, and then are glued in the shell's floor.

For the LIPO Battery we must be really carefully that it is correctly fitted somewhere inside and it doesn't moves too much and doesn't fall inside, causing mayor problems. In order to avoid all this problems, we created a simple kind of container for it.

This is how it looks like in the initial model the distribution of the electronic devices:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources/primera-version-brazos-grandes.png" alt="Concepto inicial de carcasa" width="800" height="600">
</p>
<p align="center">
  <em>Initial distribution of components</em>
</p>

In this model of FreeCAD we also added the cylinders at the lateral side that simulates the holes for the cables that goes to the arms, and also we added the shell tap, that is a simple rectangle with 4 cylindrical holes for the screws.





