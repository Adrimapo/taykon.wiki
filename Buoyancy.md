# Buoyancy

## Table of Content
* [Introduction](#introduction)
* [Physics](#physics)
* [Floating Tanks](#floating-tanks)
* [Floating Tanks fastening modeling](#floating-tanks-fastening-modeling)
* [Shell waterproof and cable isolation](#shell-waterproof-and-cable-isolation)
* [Links](#links)
---

## Introduction
The designed amphibious robot was initially intended to be able to swim and move by water using his horizontal propellers, hovering trough the water surface in a considerable high-speed thanks to his brush-less motors. But there is a couple of difficulties in modeling arises, mainly due to the unknown behavior of the water flow along the propellers of the robot, as they are partially submerged, depending on his angle arm-configuration and speed.

## Physics
The physics involved in the motion of the robot are the responsible of the buoyancy of the robot, both in rest and in movement.

### Buoyancy in rest
The robot should be able to float in the water even in rest (propellers do not spin). In this case, we have the gravity force pushing down the robot to the center of the Earth. This force is given by F(gravity) = m*g, where m is the total mass of the robot and the gravity acceleration, ~9.81m/s².

The buoyancy force is a force with contrary direction to the gravity force. It is given by the formula F(buoyancy)= rho*V*g, where rho is the water density (997kg/m³). Therefore, we need a balance between that 2 forces to maintain the robot in float: F(gravity) = F(buoyancy).

If we consider that our robot can have a range about 400-500 grams (depending on the additional sensors inside the shell, errors in calculations, etc...), and we substitute in the formula, we have: rho*V = m. Knowing the robot mass (m) and water density(rho), we get that we need a Volume equal to the robot mass (between 0.4 and 0.5 liters).

In other words, we need to add the same amount of mass of air (or any other material which density is < water density) to maintain the robot in float. However, we must consider also that there's air inside the robot shell and also contributes to the buoyancy of the robot.

### Buoyancy in movement
The buoyancy of the robot in movement its achieved by the lift force, F(lift), created with the propellers. The lift force is proportional to the density of the fluid and to the square of the rotational speed. The propellers rotating at high speed produce lift forces that elevate the robot relative to the water level, reducing the buoyancy force’s magnitude. The value of this lift force depends on the radius of the propeller, the spin velocity, and the angle of the propeller with the water surface (effective covering area).

## Floating Tanks

## Floating Tanks fastening modeling

## Shell waterproof and cable isolation
As many other materials, PLA absorbs humidity and water with time, loosing its impermeability. However, there is a variety of ways to deal with this issue:

* Epoxy or Clear Resin: Applying a layer of epoxy or clear resin to the shell can seal it and make it waterproof. This method provides a durable and transparent coating.

* Sealing Paints: Some sealing paints, such as acrylic sealing paints, can provide a protective layer that helps make the robot waterproof. 

* Lacquers or Varnishes: Waterproof lacquers or varnishes can be applied to the robot to create a protective barrier. Make sure to use products that are safe for plastics and adhere well to PLA.

* Waterproof Sprays: There are waterproof sprays designed to protect porous materials like PLA.

Even if applying any of this tips to ensure a waterproof material for the robot, we have to keep in mind that the shell has two holes for the cables that goes from the shell to the robot arms, so the robot is not 100% waterproof (splash during the movement of the robot in water can damage the electronic inside the shell). A solution for this problem is to apply water-proving liquid rubber around the shell holes to ensure there is totally covered.

## Links