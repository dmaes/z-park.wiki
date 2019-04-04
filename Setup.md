*All referenced files without links (like '`logo.png`'), are files from the repo.*

# IBM IoT Cloud/Node-RED
*We used the Node-RED instance provided by IBM in their ['Internet of Things Platform Starter'-kit](https://cloud.ibm.com/catalog/starters/internet-of-things-platform-starter)*
* Import `node-red/flows.json`
* Define the necessary devices

# Arduino
## Hardware
* 1 Arduino ESP-8266
* 2 Multi coloured leds
* A lot of jumper cables
* 2 Ultrasonic Sonar Distance Sensors

## Software dependencies
* libraries for the ESP8266 board
* PubSubClient

## Setting up
1. Connect all wires and accessoires. [`circuits/arduino.png`](https://github.com/dmaes/z-park/raw/master/circuits/arduino.png) can be a guide, but does not comply with our code (we did not find the right board for our picture). You might need to adapt the code, to the pins used. We also used a RaspberryPi to deliver the needed power.
2. Install `arduino/arduino.ino` on your Arduino (change connection details according to your setup)

# Raspberry Pi
## Hardware
* RaspberryPi model B2
* Stepper motor 
* Button

## Software Dependencies
* python3 (including default rpi modules), should be available by default in Raspbian
* selenium ```# pip3 install selenium```
* chromedriver (download a working one from [https://github.com/electron/releases](https://github.com/electron/releases). [chromedriver v3.1.8](https://github.com/electron/electron/releases/download/v3.1.8/chromedriver-v3.1.8-linux-armv7l.zip) works for us).

## Setting up
1. Connect button and stepper motor to Pi as shown in [`circuits/rpi.png`](https://github.com/dmaes/z-park/raw/master/circuits/rpi.png)
2. Make sure your pi can display a GUI (use a screen, X over SSH, VNC, ...)

# Usage
Follow the [Usage](https://github.com/dmaes/z-park/wiki/Usage) wiki-page.