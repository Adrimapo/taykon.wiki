# Software

In this section we will see the software implementation of the controller of our robot that allows the abstraction of the different movement functions, synchronizing the different electronic elements that compose it. [See electronics section](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Electronics)

## Index
* [Testing](#testing)
* [Software design](#software-design)
* [RC data collection and processing](#rc-data-collection-and-processing)
* [Motors control](motors-control)
---
---

### Testing

To check the operation of all the electronic components and the different responses they had to each stimulus, different tests have been carried out and can be found in the following directories:

- brushless_motor_test: Very simple code in which we test the operation of the ESCs and brushless motors using a potentiometer to vary the power value. We also test the use of the Servo library to control the motors. Below you can see a video of the system working:


https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/b4e44e3a-3e93-408a-8c75-dbbac2c37ae5


- FirstRC_test: In this code we test the basic functionality of the radio frequency system (emitter and receiver) and we understand what value is sent through each of the channels to later use it in our final code. Below you can see a video of the system working:


https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/ae8bf420-ad7a-4d5e-98e0-5c49d837c817



- rc_motor_interrupts and rc_motor_threads:We merge the previous codes and test two possible implementations of radio frequency reception. In the first we use software interruptions to read only the channels in case there is any change and thus save on computing, this would be the most optimal option but in our case our receiver has a considerable error in the measurements which means constant interruptions (recommended configuration for more expensive RC systems). In the second we use the Arduino threads to read from the channels from time to time and achieve a better code structure. Below you can see a video of the system working:



https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/97aa9d3b-e073-4c2b-bc84-20267a495958


### Software design

Once all the previous tests were carried out, we decided to make a slightly more complex implementation using C++ object-oriented programming to simplify the Arduino code (.ino) as much as possible. We take advantage of the easy integration of c++ with the Arduino code, since to use the Arduino functions in this we will simply have to include the "Arduino.h" library.

The idea to be able to encapsulate the electronics in the simplest way is to abstract the data collection from the RC receiver and process this data based on the established operating mode, to later use the processed data in our .ino program to indicate the output values(in this case the brushless motors).






