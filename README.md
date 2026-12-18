<a id="readme-top"></a>
# About The Project
Automatic Custom Delivery Robot is a 4WD indoor robot prototype that carries small items such as documents, food, and medicine between points in hospitals, universities, offices, and apartment buildings. It finds its way by searching for, aligning with, and approaching ArUco markers. Along the way it uses four ultrasonic sensors to avoid obstacles, YOLOv8n to stop when it detects a person, and EasyOCR as a fallback when no marker is found. A servo-driven arm is designed to press elevator buttons, and a desktop control panel provides manual driving, speed and servo control, and live sensor readings. The robot is built with a hybrid architecture: a Raspberry Pi 5 runs the vision, navigation state machine, and GUI in Python, and communicates over USB serial with an Arduino Uno that drives the motors and an Arduino Nano that handles the sensors and servos.
<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Built With
- ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
- ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
- ![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
- ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
- ![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=ultralytics&logoColor=white)
<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Contributors
* Farhan -E- Husnain 
* Tanvir Bashar Aurpo
* Md. Abu Zubayer 
<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Sample Visualizations
![Robot driving demo](./Images/demo-driving.gif)
![Robot arm demo](./Images/demo-arm.gif)
![Inside the hardware](./Images/hardware-inside.jpg)
![Circuit diagram](./Images/circuit-diagram.png)
![Robot Control Panel](./Images/control-panel.png)
<p align="right">(<a href="#readme-top">back to top</a>)</p>

