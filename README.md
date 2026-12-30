# Arduino Light Meter

**Arduino UNO R4 WiFi · LDR · PlatformIO**

Read a light-dependent resistor on `A0` and print the raw sensor value alongside a relative light percentage once per second.

## Read the output

```text
LDR Raw Value: 341 | Light Intensity: 67%
```

The [sketch](src/main.cpp) uses `map(ldrRaw, 0, 1023, 100, 0)`. A lower reading corresponds to a higher displayed percentage. This is a relative scale, not a calibrated lux measurement.

| Raw reading | Displayed intensity |
| ---: | ---: |
| 0 | 100% |
| 341 | 67% |
| 1023 | 0% |

## Run with PlatformIO

1. Connect the analog output of the LDR circuit to `A0` with a common ground. For a bare LDR, use a voltage divider.
2. Check [platformio.ini](platformio.ini). The upload and monitor ports default to `COM9`. Update both to match your board.
3. From the repository root, build the sketch, upload it and open the serial monitor.

```sh
pio run
pio run --target upload
pio device monitor -b 9600
```

Cover the sensor and then expose it to light. If the percentage moves in the opposite direction to the light level, check the orientation of the divider against the mapping in the sketch.

**Related build** · [Ultrasonic distance meter](https://github.com/dev16-cpu/ultrasonic-hcsr04-interfacin-with-arduino-uno-r4-wifi)
