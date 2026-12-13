# ch09 PyTorch 변환 노트

검증: ~/.venvs/ml3 (torch 2.15, MPS), nbclient 로 처음부터 끝까지 실행. 네 노트북 모두 책 설정 그대로(에폭·데이터 축소 없음) 실행해 오류 없음. 비교용 Keras 결과는 책 본문 출력 + 같은 venv(TF 2.22)에서 Code/ 노트북을 직접 실행한 값. 실행 사본은 scratchpad 에만 저장.

- **ch09_04** — `SimpleRNN` → `nn.RNN(batch_first=True)` + `RNNOutput(return_sequences=False)`(출력 튜플에서 마지막 시점만 꺼내는 작은 모듈) + `nn.Linear`. 파라미터 481(Keras 461): PyTorch RNN 은 편향 두 벌(`bias_ih`, `bias_hh`) → 유닛당 +1. markdown 으로 설명. 실행 4초.
- **ch09_05** — 단독 실행되도록 9.4절 데이터·모델·도우미(summary/fit/predict)를 앞에 다시 둠. 300 에폭(손실은 30 에폭마다 출력). 20유닛 최종 loss 0.23, 예측 9.11/10.16/2.58 (책 Keras 0.129, 9.24/10.35/2.41). 256유닛 0.010, 예측 8.65/10.56/2.50 (책 0.022, 8.44/10.40/2.43) → 같은 수준(데이터가 매번 무작위). 파라미터 66,561(Keras 66,305, 편향 +256).
- **ch09_06** — 9.4절 준비 셀 포함. 4층을 책처럼 하나씩 쌓음(`num_layers=4`와 동일 구조임을 markdown 에 적음). 파라미터 8,433(Keras 8,297, 층마다 편향 +34). 최종 loss 0.024, 예측 8.54/10.70/2.39 (책 8.63/10.74/2.49).
- **ch09_LAB_9_1** — RNN/LSTM/GRU 각 25 에폭, Adam 1e-3, 배치 32. 파라미터: RNN 16,897(Keras 16,769), LSTM 67,201(Keras 66,689), GRU 50,433(Keras 와 동일 — Keras GRU 기본 `reset_after=True`가 이미 편향 두 벌, PyTorch GRU 와 같은 식). 각각 markdown 설명.
  테스트 MSE(그래프 셀에 출력 한 줄 추가): RNN 67.8 / LSTM 46.2 / GRU 30.7. Keras 직접 실행: 70.8 / 20–22 / 16.7–16.9. 시드 3개 반복 시 torch LSTM 35–53, GRU 21–24; Keras 식 초기화(입력 Glorot, 순환 직교, 망각 편향 1)를 넣으면 LSTM 27–35, GRU 21 로 차이가 줄어듦 → 원인은 주로 초기화 차이(25 에폭 미수렴 구간). "RNN ≫ LSTM·GRU" 결론은 같으므로 초기화는 PyTorch 기본값 그대로 두고 markdown 에 이유를 적음.
- **ch09_LAB_9_2** — (Code/ch09_LAB_9_2.ipynb 는 총괄 생성기 출력을 복사해 추가) 책 설정(25 에폭, 배치 16, Adam) 실행 1분 45초. 사용자 정의 층 → `nn.Module`(`AttentionWeightedSum`, `PositionEmbedding`), 함수형 Model → `AttentionModel.forward(x, return_attention=False)`, 어텐션 가중치 모델 → 같은 모델을 감싼 `AttentionWeights`. 파라미터 21,249 동일. 전역 쿼리 Glorot 초기화.
  테스트 MSE: RNN 73.26 / LSTM 26.20 / GRU 11.63 / Attention 0.37 (책 75.16 / 17.83 / 7.18 / 0.30; Keras 직접 실행 68.78 / 14.57 / 10.53 / 0.29). 어텐션 학습 loss 40.19 → 0.33 (책 45.44 → 0.24). 순서 뒤집기 검사: 원래 6.20, 뒤집음 −0.71, 정답 7.13 → 예측이 달라짐(위치 임베딩이 순서를 구분).
  처음엔 PyTorch 기본 `nn.Linear` 초기화로 Attention MSE 0.73–1.77(시드 4개)로 나빴음. 원인: 입력 1차원 값 임베딩 층이 기본값이면 ±1 범위로 큼. 모델 안에서 Keras Dense 와 같게(Glorot, 편향 0) 초기화하자 0.38–0.54 → 노트북에 반영하고 markdown 으로 설명. 비교용 RNN 3종은 LAB 9-1 과 같이 PyTorch 기본 초기화(LSTM 이 Keras 보다 덜 수렴하는 경향 동일), 로그는 5 에폭마다. `predict()`는 `seq[:, ::-1]`(음의 stride) 처리를 위해 `np.ascontiguousarray` 사용.

공통: `RNNOutput`, `summary()`, `fit()`(배치 32, shuffle, 에폭별 loss 로그, history dict), `predict()`를 각 노트북에 정의. `fit()`은 (N,) 레이블을 (N,1) 출력 모양에 맞춤(Keras MSE 와 동일 동작; 그대로 두면 브로드캐스트 버그).
Code/ch09 에 연습문제 노트북은 없음.
