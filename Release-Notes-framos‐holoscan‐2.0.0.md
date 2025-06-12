## Supported sensors and FPAs

Supported FPA on Lattice CPNX100-ETH-SENSOR-BRIDGE: **FPA-4.A-AGX-V1A**

| Framos Sensor module  |       CPNX100-ETH-SENSOR-BRIDGE  |
|-----------------------|----------------------------------|
| IMX662                |             +                    |
| IMX676                |             +                    |
| IMX678                |             +                    |
| IMX900                |             +                    |

## Driver features

|Supported Features           |IMX662|IMX676|IMX678|IMX900|
|-----------------------------|------|------|------|------|
|Gain(Analog/Digital)         |+     |+     |+     |+     |
|Frame Rate                   |+     |+     |+     |+     |
|Exposure                     |+     |+     |+     |+     |
|Black Level                  |+     |+     |+     |+     |
|Test Pattern                 |+     |+     |+     |+     |
|Data Rate                    |-     |-     |-     |-     |
|Flip/Mirror                  |-     |-     |-     |-     |
|Master/Master Synchronization|-     |-     |-     |/     |
|Master/Slave Synchronization |-     |-     |-     |-     |
|*Fast Trigger Mode           |/     |/     |/     |-     |
|*Sequential Trigger Mode     |/     |/     |/     |-     |
|HDR                          |-     |-     |-     |-     |


**+** supported on sensor and implemented in driver

**-** supported on sensor but not implemented in driver

**/** not supported on sensor

*Fast Trigger Mode & *Sequential Trigger Mode - require an external XTRIG signal from, for example, a function generator, etc


## Implemented resolutions, frame rate and bpp


**IMX662**

| MODE | RESOLUTION |      MOD-DESCRIPTION      |    FPS    |
| ---- | ---------- | ------------------------- | --------- |
| 0    | 1920x1080  | CROP - 12 Bits per pixel  |   65.22   |
| 1    | 1920x1080  | CROP - 10 Bits per pixel  |   97.83   |
| 2    | 1280x720   | CROP - 12 Bits per pixel  |   94.94   |
| 3    | 1280x720   | CROP - 10 Bits per pixel  |   142.41  |


**IMX676**

| MODE | RESOLUTION |     MOD-DESCRIPTION      |    FPS    |
| ---- | ---------- | ------------------------ | --------- |
| 0    | 3520x3556  | CROP - 12 Bits per pixel |   32.59   |
| 1    | 3456x3556  | CROP - 10 Bits per pixel |   32.59   |
| 2    | 1920x1080  | CROP - 12 Bits per pixel |   102.63  |
| 3    | 1920x1080  | CROP - 10 Bits per pixel |   205.26  |


**IMX678**

| MODE | RESOLUTION |     MOD-DESCRIPTION      |    FPS    |
| ---- | ---------- | ------------------------ | --------- |
| 0    | 3840x2160  | CROP - 12 Bits per pixel |   60.54   |
| 1    | 3840x2160  | CROP - 10 Bits per pixel |   72.70   |
| 2    | 1920x1080  | CROP - 12 Bits per pixel |   117.39  |
| 3    | 1920x1080  | CROP - 10 Bits per pixel |   140.97  |


**IMX900**

| MODE | RESOLUTION |     MOD-DESCRIPTION      |    FPS    |
| ---- | ---------- | ------------------------ | --------- |
| 0    | 2048x1552  | CROP - 12 Bits per pixel |   72.07   |
| 1    | 2048x1552  | CROP - 10 Bits per pixel |   117.03  |
| 2    | 2048x1552  | CROP - 8 Bits per pixel  |   125.17  |
| 3    | 1920x1080  | CROP - 12 Bits per pixel |   100.02  |
| 4    | 1920x1080  | CROP - 10 Bits per pixel |   160.49  |
| 5    | 1920x1080  | CROP - 8 Bits per pixel  |   171.22  |


## Known limitations and issues
- framos_hwisp_player:
    - supports only 1920x1080 resolution, other resolutions may cause image artifacts
    - features such as Auto-Exposure (AE), and Auto-White Balance (AWB) are not supported.
    - frame rate drops may occur during stream
- non-standard resolutions may introduce vertical lines in the stream

## Notes
- 4-lane mode is implemented for all supported sensors