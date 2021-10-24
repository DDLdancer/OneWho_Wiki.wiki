[Install Librealsense for ubuntu on raspberry pi](https://ardupilot.org/dev/docs/ros-vio-tracking-camera.html#ros-vio-tracking-camera)  
It is possible that apt can't find raspberrypi-kernel-headers. In this case you'll need to add the raspberrypi/debian source to your /etc/apt/sources.list  
If you're using ubuntu 20.04, you can run  
echo "deb http://archive.raspberrypi.org/debian/ bullseye main" | sudo tee -a /etc/apt/sources.list  
then use wget to get the public key from http://archive.raspberrypi.org/debian/raspberrypi.gpg.key  
and use 'apt-key add' to add the key.