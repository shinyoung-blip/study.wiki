# 1. 도커 컨테이너 및 환경 점검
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