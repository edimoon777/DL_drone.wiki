# Python 정리

## Python 프로그래밍 강좌
* 코딩도장 : https://dojang.io/course/view.php?id=3

***
## **Pycharm 설치 관련**
### Pycharm 리눅스 설치 방법
1. Terminal을 이용한 설치 [링크](http://goodtogreate.tistory.com/entry/PyCharm%EC%9D%84-%EC%9A%B0%EB%B6%84%ED%88%AC-1404%EC%84%A4%EC%B9%98-%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
<pre>
# Add PPA
sudo add-apt-repository ppa:mystic-mirage/pycharm

# Update system package cache and install
sudo apt-get update
sudo apt-get install pycharm-community

# Run
pycharm-community
</pre>

2. 압축파일을 이용한 설치
: http://hunit.tistory.com/268

***
## Anaconda 설치 관련
### Anaconda 리눅스 설치 방법
http://antilibrary.org/727
1. 설치파일 다운로드 : https://www.anaconda.com/download/#linux
2. 설치파일 실행  
<pre> bash ~/path/Anaconda3-5.0.1-Linux-x86_64.sh </pre>

3. 설치상태 확인 (터미널 종료 후 재실행)
<pre>
conda list         #리스트 확인
conda info --envs  #환경변수 확인
conda update conda #업데이트 확인
</pre>

4. Jupyter notebook 실행
<pre> jupyter notebook </pre>

## Anaconda/Jupyter를 이용한 python 사용법
http://temp123.tistory.com/category/ComputerScience/Python

## OpenCV 설치 방법
http://jwookkim.blogspot.kr/2017/06/python-annaconda-python-35-opencv3.html  

## Conda 명령어
conda update --help  
conda update conda  
conda list  
conda list --revisions  
conda install opencv  
conda install -c menpo opencv=2.4.11  
conda create --name snowflakes biopython  
conda create --name bunnies python=3 astroid babel  
conda info --envs  
conda create --name flowers --clone snowflakes  
conda search --full-name python  