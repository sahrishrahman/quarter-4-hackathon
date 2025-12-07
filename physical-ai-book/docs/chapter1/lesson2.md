# Lesson 2: Your First "Hello, World!" Robot

## Introduction

In software programming, "Hello, World!" is often the first program you write to confirm your setup works. In physical AI, your "Hello, World!" robot is about making your physical system perform its first basic action. This lesson guides you through a hands-on introduction to controlling a simple robot in a web-based simulator.

## Hands-on Exercise

Using our web-based robot simulator, your goal is to make a virtual robotic arm move from a starting position to a target position.
1.  **Access the Simulator**: [Link to web simulator, e.g., `https://example.com/robot-simulator`]
2.  **Identify Controls**: Locate the controls for individual joint movements (e.g., `joint1_angle`, `joint2_angle`).
3.  **Program Movement**: Write a sequence of commands to set the joint angles that will move the arm to the target. For example, if the simulator accepts Python-like commands:
    ```python
    robot.set_joint_angle('joint1', 30) # Move joint 1 to 30 degrees
    robot.set_joint_angle('joint2', -15) # Move joint 2 to -15 degrees
    # ... more commands to reach the target ...
    ```
4.  **Execute and Observe**: Run your commands and observe the robot's movement. Adjust as necessary until the arm reaches the target.

## Summary

Just like writing "Hello, World!" in code, making a robot perform its first movement is a foundational step in physical AI. Understanding basic control commands in a simulator provides a safe and accessible way to experiment with robotic movements.
