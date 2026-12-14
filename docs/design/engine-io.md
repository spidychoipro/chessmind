# PGN → 엔진 → LLM 실제 데이터 흐름

날짜: 2026-12-14
질문: "PGN 넣고 분석해달라고 하면 (툴콜링 없는 모델 기준) 그 PGN이 어떻게 Stockfish/Maia로 가고, 결과는 어떻게 AI에게 돌아오나"

## 0. 전제: 엔진은 PGN을 이해하지 못한다

Stockfish도 Maia(lc0)도 **PGN을 읽을 줄 안다?** 아니다. 둘 다 UCI 프로토콜만 안다. 그래서 앱이 PGN을 풀어서 **FEN 또는 시작국면+UCI 수 목록**으로 바꿔서 넣어줘야 한다. "PGN을 엔진에 보낸다"는 표현은 사실 "PGN을 파싱해서 UCI 명령으로 바꿔 보낸다"는 뜻이다.

```
PGN 텍스트
  │  chess.pgn.read_game()          ← 앱 코드
  ├─ ply 목록 (SAN, UCI, FEN, 잡은 기물)
  │  체스 규칙으로 변환
  ├─ "position fen <FEN>" / "position startpos moves e2e4 e7e5 ..."
  │  stdin 파이프
  ├─ 엔진
  │  stdout
  ├─ "info ... score cp 120 ... pv ..." / "bestmove ..."
  │  파싱 + 정규화 (UCI 수 → SAN, cp → 폰 단위)
  ├─ 엔진 리포트 JSON
  │  LLM user 메시지로 삽입 (2차 추론 호출)
  └─ 문장
```

## 1. PGN을 실제로 변환한 결과 (python-chess 2.0.0 실행)

입력 PGN:

```
1. e4 e5 2. Nf3 Nc6 3. Bc4 Bc5 4. Ng5 Nh6 5. Nxf7 Nxf7 6. Bxf7+ Kxf7
```

변환 결과(뒤쪽만):

| ply | SAN | UCI | 잡은 기물 | 직전 FEN |
| --- | --- | --- | --- | --- |
| 9 | Nxf7 | g5f7 | pawn | `r1bqk2r/pppp1ppp/2n4n/2b1p1N1/2B1P3/8/PPPP1PPP/RNBQK2R w KQkq - 6 5` |
| 10 | Nxf7 | h6f7 | knight | `r1bqk2r/pppp1Npp/2n4n/2b1p3/2B1P3/8/PPPP1PPP/RNBQK2R b KQkq - 0 5` |
| 11 | Bxf7+ | c4f7 | knight | `r1bqk2r/pppp1npp/2n5/2b1p3/2B1P3/8/PPPP1PPP/RNBQK2R w KQkq - 0 6` |
| 12 | Kxf7 | e8f7 | bishop | `r1bqk2r/pppp1Bpp/2n5/2b1p3/4P3/8/PPPP1PPP/RNBQK2R b KQkq - 0 6` |

ply 9를 분석하려면 엔진에 이 두 줄이 들어간다:

```
position fen r1bqk2r/pppp1ppp/2n4n/2b1p1N1/2B1P3/8/PPPP1PPP/RNBQK2R w KQkq - 6 5
go depth 22
```

처음부터 재생하는 방식도 있다(수 목록이 길면 이쪽이 짧음):

```
position startpos moves e2e4 e7e5 g1f3 b8c6 f1c4 f8c5 f3g5 g8h6
go depth 22
```

**중요**: `position ... moves`의 수는 반드시 UCI 표기(e2e4)다. SAN(Nf3)을 넣으면 엔진이 못 알아먹는다.

## 2. 엔진 프로세스와의 대화 (stdin/stdout 전문)

앱이 하는 일은 `stockfish.exe`를 자식 프로세스로 띄우고 stdin에 줄 단위 텍스트를 쓰고 stdout을 읽는 것. 프로토콜은 그냥 텍스트다.

**앱 → 엔진 (stdin)**

```
uci
setoption name MultiPV value 3
setoption name Threads value 2
isready
position fen r1bqk2r/pppp1ppp/2n4n/2b1p1N1/2B1P3/8/PPPP1PPP/RNBQK2R w KQkq - 6 5
go depth 22
```

**엔진 → 앱 (stdout)** — 22수까지 가는 동안 `info` 줄이 계속 올라오고, 끝나면 `bestmove`가 온다.

```
id name Stockfish 17
option name Threads type spin default 1 min 1 max 1024
uciok
readyok
info depth 11 seldepth 14 multipv 1 score cp 45 nodes 12034 nps 900000 time 13 pv g5f7 e8f7 c4f7
info depth 11 seldepth 14 multipv 2 score cp 12 nodes 12034 nps 900000 time 13 pv d2d4 e5d4
...
info depth 22 seldepth 31 multipv 1 score cp 38 nodes 4812033 nps 810000 time 5940 pv g5f7 e8f7 c4f7 b8d7
info depth 22 seldepth 31 multipv 2 score cp -20 nodes 4812033 nps 810000 time 5940 pv d2d4 e5d4
bestmove g5f7
```

파싱해야 할 필드:

| 필드 | 의미 | 처리 |
| --- | --- | --- |
| `depth`, `seldepth` | 탐색 깊이 | 최종 depth 보고용 |
| `multipv N` | 후보 순위 | 후보별로 분리 |
| `score cp 38` | **side to move 관점** 평가(센티폰) | ÷100 해서 +0.38 |
| `score mate 3` | N수 메이트 | `M3`으로 표기 |
| `pv ...` | 이후 수순 (UCI) | SAN으로 변환, 앞 6~8수만 |
| `nodes`, `time`, `nps` | 탐색량 | 로그/진행바 |
| `bestmove g5f7` | 최종 최선수 | 후보 목록의 1순위와 대조 |

