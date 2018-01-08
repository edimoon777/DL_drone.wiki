# 딥러닝 드론 제작을 위한 FC보드 비교
_by Edimoon_
* 드론용 비행제어 보드를 소개합니다.
* 비행제어 보드는 IMU와 Autopilot이 탑재되는 보드입니다.

## 오픈 하드웨어
### Pixhawk
   * 공식 사이트 : https://pixhawk.org/
   * PX4 지원 사이트 :  https://docs.px4.io/en/flight_controller/pixhawk_series.html  
   * 특징
     - 개발자 수 가장 많음.
     - CPU : ARM Cortex M4, 168MHz
     - RAM : 256KB

|  Pixhawk | Pixhawk 2.1|
|:--------:|:----------:|
|![Pixhawk](https://images-na.ssl-images-amazon.com/images/I/412SSHeT5gL._SY300_.jpg)|![Pixhawk2](http://store.jdrones.com/v/vspfiles/photos/pixhawkv2-2.jpg)|

* Pixhawk과 Pixhawk2.1 비교  
![Pixhawk vs Pixhawk 2](http://cfile25.uf.tistory.com/image/251B323658201A5129B4E1)

### Beagle Bone Blue
   * 공식 사이트 : https://beagleboard.org/blue
   * Ardupilot 사이트 : http://ardupilot.org/copter/docs/common-beagle-bone-blue.html  
   * 특징
     - 리눅스 사용
     - CPU : ARM Cortex-A8, 1GHz
     - RAM : DDR3 512MB
![BeagleBone Blue](https://www.electronicproducts.com/uploadedImages/Board_Level_Products/Single_Board_Computer/BeagleBoard_Blue_Arrow.PNG)

### Erle-Brain
   * 공식 사이트 : https://erlerobotics.com/blog/
   * Ardupilot 사이트 : http://ardupilot.org/copter/docs/common-erle-brain-linux-autopilot.html  
   * 특징
     - 확인 중  
![Erle-Brain3](https://static.wixstatic.com/media/6f0857_339ee5200ff84a269e61e43832cf4bd7~mv2.png/v1/fill/w_407,h_407,q_85,usm_0.66_1.00_0.01/6f0857_339ee5200ff84a269e61e43832cf4bd7~mv2.png)

##
## 비공개 하드웨어   
### DJI A3/N3
  * DJI SDK 지원 제품 : https://developer.dji.com/products/

### Navio2+Raspberry Pi 
   * PX4 지원 사이트 : https://docs.px4.io/en/flight_controller/raspberry_pi_navio2.html
   * Ardupilot 사이트 : http://ardupilot.org/copter/docs/common-navio2-overview.html

### Parrot Bebop
   * Ardupilot 사이트 : http://ardupilot.org/copter/docs/parrot-bebop-autopilot.html

### Intel Aero RTF
   * Ardupilot 사이트 : http://ardupilot.org/copter/docs/common-intel-aero-rtf.html


### Qualcomm Snapdragon
   * Ardupilot 사이트 : http://ardupilot.org/copter/docs/common-qualcomm-snapdragon-flight-kit.html
