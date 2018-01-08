# 딥러닝 드론 제작을 위한 플랫폼 비교
_by Edimoon_
  
 1. 완제품 기준으로만 비교하였으며, DIY로 제작하는 분은 FC보드 페이지를 참고하세요.
 2. 가격은 Amazon의 단품 기준입니다. (Intel 드론은 키트)

## Parrot AR Drone ($170)
  * Parrot 공식 사이트 : https://www.parrot.com/global/drones/parrot-ardrone-20-elite-edition
  * Parrot 개발자 사이트 : http://developer.parrot.com/products.html
  * 장점
    - 저렴함 (중고는 10만원 내외로 구매 가능)
    - 영상인식, SLAM, 군집 비행 등 적용사례 가장 많음(논문 및 오픈소스도 많음).
    - Matlab 라이브러리 및 예제도 많음.            
  * 단점 
    - Inner loop 수정 불가
    - SDK가 옛날 버전이라 최신 리눅스 호환성 문제 확인 필요.
    - GPS 없음
    - 페이로드 제약(추가 페이로드 거의 불가)   
  * 종합
    - 딥러닝 및 영상처리 알고리즘은 노트북에서 개발하고, Wi-fi로 자세 명령만 전송하도록 구축 가능.
    - 저렴하므로 초보자가 드론을 이용한 영상처리, SLAM 알고리즘 개발에 적합함.

