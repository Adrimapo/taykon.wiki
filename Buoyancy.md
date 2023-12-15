# Buoyancy

## Table of Content
* [Introduction](#introduction)
* [Physics](#physics)
* [Floating Tanks](#floating-tanks)
* [Shell waterproof and cable isolation](#shell-waterproof-and-cable-isolation)
* [Links](#links)
---

## Introduction
The designed amphibious robot was initially intended to be able to swim and move by water using his horizontal propellers, hovering trough the water surface in a considerable high-speed thanks to his brush-less motors. But there is a couple of **difficulties in modeling arises**, mainly due to the **unknown behavior of the water flow along the propellers of the robot, as they are partially submerged, depending on his angle arm-configuration and speed**.

## Physics
The physics involved in the motion of the robot are the responsible of the buoyancy of the robot, **both in rest and in movement**.

## Velocity
The brushless motors have an specific KV and voltage of power that transmits energy to the propellers in order to put them in movement. We can convert the RPM to meters per second to interpret in a better way the linear velocity of the robot depending on the RPM of the propellers, using the formula conversion:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/physics/resources_buoyancy/vel_formula.png" alt="1" width="600" height="100">
</p>
<p align="center">
  <em>Velocity conversion</em>
</p>

Notice that the commanded velocities to the propellers in managed by the motor, using a comfortable range of velocities from a really slow spinning velocity to a really high RPM value:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/physics/resources_buoyancy/velocity_conversion.png" alt="1" width="600" height="500">
</p>
<p align="center">
  <em>Velocity conversion</em>
</p>

### Buoyancy in movement
The buoyancy of the robot in movement its achieved by the **lift force** , **F(lift)** , created with the propellers. The lift force is proportional to the density of the fluid and to the square of the rotational speed. **The propellers rotating at high speed produce lift forces that elevate the robot relative to the water level, reducing the buoyancy force’s magnitude**. The value of this lift force depends on the radius of the propeller, the spin velocity, and the angle of the propeller with the water surface (effective covering area). 

Typically, this force vary depending on all the robot specifications (propellers characteristics, lift coefficients, etc), that complicates the compute and effect of this force in the environment of the robot. Lift force can be calculated from the
pressure difference according to Momentum Theory:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/physics/resources_buoyancy/lift_formula.png" alt="1" width="600" height="200">
</p>
<p align="center">
  <em>Lift force formula</em>
</p>

As the lift force depends on the robot velocity (commanded velocities to the propellers), we can plot this relation in the following figure:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/physics/resources_buoyancy/lift_force.png" alt="1" width="600" height="500">
</p>
<p align="center">
  <em>Lift force related with the robot velocity</em>
</p>

### Buoyancy in rest
The robot should be able to float in the water even in **rest (propellers do not spin)**. In this case, we have the **gravity force** pushing down the robot to the center of the Earth. This force is given by F(gravity) = m·g, where m is the total mass of the robot and the gravity acceleration, ~9.81m/s². In the other hand, the **buoyancy force** is a force with **contrary direction** to the gravity force. It is given by the formula **F(buoyancy)= rho·V·g**, where rho is the water density (997kg/m³). 

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/physics/resources_buoyancy/buoyancy_formula.png" alt="1" width="600" height="100">
</p>
<p align="center">
  <em>Buoyancy force</em>
</p>

Therefore, we need a balance between that 2 forces to maintain the robot in float: F(gravity) = F(buoyancy):

If we consider that our robot can have a range about 400-500 grams (depending on the additional sensors inside the shell, errors in calculations, etc...), and we substitute in the formula, we have: rho*V = m. **Knowing the robot mass (m) and water density(rho), we get that we need a Volume equal to the robot mass (between 0.4 and 0.5 liters).**

In other words, **we need to add the same amount of mass of air (or any other material which density is < water density) to maintain the robot in float**. However, we must consider also that there's air inside the robot shell and also contributes to the buoyancy of the robot.

We can plot the buoyancy force value depending on the submerged volume of the robot:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/physics/resources_buoyancy/buoyancy.png" alt="1" width="600" height="500">
</p>
<p align="center">
  <em>Buoyancy force depending on the robot volume submerged</em>
</p>

The error seen in the graph reefers to the volume range value of arms/propellers that could be partially submerged in addition. The error was considered of +/- 5%.

### Buoyancy force variation depending on environment
Until now, we consider that water density is constant and of value 997kg/m³. However, the water density can change a little bit depending on the environment conditions and water properties, such as if we are over salt or fresh water, and also depending on the water temperature.

As future functions of the robot could implicate moving above sea surface or rivers, and different temperature values, we can compute the small error margin depending on this characteristics and find a mid value or equilibrium point:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/physics/resources_buoyancy/equilibrium_point.png" alt="1" width="600" height="500">
</p>
<p align="center">
  <em>Equilibrium point of the Buoyancy Force depending on water properties </em>
</p>

We can see from the plot that the biggest existing difference possible is of 8,415-8,13=0,285 Newtons. This means that the error related with the water properties on the buoyancy value is insignificant, and the robot teorically would not have problems to move over different water surfaces in a range of temperature of [0,30]º Celsius.

## Floating Tanks
The floating tanks compartment or chamber is the robot's part that maintains the body in float thanks to the air contained inside. The floating tanks **should be allocated under the shell, as it is the mass center and the main part of the robot with electronics that should be on top of the water surface** even if propellers are not spinning or there's a problem with them, and we can't move. As the robot configuration allow us to adjust a certain angle with the arms, we could assure the buoyancy of both left and right arms of the robot at certain angle range if the central part of the robot is in float.

In the previous section, we considered that we need between 0.4 and 0.5 liters of some material with a density << water density to maintain the robot in float. The most practical material to use is the air, which density is 1/800 of the air density, so we do not need to purchase any specific material.

**Another important characteristic that should have the floating tank is the form.** As we are can command high velocities to the robot motors, we need to keep a **aerodynamic shape** and also a **good stability with the water surface**. In other words, the floating tanks should not be a sphere form recipient or have a irregular shapes.

### Floating Tanks Modeling
The floating tanks are a set of **3 cylindrical recipients full of air of 22cm of large and 1.5cm of radius**. Each of the tanks has a capacity of **155.5cm³ of air**, (**466.5cm³ in total**). This tanks are** attached to the robot by a set of 3 semi-circle rings** that are screwed in the 4 side ramped pieces of the shell:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_buoyancy/sujeccion-tanques.png" alt="Tanks fastening model" width="600" height="500">
</p>
<p align="center">
  <em>Tanks fastening model</em>
</p>

The 4 screws are of type M3 and 10mm of large. With this fastening model for the floating tanks, we can easily remove or add it depending if we want our robot to move just in water or just in ground. Here is how the shell looks like with the fastening model and floating tanks:

<p align="center">
  <img src="https://github.com/Adrimapo/Mecatronica-proyecto/blob/shell/resources_buoyancy/carcasa-con-tanques.png" alt="Shell with floating tanks" width="600" height="500">
</p>
<p align="center">
  <em>Shell with floating tanks</em>
</p>

Notice that the floating tanks can be chosen as any **generic recipient (cylindrical cosmetic recipients of plastic, some plastic bottles, etc...)** or designed with specific waterproof material and then filled with air and isolated to ensure the buoyancy of the system.

## Shell waterproof and cable isolation
As many other materials, **PLA absorbs humidity and water with time, loosing its impermeability**. However, there is a variety of ways to deal with this issue:

* **Epoxy or Clear Resin**: Applying a layer of epoxy or clear resin to the shell can seal it and make it waterproof. This method provides a durable and transparent coating.

* **Sealing Paints**: Some sealing paints, such as acrylic sealing paints, can provide a protective layer that helps make the robot waterproof. 

* **Lacquers or Varnishes**: Waterproof lacquers or varnishes can be applied to the robot to create a protective barrier. Make sure to use products that are safe for plastics and adhere well to PLA.

* **Waterproof Sprays**: There are waterproof sprays designed to protect porous materials like PLA.

Even if applying any of this tips to ensure a waterproof material for the robot, we have to keep in mind that **the shell has two holes for the cables** that goes from the shell to the robot arms, so the robot is not 100% waterproof (splash during the movement of the robot in water can damage the electronic inside the shell). A solution for this problem is to **apply water-proving liquid rubber around the shell holes to ensure is it totally covered**.

## Links
[Ships buoyancy](https://letstalkscience.ca/educational-resources/stem-explained/why-do-ships-float)

[Momentum Theory on water propellers](https://www.sciencedirect.com/topics/engineering/momentum-theory)

[Waterproof 3D print](https://ultimaker.com/learn/how-to-3d-print-waterproof-parts/)

[Liquid rubber waterproofing](https://diywaterproofing.com.au/pages/about-liquid-rubber-waterproofing)