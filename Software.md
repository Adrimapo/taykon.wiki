# Software

In this section we will see the software implementation of the controller of our robot that allows the abstraction of the different movement functions, synchronizing the different electronic elements that compose it. [See electronics section](https://github.com/Adrimapo/Mecatronica-proyecto/wiki/Electronics)

## Index
* [Testing](#testing)
* [Software design](#software-design)
    * [RC data collection and processing](#rc-data-collection-and-processing)
    * [Motors control](motors-control)
* [Class API](#class-api)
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

The idea to be able to encapsulate the electronics in the simplest way is to abstract the data collection from the RC receiver and process this data based on the established operating mode, to later use the processed data in our .ino program to indicate the output values(in this case the brushless motors). In the end of this page we can see the documentation of the class that will be in charge of this **"ControllerData"**:

#### RC data collection and processing

As we have already mentioned, the idea of our code will be to be able to extract the values received by our RC receiver and process these to values understandable by the operator and the rest of the software components.

To design all data extraction we will use the functions previously implemented for the tests. To know more details about this visit the [Class API](#class-api) section in the end of this page.

#### Motors control

To control the motors we will also follow the code used in the tests. In this case we use the Arduino Servo class to greatly simplify the implementation.

The power given to each motor will be calculated based on the power and twist values received from the RC controller and the current operating mode. This operating mode is chosen through one of the selectors on the control and the power calculation algorithm can be customized based on our needs by modifying it in the ControllerData class.

Below you can see a schema of the class working:

<p align="center">
<img src="https://github.com/Adrimapo/Mecatronica-proyecto/assets/72991722/cd1b70c4-b2ea-428e-a7fa-e57aa0761b0b" alt="Schema" width="900" height="700" />
</p>

# Class API

## Overview

The `ControllerData` class is designed for processing input from a radio control (RC) transmitter. It reads raw values from different channels and provides processed data for controlling the movement of the robot.

The power given to each motor will be calculated based on the power and twist values received from the RC controller and the current operating mode. This operating mode is chosen through one of the selectors on the control and the power calculation algorithm can be customized based on our needs by modifying it in the ControllerData class.

## Constructor

### `ControllerData(int channel2Pin, int channel3Pin, int channel4Pin, int channel5Pin, int channel6Pin)`

- **Parameters:**
  - `channel2Pin`: Pin connected to channel 2 of the RC receiver.
  - `channel3Pin`: Pin connected to channel 3 of the RC receiver.
  - `channel4Pin`: Pin connected to channel 4 of the RC receiver.
  - `channel5Pin`: Pin connected to channel 5 of the RC receiver.
  - `channel6Pin`: Pin connected to channel 6 of the RC receiver.

- **Description:**
  Initializes the ControllerData object, sets up pins, and initializes data.

## Public Methods

### `void update_values()`

- **Description:**
  Reads raw values from RC channels and updates the processed data.

### `void print_raw_values_table()`

- **Description:**
  Prints the current raw values from all RC channels to the Serial Monitor.

### `void print_processed_values_table()`

- **Description:**
  Prints the current processed values, including status, control mode, motor powers, and twist, to the Serial Monitor.

## Getters

### `bool get_status_on_off()`

- **Returns:**
  - `true` if the status is ON, `false` if OFF.

### `int get_control_mode()`

- **Returns:**
  - Control mode:
    - `0` for simple control (only straight).
    - `1` for twist control.
    - `2` for testing mode (not defined).

### `int get_Rmotor_power()`

- **Returns:**
  - Right motor power (0-180).

### `int get_Lmotor_power()`

- **Returns:**
  - Left motor power (0-180).

### `int get_twist()`

- **Returns:**
  - Twist value (-100 to 100, left to right).

## Enums

### `enum Status`

- **Values:**
  - `OFF` (false)
  - `ON` (true)

- **Description:**
  Enumeration for representing the status of the controller (OFF or ON).

## Private Methods

### `int read_channel(int channelInput, int minLimit, int maxLimit, int defaultValue)`

- **Parameters:**
  - `channelInput`: Input pin connected to an RC channel.
  - `minLimit`: Minimum limit for mapping.
  - `maxLimit`: Maximum limit for mapping.
  - `defaultValue`: Default value if the read value is below the minimum limit.

- **Returns:**
  - The processed value of the RC channel.

- **Description:**
  Reads an RC channel value, maps it to the specified range, and returns the result.

### `bool read_switch(int channelInput, bool defaultValue)`

- **Parameters:**
  - `channelInput`: Input pin connected to an RC channel.
  - `defaultValue`: Default value for the switch.

- **Returns:**
  - `true` if the switch is ON, `false` if OFF.

- **Description:**
  Reads a switch channel value and returns the boolean status.

### `void procces_movement_data()`

- **Description:**
  Processes the raw data and calculates motor powers and twist based on the control mode.

### `int clampInt(int valor, int minimo, int maximo)`

- **Parameters:**
  - `valor`: Value to be clamped.
  - `minimo`: Minimum limit.
  - `maximo`: Maximum limit.

- **Returns:**
  - Clamped value between `minimo` and `maximo`.

- **Description:**
  Helper function to clamp an integer value within a specified range.

## Constants

### Constants Related to RC Channels (CH*)

- **`CH2_MIN_RANGE`**, **`CH3_MIN_RANGE`**, **`CH4_MIN_RANGE`**, **`CH5_MIN_RANGE`**:
  - These represent the minimum expected values for RC channels 2, 3, 4, and 5, respectively.

- **`CH2_MAX_RANGE`**, **`CH3_MAX_RANGE`**, **`CH4_MAX_RANGE`**, **`CH5_MAX_RANGE`**:
  - These represent the maximum expected values for RC channels 2, 3, 4, and 5, respectively.

- **`CH2_DEF_VALUE`**, **`CH3_DEF_VALUE`**, **`CH4_DEF_VALUE`**, **`CH5_DEF_VALUE`**:
  - These are the default values assigned if the reading of RC channels does not meet the defined limits.

- **`CH6_DEF_VALUE`**:
  - This is the default value for the RC switch channel (channel 6).

### Constants Related to Channel Reading

- **`CHANNEL_MIN_IN_VAL`**, **`CHANNEL_MAX_IN_VAL`**:
  - These represent the minimum and maximum values for reading input channels. They are used when mapping raw values read from RC channels to a specific range.

- **`PULSE_TIMEOUT`**:
  - This is the maximum time (in microseconds) to wait for a pulse in the RC channel reading. If a pulse is not received within this time, a default value is used.

- **`MIN_CHANNEL_VALUE`**:
  - This is the minimum value considered valid when reading an RC channel. If the reading is below this value, the default value is used.

### Constants Related to Motor Power

- **`MIN_MOTOR_POWER`**, **`MAX_MOTOR_POWER`**:
  - These constants represent the minimum and maximum power values that can be assigned to the motors. Motor power is calculated and limited within this range based on the control mode.






