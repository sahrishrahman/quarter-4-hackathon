# Lesson 3: Sensors and Actuators

## Introduction

Sensors and actuators are the fundamental components that allow physical AI systems, like robots, to interact with the world. Sensors provide input by detecting physical phenomena (light, touch, distance), while actuators enable output by performing physical actions (moving, gripping, pushing). Understanding these components is crucial for designing and controlling any robot.

## Hands-on Exercise

Using the web-based simulator from the previous lesson, modify your "Hello, World!" robot program to respond to a simulated sensor input.
1.  **Simulated Sensor**: Imagine your robot has a proximity sensor that detects when an object is within a certain range. The simulator provides a `robot.get_sensor_data('proximity')` function that returns a boolean (`True` if an object is close, `False` otherwise).
2.  **Conditional Action**: Modify your robot's movement program. If the proximity sensor detects an object, make the robot's arm stop or retract slightly before continuing its path.
    ```python
    if robot.get_sensor_data('proximity'):
        robot.retract_arm_slightly() # Assume this function exists in simulator
    else:
        robot.move_to_target_position() # Continue previous movement
    ```
3.  **Experiment**: Introduce a simulated object into the robot's path and observe how it responds. Adjust the logic to achieve the desired evasive or stopping behavior.

## Summary

Sensors are the "eyes and ears" of a robot, providing data about its environment. Actuators are its "muscles," allowing it to perform physical tasks. By combining sensor feedback with logical decision-making, robots can exhibit intelligent, adaptive behaviors, moving beyond simple pre-programmed actions.
