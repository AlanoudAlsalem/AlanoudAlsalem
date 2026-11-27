# Hi, I'm Alanoud!
## About me
🧗🏽‍♀️ Computer Engineer. <br/>
🍏 Educator since 2021. <br/>
🧠 Problem solver at heart. <br/>
🏂 Learning more about AI and ML! <br/>

🌐 Portfolio: [anoudalsalem.com](https://anoudalsalem.com)

## Some of my projects

### X3D-M on the Edge: PyTorch-Free Video Inference for a RISC-V SoC
*Graduation project*
<div align="center">

<img src="https://img.shields.io/badge/RISC--V-PolarFire%20SoC-283272?style=for-the-badge&logo=riscv&logoColor=white"> <img src="https://img.shields.io/badge/FPGA-Offload-4B5563?style=for-the-badge"> <img src="https://img.shields.io/badge/NumPy-From%20Scratch-013243?style=for-the-badge&logo=numpy&logoColor=white"> <img src="https://img.shields.io/badge/C-Backend-A8B9CC?style=for-the-badge&logo=c&logoColor=black">

</div>

* The X3D-M video-classification CNN (~3.79M parameters, Kinetics-400) rebuilt from scratch in **NumPy and OpenCV** — no PyTorch — so it runs on the PolarFire SoC Icicle Kit.
* Four interchangeable 3D-convolution backends, from pure NumPy up to a multi-threaded **C library**.
* An **int8 FPGA-offload** path with per-layer validation (float vs. software int8 vs. simulation vs. hardware).
* Built-in per-layer profiling (latency, FLOPs, params) and cross-platform comparison reports.

<div align="center">

Check out the [project repository](https://github.com/AlanoudAlsalem/x3d)

</div>


### Dimver: Learning-Based Traction Control for a Mobile Manipulator
<div align="center">

<img src="https://img.shields.io/badge/ROS-Gazebo-22314E?style=for-the-badge&logo=ros&logoColor=white"> <img src="https://img.shields.io/badge/Raspberry%20Pi-Embedded-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white"> <img src="https://img.shields.io/badge/Python-ML-3776AB?style=for-the-badge&logo=python&logoColor=white">

<img width="400" alt="Dimver mobile manipulator" src="https://github.com/user-attachments/assets/63a60c85-a89a-42ba-914c-c33e06185130">

</div>

* A mecanum-wheel base with a 2-DOF arm that **detects wheel slip** from proprioceptive data and adapts its speed in real time.
* A supervised slip estimator trained in ROS-Gazebo (**R² ≈ 0.95**) drives a finite-state traction controller.
* Global localization from an overhead camera tracking an **AprilTag** via planar homography.
* Cut slip duration from 31.7 s to **17.7 s** compared with no mitigation.

<div align="center">

Check out the [project repository](https://github.com/AlanoudAlsalem/Dimver)

</div>


### Sair: Drone-Based Real-Time Traffic Intelligence for Amman
<div align="center">

<img src="https://img.shields.io/badge/YOLOv8-SAHI-00FFFF?style=for-the-badge"> <img src="https://img.shields.io/badge/FastAPI-WebSocket-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/React-Dashboard-61DAFB?style=for-the-badge&logo=react&logoColor=black">

</div>

* A tethered drone + AI vision system giving a bird's-eye, per-lane, real-time view of congested intersections.
* **YOLOv8x + SAHI** detection and **ByteTrack** tracking, with homography to turn pixels into metres.
* Computes vehicle counts, speeds, queue lengths, flow rates and violations (wrong-way driving, blocked intersections).
* Everything streams to a live React dashboard with annotated video and per-lane congestion overlays.

<div align="center">

Watch the demo on YouTube

<!-- BEGIN YOUTUBE-CARD -->
[![Sair: Drone-Based Real-Time Traffic Intelligence for Amman](https://ytcards.demolab.com/?id=uMdCrOr7PS8&title=Sair%3A+Drone-Based+Real-Time+Traffic+Intelligence+for+Amman&lang=en&background_color=%f6f6f6f6&title_color=%2e2e2e2e&stats_color=%2e2e2e2e&max_title_lines=1&width=300&border_radius=5&duration=112 "Sair: Drone-Based Real-Time Traffic Intelligence for Amman")](https://youtu.be/uMdCrOr7PS8)
<!-- END YOUTUBE-CARD -->

Check out the [project repository](https://github.com/AlanoudAlsalem/Sair)

</div>


### Interactive STEM Visualization
<div align="center">

<img src="https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"> <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white">

</div>

* An interactive e-publishing platform for STEM exercises: students adjust circuit parameters and watch the solutions, phasor diagrams and equations update in real time.

<div align="center">

Check out the [project repository](https://github.com/AlanoudAlsalem/interactive_visualization)

</div>


### A Comparaison of ML Models for Breast Cancer Diagnosis Using the WDBC Dataset

<div align="center">
<img width="400" alt="CPU Block Diagram" src="https://github.com/user-attachments/assets/5aa273f9-ad2c-4b95-8ba9-56a96081ecaa">
<img width="400" alt="CPU Block Diagram" src="https://github.com/user-attachments/assets/832157c2-e0a3-4859-8ebf-e8994aebc6d7">

Check out the [project repository](https://github.com/AlanoudAlsalem/WDBC_ML_Classification)

</div>



### PIC16F877A-Based Automated Hydroponic Microgreens Environment 
<div align = "center">
    
| <img src="https://github.com/user-attachments/assets/bb60c1d8-d655-4d21-8515-5f9738e1a0f1" width="400" height="250"> | <img src="https://github.com/user-attachments/assets/e5d765a7-bee7-4c02-a20f-624fe94de983" width="300" height="250"> | <img src="https://github.com/user-attachments/assets/128544d7-c90b-4a3f-84ed-0702945e7489" width="400" height="250"> |
|:----------------------:|:----------------------:|:----------------------:|
</br>

Watch the demo on YouTube

<!-- BEGIN YOUTUBE-CARD -->
[![Automated Micro-Greens Hydroponic Greenhouse](https://ytcards.demolab.com/?id=Imtub8y7cg0&title=Automated+Micro-Greens+Hydroponic+Greenhouse&lang=en&background_color=%f6f6f6f6&title_color=%2e2e2e2e&stats_color=%2e2e2e2e&max_title_lines=1&width=300&border_radius=5&duration=82 "Automated Micro-Greens Hydroponic Greenhouse")](https://youtu.be/Imtub8y7cg0)
<!-- END YOUTUBE-CARD -->

Check out the [project repository](https://github.com/AlanoudAlsalem/Hydroponic_Embedded_System)

</div>


### 5-Stage Pipelined RISC-V Processor
<div align = "center">
<img width="1000" alt="CPU Block Diagram" src="https://github.com/user-attachments/assets/8efaa299-8ff9-49bf-898f-19ac8c5c86a7">

Check out the [project repository](https://github.com/AlanoudAlsalem/RISCV-Processor)

Learn how to build a CPU with my YouTube tutorials

<!-- BEGIN YOUTUBE-CARD -->
[![Introduction to CPU Design Using Verilog on VS Code | Part 1](https://ytcards.demolab.com/?id=lQaPluFYfg0&title=Introduction+to+CPU+Design+Using+Verilog+on+VS+Code+%7C+Part+1&lang=en&background_color=%f6f6f6f6&title_color=%2e2e2e2e&stats_color=%2e2e2e2e&max_title_lines=1&width=300&border_radius=5&duration=1491 "Introduction to CPU Design Using Verilog on VS Code | Part 1")](https://youtu.be/lQaPluFYfg0)
[![Introduction to CPU Design Using Verilog on VS Code | Part 2](https://ytcards.demolab.com/?id=8HG8C23-KU4&title=Introduction+to+CPU+Design+Using+Verilog+on+VS+Code+%7C+Part+2&lang=en&background_color=%f6f6f6f6&title_color=%2e2e2e2e&stats_color=%2e2e2e2e&max_title_lines=1&width=300&border_radius=5&duration=537 "Introduction to CPU Design Using Verilog on VS Code | Part 2")](https://youtu.be/8HG8C23-KU4)
<!-- END YOUTUBE-CARD -->

</div>



### Full Adder CMOS Layout Design
<div align = "center">
<img width="800" alt="Full Adder Layout" src="https://github.com/user-attachments/assets/ea7f4654-6dbe-4adf-9e70-3d7db230c6b1">
  
  Check out the [project repository](https://github.com/AlanoudAlsalem/CMOSFullAdder)
</div>
</br>


### More on the bench
| Project | What it is |
|:--------|:-----------|
| [packet_router](https://github.com/AlanoudAlsalem/packet_router) | A simple packet router designed for FPGAs (Verilog) |
| [RISCV_single_cycle](https://github.com/AlanoudAlsalem/RISCV_single_cycle) | A single-cycle RISC-V processor (Verilog) |
| [PythonProjects](https://github.com/AlanoudAlsalem/PythonProjects) | A polynomial model optimizer and a custom assembler for my RISC-V processor |
</br>


### Harnessing the power of modeling with my Math students
| <img src="https://github.com/user-attachments/assets/0f2074b9-965b-466a-b7b3-1511709ded72" width="220" height="220"> | <img src="https://github.com/user-attachments/assets/ce03a5b5-df79-4e3a-9612-69d5de6603da" width="300" height="250"> | <img src="https://github.com/user-attachments/assets/e898811a-2704-4362-a1f4-2640e7a2e37f" width="220" height="220"> |
|:----------------------:|:----------------------:|:----------------------:|
| Modeling a Pringle in 3 Dimensions | Modeling and finding the volume of a Kinder Egg | Modeling a free-kick in 3 Dimensions |
</br>

### Sharing my love for Desmos on YouTube
<!-- BEGIN YOUTUBE-CARD -->
[![Desmos: A Mathematics IA Tutorial](https://ytcards.demolab.com/?id=LiDkdGWbdg0&title=Desmos:+A+Mathematics+IA+Tutorial&lang=en&background_color=%f6f6f6f6&title_color=%2e2e2e2e&stats_color=%2e2e2e2e&max_title_lines=1&width=300&border_radius=5&duration=294 "Desmos: A Mathematics IA Tutorial")](https://youtu.be/LiDkdGWbdg0?si=xtq_g-NO9iX699A2)
<!-- END YOUTUBE-CARD -->

More videos on [my YouTube channel](https://www.youtube.com/@AlanoudAlsalem314)
