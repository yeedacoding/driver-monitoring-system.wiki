# YOLO 모델 훈련 및 테스트
### YOLO v11 nano 모델 전이학습
- 하나의 YOLO 모델로 모든 클래스를 학습하니, 손과 물체가 함께 라벨링된 Calling, Drinking 클래스와 같은 이미지셋은 얼굴에만 라벨링된 타 클래스 데이터에 비해 훨씬 복잡한 feature를 가지고 있어 학습 시 Calling, Drinking에 모델이 일반화되는 문제점 확인
- **FACE_ONLY**(Distracted, SafeDriving, SleepyDriving, Yawn), **HAND_ONLY**(Calling, Drinking) 클래스별 데이터셋을 2개로 묶어 따로 훈련<br>
<img width="665" alt="image" src="https://github.com/user-attachments/assets/355a4bfe-1d15-438a-bfdb-12689b241dc9" /><br>
- **Optuna 프레임워크**를 활용하여 하이퍼파라미터 최적화<br>
<img width="869" alt="image" src="https://github.com/user-attachments/assets/02a10daa-e529-4c93-906c-135ad7cc2db3" /><br>
