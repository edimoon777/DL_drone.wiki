# 딥러닝 드론 제작을 위한 시뮬레이션 소프트웨어
_by Edimoon_
* 드론 개발을 위한 각종 시뮬레이션 소프트웨어들을 소개합니다.

## Airsim
   * 공식 사이트 : https://github.com/Microsoft/AirSim

1. [Unreal 설치방법](https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/index.html)  

2. [Airsim 설치방법](https://github.com/Microsoft/AirSim/blob/master/docs/build_linux.md)  

3. [Unreal 실행방법](https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/4/index.html)  
`~/UnrealEngine/Engine/Binaries/Linux/$ ./UE4Editor`

## Gazebo
   * 공식 사이트 : http://gazebosim.org/

## jMAVSim
   * 공식 사이트 : https://pixhawk.org/dev/hil/jmavsim
   * PX4 연동 : https://dev.px4.io/en/simulation/jmavsim.html
### jMAVSim 실행하기
링크 : https://dev.px4.io/kr/setup/building_px4.html
1. 소스 폴더 만들기
<code> mkdir -p ~/src </code>

2. git파일 동기화
<code> cd ~/src
git clone https://github.com/PX4/Firmware.git
</code>

3. 실행하기 *설치되어 있으면 여기서 실행하면 됨.
<code>cd Firmware
make posix jmavsim
</code>

4. 이륙하기
pxh> <code> commander takeoff </code>

## Rviz
   * 공식 사이트 : http://wiki.ros.org/rviz

## X-Plane (유료)
   * 공식 사이트 : http://www.x-plane.com/