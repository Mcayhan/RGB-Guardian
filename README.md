# RGB-Guardian: STM32 & Addressable LED-Based Reflex Game

This project is a hardware-based speed and focus game developed using an **STM32 microcontroller** and **addressable RGB LED strips (WS2812B)** designed to test the player's reflex speed.

<img width="400" height="400" alt="rgb_guardian" src="https://github.com/user-attachments/assets/5db82e86-c319-47c8-86d4-545fb5afcc21" />



## 🕹️ Gameplay & Rules
* The light travels rapidly along the LED strip. The goal is to catch the light exactly when it hits the designated target LED by pressing the correct button combination.
* With every successful hit, the speed of the moving light increases, pushing the limits of your reaction time.
* Pressing the button at the wrong time or missing the target entirely results in losing a life.

## 🛠️ Hardware Components
* **Microcontroller:** STM32 (ARM Cortex-M)
* **Light Source:** WS2812B / Neopixel Addressable RGB LED Strip
* **Control & Power:** Pushbuttons, Breadboard Power Module
* **Connections:** Soldered connections and jumper wires

## 💻 Tech Stack & Embedded Protocols
* **Language:** C
* **IDE / Configuration:** STM32CubeIDE & STM32CubeMX
* **Peripherals & Protocols:** Timing-critical PWM with DMA configuration for driving the addressable LEDs smoothly without blocking the CPU.

## 🚀 Cloning & Getting Started
To import this project into your own workspace:
1. Clone the repository to your local machine:
   ```bash
   git clone [https://github.com/Mcayhan/RGB-Guardian.git](https://github.com/Mcayhan/RGB-Guardian.git)

  Open the .ioc file using STM32CubeMX to view the pin configuration, peripheral setup, and clock tree.
  Generate the code or build the project directly in your preferred IDE.
