# 2024 LCK 서머 경기 기록으로 선수 포지션을 구분할 수 있을까?

[Colab에서 바로 열기](https://colab.research.google.com/github/jian5001/Esports-Performance-Prediction/blob/main/LCK_Final.ipynb)

경기 종료 후 선수별 기록으로 TOP, JUNGLE, MID, ADCARRY, SUPPORT를 분류한다. 팀원 다섯 명이 서로 다른 역할을 맡는다는 조건이 분류에 얼마나 도움이 되는지도 확인한다. 경기 전 적성이나 선수 기량은 측정하지 않는다.

## Colab 실행 방법

1. 위 링크에서 LCK_Final.ipynb를 열고 CPU 런타임에 연결한다. 인터넷 연결이 필요하다.
2. 런타임 → 모두 실행을 선택한다. 첫 셀은 scikit-learn 1.7.2를 설치한다. 재시작 안내가 나오면 세션을 다시 시작하고 모두 실행한다.
3. 저장소 최상위의 [LCK_Summer.csv](LCK_Summer.csv)를 자동으로 받아 /content/LCK_Summer.csv에 저장한다. 별도 폴더나 캐글 로그인이 필요 없다. 다운로드가 실패하거나 파일 검증 오류가 나면 저장소에서 CSV 원본을 내려받아 Colab 왼쪽 파일 탭의 /content에 같은 이름으로 올린 뒤 다시 실행한다.
4. 마지막 셀의 player를 목록에 있는 이름으로 바꿔 실행하면 해당 선수의 예측 결과를 볼 수 있다. 기본 예시는 Faker다.

## 데이터와 전처리

캐글 smvjkk의 [정규 시즌](https://www.kaggle.com/datasets/smvjkk/league-of-legends-lck-summer-season-2024-stats)과 [플레이오프](https://www.kaggle.com/datasets/smvjkk/league-of-legends-lck-summer-playoffs-2024-stats)를 사용했다. 두 게시물의 표시 라이선스는 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)이다. 게시자가 밝힌 출처는 [Games of Legends](https://gol.gg/)와 [LCK Global](https://www.youtube.com/@LCKglobal)이다. 제3자 권리까지 별도로 확인한 것은 아니다.

두 CSV를 합쳐 필요한 41개 열을 남기고 행 순서를 섞었다. 한 행은 선수 한 명의 한 세트다. 정규 시즌 209세트 2,090행으로 학습하고 이후 플레이오프 31세트 310행으로 평가했다. 각 역할의 평가 표본은 62개다.

- 목표값은 Role이다. 선수명, 챔피언, 팀명, 날짜, 세트 번호 및 행 순서는 모델에 입력하지 않는다.
- 경기 지표 33개에 분당 지표 6개, 정글 CS 비율, 팀 내 상대 순위 5개를 추가했다. 45개 특성을 쓰는 모델은 선수별 예측에도 팀원 기록이 필요하다. 입력 결측치는 0개다.
- 정규 시즌에서 같은 날짜의 경기를 묶어 5겹 교차검증을 했다. 표준화는 각 학습 폴드에서만 맞췄다. 평균 정확도 91.97%로 SVM을 선택했다.

## 플레이오프 평가

| 방법 | 정답 수 / 310 | 정확도 | Macro F1 |
|---|---:|---:|---:|
| 킬·데스·어시스트만 이용한 로지스틱 회귀 | 112 | 36.13% | 0.3256 |
| 로지스틱 회귀 | 268 | 86.45% | 0.8662 |
| 랜덤 포레스트 | 261 | 84.19% | 0.8392 |
| SVM 선수별 예측 | 260 | 83.87% | 0.8361 |
| SVM 팀 단위 배정 | 275 | 88.71% | 0.8871 |

팀별로 다섯 역할을 한 번씩만 배정하면서 SVM 점수의 합을 최대화하면 15건을 더 맞혔다. Faker의 미드 15세트 중 정답은 7건에서 9건으로 늘었다. 선수별 SVM에서 미드 재현율은 56.5%로 가장 낮았다. 정규 시즌과 플레이오프의 선수 구성이 겹치고 사전 탐색에서도 이 플레이오프를 사용했으므로 다른 시즌에서 재검증이 필요하다.
