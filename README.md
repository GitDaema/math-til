# 말로 할 수 없는 것은 전혀 모르는 것과 마찬가지다.

컴퓨터 비전 연구에 필요한 수학 기초를 처음부터 다시 다지는 기록입니다.
공부한 내용을 책이나 다른 사람, 인공지능의 언어가 아닌 '내가 말할 수 있는 언어'로 작성합니다.
직접 문제를 공책에 손으로 풀고, 필요하다면 코드로도 확인합니다.
단기 기억에 의존하지 않기 위해, 같은 개념은 간격을 두고 공부하고 테스트합니다.

## 최신 기록 — 12/16

**8.2.2: 손실 함수와 노름, SR 실험 연결**

<p>
  <img src="ch08_when-models-meet-data/1216_loss-norm-sr.png" width="49%">
</p>


## 전체 기록

**표의 번호를 누르면 해당 날짜의 기록 이미지가 열립니다.**

| 날짜 | 내용 | 기록 |
|---|---|---|
| 12/16 | 8.2.2 손실 함수와 노름, SR 실험 연결 | [1](ch08_when-models-meet-data/1216_loss-norm-sr.png) |
| 12/15 | 4.1 행렬식과 넓이, 외적 | [1](ch04_matrix-decompositions/1215_determinant-area-cross-product.png) |
| 12/14 | 푸리에 변환 2: 이미지의 고주파 | [1](extra_signal-processing/1214_image-frequency.png) |
| 12/13 | 푸리에 변환 1: 시간 영역과 주파수 영역 | [1](extra_signal-processing/1213_fourier-intro.png) |
| 12/12 | 5.2 편미분과 그래디언트, 7.1 경사하강법 | [1](ch05_vector-calculus/1212_partial-derivatives-gradient.png) · [2](ch07_continuous-optimization/1212_gradient-descent.png) |
| 12/10 | 2.1 해가 없음, 하나, 무한 (Example 2.2) | [1](ch02_linear-algebra/1210_linear-systems-2.png) |
| 12/05 | 2.1 연립일차방정식의 일반형 | [1](ch02_linear-algebra/1205_linear-systems-1.png) |
| 12/04 | 2장 도입부: 벡터의 정의 | [1](ch02_linear-algebra/1204_vectors-intro.png) |
| 12/03 | 백지 테스트 2차 (3문항) | [보기](00_blank-test/round2_1203.md) |
| 12/02 | 3.3 유도된 노름과 거리, 3.4 각도와 직교, 3.5 정규직교 기저와 직교좌표계 | [1](ch03_analytic-geometry/1202_lengths-distances.png) · [2](ch03_analytic-geometry/1202_angles-orthonormal-basis.png) |
| 12/01 | 3.2.2 대칭·양의 정부호, 내적의 정의, Example 3.3 | [1](ch03_analytic-geometry/1201_inner-product-3.png) · [2](ch03_analytic-geometry/1201_inner-product-4.png) |
| 11/30 | 3.2 점곱, 쌍선형 사상 | [1](ch03_analytic-geometry/1130_inner-product-1.png) · [2](ch03_analytic-geometry/1130_inner-product-2.png) |
| 11/29 | 3.1 노름 (ℓ1, ℓ2, 세 조건) | [1](ch03_analytic-geometry/1129_norm-1.png) · [2](ch03_analytic-geometry/1129_norm-2.png) |
| 11/29 | 백지 테스트 1차 | [보기](00_blank-test/round1_1129.md) |

## 교재
- Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong,
  *Mathematics for Machine Learning*, Cambridge University Press, 2020.
  (저자 공개 PDF: https://mml-book.github.io/)
- 교재에 없는 내용은 사용한 자료를 해당 폴더에 따로 밝힙니다.

## AI 사용 규칙
- 개념 설명과 연습 문제 일부는 AI에게 받되, 교재로 교차 검증
- 정리, 답안, 코드는 직접 작성, 전부 끝난 뒤에만 AI의 피드백을 받고 마무리

## 진행

12/02: 3장 일부를 먼저 공부하던 중, 2장 지식이 필요한 부분을 만나서 넘어가고 추후 보충하기로 함

### 백지 테스트
- [x] 1차
- [x] 2차 (직교좌표계, 노름, 내적 3문항. 나머지 4문항은 다음 회차)

### 1. 선형대수 (교재 2장)
- [ ] 연립일차방정식과 행렬
- [ ] 가우스 소거법
- [ ] 벡터 공간, 일차 독립
- [ ] 기저와 랭크
- [ ] 선형 사상

### 2. 해석 기하 (교재 3장)
- [x] 노름 (3.1)
- [x] 내적 (3.2.1 ~ 3.2.2)
- [ ] 대칭 양의 정부호 행렬 (3.2.3)
- [x] 길이와 거리 (3.3)
- [ ] 각도와 직교 (3.4)
- [ ] 정규직교 기저 (3.5)
- [ ] 사영 (3.8)
- [x] 외적 (교재 밖 정의, 4.1 행렬식과 연결)

### 3. 행렬 분해 (교재 4장)
- [ ] 행렬식과 대각합
- [ ] 고윳값과 고유벡터
- [ ] 고윳값 분해
- [ ] 특잇값 분해(SVD)

### 4. 벡터 미적분 (교재 5장)
- [ ] 일변수 미분
- [x] 편미분과 기울기(gradient)
- [ ] 연쇄법칙
- [ ] 역전파와 자동 미분

### 5. 확률 (교재 6장)
- [ ] 확률의 기초, 합 법칙과 곱 법칙
- [ ] 베이즈 정리
- [ ] 평균과 분산
- [ ] 가우시안 분포

### 6. 최적화 (교재 7장)
- [x] 경사하강법
- [ ] 학습률과 모멘텀
- [ ] 확률적 경사하강법(SGD)

### 7. 신호 처리 (별도 자료)
- [ ] 복소수와 오일러 공식
- [x] 사인파와 주파수
- [ ] 푸리에 급수
- [x] 푸리에 변환
- [ ] 이산 푸리에 변환(DFT)과 FFT
- [ ] 이미지의 2차원 푸리에 변환