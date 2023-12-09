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
Support generation varied depending on the part. For example, traditional supports were more effective for propellers, while tree supports were used for arms, as they are often more optimal and allow for more material savings. For arms, it looked like this:

<!-- standard_support -->
<!-- tree_support -->

Initially, manual support placement was attempted, but it proved to be a tedious task. Automatically generated supports in Cura tend to save more material, especially tree-shaped ones.

<!-- propeller_standard_support -->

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

