# 딥러닝 심화

Deep2 0~2강과 실습 노트북의 해설 7편이다. 노션에 정리한 수식과 기존 실습 그림 14개를 연결했다. 그래프와 수치는 원본 저장 결과이며 이번에 재학습한 값은 아니다.

## 확률분포와 생성 모델

- [노이즈와 데이터 분포](00-noise.md)
- [표현 학습과 정보이론](01-information-theory.md): 엔트로피, 교차 엔트로피, KL, JS
- [MLE·MAP와 가우시안 혼합](02-distribution-learning.md): NLL, 혼합 분포, 과적합

## 순환 신경망

- [RNN과 BPTT](03-rnn-bptt.md): 은닉 상태, 기울기, 절단 역전파
- [LSTM과 GRU](04-lstm-gru.md): 게이트와 상태의 계산
- [한글 수사 문자 언어 모델](05-korean-charlm.md): 데이터 구성, 학습과 생성, 기존 시험 결과
- [임베딩과 게이트 시각화](06-embedding-gates.md): PCA, 코사인 유사도, 게이트 히트맵

강의 원본과 정답 전체는 포함하지 않았다. Attention·Transformer·VAE·GAN·Diffusion의 전체 구현을 완료했다는 뜻은 아니다.
