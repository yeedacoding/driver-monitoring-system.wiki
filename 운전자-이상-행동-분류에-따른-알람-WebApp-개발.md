### MAIN
<img width="1100" alt="image" src="https://github.com/user-attachments/assets/84a326c8-61fa-413b-8e28-52e3caa3e1e4" />

- `Flask`를 활용하여 간단한 서버 구축 - [CODE](https://github.com/yeedacoding/driver-monitoring-system/blob/master/app.py)
- `WebSocket`을 활용하여 yolo 모델의 실시간 추론 결과 전송과 스트리밍 영상 출력 구현

### 모델 최적화
- 실시간 추론을 위해 yolo 포맷의 `pt`모델 파일을 `onnx`파일로 최적화

### 추가 기능
- 클래스별 감지 프레임 기준을 정하여 해당 클래스 감지 시 event 발생
- event 발생 시 준비해둔 알림 mp3 사운드 송출<br>
<img width="412" alt="image" src="https://github.com/user-attachments/assets/21867c6b-808d-4b2f-b465-5a902a532dcc" /><br>

### WebApp 구현
1. 얼굴은 가린 캡처 이미지<br>
<img width="424" alt="image" src="https://github.com/user-attachments/assets/e20a48ed-f867-4803-a948-826135eb836a" /><br>
2. 실제 주행 상황 캡처 이미지<br>
<img width="432" alt="image" src="https://github.com/user-attachments/assets/beded42c-b8a5-4b44-9bfd-8962ce90fb56" /><br>

