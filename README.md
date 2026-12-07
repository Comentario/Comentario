# Hi, I'm Daniel 👋

Control and mechatronics engineer working on **simulation, testing and autonomy for unmanned systems** (UAV/UGV, ROS 2, vision in the loop).

- 💼 Working Student, Unmanned Systems at **IAV GmbH**: UAV–UGV closed-loop simulation in Simulink (PID, NMPC), Simulink–Unreal Engine 5 co-simulation, offline route planning and synthetic datasets for detection
- 🔭 Hackathons in 2026: robo.innovate (TUM) and Mobile Robotics (TU Dresden), with ROS 2 and Crazyflie drones
- 🎓 M.Sc. Technical Cybernetics & Systems Theory, TU Ilmenau (grade 1.43); thesis on output-feedback model reference adaptive control
- 🏎 Chassis engineer in the Formula Student team Starcraft (Siemens NX, ANSYS)
- 🛠 Python · C/C++ · ROS 2 · MATLAB/Simulink · Unreal Engine 5 · OpenCV · Gazebo · Isaac Sim · Git
- 📍 Ilmenau, Germany
- 💬 Spanish (native) · English (C1) · German (B2)
- 📫 [LinkedIn](https://www.linkedin.com/in/daniel-alipazaga-lazo/) · alipazaga.daniel@gmail.com

## How my projects connect

Simulate first, test automatically, then run on real hardware. The simulator also produces synthetic data for perception.

```mermaid
flowchart LR
  S[Simulate] --> T[Test automatically] --> H[Run on hardware]
  S --> D[Synthetic data] --> P[Train perception]
```

| Project | Role in the chain |
|---|---|
| Work at IAV (matlab-ue5_interface) | **Simulate:** Simulink + Unreal Engine 5 co-simulation with vision in the loop (rover NMPC, drone PID); offline route planner (OMPL + OctoMap) |
| mobile-robotics-hackathon-crazyflie | **Simulate → test → hardware:** own simulator, safety supervisor, 16 automatic fault-injection scenarios; the same code runs in sim or on real drones |
| SO-101 | **Test → hardware:** mock bus so tests run without hardware; limits measured on the real arm |
| hybrid_data_sets | **Synthetic data:** virtual Unreal drones on real images, with boxes, masks and keypoints to train detection networks |
| robo.innovate | **Perception:** brick classifier (mine); Franka arm stack and factory simulation (team) |

## Featured projects

| Preview | Project |
|---|---|
| <img src="images/crazyflie.jpg" width="320"> | **[mobile-robotics-hackathon-crazyflie](https://github.com/Comentario/mobile-robotics-hackathon-crazyflie)**<br>ROS 2 Humble stack for two Crazyflie drones, with a simulator, a safety supervisor and a matrix of 16 fault-injection scenarios that pass or fail automatically. I found and fixed a bug that only repeated runs exposed. |
| <img src="images/robo-innovate.jpg" width="320"> | **[robo.innovate-hackathon-TUM](https://github.com/Comentario/robo.innovate-hackathon-TUM)**<br>Team project at TUM (4 people): a brick classifier, a Franka arm stack and a factory simulation. I wrote the classifier (YOLO11 segmentation + tracking, 15-frame voting, web demo); its failures are documented, including 54 % on unseen bricks. |
| <img src="images/hybrid-data-sets.jpg" width="320"> | **[hybrid_data_sets](https://github.com/Comentario/hybrid_data_sets)**<br>Pastes virtual drones from Unreal Engine onto real backgrounds and keeps the bounding boxes, masks and keypoints, to train detection networks. |
| <img src="images/matlab-ue5.jpg" width="320"> | **matlab-ue5_interface** *(private, available on request)*<br>Closed-loop co-simulation: Simulink runs the rover and drone controllers, Unreal Engine 5 is the world, and the camera video comes back to MATLAB. |
| <img src="images/so-101.jpg" width="320"> | **[SO-101](https://github.com/Comentario/SO-101)**<br>ROS 2 driver and test bench for a 6-axis robot arm, with a mock bus so the tests run without hardware. It records what was measured on the real arm, including the limits. |
