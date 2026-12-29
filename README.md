# GloveControllerExtension

A wearable glove controller: a BBC micro:bit reads finger flex sensors and its own accelerometer and sends the values over USB serial, so hand tilt and finger movement can drive an application. The aim was an affordable, open device for developers experimenting with VR, AR and human-machine interaction, with a C++ library to make setup quick.

Status: unmaintained student project from 2018. Not re-verified.

## Contents

- `OnMicroBit/`: micro:bit firmware (source and compiled `.hex`)
- `MyExtension.h`, `MyExtension.cpp`: C++ library that embeds Python and exposes finger flex, pitch, roll and the two buttons
- `serial_micro_values.py`: serial port handling used by the library

## Use

Flash the `.hex` to the micro:bit, install Python 2.7 and `pip install pyserial`, then add the library to your C++ project. Construct `MyExtension` with the script path, call `PairController(timeout)`, then `Start()`, read values with `GetFlex`, `GetPitch` and `GetRoll`, and call `Stop()` when done.

## Licence

You may copy, distribute and modify the software provided that modifications are described and licensed for free under [LGPL-3](https://www.gnu.org/licenses/lgpl-3.0.html). Derivative works (including modifications or anything statically linked to the library) can only be redistributed under LGPL-3, but applications that use the library don't have to be.
