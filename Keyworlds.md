# 딥러닝 드론 제작을 위한 필수 키워드들
_by Edimoon_  

딥러닝 드론을 위해 필요한 소프트웨어 지식들을 열거해봅니다.  
아래 H/W, S/W를 자유자재로 다룰줄 알면 금방 만들 수 있을 텐데...  
본인이 다룰 줄 아는게 얼마나 되는지 체크해보세요.  

## 드론
* Edison : 인텔에서 출시한 드론용 고성능 보드
* Snap dragon flight : 퀄컴에서 출시한 드론용 고성능 보드
* Pixhawk : PX4 그룹에서 만든 비행제어 보드
* PX4  : 오픈 하드웨어, 소프트웨어, 최근 이 그룹은 인텔 등과 협력
* Ardupilot : 가장 오래된 오픈소스 그룹, 오토파일럿 기능 중심.
* Gazebo  : 리눅스의 로봇 시뮬레이션 S/W, 센서 등의 물리 엔진이 좋고 편하다고 알려져있음.
* MAVLink : 드론 통신 표준 프로토콜
* ROS : 로봇 통신 미들웨어
* QGroundControl : 가장 유명한 오픈소스 GCS S/W
* APM Mission Planner : 오픈소스 GCS S/W
* Cartographer : 구글에서 만든 SLAM 알고리즘, 최근 SLAM 분야를 평정했다고 함.
* DJI SDK : DJI 드론과 연동할 수 있는 개발자 패키지, iOS와 안드로이드만 지원 (온보드 SDK는 매트리스만 지원)
* Parrot SDK : ARDrone, Bebop드론과 연동할 수 있는 개발자 패키지 (MAVLINK로 연동, 온보드S/W Inner loop은 수정 못함) 


## 파이썬/딥러닝
* Python : 인터프리터식, 객체지향적, 동적 타이핑 대화형 고급 프로그래밍 언어
* Pycharm : 파이썬 개발환경
* Anaconda : Math, 그래픽 함수등이 포함된 파이썬 개발환경 ()
* Jupyter notebook : 파이썬 개발환경 (웹서버-클라이언트 개념) 아나콘다 설치시 사용.
* AWS : 아마존의 클라우딩 서비스
* Tensorflow : 구글 딥러닝 라이브러리
* Keras : 오픈소스 뉴럴네트워크 라이브러리로 다양한 딥러닝 라이브러리 위에서 프로그램 가능.
* CNTK (Cognitive Toolkit) : 마이크로소프트웨어 딥러닝 라이브러리
* Caffe : 버클리 대학에서 만든 딥러닝 프레임워크
* AlexNet : CNN 구조로 ImageNet 대회에서 에러율 16.4% 달성.
* ResNet : Short cut 개념을 도입하여 ImageNet에서 에러율 3.57% 달성 

## 고속 병렬 처리
* CUDA : nVidia GPU병렬 처리를 위한 API
* Jetson TX1/2 : 최근 nVidia에서 출시한 임베디드 GPU보드 (TX1은 맥스웰 256 CUDA 코어, TX2는 파스칼 256 CUDA 코어)
* AWS : 아마존의 클라우드 컴퓨팅 서비스  
* Azure(에저) : 마이크로소프트의 클라우드 컴퓨팅 서비스  

## 소프트웨어 개발환경
* AirSim : 마이크로소프트웨에서 '17년에 공개한 오픈소스 시뮬레이션 S/W
* Unreal : AirSim, 배그, 언리얼토너먼트 등을 구동하는 3D 엔진으로 현존하는 영상엔진 중 가장 현실적이라는 평이 있음.
* Unity : Unreal과 유사한 3D 엔진, Ubuntu GUI가 Unity로 만들어졌음.
* Visual Studio : 윈도우 기본 IDE
* CMake : AirSim 사용시 필요한 컴파일러
* Ubuntu : 리눅스 계열 중 가장 편리하고 대중적인 OS 

## 공통 개발환경
* gitHub : 소스코드 및 wiki 공동작업
* gitHub page : gitHub 자료로 웹페이지 제작
* SVN : 공동 개발
* Slack : 개발자 메신저
* Hangout

