# Smart Robot

A Raspberry Pi robot that looks for people with its camera. When it sees a person, the motor runs. When nobody is there, the motor stops.

![How the robot works](docs/how-it-works.png)

This is a fork of [abdelrhmanmahdY/smart_robot](https://github.com/abdelrhmanmahdY/smart_robot).

## What it does

- Reads live video from the Raspberry Pi camera
- Finds people in each picture with a YOLO model
- Runs or stops the motor
- Shows the video with a box around each person, and the speed in FPS

## What you need

- A Raspberry Pi with Raspberry Pi OS and a screen
- A Raspberry Pi camera
- A DC motor with a motor driver and its own power supply

## Wiring

The pin numbers are BCM numbers. You can change them in `config.py`.

| Pin | Name in `config.py` | Job |
|---|---|---|
| GPIO 21 | `motor1_en4` | Motor 1 forward |
| GPIO 20 | `motor1_en3` | Motor 1 backward |
| GPIO 16 | `motor2_en2` | Motor 2 forward |
| GPIO 12 | `motor2_en1` | Motor 2 backward |

`main.py` uses motor 1 only. The pins of motor 2 are written in `config.py` but not used yet.

## How to run

On the Raspberry Pi:

```bash
sudo apt install python3-picamera2 python3-gpiozero
git clone https://github.com/Mohamed-Ahmed-SWE/smart-robot.git
cd smart-robot
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

The first run downloads the YOLO model, so it needs the internet. Press `q` in the video window to stop.

To test the camera and the model without the motor:

```bash
python objectdetection.py
```

## Files

| File | Job |
|---|---|
| `main.py` | The robot: camera, model and motor together |
| `motor.py` | Move and stop the motor |
| `config.py` | The pin numbers |
| `objectdetection.py` | Camera and model only, finds all kinds of objects |

## Team

- Abdelrahman Mahdy
- Mohamed Ahmed

## My part

I am Mohamed Ahmed. I made the mobile page that controls the robot, with Flutter and Dart. The app is not in this repository.

## What I fixed in this fork

- **Motor pins:** the two directions of the motor used the same pin, so the robot could not start. Now each direction has its own pin.
- **Stopping:** the motor now stops when you close the program.
- **Setup:** added `requirements.txt`, the wiring table and the steps to run the robot.

I tested the fixes with simulated hardware, not on the real robot.

## License

[MIT](LICENSE)
