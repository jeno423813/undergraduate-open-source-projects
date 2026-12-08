# 학부 오픈소스 활용 프로젝트

중앙대학교 예술공학부 재학 중 수행한 소프트웨어 개발, 컴퓨터비전, 인공지능, 데이터 분석 및 인터랙티브 미디어 프로젝트를 정리한 기록이다.

## 과제 원본으로 확인한 오픈소스 활용

### 손동작 인식 게임 · 오픈소스 프로그래밍 팀 과제

웹캠으로 손동작을 인식해 ‘곰다리 새다리’와 ‘엄지·새끼손가락 바꾸기’를 진행하는 게임을 팀으로 제작했다. 최종 제출 설명서와 코드에서 MediaPipe 손 랜드마크, OpenCV, NumPy를 확인했다. MediaPipe로 검출한 손가락 마디 좌표를 사용해 손동작을 판별하고, 정해진 동작에 맞으면 게임을 진행하도록 구현했다.

- 사용 도구 · [MediaPipe](https://github.com/google-ai-edge/mediapipe), [OpenCV](https://github.com/opencv/opencv), [NumPy](https://github.com/numpy/numpy)
- 확인 자료 · 오픈소스 프로그래밍 팀 과제 제출 설명서, `data_get.py`, 손동작 처리 코드

### 캐릭터 동작 재현 · 인공지능과 머신러닝 기말 과제

2025학년도 2학기 기말 보고서에 MediaPipe BlazePose를 기본 모델로 사용한 기록이 있다. 웹캠으로 추정한 관절 좌표를 캐릭터 동작에 적용하는 과정에서 발 높이와 캐릭터 관절 구조 차이로 발생하는 왜곡을 검토했다.

### ASTRONOMY MAGAZINE · 웹 팀 과제

천문 콘텐츠를 소개하는 웹페이지를 팀으로 제작했다. 제출용 HTML의 제작자 표기에서 [HTML5 UP의 Editorial](https://html5up.net/editorial) 템플릿 사용을 확인했고, 포함된 스크립트 파일에서 [jQuery](https://github.com/jquery/jquery) 3.6.0을 확인했다.

## 프로젝트 목록

| 프로젝트 | 주요 기술 | 기록 범위 |
| --- | --- | --- |
| [AI 인터랙티브 졸업전시](projects/01-ai-interactive-exhibition.md) | Python, Whisper, gTTS, pygame, Arduino | 포트폴리오 및 구현 기록 |
| [Neural Style Transfer](projects/02-neural-style-transfer.md) | TensorFlow, Keras, TensorFlow Hub, NumPy, Pillow | 2023년 실습·개발 기록 |
| [포토모자이크 및 이미지 처리](projects/03-photomosaic.md) | Python, OpenCV | 2023년 작품 제작 및 포트폴리오 |
| [3D 그래픽스 및 미로](projects/04-computer-graphics.md) | C++, OpenGL, GLUT, SOIL | 그래픽스 과제 및 포트폴리오 |
| [MLP 이미지 분류](projects/05-image-classification.md) | TensorFlow, Keras, PyTorch, MNIST, CIFAR-10 | 학부 실습 및 포트폴리오 |
| [데이터 분석 및 군집화](projects/06-data-clustering.md) | pandas, scikit-learn, SciPy, Matplotlib | 과거 실습 기록, 원본 확인 필요 |
| [자연어 처리 및 챗봇](projects/07-nlp-chatbot.md) | Python, NLTK, Rasa | 기술 활용 기록 및 포트폴리오 |
| [졸업전시 연계 웹페이지](projects/10-exhibition-web.md) | Noto Serif KR | 공개 원본 저장소 |

## 기존 공개 저장소

- [QRtest](https://github.com/jeno423813/QRtest): 결과에 대한 응답을 묻는 웹페이지

## 참고용 포크

- [web-camera](https://github.com/jeno423813/web-camera): [원본](https://github.com/code-scalper/web-camera)의 포크
- [League-Of-Legend-Search-Bot](https://github.com/jeno423813/League-Of-Legend-Search-Bot): [원본](https://github.com/J-Hoplin/League-Of-Legend-Search-Bot)의 포크

포크는 원본 프로젝트의 독자 개발이나 기여를 증명하지 않으므로 별도로 분류한다.

## 기록 및 라이선스 안내

이 저장소는 2026년 12월에 기존 학부 프로젝트 기록을 정리한 문서 모음이다. 과거 원본 소스 코드가 확보되지 않은 항목은 설명 문서이며, 재현 가능한 실행 코드 또는 개발 완료를 보증하지 않는다. 일부 상세 구현 및 사용 라이브러리는 원본 확인이 필요하다. Gemini API, Google Colab, OpenGL 표준 자체는 오픈소스 소프트웨어와 구분한다. 외부 라이브러리의 라이선스는 각 공식 저장소를 참조하며, 팀 프로젝트 원본 및 외부 기관의 연구 자료는 공개하지 않는다.

이 자료는 오픈소스 **활용** 경험을 기록한 것이며, 외부 오픈소스에 대한 기여 실적을 주장하지 않는다.
