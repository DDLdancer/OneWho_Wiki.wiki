# Step by Step Instruction  

1.[Ardupilot wiki for T265](https://ardupilot.org/copter/docs/common-vio-tracking-camera.html)  
2.[Ardupilot Blog for T265 & Raspberry Pi](https://discuss.ardupilot.org/t/integration-of-ardupilot-and-vio-tracking-camera-part-4-non-ros-bridge-to-mavlink-in-python/44001)

# Notice
## 1.DIY a cable  
* Connect the PiConnectLite’s serial cable to one of the autopilot’s telemetry ports. You need to make a DIY cable **by yourself**.  
* **Things to prepare**  
&emsp; 1) Pixhawk 4 cable with 6pin  
&emsp; 2) Female To Female Dupont Jumper Wire Cable  
* Cut both wires and solder them together following the picture instructions below.  
![](https://github.com/DDLdancer/OneWho_Wiki/blob/main/image/Pixhawk_Telem.png)  
Keep those 3 wires on the Pixhawk 4 cable.  
* Please be careful to find the pinouts we need to use on the Raspberry Pi (6,8,10).
![](https://github.com/DDLdancer/OneWho_Wiki/blob/main/image/RaspberryPi_4b_Pinout1.png)
* Finally, we need to plug the 6pin head into Telem1 (or Telem2).
![](https://github.com/DDLdancer/OneWho_Wiki/blob/main/image/Pixhawk_layout.png)  
## 2. Set Parameters  
* You should follow [Ardupilot Blog for T265 & Raspberry Pi](https://discuss.ardupilot.org/t/integration-of-ardupilot-and-vio-tracking-camera-part-4-non-ros-bridge-to-mavlink-in-python/44001), and change SERIAL5_BAUD and SERIAL5_PROTOCOL into **SERIAL2_BAUD** and **SERIAL2_PROTOCOL** respectively, because we use COM2.  
## 3. RaspberryPi configuration for T256
* [Install Librealsense for ubuntu on raspberry pi](https://ardupilot.org/dev/docs/ros-vio-tracking-camera.html#ros-vio-tracking-camera)  
* It is possible that apt can't find raspberrypi-kernel-headers.  
In this case you'll need to add the raspberrypi/debian source to your /etc/apt/sources.list  
* If you're using ubuntu 20.04, you can run  
`echo "deb http://archive.raspberrypi.org/debian/ bullseye main" | sudo tee -a /etc/apt/sources.list`  
then use wget to get the public key. `wget http://archive.raspberrypi.org/debian/raspberrypi.gpg.key`  
and use `sudo apt-key add raspberrypi.gpg.key`
* You may encounter dependency problems when converting CMakeList into MakeFile  
if GUI related libraries like Vulkan, X11 or RandR is missing, you can try  
`sudo apt-get install -y libxinerama-dev libxcursor-dev libx11-dev libxext-dev libxrender-dev libxtst-dev libxt-dev xorg-dev libglu1-mesa-dev`  