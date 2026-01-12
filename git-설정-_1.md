# 1. 엉뚱한 곳에 설정된 예전 깃 기록 지우기
```
cd ~/ros2_ws/src/motoman_description
rm -rf .git
```
# 2. 진짜 최상위 폴더로 이동해서 다시 깃 시작하기
```
cd ~/ros2_ws
git init
```
# 3. 모든 파일(도커 파일 포함)을 관리 명단에 추가
```
git add .
```
# 4. 커밋 메시지 작성
```
git commit -m "Corrected structure: Added Docker files and src folders"
```
# 5. 깃허브 주소 다시 연결
```
git remote add origin https://github.com/spotter-kr/gz_sandbox.git
```
# 6. 강제로 서버에 덮어씌우기
```
git push origin master --force
```