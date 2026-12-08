# AI 인터랙티브 졸업전시 — 만연한 불안의 해방

## 프로젝트 개요
불확실성에 대한 불안과 타로·성격 유형 검사 등 해석 도구에 대한 신뢰를 주제로 한 체험형 작품이다. AI와의 대화를 통해 관람객의 기대를 형성한 뒤 무작위 캡슐 결과를 제공하여 결과의 임의성과 바넘 효과를 인식하도록 구성했다.

## 시스템 구성
```mermaid
flowchart TD
 A[관람객과 AI 대화] --> B[AI 응답 생성]
 B --> C[음성 합성 및 재생]
 C --> D[캡슐 장치 상호작용]
 D --> E[무작위 결과지 확인]
 E --> F[자기 판단에 대한 성찰]
```

| 구성 요소 | 활용 방식 |
| --- | --- |
| [Python](https://github.com/python/cpython) | 대화 및 음성 출력 프로그램 구성 |
| [Whisper](https://github.com/openai/whisper) | 음성 인식 기능 개발 및 테스트 |
| [gTTS](https://github.com/pndurette/gTTS) | 응답 텍스트를 음성으로 변환 |
| [pygame](https://github.com/pygame/pygame) | 생성된 음성 재생 |
| [Arduino AVR Core](https://github.com/arduino/ArduinoCore-avr) | Arduino Uno 기반 제어 환경 |

Gemini 1.5 Flash는 응답 생성에 사용한 외부 API이며 오픈소스 모델로 분류하지 않는다.

## 구현 및 수행
- 대화 흐름과 5종 결과지 설계
- AI 응답, 음성 출력, 물리적 장치의 연계
- Arduino Uno, MG996R 서보 모터 2개, TTP223 터치 센서 기반 하드웨어 구성
- 실제 전시 현장 테스트 및 관람객 체험 운영

## 결과
2026년 대학원 지원용 포트폴리오에는 사용자 평가 86명과 관련 연구의 2025년 한국디지털콘텐츠학회 하계학술대회 우수논문상 수상이 기록되어 있다.

## 기록 범위
포트폴리오와 기존 개발 기록을 바탕으로 작성했다. Whisper의 최종 운영 버전 적용 여부는 미확인이며 팀 프로젝트 원본 코드는 공개하지 않는다.
