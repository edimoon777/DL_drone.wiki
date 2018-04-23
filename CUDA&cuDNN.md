## 개발 환경
- Ubuntu 16.04 LTS
- 그래픽카드 : nVidia GTX1060 6GB

## 참고 사이트
https://yunsangq.github.io/articles/2017-02/Ubuntu-16.04(64bit),-CUDA-8.0,-cuDNN-5.1-Install

## nVidia 드라이버 업데이트
패키지 업데이트를 수행한다.
```
sudo apt-get update
sudo apt-get upgrade
```

그래픽 드라이버 업데이트를 위해 다음과 같이 실행한다.
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
```

완료되면 System Settings에 들어가서 Software & Updates -> Additional Drivers 탭으로 이동하자.  
CUDA 8.0은 최소 367.4x 이상의 드라이버가 필요하다. 
나는 384.130을 선택했다.  
  
재부팅이 완료되고 터미널에서   
```
nvidia-settings
```
를 입력하면 NVIDIA X Server Settings가 실행된다. 이러면 드라이버 설치가 완료된 것이다.  

## CUDA 설치


## CuDNN 설치




## Tensorflow 삭제 및 -gpu 설치 명령  
`pip uninstall tensorflow`  
`pip install tensorflow-gpu`  

## 설치 확인 방법
1. GPU & Tensorflow 확인 방법1 (추천기능 없음)  
`from tensorflow.python.client import device_lib`  
`print(device_lib.list_local_devices())`
</code>

2. GPU & Tensorflow 확인 방법2 (추천기능 포함)  
소스코드 : https://gist.github.com/mrry/ee5dbcfdd045fa48a27d56664411d41c

설치 방법 참고 사이트 : https://www.codingforentrepreneurs.com/blog/install-tensorflow-gpu-windows-cuda-cudnn/
