<div align="center">

# Başar Toprak Delen

**Electrical-Electronics Engineer · Embedded Systems, Robotics, Power Electronics & AI**

*Designing full-stack mechatronic systems — from custom STM32 PCBs and motor drivers to parametric CNC hardware, AI-guided robotics, and iOS interfaces.*

<p>
  <a href="https://btdelen.github.io" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-btdelen.github.io-1E232B?style=flat-square&logo=googlechrome&logoColor=E2E8F0" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/btdelen" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-btdelen-334155?style=flat-square&logo=linkedin&logoColor=E2E8F0" alt="LinkedIn" />
  </a>
  <a href="mailto:toprakdelen@gmail.com">
    <img src="https://img.shields.io/badge/Email-toprakdelen@gmail.com-475569?style=flat-square&logo=gmail&logoColor=E2E8F0" alt="Email" />
  </a>
  <a href="https://github.com/btdelen/lavook-robot-arm">
    <img src="https://img.shields.io/badge/T%C3%9CB%C4%B0TAK_2209--A-Approved_R%26D-1E232B?style=flat-square&logo=googlescholar&logoColor=CBD5E1" alt="TÜBİTAK 2209-A" />
  </a>
</p>

</div>

---

### Featured R&D · TÜBİTAK 2209-A

> [!NOTE]
> **6-DOF Voice-Controlled, AI & Vision-Guided Robotic Arm *(TÜBİTAK 2209-A Approved)***
> Next-generation **6-DOF** evolution of the **[L.A.V.O.O.K.](https://github.com/btdelen/lavook-robot-arm)** platform — combining natural-language voice control (**Google Gemini**), real-time computer vision (**YOLOv8 / OpenCV**), and full 6-axis inverse kinematics for autonomous pick-and-place manipulation.

---

### Engineering Portfolio

#### Robotics, Control & AI

| Project | Engineering Highlights | Core Stack | Repository |
| :--- | :--- | :--- | :---: |
| **L.A.V.O.O.K.**<br>*Smart Robotic Arm Suite* | Voice- and vision-assisted robotic arm platform with **Google Gemini** task planning, live **YOLOv8** object detection HUD, industrial night-mode 2D kinematic telemetry UI, dual **USB Serial / ESP-01 WiFi** transport, and **4-DOF / 6-DOF** profile architecture. | `Python` `OpenCV` `YOLOv8` `Gemini API` `Arduino Mega` `ESP8266` | [Repo](https://github.com/btdelen/lavook-robot-arm) |
| **STM32 PID Balancer**<br>*Ball-on-Beam Control* | Deterministic `20 Hz` (`TIM2` ISR) discrete-time **PID** controller on **STM32F103C8T6** with anti-windup, derivative-on-measurement, `12-bit ADC` Sharp IR linearization + EMA filtering, `TIM1` PWM servo actuation, non-blocking HD44780 LCD, `115200` baud `USART1` tuning/telemetry, and **KiCad 9** schematic. | `STM32F1` `C` `STM32CubeIDE` `PID Control` `UART` `KiCad 9` | [Repo](https://github.com/btdelen/STM32-PID-Balancer) |

#### Custom Hardware, Power Electronics & CNC

| Project | Engineering Highlights | Core Stack | Repository |
| :--- | :--- | :--- | :---: |
| **STM32G431 BLDC Driver**<br>*3-Phase FOC Motor Drive* | Custom **KiCad** **FOC-ready** 3-phase BLDC motor driver built on **STM32G431C8Ux** (`170 MHz`, CORDIC/FMAC, internal op-amps) featuring `2 mΩ` low-side shunt sensing, 3× **IR2184** gate drivers, 6× TO-220 NMOS inverter, `XL7015` Buck / `L7805` / `AMS1117` power tree, and opto-isolated I/O (`6N137`, `PC817`). | `STM32G4` `KiCad` `FOC` `Power Electronics` `Gerber / BOM` | [Repo](https://github.com/btdelen/stm32-bldc-motor-driver) |
| **STM32 CNC Mainboard**<br>*& Precision PCB Milling CNC* | Custom `100×100 mm` **STM32F401RE** 4-axis CNC controller (`TMC2209`/`DRV8825`, `BL_PROBE` height-mapping) paired with a 67-part parametric **Build123d** fixed-gantry CNC assembly (`MGN12H` rails, `T8` anti-backlash leadscrews, `48V ER11` spindle) and automated 3-sheet A3 `PDF` / `1:1 DXF` drawings. | `STM32F4` `KiCad` `Build123d` `OpenCASCADE` `DXF / STEP` | [Repo](https://github.com/btdelen/stm32-cnc-mainboard) |

---

### Technical Stack

| Domain | Technologies & Tools |
| :--- | :--- |
| **Embedded & Firmware** | ![C](https://img.shields.io/badge/C-334155?style=flat-square&logo=c&logoColor=E2E8F0) ![C++](https://img.shields.io/badge/C%2B%2B-334155?style=flat-square&logo=cplusplus&logoColor=E2E8F0) ![STM32](https://img.shields.io/badge/STM32_F1%20%C2%B7%20F4%20%C2%B7%20G4-334155?style=flat-square&logo=stmicroelectronics&logoColor=E2E8F0) ![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE_%C2%B7_HAL-475569?style=flat-square) ![Arduino](https://img.shields.io/badge/Arduino-334155?style=flat-square&logo=arduino&logoColor=E2E8F0) ![ESP8266](https://img.shields.io/badge/ESP8266-334155?style=flat-square&logo=espressif&logoColor=E2E8F0) ![UART PWM ADC](https://img.shields.io/badge/UART_%C2%B7_PWM_%C2%B7_ADC-475569?style=flat-square) |
| **Hardware & Power Electronics** | ![KiCad](https://img.shields.io/badge/KiCad_9-334155?style=flat-square&logo=kicad&logoColor=E2E8F0) ![PCB Layout](https://img.shields.io/badge/PCB_Layout_%C2%B7_Gerber_%C2%B7_BOM-475569?style=flat-square) ![BLDC FOC](https://img.shields.io/badge/3--Phase_BLDC_%C2%B7_FOC-475569?style=flat-square) ![CNC Control](https://img.shields.io/badge/CNC_Motion_Control-475569?style=flat-square) ![Opto-Isolation](https://img.shields.io/badge/Opto--Isolated_I%2FO-475569?style=flat-square) |
| **AI, Vision & Robotics** | ![Python](https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=E2E8F0) ![OpenCV](https://img.shields.io/badge/OpenCV-334155?style=flat-square&logo=opencv&logoColor=E2E8F0) ![YOLOv8](https://img.shields.io/badge/YOLOv8-475569?style=flat-square) ![Gemini](https://img.shields.io/badge/Google_Gemini_API-334155?style=flat-square&logo=googlegemini&logoColor=E2E8F0) ![PID](https://img.shields.io/badge/Discrete_PID_Control-475569?style=flat-square) ![Kinematics](https://img.shields.io/badge/4--DOF_%C2%B7_6--DOF_Kinematics-475569?style=flat-square) |
| **Mechanical & Parametric CAD** | ![Build123d](https://img.shields.io/badge/Build123d_%C2%B7_OpenCASCADE-475569?style=flat-square) ![AutoCAD](https://img.shields.io/badge/AutoCAD-334155?style=flat-square&logo=autodesk&logoColor=E2E8F0) ![CAD Drawings](https://img.shields.io/badge/STEP_%C2%B7_STL_%C2%B7_1:1_DXF-475569?style=flat-square) ![3D Printing](https://img.shields.io/badge/FDM_3D_Printing-475569?style=flat-square) |
| **Mobile, Web & Workflow** | ![Swift](https://img.shields.io/badge/Swift-334155?style=flat-square&logo=swift&logoColor=E2E8F0) ![Xcode](https://img.shields.io/badge/Xcode_%C2%B7_iOS-334155?style=flat-square&logo=xcode&logoColor=E2E8F0) ![HTML5](https://img.shields.io/badge/HTML5-334155?style=flat-square&logo=html5&logoColor=E2E8F0) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-334155?style=flat-square&logo=githubpages&logoColor=E2E8F0) ![Git](https://img.shields.io/badge/Git-334155?style=flat-square&logo=git&logoColor=E2E8F0) |

---

### Current Focus

- **TÜBİTAK 2209-A Robotics R&D:** Developing the 6-DOF voice-controlled, AI-assisted, vision-guided robotic arm architecture.
- **iOS & Embedded Integration:** Building native **iOS applications** with **Swift & Xcode** and designing reliable real-time communication layers between mobile apps and embedded hardware.
- **Embedded Systems Depth:** Advancing into **RTOS (FreeRTOS)**, **Raspberry Pi / Embedded Linux**, and industrial communication protocols (**I2C, SPI, CAN**).

---

### GitHub Analytics

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=btdelen&show_icons=true&hide_border=false&bg_color=1E232B&title_color=F1F5F9&text_color=CBD5E1&icon_color=94A3B8&border_color=334155&border_radius=8" alt="btdelen GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=btdelen&layout=compact&hide_border=false&bg_color=1E232B&title_color=F1F5F9&text_color=CBD5E1&border_color=334155&border_radius=8" alt="btdelen Top Languages" />
  <br />
  <img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=btdelen&background=1E232B&border=334155&stroke=334155&ring=94A3B8&fire=E2E8F0&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=94A3B8&sideLabels=94A3B8&dates=64748B&border_radius=8" alt="btdelen GitHub Streak" />
</div>

---

<div align="center">
  <sub>Explore full project write-ups and portfolio at <a href="https://btdelen.github.io"><b>btdelen.github.io</b></a> · Reach out via <a href="https://linkedin.com/in/btdelen"><b>LinkedIn</b></a> or <a href="mailto:toprakdelen@gmail.com"><b>Email</b></a></sub>
</div>
