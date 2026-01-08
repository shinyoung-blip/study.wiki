# 1. 도커 컨테이너 및 환경 점검 (Docker Level)
> 컨테이너가 정상적으로 설정되었는지, 파일이 제대로 마운트되었는지 확인할 때 사용
```
# 현재 실행 중인 모든 컨테이너 목록과 이름/ID 확인
docker ps 

# 내 컴퓨터와 도커가 어떻게 연결되었는지 확인
docker inspect ros | grep -i "Mounts" -A 10 

# 내 맥북의 ros2_ws 폴더가 원본으로 잘 잡혔는지 확인
docker inspect ros | grep "Source"	

# 실행 중인 ros 컨테이너 내부로 접속
docker exec -it ros bash	

# 컨테이너 시작 시 발생한 초기 에러 로그 확인
docker logs ros	
```

### ❓ Mounts vs Source
- **Mounts**: 볼륨 연결 설정 전체를 의미하는 키워드
- **Source**: 내 PC(Host)의 실제 폴더 위치를 의미하는 키워드

### 📝 grep 사용 팁
1. **-i 옵션**: 대소문자 무시 (강력 추천)
   - 예: `grep -i "mount"` (Mount, mount 모두 검색)
2. **따옴표**: 검색어에 공백이 있거나 오작동을 방지하기 위해 사용
   - 예: `grep "Source"` (안전함)

# 2. 파일 시스템 및 빌드 상태 확인(Build Level)
> 파일을 수정했는데 반영이 안 되거나, 경로 에러(Error opening YAML)가 날 때 사용
```
# 소스 폴더 내에 jtc.yaml 파일이 존재하는지 확인
ls -R ~/ros2_ws/src/motoman_description/config

# 빌드 후 파일이 install 폴더로 제대로 복사(설치)되었는지 확인
ls -l ~/ros2_ws/install/.../config/jtc.yaml

# 설치된 파일의 내용에 오타나 누락된 관절 이름이 없는지 최종 확인
cat ~/ros2_ws/install/.../config/jtc.yaml

# 특정 패키지만 골라 재빌드하여 시간 단축 및 에러 집중 확인
colcon build --packages-select [패키지명]
```

# 3. ROS 2 제어 지휘부 점검 (Controller Manager)
> Failed loading controller 또는 FATAL 에러가 발생할 때 지휘부의 상태를 봅니다.
```
# 컨트롤러 매니저가 켜져서 명령을 받을 준비가 되었는지 확인
ros2 service list | grep load_controller

# 가제보의 로봇 관절들이 제어 가능한 상태(available)인지 확인 (안 뜨면 URDF 수정 필요)
ros2 control list_hardware_interfaces

# joint_state_broadcaster 등 필요한 제어 플러그인이 도커에 설치되어 있는지 확인
ros2 control list_controller_types

# 현재 떠 있는 컨트롤러들의 상태(active, inactive) 확인
ros2 control list_controllers
```

# 4. 통신 및 데이터 흐름 점검 (Topic & Bridge)
```
# 현재 네트워크에 흐르는 모든 토픽 확인 (특히 /joint_states)
ros2 topic list

# 슬라이더 GUI에서 보낸 메시지가 실제로 발행되는지 실시간 출력
ros2 topic echo /joint_states

# ROS 2 메시지를 가제보 언어로 번역해주는 '다리'를 수동으로 개설
ros2 run ros_gz_bridge parameter_bridge ...
```

# 5. 프로세스 초기화 및 강제 복구 (Emergency)
> 에러가 꼬여서 명령어가 아예 안 먹힐 때 사용
```
# 1. 가제보 및 ROS 관련 모든 프로세스 강제 종료
pkill -9 ruby && pkill -9 gz && pkill -9 robot_state_publisher

# 2. 빌드 찌꺼기 제거 후 클린 빌드
cd ~/ros2_ws
rm -rf build/ install/ log/
colcon build --symlink-install --packages-select motoman_description
source install/setup.bash

# 3. 컨트롤러 매니저에게 특정 컨트롤러 강제 로드 명령 (spawner 대신 사용 가능)
ros2 run controller_manager spawner joint_state_broadcaster
```