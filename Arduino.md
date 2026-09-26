# arduino-cli
https://arduino.github.io/arduino-cli/latest/

### compile and upload
    arduino-cli compile --upload -v -b arduino:avr:uno U8g2Logo -p /dev/ttyACM2

Note that `upload` command just uploads existent binary and does not compile even if code is updated. `compile --upload` is useful during development.

### install
https://arduino.github.io/arduino-cli/latest/installation/

Install and update:

    curl': curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | BINDIR=~/bin sh

### board details
displays board info including build options.

    arduino-cli board details -b esp32:esp32:esp32



# sketch.yaml
https://arduino.github.io/arduino-cli/1.3/sketch-project-file/

　　　　arduino-cli sketch update-config .


Sketch build process
--------------------
https://arduino.github.io/arduino-cli/sketch-build-process/


Sketch specification
--------------------
https://arduino.github.io/arduino-cli/sketch-specification/


Library specification
---------------------
- https://arduino.github.io/arduino-cli/library-specification/
- https://github.com/arduino/library-registry/blob/main/FAQ.md#readme

- https://www.arduino.cc/en/Reference/APIStyleGuide
- https://www.arduino.cc/en/Reference/StyleGuide


Platform specification
----------------------
https://arduino.github.io/arduino-cli/platform-specification/


# Unofficial list of 3rd party boards support urls
https://github.com/arduino/Arduino/wiki/Unofficial-list-of-3rd-party-boards-support-urls

## ATTinyCore
https://github.com/SpenceKonde/ATTinyCore


# Disabling Auto Reset on serial connection
https://web.archive.org/web/20180420200953/http://playground.arduino.cc/Main/DisablingAutoResetOnSerialConnection
