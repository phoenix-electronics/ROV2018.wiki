## Overview

Our design consists of three major components:
- The **server**, which is located topside in the control box,
- The **client**, which is located on the ROV and is connected to the server
  via an ethernet cable in the tether, and
- The **motor controller**, which is located on the ROV and is connected to the
  client via a USB cable.

A diagram of this setup is shown below:

![systems diagram](images/systems-diagram.svg)

In general,
- The server is responsible for reading the joystick periodically and sending
  commands to the client, as well as receiving messages and video from the
  client.
- The client is responsible for receiving commands from the server, as well as
  sending video and messages to the server and sending motor speeds to the motor
  controller.
- The motor controller is responsible for receiving motor speeds from the client
  and sending those speeds to the individual motor ESCs, as well as turning the
  stepper motor connected to the rotating camera.

## Communication

- The server and client communicate with each other by sending length-delimited
  serialized Python objects over TCP.
- The client sends video to the server over RTP with GStreamer.
- The client sends motor speeds to the motor controller over serial.

The server, client, and motor controller are all able to detect connection
problems through a combination of timeouts and periodic communication. If there
is a loss of connection, the motor controller will stop the motors for safety
reasons until the connection is restored.

## Code Structure / Style

The structure of the repository is pretty simple:
```text
ROV2018
├── arduino     Code for the motor controller
├── client      Code for the client
├── common      Code shared by the client and the server
└── server      Code for the server
```

Most of the Python code adheres to [PEP 8][1], with the exception that lines are
limited to 120 characters instead of 79.

[1]: https://www.python.org/dev/peps/pep-0008/
