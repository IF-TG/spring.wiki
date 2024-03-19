## 만능 jwt

**eyJraWQiOiJlZmNjNzJiZC1hODJhLTRmNjMtYmE0Yi1kZDEzYTg2YjVmZTEiLCJ0eXBlIjoiSldUIiwiYWxnIjoiSFMyNTYifQ.eyJzdWIiOiIyIiwicm9sZSI6WyJST0xFX09BVVRIMl9VU0VSIiwiUk9MRV9NQU5BR0VSIl0sImlhdCI6MTcxMDgxOTM2MywiaXNzIjoiaHR0cDovL2F1dGguZXhhbXBsZS5jb20iLCJqdGkiOiJiMTQ5OGRhZS1jMGU3LTQxMzMtYTkxYy04NzcxZDIxZDc2YTAiLCJleHAiOjIwMjYzOTUzNjN9.iCzJVSnqKg2rXj2YH41tK2736GVGO2YLslDL0DX60hI**

개발 환경 내에서 사용할 수 있는 기간 10년짜리 jwt 입니다. 토큰 파기시키면 컨테이너 재시작해주세요.

### 구성 파일 구글 드라이브
(https://drive.google.com/file/d/1woiOKKZ_tHqx3zw72xvlTcnORrMtGZDM/view?usp=sharing)




해당 폴더의 docker-dockerfile내에 .env 파일을 적절히 수정해주세요. 이후 docker-compose 파일이 있는 폴더에 cmd (cli) 로 접근해서 docker-compose build 이후 docker-compose up을 하면 됩니다. (도커 엔진 켜져있어야합니다.)


해당 yml 내용들은 테스트용도들입니다. dockerfile-author 폴더 내에 application.yml에 클라이언트 id와 pw 작성해야합니다.

## docker-compose

```yml

version: "3"
services:
  database:
    image: mysql
    container_name: ${MYSQL_DATABASE_CONTAINER_NAME}
    environment:
      - MYSQL_DATABASE=${MYSQL_DATABASE_NAME}
      - MYSQL_ROOT_HOST=%
      - MYSQL_ROOT_PASSWORD=${MYSQL_DATABASE_PASSWORD}
    ports:
      - 3307:3306
    volumes:
      - ${MYSQL_VOLUMES_DIRECTORY}:/var/lib/mysql
    networks:
      - travel_plan_network
  author_database:
    image: mysql
    container_name: ${MYSQL_AUTHOR_CONTAINER_NAME}
    environment:
      - MYSQL_DATABASE=${MYSQL_AUTHOR_DATABASE_NAME}
      - MYSQL_ROOT_HOST=%
      - MYSQL_ROOT_PASSWORD=${MYSQL_AUTHOR_DATABASE_PASSWORD}
    ports:
      - 3308:3306
    volumes:
      - ${MYSQL_AUTHOR_VOLUMES_DIRECTORY}:/var/lib/mysql
    networks:
      - travel_plan_network
  webapp:
    build:
      context: ${TRAVEL_PLAN_CONTEXT_FOLDER}
      dockerfile: ${TRAVEL_PLAN_DOCKERFILE}
    restart: on-failure
    depends_on:
      - database
      - elasticsearch
      - redis
    ports:
      - 8080:8080
    container_name: ${TRAVEL_PLAN_CONTAINER_NAME}
    volumes:
      - ${TRAVEL_PLAN_CONTAINER_APPLICATION_YML}:/config/application.yml
      - ${TRAVEL_PLAN_CONTAINER_VOLUME}:/app/data
    networks:
      - travel_plan_network
    environment:
      SPRING_ELASTICSEARCH_URIS: http://elasticsearch:9200
      SPRING_ELASTICSEARCH_USERNAME: ${ELASTIC_USERNAME}
      SPRING_ELASTICSEARCH_PASSWORD: ${ELASTIC_PASSWORD}
  author:
    build:
      context: ${AUTHOR_CONTEXT_FOLDER}
      dockerfile: ${AUTHOR_DOCKERFILE}
    depends_on:
      - database
      - elasticsearch
      - redis
    ports:
      - 8081:8081
    container_name: ${AUTHOR_CONTAINER_NAME}
    volumes:
      - ${AUTHOR_CONTAINER_APPLICATION_YML}:/config/application.yml
    networks:
      - travel_plan_network
  redis:
    image: redis
    command: redis-server --port 6379
    container_name: ${REDIS_CONTAINER_NAME}
    volumes:
      - ${REDIS_VOLUMES}:/data
    ports:
      - 6379:6379
    networks:
      - travel_plan_network
  elasticsearch:
    #image: docker.elastic.co/elasticsearch/elasticsearch:8.5.3
    build:
      context: ${ELASTIC_CONTEXT_FOLDER}
      dockerfile: ${ELASTIC_DOCKERFILE}
    container_name: ${ELASTIC_CONTAINER_NAME}
    environment:
      - discovery.type=single-node
      - node.name=es01
      - bootstrap.memory_lock=true
      - ELASTIC_PASSWORD=${ELASTIC_PASSWORD}
      - xpack.security.enabled=true
      - xpack.security.http.ssl.enabled=false
    ports:
      - 9200:9200
    volumes:
      - ${ELASTIC_DATA_VOLUME}:/usr/share/elasticsearch/data
      - ${ELASTIC_LOG_VOLUME}:/usr/share/elasticsearch/log
    networks:
      - travel_plan_network
networks:
  travel_plan_network:
    driver: bridge

```

## .env

```

MYSQL_DATABASE_CONTAINER_NAME=travel_plan_mysql                             #데이터베이스 컨테이너 이름
MYSQL_DATABASE_NAME=travel_plan                                             #데이터베이스 이름
MYSQL_DATABASE_PASSWORD=rud10241024@                                        #데이터베이스 비번
MYSQL_VOLUMES_DIRECTORY=C:\Users\ruddh\Desktop\docker\mysql                 #데이터베이스 바인드 볼륨 (실제 폴더 위치) o

MYSQL_AUTHOR_CONTAINER_NAME=author_mysql                                    #인증 데이터베이스 컨테이너 이름
MYSQL_AUTHOR_DATABASE_NAME=user                                             #인증 데이터베이스 이름
MYSQL_AUTHOR_DATABASE_PASSWORD=rud10241024@                                 #인증 데이터베이스 비번
MYSQL_AUTHOR_VOLUMES_DIRECTORY=C:\Users\ruddh\Desktop\docker\author_mysql   #인증 데이터베이스 바인드 볼륨 (실제 폴더 위치) o

TRAVEL_PLAN_CONTEXT_FOLDER=C:\Users\ruddh\Documents\travel_plan\travelPlan\build\libs       #Dockerfile 폴더 위치 o
TRAVEL_PLAN_DOCKERFILE=Dockerfile                                                           #Dockerfile명
TRAVEL_PLAN_CONTAINER_NAME=travel_plan                                                      #컨테이너 이름
TRAVEL_PLAN_CONTAINER_APPLICATION_YML=C:\Users\ruddh\Desktop\docker\spring\application.yml  #application yml 위치 o
TRAVEL_PLAN_CONTAINER_VOLUME=C:\Users\ruddh\Desktop\docker\spring\data                      #바인드 볼륨 (실제 폴더 위치) o

AUTHOR_CONTEXT_FOLDER=C:\Users\ruddh\Downloads\demo\build\libs                              #인증 DOCKERFILE 폴더 위치 o
AUTHOR_DOCKERFILE=Dockerfile                                                                #DOCKERFILE명
AUTHOR_CONTAINER_NAME=author                                                                #인증 컨테이너 이름
AUTHOR_CONTAINER_APPLICATION_YML=C:\Users\ruddh\Desktop\docker\author\application.yml       #인증 application.yml 위치 o

REDIS_VOLUMES=C:\Users\ruddh\Desktop\docker\redis   #REDIS 바인드 볼륨 (실제 폴더 위치) o
REDIS_CONTAINER_NAME=redis                          #REDIS 컨테이너 이름

ELASTIC_CONTEXT_FOLDER=C:\Users\ruddh\Documents\travel_plan\travelPlan\build\libs   #ElasticDockerfile 위치 o
ELASTIC_DOCKERFILE=ElasticDockerfile                                                #ElasticDockerfile명 o
ELASTIC_CONTAINER_NAME=travel_plan_elasticsearch                                    #Elastic 컨테이너 명
ELASTIC_DATA_VOLUME=C:\Users\ruddh\Desktop\docker\elasticsearch\data                #ELASTIC_DATA 바인드 볼륨 위치 o
ELASTIC_LOG_VOLUME=C:\Users\ruddh\Desktop\docker\elasticsearch\log                  #ELASTIC_LOG 바인드 볼륨 위치 o
ELASTIC_PASSWORD=rud10241024                                                        #Elasitc 비번
ELASTIC_USERNAME=elastic                                                            #Elastic 유저명


```

주석에 o 가 붙인 부분은 실제로 커스텀 해야합니다. 통상 env만 설정하면 문제 없이 사용할 수 있습니다. 
**Tour api 개발 계정 제한으로 데이터가 약 200개정도만 들어있습니다. (가나다순)** 보낸 압축파일 안에 이미 데이터가 있긴 하지만 사라졌을 시 travel_plan의 application.yml에 download_page를 조절하여 데이터를 받아올 수 있습니다. 동시에 init에 true로 바꿔주어서 머신러닝을 학습시키세요. 

### swagger
http://localhost:8080/swagger-ui/index.html
도커 실행후 해당 uri로 들어가면 상세한 명세서와 실제로 데이터를 주고받을 수 있습니다.
