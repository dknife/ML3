# 으뜸 머신러닝 3판

『으뜸 머신러닝』 3판(강영민, 박동규, 김성수, 생능출판사)의 소스 코드와 데이터 저장소입니다.

- `Code/` : 장·절별 주피터 노트북(책에 실린 코드 그대로). 각 링크의 **Colab** 을 누르면 바로 실행할 수 있습니다.
- `data/` : 책에서 사용하는 데이터. 코드에서는 `https://github.com/dknife/ML3/raw/main/data/파일이름` 으로 읽습니다.
- `CodeTorch/` : 신경망 예제(6~11장, 부록 A.16)를 파이토치(PyTorch)로 옮긴 노트북. `Code/`와 같은 파일 이름이며, 셀 순서와 변수 이름을 맞추어 책과 나란히 비교할 수 있습니다. 장마다 `NOTES.md`에 케라스 결과와의 비교를 적었습니다. 넘파이·사이킷런만 쓰는 노트북은 `Code/`의 것을 그대로 쓰면 됩니다.

실행 환경(책의 출력을 만든 환경): Python 3.11 이상, NumPy 2, pandas 3, scikit-learn 1.5 이상, Keras 3(TensorFlow 2.16 이상), PyTorch 2. pandas 2.2에서도 동작합니다.

## 2장 머신러닝을 위한 기초지식

- [2.10 머신러닝 구현을 위한 언어와 라이브러리](Code/ch02/ch02_10.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch02/ch02_10.ipynb)

## 3장 선형 회귀와 지도 학습

- [3.3 실제 데이터를 읽고 가설 만들어 보기](Code/ch03/ch03_03.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_03.ipynb)
- [3.4 좋은 가설과 모델의 오차](Code/ch03/ch03_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_04.ipynb)
- [3.5 데이터 관계를 설명하는 선형 회귀 함수의 시각적 이해](Code/ch03/ch03_05.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_05.ipynb)
- [3.7 오차로 가설을 평가하고 좋은 가설 찾기](Code/ch03/ch03_07.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_07.ipynb)
- [3.8 기계학습의 개념으로 해석하는 선형 회귀](Code/ch03/ch03_08.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_08.ipynb)
- [3.9 Scikit-Learn을 이용한 선형 회귀](Code/ch03/ch03_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_09.ipynb)
- [3.11 회귀분석의 닫힌 해 - 정규 방정식](Code/ch03/ch03_11.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_11.ipynb)
- [3.12 다변량 선형 회귀 연습을 위한 데이터 다루기](Code/ch03/ch03_12.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_12.ipynb)
- [3.13 다변량 선형 회귀 데이터를 이용한 훈련과 테스트](Code/ch03/ch03_13.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_13.ipynb)
- [3.14 데이터 정규화와 표준화](Code/ch03/ch03_14.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch03/ch03_14.ipynb)

## 4장 분류와 군집화로 이해하는 지도 학습과 비지도 학습

- [4.2 k-NN 알고리즘을 위한 데이터 준비](Code/ch04/ch04_02.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_02.ipynb)
- [4.3 사이킷런을 이용한 k-NN 알고리즘의 적용](Code/ch04/ch04_03.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_03.ipynb)
- [4.4 붓꽃 데이터를 이용한 k-NN 활용 연습](Code/ch04/ch04_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_04.ipynb)
- [4.5 학습된 k-NN 분류기의 성능 평가](Code/ch04/ch04_05.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_05.ipynb)
- [4.6 사이킷런의 성능 지표 함수들](Code/ch04/ch04_06.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_06.ipynb)
- [4.7 앙상블 - 머신러닝의 민주주의](Code/ch04/ch04_07.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_07.ipynb)
- [4.8 군집화의 개념과 비지도 학습](Code/ch04/ch04_08.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_08.ipynb)
- [4.9 k-평균 알고리즘 살펴보기](Code/ch04/ch04_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_09.ipynb)
- [LAB 4-1 붓꽃 데이터 군집화의 정확성을 분석하자](Code/ch04/ch04_LAB_4_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_LAB_4_1.ipynb)
- [미니 프로젝트 A1 잡음제거: k-NN의 활용](Code/ch04/ch04_MP_A1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch04/ch04_MP_A1.ipynb)

## 5장 다항 회귀, 결정 트리, SVM 등의 다양한 기계학습 기법들

