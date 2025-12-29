# Autonomous-navigation-system for Low-cost autonomous navigation combining line following and obstacle avoidance.

## Executive Summary
This project explores the design of a low-cost autonomous navigation system that combines line following and obstacle avoidance for structured indoor environments. The focus was on balancing accuracy, cost, and real-time performance under hardware constraints.

## Target Users & Use Cases
Primary Use Case:
- Educational institutions requiring affordable robotics platforms.
Secondary Use Case:
- Indoor delivery robots operating in structured environments.
Key User Needs:
- Reliable navigation
- Low system cost
- Ease of calibration and debugging

## Problem Statement
Affordable mobile robots often struggle to achieve reliable autonomy due to hardware and processing limitations. This project investigates how sensor-based logic can provide acceptable navigation performance without expensive components.

## Success Metrics
- Accurate line tracking on predefined paths
- Obstacle detection within a 20 cm range
- Recovery time under 2 seconds after encountering obstacles
- System affordability for student-level projects

  ## Solution Overview
The system integrates IR sensors for line detection and an ultrasonic sensor for obstacle detection. Rule-based logic on a microcontroller processes sensor data to make real-time navigation decisions. Obstacle avoidance is prioritized over line following to ensure safety.

## Product Decisions & Trade-offs
1. Sensor Selection
   - IR sensors were chosen over cameras to reduce cost and complexity.
   - Trade-off: reduced adaptability in unstructured environments.

2. Rule-Based Logic
   - Deterministic logic was implemented for predictable behavior.
   - Trade-off: limited learning capability.

3. Obstacle Priority
   - Obstacle avoidance overrides line following.
   - Trade-off: possible deviations from optimal paths.
  
## Challenges & Iteration
Iteration 1:
- False obstacle detection due to sensor noise.
- Improvement: implemented distance averaging.

Iteration 2:
- Inconsistent turns due to motor speed mismatch.
- Improvement: calibrated motor speeds.

Key Learning:
Small hardware inconsistencies significantly affect system behavior.

## Results & Insights
The system performed reliably in controlled indoor environments. However, performance degraded under varying lighting conditions.
Insight:
Sensor-based navigation is effective for constrained use cases but does not scale well without perception upgrades.

## Product Roadmap
Phase 1:
- PID-based line control

Phase 2:
- Modular architecture using ROS

Phase 3:
- Vision-based navigation for unstructured environments

## Reflection
This project strengthened my understanding of how product constraints shape engineering decisions. Balancing cost, performance, and reliability was more challenging than implementation itself.
