서버 - IoT 디바이스간 연결을 위해 도입한 통신  
[MQTT란 무엇인가](https://medium.com/@jspark141515/mqtt%EB%9E%80-314472c246ee) 참고

서버에 설치된 MQTT 브로커는 Eclipse Mosquitto™  

설정 파일은 /etc/mosquitto/mosquitto.conf  
mosquitto 계정은 /etc/mosquitto/pwfile로 저장되어있음

|계정|비밀번호|
|----|----|
|server|a104server|
|client|a104client|

mosquitto 계정 분실시 위 pwfile파일 제거 후 재생성하여야 함 (실제 file에는 비밀번호가 암호화되어 저장)


`mosquitto_sub -t "토픽" -u "계정" -P "비밀번호"` 로 간단하게 localhost의 MQTT Broker에 접속하여, 지정된 "토픽"을 subscribe하여 MQTT publisher의 동작 확인 가능.