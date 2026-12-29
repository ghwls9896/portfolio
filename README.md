# 이호진 | 개발 포트폴리오

금오공과대학교 인공지능공학전공 · Unity / C# · Python / AI

[Notion 포트폴리오](https://app.notion.com/p/1d9ffd22469948029b64a6f2ce18058a) · [학습 기록](STUDY-MAP.md)

## 대표 프로젝트

### [CampusCommons](https://github.com/ghwls9896/CampusCommons)
**2026.11–12 · Unity 6 / C# · 팀 프로젝트**

학생들이 공부하고 퀴즈·탈출 게임을 하는 3D 공간입니다. 공용 공간과 탈출룸을 담당했습니다.

- 빠른 이동 중 캐릭터가 스쳐 지나가도 포획을 놓치지 않게 프레임 사이 상대 이동을 검사했습니다. 벽과 다른 층, 순간이동은 제외했습니다. [구현·Play Mode 검사 #27](https://github.com/ghwls9896/CampusCommons/pull/27)
- 배전함의 두 단계 복구와 추격 경로, 최종 음악 전환을 조정했습니다. [#37](https://github.com/ghwls9896/CampusCommons/pull/37) · [학교 씬 통합 #39](https://github.com/ghwls9896/CampusCommons/pull/39)
- 기존 웹캠 판정 5개를 아바타 자세와 소품으로 연결하고, 좌석·상점 상태별 카메라 입력을 처리했습니다. [#107](https://github.com/ghwls9896/CampusCommons/pull/107) · [공간·이름표 #114](https://github.com/ghwls9896/CampusCommons/pull/114) · [#117](https://github.com/ghwls9896/CampusCommons/pull/117)

각 PR에 변경 범위와 테스트 조건이 남아 있습니다. 실제 카메라·다인 접속과 조작감은 일부 미검증입니다.

### 냉장메이트
**2026.12 · AI 웹앱 MVP · 팀 과제**

냉장고 사진에서 재료를 찾고, 확인·수정 후 저장해 레시피를 추천하는 앱입니다. 앱과 MVP를 담당했습니다. 시연과 사진 인식 결과는 [Notion 포트폴리오](https://app.notion.com/p/1d9ffd22469948029b64a6f2ce18058a)에서 볼 수 있습니다. 공개 소스 저장소는 없습니다.

### [결석](projects/project-absence)
**Unity / C# · 1인칭 호러 · Day0 프로토타입**

<img src="projects/project-absence/images/Hospital-Exploration.png" alt="결석 병원 탐색 실행 화면" width="560">

병실 탐색, NPC 대화, 단서 수집, 시설관리 패널, 옥상 진입을 연결했습니다. 일부 게임 로직과 스크린샷만 공개되어 전체 프로젝트 빌드는 포함하지 않습니다.

### [STL-10 이미지 분류](studies/stl10)
**Python / PyTorch · 딥러닝 과제**

10개 이미지 클래스를 분류하기 위해 CNN 구조와 증강, 전이학습, pseudo-label을 비교했습니다. 원본에 저장된 결과는 기본 PyTorch CNN 56.4875%, Custom CNN 80.2625%, ResNet18 + pseudo-label 95.5750%입니다. 모델 구조와 입력 크기·학습 조건도 함께 바뀌었으므로 단일 기법의 효과로 해석하지 않습니다. [실험 조건과 한계](studies/stl10/README.md)

## 기타 개발 프로젝트

| 프로젝트 | 구현 | 공개 범위 |
|---|---|---|
| [Huffman 압축](projects/huffman) | 트리·비트 인코딩·Tkinter/CLI | 구현 소스 + 샘플 |
| [Chicken POS](projects/chicken-pos) | PyQt6·JSON·주문/재고 | 구현 소스 + 가상 데이터 |
| [숫자 카드 게임](projects/number-card) | Pygame·카드/덱·CPU 진행 | 구현 소스 |
| [아이템 틱택토](projects/item-tictactoe) | 보드 규칙·미니맥스·아이템 | 구현 소스 |
| [실시간 채팅](projects/realtime-chat) | Flutter·Node.js·Socket.IO | 프로토타입 |
| [주택 가격](projects/house-prices) | Random Forest·Streamlit | 학습용 앱 |

## 데이터·딥러닝

| 실습 | 내용 |
|---|---|
| [DengAI](studies/dengai) | 도시별 시계열 EDA, 예측, 후처리 |
| [Flu Shot](studies/flu-shot) | 결측치·범주형 데이터와 두 분류 목표 |
| [프레임워크 비교](studies/framework-comparison) | 신경망 정확도·실행 시간과 비교 조건 |
| [BDD100K](studies/bdd100k) | 객체 탐지와 파라미터 효율, 평가의 한계 |
| [딥러닝 심화](studies/deep-learning-advanced) | 정보이론, 분포 학습, RNN/LSTM, 문자 생성 |
| [데이터 분석](studies/data-analysis) | 환율·시각화·회귀·시계열 |
| [Python 기초](studies/python-fundamentals) | 수업 문법·실습 |

[전체 학습 자료](STUDY-MAP.md) · [실행 및 검증 기록](VERIFICATION.md) · [출처와 공개 범위](ATTRIBUTION.md)

이곳의 모델 수치는 보존된 실험 기록이며 문서 수정 때 재학습한 결과는 아닙니다. 필요한 데이터나 외부 자산은 각 프로젝트 문서에 적었습니다.

## 이전 기록

[1학년](https://github.com/ghwls9896/1_grade) · [2학년](https://github.com/ghwls9896/2_grade) · [게임 저장소](https://github.com/ghwls9896/game) · [DataScience 교재 포크](https://github.com/ghwls9896/DataScience)
