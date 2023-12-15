# Modeling

## Table of Content
* [Introduction](#introduction)
* [Shell Modeling](#shell-modeling)
* [Arm Modeling](#arm-modeling)
* [Links](#links)
---

## Introduction
This section of the wiki focus mainly in the structure and technical specifications of the robot modeling. All the modeling, except for the screws, had been modeled using the software **FreeCAD**. This section is also closely related with the section of [materials](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Materials), as it explains the technical aspects of the materials and configuration used for the construction of the robot, as is it mainly composed of 3D printer material.

As the amphibious robot is going to be propelled by water propellers in order to reach the proposed goals and the general purpose, the robot modeling is **focused mainly in the achievement of the following 4 requirements**:

1. **Lightness**: The total weight of the robot needs to be reasonably low, since we need to guarantee the buoyancy of the robot both in repose and movement. Also, we need a considerable fast motion, independently of the terrain type we are in.
2. **Safety**: The robot "brain" and main electronic devices must be protected in a safety way to reduce the impact of water splash, dust and rain.
3. **Robutness**: The mechanical structure of the robot should allow a different angle for the propellers to allow different configurations depending on the terrain (ground, water, mud) and velocity (repose, low, medium, high).
4. **Operability**: Communications The materials and mechanical structural form can not block the communication between the robot and the operator.

## Shell Modeling
The shell is considered the **robot brain covering**. Is the main and central mechanical part of the robot. It contains all the main electronic devices and components, and its center **is the mass center of the full robot**.

### First Idea
The initial model of the shell was a quadrangular prism. Taking in consider the dimensions of the electronic devices and also the potential future addition of others sensors, we created a model of **100x180x45cm** . The **initial thickness of the walls of this prism were around 10mm**, as we wanted to **ensure the hardness of the shell** in case of some impacts during its movement:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_shell/concepto-inicial.png" alt="Concepto inicial de carcasa" width="600" height="500">
</p>
<p align="center">
  <em>Initial Shell Model</em>
</p>

In the image we can see that the prism has 4 ramp form pieces in the bottom. This pieces are the **connection between the shell and the floating tanks**, that is explained in the buoyancy section of this wiki.

The 2 big tubes in the upper left and right side of the shell are the** mechanical system to adjust the height of the arms**. This system allows us to set a configurable angle and height to the arms and propellers, depending on the terrain and velocity commanded to the robot.

### Height/Angle configurable system
The system is based on a small cylindrical rod inside a semi-circular tube joined with the lateral walls of the shell. The rod is merged with a drilled rectangular piece, that joins with the arm.

The semi-circular tube has a small empty section in the outer-upper part, that **allow the insertion of 2 small screws that pressure the inner rod and fix the angle to a specific value.**

### Shell indoor distribution
The electronic devices that the shell contains are the following ones:

1. **Arduino**: the initial idea was to use an Arduino UNO (68.6x53.4mm)
2. **Lipo Battery** of 1350 mAh (73x35x17mm).
3. **PDB-XT60** Power Distribution Board (52x36x3mm).
4. **RC Reciever** (42x24x2mm).
5. **XT30 to XT60 adapter** (To connect the battery to the PDB, no dimensions need to consider).

As the space is limited, we need to distribute the components as all fits in the shell. For the Power Distribution Board and Arduino, we used model cases for them to fit them properly, and then are glued in the shell's floor.

For the LIPO Battery we must be really carefully that it is correctly fitted somewhere inside and it doesn't moves too much and doesn't fall inside, causing mayor problems. In order to avoid all this problems, we created a simple kind of container for it.

This is how it looks like in the initial model the distribution of the electronic devices:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_shell/distribucion-interior.png" alt="Concepto inicial de carcasa" width="800" height="600">
</p>
<p align="center">
  <em>Initial distribution of components</em>
</p>

In this model of **FreeCAD** we also added the cylinders at the lateral side that simulates the holes for the cables that goes to the arms, and also we added the shell tap, that is a simple rectangle with 4 cylindrical holes for the screws.

This **initial model had a total weight of 150g** (without components), that was a little more than the weight expected for it.

### Readjusts and final model
In order to reduce the weight of the shell, We created a new model for the angle configurable system, **reducing the radius of both the rod and the static tube** so it fits better in the lateral walls:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_shell/segunda-version-brazos-reducidos.png" alt="Reduced arms shell model" width="800" height="600">
</p>
<p align="center">
  <em>Reduced arms model</em>
</p>

We also **reduced the walls thickness to 3mm, and the floor thickness was also reduced from 5mm to 3mm**, after testing that walls of 2-3mm could also have a **good resistance to hypothetical crashes or accidents**.

During the new design modeling, we also changed the idea of using an **Arduino UNO** and decided to change to Arduino Mega due to its **advantages in the software programming** and problem handling with the components. Due to this change, we also changed the Arduino case due to the new dimensions of the Mega model, and also re-distributed a little bit the components. Another minor changes, such as errors of dimensions in screws, etc... were repaired.

Here is the final distribution of the shell:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_shell/nueva-dis-int.png" alt="Reduced arms shell model" width="800" height="600">
</p>
<p align="center">
  <em>Final distribution of components</em>
</p>

The blue body represents the Arduino MEGA, the green one the RC reciever. The red body represents the LIPO Battery, and the yellow one the Power Distribution Board.

After some tests and problems we had with the electronics devices and the adjust space inside the shell, we increase the height of the shell tap from 5mm to 25mm.

After this changes, we **reduced 1/3 of the total weight of the shell** (from 150g to 100g). Here is the final aspect of the shell closed:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_shell/final_preview.png" alt="Reduced arms shell model" width="800" height="600">
</p>
<p align="center">
  <em>Final Shell Model</em>
</p>

### Dimensions and Blueprints
In [this directory](https://github.com/Adrimapo/Mecatronica-proyecto/tree/shell/planos) you can find the blueprints with the dimensions of the final shell model, as well as the Arduino Mega case and the Lipo Battery container. For the PDB case we used a free-model we found in thingiverse (see link in bibliograpy):

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_shell/planos-carcasa.png" alt="Shell blueprint" width="800" height="600">
</p>
<p align="center">
  <em>Shell blueprint</em>
</p>

### Final resume of weights
Here is the **table of weights** of the shell and its components:

| Component              | Weight       
|-----------------------|------------------|
| Shell (without tap)   | 100g             |
| Shell tap             | ~12g             |
| PDB-XT60              | 11g              | 
| PDB-XT60 Case         | 4g               |
| XT30 to XT60 adapter  | 10g              | 
| Arduino Mega          | 36g              | 
| Arduino Mega case     | ~8g              | 
| Lipo Battery          | 75g              | 
| Lipo Case             | ~2g              |
| RC Reciever           | ~10g             |
| M3 20mm Screw (x4)    | ~1.75g (x4) = 7g |
| M3 10mm Scew (x4)     | ~0.75g (x4) = 3g |
| M3 4mm Screw (x2)     | ~0.5g (x2) = 1g  |
|_______________________|__________________|
| **Total**:            | **279g**             |

---
---

## Arm modeling

### Motor Support
For the motor support, the following profile was designed with two screw supports and a cavity for routing cables without excessive pressure. Initially, a support that was too large was created, leading to the interruption of the print. 

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/12532c64-2295-4acc-b209-0a0b97ded27e" alt="brokeCover" height="350">
</p>

Subsequently, another model was made, but it lacked the screw portion, resulting in incomplete anchoring. Once the screw part was added, it yielded a satisfactory result.

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/db3ee43c-ef30-492b-a368-c635ee947316" alt="tapa_motor_cad" height="350">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/bfed377a-f96b-4511-a63b-85bc1077f443" alt="Screenshot from 2023-12-13 12-05-47" height="350">

</p>



### Arm Cap

To facilitate assembly, the arm cap was divided, using the same profile as the rest of the piece. Only one half was created, each with three notches serving as stops for the propeller shaft and intermediate shafts. The center hole is for the motor transmission. Initially, the hole was too tight, causing poor motor transmission due to slight rotation when screwing, resulting in constant friction against the arm. This problem was resolved by increasing the hole size.
<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/7924991f-0567-4a9b-b541-c1139325ad5c" alt="Screenshot from 2023-12-06 16-33-56" height="350">
</p>




### Arm
For the arm, mini-axes were initially designed for each gear, but it was observed that the screw caused the axis to come out. Therefore, only screw holes were left. In the first test, the position axis for the central gear was too low, causing it to come out. The size was increased to address this issue.

The arm was attached to this part. In the first design, only a 1 cm radius circle was provided for cable passage, but in reality, it was found insufficient. A rectangle and an upper semicircular casing were created to pass the cables without excessive force.
<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/237b9753-0888-429d-af2f-31e3c5650809" alt="Screenshot from 2023-12-13 04-57-29" height="350">


</p>

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/8e820293-c279-46d2-9802-42e6ae4bddad" alt="Screenshot from 2023-12-13 12-09-54" height="350">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/73ce4b28-c4f4-4c96-89ce-8a85502f291d" alt="Screenshot from 2023-12-13 12-05-26" height="350">
</p>




### Transmission System

For the gear system, straight gears were used, as initially, there was no need to increase or decrease speed. Gears of the same size were used. Straight gears are ideal for this application as they can transmit high powers and have high mechanical efficiency, although they generate some noise. 


The gear system was created from an original gear with 23 teeth and a module of 1.2mm.
<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/a2134261-388c-44e0-b993-7c3c166bbfc6" alt="Screenshot from 2023-12-06 23-02-02" height="350">
</p>

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/eec83d21-47dc-4d51-93de-b93b27bc7b06" alt="Screenshot from 2023-12-13 11-59-18" height="250">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/fb260518-ff2d-4ebc-a3da-6fff62c0c995" alt="Screenshot from 2023-12-13 11-59-30" height="250">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/29a32922-b10f-47fa-be3a-656e64d6f76e" alt="Screenshot from 2023-12-13 11-59-39" height="250">
</p>




Designing, the first issue we encountered was that the transmission system tended to jam. This was initially caused by the pressure exerted by the intermediate shafts, leading to the decision to allow some clearance with the screw instead of having a tight fit to enable the gear to move freely.

The next issue was a bit more challenging to address. Once we had resolved the problem with the motor's set screw, we realized that it occasionally continued to jam. Since we didn't have the printer at that moment, the initial test was to check if the issue was caused by the central gear coming loose. To investigate, we fused (using glue and melted plastic) two gears from previous tests to see if this was the problem, but it turned out not to be the case.

In the end, we discovered that the occasional power transmission failure was due to the slight accumulation of errors in printing and gear adjustment. Further research into these transmission systems revealed that if two gears have slightly different modules, they can still mesh. This allowed us to adjust the module to ensure that the central gear couldn't disengage from a propeller, even if only by a small margin.

However, these were not the only issues; we also observed how challenging it is when it comes to adjusting screws, finding the right ones, and adjusting them in such a way that everything stays straight and follows the model. The last problem we encountered was a precision failure in printing. The measurements of the arm housing were aligned with the axes, but upon closing it, this caused pressure on the gears and prevented them from turning, forcing the motor. To address this, since we didn't have a 3D printer available, we had to cut the axes.

<!--Fotos de los engranajes quemados-->
<!--Foto de la pequeña descompensaición de los engranajes -->

---

### Motor slave
<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/ed5ffbcd-c2b2-49b5-b8de-e2e4ea83935f" alt="Screenshot from 2023-12-09 13-07-19" height="250">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/38087b46-2e34-4208-b4ee-878015719319" alt="Screenshot from 2023-12-13 12-00-05" height="250">


</p>

To transmit the motion of the motor, it was decided to use a link. The initial approach was with a screw, but during the test, the motor broke the link due to friction. Therefore, we decided to alter the design, securing the motor with 4 screws. Additionally, changes were made to the 3D printing parameters.

This was the result of the first test, but thanks to the four screws, the motor was better secured, preventing this from happening:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/a3be18ec-60c5-4c75-8462-70473726a75c" alt="fallo2" height="350">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/c6a1d4df-2b16-4448-91a5-886edf5800e8" alt="fallo3" height="350">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/b5bae4cc-b861-4800-9262-f41071c7cae5" alt="fallo4" height="350">
</p>



The selection of screws was quite critical at this point; flat-tipped screws were required to prevent slippage and wear on the motor shaft.

---

### Propeller
Following the documentation of the original amphistar and after several tests, the following propeller profile was used:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/edf21e78-3419-46c6-a415-63b6d67615f5" alt="perfil_helice" height="250">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/0e0eb0db-a53b-4010-83ba-a8e225c00c67" alt="Screenshot from 2023-12-13 05-11-16" height="250">

</p>

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/852da884-d69c-4358-b176-696a011de775" alt="Screenshot from 2023-12-13 11-59-51" height="350">
</p>


Later, the propeller was rotated at a 45° angle, and an array was used to triple the profile. Then, the three were connected to a cylinder with a radius of 6mm and a height of 51mm.

The first test broke; it had a 30° angle, and although for other reasons, a 45° inclination was decided upon.
<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/6fd2bc4c-4232-44ff-ac28-26b380135992" alt="heliceRota" height="350">
</p>

Later on, this model also ended up breaking because the infill in the printing was not sufficient. However, once a more solid infill was used, the desired result was achieved.


---

### Complete robot:
<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/a7252040-328f-440e-a4cb-2803c7f2e595" alt="Screenshot from 2023-12-13 11-45-39" height="350">
</p>

---
---


## Links
[PDB FreeCAD model](https://www.thingiverse.com/thing:3068687)

