# 1. 도커 컨테이너 및 환경 점검
```
# 현재 실행 중인 모든 컨테이너 목록과 이름/ID 확인
docker ps 

# ros 컨테이너에 내 컴퓨터의 ros2_ws가 정상적으로 연결(Volume Mount)되었는지 확인
docker inspect ros | grep -i mount	

# 컨테이너 내 환경 변수(Display 설정 등)가 제대로 들어갔는지 확인
docker inspect ros | grep -i env	

# 실행 중인 ros 컨테이너 내부로 접속
docker exec -it ros bash	

# 컨테이너 시작 시 발생한 초기 에러 로그 확인
docker logs ros	컨테이너 시작 시 발생한 초기 에러 로그 확인
```