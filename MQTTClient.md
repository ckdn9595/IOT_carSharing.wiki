- Eclipse Paho™ MQTT Python Client를 사용하여 구현.

| ![rp2_pinout](uploads/7f424e7981b96639dff45af14467467f/rp2_pinout.png) |
| ------ |
| 출처: *https://docs.microsoft.com/ko-kr/windows/iot-core/learn-about-hardware/pinmappings/pinmappingsrpi* |


## 임시  
- GPIO 23과 GND를 각각 Tact Switch에 연결.

- Raspberry Pi에서 아래의 순으로 실행.
    1. `pip3 install paho-mqtt`
    2. `python3 paho-mqtt.py`

- `paho-mqtt.py`를 실행한 이후로 Tact Switch를 몇 번 눌렀는 지, `"paho/test"`에 `{"tempCount":tempCount}` 형태의 JSON 전송.

## 목표  
`차량에 부착한 OBD-II 장치에서 수집한 정보` + `GPS 모듈에서 수신한 좌표`를 RPi에서 취합하여, 해당하는 각 "토픽"에 MQTT로 정보를 업로드.