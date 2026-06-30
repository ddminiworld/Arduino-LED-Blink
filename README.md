# Arduino LED Blink

A simple Arduino project that demonstrates the fundamentals of digital output control using the built-in LED available on most Arduino development boards.

This example continuously turns the onboard LED ON for one second and OFF for one second, creating a blinking effect. It is one of the most common introductory projects for learning Arduino programming and embedded systems development.

## Features

* Uses the onboard LED (`LED_BUILTIN`)
* Demonstrates Arduino `setup()` and `loop()` functions
* Simple and beginner-friendly example
* Compatible with most Arduino boards
* Ideal for learning digital output operations

## Hardware Requirements

* Arduino Uno / Mega / Nano / Leonardo / MKR Series (or compatible board)
* USB cable
* Arduino IDE

## Software Requirements

* Arduino IDE 2.x or later
* Arduino Board Package installed for your target board

## Project Structure

```text
Arduino-LED-Blink/
│
├── Blink.ino
└── README.md
```

## How It Works

1. The built-in LED pin is configured as an OUTPUT in the `setup()` function.
2. The LED is turned ON using `digitalWrite(LED_BUILTIN, HIGH)`.
3. The program waits for 1000 milliseconds (1 second).
4. The LED is turned OFF using `digitalWrite(LED_BUILTIN, LOW)`.
5. The program waits another second and repeats indefinitely.

## Uploading the Code

1. Open the Arduino IDE.
2. Connect your Arduino board to the computer.
3. Open the `Blink.ino` file.
4. Select the correct board from **Tools → Board**.
5. Select the correct COM port from **Tools → Port**.
6. Click **Upload**.
7. Observe the onboard LED blinking every second.

## Code Overview

```cpp
pinMode(LED_BUILTIN, OUTPUT);
digitalWrite(LED_BUILTIN, HIGH);
delay(1000);
digitalWrite(LED_BUILTIN, LOW);
delay(1000);
```

These statements configure the LED pin as an output and toggle its state with a one-second delay.

## Learning Outcomes

* Understanding Arduino program structure
* Working with digital output pins
* Using `pinMode()`
* Using `digitalWrite()`
* Understanding timing with `delay()`

## License

This project is released under the MIT License. Feel free to use, modify, and distribute it for educational and personal projects.

## Author

**Manu Augustine, M.Tech**
Project Manager – Embedded Systems
Embedded Systems | IoT | Robotics | AI & ML Training

---

⭐ If you find this project useful, consider giving it a star on GitHub.
