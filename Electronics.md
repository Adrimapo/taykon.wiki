# Electronics

In this section we will see how all the electronics of our robot have been implemented, which provides it with movement capacity, remote control and an Arduino Uno board which will be programmed later to provide it with intelligence in the [software section](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Software).

## Index
* [Components List](#components-list)
* [Components work](#components-work)
    * [Energy supply](energy-supply)
    * [RC control system](#rc-control-system)
    * [Motors control](motors-control)
    * [Full model](#fuell-model)
---
---

## Components List
List of components used to assemble the electronics of our robot:

| Component             | Quantity         | Features         |URL               | Extra Details|
|-----------------------|------------------|------------------|------------------|------------------|  
| Lipo Battery          | x1               | Setup: 2S1P Capacity: 1350mAh Voltage: 7.4V Constant Discharge: 20C Dimensions: 733517mm / 3.031.380.67 inches Weight: 75g Connector Type: XT30                 | [Aliexpress](https://es.aliexpress.com/item/1005005937228271.html?spm=a2g0o.order_list.order_list_main.17.277d194dxcSLpg&gatewayAdapt=glo2esp#nav-specification)   | Recommended to buy a minimum of 2 to be able to exchange them and increase the operating time.                 |
| Brushless motor       | x2               | KV: 2700 - Maximum Efficiency: 80% - Maximum Efficiency Current: 4-10A (>75%) - Current Capacity: 12A/60s - No Load Current @ 10V: A - Number of Cells: 2-3 li-poly - Motor Dimensions: Φ 27.5x30mm - Shaft Diameter: Φ mm - Weight: 47g                 | [Aliexpress](https://es.aliexpress.com/item/1005005293764350.html?spm=a2g0o.order_detail.order_detail_item.8.651939d3SfKq7r&gatewayAdapt=glo2esp)   | It is important that they are small and weigh as little as possible.                 |              
| ESC(Electronic Speed Control)| x2        | BEC Power: Yes Voltage Cutoff: 4V BEC: Yes BEC Power: 1.5A/5V Reset: Lower Throttle Current: 30A Battery Range: 2-3 cells Size: 57mm x 25mm x 8mm Net Weight: 27g                 | [Aliexpress](https://es.aliexpress.com/item/1005005890232882.html?spm=a2g0o.order_detail.order_detail_item.4.651939d3SfKq7r&gatewayAdapt=glo2esp)   | Only necessary if using brushless motors
| Power distribution board| x1       | 6 pairs of ESC power pads; Double BEC: 5V/2A synchronous rectifying BEC, 12V/0.5A linear BEC; Supports frames with a top plate width less than 48mm; Board supports 4 * 25A current, short-term 4 * 30A (10s); 5V BEC Ripple: 40mV (Vin = 16V, Vout = 5V @ 2A load); Linear Voltage Regulator BEC 12V with extremely low ripple; Board dimensions: 52363mm, total weight 11g including XT60 | [Aliexpress](https://es.aliexpress.com/item/1005004521428764.html?spm=a2g0o.order_list.order_list_main.11.277d194dxcSLpg&gatewayAdapt=glo2esp#nav-specification)   | To distribute energy from the LIpo battery, it is important to ensure that even with it we will achieve the necessary intensity for the two motors at the same time.
| Rc controller and reciver| x1        | Number of Channels: 8; Remote Control Weight: approximately 304g; Remote Control Distance: approximately 300m on the ground, 800m in the air; Transmission Power: ≈ 90mW; Modulation Mode: GFSK; Spread Spectrum: FHSS; Response Speed: PWM≤ 20ms; Frequency Range: 2.4GHz ISM band (2,400.5-2,483.5GHz); Receiver Sensitivity: <-97dbm| [Aliexpress](https://es.aliexpress.com/item/1005006041653750.html?spm=a2g0o.order_list.order_list_main.29.277d194dxcSLpg&gatewayAdapt=glo2esp)   | It could also be transmitted via Bluetooth or WiFi but the signal distance would not be enough for a robot that moves through water and is hermetically sealed.
XT30 to XT60 adapter| x1        | Weight: 10g| [Aliexpress](https://es.aliexpress.com/item/1005005055796304.html?spm=a2g0o.order_list.order_list_main.5.7d8e194dAMfewS&gatewayAdapt=glo2esp#nav-specification)   | To connect the battery with the power distribution board
Arduino Mega| x1        | Weight: 36g, Pins: 54(output/input)| [Aliexpress](https://es.aliexpress.com/item/1005005850180098.html?spm=a2g0o.order_list.order_list_main.10.318b194dFnqxyQ&gatewayAdapt=glo2esp#nav-specification)   | Highly recommended due to the large number of pins it has, 6 of these allow treatment for interruptions

In addition to these, since we are working with lipo batteries we will need to buy a special charger for these and a fireproof bag for safety.

---
## Components work

Now we gonna explain how the different systems operates, the different tests implement for each one and finally the combination of all of them to form the final electronic system.

### Energy supply

To provide energy to our entire system we will use a lipo battery as we have mentioned in the list of components. The battery will distribute the energy between the different components through a distribution board (**Matek Systems PDB-XT60**). It is important to note that all the connections of this plate have been soldered to ensure the resistance of these.

The following elements will be directly connected to this board:
- Right ESC: Provides energy to the right brushless motor
- Left ESC: Provides energy to the left brushless motor
- Arduino Mega: Provides energy to the main control board.

The radio frequency receiver will receive power directly from the Arduino board.

In the following sections we will see how the different connections work.


### RC control system

To control the movement of the robot we have decided to use radio frequency signals due to their great distance range and their widespread use in aeromodelling.

This RC system is made up of two parts, the transmitter (control) and the receiver, which contains an antenna and is connected to the Arduino Mega that will be in charge of processing its signals.

Our RC system has 8 data transmission channels of which we will use only 6. The reference of the information that is sent by each of the channels can be seen below:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/fd635a7e-374b-4c16-b738-462c073b9f6d" alt="RcController" width="700" />
</p>

And here we could see our receiver:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/5900eb53-f38f-4240-8f78-43cc67dae8e5" alt="RcReceiver" width="700" />
</p>

The channels that we will use in our case will be(The use of each one will depend on the control mode we are in):
- Channel2: Measure the twist applied to the robot.
- Channel3: Measure the power applied to the motors.
- Channel4: Backup for twist if channel2 failed.
- Channel5: Movement mode selector(three modes).
- Channel6: On/Off software switch.

Below you can see a diagram of the assembly of the receiving system on our Arduino:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/2017976d-7cf1-4ba9-a714-d85e37777afe" alt="RcControllerEschem" width="700" />
</p>

## Motors control

Since we are using brushless motors we will need to use an **electronic speed controller(ESC)** for each of them to be able to control them from the Arduino. These ESCs receive, on the one hand, enough current to power the motors from the power distribution board and the control power along with the speed signal directly from the board.

The connections of all these elements can be seen below:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/8d75e251-a6a9-4af6-b649-676c6dd0fb2b" alt="MotorsControllerEschem" width="1500" />
</p>


### Full model

The model of our complete system can be seen below:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/f511e623-e407-4669-8082-eaa91195fd95" alt="MotorsControllerEschem" width="1500" />
</p>

To see the implementation of each of these elements you can visit the [software documentation section](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Software).


