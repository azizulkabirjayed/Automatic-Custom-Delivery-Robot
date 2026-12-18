<a id="readme-top"></a>
# About The Project
Automatic Custom Delivery Robot is a 4WD indoor robot prototype that carries small items such as documents, food, and medicine between points in hospitals, universities, offices, and apartment buildings. It finds its way by searching for, aligning with, and approaching ArUco markers. Along the way it uses four ultrasonic sensors to avoid obstacles, YOLOv8n to stop when it detects a person, and EasyOCR as a fallback when no marker is found. A servo-driven arm is designed to press elevator buttons, and a desktop control panel provides manual driving, speed and servo control, and live sensor readings. The robot is built with a hybrid architecture: a Raspberry Pi 5 runs the vision, navigation state machine, and GUI in Python, and communicates over USB serial with an Arduino Uno that drives the motors and an Arduino Nano that handles the sensors and servos.
<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Built With
- ![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
- ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-5-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
- ![Arduino](https://img.shields.io/badge/Arduino-Uno%20%2B%20Nano-00878F?style=for-the-badge&logo=arduino&logoColor=white)
- ![OpenCV](https://img.shields.io/badge/OpenCV-ArUco%20%2B%20solvePnP-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
- ![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8n-111F68?style=for-the-badge&logo=ultralytics&logoColor=white)
- ![EasyOCR](https://img.shields.io/badge/EasyOCR-1.7.2-FF6F00?style=for-the-badge)
- ![NumPy](https://img.shields.io/badge/NumPy-2.x-013243?style=for-the-badge&logo=numpy&logoColor=white)
- ![Tkinter](https://img.shields.io/badge/Tkinter-GUI-3776AB?style=for-the-badge&logo=python&logoColor=white)
- ![pySerial](https://img.shields.io/badge/pySerial-USB%20Serial-4B8BBE?style=for-the-badge)
<p align="right">(<a href="#readme-top">back to top</a>)</p>
