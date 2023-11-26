# Modeling

## Table of Content
* [Introduction](#introduction)
* [Initial Mechanical Idea](#initial-idea)
* [Shell Modeling](#shell-modeling)
* [Arm Modeling](#arm-modeling)
* [Arm-Body Union Modeling](#union-modeling)
* [Links](#links)
---
---

## Introduction
This section of the wiki focus mainly in the structure and technical specifications of the robot modeling. This section is also closely related with the section of [materials](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Materials), as it explains the technical aspects of the materials and configuration used for the construction of the robot, as is it mainly composed of 3D printer material.

## Initial Mechanical Idea
As the amphibious robot is going to be propelled by water propellers in order to reach the proposed goals and the general purpose, the robot modeling is focused mainly in the achievement of the following requirements:





| Material              | PLA              | ABS              | PETG             | TPU              | Nylon            |
|-----------------------|------------------|------------------|------------------|------------------|------------------|
| Strength              | High             | High             | High             | High             | High             |
| Elasticity            | Low              | Medium           | High             | Very high        | High             |
| Stability             | High             | High             | High             | Very high        | High             |
| Print Difficulty      | Low              | Medium           | Medium           | Low              | Medium           |
| Print Temp.           | 200°C – 230°C    | 230°C – 270°C    | 240°C – 280°C    | 205°C – 230°C    | 240°C – 290°C    |
| Bed Temp.             | 60°C – 80°C      | 80°C – 120°C     | 60°C – 80°C      | 30°C – 60°C      | +65°C            |
| Print Speed           | 50-200 mm/s      | 50-200 mm/s      | 50-200 mm/s      | 20-80 mm/s       | 20-25 mm/s       |
| Shrinkage/Deformation | Medium           | Medium           | Low              | Very low         | Very low         |
| Soluble               | Esters, ketones, acetone | Esters, ketones, acetone | None | None | None |
| Notes                 | Parts not subject to strong impacts | High resistance to pressure and temperature | Smooth surface, pressure-resistant | Ideal for soft accessories, shock absorbents | Ideal for parts resistant to friction, such as gears, non-abrasive |

---
### FPGA Casing
After studying the general aspects, we researched the conditions in which our robot will operate and which plastics best suit them. We considered water and moisture resistance to protect the electronic components:

* **Nylon:** Known for its durability and water resistance, but it's crucial to choose the appropriate type of nylon due to the different varieties available, each with diverse properties. Selecting the right type ensures the best performance in specific conditions.

* **PETG:** Resistant to water and has good moisture resistance, making it suitable for environments with high humidity or potential water exposure.

---

### Propellers
In this case, we prioritized materials with greater mechanical resistance:

* **ABS:** More impact-resistant than PLA and tends to maintain its integrity in constant contact with hard surfaces, such as ground or rough terrains.
* **PETG:** While resilient and durable, ABS often exhibits slightly superior resistance to direct impacts, making it a suitable choice for propellers subjected to potential collisions or mechanical stress.

---
---

## Initial Testing
The initial tests will be conducted using PLA, as it's the material currently available and the simplest to print. Since the electronic components will not directly contact water, PLA serves as an adequate choice for the preliminary testing phase.

---
---

## Ideal Construction
For optimal robot construction, the parts chasing the electronics and the gears, nylon would be ideal due to their water resistance and mechanical strength. Additionally, ABS propellers are preferable for their mechanical resilience. However, due to the complexity of printing nylon and its cost, the most cost-effective solution with good quality would be PETG. This material can be used for both parts, offering substantial material savings.



---
---

## Links
- [Neptune 4 parameters](https://the3dprinterbee.com/elegoo-neptune-4-pro-cura-settings/)
- [Nylon parameters](https://all3dp.com/2/nylon-3d-printing-how-to-get-nylon-3d-printed/)



