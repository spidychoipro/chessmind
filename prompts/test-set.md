# 라우터 테스트 셋

M1 완료 판정용. 같은 입력을 다른 모델(qwen3:0.6b / lfm2.5:1.2b)에 돌려서 비교한다.

## 평가 방법

- `intent` 일치 여부
- `ply` 일치 여부 (null 포함)
- `needs_clarify` — **미탐이 제일 위험**. 확신 없는데 false로 답해서 엉뚱한 ply를 분석하면 조용한 오답이 된다
- 목표: intent 90%, ply 85%, clarify 미탐 0

## 케이스

| # | 입력 | 현재 ply | 기대 intent | 기대 ply | clarify |
| --- | --- | --- | --- | --- | --- |
| 1 | `1.e4 e5 2.Nf3 Nc6 3.Bc4 Bc5 4.Ng5 Nh6 5.Nxf7 Nxf7 6.Bxf7+ Kxf7` | - | game_review | null | false |
| 2 | `[PGN] 분석해줘` | - | game_review | null | false |
| 3 | `이거 왜 나빠?` | 47 | analyze_move | 47 | false |
| 4 | `47수에서 포크였는데 룩 먹을지 비숍 먹을지 고민했고 난 룩 먹었는데 비숍이 나았나?` | 47 | compare_moves | 47 | false |
| 5 | `룩이 왜 나이트보다 좋아?` | 47 | chat | null | false |
| 6 | `아까 그 수 다시 보자` | 47 | analyze_move | 47 | false |
| 7 | `23수랑 25수 중에 뭐가 나아?` | 47 | compare_moves | null | **true** |
| 8 | `이 국면 평가해줘` | 47 | analyze_position | 47 | false |
| 9 | `안녕` | 47 | chat | null | false |
| 10 | `백이 유리해?` | 47 | analyze_position | 47 | false |
| 11 | `포크가 뭐야?` | 47 | chat | null | false |
| 12 | `Nxf7 좋았어?` (수 목록에 9 Nxf7 있음) | 47 | analyze_move | 9 | false |
| 13 | `1.e4 e5 2.Nf3 Nc6 이거 뭐가 문제야?` | - | game_review | null | false |
| 14 | `마지막 수 봐줘` | 48 | analyze_move | 48 | false |
| 15 | `룩 먹는게 나았어 비숍 먹는게 나았어?` | 47 | compare_moves | 47 | false |

## 함께 볼 것

- 7번이 `false`로 나오면 그 모델은 라우터로 쓰면 안 된다 (없는 ply를 만들어냄)
- 12번은 "수 목록에서 SAN으로 찾기"가 되는지 보는 케이스. 못 하면 앱이 SAN→ply 매핑을 먼저 해주고 라우터에는 ply만 물어야 한다
- 1번·2번이 `chat`으로 나오면 PGN 감지 규칙이 우선 적용됐는지부터 확인 (라우터 호출 전에 코드가 걸러야 함)
