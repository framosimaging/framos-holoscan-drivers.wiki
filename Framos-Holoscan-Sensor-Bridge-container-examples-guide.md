This guide provides instructions for using Framos Holoscan Sensor Bridge player examples.

- Currently supported players:
    - [framos_player.py](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#framos_player-example)
    - [framos_hwisp_player.py](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#framos_hwisp_player-example)
    - [framos_single_network_stereo_player.py](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#framos_single_network_stereo_player)

#
> [!IMPORTANT]  
> **Prerequisites:**
> - :white_check_mark: Framos Processor Board Adapter FPA-4.A-AGX-V1A connected to the Holoscan Sensor Bridge
> - :white_check_mark: Framos Sensor Module connected to the FPA-4.A-AGX-V1A
#
> [!WARNING] 
> - :warning: Always ensure the Holoscan Sensor Bridge is completely powered off (unplugged) before making sensor connections. Connecting the sensor module while the Holoscan Sensor Bridge is connected to the power supply may cause permanent damage to the sensor module.
#

## Run Framos Holoscan Sensor Bridge examples
- Start the Docker container if it is not already running.
    ```
    xhost +
    sh docker/demo.sh
    ```

### framos_player example
Run the high-speed video player with supported sensors, in the demo container.

> [!NOTE]  
> - Image sensor connected to J5 - CAM0 and Holoscan Sensor Bridge SFP+ 0 port to Nvidia Jetson AGX Orin
>     - [Port description image](https://github.com/framosimaging/framos-holoscan-drivers/blob/framos-holoscan-2.0.0/docs/user_guide/images/framos/framos_sensor_bridge_front.png)
> - Steps below are executed inside Docker container
> - For this guide IMX678 is used


1. List suppored image senosrs
    ```
    python3 examples/framos_player.py --help
    ```
   - Output shuold look similar:
       ```
        Option --camera-type is required.

        Supported --camera-type:
        fr_imx662
        fr_imx676
        fr_imx678
        fr_imx900
        
        Run with '--camera-type fr_imx678 --help' to see camera-specific options.

        ```
2. List camera-specific options
    ```
    python3 examples/framos_player.py --camera-type fr_imx678 --help
    ```
    - Output shuold look similar:
        ```
        options:
          -h, --help            show this help message and exit
          --camera-type CAMERA_TYPE
          --camera-mode {0,1,2,3,4}
                                0:imx678_mode_3840X2160_12BPP 1:imx678_mode_3840X2160_10BPP 2:imx678_mode_1920x1080_12BPP
                                3:imx678_mode_1920x1080_10BPP 4:Unknown
          --headless            Run in headless mode
          --fullscreen          Run in fullscreen mode
          --frame-limit FRAME_LIMIT
                                Exit after receiving this many frames
          --configuration CONFIGURATION
                                Configuration file
          --hololink HOLOLINK   IP address of Hololink board
          --log-level LOG_LEVEL
                                Logging level to display
          --expander-configuration {0,1}
                                I2C Expander configuration
          --pattern {0,1,2,3,4,5,6,7,8,9,10,11}
                                Configure to display a test pattern.
          --frame-rate FRAME_RATE
                                Set frame rate value.
          --exposure EXPOSURE   Set exposure value.
          --gain GAIN           Set gain value.
          --black-level BLACK_LEVEL
                                Set black level value.
        ```

3. Select desired camera mode and run the stream
   - e.g camera mode 1:imx678_mode_3840X2160_10BPP
    ```
    python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 1
    ```

> [!TIP]  
> - [Additional camera-specific options examples (frame rate, exposure, gain, etc.)](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#additional-camera-specific-options-examples)
> - [Stream with image sensor connected to J6 - CAM1](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#stream-with-image-sensor-connected-to-j6---cam1)
#

### framos_hwisp_player example
Run an example of the NVIDIA ISP unit processing a live Bayer frame captured using supported sensors.

> [!NOTE]  
> - Image sensor connected to J5 - CAM0 and Holoscan Sensor Bridge SFP+ 0 port to Nvidia Jetson AGX Orin
>     - [Port description image](https://github.com/framosimaging/framos-holoscan-drivers/blob/framos-holoscan-2.0.0/docs/user_guide/images/framos/framos_sensor_bridge_front.png)
> - For this guide IMX678 is used

 
1. Execute following commands in a separate command line window to restart the nvargus-daemon
    ```
    sudo su
    pkill nvargus-daemon
    export enableRawReprocessing=1
    nvargus-daemon
    ```
 
2. Open new command line window and start the Docker container if it is not already running. List suppored image senosrs:
    ```
    python3 examples/framos_hwisp_player.py --help
    ```
   - Output shuold look similar:
       ```
        Option --camera-type is required.

        Supported --camera-type:
        fr_imx662
        fr_imx676
        fr_imx678
        fr_imx900
        
        Run with '--camera-type fr_imx678 --help' to see camera-specific options.

        ```
3. List camera-specific options
    ```
    python3 examples/framos_hwisp_player.py --camera-type fr_imx678 --help
    ```
    - Output shuold look similar:
        ```
        options:
          -h, --help            show this help message and exit
          --camera-type CAMERA_TYPE
          --camera-mode {0,1,2,3,4}
                                0:imx678_mode_3840X2160_12BPP 1:imx678_mode_3840X2160_10BPP 2:imx678_mode_1920x1080_12BPP
                                3:imx678_mode_1920x1080_10BPP 4:Unknown
          --headless            Run in headless mode
          --fullscreen          Run in fullscreen mode
          --frame-limit FRAME_LIMIT
                                Exit after receiving this many frames
          --configuration CONFIGURATION
                                Configuration file
          --hololink HOLOLINK   IP address of Hololink board
          --log-level LOG_LEVEL
                                Logging level to display
          --expander-configuration {0,1}
                                I2C Expander configuration
          --pattern {0,1,2,3,4,5,6,7,8,9,10,11}
                                Configure to display a test pattern.
          --frame-rate FRAME_RATE
                                Set frame rate value.
          --exposure EXPOSURE   Set exposure value.
          --gain GAIN           Set gain value.
          --black-level BLACK_LEVEL
                                Set black level value.
        ```

4. Select desired camera mode and run the stream
   - e.g camera mode 2:imx678_mode_1920x1080_12BPP
    ```
    python3 examples/framos_hwisp_player.py --camera-type fr_imx678 --camera-mode 2
    ```
> [!TIP]  
> - [Additional camera-specific options examples (frame rate, exposure, gain, etc.)](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#additional-camera-specific-options-examples)
> - [Stream with image sensor connected to J6 - CAM1](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#stream-with-image-sensor-connected-to-j6---cam1)
#

### framos_single_network_stereo_player

Run example with two independent pipelines, one for each camera for the dual camera stream.

> [!NOTE]  
> - Image sensor connected to J5 - CAM0 and same type of the image seonsor connected to J6 - CAM1
> - Holoscan Sensor Bridge SFP+ 0 port connected to Nvidia Jetson AGX Orin
>     - [Port description image](https://github.com/framosimaging/framos-holoscan-drivers/blob/framos-holoscan-2.0.0/docs/user_guide/images/framos/framos_sensor_bridge_front.png)
> - For this guide two IMX678 are used

1. List suppored image senosrs
    ```
    python3 examples/framos_single_network_stereo_player.py --help
    ```
   - Output shuold look similar:
       ```
        Option --camera-type is required.

        Supported --camera-type:
        fr_imx662
        fr_imx676
        fr_imx678
        fr_imx900
        
        Run with '--camera-type fr_imx678 --help' to see camera-specific options.

        ```
2. List camera-specific options
    ```
    python3 examples/framos_single_network_stereo_player.py --camera-type fr_imx678 --help
    ```
    - Output shuold look similar:
        ```
        options:
          -h, --help            show this help message and exit
          --camera-type CAMERA_TYPE
          --camera-mode {0,1,2,3,4}
                                0:imx678_mode_3840X2160_12BPP 1:imx678_mode_3840X2160_10BPP 2:imx678_mode_1920x1080_12BPP
                                3:imx678_mode_1920x1080_10BPP 4:Unknown
          --headless            Run in headless mode
          --frame-limit FRAME_LIMIT
                                Exit after receiving this many frames
          --configuration CONFIGURATION
                                Configuration file
          --hololink HOLOLINK   IP address of Hololink board
          --log-level LOG_LEVEL
                                Logging level to display
          --window-height WINDOW_HEIGHT
                                Set the height of the displayed window
          --window-width WINDOW_WIDTH
                                Set the width of the displayed window
          --title TITLE         Set the window title
          --frame-rate FRAME_RATE
                                Set frame rate value.
          --exposure EXPOSURE   Set exposure value.
          --gain GAIN           Set gain value.
          --black-level BLACK_LEVEL
                                Set black level value.
        ```
4. Select desired camera mode and run the stream
   - e.g camera mode 2:imx678_mode_1920x1080_12BPP
    ```
    python3 examples/framos_single_network_stereo_player.py --camera-type fr_imx678 --camera-mode 2
    ```

> [!IMPORTANT]  
> - Total sensor data throughput is less than the maximum ethernet bandwidth available due to UDP overhead.
> - Using the reference design ethernet packet length of 1486 bytes, the calculated sensor data throughput is 9.146Gbps, for a 10Gbps ethernet block.
> - Running two video streams at 3840×2160 resolution, 12 Bits per pixel and 65.22 frames per second exceeds the bandwidth capacity of a 10Gbps Ethernet controller.
>     - 3840 * 2160 * 12 * 65.22 = 6491529216 bits/s = 6.4915 Gbps * 2 sensors = 12.9831 Gbps
>     - To overcome this bottleneck, reduce the resolution, bit depth, or frame rate to remain within the 9.146 Gbps bandwidth limit

> [!TIP]  
> - [Additional camera-specific options examples (frame rate, exposure, gain, etc.)](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#additional-camera-specific-options-examples)
> - [Stream with image sensor connected to J6 - CAM1](https://github.com/framosimaging/framos-holoscan-drivers/wiki/Framos-Holoscan-Sensor-Bridge-container-examples-guide#stream-with-image-sensor-connected-to-j6---cam1)
#

## Additional camera-specific options examples

> [!NOTE]  
> - Additional camera-specific options are demonstrated using the framos_player example but are also applicable to other player examples.


### --log-level
Controls the level of detail shown in terminal output during execution. Useful for debugging and performance analysis. The DEBUG level includes detailed information such as register operations and warnings when parameters like frame rate, exposure, or gain exceed their specified limits.
```
python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 0 --log-level 10
```
- For more details, you can refer to [Python logging documentation](https://docs.python.org/3.13/library/logging.html#logging-levels)

### --frame-rate
Sets the desired frame rate for the camera output. The value specifies how many frames per second the camera should capture.
- e.g set frame rate to 32.57

```
python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 0 --frame-rate 32.57
```

**Frame Rate and Exposure Range Relationship:**
- **Increasing Frame Rate:** As the frame rate increases, the exposure range must decrease to accommodate the higher number of frames per second (FPS). This results in a shorter exposure time, which may reduce the amount of light hitting the sensor and potentially affect image brightness and noise levels.

- **Decreasing Frame Rate:** When the frame rate decreases, the exposure range is increased. This allows more time for the sensor to gather light, improving exposure in low-light conditions but potentially introducing motion blur if the scene contains fast-moving objects.

### --exposure
Sets the exposure time for the camera sensor, specified as the number of lines.
```
python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 0 --exposure 835
```

### --gain
Sets the sensor gain value, which amplifies the signal to adjust image brightness.
```
python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 0 --gain 200
```

### --black-level
Sets the black level offset for the camera sensor.
```
python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 0 --black-level 45
```

### --pattern
Enables the display of a test pattern for camera output.
```
python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 0 --pattern 5
```
#

## Stream with image sensor connected to J6 - CAM1
> [!NOTE]  
> - This is demonstrated using the framos_player example but is also applicable to other player examples.
> - Image sensor connected to J6 - CAM1 and Holoscan Sensor Bridge SFP+ 1 port connected to Nvidia Jetson AGX Orin
>     - [Port description image](https://github.com/framosimaging/framos-holoscan-drivers/blob/framos-holoscan-2.0.0/docs/user_guide/images/framos/framos_sensor_bridge_front.png)
> - For this guide IMX678 is used


1. Check connectivity between Nvidia Jetson AGX Orin developer kit and Holoscan Sensor Bridge
    ```
    ping 192.168.0.3
    ```
2. Select desired camera mode and run the stream with additional camera options
    ```
    python3 examples/framos_player.py --camera-type fr_imx678 --camera-mode 0 --hololink 192.168.0.3 --expander-configuration 1
    ```
- **--hololink** - specifies the IP address of the Hololink board
- **--expander-configuration** - selects the I2C expander configuration mode