# Neural Style Transfer

## 프로젝트 개요
2023년 4월 이미지 스타일 변환 실습. 콘텐츠 이미지의 내용과 스타일 이미지의 시각적 특성을 결합하는 신경망 기반 이미지 처리 방법을 다루었다.

## 오픈소스 활용
| 라이브러리 | 역할 |
| --- | --- |
| [TensorFlow](https://github.com/tensorflow/tensorflow) | 텐서 연산 및 신경망 실행 |
| [Keras](https://github.com/keras-team/keras) | VGG19 기반 특징 추출 구현안 |
| [TensorFlow Hub](https://github.com/tensorflow/hub) | 공개 모델 활용 방식 실습 |
| [NumPy](https://github.com/numpy/numpy) | 이미지 배열 연산 |
| [Pillow](https://github.com/python-pillow/Pillow) | 입력 이미지 로딩 및 변환 |

## 구현 과정
1. 콘텐츠와 스타일 이미지 입력 및 크기·형식 전처리.
2. 공개 모델을 이용한 스타일 변환 또는 VGG19 기반 특징 추출 방식 검토.
3. 콘텐츠 특징과 스타일 특징의 차이를 계산하는 손실 함수 구성.
4. 출력 텐서를 이미지 형식으로 후처리.

VGG19 기반 구현안에서는 Gram matrix를 이용한 스타일 표현, 콘텐츠 손실과 스타일 손실, Adam 최적화 방식이 논의되었다. 사전학습 모델 활용 방식과 직접 최적화 방식은 별도의 실습 접근이며 동일한 최종 코드로 단정하지 않는다.

## 학습 내용
사전학습된 신경망 활용, 이미지 텐서 전처리, 특징 표현과 손실 함수, 출력 이미지 복원.

## 기록 범위
당시 Colab 작업 대화에서 TensorFlow, TensorFlow Hub, NumPy, Pillow 사용을 확인했다. VGG19 구현은 개발 중 논의된 방식이며 최종 결과 이미지, 학습 완료 여부 및 원본 노트북은 확보되지 않았다.
