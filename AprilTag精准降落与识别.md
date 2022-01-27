![t265_odom](https://github.com/DDLdancer/OneWho_Wiki/raw/main/image/t265_odom.png)
# 热身：利用笔记本摄像头识别、标定AprilTag  
## 1. AprilTag基本知识
这一部分简介可见这份教程的[**一到三**](https://zhuanlan.zhihu.com/p/381079949)  
## 2. AprilTag功能包使用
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
* 标定时，先运行如下命令。再利用已有的棋盘格进行标定（打印一张A4）。  
`rosrun camera_calibration cameracalibrator.py --size 8x5 --square 0.026 image:=/usb_cam/image_raw camera:=/usb_cam`  
size：棋盘内角点的个数，行*列（8x5中间不能用“*”，是字母“x”；数角点！！）  
square：一个格子的边长，单位是m  
image：摄像头发布的图像话题明（此处需要根据实际情况修改为自己相机发布的话题，可以通过 rostopic list 查看）  
camera：相机名  
* 标定  
为了达到良好的标定效果，需要在摄像机周围移动标定板，并完成以下基本需求：  
（1）移动标定板到画面的最左、右，最上、下方。  
（2）移动标定板到视野的最近和最远处。  
（3）移动标定板使其充满整个画面。  
（4）保持标定板倾斜状态并使其移动到画面的最左、右，最上、下方 。  
当标定板移动到画面的最左、右方时，此时，窗口的x会达到最小或满值。同理，y指示标定板的在画面的上下位置，size表示标定板在视野中的距离，也可以理解为标定板离摄像头的远近。skew为标定板在视野中的倾斜位置。每次移动之后，请保持标定板不动直到窗口出现高亮提示。  
直到条形变为绿色。当calibrate按钮亮起时，代表已经有足够的数据进行摄像头的标定，此时请按下calibrate并等待一分钟左右，标定界面会变成灰色，无法进行操作，属于正常情况。然后点击save，再点击COMMIT。  
* 启动apriltag_ros  
可以参考此处[2.2 运行AprilTag_ros包](https://blog.csdn.net/weixin_41866783/article/details/119632574)  
* 启动rqt_image_view  
`rqt_image_view`  
话题选择 /tag_detectios_image，就可以观看到带有标签高亮的图像  
* 启动rviz  
`rosrun rviz rviz`  
将固定坐标设置为 相机的坐标系（这里为 /usb_cam），并且[添加TF模块](https://blog.csdn.net/liweibin1994/article/details/53115639?utm_medium=distribute.pc_aggpage_search_result.none-task-blog-2~aggregatepage~first_rank_ecpm_v1~rank_v31_ecpm-2-53115639.pc_agg_new_rank&utm_term=rviz%E6%80%8E%E4%B9%88%E6%98%BE%E7%A4%BATF&spm=1000.2123.3001.4430)，就可以实时看见每个tag相对于相机的位置和方向了  


# AprilTag精准降落
## 参考资料：  
1. [Integration of ArduPilot and VIO tracking camera](https://discuss.ardupilot.org/t/integration-of-ardupilot-and-vio-tracking-camera-part-2-complete-installation-and-indoor-non-gps-flights/43405)
2. [Precision Landing with Realsense T265 Camera and AprilTag - Part ½](https://discuss.ardupilot.org/t/precision-landing-with-realsense-t265-camera-and-apriltag-part-1-2/48978)  
3. [Precision Landing with ROS, Realsense T265 Camera and AprilTag 3 - Part 2⁄2](https://discuss.ardupilot.org/t/precision-landing-with-ros-realsense-t265-camera-and-apriltag-3-part-2-2/51493)  
4. [Integration of ArduPilot and VIO tracking camera (Part 4): non-ROS bridge to MAVLink in Python](https://discuss.ardupilot.org/t/integration-of-ardupilot-and-vio-tracking-camera-part-4-non-ros-bridge-to-mavlink-in-python/44001)
## 注意事项：
1. 在参考资料4中，“3. ArduPilot parameters”部分需要注意，调参时应该根据自己飞控固件版本进行，若为V4.1.0则需根据如下[链接](https://ardupilot.org/copter/docs/common-vio-tracking-camera.html)中Configure ArduPilot的For ArduPilot-4.1 (and later)部分完成调试。  

# 无人机识别AprilTag自主飞行
## 1. [搭建环境](https://ardupilot.org/dev/docs/building-setup-linux.html)  
注意**Cloning with the command line**步骤不要落下  
```
cd ardupilot
git submodule update --init --recursive
```
 **Add some directories to your search path (Facultative)** 一步也许要做，需要添加$PATH  
## 2. [SITL学习](https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html#sitl-simulator-software-in-the-loop)  
## 3. [Dronekit Learning](https://dronekit-python.readthedocs.io/en/latest/about/index.html)  
可能问题1：如果在运行examples时遇到了SITL下模拟无人机无法起飞的状况，原因可能是如这个[问题讨论](https://github.com/dronekit/dronekit-python/issues/1083#issuecomment-761582531)所述。可尝试如下操作：  
```
sudo pip uninstall pymavlink  #this removes the buggy version 
sudo pip install pymavlink==2.4.8
```  
如果报错  
```
ERROR: Error while checking for conflicts. Please file an issue on pip's issue tracker: https://github.com/pypa/pip/issues/new                           
Traceback (most recent call last):                                                                                                                       
  File "/usr/local/lib/python2.7/dist-packages/pip/_internal/commands/install.py", line 518, in _determine_conflicts                                     
    return check_install_conflicts(to_install)                                                                                                           
  File "/usr/local/lib/python2.7/dist-packages/pip/_internal/operations/check.py", line 105, in check_install_conflicts                                  
    package_set, _ = create_package_set_from_installed()                                                                                                 
  File "/usr/local/lib/python2.7/dist-packages/pip/_internal/operations/check.py", line 47, in create_package_set_from_installed                         
    package_set[name] = PackageDetails(dist.version, dist.requires())                                                                                    
  File "/usr/local/lib/python2.7/dist-packages/pip/_vendor/pkg_resources/__init__.py", line 2736, in requires                                            
    dm = self._dep_map                                                                                                                                   
  File "/usr/local/lib/python2.7/dist-packages/pip/_vendor/pkg_resources/__init__.py", line 3023, in _dep_map                                            
    self.__dep_map = self._compute_dependencies()                                                                                                        
  File "/usr/local/lib/python2.7/dist-packages/pip/_vendor/pkg_resources/__init__.py", line 3032, in _compute_dependencies                               
    for req in self._parsed_pkg_info.get_all('Requires-Dist') or []:                                                                                     
  File "/usr/local/lib/python2.7/dist-packages/pip/_vendor/pkg_resources/__init__.py", line 3014, in _parsed_pkg_info                                    
    metadata = self.get_metadata(self.PKG_INFO)                                                                                                          
  File "/usr/local/lib/python2.7/dist-packages/pip/_vendor/pkg_resources/__init__.py", line 1420, in get_metadata                                        
    value = self._get(path)                                                                                                                              
  File "/usr/local/lib/python2.7/dist-packages/pip/_vendor/pkg_resources/__init__.py", line 1616, in _get                                                
    with open(path, 'rb') as stream:                                                                                                                     
IOError: [Errno 2] No such file or directory: '/home/hauser/.local/lib/python2.7/site-packages/pymavlink-2.4.19.dist-info/METADATA'                      
Installing collected packages: pymavlink                                                                                                                 
  Attempting uninstall: pymavlink                                                                                                                        
    Found existing installation: pymavlink 2.4.19                                                                                                        
ERROR: Could not install packages due to an EnvironmentError: [Errno 2] No such file or directory: '/home/hauser/.local/lib/python2.7/site-packages/pymav
link-2.4.19.dist-info/RECORD'                          
```
可以尝试如下链接中的解决方案：[链接](https://github.com/googleapis/google-cloud-python/issues/6647#issuecomment-462816835)

# 注意事项：
## 1.室内飞行需要额外的传感器以保证Altitude的准确性（仅用T265并不可靠）  
此处我们以TFmini plus单点激光雷达为例，可根据这个[教程](https://ardupilot.org/copter/docs/common-benewake-tfmini-lidar.html)进行配置。如果使用pixhawk4需要使用UART串口，但同样使用的是SERIAL4，故基本流程和教程中一致。此外还应修改EKF参数，以使飞控可以用上传感器数据。