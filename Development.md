General development notes and observations.

# General Config

General configuration can be found in the [config.h](https://github.com/ITheP/GamePad/blob/main/include/Config.h) file, including options for extra debugging, benchmarking, etc.

Debug/Benchmark options generally output to the serial device. Benchmarks give a general overview of the performance of components and can be used to help identify bottlenecks or areas for optimization. I tend to add/remove benchmarks as required as new developments are made.

**Important** - the project is set up so if Debug/Benchmarking/LEDs are disabled, their corresponding code is *not* included in compilation, leading to smaller faster code. A side effect is that you do end up with scenarios having to test different inclusions of code.

# Controller Specific Config

At time of writing, individual device controller configurations are found in the `src/devices/...` folder. This is where you customize the configuration of each device.

Theoretically no code changes should be required for different controllers, outside of the controller specific definition files `ControllerConfig.h` and `ControllerConfig.cpp`

Please look at examples to see what they do.

The 'active' controller you want to compile against for your physical device is defined in the `DeviceConfig.h` file. I.e. change the include path in the [DeviceConfig.h](https://github.com/ITheP/GamePad/blob/main/src/DeviceConfig.h) to point to the controller you are developing against.

Note that this may change per controller, per installation, per controller type - whatever is custom to your particular installation. **Controller configurations are specific to the physical electronics/pins/LED's/buttons/etc. you physically design and put together**.

# Arduino IDE

Originally written using Arduino IDE. For reference, the following were needed...

- My setup used `ESP32S3 Dev Module`
- Remember to enable `Tools` -> `USB CDC On Boot` -> `Enabled`

# VSCode IDE:

Project got migrated to [VSCode](https://code.visualstudio.com/) using [PlatformIO](https://platformio.org/). More complicated but a far superior experience, and compilation times were far far FAR faster than the Arduino IDE.

To make this work, I made sure to configure the following in file `platformio.ini`

```
platform = espressif32@^6.7.0
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 921600
monitor_rts = 0
monitor_dtr = 0
build_flags = -DARDUINO_USB_CDC_ON_BOOT=1
```

At time of writing, espressif32@^6.7.0 is a specific version - later versions had compatibility issues with libraries etc. - should you want to use a newer version, there could be breaking changes.

The board specified also works with the Olimex ESP32-S3-DevKit-Lipo I ended up using.

The build flag `-DARDUINO_USB_CDC_ON_BOOT=1` is the equivalent of enabling the `USB CDC On Boot` option in the Arduino IDE. If this isn't enabled, serial output would not work.

Other configuration options may be set in platformio.ini - investigate accordingly!

# Processing latencies

Initial tests with LEDs enabled and processed every loop measured around 720-760 FPS i.e. < 1.3ms.

FastLED.show() is a bottleneck.

Throttling LED updates to run periodically (which does have implications for LED effects, but you can always tune this) delivered great results while main loop ran around 8-9000 FPS.

FPS always varies slightly as buttons get pressed and more code is executed.

But overall - super low latency!

Main latencies will be bluetooth itself, and de-bounce timescales for buttons.

Screen updates also bottleneck the device. Importantly...

- I2C based screen, with 60 fps frame rate, the device overall was running to around 80-90 fps. I2C is slow!
- SPI based screen, with 60 fps frame rate, the device overall was running to around 800-1100 fps. Much better! Highly recommend if using a screen.

# Throttling

In line with the above, display updates are throttled - no use having a 1000 FPS display. By default the config is set to the equivalent of 60fps.

LED updates are run more frequently - the default is more like 180-200fps. There are effects that propagate along multiple LEDs over time - LED refresh rates that are too slow can bottleneck effects and they don't look so good!

Timing is generally based on time deltas rather than frames, so timing of effects and things like fading etc. is independent to update rates.

## Multithreading

On the ESP32-S3 there are 2 cores. In general, the main loop runs on core 1. Core 0 runs bluetooth/wifi etc. operations.

This solution has over time tried running a couple of separate tasks to e.g. update the LED's outside of the main loop, interrupts for pulse monitoring. Theoretically this can be targeted e.g. on core 0 to allow the main loop to run at maximum speed, but by default it is set to run on core 1 so it doesn't impact bluetooth/wifi etc. operations which run on core 0.

Realistically it all runs so fast its pretty irrelevant.

# References

Uses libraries including...

- [ESP32-BLE-Controller](https://github.com/lemmingDev/ESP32-BLE-Gamepad) - Bluetooth game controller library
- [RREFont](https://github.com/cbm80amiga/RREFont) - Font library for front rendering and also used for custom icons/gfx
- [FastLED](https://github.com/FastLED/FastLED) - Neopixel/LED control library
- [Adafruit GFX libraries](https://github.com/adafruit/Adafruit-GFX-Library) - Screen rendering operations

# Further Interest

- [santroller](https://santroller.tangentmc.net/) - another fantastic gamepad library with a ton of controller info and advice on customising electronics in guitar hero etc. controllers