# ROS와 MAVLink 설치 방법 
_by Edimoon_
> Ubuntu 16.04LTS, ROS Kinetic, Gazebo 7.0 기준입니다.

## ROS 설치  
* ROS Kinetic 설치법 : http://wiki.ros.org/kinetic/Installation/Ubuntu   
* 모두의 연구소 링크 : http://www.modulabs.co.kr/index.php?mid=board_GDCH80&page=2&document_srl=1562  

1. Setup your sources.list 
Setup your computer to accept software from packages.ros.org.  
`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

2. Setup your keys  
`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`

3. Installation  
`sudo apt-get update`  
Desktop-Full 버전을 설치합니다. 다른 버전은 홈페이지 참고하세요.  
`sudo apt-get install ros-kinetic-desktop-full`

  * 기타. 사용가능한 패키지 찾는 방법  
  `apt-cache search ros-kinetic`

4. Initialize rosdep  
Before you can use ROS, you will need to initialize rosdep. rosdep enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS.  
`sudo rosdep init`  
`rosdep update`  

5. Environment setup
It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:  
`echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`  
`source ~/.bashrc`

6. Dependencies for building packages  
`sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential`  


## Gazebo 설치 
### 방법1. 자동설치  
* PX4 개발자 사이트 : https://dev.px4.io/en/setup/dev_env_linux.html#jmavsimgazebo-simulation  
To install the Gazebo and jMAVSim simulators:  
Download [ubuntu_sim.sh](https://raw.githubusercontent.com/PX4/Devguide/master/build_scripts/ubuntu_sim.sh).  
Run the script in a bash shell:  
`source ubuntu_sim.sh`

### 방법2. 수동설치
* Gazebo 사이트 : http://gazebosim.org/  
* 모두의 연구소 : http://www.modulabs.co.kr/board_GDCH80/1567  

1. Setup your computer to accept software from packages.osrfoundation.org.  
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list  

2. Setup keys  
`wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -`  

3. 설치되어 있는 Gazebo 삭제  
`sudo apt-get remove .*gazebo.* && sudo apt-get update`  
 
4. Gazebo 설치    
`sudo apt-get install gazebo7`  

5. install extra package
For developers that work on top of Gazebo, one extra package  
`sudo apt-get install libgazebo7-dev`  

## MAVROS 설치  
#### 방법1. 자동 설치  
* PX4 개발자 사이트 : https://dev.px4.io/kr/setup/dev_env_linux.html  
Download [ubuntu_sim_ros_gazebo.sh](https://raw.githubusercontent.com/PX4/Devguide/master/build_scripts/ubuntu_sim_ros_gazebo.sh).  
Run the script in a bash shell:  
`source ubuntu_sim_ros_gazebo.sh`

#### 방법2. 수동 설치  
* 모두의 연구소 : http://www.modulabs.co.kr/board_GDCH80/1886  

1. gazebo_ros_pkgs설치  
`sudo apt-get install ros-indigo-gazebo6-ros-pkgs`  

2. MAVROS 설치  
`sudo apt-get install ros-kinetic-mavros ros-kinetic-mavros-extras`

## Gazebo 실행해보기  
PX4 사이트 : https://dev.px4.io/kr/simulation/gazebo.html  