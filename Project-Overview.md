# Overview
Build an embedded door state (open/close) tracker.\
The tracker should track door's current state constantly and notify subscribers about changes of the state.
# Target Build System
Yocto
# Hardware Platform
[Rasberry Pi 3 B+](https://www.sparkfun.com/raspberry-pi-3-b.html?src=raspberrypi#content-features)
# Previously Discussed Content
Plan to partially use aesdsocket and aesdchar assignments' content to implement MQTT communication and device driver to control I/Os and store related information. 