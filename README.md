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

Open the sketch in the Arduino IDE, pick your board and port, and upload.

## Requirements

- An Arduino Uno (or compatible), the Arduino IDE, and the parts and wiring listed in each branch's `.csv` or `.pdf`.
- The Servo project also needs the Servo library, which comes with the Arduino IDE.

All sketches compile for the Arduino Uno with `arduino-cli` (core `arduino:avr` 1.8.8). On the RC car branch, `Sketch2.ino` needs its curly quotes in the `case` labels replaced with straight quotes first.

## License

Apache-2.0. See `LICENSE`.