- [5.1 다항 회귀의 개념과 비선형 회귀](Code/ch05/ch05_01.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_01.ipynb)
- [5.2 다항 회귀의 문제점 – 과적합과 폭발적인 복잡도 증가](Code/ch05/ch05_02.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_02.ipynb)
- [LAB 5-1 다항 회귀의 회귀 함수를 그려 보자](Code/ch05/ch05_LAB_5_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_LAB_5_1.ipynb)
- [5.7 사이킷런의 결정 트리로 붓꽃 분류하기](Code/ch05/ch05_07.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_07.ipynb)
- [LAB 5-2 꽃받침의 너비와 길이로 결정 트리를 만들자](Code/ch05/ch05_LAB_5_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_LAB_5_2.ipynb)
- [5.11 사이킷런을 이용한 서포트 벡터 머신 사용하기](Code/ch05/ch05_11.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_11.ipynb)
- [5.12 다항 특징 변환을 통한 비선형 SVM의 구현](Code/ch05/ch05_12.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_12.ipynb)
- [LAB 5-3 비선형 SVM을 이용한 데이터 분류](Code/ch05/ch05_LAB_5_3.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_LAB_5_3.ipynb)
- [LAB 5-4 커널 트릭을 이용한 비선형 SVM](Code/ch05/ch05_LAB_5_4.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_LAB_5_4.ipynb)
- [심화문제](Code/ch05/ch05_exercises.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_exercises.ipynb)
- [미니 프로젝트 B1 얼굴 찾기: SVM으로 분류하기](Code/ch05/ch05_MP_B1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch05/ch05_MP_B1.ipynb)

## 6장 문제와 돌파구: 인공 신경망 기초

- [LAB 6-1 AND / OR 연산을 수행하는 퍼셉트론](Code/ch06/ch06_LAB_6_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch06/ch06_LAB_6_1.ipynb)
- [LAB 6-2 논리합을 수행하는 퍼셉트론 만들기](Code/ch06/ch06_LAB_6_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch06/ch06_LAB_6_2.ipynb)
- [LAB 6-3 다양한 논리 연산이 가능하게 퍼셉트론 훈련하기](Code/ch06/ch06_LAB_6_3.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch06/ch06_LAB_6_3.ipynb)
- [LAB 6-4 XOR 연산이 가능한 다층 퍼셉트론 만들기](Code/ch06/ch06_LAB_6_4.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch06/ch06_LAB_6_4.ipynb)
- [LAB 6-5 다층 퍼셉트론으로 비선형 회귀 구현하기](Code/ch06/ch06_LAB_6_5.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch06/ch06_LAB_6_5.ipynb)
- [6.9 신경망을 설계하고 훈련하는 도구: 텐서플로](Code/ch06/ch06_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch06/ch06_09.ipynb) · **PyTorch**: [노트북](CodeTorch/ch06/ch06_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch06/ch06_09.ipynb)
- [심화문제](Code/ch06/ch06_exercises.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch06/ch06_exercises.ipynb) · **PyTorch**: [노트북](CodeTorch/ch06/ch06_exercises.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch06/ch06_exercises.ipynb)

## 7장 고급 인공 신경망 구현

- [7.2 심층 신경망 학습의 돌파구 - 연결강도 초기화](Code/ch07/ch07_02.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_02.ipynb)
- [7.4 경사하강법의 문제를 개선한 최적화 기법](Code/ch07/ch07_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_04.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_04.ipynb)
- [7.5 MNIST 예제로 시작하는 신경망의 Hello World!](Code/ch07/ch07_05.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_05.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_05.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_05.ipynb)
- [7.6 케라스로 순차 심층 신경망 구축하기](Code/ch07/ch07_06.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_06.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_06.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_06.ipynb)
- [7.7 인공 신경망 학습 방법](Code/ch07/ch07_07.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_07.ipynb)
- [7.8 부드러운 최댓값: 소프트맥스 함수](Code/ch07/ch07_08.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_08.ipynb)
- [7.9 원-핫 인코딩과 평균 제곱 오차](Code/ch07/ch07_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_09.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_09.ipynb)
- [7.10 교차 엔트로피 오차의 도입](Code/ch07/ch07_10.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_10.ipynb)
- [7.11 정규화와 표준화](Code/ch07/ch07_11.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_11.ipynb)
- [7.12 배치·확률적·미니 배치 경사하강법](Code/ch07/ch07_12.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_12.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_12.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_12.ipynb)
- [7.13 더 깊은 층으로 정확도를 높여보고 검증도 하자](Code/ch07/ch07_13.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_13.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_13.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_13.ipynb)
- [7.14 학습데이터에만 최적화된 신경망 개선하기: 드롭아웃](Code/ch07/ch07_14.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_14.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_14.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_14.ipynb)
- [LAB 7-1 Fashion-MNIST 데이터 분류하기](Code/ch07/ch07_LAB_7_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_LAB_7_1.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_LAB_7_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_LAB_7_1.ipynb)
- [심화문제](Code/ch07/ch07_exercises.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch07/ch07_exercises.ipynb) · **PyTorch**: [노트북](CodeTorch/ch07/ch07_exercises.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch07/ch07_exercises.ipynb)

