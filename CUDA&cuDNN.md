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