`temperature` 같은 건 없다. 엔진은 결정론적이고, 같은 depth/노드에서 항상 같은 답을 준다(Threads나 MultiPV를 바꾸면 달라질 수 있음).

### 함정: 부호 방향

`score cp`는 **둔 쪽(현재 차례) 관점**이다. 백 관점으로 통일해서 보여주려면 흑 차례일 때 부호를 뒤집어야 한다. 대국 리뷰에서 이거 놓치면 그래프가 위아래로 뒤집힌다.

## 3. Stockfish vs Maia — 같은 UCI, 다른 의미

| | Stockfish | Maia (lc0 + 가중치) |
| --- | --- | --- |
| 실행 | `stockfish.exe` | `lc0 --weights=maia-1500.pb.gz` |
| 평가값 | 객관적 최선 기준 | 그 레이팅 인간이 두는 경향 |
| `bestmove` | 최선수 | "그 레벨에서 가장 그럴듯한 수" — 최선이 아닐 수 있음 |
| 후보 뽑기 | `MultiPV` | 버전별 옵션이 다름 → 후보별 개별 `position`+`go nodes`가 안전 |
| 노드 지정 | `go depth N` | `go nodes N` (고정 노드가 재현성에 유리) |
| 부가 정보 | `info ... pv` | `info ... wdl 0.5 0.42 0.08`, 방문 수(visits) |

앱 입장에서는 **"분석 결과 스키마는 같게, 해석만 다르게"** 가 정답. `bestmove`를 "최선"으로 단정하지 말고 `engine: "maia-1500"`이면 "이 레벨에서 많이 두는 수"로 서술.

## 4. 결과를 AI에게 넘기는 방법

AI가 결과를 "받아오는" 게 아니라, **앱이 결과를 정리해서 새 추론 호출에 넣어준다.** 이게 핵심.

```jsonc
// 앱이 파싱해서 만든 엔진 리포트
{
  "engine": "stockfish 17",
  "position": { "ply": 9, "san": "Nxf7", "fen": "r1bqk2r/pppp1ppp/2n4n/2b1p1N1/2B1P3/8/PPPP1PPP/RNBQK2R w KQkq - 6 5" },
  "played":      { "san": "Nxf7", "eval_pawns": 0.38 },
  "best":        { "san": "d4",   "eval_pawns": 0.52 },
  "alternatives": [
    { "san": "Bxf7+", "eval_pawns": 0.40 },
    { "san": "Qf3",   "eval_pawns": 0.35 }
  ],
  "pv_san": ["d4", "exd4", "O-O", "Nxd4", "Nxd4", "Qxd4"],
  "verdict": "inaccuracy",
  "loss_cp": 14
}
```

그리고 이걸 LLM에 넣는 메시지:

```
[system]
너는 체스 해설자다. 아래 엔진 리포트의 수치만 근거로 답한다.
리포트에 없는 평가값, 최선수, 수순을 절대 만들지 않는다.

[user]
(사용자 원문) 이거 왜 나쁜 수야?
(엔진 리포트) { ...위 JSON... }
```

툴콜링 모델이면 이 JSON이 `role: "tool"` 메시지로 들어가고, 없는 모델이면 그냥 `role: "user"` 텍스트로 들어간다. **모델 입장에서는 그냥 컨텍스트 텍스트일 뿐이라 차이가 없다.**

### 작은 모델용 포맷 규칙

3B 이하에서는 JSON을 그대로 주면 토큰만 쓰고 해석을 놓친다. 그래서 앱이 **미리 사람 말로 요약**해서 넣는다.

```
국면: ply 9, 백 차례, 백이 Nxf7을 둠
평가: Nxf7 +0.38, 최선은 d4 +0.52 (0.14 손해 = inaccuracy)
대안: Bxf7+ +0.40, Qf3 +0.35
엔진 주요 수순: d4 exd4 O-O Nxd4 Nxd4 Qxd4
```

이러면 모델이 할 일은 "이 숫자들을 문장으로 엮는 것"뿐이라 0.6B에서도 된다.

## 5. 대국 전체 리뷰는?

"이 PGN 분석해줘"는 ply 수만큼 엔진 호출이 필요하다.

- 국면 수: 40수 대국 = 약 80 ply
- depth 16~18, 0.5~1초/국면(이 CPU) → 40~80초
- 그래서 **비동기 + 진행률 표시**가 필수. 끝난 ply부터 순차적으로 결과를 채워 넣고, LLM 해설은 마지막에 배치로
- 또는 "블런더만" 모드: 먼저 얕게(depth 12) 전부 훑고, eval 손실이 큰 ply만 깊게 재분석 → 체감 시간 대폭 감소

## 6. 실패 처리

| 상황 | 처리 |
| --- | --- |
| PGN에 불법수/깨진 표기 | 파싱 지점에서 정확히 알려줌. 엔진에 넣기 전에 차단 |
| 엔진 프로세스 죽음 | 재시작 + 해당 ply만 재시도. `isready`로 살아있는지 확인 |
| 분석이 너무 오래 걸림 | `go movetime 3000`처럼 시간 상한을 걸어둠 (depth 대신) |
| PV의 수가 불법 | 파싱 버그. 버전 조합(chess lib ↔ 엔진) 고정 |
| 엔진이 아예 없음 | 슬래시 커맨드/수동 입력만 되는 모드로 동작. 앱이 멈추지 않게 |
