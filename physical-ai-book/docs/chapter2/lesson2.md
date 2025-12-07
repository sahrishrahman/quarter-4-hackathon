# Lesson 2: Programming the Brain

## Introduction

With our robot virtually assembled, it's time to give it a "brain." This lesson focuses on the foundational programming required to control your robot's movements and integrate sensor data. We'll use the simulator's API to write code that makes your robot perform basic actions, laying the groundwork for more complex AI-driven behaviors.

## Hands-on Exercise

Write code to make your assembled robot move in a simple pattern, like moving forward, turning, and then stopping.
1.  **Review Simulator API**: Consult the simulator's documentation or experiment to understand how to control motors (e.g., `robot.set_motor_speed('left', 1.0)`, `robot.set_motor_speed('right', 0.5)`).
2.  **Basic Movement Script**: Write a script that uses these commands to make your robot:
    *   Move forward for 2 seconds.
    *   Stop.
    *   Turn left for 1 second.
    *   Stop.
3.  **Integrate Sensor (Optional)**: If you're feeling ambitious, integrate a simple sensor check. For instance, make the robot move forward only if its path is clear (using the `robot.get_sensor_data('front_clearance')` function from the simulator).
    ```python
    if robot.get_sensor_data('front_clearance'):
        robot.set_motor_speed('left', 1.0)
        robot.set_motor_speed('right', 1.0)
        time.sleep(2) # Move forward for 2 seconds
    robot.stop()
    ```
4.  **Test and Refine**: Run your script in the simulator, observing the robot's behavior. Adjust motor speeds and timings to achieve the desired movement pattern.

## Summary

Programming the "brain" of your robot involves translating desired actions into code that controls its actuators and processes sensor feedback. Even simple movement patterns require careful sequencing and understanding of the robot's capabilities. This foundational programming is essential before introducing more advanced AI decision-making.
