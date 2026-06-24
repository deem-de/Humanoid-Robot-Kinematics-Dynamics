# Humanoid Robot Kinematics & Dynamics

A physical humanoid robot developed for studying robot kinematics, dynamics, motion control, and embedded systems integration. The project combines mechanical design, Arduino-based control, servo actuation, and Python serial communication to demonstrate fundamental robotics concepts.

## Project Overview

This project implements a bipedal humanoid robot with 11 degrees of freedom (DOF). The robot is capable of performing multiple movements such as standing, bowing, dancing, and balancing on one leg.

The system integrates:

- Arduino Uno controller
- 11 servo motors
- Python control interface
- Serial communication
- Forward kinematics
- Inverse kinematics
- Dynamic torque analysis
- Stability and center-of-mass considerations
- MPU6050 IMU balance concept

## Features

- 11-DOF humanoid robot
- Real hardware implementation
- Multi-joint coordinated motion
- Arduino-based servo control
- Python serial command interface
- Forward and inverse kinematics modeling
- Dynamic torque estimation
- Balance and stability analysis
- Modular software architecture
- Expandable design for future autonomous features

## Hardware Components

| Component | Description |
|------------|------------|
| Arduino Uno | Main controller |
| Servo Motors | 11 PWM servo actuators |
| MPU6050 | IMU sensor for balance concepts |
| Aluminum Frame | Lightweight robot structure |
| External Power Supply | Servo power source |
| USB Serial Interface | Communication with PC |

## Robot Structure

| Subsystem | Degrees of Freedom |
|------------|------------|
| Left Leg | 3 |
| Right Leg | 3 |
| Left Arm | 2 |
| Right Arm | 2 |
| Head | 1 |

**Total DOF: 11**

## Implemented Motions

- Walking sequence
- Standing position
- Sitting motion
- Bowing motion
- Dancing motion
- Single-leg balance demonstration
- Emergency stop and neutral recovery

## Software Architecture

### Python Controller
- User command interface
- Serial communication management
- Command transmission to Arduino

### Arduino Controller
- Servo sequencing
- Motion execution
- Safety constraints
- Optional IMU processing
- PWM signal generation

## Kinematics

The robot applies both:

### Forward Kinematics
Computes foot position from known joint angles.

### Inverse Kinematics
Computes required joint angles for a desired foot position.

These concepts are used to model humanoid leg movement and future walking trajectory generation.

## Dynamics Analysis

The project includes:

- Torque estimation
- Servo loading analysis
- Stability evaluation
- Center of mass considerations
- Motion planning constraints

The analysis helps determine actuator requirements and improve robot stability.

## Future Improvements

- Real-time inverse kinematics
- Autonomous walking
- Closed-loop balance control
- Camera-based obstacle avoidance
- Bluetooth control
- Advanced gait generation
- Arduino Mega migration

## Technologies Used

- Arduino C++
- Python 3
- PySerial
- Arduino Servo Library
- MPU6050 Library

## Repository Structure

```text
Humanoid-Robot-Kinematics-Dynamics/
│
├── Arduino_Code/
├── Python_Controller/
├── docs/
├── images/
├── README.md
├── requirements.txt
└── LICENSE
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/Humanoid-Robot-Kinematics-Dynamics.git
```

2. Install Python dependencies

```bash
pip install -r requirements.txt
```

3. Upload the Arduino code using Arduino IDE

4. Connect the robot via USB

5. Run the Python controller

```bash
python controller.py
```

## Results

The robot successfully demonstrates coordinated multi-joint motion through Arduino-controlled servo actuation and Python-based command input. The project serves as a practical platform for studying humanoid robotics, kinematics, dynamics, and embedded control systems.

## Authors

- Rahaf Saad Eddin
- Ghala Hazazi
- Renad Hazazi

## License

This project was developed for educational and academic purposes.
