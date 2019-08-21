Welcome to the Tympan_Library wiki!

## Travis CI Integration 

Tympan_Library uses [Travis](https://travis-ci.org) for continuous integration testing.  Detailed CI reports from the latest builds are found on [the Tympan_Library Travis page](https://travis-ci.org/Tympan/Tympan_Library).

The Typman_Library Travis CI job is specified in the repository's [travis.yml file](https://github.com/Tympan/Tympan_Library/blob/master/.travis.yml).  The Travis job uses [PlatformIO](https://platformio.org) to simulate installing arduino, installing the teensyloader, installing Tympan_Library and the required Arduino libraries, and building the Tympan_Library example sketches.  

The PlatformIO configuration for the Tympan_Library is specified in the [platformio.ini file](https://github.com/Tympan/Tympan_Library/blob/master/platformio.ini).  It looks something like this:

```
[env:teensy_device]
platform = teensy@4.4.0
framework = arduino
board = teensy36
build_flags = -D USB_EVERYTHING
lib_deps =
    /home/travis/build/Tympan/Tympan_Library
    https://github.com/PaulStoffregen/Audio.git
    https://github.com/PaulStoffregen/SD.git
```

As of 2019-Aug-21, we have had to specify the platform as `teensy@4.4.0`, as opposed to just `teensy`.  This was required because the default PlatformIO teensyloader was pointing to teensyduino 1.45 instead of teensyduino 1.47.  

Setting build_flags equal to `-D USB_EVERYTHING` is equivalent to setting the USB type to "Serial + MIDI + Audio" in the Arduino IDE.  We also found that the build process was using the default Arduino `Audio` and `SD` libraries instead of those that come with the teensyloader.  The way to get around this is to specifically point to the Teensy Audio and SD library github repos.

Useful links:
* [PlatformIO teensy platform](https://github.com/platformio/platform-teensy), a.k.a. `framework-arduinoteensy`
* PlatformIO [migration from 3.x to 4.0](https://docs.platformio.org/en/latest/migration.html)

