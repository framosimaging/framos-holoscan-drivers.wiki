This guide provides Nvidia Jetson AGX Orin developer kit flashing and setup steps to get you started with the Nvidia Holoscan Sensor Bridge.

#
> [!IMPORTANT]  
> **Prerequisites:**
> - :white_check_mark: Installed [NVIDIA SDK Manager](https://developer.nvidia.com/sdk-manager)
> - :white_check_mark: Nvidia Jetson AGX Orin developer kit connected to network with Internet access
> - :white_check_mark: USB-C power supply for the Holoscan Sensor Bridge (minimum of 12V/2A)
>     - the sensor bridge device is powered by using a USB-C power supply with input voltage from 5V to 20V. Since the sensors are powered through the sensor bridge board, it is recommended to use a dedicated power supply to power both the board and the sensors.
> - :white_check_mark: Category 6 ethernet cable or superior
> - :white_check_mark: 10Gtek SFP+ to RJ-45 10GBase-T Transceiver is recommended

#
> [!NOTE]  
> The following steps have been simplified to help you get started quickly. For complete and detailed instructions, please refer to the [full documentation](https://docs.nvidia.com/holoscan/sensor-bridge/latest/setup.html#sd-tab-item-1)
#

1. Flash Nvidia Jetson AGX Orin developer kit using the [NVIDIA SDK Manager](https://developer.nvidia.com/sdk-manager).
   
    - Flash Nvidia Jetson AGX Orin with desired Jetpack that is currently supported by Holoscan Sensor Bridge and Framos drivers
      - Jatepack version can be found at [Supported Holoscan Sensor Bridge versions and Framos branch compatibility](https://github.com/framosimaging/framos-holoscan-drivers?tab=readme-ov-file#supported-holoscan-sensor-bridge-versions-and-framos-branch-compatibility)
    - Select software packages such as CUDA and Nvidia Container Runtime since they are needed for the Holoscan (see image below)
      ![](https://github.com/framosimaging/framos-holoscan-drivers/blob/framos-holoscan-2.0.0/docs/user_guide/images/framos/holoscan_sdkmanager_install_selection.png)
#
> [!NOTE]
> All steps below are to be performed on the Nvidia Jetson AGX Orin developer kit.
#

2. Install git-lfs - some data files in the Holoscan sensor bridge source repository use GIT LFS.
   ```
   sudo apt-get update
   sudo apt-get install -y git-lfs
   ```
3. Grant your user permission to the docker subsystem:
    ```
   sudo usermod -aG docker $USER
   ```
4. Enlarge network receiver buffer
    ```
   echo 'net.core.rmem_max = 31326208' | sudo tee /etc/sysctl.d/52-hololink-rmem_max.conf
   sudo sysctl -p /etc/sysctl.d/52-hololink-rmem_max.conf
   ```
   
5. Configure eth0 for a static IP address of 192.168.0.101
    ```
   sudo nmcli con add con-name hololink-eth0 ifname eth0 type ethernet ip4 192.168.0.101/24
   sudo nmcli connection up hololink-eth0
   ```
6. Connect Holoscan Sensor Bridge **SFP+ 0 port** to Nvidia Jetson AGX Orin ethernet port and apply power to the Holoscan Sensor Bridge device.
     - [Port description image](https://github.com/framosimaging/framos-holoscan-drivers/blob/framos-holoscan-2.0.0/docs/user_guide/images/framos/framos_sensor_bridge_front.png)
8. Check connectivity between Nvidia Jetson AGX Orin developer kit and Holoscan Sensor Bridge
   ```
   ping 192.168.0.2
   ```
#
> [!IMPORTANT] 
> At this point, the Nvidia Jetson AGX Orin developer kit will lose network connectivity. An active internet connection is required for the following steps. Re-establish connectivity via Wi-Fi or by connecting an Ethernet interface through a USB to Ethernet adapter.
#

8. Set the core clocks to their maximum.

    ```
   JETSON_CLOCKS_SERVICE=/etc/systemd/system/jetson_clocks.service
   cat <<EOF | sudo tee $JETSON_CLOCKS_SERVICE >/dev/null
   [Unit]
   Description=Jetson Clocks Startup
   After=nvpmodel.service
   
   [Service]
   Type=oneshot
   ExecStart=/usr/bin/jetson_clocks
   
   [Install]
   WantedBy=multi-user.target
   EOF
   ```
   ```
   sudo chmod u+x $JETSON_CLOCKS_SERVICE
   sudo systemctl enable jetson_clocks.service
   ```

9. Set the AGX Orin power mode to ‘MAXN’ for optimal performance.
   - The setting can be changed via L4T power drop down setting found on the upper right corner of the screen.
   - If configuring for "MAXN" performance doesn’t request reboot, execute the reboot command manually: ```reboot```
  
10. Log in to Nvidia GPU Cloud (NGC) with your developer account
      - If you don’t have a developer account for NGC please register at https://catalog.ngc.nvidia.com/
      - Create an API key for your account: https://ngc.nvidia.com/setup/api-key
      - Use your API key to log in to nvcr.io:
      ```
      $ docker login nvcr.io
      Username: $oauthtoken
      Password: <Your token key to NGC>
      WARNING! Your password will be stored unencrypted in /home/<user>/.docker/config.json.
      Configure a credential helper to remove this warning. See
      https://docs.docker.com/engine/reference/commandline/login/#credentials-store
      
      Login Succeeded
      ```
11. Clone the source code of the Framos Holoscan Sensor Bridge container
    ```
    cd ~
    git clone https://github.com/framosimaging/framos-holoscan-drivers.git
    cd ~/framos-holoscan-drivers
    ```
       - Checkout to correct "framos-holoscan-drivers branch" for desired Holoscan Sensor Bridge version.
            - **Example:** For Holoscan Sensor Bridge v2.0.0 on Jetpack version JP6.0 release 2 checkout to framos-holoscan-drivers branch framos-holoscan-2.0.0
               ```
               git checkout framos-holoscan-2.0.0
               ```
      - "framos-holoscan-drivers branch" for desired  Holoscan Sensor Bridge version can be found at [Supported Holoscan Sensor Bridge versions and Framos branch compatibility](https://github.com/framosimaging/framos-holoscan-drivers?tab=readme-ov-file#supported-holoscan-sensor-bridge-versions-and-framos-branch-compatibility)
12. Build the sensor bridge for systems with iGPU
    ```
    sh docker/build.sh --igpu
    ```
13. Run the Holoscan Sensor Bridge container, from a terminal in the GUI
    ```
    xhost +
    sh docker/demo.sh
    ```

14. Monitor enumeration messages sent by the Holoscan Sensor Bridge device to werify connections and firmware compatibility. In the container, run:
    ```
    hololink enumerate
    ```
  
    - Output should match the format shown below:
        ```
        INFO 6596 call_back hololink.py:218 tid=MainThread -- mac_id=... cpnx_version=0X2412 clnx_version=0XFFFF ip_address=192.168.0.2 serial_number=d... interface=eth0
        INFO 7595 call_back hololink.py:218 tid=MainThread -- mac_id=... cpnx_version=0X2412 clnx_version=0XFFFF ip_address=192.168.0.2 serial_number=d... interface=eth0
        INFO 8595 call_back hololink.py:218 tid=MainThread -- mac_id=... cpnx_version=0X2412 clnx_version=0XFFFF ip_address=192.168.0.2 serial_number=d... interface=eth0
        ```
    - If the output is similar to the following errors or no messages appear:
        ```
        ERROR enumerator.cpp:216 deserialize_bootp_request tid=0x87 -- Unable to deserialize bootp request vendor data.
        ERROR enumerator.cpp:216 deserialize_bootp_request tid=0x87 -- Unable to deserialize bootp request vendor data.
        ```
        - :hammer_and_wrench: **Troubleshooting:**
          - Check for power to the Holoscan Sensor Bridge device, physical connections and network configurations
          - ```ping 192.168.0.2``` and ```ping 192.168.0.3``` can be used to check for connectivity
          - Incompatible FPGA image (e.g. FPGA is 2407 while the host software requires 2412), ping would be successful but no enumeration data would appear. Firmware version problems can be solved by [reprogramming Holoscan Sensor Bridge](https://docs.nvidia.com/holoscan/sensor-bridge/2.0.0/sensor_bridge_firmware_setup.html).