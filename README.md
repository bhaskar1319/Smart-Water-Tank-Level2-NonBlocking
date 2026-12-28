# Smart-Water-Tank-Level2-NonBlocking
This project monitors the water level using an HC-SR04 ultrasonic sensor and Arduino UNO. A buzzer alerts the user when the tank reaches its maximum water level.
Smart Water Tank Overflow Prevention System – Level 2

Project Description

This project monitors the water level using an HC-SR04 ultrasonic sensor and Arduino UNO. A buzzer alerts the user when the tank reaches its maximum water level.

Level 2 Improvements

The program uses non-blocking timing with "millis()" and an external interrupt.

Two Independent Tasks

1. LED blinking – every 200 milliseconds.
2. Ultrasonic sensor reading – every 500 milliseconds.

Components

- Arduino UNO
- HC-SR04 ultrasonic sensor
- Buzzer
- LED
- 220-ohm resistor
- Jumper wires

Pin Connections

Component| Arduino Pin
Sensor TRIG| D9
Sensor ECHO| D2
Sensor VCC| 5V
Sensor GND| GND
Buzzer (+)| D6
Buzzer (-)| GND
LED (+)| D7 through 220Ω
LED (-)| GND

Why Non-Blocking Code?

The previous version used delay(), which stopped the Arduino from performing other tasks while waiting.

The new version uses millis() to schedule tasks independently. An external interrupt measures the ultrasonic echo pulse without using pulseIn().

This improves responsiveness and allows multiple tasks to run efficiently.

Expected Outcome

- LED blinks continuously.
- Sensor measures water distance every 500 ms.
- Buzzer activates when water distance is 10 cm or less.
- No delay() or blocking pulseIn() in the main loop.

Simulation

Run the project using https://wokwi.com/

Author

Embedded Systems & IoT – Level 2 Assignment
