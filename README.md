# Hi, I'm Daniel 👋

**Robotics and simulation engineer** with a focus on **testing and validating autonomous systems**: simulation-in-the-loop, ROS 2, UAV/UGV control and synthetic data. M.Sc. Technical Cybernetics & Systems Theory (TU Ilmenau).

- 🔭 Working student, Unmanned Systems, at IAV GmbH: UAV–UGV simulation in Simulink, co-simulation with Unreal Engine 5, route planning and synthetic datasets
- 🛠 Python · C++ · ROS 2 · Simulink/MATLAB · Unreal Engine 5 · OpenCV · YOLO · Git
- 📍 Ilmenau, Germany
- 💼 [LinkedIn](https://www.linkedin.com/in/daniel-alipazaga-lazo/) · ✉️ alipazaga.daniel@gmail.com

## How my projects connect

```mermaid
flowchart LR
  S["Simulate<br/>Simulink · Unreal · Crazyflie sim"] --> T["Test automatically<br/>fault injection, unit tests"] --> H["Run on real hardware<br/>drones · robot arm"]
  S --> D["Synthetic data<br/>to train perception"]
```

## Featured projects

| | |
|---|---|
| <img src="images/crazyflie.jpg" width="320"> | **[mobile-robotics-hackathon-crazyflie](https://github.com/Comentario/mobile-robotics-hackathon-crazyflie)**<br>ROS 2 Humble stack for two Crazyflie drones, with a simulator, a safety supervisor and a matrix of 16 fault-injection scenarios that pass or fail automatically. I found and fixed a bug that only repeated runs exposed. |
| <img src="images/robo-innovate.jpg" width="320"> | **[robo.innovate-hackathon-TUM](https://github.com/Comentario/robo.innovate-hackathon-TUM)**<br>Team project at TUM (4 people): a brick classifier, a Franka arm stack and a factory simulation. I wrote the classifier (YOLO11 segmentation + tracking, 15-frame voting, web demo); its failures are documented, including 54 % on unseen bricks. |
| <img src="images/hybrid-data-sets.jpg" width="320"> | **[hybrid_data_sets](https://github.com/Comentario/hybrid_data_sets)**<br>Pastes virtual drones from Unreal Engine onto real backgrounds and keeps the bounding boxes, masks and keypoints, to train detection networks. |
| <img src="images/matlab-ue5.jpg" width="320"> | **matlab-ue5_interface** *(private, available on request)*<br>Closed-loop co-simulation: Simulink runs the rover and drone controllers, Unreal Engine 5 is the world, and the camera video comes back to MATLAB. |
| *Diagram in the repo* | **[SO-101](https://github.com/Comentario/SO-101)**<br>ROS 2 driver and test bench for a 6-axis robot arm, with a mock bus so the tests run without hardware. It records what was measured on the real arm, including the limits. |

<sub>I prefer short READMEs with diagrams, and a "known limits" section when something does not work yet.</sub>
