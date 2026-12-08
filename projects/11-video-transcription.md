# 영상 전사 도구

## 개요
2026년 12월 국어국문학 졸업논문 분석 자료 구축을 위해 영상 음성을 텍스트로 변환하는 Python 프로그램 개발을 진행했다.

## 활용 기술
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper): Whisper 기반 음성 인식 실행 환경.
- [PyAV](https://github.com/PyAV-Org/PyAV): 미디어 입력 및 디코딩 관련 의존성.
- [Python](https://github.com/python/cpython): 실행 환경.

## 개발 목표
```mermaid
flowchart LR
 A[영상 입력] --> B[오디오 디코딩]
 B --> C[음성 인식]
 C --> D[전사 텍스트]
```

영상 파일로부터 음성 데이터를 얻고 음성 인식 모델을 이용해 분석 가능한 텍스트를 생성하는 도구를 목표로 했다.

## 개발 기록
Python 3.12 가상환경에서 PyAV 설치 및 실행 경로 문제를 해결하는 작업이 이루어졌다.

## 기록 범위
개발 및 오류 해결 단계의 기록이다. 정상 실행, 전체 영상 전사 완료 및 성능은 확인되지 않았다. 연구 대상 영상 및 전사 자료는 공개하지 않는다.
