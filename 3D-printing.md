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
   - [Motor Slave](#motor-slave)
* [Printing summary](#printing-summary)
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
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/1ce70c6c-ec6b-4abc-99a7-53517f5a1a86" alt="helice_soportes_standard" height="350">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/eda30815-316c-4ce1-8561-aff275dab7be" alt="soporte1" height="350">
</p>


Initially, manual support placement was attempted, but it proved to be a tedious task. Automatically generated supports in Cura tend to save more material.

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/8f2c20c2-0b2b-4bc7-b00f-ed752437a457" alt="soporte_standard" height="250"</p>
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/e71f547e-9e8e-4261-bfe4-673021f3b422" alt="soporte3" height="250">



But for some figures, tree supports were much more optimal, for example, for this last one:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/f8d3306b-3dc2-4787-9cd4-fa94950cb8e5" alt="soporte_arbol" height="250">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/91ca1ca1-3f0a-4c0b-964d-838f6c58e49e" alt="soporte2" height="250">

</p>




---
---

## Other Discoveries
An issue encountered at the beginning of printing with tree supports was that, due to the reduced contact area with the bed, the arms would detach. The solution was a classic trick in 3D printing: applying hairspray to the bed. Additionally, the bed was recalibrated in case it was a leveling issue.

Another discovery was the importance of fans. In the initial layers, having the fans at a lower level prevented timely plastic solidification, resulting in a brittle initial layer. The following image shows the piece's start without fans and the final layers with fans at 50%, leading to significantly better results in the initial layers of printing.

This is the difference between before and after this advises: 

<p align="center">
 <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/cd28db87-f527-4ff9-8d0f-0e29a0a207d8" alt="diferencias" height="350">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/f01ee540-0d8a-4a54-8938-df223492127b" alt="printingFailure" height="350">
</p>



---
---

## Gcode for Parts:
These .gcode files were used for the Elegoo Neptune 4 printer.

### Parts with Standard Configuration
For the following parts, I used the most optimal configuration obtained through printer testing, including adding a purge line to clear material remnants from the nozzle and test bed adhesion:

#### Arm Cap
Simply flipped the piece so that the holes faced upward.

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/1880b615-fbc6-4273-9d66-60390ee2f2a3" alt="tapa_brazo" width="70%">
</p>



### Tree Support

In this case, the piece was also rotated to have a larger wall surface.
<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/09f370c7-e722-489a-88d0-92a7a0a31d99" alt="soporte_tapa_motor" width="40%"></p>



### Standard Support
#### Propeller
For the propeller, standard support was more optimal to provide support to the thin profile. Additionally, supports touching only the bed were added to avoid support for the top screw hole since the printer demonstrated the capability to print it well without supports.
<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/50f07c50-4e4e-431d-9629-ccc29c1d9133" alt="soporte_helice" width="40%">></p>


---
---

## Motor slave
This piece caused more issues as it is the one most exposed to frictional forces. A 10% infill proved to be insufficient. The solution involved researching various infill patterns in 3D printing, and it was discovered that the most effective pattern for strength is the hexagonal pattern. Consequently, this piece was printed with the hexagonal pattern and a 90% infill to enhance its resistance to friction.

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991324/80767baa-3db1-459b-9149-da28e06e31d0" alt="motor_slave" width="40%"></p>
</div>

---
---


## Printing Summary:
Assuming that the printer has a power rating of 200 watts with a cost of 0.07119 €/kWh. The required material is also listed in the table, and consider that one kilogram of PLA costs 17 euros. Using the provided table, complete the pricing column.

| Piece                   | Number of Pieces | Weight | Printing Time | Estimated Price |
|-------------------------|-------------------|--------|----------------|------------------|
| Main Shell              | 1                 | 105g   | 5h 42 min       | 2.5978 €         |
| Lid                     | 1                 | 46g    | 1h 50 min       | 1.0441 €         |
| Arm                     | 2                 | 65g    | 2h 38min        | 2.6722 €         |
| Arm Lid                 | 2                 | 26g    | 42 min          | 0.5423 €         |
| Motor Shell             | 2                 | 17g    | 44min           | 0.3938 €         |
| Propeller               | 4                 | 13g    | 36 min          | 0.3074 €         |
| Propeller Gears         | 4                 | 3g     | 7min            | 0.0683 €         |
| Motor Fasteners         | 2                 | 3g     | 7min            | 0.0683 €         |
| Motor Gears             | 2                 | 5g     | 16min           | 0.1235 €         |
| Intermediate Gears      | 4                 | 4g     | 12 min          | 0.0966 €         |
| Axles                   | 4                 | 2g     | 8 min           | 0.0526 €         |
| **Totals**              | **26**            | **391g** | **15h 24min**   | **7.9659 €**     |


