# 딥러닝 드론 제작을 위한 시뮬레이션 소프트웨어
_by Edimoon_
* 드론 개발을 위한 각종 시뮬레이션 소프트웨어들을 소개합니다.

## Airsim
   * 공식 사이트 : https://github.com/Microsoft/AirSim
<p><a href="https://youtu.be/-WfTr1-OBGQ" rel="nofollow"><img src="/Microsoft/AirSim/raw/master/docs/images/demo_video.png" alt="AirSim Drone Demo Video" style="max-width:100%;"></a></p>

1. Unreal Engine 설치방법 [(링크)](https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/index.html)  
<pre><code>     # go to folder where you clone GitHub projects
     git clone -b 4.17 https://github.com/EpicGames/UnrealEngine.git
     cd UnrealEngine
     # few times Epic folks broke the build so we will get commit that works
     git checkout af96417313a908b20621a443175ba91683c238c8
     ./Setup.sh
     ./GenerateProjectFiles.sh
     make    ## 1시간 이상 소요됨.
</code></pre>

2. Airsim 설치방법 [(링크)](https://github.com/Microsoft/AirSim/blob/master/docs/build_linux.md)  
<pre><code>     # go to folder where you clone GitHub projects
     git clone https://github.com/Microsoft/AirSim.git
     cd AirSim
     ./setup.sh
     ./build.sh
</code></pre>

3. Unreal 실행방법 [(링크)](https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/4/index.html)  
`~/UnrealEngine/Engine/Binaries/Linux/$ ./UE4Editor`

4. Airsim 실행방법 [(링크)](https://github.com/Microsoft/AirSim/blob/master/docs/unreal_blocks.md)  
    - Unreal에서 Blocks 프로젝트를 선택  
      `AirSim/Unreal/Environments/Blocks/Blocks.uproject`
    - '플레이' 선택

5. 시너리 추가 방법
https://github.com/Microsoft/AirSim/blob/master/docs/unreal_custenv.md

6. Tutorial 따라하기
    - AirSim 강화학습 : https://github.com/Microsoft/AirSim/blob/master/docs/reinforcement_learning.md
    - TensorFlow를 이용한 충돌회피 : https://github.com/simondlevy/AirSimTensorFlow

7. 기타 자료
    - AirSim 공개 뉴스 : https://www.suasnews.com/2017/02/microsoft-launches-airsim-drone-simulator/
    - AirSim 상세 기술 논문 [(링크)](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/02/aerial-informatics-robotics.pdf)
    - AirSim을 이용한 프로젝트 : [SP02] Developing autonomous vehicles with AirSim [(링크)](https://www.slideshare.net/decode2017/sp02-developing-autonomous-vehicles-with-airsim)

8. Windows에서 설치하기 [(링크)](https://github.com/Microsoft/AirSim/blob/master/docs/build_windows.md)
    * Epic game launcher 설치
    * 4.16 엔진 설치 (약 4GB 다운로드 필요, 4.18 버전은 약 6G 필요)
    * Visual Studio Community 2015 with Update 3 설치 [(링크)](https://my.visualstudio.com/Downloads?PId=2226)

9. Windows에서 라이브러리 추가하기
    * Unreal 언어 설정을 English로 수정해야 함. 한글인 경우 경로가 한글로 생성되어 컴파일 과정에서 에러 발생함.
    * 학습 탭에서 'Landscape Mountains' 프로젝트 생성.

***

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
<code>cd ~/src/Firmware
make posix jmavsim
</code>

4. 이륙하기
pxh> <code> commander takeoff </code>

## Rviz
   * 공식 사이트 : http://wiki.ros.org/rviz

## X-Plane (유료)
   * 공식 사이트 : http://www.x-plane.com/
