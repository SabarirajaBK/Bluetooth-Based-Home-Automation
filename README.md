# Bluetooth-Based-Home-Automation
Home automation simulation using Arduino UNO and serial communication

Bluetooth-Based-Home-Automation/
│
├── README.md
│
├── Code/
│   └── home_automation.ino
│
├── Circuit_Diagram/
│   └── circuit.png
│
└── Screenshots/
    ├── circuit_setup.png
    └── simulation_output.png


# Bluetooth-Based Home Automation System

## Project Overview
This project demonstrates a home automation system using Arduino UNO. It uses serial communication commands to control multiple outputs.

## Objectives
- Understand Arduino programming.
- Learn UART/serial communication.
- Control multiple outputs using commands.
- Understand basic embedded system operations.

## Components Used
- Arduino UNO
- 2 LEDs
- 2 × 220Ω Resistors
- Wokwi Simulator

## Working Principle
The Arduino receives commands through the Serial Monitor and controls the LEDs according to the received character.

## Command Table

| Command | Function |
|---|---|
| A | Light ON |
| B | Light OFF |
| C | Fan ON |
| D | Fan OFF |

## Technologies
- Embedded C
- Arduino IDE
- Wokwi Simulator
- Serial Communication

## Simulation
Wokwi simulation: https://wokwi.com/projects/483016958883769345

## Learning Outcomes
- Arduino digital output control
- Serial communication
- Conditional statements
- Embedded programming

## Future Improvements
- Integrate an HC-05 Bluetooth module.
- Add additional controlled outputs.
- Develop a smartphone control interface.

## Author
SABARIRAJA B K
