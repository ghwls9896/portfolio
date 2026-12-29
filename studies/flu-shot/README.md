# Flu Shot · 백신 접종 설문 분석

DrivenData의 Flu Shot Learning 후보 대회를 분석한 데이터공학 과제다. 한 사람의 설문으로 H1N1과 계절성 독감 접종 확률을 각각 예측하며, 평가 지표는 두 목표의 ROC AUC 평균이다.

[탐색 노트북](analysis.ipynb)에서는 응답자 ID로 학습 입력과 정답을 병합하고, 두 접종률의 교차표, 결측률 및 의사 권고·연령·보험·직업·교육·소득별 접종률을 비교했다. 기존 분석 기록상 H1N1 접종자는 약 21.2%, 계절성 독감 접종자는 약 46.6%였다. 이는 원본 설문의 집단별 차이이며 인과 효과를 검증한 결과가 아니다.

Logistic Regression, Random Forest, Gradient Boosting, LightGBM은 모델링 계획에만 있다. 이 공개본에는 실제 학습·검증·제출 코드나 최종 대회 점수가 없다. 연습 대회에서 제공하는 네 CSV를 별도로 준비해야 탐색 코드를 실행할 수 있다.

[노션](https://app.notion.com/p/35e1b45f6f0780c7b1b4ce7254b599f7)
