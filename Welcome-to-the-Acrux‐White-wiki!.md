# Co.2 : Indoor Air Quality - Mechanical Plant Avatar Project Overview

## Project and Scenario Description

Chosen Project: *Co.2 : Indoor Air Quality - Mechanical Plant Avatar*

Project Description: This project focuses on visualizing indoor air quality through a mechanical plant avatar. The avatar's physical state will change in real-time to reflect air quality readings taken by the Thingy:52. Utilizing at least three environmental sensors, the mechanical avatar will serve as a dynamic indicator of air quality.

- *Good Air Quality:* Represented by a healthy plant with petals open.
- *Poor Air Quality:* Represented by a dying plant with petals closed.

The avatar will be modeled after the [Blooming Marvelous Flower Lamp](https://www.instructables.com/Blooming-Marvelous-Flower-Lamp/).

## Key Performance Indicators

1. *Sensor Data Accuracy:* Ensuring that the environmental sensors provide precise readings of the air quality.
2. *Response Time:* The speed at which the mechanical plant avatar responds to changes in air quality data.
3. *System Reliability:* The mechanical and electronic system's consistency in operating without failure over time.
4. *User Interaction:* The ease of use and intuitiveness of the dashboard or mobile app for monitoring and controlling the system.
5. *Data Transmission Efficiency:* Ensuring reliable and efficient BLE communication for sensor data transmission from the Thingy52 to the PC and from the PC to the nRF board.

## System Integration

*Sensors:*

- *Thingy:52:* To measure air quality using its onboard sensors.
- *Additional Environmental Sensors:* To measure various aspects like CO2 concentration, light, color, etc.

*Mechanical Avatar:*

- Actuators to open/close petals based on air quality.
- Integration with the nRF52DK board for real-time data processing and actuation.

*User interface:*

- Dashboard will be provided to control the system (i.e. adding or removing sensor data, monitoring the status of mechanical flower).
- Integration with the nRF52DK board for collecting data or controlling the system.

## Algorithms

- *Data Processing Algorithm:* To interpret sensor readings and calculate the air quality index.
- *Actuation Algorithm:* To determine the extent to which the mechanical avatar should respond to the calculated air quality index.
- *Data Encryption and Security:* To secure the communication between the sensors and the dashboard or mobile app.

## Possible Algorithms

- *Linear Regression:* Employed to calculate the Air Quality Index from sensor readings, providing a reliable metric for air quality that can be used to inform the actuation of the mechanical avatar.

- *Threshold-Based Control:* Utilized to define clear actions for the mechanical avatar at different air quality levels. When the AQI crosses certain thresholds, the plant avatar will respond accordingly, ensuring an intuitive visual representation of air quality.

- *Hamming Code:* Incorporated to detect and correct any errors in data transmission, increasing the reliability of the system in delivering accurate air quality readings.

## DIKW Pyramid

*Data:* Raw sensor readings including CO2 levels, light intensity, and color.

*Information:* Processed data providing an air quality index (AQI).

*Knowledge:* Insights into the air quality trend and its correlation with environmental factors (e.g., peak pollution hours, seasonal trend, etc.).

*Wisdom:* Strategies to improve air quality based on the trends observed and knowledge gained (e.g., adjusting ventilation, environmental awareness, etc.).

## Progress and Milestones

- *Sensor Selection and Acquisition:* Completed.
- *Initial Prototype of Mechanical Avatar:* In progress, with design sketches and material selection done.
- *Development of Control Algorithms:* Scheduled to start following the completion of the mechanical avatar prototype.
- *Dashboard/App Development:* Wireframe designed, with feature set defined.

## Equipment Required

- Thingy:52 board for collecting sensor data to measure air quality.
- Various environmental sensors (possible addition)
- Servo motor + mechanical flower avatar.
- Development boards (nRF52DK board + Arduino uno) and prototyping materials.

## Team Member List and Roles

This project allows for collaboration between a maximum of two team members, with the possibility of two teams in total. Responsibilities include hardware assembly, software development, system testing, and user experience design.

#### Shamsuddoha Shameem and Fan Yang

Fan Yang is responsible for programming the Thingy:52 board using Zephyr. She is also responsible for ensuring that the sensor data can be received to the base node (nRF52DK board) via Bluetooth. Shamsuddoha is responsible for creating a dashboard/UI to control the system. He will ensure that the mechanical plant is controlled by the dashboard and the dashboard can update based on the AQI (air quality index) collected. He will ensure that the base node can communicate to the dashboard and process it to update the mechanical flower actuation. They will both work together to establish a communication protocol which will be implemented on both boards as well the controller to update the flower. The progress will be logged and changes will be made as the project progresses.

## Message protocol diagram
![Message protocol](https://github.com/FaFeFaFw/Acrux-White/blob/main/Diagrams/Message%20protocol.png)


## DIKW Pyramid

![DIKW Pyramid](https://github.com/FaFeFaFw/Acrux-White/blob/main/Diagrams/DIKW%20Pyramid.png)

##  Technical issues!! Not fixed yet
When integrating BLE functionality with servo motor control on an nRF52840 dk using the Zephyr, an issue was observed where the servo motor stops working (really slow) when the BLE is enabled and actively advertising. This issue does not occur when the servo motor control operates independently without the BLE functionality.
Possible Causes
Resource Conflicts: Both BLE and PWM control might be competing for hardware resources such as timers or interrupts, causing conflicts.
Timing Issues: BLE operations, especially advertising and maintaining connections, could be preempting the PWM control tasks, leading to missed or incorrect PWM signal updates.
Power Management: Enabling BLE might affect the power management of the microcontroller, impacting the PWM signal generation.
Troubleshooting Steps, none work
Increased Stack Size: The stack size for the PWM control thread was increased to ensure there is enough memory for both BLE and PWM operations.
Semaphore Synchronization: A semaphore was used to ensure exclusive access to PWM operations, preventing race conditions.
Priority Adjustments: Thread priorities were adjusted to ensure the PWM control thread is not excessively preempted by BLE tasks.
Enhanced Logging: Additional logging was added to monitor the BLE connection status and PWM control operations to identify potential issues.