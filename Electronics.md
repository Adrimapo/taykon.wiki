# Electronics

In this section we will see how all the electronics of our robot have been implemented, which provides it with movement capacity, remote control and an Arduino Uno board which will be programmed later to provide it with intelligence in the ******* section. ADD SOFTWARE SECTION NAME *******

## Index
* [Components List](#components-list)
* [Components work](#components-work)
    * [RC control system](#rc-control-system)
    * [Motors control](motors-control)
    * [Energy supply](energy-supply)
    * [Full model](#fuell-model)
* [Links](#links)
---
---

## Components List
List of components used to assemble the electronics of our robot:

| Component             | Quantity         | Features         |URL               | Extra Details|
|-----------------------|------------------|------------------|------------------|------------------|  
| Lipo Battery          | x1               | Setup: 2S1P Capacity: 1350mAh Voltage: 7.4V Constant Discharge: 20C Dimensions: 733517mm / 3.031.380.67 inches Weight: 75g Connector Type: XT30                 | [Aliexpress](https://es.aliexpress.com/item/1005005937228271.html?spm=a2g0o.order_list.order_list_main.17.277d194dxcSLpg&gatewayAdapt=glo2esp#nav-specification)   | Recommended to buy a minimum of 2 to be able to exchange them and increase the operating time.                 |
| Brushless motor       | x2               | KV: 930 - Maximum Efficiency: 80% - Maximum Efficiency Current: 4-10A (>75%) - Current Capacity: 12A/60s - No Load Current @ 10V: A - Number of Cells: 2-3 li-poly - Motor Dimensions: Φ 27.5x30mm - Shaft Diameter: Φ mm - Weight: 47g                 | [Aliexpress](https://es.aliexpress.com/item/1005005293764350.html?spm=a2g0o.order_detail.order_detail_item.8.651939d3SfKq7r&gatewayAdapt=glo2esp)   | It is important that they are small and weigh as little as possible.                 |              
| ESC(Electronic Speed Control)| x2        | BEC Power: Yes Voltage Cutoff: 4V BEC: Yes BEC Power: 1.5A/5V Reset: Lower Throttle Current: 30A Battery Range: 2-3 cells Size: 57mm x 25mm x 8mm Net Weight: 27g                 | [Aliexpress](https://es.aliexpress.com/item/1005005890232882.html?spm=a2g0o.order_detail.order_detail_item.4.651939d3SfKq7r&gatewayAdapt=glo2esp)   | Only necessary if using brushless motors
| Power distribution board| x1       | 6 pairs of ESC power pads; Double BEC: 5V/2A synchronous rectifying BEC, 12V/0.5A linear BEC; Supports frames with a top plate width less than 48mm; Board supports 4 * 25A current, short-term 4 * 30A (10s); 5V BEC Ripple: 40mV (Vin = 16V, Vout = 5V @ 2A load); Linear Voltage Regulator BEC 12V with extremely low ripple; Board dimensions: 52363mm, total weight 11g including XT60 | [Aliexpress](https://es.aliexpress.com/item/1005004521428764.html?spm=a2g0o.order_list.order_list_main.11.277d194dxcSLpg&gatewayAdapt=glo2esp#nav-specification)   | To distribute energy from the LIpo battery, it is important to ensure that even with it we will achieve the necessary intensity for the two motors at the same time.
| Rc controller and reciver| x1        | Number of Channels: 8; Remote Control Weight: approximately 304g; Remote Control Distance: approximately 300m on the ground, 800m in the air; Transmission Power: ≈ 90mW; Modulation Mode: GFSK; Spread Spectrum: FHSS; Response Speed: PWM≤ 20ms; Frequency Range: 2.4GHz ISM band (2,400.5-2,483.5GHz); Receiver Sensitivity: <-97dbm| [Aliexpress](https://es.aliexpress.com/item/1005006041653750.html?spm=a2g0o.order_list.order_list_main.29.277d194dxcSLpg&gatewayAdapt=glo2esp)   | It could also be transmitted via Bluetooth or WiFi but the signal distance would not be enough for a robot that moves through water and is hermetically sealed.
XT30 to XT60 adapter| x1        | Weight: 10g| [Aliexpress](https://es.aliexpress.com/item/1005005055796304.html?spm=a2g0o.order_list.order_list_main.5.7d8e194dAMfewS&gatewayAdapt=glo2esp#nav-specification)   | To connect the battery with the power distribution board
Arduino Mega| x1        | Weight: 36g, Pins: 54(output/input)| [Aliexpress](https://es.aliexpress.com/item/1005005850180098.html?spm=a2g0o.order_list.order_list_main.10.318b194dFnqxyQ&gatewayAdapt=glo2esp#nav-specification)   | Highly recommended due to the large number of pins it has, 6 of these allow treatment for interruptions

In addition to these, since we are working with lipo batteries we will need to buy a special charger for these and a fireproof bag for safety.

---
## Components work

Now we gonna explain how the different systems operates, the different tests implement for each one and finally the combination of all of them to form the final electronic system.

### RC control system