## 8장 신경망 부흥의 시작, 합성곱 신경망

- [LAB 8-1 합성곱을 만들어보자](Code/ch08/ch08_LAB_8_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch08/ch08_LAB_8_1.ipynb) · **PyTorch**: [노트북](CodeTorch/ch08/ch08_LAB_8_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch08/ch08_LAB_8_1.ipynb)
- [8.7 합성곱 신경망 모델의 구성](Code/ch08/ch08_07.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch08/ch08_07.ipynb) · **PyTorch**: [노트북](CodeTorch/ch08/ch08_07.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch08/ch08_07.ipynb)
- [LAB 8-2 합성곱 신경망으로 패션 MNIST 분류를 개선하기](Code/ch08/ch08_LAB_8_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch08/ch08_LAB_8_2.ipynb) · **PyTorch**: [노트북](CodeTorch/ch08/ch08_LAB_8_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch08/ch08_LAB_8_2.ipynb)
- [8.9 전이 학습 – 이미 훈련된 모델을 고쳐 쓰기](Code/ch08/ch08_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch08/ch08_09.ipynb) · **PyTorch**: [노트북](CodeTorch/ch08/ch08_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch08/ch08_09.ipynb)
- [미니 프로젝트 B2 얼굴 찾기: CNN 활용하기](Code/ch08/ch08_MP_B2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch08/ch08_MP_B2.ipynb) · **PyTorch**: [노트북](CodeTorch/ch08/ch08_MP_B2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch08/ch08_MP_B2.ipynb)
- [미니 프로젝트 B3 얼굴 찾기: 전이 학습 활용하기](Code/ch08/ch08_MP_B3.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch08/ch08_MP_B3.ipynb) · **PyTorch**: [노트북](CodeTorch/ch08/ch08_MP_B3.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch08/ch08_MP_B3.ipynb)

## 9장 순차적 정보의 처리, 순환 신경망에서 “어텐션”으로

- [9.4 텐서플로를 이용한 간단한 RNN 모델 만들기](Code/ch09/ch09_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch09/ch09_04.ipynb) · **PyTorch**: [노트북](CodeTorch/ch09/ch09_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch09/ch09_04.ipynb)
- [9.5 RNN을 이용한 순차 데이터 예측](Code/ch09/ch09_05.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch09/ch09_05.ipynb) · **PyTorch**: [노트북](CodeTorch/ch09/ch09_05.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch09/ch09_05.ipynb)
- [9.6 RNN을 다층 구조로 만들어 파라미터는 줄이기](Code/ch09/ch09_06.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch09/ch09_06.ipynb) · **PyTorch**: [노트북](CodeTorch/ch09/ch09_06.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch09/ch09_06.ipynb)
- [LAB 9-1 장기 기억이 필요한 시퀀스를 예측해 보자](Code/ch09/ch09_LAB_9_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch09/ch09_LAB_9_1.ipynb) · **PyTorch**: [노트북](CodeTorch/ch09/ch09_LAB_9_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch09/ch09_LAB_9_1.ipynb)
- [LAB 9-2 어텐션 모델로 중요한 정보에 집중하자](Code/ch09/ch09_LAB_9_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch09/ch09_LAB_9_2.ipynb) · **PyTorch**: [노트북](CodeTorch/ch09/ch09_LAB_9_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch09/ch09_LAB_9_2.ipynb)

## 10장 차원을 넘나드는 변환: 잠재공간과 오토인코더

