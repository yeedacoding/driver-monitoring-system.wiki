# EDA
**python을 활용한 이미지 데이터 분석** - [CODE](https://github.com/yeedacoding/driver-monitoring-system/blob/master/eda.ipynb)
#### 데이터 출처
1) FACE_ONLY(Distracted, SafeDriving, SleepyDriving, Yawn)<br>
&ensp;- [서양인 운전자 데이터셋](https://universe.roboflow.com/driver-monitoring/dmd-tfiw0) <br>
&ensp;- [동양인 운전자 데이터셋](https://universe.roboflow.com/karthik-madhvan/drowsiness-detection-xsriz)
2) HAND_ONLY(Calling, Drinking)<br>
&ensp;- [Calling 데이터셋](https://universe.roboflow.com/symbioosis-institute-of-technology/object-detection-etlzl) <br>
&ensp;- [Calling, Drinking 데이터셋](https://universe.roboflow.com/yellow-awg8b/driver_distraction_detection) <br>

## 1. 데이터셋 통계 분석
- 클래스별, split(train, valid, test)별 데이터셋 통계 확인
- DataFrame 출력과 chart 시각화
![image (1)](https://github.com/user-attachments/assets/4522f83c-af4a-45d1-963d-9ff9523aedcc)

## 2. 이미지 및 바운딩 박스 분석
- 이미지 분석 (사이즈, 샘플 이미지 시각화)
- 바운딩 박스 분석 (중심 좌표, 이미지 대비 면적, 시각화)
![image (3)](https://github.com/user-attachments/assets/e648ed40-b9f4-41f9-89ae-f898f99e59a8)
![image (2)](https://github.com/user-attachments/assets/b22da12f-9fe1-496d-8445-bb34284dab45)
