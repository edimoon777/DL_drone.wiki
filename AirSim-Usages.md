# AirSim 사용법
_by Edimoon_


## 단축키  
`F1`: Keyboard shortcuts  
`F` : FPV View  
`/` : Chasing from back view  

## AirSim Cookbook  
MitchellSpryn사이트 : http://www.mitchellspryn.com/  

## 명령어
client = MultirotorClient() ; 드론 모델 접속  
client = CarClient() ; 차량 모델 접속
client.confirmConnection();  
client.enableApiControl(True)   
client.armDisarm(True)  
client.takeoff(); 이륙 명령  
client.land(); 착륙 명령  
client.simGetImage(0, cameraTypeMap[cameraType]); AirSim 영상을 가져오기  


#### Camera Type  
 "depth": AirSimImageType.DepthVis  
 "segmentation": AirSimImageType.Segmentation  
 "seg": AirSimImageType.Segmentation  
 "scene": AirSimImageType.Scene  
 "disparity": AirSimImageType.DisparityNormalized  
 "normals": AirSimImageType.SurfaceNormals  