- [LAB 10-1 3차원 공간의 데이터에서 주성분을 찾아보자](Code/ch10/ch10_LAB_10_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_LAB_10_1.ipynb)
- [LAB 10-2 주성분을 추출해 이미지를 압축해 보자](Code/ch10/ch10_LAB_10_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_LAB_10_2.ipynb) · **PyTorch**: [노트북](CodeTorch/ch10/ch10_LAB_10_2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch10/ch10_LAB_10_2.ipynb)
- [10.4 특징, 그리고 잠재표현 학습](Code/ch10/ch10_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_04.ipynb) · **PyTorch**: [노트북](CodeTorch/ch10/ch10_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch10/ch10_04.ipynb)
- [LAB 10-3 오토인코더로 차원 축소하기](Code/ch10/ch10_LAB_10_3.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_LAB_10_3.ipynb) · **PyTorch**: [노트북](CodeTorch/ch10/ch10_LAB_10_3.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch10/ch10_LAB_10_3.ipynb)
- [LAB 10-4 다층 구조 오토인코더로 차원 축소/복원하기](Code/ch10/ch10_LAB_10_4.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_LAB_10_4.ipynb) · **PyTorch**: [노트북](CodeTorch/ch10/ch10_LAB_10_4.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch10/ch10_LAB_10_4.ipynb)
- [LAB 10-5 오토인코더를 이용한 이미지 압축과 복원](Code/ch10/ch10_LAB_10_5.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_LAB_10_5.ipynb) · **PyTorch**: [노트북](CodeTorch/ch10/ch10_LAB_10_5.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch10/ch10_LAB_10_5.ipynb)
- [LAB 10-6 오토인코더를 이용한 데이터 생성](Code/ch10/ch10_LAB_10_6.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_LAB_10_6.ipynb) · **PyTorch**: [노트북](CodeTorch/ch10/ch10_LAB_10_6.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch10/ch10_LAB_10_6.ipynb)
- [미니 프로젝트 A2 잡음제거: 오토인코더 활용](Code/ch10/ch10_MP_A2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch10/ch10_MP_A2.ipynb) · **PyTorch**: [노트북](CodeTorch/ch10/ch10_MP_A2.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch10/ch10_MP_A2.ipynb)

## 11장 어텐션만 있으면 막강한 트랜스포머

- [11.4 임베딩과 위치 인코딩](Code/ch11/ch11_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch11/ch11_04.ipynb)
- [LAB 11-1 트랜스포머를 이용한 챗봇](Code/ch11/ch11_LAB_11_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch11/ch11_LAB_11_1.ipynb) · **PyTorch**: [노트북](CodeTorch/ch11/ch11_LAB_11_1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch11/ch11_LAB_11_1.ipynb)
- [미니 프로젝트 C1 트랜스포머로 감정 분석하기](Code/ch11/ch11_MP_C1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/ch11/ch11_MP_C1.ipynb) · **PyTorch**: [노트북](CodeTorch/ch11/ch11_MP_C1.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/ch11/ch11_MP_C1.ipynb)

## 부록 A 머신러닝 구현을 위한 파이썬과 라이브러리

- [A.1 파이썬](Code/appA/appA_01.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_01.ipynb)
- [A.3 넘파이는 머신러닝을 위한 데이터 처리의 핵심 도구](Code/appA/appA_03.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_03.ipynb)
- [A.4 넘파이 활용의 기본 – 브로드캐스팅, 인덱싱, 슬라이싱](Code/appA/appA_04.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_04.ipynb)
- [A.5 벡터화 연산 – 넘파이 배열 계산 성능의 핵심](Code/appA/appA_05.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_05.ipynb)
- [A.6 논리 인덱싱으로 빠르게 데이터 추려내기](Code/appA/appA_06.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_06.ipynb)
- [A.7 넘파이 배열 만들기와 모양 바꾸기](Code/appA/appA_07.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_07.ipynb)
- [A.8 판다스 소개](Code/appA/appA_08.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_08.ipynb)
- [A.9 판다스로 데이터 읽고 확인하기](Code/appA/appA_09.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_09.ipynb)
- [A.10 데이터 시리즈 선택하여 시각화해 보기](Code/appA/appA_10.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_10.ipynb)
- [A.11 편리한 데이터 다루기 – 슬라이싱과 열 데이터 추가](Code/appA/appA_11.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_11.ipynb)
- [A.12 판다스를 이용한 데이터 분석](Code/appA/appA_12.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_12.ipynb)
- [A.13 데이터 정제와 결손값의 처리](Code/appA/appA_13.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_13.ipynb)
- [A.14 조건으로 데이터 걸러내기](Code/appA/appA_14.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_14.ipynb)
- [A.15 맷플롯립으로 그래프 그리기](Code/appA/appA_15.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_15.ipynb)
- [A.16 사이킷런과 케라스의 기본 사용 패턴](Code/appA/appA_16.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/Code/appA/appA_16.ipynb) · **PyTorch**: [노트북](CodeTorch/appA/appA_16.ipynb) · [Colab](https://colab.research.google.com/github/dknife/ML3/blob/main/CodeTorch/appA/appA_16.ipynb)

## 2판

2판의 코드와 정오표는 [dknife/ML2nd](https://github.com/dknife/ML2nd)에 있습니다.
