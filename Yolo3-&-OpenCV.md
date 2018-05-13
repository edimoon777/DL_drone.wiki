# 중요 사이트
- YOLO사이트 : https://pjreddie.com/darknet/yolo/  
- OpenCV 설치 참고 사이트 : http://webnautes.tistory.com/1030  
>libqt5-dev 설치 안되는 경우, 아래 사이트를 참고해서 qtdeclarative5-dev를 설치한다.  
https://prognotes.net/2016/11/install-qt-5-development-tools-linux/  


```
$ cd opencv/opencv-3.4.0/build  
$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
-D CMAKE_INSTALL_PREFIX=/usr/local \
-D WITH_TBB=OFF \
-D WITH_IPP=OFF \
-D WITH_1394=OFF \
-D BUILD_WITH_DEBUG_INFO=OFF \
-D BUILD_DOCS=OFF \
-D INSTALL_C_EXAMPLES=ON \
-D INSTALL_PYTHON_EXAMPLES=ON \
-D BUILD_EXAMPLES=OFF \
-D BUILD_TESTS=OFF \
-D BUILD_PERF_TESTS=OFF \
-D WITH_QT=ON \
-D WITH_OPENGL=ON \
-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.4.0/modules \
-D WITH_V4L=ON  \
-D WITH_FFMPEG=ON \
-D WITH_XINE=ON \
-D BUILD_NEW_PYTHON_SUPPORT=ON \
../
```

sudo apt-get install python-opencv  

에러 발생시 처리방법 1
```  
sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```
