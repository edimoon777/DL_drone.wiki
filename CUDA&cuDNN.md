## 개발 환경
- Ubuntu 16.04 LTS
- 그래픽카드 : nVidia GTX1060 6GB
- 그래픽 드라이버 : v384.130
- CUDA : v8.0
- cuDNN : v7.1

## 참고 사이트
https://yunsangq.github.io/articles/2017-02/Ubuntu-16.04(64bit),-CUDA-8.0,-cuDNN-5.1-Install

##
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

##
## CUDA 설치
nVidia에서 CUDA 설치파일을 다운로드한다.  
Linux >> x86_64 >> Ubuntu >> 16.04 >> runfile(local) 옵션 선택  
https://developer.nvidia.com/cuda-80-ga2-download-archive  

다운받은 폴더에서 설치 파일을 아래와 같이 실행한다.  
```
cd Downloads
sudo sh cuda_8.0.61_375.26_linux.run
```

실행하면 End User License Agreement가 나오게 되는데 이때 Ctrl+c를 누르면 다음과 같은 질문이 나오고
> accept/decline/quit: accept  
> 이후엔 옵션을 설정하는 부분으로  
> Install NVIDIA Accelerated Graphics Driver for Linu….?이 질문은 이미 위에서 설치했기 때문에   
> (y)es/(n)o/(q)uit: n  
> Install the CUDA 8.0 Toolkit? 당연히 대답은  
> (y)es/(n)o/(q)uit: y  
> Enter Toolkit Location [ default is /usr/local/cuda-8.0 ]:  
> 엔터를 쳐서 default를 사용한다.  
> Do you want to install a symbolic link at /usr/local/cuda?  
> (y)es/(n)o/(q)uit: y  
> Install the CUDA 8.0 Samples?  
> (y)es/(n)o/(q)uit: y  
> Enter CUDA Samples Location [ default is /home/사용자 이름 ]:  
> 엔터를 쳐서 default를 사용한다.  

설치가 진행되고 끝나면 Summary를 통해 결과를 확인할 수 있다. 우리가 확인해야할 Summary는
```
Driver: Not Selected
Toolkit: Installed in /usr/local/cuda-8.0
Samples: Installed in /home/사용자 이름
```
이런 내용이 나오면 설치가 정상적으로 완료된 것이다.

이제 PATH variable을 설정해야한다.
```
export PATH=/usr/local/cuda-8.0/bin${PATH:+:${PATH}}$
export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
source ~/.bashrc
nvcc --version
```
이렇게 출력되면 정상적으로 설치된 것이다.
```
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2016 NVIDIA Corporation
Built on Tue_Jan_10_13:22:03_CST_2017
Cuda compilation tools, release 8.0, V8.0.61
```
> 재부팅하여 nvcc --version을 했을 때, 'nvcc'가 설치되어 있지 않다고 나오는 경우는 아래와 같이 수동으로 경로를 추가한다.  
> https://askubuntu.com/questions/885610/nvcc-version-command-says-nvcc-is-not-installed  
> nano /home/<username>/.bashrc 로 파일을 연다.  <username>부분에 현재 유저이름을 적는다.  
> 위 경로를 추가한다.  
> ctrl+o   --> save  
> enter    --> accept changes  
> ctrl+x   --> close editor  
> source .bashrc  

### CUDA 설치 테스트 방법  
NVIDIA_CUDA-8.0_Samples 폴더에서 `make` 를 실행하여 컴파일한다. 
'Finished building CUDA samples'가 나오면 성공이다.  

이제 생성된 샘플을 실행해보자.  
```
$ cd 0_Simple/asyncAPI/
$ ./asyncAPI
```
아래와 비슷하게 나오면 CUDA 설치 성공이다.
```
[./asyncAPI] - Starting...  
GPU Device 0: "GeForce GTX 1060 with Max-Q Design" with compute capability 6.1  
CUDA device [GeForce GTX 1060 with Max-Q Design]  
time spent executing by the GPU: 11.91  
time spent by CPU in CUDA calls: 0.03  
CPU executed 45351 iterations while waiting for GPU to finish  
```

##
## CuDNN 설치
cuDNN Download 에서 cuDNN v7.1과 CUDA 8.0에 해당하는 버튼을 누르고 cuDNN v7.1.3 Library for Linux를 클릭해 다운받는다.  
https://developer.nvidia.com/rdp/cudnn-download  

터미널에서 아래와 같이 압축을 풀고 파일을 복사한다.
```
cd <다운로드 경로>
sudo tar -xzvf cudnn-8.0-linux-x64-v7.1.tgz
cd cuda
sudo cp include/cudnn.h /usr/local/cuda/include
sudo cp lib64/libcudnn* /usr/local/cuda/lib64
sudo chmod a+r /usr/local/cuda/lib64/libcudnn*
```

정상 설치여부를 확인하기 위해 아래와 같이 입력한다.  
참고로 cat 은 파일을 열어보는 명령어이다.  
```
cat /usr/local/cuda/include/cudnn.h | grep CUDNN_MAJOR -A 2
```
이때 출력 화면에 아래와 같이 CUDNN_MAJOR가 포함되어 있으면 제대로 설치된 것이다.
```
#define CUDNN_MAJOR 7
#define CUDNN_MINOR 1
#define CUDNN_PATCHLEVEL 3
--
#define CUDNN_VERSION    (CUDNN_MAJOR * 1000 + CUDNN_MINOR * 100 + CUDNN_PATCHLEVEL)
#include "driver_types.h"
```


## Tensorflow 삭제 및 -gpu 설치 명령  
`pip uninstall tensorflow`  
`pip install tensorflow-gpu`  
> pip가 설치되어 있지 않은 경우는 `sudo apt-get install pip`로 pip를 설치한다.  

## 설치 확인 방법
1. GPU & Tensorflow 확인 방법1 (추천기능 없음)  
`from tensorflow.python.client import device_lib`  
`print(device_lib.list_local_devices())`
</code>

2. GPU & Tensorflow 확인 방법2 (추천기능 포함)  
소스코드 : https://gist.github.com/mrry/ee5dbcfdd045fa48a27d56664411d41c

설치 방법 참고 사이트 : https://www.codingforentrepreneurs.com/blog/install-tensorflow-gpu-windows-cuda-cudnn/
