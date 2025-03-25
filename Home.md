# SE7EN-E11EVEN

Welcome to the eleven-logistics wiki!

<br>

## 🏃🏻 팀원

| <img src="https://img.shields.io/badge/Leader-%2310069F%20" /> | <img src="https://img.shields.io/badge/Member-%2310069F%20" /> | <img src="https://img.shields.io/badge/Member-%2310069F%20" /> | <img src="https://img.shields.io/badge/Member-%2310069F%20" /> |   
| :---: | :---: | :---: | :---: |
| <img src="https://avatars.githubusercontent.com/u/109949465?v=4" width="120px;" alt=""/> | <img src="https://avatars.githubusercontent.com/u/140582940?v=4" width="120px;" alt=""/> | <img src="https://avatars.githubusercontent.com/u/109337974?v=4" width="120px;" alt=""/> | <img src="https://avatars.githubusercontent.com/u/115226460?v=4" width="120px;" alt=""/> |
| [임승택](https://github.com/lime1st) | [백승규](https://github.com/seungg8361) | [오연주](https://github.com/zzu-uzz) | [한석규](https://github.com/hansg0325) |
| BE / Order / Product | BE / Slack / Company / Hub | BE / Delivery / D_Route / D_Person | BE / User / Hub_Route / Auth |

<br>

## 💡 시작 가이드

#### - GoogleAI(Gemini) token, Slack token, Naver OpenAPI secret key 발급이 필요합니다.
#### 1. docker를 설치합니다.
#### 2. 아래의 명령어로 git clone을 진행합니다.
#### 3. 해당 프로젝트의 루트 폴더로 이동합니다.
```shell
git clone https://github.com/se7en-e11even/eleven-logistics.git
```

#### 4. docker-compose.yml 파일을 알맞은 위치에 작성합니다.
- .docker-compose.yml
```
version: "3.8"
services:

  db:
    image: "postgres:16.3"
    container_name: "postgres"
    ports:
      - 5432:5432
    environment:
      - POSTGRES_USER=eleven-logistics
      - POSTGRES_PASSWORD=1234
      - POSTGRES_DB=eleven-logistics
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d

  rabbitmq:
    image: rabbitmq:management
    container_name: "rabbitmq"
    ports:
      - "15672:15672"

  redis:
    image: redis/redis-stack
    container_name: "redis"
    ports:
      - "8001:8001"
      - "6379:6379"

  zipkin:
    image: openzipkin/zipkin
    container_name: "zipkin"
    ports:
      - "9411:9411"

volumes:
  postgres_data:
```
#### 5. 아래의 명령어를 실행합니다.
```shell
docker-compose up -d
```

#### 6. key와 token설정을 마친 뒤, 다음의 순서대로 애플리케이션을 실행합니다.
- eureka service 실행
- gateway service 실행
- auth service 실행
- delivery, hub, hub-route, order, product, slack 실행

<br>

## 📜 S.A (Staring Assignments)
### [API 명세서](https://github.com/se7en-e11even/eleven-logistics/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C)
### [테이블 명세서](https://github.com/se7en-e11even/eleven-logistics/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
### [ERD 명세서](https://github.com/se7en-e11even/eleven-logistics/wiki/ERD-%EB%AA%85%EC%84%B8%EC%84%9C)
### [인프라 설계서](https://github.com/se7en-e11even/eleven-logistics/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%A4%EA%B3%84%EC%84%9C)

<br>

## 🛠️ [Git Convention](https://github.com/se7en-e11even/eleven-logistics/wiki/Git-Convention)

<br>

## [트러블 슈팅](https://github.com/se7en-e11even/eleven-logistics/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85)

<br>

## [메시지 시스템 도입에 관한 고민](https://github.com/se7en-e11even/eleven-logistics/wiki/%EB%A9%94%EC%8B%9C%EC%A7%95-%ED%81%90-%EB%8F%84%EC%9E%85%EC%97%90-%EA%B4%80%ED%95%9C-%EA%B3%A0%EB%AF%BC)