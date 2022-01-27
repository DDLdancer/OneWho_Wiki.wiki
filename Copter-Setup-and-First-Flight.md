# Step by step instructions  
1. [Ardupilot Copter First Time Setup](https://ardupilot.org/copter/docs/initial-setup.html)  
2. [Ardupilot Copter First Flight](https://ardupilot.org/copter/docs/flying-arducopter.html) **Remember to do some tuning before your first flight!**  
3. [Tuning Process](https://ardupilot.org/copter/docs/tuning-process-instructions.html) Follow this at least to **Test AltHold**.  
4. [Pixhawk飞控教程](http://pix.1yuav.com/)  
5. [淘宝远航科技模型—PIXhawk飞控基础调试教程步骤](https://www.bilibili.com/video/BV1m7411Z7je?p=3)
  
# Notice  
## 1. Transmitter calibration  
In [First Time Setup-Configuration-Radio Control Calibration](https://ardupilot.org/copter/docs/common-radio-control-calibration.html), there is something that you may need to pay special attention to.  
> For roll, throttle and yaw channels, the green bars should move in the same direction as the transmitter’s physical sticks. For pitch, the green bar should move **in the opposite direction to the transmitter’s physical stick**.  
  
> If one of the green bars moves in the incorrect direction reverse the channel **in the transmitter itself**. If it is not possible to reverse the channel in the transmitter you may reverse the channel in ArduPilot by checking the “Reversed” checkbox (Plane and Rover only). If the checkbox is not visible it is possible to reverse the channel by directly **changing the RCx_REVERSED parameter** (where “x” is the input channel from 1 to 4).  
## 2. Transimitter setting  
* [Binding the receiver(FS-i6 & FS-IA6B receiver)](https://www.bilibili.com/video/BV14441157wN/?spm_id_from=333.788.recommend_more_video.0)  
Another video for [FS-i6 & FS-IA6 receiver](https://www.bilibili.com/video/BV1fz4y1d7t4?from=search&seid=11146832540957081139&spm_id_from=333.337.0.0)  
* [Assign radio switches to AUX channels](https://www.bilibili.com/video/av246229106/) (from 0'00'' to 2'50'')  
## 3. Warning "Hardware safety switch has not been pushed"  
If you don't have a safety switch, you can try to disable this pre-arm safety check. Please DO remember **SAFETY FIRST**.  
You can follow the [video](https://www.youtube.com/watch?v=vtd-IsWLqFc) here to disable it.  
BRD_SAFETYENABLE to 0  
## 4. Warning "Prearm: Battery 1 Low Voltage Failsafe"  
Setup--Optional Hardware--Battery Moniter--Monito  
Change it to **disable**.  
![](https://github.com/DDLdancer/OneWho_Wiki/blob/main/image/Warning_Battery_1_low_voltage_failsafe.jpg)  
![](https://github.com/DDLdancer/OneWho_Wiki/blob/main/image/Warning_Battery_1_low_voltage_failsafe(2).jpg)  
## 5. Set Motor Emergency Stop  
Config--Full Parameter List--Search for "**RCx_OPTION**"--Change parameter to **31**  
other settings [--->](https://ardupilot.org/copter/docs/common-auxiliary-functions.html#common-auxiliary-functions)  
## 6. [Pixhawk4 Pinouts](http://www.holybro.com/manual/Pixhawk4-Pinouts.pdf)  
## 7. [Pixhawk2.4.8 Pinouts](https://ardupilot.org/copter/docs/common-pixhawk-overview.html)  
## 8. GPS Pinouts  
![GPS Pinouts](https://github.com/DDLdancer/OneWho_Wiki/blob/main/image/GPS%E6%8E%A5%E5%8F%A3%E5%AE%9A%E4%B9%89.jpg)