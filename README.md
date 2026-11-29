# Arduino Uno – Two LEDs and Two Push Buttons

## Project Overview
This project demonstrates how to use an Arduino Uno to control two LEDs independently using two push buttons.

Each button controls one LED:
- Press once: LED turns ON.
- Press again: LED turns OFF.

The project was designed and tested using the Wokwi online simulator.

## Components Used
- Arduino Uno
- Breadboard
- 2 LEDs (Red and Green)
- 2 Push Buttons
- 2 × 100Ω Resistors
- Jumper Wires

## Circuit Connections

| Component | Arduino Pin |
|---|---|
| Red LED | Pin 10 |
| Green LED | Pin 7 |
| Red LED Button | Pin 9 |
| Green LED Button | Pin 8 |

**Connections:**
- Each LED anode (long leg) connects to its Arduino pin through a resistor.
- Each LED cathode (short leg) connects to GND.
- One terminal of each push button connects to GND; the other connects to its assigned input pin.

## Development Procedure
1. Open [Wokwi](https://wokwi.com/) using Google Chrome.
2. Create a new Arduino Uno project.
3. Add the breadboard, two LEDs, two push buttons, and resistors.
4. Arrange the components and connect them to the Arduino.
5. Write the Arduino code.
6. Run the simulation and test both buttons.

## Arduino Code

```cpp
const int redLED = 10;
const int greenLED = 7;
const int redButton = 9;
const int greenButton = 8;

bool redState = LOW;
bool greenState = LOW;

bool lastRedButton = HIGH;
bool lastGreenButton = HIGH;

unsigned long lastRedTime = 0;
unsigned long lastGreenTime = 0;

const unsigned long debounceDelay = 50;

void setup() {
  pinMode(redLED, OUTPUT);
  pinMode(greenLED, OUTPUT);

  pinMode(redButton, INPUT_PULLUP);
  pinMode(greenButton, INPUT_PULLUP);
}

void loop() {
  bool redReading = digitalRead(redButton);
  bool greenReading = digitalRead(greenButton);

  if (redReading == LOW && lastRedButton == HIGH &&
      millis() - lastRedTime > debounceDelay) {
    redState = !redState;
    digitalWrite(redLED, redState);
    lastRedTime = millis();
  }

  if (greenReading == LOW && lastGreenButton == HIGH &&
      millis() - lastGreenTime > debounceDelay) {
    greenState = !greenState;
    digitalWrite(greenLED, greenState);
    lastGreenTime = millis();
  }

  lastRedButton = redReading;
  lastGreenButton = greenReading;
}
```

## Expected Results

| Action | Result |
|---|---|
| Press red button | Red LED turns ON |
| Press red button again | Red LED turns OFF |
| Press green button | Green LED turns ON |
| Press green button again | Green LED turns OFF |

Both LEDs operate independently.

## What I Learned
- Arduino programming
- Digital input and output
- LED and push button interfacing
- Boolean logic and toggle operations
- Basic circuit design and simulation

## Project Information
- **Developer:** Ismail Ridwan
- **Field:** Mechatronics Engineering
- **Microcontroller:** Arduino Uno
- **Language:** C++ (Arduino)
- **Simulator:** [Wokwi](https://wokwi.com/)

---

*Learning, Building, Innovating.*
