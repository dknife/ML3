# ch11 PyTorch 변환 노트

- **ch11_04.ipynb** — 넘파이·matplotlib만 쓰는 위치 인코딩 시각화라 변환 대상 아님(Keras 미사용). CodeTorch 에는 만들지 않음.

- **ch11_LAB_11_1.ipynb** (트랜스포머 챗봇) — 검증: 1 에폭 사본(141초, mps) + 책 설정 20 에폭 전체 실행(mps, 약 39분, 다른 학습과 동시 실행) 모두 오류 없음.
  파라미터 수 30,213,891 로 책과 같다. 결과: 1/2 에폭 정확도 0.279/0.429(책 0.282/0.424), 손실 5.72/3.95 → 패딩 비율로 환산하면(×0.618) 3.53/2.44(책 3.55/2.45)로 초반은 사실상 같다.
  20 에폭 정확도 0.960(책 0.794), 16 에폭 0.983(책 0.824). 17 에폭에서 재시작으로 정확도가 떨어지는 모습은 책과 같다(PyTorch 는 0.90 으로 하락, 18 에폭 0.82 까지 내려갔다가 회복). 후반 수렴 속도 차이는 플래토 탈출 시점의 실행마다 다른 편차로 보인다(구조·스케줄·초기 손실은 일치). 그리디 생성 답변은 책처럼 학습 데이터 답을 꺼내 오는 수준이고, 일부 질문에는 빈 답이 나왔다.
  Keras 와 다른 점: MultiHeadAttention/Encoder/Decoder 는 책처럼 직접 구현(마스크도 책과 같은 1=가림, `mask*-1e9`). 함수형 모델·Lambda → `nn.Module` forward, PE 는 buffer.
  `sample_weight` → `CrossEntropyLoss(ignore_index=PAD_ID)`. 표시 손실은 non-pad 토큰 평균이라 Keras(전체 토큰 수로 나눔)보다 약 1/0.618 배 크다(markdown 에 설명). 정확도는 같은 정의(non-pad).
  `CosineDecayRestarts(5e-4, 1000)` → `CosineAnnealingWarmRestarts(T_0=1000, T_mult=2)` 배치마다 step. 임베딩 U(±0.05)·선형층 Xavier 로 Keras 초기화에 맞춤(PyTorch 기본 N(0,1) 임베딩 × √256 은 PE 를 덮어 버림).
  마지막 input() 루프 셀은 그대로 두었다(검증 사본에서는 예시 질문 출력으로 교체).

- **ch11_MP_C1.ipynb** (NSMC 감정 분석) — 검증: 2만 개 부분집합·3 에폭 사본 + 책 설정 전체 실행(mps, 약 27분) 모두 오류 없음. 파라미터 수 2,073,217 로 책과 같다.
  결과: 에폭 1~3 (acc/loss/val_acc/val_loss) 0.684/0.537/0.807/0.403, 0.816/0.380/0.812/0.399, 0.825/0.357/0.804/0.413 → 3 에폭에서 조기 종료·2 에폭 가중치 복원, 테스트 정확도 **0.8040**(책 0.6859/0.5368/0.8036/0.4021, 0.8129/0.3825/0.8109/0.3968, 0.8231/0.3601/0.8096/0.4095, 테스트 0.8030). 거의 같다.
  Keras 와 다른 점: Keras `Tokenizer`/`pad_sequences` 를 같은 동작의 짧은 클래스로 직접 구현(Keras legacy Tokenizer 와 word_index·패딩 결과가 train/test 전체에서 완전히 일치함을 확인, truncating='pre' 포함).
  `layers.MultiHeadAttention` → `nn.MultiheadAttention(batch_first=True)`; 마스크 뜻이 반대라 `key_padding_mask = (inputs == 0)`(True=무시). 토큰이 하나도 없는 문장(훈련 240개, 테스트 63개)은 모든 키가 가려져 nan 이 나므로 그 행은 마스크를 해제(Keras 는 이때 균등 어텐션).
  in_proj Q/K/V 를 각각 Xavier 로 초기화(Keras 와 같게), 임베딩 U(±0.05). sigmoid+binary_crossentropy → 로짓 + `BCEWithLogitsLoss`, 예측은 `torch.sigmoid`.
  `validation_split=0.1` → 셔플 전 뒤쪽 10% `Subset`(Keras 와 동일), EarlyStopping(patience=1, restore_best_weights) → fit 루프 안 몇 줄. Gradio 설명 문구만 "파이토치를 이용한"으로 변경. 검증 사본에서는 `launch(share=True)` 대신 로컬 launch→close 와 예시 예측으로 대체.
