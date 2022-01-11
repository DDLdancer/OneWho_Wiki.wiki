# 热身：利用笔记本摄像头识别、标定AprilTag  
## 1. AprilTag基本知识
这一部分简介可见这份教程的[**一到三**](https://zhuanlan.zhihu.com/p/381079949)  
## 2. AprilTag功能包使用
### 2.1 二维码生成
* 下载[Openmv](https://openmv.io/pages/download)这里选用的是linux版本  
* 找到下载的源文件，赋予运行权限  
`sudo chmod +x openmv-ide-linux-x86_64-2.6.5.run`（这里要修改为自己下载的版本名称）
* 在源文件下载的目录下运行  
`./openmv-ide-linux-x86_64-2.6.5.run`  
* 然后选择 工具---机器视觉---ApirlTag生成器---TAG36H11，在弹出的对话框中选择需要的标签数量和对应的ID(这里选择的是TAG36H11)  
* 安装apriltag、apriltag_ros软件包  
`mkdir -p ~/catkin_ws/src`                # Make a new workspace   
`cd ~/catkin_ws/src`                      # Navigate to the source space  
`git clone https://github.com/AprilRobotics/apriltag.git`      # Clone Apriltag library  
`git clone https://github.com/AprilRobotics/apriltag_ros.git`  # Clone Apriltag ROS wrapper    
* 安装usb_cam软件包  
`git clone https://github.com/bosch-ros-pkg/usb_cam.git`
* 编译  
`cd ~/catkin_ws`                          # Navigate to the workspace  
`rosdep install --from-paths src --ignore-src -r -y`  # Install any missing packages  
`catkin build`    # Build all packages in the workspace (catkin_make_isolated will work also)
* 测试linux下自己笔记本的摄像头  
`sudo apt-get install cheese`  
`cheese`  
* 安装标定功能包  
`sudo apt-get install ros-melodic-camera-calibration`  
* 启动ROS  
`roscore`  
* 打开一个新终端，先进入/catkin_ws/src/apriltag_ros/launch文件夹，再运行usb_cam中的launch文件，如果可以成功运行看到图像则安装成功。   
`roslaunch usb_cam usb_cam-test.launch`  
* 标定时，先运行如下命令。再利用已有的棋盘格进行标定。  
`rosrun camera_calibration cameracalibrator.py --size 8x5 --square 0.028 image:=/usb_cam/image_raw camera:=/usb_cam`  
size：棋盘内角点的个数，行*列  
square：一个格子的边长，单位是m  
image：摄像头发布的图像话题明  
camera：相机名  
* 

# AprilTag精准降落
参考资料：  
1. [Precision Landing with Realsense T265 Camera and AprilTag - Part ½](https://discuss.ardupilot.org/t/precision-landing-with-realsense-t265-camera-and-apriltag-part-1-2/48978)  
2. [Precision Landing with ROS, Realsense T265 Camera and AprilTag 3 - Part 2⁄2](https://discuss.ardupilot.org/t/precision-landing-with-ros-realsense-t265-camera-and-apriltag-3-part-2-2/51493)  