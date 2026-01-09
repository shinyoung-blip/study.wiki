# docker 
### yml 보고 컨테이너 생성 및 실행	
```docker-compose up```
> 중지되었던 컨테이너를 다시 실행합니다. 기존 데이터와 설정이 유지됩니다.   

> 기존의 컨테이너와 겹치면, conflict 에러 발생 -> docker-comose down & up 또는 docker start [이름] 으로 해결 가능

### 코드를 수정했을 때	
```docker-compose up --build```
> 변경된 코드를 반영하여 이미지를 다시 빌드하고 실행합니다.

### 완전히 초기화하고 싶을 때	
```docker-compose down 후 up```	
> 기존 컨테이너를 삭제하고 완전히 새로 생성합니다.

### 이미 만들어진 컨테이너를 단순 실행
```docker start [이름]```
> ex) docker start novnc, docker start ros  
> 이전의 설정 상태 그대로 켜짐 / 이미 있는 걸 켜는 거라 이름 충돌 에러 발생 X