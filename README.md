<h1 align="center">Roy Eid</h1>

<p align="center"><b>Embedded firmware in C and C++ on STM32 and ESP32. Full-stack web apps with React and Node.js.</b></p>

<p align="center">
  <a href="https://linkedin.com/in/royeid02"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTExNiAzSDEyYTguOTEgOC45MSAwIDAwLTkgOC44djEwNC40MmE4LjkxIDguOTEgMCAwMDkgOC43OGgxMDRhOC45MyA4LjkzIDAgMDA5LTguODFWMTEuNzdBOC45MyA4LjkzIDAgMDAxMTYgM3pNMzkuMTcgMTA3SDIxLjA2VjQ4LjczaDE4LjExem0tOS02Ni4yMWExMC41IDEwLjUgMCAxMTEwLjQ5LTEwLjUgMTAuNSAxMC41IDAgMDEtMTAuNTQgMTAuNDh6TTEwNyAxMDdIODguODlWNzguNjVjMC02Ljc1LS4xMi0xNS40NC05LjQxLTE1LjQ0cy0xMC44NyA3LjM2LTEwLjg3IDE1VjEwN0g1MC41M1Y0OC43M2gxNy4zNnY4aC4yNGMyLjQyLTQuNTggOC4zMi05LjQxIDE3LjEzLTkuNDFDMTAzLjYgNDcuMjggMTA3IDU5LjM1IDEwNyA3NXoiLz48L3N2Zz4%3D" alt="LinkedIn"></a>
  <a href="mailto:roy.eid02@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

## About me

- Master's student in Computer and Communications Engineering at the Lebanese International University (LIU), Beirut, Lebanon, since October 2026.
- BSc in Computer Engineering, LIU, 2023 to 2026.
- My goal is to work as a firmware engineer. Start with MachineGuard below.

## Featured projects

### MachineGuard

Protects a DC motor: it watches vibration, current, voltage and temperature, and stops the motor when a value is critical or a sensor is lost.

- Runs on the dual-core STM32H755 (NUCLEO-H755ZI-Q). The Cortex-M4 reads the sensors. The Cortex-M7 runs a state machine and controls the motor.
- FreeRTOS on both cores. The cores exchange data through shared memory.
- Team project of 3 students, still in development.

**Tech:** C, FreeRTOS, STM32 HAL, I2C, UART, ADC, PWM<br>
**Link:** [Repository](https://github.com/RoyEid/MachineGuard)

<img src="https://raw.githubusercontent.com/RoyEid/MachineGuard/main/docs/machineguard-prototype.jpg" width="480" alt="MachineGuard prototype: the NUCLEO board with the motor, sensors, OLED display and LEDs on two breadboards">

### IoT Smart Water Pump Management System

Fills the upper water tank automatically from the lower tank, with a live web dashboard.

- ESP32-S3 firmware in C++ reads the water level of both tanks, the water flow and the power source.
- The firmware stops the pump before the upper tank overflows or the pump runs dry.
- BSc senior project, team of 2 students.

**Tech:** ESP32-S3, C++, React, Node.js, Express, MongoDB, Socket.IO<br>
**Link:** [Repository](https://github.com/RoyEid/smart-water-management)

### TaskFlow Pro

Project management and client portal for a team and its clients.

- Kanban board, real-time team chat, client approvals and PDF export.
- 4 user roles, and login with Google or GitHub.

**Tech:** React, Tailwind CSS, Node.js, Express, MongoDB, Socket.IO, Docker<br>
**Links:** [Live demo](https://task-flow-pro-project-management-cl.vercel.app) · [Repository](https://github.com/RoyEid/taskflow-pro-saas)

### MediCare

Doctor appointment booking with 3 roles: patient, doctor and admin.

- Patients book 30-minute slots. Doctors approve, reject or reschedule them.
- Email verification for new accounts, and charts for the admin.

**Tech:** React, Tailwind CSS, Node.js, Express, MongoDB, JWT<br>
**Links:** [Live demo](https://doctor-appointment-mern-nu.vercel.app) · [Repository](https://github.com/RoyEid/doctor-appointment-mern)

## More projects

[eCommerce](https://github.com/RoyEid/eCommerce) (PHP, MySQL) · [Airline Management System](https://github.com/RoyEid/Airline-Management-System) (Java, MySQL)

## Skills

**Embedded**<br>
<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
<img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32">
<img src="https://img.shields.io/badge/FreeRTOS-2E8B57?style=flat-square" alt="FreeRTOS">
<img src="https://img.shields.io/badge/ESP32_(C%2B%2B)-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32 (C++)">
<img src="https://img.shields.io/badge/I2C-555555?style=flat-square" alt="I2C">
<img src="https://img.shields.io/badge/UART-555555?style=flat-square" alt="UART">
<img src="https://img.shields.io/badge/ADC-555555?style=flat-square" alt="ADC">
<img src="https://img.shields.io/badge/PWM-555555?style=flat-square" alt="PWM">
<img src="https://img.shields.io/badge/STM32CubeIDE-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32CubeIDE">

**Web**<br>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap">
<img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML">
<img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS">
<img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO">

**Other**<br>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
<img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render">

## Working on now

- Testing the MachineGuard protections on the real board.
- Learning more about FreeRTOS and dual-core programming.
