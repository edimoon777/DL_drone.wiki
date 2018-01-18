# 딥러닝 드론 제작을 위한 시뮬레이션 소프트웨어
_by Edimoon_
* 드론 개발을 위한 각종 시뮬레이션 소프트웨어들을 소개합니다.

## Airsim
   * 공식 사이트 : https://github.com/Microsoft/AirSim
<p><a href="https://youtu.be/-WfTr1-OBGQ" rel="nofollow"><img src="/Microsoft/AirSim/raw/master/docs/images/demo_video.png" alt="AirSim Drone Demo Video" style="max-width:100%;"></a></p>

* Tutorial 따라하기
    - AirSim 강화학습 : https://github.com/Microsoft/AirSim/blob/master/docs/reinforcement_learning.md
    - TensorFlow를 이용한 충돌회피 : https://github.com/simondlevy/AirSimTensorFlow

* 기타 자료
    - AirSim 공개 뉴스 : https://www.suasnews.com/2017/02/microsoft-launches-airsim-drone-simulator/
    - AirSim 상세 기술 논문 [(링크)](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/02/aerial-informatics-robotics.pdf)
    - AirSim을 이용한 프로젝트 : [SP02] Developing autonomous vehicles with AirSim [(링크)](https://www.slideshare.net/decode2017/sp02-developing-autonomous-vehicles-with-airsim)


***

## Gazebo
   * 공식 사이트 : http://gazebosim.org/  
![Gazebo](https://i.ytimg.com/vi/4he7mPV41Xc/maxresdefault.jpg)  

## jMAVSim
   * 공식 사이트 : https://pixhawk.org/dev/hil/jmavsim
   * PX4 연동 : https://dev.px4.io/en/simulation/jmavsim.html  
![jMAVSim](https://i.ytimg.com/vi/VigPu16NaAk/hqdefault.jpg)

### jMAVSim 실행하기
링크 : https://dev.px4.io/kr/setup/building_px4.html
1. 소스 폴더 만들기
<code> mkdir -p ~/src </code>

2. git파일 동기화
<code> cd ~/src
git clone https://github.com/PX4/Firmware.git
</code>

3. 실행하기 *설치되어 있으면 여기서 실행하면 됨.
<code>cd ~/src/Firmware
make posix jmavsim
</code>

4. 이륙하기
pxh> <code> commander takeoff </code>

## Rviz
시뮬레이션 S/W라기 보다는 센서 데이터를 표시해주는 도구  
   * 공식 사이트 : http://wiki.ros.org/rviz  
![Rviz](https://i.ytimg.com/vi/quqF5_ZE_fI/maxresdefault.jpg)

## X-Plane (유료)
   * 공식 사이트 : http://www.x-plane.com/  
![X-Plane](https://images-na.ssl-images-amazon.com/images/I/51pRHVe0ltL.jpg)