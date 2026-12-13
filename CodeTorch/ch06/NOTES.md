# ch06 PyTorch 변환 노트

- ch06_09: 전체 실행 검증(책 설정 그대로, SGD lr=0.5, 배치 32, 100 에폭). 마지막 손실 0.339 (책 Keras 0.3173), 예측 곡선이 데이터를 따라감. Keras `Dense`+활성화 → `nn.Linear`+`nn.Sigmoid`, compile → optimizer/`nn.MSELoss` 객체, fit/predict → 노트북 안의 짧은 `fit()`/`predict()`. 가중치 초기화는 PyTorch 기본값(Keras 는 glorot_uniform·편향 0).
- ch06_exercises: 전체 실행 검증(모델 정의만 있는 노트북). 원본에는 import 가 없어 torch import 셀을 추가했다. 학습은 6.9 노트북의 `fit()` 을 쓰도록 안내.
