# 리눅스 설치 방법 (Ubuntu 16.04 LTS 기준)

1. Unreal Engine 설치 [(링크)](https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/index.html)  
AirSim은 Unreal Engine에서 동작하기 때문에 Unreal Engine을 먼저 설치합니다.  
<pre><code>     # go to folder where you clone GitHub projects
     git clone -b 4.17 https://github.com/EpicGames/UnrealEngine.git
     cd UnrealEngine
     # few times Epic folks broke the build so we will get commit that works
     git checkout af96417313a908b20621a443175ba91683c238c8
     ./Setup.sh
     ./GenerateProjectFiles.sh
     make    ## 1시간 이상 소요됨.
</code></pre>

2. AirSim 설치 [(링크)](https://github.com/Microsoft/AirSim/blob/master/docs/build_linux.md)  
<pre><code>     # go to folder where you clone GitHub projects
     git clone https://github.com/Microsoft/AirSim.git
     cd AirSim
     ./setup.sh
     ./build.sh
</code></pre>

3. Unreal 실행방법 [(링크)](https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/4/index.html)  
`~/UnrealEngine/Engine/Binaries/Linux/$ ./UE4Editor`

4. AirSim 실행방법 [(링크)](https://github.com/Microsoft/AirSim/blob/master/docs/unreal_blocks.md)  
    - Unreal에서 Blocks 프로젝트를 선택  
      `AirSim/Unreal/Environments/Blocks/Blocks.uproject`
    - '플레이' 선택
  

# 윈도우 설치 방법  
1. Windows에서 설치 따라하기 [(링크)](https://github.com/Microsoft/AirSim/blob/master/docs/build_windows.md)  
   * Epic game launcher 설치
   * 4.16 엔진 설치 (약 4GB 다운로드 필요, 4.18 버전은 약 6G 필요)
   * Visual Studio Community 2015 with Update 3 설치 [(링크)](https://my.visualstudio.com/Downloads?PId=2226)

2. 라이브러리 추가 방법 [(링크)](https://github.com/Microsoft/AirSim/blob/master/docs/unreal_custenv.md)
   * Unreal 언어 설정을 English로 수정해야 함. 한글인 경우 경로가 한글로 생성되어 컴파일 과정에서 에러 발생함.
   * 학습 탭에서 'Landscape Mountains' 프로젝트 생성.
