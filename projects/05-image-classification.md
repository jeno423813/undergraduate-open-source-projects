# MLP 기반 이미지 분류

## 개요
학부 딥러닝 실습에서 MNIST 및 CIFAR-10 이미지 데이터셋을 이용한 기본 신경망 학습과 분류 모델의 성능 비교를 수행했다.

| 데이터셋 | 일반적인 입력 형태 | 분류 대상 |
| --- | --- | --- |
| MNIST | 28×28 흑백 이미지 | 숫자 0~9 |
| CIFAR-10 | 32×32 RGB 이미지 | 10개 사물 범주 |

## 오픈소스 활용
- [TensorFlow](https://github.com/tensorflow/tensorflow) 및 [Keras](https://github.com/keras-team/keras): 모델 구성과 학습 실습.
- [PyTorch](https://github.com/pytorch/pytorch): 학부 딥러닝 프레임워크 기초 활용 경험으로 포트폴리오에 기재.
- NumPy, Matplotlib: 배열 처리 및 시각화 관련 실습.

## 학습 과정
```mermaid
flowchart LR
 A[이미지 및 레이블] --> B[입력 전처리]
 B --> C[MLP 학습]
 C --> D[분류 결과 및 성능 비교]
```

다층 퍼셉트론의 입력층, 은닉층 및 출력층을 구성하고, 학습 과정에서 분류 성능이 어떻게 달라지는지 비교하는 기초 실습을 진행했다.

## 기록 범위
지원용 포트폴리오에서 MNIST·CIFAR-10 및 MLP 분류 모델 구현 경험을 확인했다. 프레임워크별 최종 제출 코드, 정확도, 하이퍼파라미터 및 실험 환경은 미확인이다.
