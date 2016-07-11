# Repository Setup

These `make` commands must be run before beginning work on IonDB (while in the repository root) in order to setup necessary submodules and pre-commit hooks.

```bash
make setup
make hooks
```

If you move the directory of your repository to a different path, make sure you re-run `make hooks`, since some of the paths used are absolute.

# Dependencies

* `uncrustify`, version `0.63` or newer
* `CMake`, version `3.0` or newer
* `python`, version `2.7.x` or newer
* `build-essential`, for `make`, `gcc`, `g++`, and others.

If you want to test things on device, we suggest avoiding use of the Arduino IDE directly. Our `CMake` build process has support for compiling and uploading directly to device. You will require the following:

* `ArduinoIDE`, version `1.6.x` or higher. Provides the Arduino libraries and the `avr-gcc` compiler.

Then, pass the flags `-DUSE_ARDUINO=TRUE`, as well as `-DBOARD=` (`-DPROCESSOR=` if applicable), `-DPORT=`, and `-DBAUD_RATE=` set appropriately for your target device.

Refer to the [installation instructions](https://github.com/queezythegreat/arduino-cmake) for the `CMake` toolchain if you would like more detailed information on what's required to get it set up.

# Compilation

In the root IonDB folder, the following will compile and execute all unit tests on your machine to ensure everything is configured correctly.

```bash
make all
make test
```