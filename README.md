# Robotics

Arduino projects from a robotics training course. Each project lives on its own branch.

## Projects

| Branch | Project |
| --- | --- |
| `4-Leds-connected-to-Ultrasonic` | Four LEDs controlled by an ultrasonic distance sensor |
| `4-simple-sketches-for-RC-car` | Four sketches for an RC car: a Bluetooth/serial-controlled car (F, B, R, L, S commands), a line follower and an obstacle avoider |
| `Arduino-code-that-play-Beethoven-Sonata` | Plays a melody (the Moonlight Sonata, according to the sketch's comments) on a piezo element on pin 5 |
| `Controlling-RGB-colors-by-potentiometer` | Controlling an RGB LED with three potentiometers, plus a 7-segment sketch |
| `Exchange-brightness-by-Two-LEDs-using-potentiometer` | Changing the brightness of two LEDs with a potentiometer (this branch also contains a copy of the Beethoven sketch) |
| `Servo-Motor-control-using-a-potentiometer` | Turning a servo motor with a potentiometer |
| `Traffic-Light-System` | A traffic light system |

## Use a project

```bash
git clone https://github.com/ZeroMaster9/Robotics.git
cd Robotics
git checkout Traffic-Light-System
```

Open the sketch in the Arduino IDE, pick your board and port, and upload. The projects need the real hardware (an Arduino, the parts listed in each branch's `.csv` or `.pdf`, and wiring). The Servo project needs the Servo library, which comes with the Arduino IDE.

## Tested

There is no Arduino hardware here, so nothing was run on a board. What was checked is that each sketch compiles for an Arduino Uno with `arduino-cli` (core `arduino:avr` 1.8.8):

- Compiles: `4_leds1.ino`, RC car `Sketch1`, `sketch3`, `sketch4`, the Beethoven sketch, both RGB-branch sketches, the brightness sketch, the Servo sketch (with the Servo library) and the traffic light sketch.
- RC car `Sketch2.ino` did not compile because it used curly quotes in `case` labels. A pull request into the `4-simple-sketches-for-RC-car` branch fixes that and the fixed file compiles.

Compiling shows the code is valid. It does not show the circuits or behavior are right.

## License

Apache-2.0. See `LICENSE`.
