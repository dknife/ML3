# ch10 PyTorch 변환 노트

검증: ~/.venvs/ml3 (torch 2.15, MPS), nbclient 로 처음부터 끝까지 실행, 모두 오류 없음. LAB 10-6 만 검증 때 에폭 15→1 로 줄였고(구조가 같은 LAB 10-5 를 책 설정으로 돌림) 나머지는 책 설정 그대로. 비교용 Keras 값은 책 본문 출력 + 같은 venv(TF 2.22)에서 Code/ 노트북 직접 실행. 실행 사본은 scratchpad 에만 저장.

- **ch10_04** — 책의 설명용 조각. Keras 원본도 그대로는 실행되지 않으므로 "실행용 준비(책에는 없음)" 셀(예제 X, 작은 인코더/디코더, 도우미 함수)을 넣어 `nn.Sequential(enc, dec)` / `fit(AE, X, X, ...)` / `predict(encoding_layers, X)` 세 셀이 실제로 돈다. 실행 6초.
- **ch10_LAB_10_2** — 데이터 로드만 `keras.datasets.fashion_mnist` → `torchvision.datasets.FashionMNIST`(`.data/.targets.numpy()`로 같은 uint8 배열). 나머지 넘파이·사이킷런 PCA 그대로. 실행 9초.
- **ch10_LAB_10_3** — Dense(2, elu)/Dense(3) → Linear+ELU. `compile(loss='mse')`의 Keras 기본 옵티마이저 = RMSprop(1e-3, rho 0.9, eps 1e-7) → `torch.optim.RMSprop(alpha=0.9, eps=1e-7)`(markdown 설명). 파라미터 17 동일. 30 에폭 최종 loss 0.0329 (책 0.0440, Keras 직접 실행 0.0474).
- **ch10_LAB_10_4** — 6층 2유닛 AE, Adam 1e-2, 30 에폭. 최종 loss 0.0328 (Keras 직접 실행 0.0317).
- **ch10_LAB_10_5** — 책 설정(15 에폭 ×2, RMSprop 1e-3) 실행 15분. 밀집 AE: 파라미터 117,840 동일, loss 1에폭 0.0312 → 15에폭 0.0119. 합성곱 AE: 입력 (N,1,28,28), Conv2d×2 → Flatten(9216) → Linear(64); 디코더 Linear(9216) → `Unflatten(1,(16,24,24))` → ConvTranspose2d 24→26→28 + Sigmoid. 파라미터 592,368 / 601,505 로 Keras 와 동일. loss 1에폭 0.0131 → 15에폭 0.0052. Keras 1에폭: 0.0378(밀집) / 0.0220(합성곱) → PyTorch 가 약간 빨리 내려가는 같은 수준.
- **ch10_LAB_10_6** — LAB 10-5 합성곱 AE 를 잠재 100차원으로(파라미터 924,180 / 933,281, Keras 와 동일). 1에폭 검증 loss 0.0128. 드레스 잠재표현 평균·잡음·공분산 주성분 방향 생성 코드는 넘파이 그대로, `predict()`만 바꿈.
- **ch10_MP_A2** — 책 설정(200 에폭 + 증강 6,030장 50 에폭) 실행 11분. 이미지는 그림 그리기용 (N,H,W,C) 넘파이로 두고 모델 입출력 때만 `nchw()`/`nhwc()`로 변환. 인코더 Conv2d(stride 3) 63→21→19, 디코더 ConvTranspose2d 19→21→63(stride 3), 마지막 ELU 유지; 파라미터 5,921,747 동일. RMSprop 은 Keras 기본값에 맞춤.
  loss: 200 에폭 0.0108 (책 0.0280), 증강 학습 0.0270 → 0.0042 (책 0.0341 → 0.0076) → 같은 경향, PyTorch 쪽이 조금 낮음.
  증강: `ImageDataGenerator` → `torchvision.transforms.v2`(RandomAffine degrees=360, scale 0.9–1.1, shear 0.1°, translate 63px 의 10%, bilinear; 상하·좌우 뒤집기). Keras `fill_mode='nearest'`를 흉내 내려고 가장자리 26px `Pad(padding_mode='edge')` → 변형 → `CenterCrop(63)`(검은 모서리 없음을 그림으로 확인). v2 는 배치 텐서에 같은 변형을 주므로 한 장씩 적용. `flow()` 생성기가 Keras `flow()`처럼 매번 섞어 30장을 돌려줌. 차이: Keras zoom 은 가로·세로 배율이 따로, torchvision scale 은 같은 배율(표로 설명).

공통: `summary()`, `fit()`(배치 32, shuffle, 에폭별 loss, history dict), `predict()`를 각 노트북에 정의. ch10_LAB_10_1 은 넘파이·사이킷런만 써서 변환 대상 아님. Code/ch10 에 연습문제 노트북 없음.
