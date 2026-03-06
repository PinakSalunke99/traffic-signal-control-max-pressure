![Simulation Demo](demo/demo.gif)
# Smart Traffic Signal Control using Max Pressure Algorithm

This project simulates an intelligent traffic signal system designed to reduce congestion in urban intersections.

The simulation implements the **Max Pressure traffic control algorithm**, which dynamically adjusts traffic light phases based on queue pressure from each direction.

The environment is designed to later train a **Reinforcement Learning (RL) agent** that can learn optimal traffic signal policies.

Technologies:
- Python
- Pygame
- Arduino (via pyFirmata)

Features:
- Real-time traffic simulation
- Max Pressure traffic control algorithm
- Arduino integration for real-world signal control
- Traffic metrics visualization

Future Work:
- Integrate Reinforcement Learning agent
- Train policy using traffic simulation environment
- Deploy to real-world traffic controllers