# docker 
- 그냥 이어서 하고 싶을 때	`docker-compose up`	중지되었던 컨테이너를 다시 실행합니다. 기존 데이터와 설정이 유지됩니다.
- 코드를 수정했을 때	`docker-compose up --build`	변경된 코드를 반영하여 이미지를 다시 빌드하고 실행합니다.
- 완전히 초기화하고 싶을 때	`docker-compose down 후 up`	기존 컨테이너를 삭제하고 완전히 새로 생성합니다.