# docker image 파일 docker hub에 push하기

1. Dockerfile 작성
```dockerfile
## declare base image - node 16
FROM node:16.13.1-alpine3.15 AS builder
## make work directory and copy files
WORKDIR /app
COPY . .
## project dependency install
RUN rm -rf dist && npm install
RUN npm run build

FROM node:16.13.1-alpine3.15
WORKDIR /usr/src/app
COPY --from=builder /app ./

EXPOSE 4000
CMD npm run start:prod
```

2. Docker 파일 위치에서 build
```bash
ex)
docker build -t hou27/pracawsdeploy:0.1.4 .
```

3. 원하는 컨테이너명을 지정하여 실행
```bash
docker run -it --name [container name] hou27/pracawsdeploy
```

4. docker 로그인 후 해당 컨테이너명을 통해 commit
```bash
docker login

docker commit -a "hou27" -m "Update env file" [container name] hou27/pracawsdeploy:0.1.2
```

5. docker hub에 push
```bash
docker push hou27/pracawsdeploy:0.1.2
```

# 현재 image
[docker hub - hou27/pracawsdeploy](https://hub.docker.com/repository/docker/hou27/pracawsdeploy/general)  
hou27/pracawsdeploy:0.1.7 버전을 통해 local에서 서버 정상 구동 확인 완료