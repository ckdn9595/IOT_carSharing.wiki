## Swagger란?

![1](uploads/4975bb88dbee93c8c5ce7a93dcfe79ae/1.png)

기존에 정의해둔 API를 웹페이지 상에서 빠르게 확인하고 테스트까지 진행할 수 있는 툴입니다.

현재 서버의 Docker상에 컨테이너를 이용하여 [Swagger-ui](http://i6a104.p.ssafy.io:9000/)와 [Swagger-editor](http://i6a104.p.ssafy.io:9001/)를 구동하고 있습니다. (현재 API등록 진행중)

Docker 외부 볼륨을 설정하여 ~/Workspace/docker/swagger폴더 내부에 swagger.yaml 파일명으로 API를 업로드하면 해당 파일을 읽어 표출하게 됩니다.

```yaml
swagger-ui:
        image: swaggerapi/swagger-ui
        ports:
            - 9000:8080
        volumes:
            - ./swagger/swagger.yaml:/swagger.yaml
        environment:
            SWAGGER_JSON: /swagger.yaml
```