# 🤖⚽ My Wireless RoboSoccer Bot!

<div align="center">
  <img src="https://media.giphy.com/media/2FazbAjC4qX3oH6yQ/giphy.gif" alt="Robot Soccer Animation" width="400"/>
  
  
</div>
<br>

[![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)](https://github.com/yourusername/robosoccer)
[![Powered by ESP32](https://img.shields.io/badge/Powered_by-ESP32-blue?style=for-the-badge&logo=espressif)](https://www.espressif.com/)
[![Built with VS Code & PlatformIO](https://img.shields.io/badge/Built_with-VS_Code_%2B_PlatformIO-orange?style=for-the-badge&logo=visual-studio-code)](https://platformio.org/)

Hey everyone! 👋 Welcome to my RoboSoccer project repo. 

I built this nimble little robot from scratch because I absolutely love football, and honestly, combining that with embedded systems and 3D printing is just a blast. It’s designed to be agile, responsive, and robust enough to handle the chaotic bumps and crashes of a real robot soccer match. 

The brain of the operation is an ESP32, and it's driven entirely over Bluetooth. Let's dive into how it works! 🚀

---

## ✨ What makes this bot special?

*   🎮 **Total Wireless Control:** Driven over Bluetooth using the ESP32. It’s super low-latency, so whether you're using a smartphone or a custom gamepad, it reacts instantly.
*   🧲 **Curved Ball-Handling:** I designed a custom front-end curve right into the 3D-printed chassis. It cradles the ball perfectly for dribbling and aggressive pushes without losing control.
*   🏎️ **Differential Steering:** It can turn on a dime (zero-radius pivots!) which is essential when dodging defenders.
*   ⚙️ **3-Gear Transmission (Software):** Programmed with a 3-gear PWM speed control. Need precision? Drop into gear 1. Need to sprint across the field? Kick it into gear 3 (100% duty cycle).
*   🛠️ **Custom 3D-Printed Armor:** The chassis is lightweight but tough enough to protect the electronics during high-speed collisions.

---

## 🧰 The Hardware Inside

Here’s the parts list if you want to build your own:

| Component | What it does |
| :--- | :--- |
| **🧠 ESP32 Dev Board** | The brain! Handles the logic, Bluetooth, and PWM signals. |
| **⚡ L298N Motor Driver** | The brawn! Dual H-Bridge module to push heavy current to the motors. |
| **⚙️ 2x TT Gear Motors** | Yellow TT motors fitted with high-friction rubber tires for maximum turf grip. |
| **🔋 Dual 18650 Li-ion Batteries** | Wired in series (~7.4V) for plenty of juice and long match times. |
| **🏗️ Custom Chassis** | 3D printed body, battery holders, switch mounts, and standoffs. |

---

## 🔌 Wiring It Up (No Magic, Just Physics)

Keeping the center of gravity low is key, so the heavy batteries and L298N sit at the very bottom of the chassis. Here's how they talk to each other:

### Power Routing 🔋
1.  The **Dual 18650s** connect directly to the `12V` and `GND` inputs on the **L298N**.
2.  The ESP32 sips power safely from the L298N’s `5V` output (make sure your grounds are shared!). 

### Motor Logic 🧠
*   **Left Motor:** Hooked up to `OUT1` and `OUT2`.
*   **Right Motor:** Hooked up to `OUT3` and `OUT4`.
*   **Control Pins:** 
    *   `ENA` & `ENB` go to PWM-capable GPIOs on the ESP32 (this is how we get our 3-gear speed control!).
    *   `IN1` through `IN4` connect to standard digital pins to control the rotation direction for our differential drive.

---

## 💻 The Code (C++)

I wrote the firmware in C++, and you can compile it using **Arduino IDE** or **Visual Studio Code with PlatformIO** (my personal favorite). 

The logic basically boils down to this loop:
1.  **Listen:** Grab the incoming Bluetooth Serial packet.
2.  **Translate:** Map the incoming command to a speed gear (e.g., `Gear 2 = 80% duty cycle`).
3.  **Execute:** Drive the L298N pins. 
    *   *Forward:* Both motors push ahead.
    *   *Pivot Left:* Right motor forward, left motor reverse. 🔄

---

## 🛠️ How to Build & Play

1.  **Print & Assemble:** Grab the STL files from the `/3d_models` folder. Mount the motors, drop in the L298N and ESP32, and secure your batteries.
2.  **Flash the Firmware:** Open up the project in VS Code/PlatformIO, connect your ESP32, and hit upload.
3.  **Connect:** Power up the bot, pair your phone's Bluetooth terminal/controller app, and hit the pitch! ⚽

---

<p align="center">
  <i>If you build one, let me know! I'm always looking for a good match. 🏆</i>
