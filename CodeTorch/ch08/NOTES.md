# ch08 PyTorch 변환 노트

검증: ~/.venvs/ml3 (torch 2.15, MPS), nbclient 로 처음부터 끝까지 실행. 모든 노트북은 책 설정 그대로(에폭·배치·데이터 수 축소 없음) 실행해 오류 없음. 실행 사본은 scratchpad 에만 저장.

- **ch08_07** — 책의 코드 조각(앞의 4개 층)을 `nn.Sequential`로 옮김(`...`는 주석 처리, import 추가). 출력 모양 확인 셀 추가: (1, 64, 31, 31). 실행 2초.
- **ch08_09** — 책 설정(MNIST 1만/2천, 75×75×3, 20 에폭, RMSprop 5e-4, 배치 32) 실행 11분. 최종 acc 0.9995 / val_acc 0.9825 (최고 0.9840 @11), 첫 에폭 val_acc 0.9685. 책 Keras: 0.9999 / 0.9570 (최고 0.9745 @10) → 같은 수준. 다른 점: torchvision `inception_v3` IMAGENET1K_V1(TF 가중치 이식)을 `Mixed_6e`(=Keras `mixed7`)까지 잘라 씀, 얼린 base 는 학습 중에도 eval 모드(Keras frozen BN 과 동일), RMSprop 은 Keras 기본값에 맞춰 alpha=0.9, eps=1e-7. 총 파라미터 9,408,938(Keras 9,418,346): Keras BN 은 scale=False 이고 이동평균·분산을 파라미터로 셈. 학습 가능 443,082 는 동일. 입력은 책처럼 [0,1] 그대로(transform_input 우회).
- **ch08_LAB_8_1** — 넘파이 코드 그대로. Keras `get_file` 만 urllib 기반 같은 이름의 캐싱 함수로 대체. 끝에 `F.conv2d`(groups=3) 로 라플라시안 합성곱을 계산해 넘파이 구현과 비교하는 셀 추가(최대 차이 0.0). 실행 13초.
- **ch08_LAB_8_2** — 책 설정(15 에폭, Adam, 배치 32, validation_split=0.25 → Keras 처럼 뒤쪽 15,000개를 Subset 으로) 실행 9분. 15 에폭: acc 0.9725 / val_acc 0.9159, 테스트 정확도 0.9138. 책 Keras: 0.9767 / 0.9015, 테스트 0.8973 → 비슷(검증 손실이 중반부터 커지는 과적합 양상도 같음). 파라미터 242,570 동일. 이미지 (N,1,28,28), 마지막 층 로짓 + CrossEntropyLoss, `predict()` 헬퍼가 softmax 적용.
- **ch08_MP_B2** — 책 설정(30장, 100 에폭) 실행 38초. 최종 loss 3e-4, acc 1.0 (책 Keras: loss 2.0e-4, acc 1.0). 파라미터 96,402 동일. 원-핫 레이블을 float 확률 타깃으로 CrossEntropyLoss 에 그대로 넣음(= categorical_crossentropy).
- **ch08_MP_B3** — 책 설정(각 100 에폭, Adam, MSE + sigmoid) 실행 52초.
  (1) InceptionV3 weights=None 처음부터: 훈련 acc 1.0 (책 Keras 0.833) — 훈련 데이터는 다 맞히지만 테스트에서 얼굴 5장 중 2장만 찾음(책의 "처음부터 학습하면 잘 안 된다"는 결론은 테스트 결과로 유지). 차이 원인 추정: 30장 1배치 학습의 무작위성, BN momentum(Keras 0.99 ↔ torch 0.1) 차이.
  (2) 얼린 InceptionV3(imagenet): acc 1.0, 테스트 얼굴 4/5 검출(마스크 쓴 얼굴 놓침), 비얼굴 오검출 0 (책: 5/5 + 비행기 사진 오검출). 학습 가능 1,835,777 동일, 총 10,801,633(Keras 10,811,041, BN 차이).
  (3) 얼린 VGG16 `features[:24]`(=block4_pool): acc 1.0, 얼굴 5/5 + 불가사리 오검출. VGG16 총 14,714,688, 학습 가능 263,265 Keras 와 동일.
  다른 점: Keras 처럼 `preprocess_input` 없이 [0,1] 입력(torchvision VGG 는 원래 ImageNet mean/std 정규화를 기대), `TransferModel` 클래스로 얼린 base 를 항상 eval 모드 유지, 그 밖 summary/fit/predict 헬퍼는 노트북 안에 정의.

공통: `summary()`(층별 출력 모양·파라미터 수), `fit()`(Keras 형식 로그 + history dict), `evaluate()`, `predict()`(NHWC 넘파이 → NCHW 텐서 변환 후 softmax/sigmoid 확률) 를 각 노트북 안에 정의해 Colab 에서 단독 실행 가능. ch08_exercises 노트북은 Code/ch08 에 없음.
