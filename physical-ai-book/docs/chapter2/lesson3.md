# Lesson 3: Making Decisions with AI

## Introduction

So far, our robot has been performing pre-programmed actions or reacting to immediate sensor inputs with simple, rule-based logic. The true power of physical AI comes from enabling robots to make more complex decisions, learn from their environment, and adapt their behavior. This lesson introduces how to integrate a simple AI algorithm to make your robot respond intelligently to its environment.

## Hands-on Exercise

Integrate a simple AI decision-making process into your robot's behavior in the web-based simulator. We'll use a very basic "flocking" or "avoidance" algorithm.
1.  **Objective**: Make your robot autonomously navigate an environment while avoiding obstacles.
2.  **Simulated Environment**: Imagine a simple 2D arena in the simulator with a few static obstacles. Your robot has multiple proximity sensors (e.g., `robot.get_sensor_data('front_left_proximity')`, `robot.get_sensor_data('front_right_proximity')`).
3.  **Basic AI Logic**: Implement a simple algorithm. If a front sensor detects an obstacle, turn away from it. Otherwise, continue moving forward. This is a form of reactive AI.
    ```python
    front_left = robot.get_sensor_data('front_left_proximity')
    front_right = robot.get_sensor_data('front_right_proximity')

    if front_left and not front_right:
        robot.turn_right() # Obstacle on left, turn right
    elif front_right and not front_left:
        robot.turn_left() # Obstacle on right, turn left
    elif front_left and front_right:
        robot.reverse_and_turn() # Stuck, reverse and turn
    else:
        robot.move_forward() # No obstacles, move forward
    ```
4.  **Experiment**: Place your robot in various starting positions within the simulated environment and observe its ability to avoid obstacles. Adjust the logic and turning parameters to improve its navigation.

## Summary

Integrating even simple AI algorithms allows robots to move beyond rigid programming and adapt to dynamic environments. This reactive decision-making, based on sensor input, is a foundational step towards truly autonomous physical AI systems capable of complex navigation, interaction, and learning.
