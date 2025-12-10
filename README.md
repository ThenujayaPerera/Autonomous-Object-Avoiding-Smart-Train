📝 Project Overview

TrackSafe automates a model train by combining sensor feedback, motor control, and ESP-NOW wireless communication between two ESP32 microcontrollers:

ESP32 #1: Controls the train’s motors, detects obstacles via ultrasonic sensors, monitors stations with an IR sensor, and displays the station number on an OLED.

ESP32 #2: Controls a gate/servo at the station, counts humans entering/exiting using two IR sensors, and sends the count back to ESP32 #1 to control LED indicators.

The train automatically stops at stations, prevents collisions, and can monitor or control boarding based on human count.

⭐ Key Features

Automatic Station Stop: Stops the train at pre-defined stations.

Obstacle Avoidance: Stops train when obstacles are detected on the track via ultrasonic sensor.

Human Counting: Two IR sensors increment or decrement the count of people boarding/exiting.

Servo Gate Control: Opens/closes a servo gate for safe boarding.

ESP-NOW Communication: Wireless communication between ESP32 devices for data transfer.

OLED Display: Displays the current station number on the train.

LED Indicator: LED lights on/off based on human count (e.g., turns off if count exceeds limit).

🛠 Technologies Used

Hardware:

ESP32 Microcontrollers (x2)

Ultrasonic Distance Sensor

IR Sensors (x2)

DC Motors + L298N Motor Driver

Servo Motor

OLED Display (128x64)

LEDs and basic wiring

Software / Firmware:

Arduino IDE (C/C++)

ESP-NOW for wireless communication

📦 Project Structure
/TrackSafe-Smart-Train
│── /ESP32_Train
│   └── train.ino           # Main train control code
│── /ESP32_Station
│   └── station.ino         # Servo gate & human counting
│── /README.md

⚙️ Setup Instructions
1️⃣ Hardware Setup

Train (ESP32 #1):

Connect motors to L298N driver.

Connect ultrasonic sensor to detect obstacles.

Connect IR sensor to detect station arrival.

Connect OLED to I2C pins.

Station (ESP32 #2):

Connect IR sensors to count humans.

Connect servo motor to gate.

Connect LED to indicate allowed boarding.

2️⃣ Firmware Upload

Open train.ino and station.ino in Arduino IDE.

Install libraries: Adafruit_SSD1306, Adafruit_GFX, ESP32Servo.

Set MAC addresses of ESP32 devices in the code.

Upload firmware to each ESP32 device.

3️⃣ How It Works

Train Movement: The train moves continuously unless stopped by:

Ultrasonic sensor detecting obstacle.

IR sensor detecting station arrival.

Station Process:

ESP32 #1 sends "START" message via ESP-NOW when the train reaches a station.

ESP32 #2 opens servo gate.

Human count is tracked by two IR sensors (increment/decrement).

Gate closes after a delay, and human count is sent back to ESP32 #1.

LED Indicator:

LED on ESP32 #1 turns ON/OFF based on human count received from ESP32 #2.

📊 Sensor & Control Logic

Ultrasonic Sensor: Detect obstacles < 20 cm → Stop train.

IR Sensor (Station): Detect station arrival → Trigger human counting.

IR Sensors (Human Count): Track humans entering/exiting → Update counter.

Servo Gate: Opens when train arrives, closes after 5 seconds.

LED Control: Turns OFF if human count exceeds safe limit.

🎯 Use Cases

Model railway automation

Educational demonstration of IoT and embedded systems

Safety automation for transport systems

Robotics and sensor integration projects

🧑‍💻 Contribution

Train motor control & obstacle detection (ESP32 #1)

Station servo gate & human counting (ESP32 #2)

ESP-NOW communication setup

OLED and LED interface
