# 데이터 분석 및 군집화

## 개요
2023년 12월 데이터 분석 관련 실습 기록을 정리했다. CSV 형태의 데이터를 이용해 군집화 및 시각화 방법을 다루었다.

## 기술
| 오픈소스 | 역할 |
| --- | --- |
| [pandas](https://github.com/pandas-dev/pandas) | 표 형태 데이터 처리 |
| [scikit-learn](https://github.com/scikit-learn/scikit-learn) | 군집화 및 평가 방법 |
| [SciPy](https://github.com/scipy/scipy) | 계층적 군집화 및 덴드로그램 |
| [Matplotlib](https://github.com/matplotlib/matplotlib) | 산점도 및 분석 결과 시각화 |

## 실습 내용
- CSV 데이터 로딩 및 특징 확인
- K-means 군집화와 계층적 군집화 방식 비교
- 실루엣 점수를 이용한 군집 품질 평가 방법
- 군집별 데이터 분포를 산점도로 시각화

K-means는 군집 중심을 반복적으로 갱신하는 방식이고, 계층적 군집화는 데이터 간 거리를 기반으로 군집의 병합 관계를 표현하는 방식이다.

## 기록 범위
이 항목은 이전 프로젝트 정리 기록에 근거한 후보 실적이다. 원본 코드, 실제 데이터셋 및 군집 결과의 직접 증거가 아직 확보되지 않았으므로 최종 제출 실적에 포함하기 전 확인이 필요하다.
