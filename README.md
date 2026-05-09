## Problem Statement

In modern collaborative workspaces, robots are increasingly required to operate alongside humans without physical separation. However, most robotic systems remain **reactive**, relying on pre-defined sequences and explicit triggers, which limits their ability to adapt to dynamic human behavior.

This lack of anticipation leads to:

* inefficient task execution (idle time and delays)
* frequent interruptions in workflow
* increased risk in shared environments

A key unresolved challenge in Human-Robot Interaction is enabling robots to **infer human intent in real time** and adjust their actions proactively while maintaining safety.

This project addresses the problem of **real-time human intent prediction and adaptive task planning** in a shared workspace. Specifically, it focuses on a collaborative cube-stacking scenario where both human and robot contribute to task completion. The system must:

* interpret human actions from visual input
* detect deviations from the desired task sequence
* adapt robot behavior dynamically
* ensure safe interaction at all times

---

## Research Objectives

### 1. Perception and Workspace Understanding

* Develop a vision-based system to detect and localize:

  * human presence and motion
  * cube positions within the workspace
* Generate a consistent representation of the environment for decision-making

---

### 2. Human Intent Prediction

* Design a model to infer human intent using motion features such as:

  * trajectory
  * velocity
  * proximity to objects
* Classify human actions (e.g., picking correct/incorrect object, idle behavior)
* Evaluate prediction accuracy and response latency

---

### 3. Adaptive Task Planning

* Implement a task planner capable of:

  * maintaining a predefined stacking sequence
  * detecting human intervention
  * correcting errors (e.g., wrong cube placement)
* Enable dynamic re-planning based on predicted human intent

---

### 4. Safe Human-Robot Collaboration

* Integrate safety constraints into the control system:

  * maintain safe distance thresholds
  * adjust robot motion in presence of humans
* Ensure collision-free operation in a shared workspace

---

### 5. System Integration and Validation

* Integrate perception, prediction, planning, and control using:

  * ROS 2
  * MoveIt
  * Gazebo
* Evaluate system performance based on:

  * task completion time
  * prediction accuracy
  * system responsiveness
  * safety compliance

---

## Expected Contribution

This project aims to demonstrate a **proactive human-robot collaboration framework** where robot actions are guided not only by the current state of the task but also by predicted human behavior, improving efficiency and interaction quality in shared environments.