![AR.Drone](https://www.parrot.com/global/sites/default/files/styles/product_teaser_display/public/ps/3029-large-parrot-3029jpg.jpg?itok=MpXbCuWU) 


## Parrot Bebop 2 ($330)
  * 공식 사이트 : https://www.parrot.com/global/drones/parrot-bebop-2
  * Parrot 개발자 사이트 : http://developer.parrot.com/docs/bebop/
  * PX4 지원 사이트 : https://docs.px4.io/en/flight_controller/bebop.html
  * 장점
    - AR.Drone 대비 최신 버전 지원(현재 SDK 3 지원 중)
    - GPS 내장. 
  * 단점 
    - Inner loop 수정 불가
    - 공식 SDK는 iOS, Android, Unix만 지원, **윈도우 불가**, Ubuntu 확인 필요.
    - 호버링 성능 낮은 편 (DJI대비)
  * 종합
    - AR.Drone 대비 성능은 좋으나 개발 관점에서 큰 이득이 없어 보임.
    - 특히, SDK가 iOS와 Android만 지원하여 매우 제한적일 것 같음.
      단, MAVLink를 지원하는 것 같으니 가능할 수도 있음.

![Bebop2](https://www.parrot.com/global/sites/default/files/styles/product_teaser_display/public/ps/3495-large-parrot-3495jpg.jpg?itok=TGE8SI4T)


## Bitcraze Crazyflie 2.0 ($180)
  * 공식 사이트 : https://www.bitcraze.io/crazyflie-2/
  * PX4 지원 사이트 : https://docs.px4.io/en/flight_controller/crazyflie2.html
  * ! UPENN GRASP Lab 쿠마 교수님의 실내 군집 비행에 사용된 드론 ([동영상](https://www.youtube.com/watch?v=YQIMGV5vtd4))
  * 장점
    - 초소형으로 실내 비행 유리
    - 저렴
    - PX4 오픈소스 지원
  * 단점 
    - 영상 송/수신 별도 모듈 장착 필요(페이로드 제한)
  * 종합
    - 실내에서 재미삼아 코드 수정해서 제어기 테스트 용으로 좋음.
    - 딥러닝을 위한 카메라 및 영상전송 기능을 구현하기엔 기체가 너무 작고 체공 시간이 매우 짧음(7분).

![Crazyflie 2.0](https://www.bitcraze.io/images/Crazyflie2.0/Crazyflie2.0-585px.JPG)

## 3DR Solo (단품 $320, 김벌포함 $490) 
  * 공식 사이트 : https://3dr.com/solo-drone/
  * 제품 사양 : https://3dr.com/blog/solo-specs-just-the-facts-14480cb55722/
  * 개발자 사이트 : https://dev.3dr.com/index.html
  * Ardupilot : http://ardupilot.org/dev/docs/solo.html
  * 장점
    - Pixhawk 2 탑재 ([시스템 아키텍쳐](https://dev.3dr.com/concept-architecture.html))
    - 성능 대비 저렴 (단종 때문에 중고가 낮은 편)
  * 단점
    - 제품 출시 중단 (향후 지원 가능 여부 불확실, 여유 부품 구매 필수)
    - 국내 가격은 높은 편.
  * 종합
    - Pixhawk 2를 내장하고 있어 가격 대비 상당히 좋은 플랫폼으로 판단됨.
    - 일반적인 Pixhawk2와 동일하게 사용할 수 있는지 여부는 확인이 필요함.
    - 오픈소스라 초기에 국내 드론 업체들이 많이 연구했다고 함(탑재코드 수정 가능?)

![3DR Solo](https://s-media-cache-ak0.pinimg.com/originals/e9/5a/b5/e95ab5b7156014de43a2d3162fd42132.jpg)

## 3DR Iris+ ($650)
  * 공식 사이트 : 없음.
  * 리뷰 사이트 : http://mydronelab.com/reviews/3dr-iris-plus.html
  * 장점
    - Pixhawk이 탑재되므로 pixhawk 호환 모듈 모두 사용 가능.
    - 페이로드 적절함
   
  * 단점
    - 비용 부담.
    - 단종되어 부품 미리 수급해야 함.
    - DJI 부품과 Pixhawk을 이용한 유사 제품 많음.

  * 종합
    - 오픈소스 기반인 Pixhawk가 탑재되어 있어 곧바로 소스 수정하여 비행 가능.
    - nVidia보드와 연동한 딥러닝 기반의 TrailNet과 동일한 시스템 [nVidia Redtail Project](https://github.com/NVIDIA-Jetson/redtail/wiki)

![3DR Iris](https://cdn.shopify.com/s/files/1/0133/2492/products/Iris__White_600x600.jpg?v=1419543241)


## Intel Aero Ready To Fly(RTF) Drone ($1,100)
  * 공식 사이트 : https://software.intel.com/en-us/aero/drone-kit
  * PX4 개발자 사이트 : https://docs.px4.io/en/flight_controller/intel_aero.html
  * 장점
    - intel Edison 보드 기본 탑재 (PX4 연동)
    - 인텔 리얼센스 기본 장착
  * 단점
    - 고가임.
    - 해외 직구로만 구입 가능
  * 종합
    - Intel Edison을 중심으로 영상처리와 SLAM을 연구할 경우에 가장 빨리 비행 실험을 할 수 있는 방법임.
 

![Intel ARFD](https://docs.px4.io/assets/hardware/intel_aero/intel-aero-rtf.jpg)

## DJI Matrice series ($3,300~)
  * 공식 사이트 :https://www.dji.com/kr/matrice100
  * 장점
    - Onboard SDK 지원(탑재 소프트웨어 수정 가능).
    - 페이로드 큰 편임.    
    - 센서 및 제어 성능 우수.
  * 단점
    - 매우 고가임.
  * 종합
    - DJI STK를 사용할 수 있고, 성능 좋은 플랫폼이지만 매우 고가이므로 검토 자체가 무의미함.
    - Mobile SDK는 DJI 드론 전 제품에 적용 가능하나 iOS9+ 과 Android만 지원함.

![Matrice 100](https://product1.djicdn.com/uploads/photos/3521/medium_p1.jpg)


# 사양 비교

|Spec.        |  AR.Drone  |   Bebop2   |Crazyflie 2.0|    Solo    |    Iris+   | Intel Aero |
|:-----------:|:----------:|:----------:|:-----------:|:----------:|:----------:|:----------:|
| Max Weight  |   420g     |    500g    |      27g    |   1,800g   |   1,282g   |   1,900g   |
| Endurance   |   12 min   |   25 min   |      7 min  |   25 min   |   20 min   |    20 min  |
| FC          | Parrot     |    Parrot  |      PX4    |  Pixhawk2  |   Pixhawk  | PX4+Edison |
| Processor   | ARM A8     | Dual core  |  Cortex-M4F | Cortex-M4F | Cortex-M4F | Cortex-M4F |
| Camera      |   720p     |   1080p    |      X      |   Option   |   Option   |   Option   |
| GPS         | X          |      O     |      X      |      O     |      O     |      O     |
| Datalink    | Wi-Fi      |    Wi-Fi   |    Wi-Fi    |    Wi-Fi   |     UHF    |    Wi-Fi   |
| Inner loop  | Close      |  Close     |   Open      |    Open    |    Open    |   Open     | 
| SDK Windows |    O       |    X       |     ?       |      O     |     O      |      O     |
| SDK iOS     |    O       |    O       |     ?       |      O     |     O      |      O     |
| SDK Linux   |    ?       |    ?       |     ?       |      ?     |     ?      |      ?     |
| MAVLink     |    O       |    O       |     ?       |      ?     |     O      |      O     |
| ROS Support |    ?       |    ?       |     ?       |      ?     |     O      |      ?     |
| Price       | $170       |     $330   |     $180    |     $320   |     $650   |   $1,100   |
