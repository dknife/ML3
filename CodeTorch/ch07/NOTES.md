# ch07 PyTorch 변환 노트

공통: Keras `fit/evaluate/predict` 는 각 노트북 안의 짧은 `fit()`(배치 32 기본, 에폭마다 셔플, Keras 식 로그·history dict), `evaluate()`([loss, acc] 반환), `predict(proba=)` 로 바꿈. softmax+sparse_categorical_crossentropy → 로짓 출력 + `nn.CrossEntropyLoss`(markdown 설명). `validation_split` 은 Keras 처럼 뒤쪽 비율을 검증용으로 뗌. MNIST/Fashion-MNIST 는 torchvision 에서 받아 `.data.numpy()` 로 Keras 와 같은 (N,28,28) uint8 배열을 만듦. 원본이 이전 절 변수에 기대는 노트북(06, 14, exercises)은 실행 가능하도록 준비 셀을 추가. 가중치 초기화는 PyTorch 기본값. 검증은 mps 장치, ~/.venvs/ml3.

- ch07_04: 전체 실행 검증(옵티마이저 생성만). 예시 모델 `nn.Linear(784,10)` 의 파라미터를 넘김. RMSprop `rho`→`alpha=0.9`, NAdam 은 torch 기본 lr 0.002 라 `lr=0.001` 지정, AdamW `weight_decay=0.004` 지정. eps(1e-7 vs 1e-8)·Adagrad 누적 초깃값(0.1 vs 0) 차이는 markdown 에 적음.
- ch07_05: 전체 실행 검증. torchvision MNIST, 출력 모양·y_train[0]=5 동일.
- ch07_06: 전체 실행 검증(책 설정, 5 에폭). 1 에폭 acc 0.9273/loss 0.2519, 5 에폭 acc 0.9896/loss 0.0339 (책 Keras 0.9355/0.2226 → 0.9927/0.0274). 7.5 의 데이터 로드를 준비 셀로 추가.
- ch07_09: 전체 실행 검증. `to_categorical` → `F.one_hot` (정수 텐서 출력, Keras 는 float). mse 값 0.0162 / 0.2556 은 넘파이 코드라 동일. 첫 셀에 `import numpy as np` 추가(원본은 다음 셀에서 import).
- ch07_12: 실행 검증(설명용 markdown 만). `keras.layers.BatchNormalization()` → `nn.BatchNorm1d(256)` 코드 조각, momentum 뜻이 반대(Keras 0.99 ≈ torch 0.1)라는 설명 추가.
- ch07_13: 전체 실행 검증(10 에폭 두 모델은 책 설정, k-겹 교차 검증만 검증 때 에폭 2로 줄임 → 평균 0.957). 3 은닉층: acc 0.9887/loss 0.0348, val 0.9744/0.0976 (책 Keras 0.9899/0.0299, val 0.9733/0.1180). 6 은닉층: 0.9860/0.0466, val 0.9703/0.1313 (책 0.9865/0.0439, val 0.9747/0.1057). 원본에 없던 `build_model()` 을 k-겹 셀 안에 정의하고, 폴드마다 옵티마이저도 새로 만듦.
- ch07_14: 전체 실행 검증(책 설정). 드롭아웃 6 은닉층 10 에폭: acc 0.9451/loss 0.2065, val 0.9676/0.1153 (책 Keras 0.9431/0.2185, val 0.9672/0.1235). 조기 종료는 Keras `EarlyStopping` 대신 반복문(patience 3, 최선 가중치 복원, 뒤쪽 20% 검증)으로 구현; 이어서 학습한 결과 4 에폭에서 멈춤(val_loss 0.0875). `tf.keras.layers.Dropout(.3)(training=True)` → `nn.Dropout(.3)` + `layer.train()`. 준비 셀(MNIST 로드·정규화) 추가.
- ch07_exercises: 전체 실행 검증(모델 정의만). 마지막 층은 로짓(3), softmax 생략.
- ch07_LAB_7_1: 전체 실행 검증(책 설정: 배치 64, 10 에폭, validation_split=0.25). 10 에폭 acc 0.8818/loss 0.3167, val 0.8821/0.3252, 테스트 0.8767 (책 Keras 0.8851/0.3098, val 0.8786/0.3360, 테스트 0.8766). 원본 첫 코드 셀(import 전에 데이터 로드하는 중복 셀)은 그대로면 오류가 나므로 빼고, import 셀 다음 로드 셀만 둠. `model.predict` 확률 출력은 `predict(..., proba=True)`.
