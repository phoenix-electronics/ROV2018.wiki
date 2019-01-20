These steps describe how to replicate the setup we used for the competition.
You'll probably need to adapt them a bit to suit your own needs.

Before you start, make sure you have:
- A joystick
- A computer for your server
- A computer for your client
- An Arduino-compatible board for your motor controller
- Snacks

# Server

You can use pretty much any computer as your server. We used an Intel® NUC
because it was small and we had one on hand.

## Preparation

First, install the dependencies. The server requires:
- Python 3 (tested on 3.5/3.6, but earlier versions may work as well)
- Gstreamer 1.x 'base' and 'good' plugins
- GStreamer 1.x tools
- Pygame

On Ubuntu 18.04, you can install these dependencies as follows:
```sh
$ sudo apt install python3 python3-pip
$ sudo apt install gstreamer1.0-plugins-base gstreamer1.0-plugins-good
$ sudo apt install gstreamer1.0-tools
$ sudo pip3 install pygame
```

Next, download the code. If you have `git` installed, you can do this by cloning
the repository:
```sh
$ git clone https://github.com/phoenix-electronics/ROV2018.git
$ cd ROV2018
```

## Basic Configuration

Now you're ready to configure the server. Open `server.sh` in your favorite
editor and change the options there to match your setup:
```sh
$ vim server.sh
```

## Joystick Configuration

To map the controls to your joystick, edit `server/motor_vectoring.py`.

To change how joystick button events are handled, edit `server/server.py`.

## Camera Configuration

If you want to modify the GStreamer decoding pipeline, edit `server.sh`.

## Running

Once you're done configuring the server, you should be ready to go. To start the
server, run `server.sh`:
```sh
$ ./server.sh
```

If all goes well, a blank window should pop up. Close it to shut down the
server.

If not, double-check your steps and then proceed to
[Troubleshooting](#troubleshooting).

# Client

You can use pretty much any computer as your client. We used a Raspberry Pi
because it was relatively cheap and small enough to fit in our hydrotube.

## Preparation

First, install the dependencies. The client requires:
- Python 3 (tested on 3.5/3.6, but earlier versions may work as well)
- GStreamer 1.x 'base' and 'good' plugins
- PyGObject
- pySerial
- psutil

On Raspbian Stretch Lite, you can install these dependencies as follows:
```
$ sudo apt install python3 python3-pip python3-gi
$ sudo apt install gstreamer1.0-plugins-base gstreamer1.0-plugins-good
$ sudo pip3 install pyserial psutil
```

Next, download the code. If you have `git` installed, you can do this by cloning
the repository:
```sh
$ git clone https://github.com/phoenix-electronics/ROV2018.git
$ cd ROV2018
```

## Basic Configuration

Now you're ready to configure the client. Open `client.sh` in your favorite
editor and change the options there to match your setup:
```sh
$ vim client.sh
```

## Camera Configuration

To configure your cameras, open `client/__main__.py` and edit the line with
`camera_stream_settings`.

For example, if you have two cameras on `/dev/video0` and `/dev/video1` that can
send video at 720p@30fps and 480p@15fps respectively, then you should have:
```python
# Initialize the camera streams
camera_stream_settings = [
    ('/dev/video0', (1280, 720), 30),
    ('/dev/video1', (640, 480), 15),
]
```

You can check the available video modes of your cameras with `v4l2-ctl`:
```
$ v4l2-ctl --list-devices
$ v4l2-ctl --list-formats-ext
```

You may wish to set [udev rules][1] to ensure that your cameras are assigned the
same names across reboots.

If you want to modify the GStreamer encoding pipeline, edit
`client/camera_stream.sh`.

[1]: https://wiki.debian.org/udev

## Running

Once you're done, you should be ready to start the client:
```sh
$ ./client.sh
```

If all goes well, the client should connect to the server and you should be able
to see the video output on the server.

If not, double-check your steps and then proceed to
[Troubleshooting](#troubleshooting).

# Motor Controller

These instructions assume that you are using an Arduino-compatible board to
talk to your ESCs. If you want to do something else, you'll need to modify a lot
of things.

>**Note:** We briefly experimented with connecting our ESCs directly to the
client's GPIO, but decided to use an Arduino before we got it working. Doing so
is certainly possible, but didn't fit our needs well. However, if it fits yours,
the code we experimented with is available [here][2]. It isn't a drop-in
solution by any means, but you may find it useful.

[2]: https://github.com/phoenix-electronics/ROV2018/blob/4089bfe94a50fea9153cfb2a0f4775d537b25959/client/motor.py

## Configuration

Open `arduino/arduino.ino` and change the options there to match your setup:
```sh
$ vim arduino/arduino.ino
```

If you want to change the way motor speeds are calculated, edit
`server/motor_vectoring.py`.

If you want to change the number of motors, edit `arduino/arduino.ino`,
`client/arduino.py`, `common/command.py`, and `server/motor_vectoring.py`.

## Preparation

>**Note:** The [`arduino-cli`][3] tool is also available, although it was in
>alpha at the time of writing. You may wish to use that instead.

You can use the `arduino_upload.sh` script to upload `arduino/arduino.ino` to a
connected board. This script can be run in a headless environment, which is
useful if you want to `ssh` into the client from the server to run it.

The script requires the Arduino IDE (>1.5.0) to be installed and in your `PATH`.

Open `arduino_upload.sh` and change the options there to match your setup:
```sh
$ vim arduino_upload.sh
```

Next, install the dependencies:
```sh
$ arduino --install-library Servo,CheapStepper
```

[3]: https://github.com/arduino/arduino-cli

## Uploading

Now you should be ready to run the upload script:
```sh
$ ./arduino_upload.sh
```

If all goes well, the upload should complete and the board should be ready to
receive motor speeds.

If not, double-check your steps and then proceed to
[Troubleshooting](#troubleshooting).

# Troubleshooting

## No Video

**Problem:** The client connects to the server, but no video output shows up.

You can try starting the GStreamer pipeline from the command line to help
diagnose the problem. Make sure the parameters you use match the ones you set in
`client/__main__.py` and `client/camera_stream.py`. For example:
```sh
$ gst-launch-1.0 -v v4l2src device=/dev/video0 \
  ! video/x-raw, format=I420, width=1280, height=720, framerate=30/1 \
  ! jpegenc \
  ! rtpjpegpay \
  ! udpsink host=localhost port=5000
```

## Arduino not Connecting

**Problem:** The client does not connect to the Arduino.

First, check that the Arduino is being detected (e.g. `/dev/ttyUSB0`, `COM0`).

Next, make sure that you have set `ARDUINO_PORT` correctly in `client.sh`. If
not set, the client will try to automatically detect the port (often
incorrectly).

You may also need to add your user to a specific group (e.g. `dialout`, `uucp`)
to access serial devices.

## Something Else

If you've double-checked everything and think you've found a bug, go ahead and
open an issue. We'll try to respond quickly.
