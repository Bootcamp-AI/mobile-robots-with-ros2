# [Mastering Autonomous Mobile Robots with ROS 2](https://www.bootcampai.org/courses/mastering-robotic-ros2/)

## Table of Contents

* [About the Course](#about-the-course)
* [Other Courses](#other-courses)
   * [Self Driving and ROS 2 - Learn by Doing! Plan & Navigation](#plan-navigation)
   * [Self Driving and ROS 2 - Learn by Doing! Map & Localization](#map-localization)
   * [Robotics and ROS 2 - Learn by Doing! Manipulators](#manipulators)
* [Getting Started](#getting-started)
  * [Prerequisites](#prerequisites)
* [Usage](#usage)
* [Contributing](#contributing)
* [Acknowledgements](#acknowledgements)

<!-- ABOUT THE COURSE -->  
## About the Course
### Mastering Autonomous Mobile Robots with ROS 2 Bootcamp
This repository contains the material used in the course Mastering Autonomous Mobile Robots with ROS 2 Bootcamp that is currently available on the following platforms:

If you are passionate about Self-Driving and you want to make a real robot Autonomously Navigate, then this course is for you!

Apart from explaining in detail all the functionalities and the logic of ROS 2, the latest version of the Robot Operating System, it covers some key concepts of Autonomous Navigation such as:

* Sensor Fusion
* Kalman Filter
* Probability Theory
* Robot Kinematics
* Odometry
* Robot Localization
* Control

Furthermore, all the laboratory classes in which we are going to develop the actual Software of our mobile robot are available both in Python and in C++ to let you the freedom of choosing the programming language you like the most or become proficient in both!

#### Self Driving and ROS 2 - Learn by Doing! Plan & Navigation
#### Self Driving and ROS 2 - Learn by Doing! Map & Localization
#### Robotics and ROS 2 - Learn by Doing! Manipulators

<!-- GETTING STARTED -->
## Getting Started
You can decide whether to build the real robot or just have fun with the simulated one. The course can be followed either way, most of the lessons and most of the code will work the same in the simulation as in the real robot

### Prerequisites
You don't need any prior knowledge of ROS 2 nor of Self-Driving, I'll explain all the concepts as they came out and as they are needed to implement new functionalities to our robot.
A basic knowledge of programming, either using **C++** or **Python** is required as this is not a Programming course and so I'll not dwell too much on basic Programming concepts.

To prepare your PC you need:
* Install Ubuntu 22.04 on PC or in a Virtual Machine
Download the ISO [Ubuntu 22.04](https://ubuntu.com/download/) for your PC
* Install [ROS Humble](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html) or [ROS Iron](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debians.html) on your Ubuntu 22.04
* Install ROS 2 missing libraries. Some libraries that are used in this project are not in the standard ROS 2 package. Install them with:
```sh
sudo apt-get update && sudo apt-get install -y \
     ros-humble-ros2-controllers \
     ros-humble-gazebo-ros \
     ros-humble-gazebo-ros-pkgs \
     ros-humble-ros2-control \
     ros-humble-gazebo-ros2-control \
     ros-humble-joint-state-publisher-gui \
     ros-humble-joy \
     ros-humble-joy-teleop \
     ros-humble-turtlesim \
     ros-humble-robot-localization \
     ros-humble-tf-transformations
```

<!-- USAGE -->
## Usage
To Launch the Simulation of the Robot 
1. Clone the repo
```sh
git clone https://github.com/Bootcamp-AI/mobile-robots-with-ros2.git
```
2. Build the ROS 2 workspace
```sh
cd ~/mobile-robots-with-ros2/Section11_Sensor-Fusion/bumperbot_ws
```
```sh
colcon build
```
3. Source the ROS 2 Workspace
```sh
. install/setup.bash
```
4. Launch the Gazebo simulation
```sh
ros2 launch bumperbot_description gazebo.launch.py
```

<!-- CONTRIBUTING -->
## Contributing
Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


<!-- ACKNOWLEDGEMENTS -->
## Acknowledgements
* [Turtlebot 3 Software](https://github.com/ROBOTIS-GIT/turtlebot3)
* [Turtlebot 3 Hardware](https://cad.onshape.com/documents/2586c4659ef3e7078e91168b/w/14abf4cb615429a14a2732cc/e/9ae9841864e78c02c4966c5e)


