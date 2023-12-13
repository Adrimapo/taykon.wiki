# 3D printing 

## Index
* [Software Used](#software-used)
* [Supports](#supports)
* [Other Discoveries](#other-discoveries)
* [Gcode for Parts](#gcode-for-parts)
   - [Parts with Standard Configuration](#parts-with-standard-configuration)
     - [Arm Cap](#arm-cap)
   - [Tree Support](#tree-support)
   - [Standard Support](#standard-support)
     - [Propeller](#propeller)

---
---

## Software Used
The software used to generate .gcode files from the .stl designs in FreeCAD was Cura. The layer height was set to 0.2 mm, although 0.3 mm could have been another good option. We opted for greater robustness, but to save weight, a 10% infill was used.

---
---

## Supports
Support generation varied depending on the part. For example, traditional supports were more effective for propellers, while tree supports were used for arms, as they are often more optimal and allow for more material savings. 


The first trial of supports was inserted manually, this was the worst way to add supports:
<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/1ce70c6c-ec6b-4abc-99a7-53517f5a1a86" alt="helice_soportes_standard" height="450">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/eda30815-316c-4ce1-8561-aff275dab7be" alt="soporte1" height="450">
</p>


Initially, manual support placement was attempted, but it proved to be a tedious task. Automatically generated supports in Cura tend to save more material.

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/8f2c20c2-0b2b-4bc7-b00f-ed752437a457" alt="soporte_standard" height="350"</p>
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/e71f547e-9e8e-4261-bfe4-673021f3b422" alt="soporte3" height="350">



But for some figures, tree supports were much more optimal, for example, for this last one:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/f8d3306b-3dc2-4787-9cd4-fa94950cb8e5" alt="soporte_arbol" height="350">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/91ca1ca1-3f0a-4c0b-964d-838f6c58e49e" alt="soporte2" height="350">

</p>




---
---

## Other Discoveries
An issue encountered at the beginning of printing with tree supports was that, due to the reduced contact area with the bed, the arms would detach. The solution was a classic trick in 3D printing: applying hairspray to the bed. Additionally, the bed was recalibrated in case it was a leveling issue.

Another discovery was the importance of fans. In the initial layers, having the fans at a lower level prevented timely plastic solidification, resulting in a brittle initial layer. The following image shows the piece's start without fans and the final layers with fans at 50%, leading to significantly better results in the initial layers of printing.

---
---

## Gcode for Parts:
These .gcode files were used for the Elegoo Neptune 4 printer.

### Parts with Standard Configuration
For the following parts, I used the most optimal configuration obtained through printer testing, including adding a purge line to clear material remnants from the nozzle and test bed adhesion:

#### Arm Cap
Simply flipped the piece so that the holes faced upward.

<!-- arm_cap -->

### Tree Support

<!-- case_support -->
<!-- arm_support -->

In this case, the piece was also rotated to have a larger wall surface.

<!-- motor_cap_support -->

### Standard Support
#### Propeller
For the propeller, standard support was more optimal to provide support to the thin profile. Additionally, supports touching only the bed were added to avoid support for the top screw hole since the printer demonstrated the capability to print it well without supports.

---
---

## Motor slave
This piece caused more issues as it is the one most exposed to frictional forces. A 10% infill proved to be insufficient. The solution involved researching various infill patterns in 3D printing, and it was discovered that the most effective pattern for strength is the hexagonal pattern. Consequently, this piece was printed with the hexagonal pattern and a 90% infill to enhance its resistance to friction.

