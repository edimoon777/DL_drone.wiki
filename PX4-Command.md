# 개발환경 명령어 정리
## jMAVSim 실행하기
링크 : https://dev.px4.io/kr/setup/building_px4.html
1. 소스 폴더 만들기
<code> mkdir -p ~/src </code>

2. git파일 동기화
<code> cd ~/src
git clone https://github.com/PX4/Firmware.git
</code>

3. 실행하기 *설치되어 있으면 여기서 실행하면 됨.
<code>cd Firmware
make posix jmavsim
</code>

4. 이륙하기
pxh> <code> commander takeoff </code>

## QGroundControl 실행방법
QGroundControl.AppImage 파일을 더블 클릭하면 됨.