# Hi, I'm Daniel 👋

Control and mechatronics engineer focused on **simulation-based and automated testing of robots** (UAV/UGV, ROS 2, vision in the loop).

- 💼 Working Student, Unmanned Systems at **IAV GmbH** (since 10/2025): UAV–UGV closed-loop simulation in Simulink (PID, NMPC), Simulink–Unreal Engine 5 co-simulation for vision-in-the-loop testing, offline route planning and synthetic datasets for detection
- 🔭 Hackathons in 2026: robo.innovate (TUM) and Mobile Robotics (TU Dresden), with ROS 2 and Crazyflie drones
- 🎓 M.Sc. Technical Cybernetics & Systems Theory, TU Ilmenau (grade 1.43, German scale); thesis on output-feedback model reference adaptive control
- 🛠 Python · C/C++ · ROS 2 · MATLAB/Simulink · Unreal Engine 5 · OpenCV · Git · pytest — familiar with Gazebo and Isaac Sim
- 🏎 Chassis engineer in the Formula Student team Starcraft (Siemens NX, ANSYS)
- 📍 Ilmenau, Germany
- 💬 Spanish (native) · English (C1) · German (B2)
- 📫 [LinkedIn](https://www.linkedin.com/in/daniel-alipazaga-lazo/) · alipazaga.daniel@gmail.com

## How my projects connect

The thread through my work: build a simulation, test against it automatically, then check on real hardware.

```mermaid
flowchart LR
  S[Simulate] --> T[Test automatically] --> H[Run on hardware]
  S --> D[Detection datasets]
```

## Featured projects

| Preview | Project |
|---|---|
| <img src="images/crazyflie.jpg" width="320"> | **[mobile-robotics-hackathon-crazyflie](https://github.com/Comentario/mobile-robotics-hackathon-crazyflie)**<br>**Simulate → test → hardware.** Hackathon team project, TU Dresden (10/2026), where I wrote most of the code: ROS 2 Humble stack for two Crazyflie drones, with a built-in simulator and a safety supervisor. 16 fault-injection scenarios pass or fail automatically, and the same code runs in simulation or on the real drones. A bug that only repeated runs exposed was found and fixed. |
| <img src="images/so-101.jpg" width="320"> | **[SO-101](https://github.com/Comentario/SO-101)**<br>**Test → hardware.** ROS 2 driver and test bench for a 6-axis arm (work in progress). The node talks to a bus interface, so the same code runs on the real servos or on a mock; 43 pytest tests run without hardware. The limits measured on the real arm are listed in the README. |
| <img src="images/matlab-ue5.jpg" width="320"> | **matlab-ue5_interface** *(IAV, private, available on request)*<br>**Simulate.** Closed-loop co-simulation: Simulink runs the rover (NMPC) and drone (PID) controllers, Unreal Engine 5 is the world, the camera video comes back to MATLAB for vision-in-the-loop testing, and an offline OMPL + OctoMap planner gives the rover its route. |
| <img src="images/hybrid-data-sets.jpg" width="320"> | **[hybrid_data_sets](https://github.com/Comentario/hybrid_data_sets)**<br>**Detection datasets.** Pastes virtual Unreal drones onto real backgrounds and keeps the bounding boxes, masks and keypoints, to train detection networks. |
| <img src="images/robo-innovate.jpg" width="320"> | **[robo.innovate-hackathon-TUM](https://github.com/Comentario/robo.innovate-hackathon-TUM)**<br>**Perception.** Team project at TUM (4 people): a brick classifier, a Franka arm stack and a factory simulation. I wrote the classifier (YOLO11 segmentation + tracking, 15-frame voting, web demo), evaluated on held-out bricks (54 % on unseen ones) with the failure cases documented. |
