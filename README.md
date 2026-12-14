# chessmind

로컬 LLM과 체스 엔진(Stockfish / Maia)을 붙여서 만드는 **체스 전문 채팅 어시스턴트**.

ChatGPT처럼 대화하는데, 체스는 진짜로 아는 녀석. "이 국면 어떤데?" 물으면 그럴듯한 소리 대신 엔진 계산 결과를 근거로 답한다.

## 왜 만드나

일반 LLM은 체스판을 눈으로 못 본다. FEN을 넣어줘도 평가값을 지어내고, 최선수를 헛짚는다. 반대로 엔진은 정확한데 말을 못 한다. 그래서 역할을 나눈다.

- **엔진**: 평가값, 최선수, 변화수(PV), 메이트/전술 같은 계산
- **LLM**: 대화, 설명, 계획 세우기, 사용자 의도 파악
- **연결**: LLM이 엔진을 툴(tool call)로 호출하게 해서 사실 확인된 답만 하게 만드는 게 핵심

즉 "체스 잘 아는 척하는 챗봇"이 아니라, 뒤에서 진짜로 계산하고 말하는 구조.

## 대화 예시 (목표)

```
사용자: (FEN 또는 보드 붙여넣기) 백이 Bxf7+ 하면 어때?
assistant: → analyze_position(fen, depth=22) 호출
           → eval +1.8, best line Bxf7+ Kxf7 Ng5+ ...
           → "Bxf7+는 킹을 끌어내는 희생인데, 엔진 기준 +1.8로 백이 확실히 좋음.
              22수까지 보면 Ng5+ 이후 볼 수 있는 수가 없어서... "
```

## 설계 초안

### 엔진 어댑터

Stockfish와 Maia를 **설치할 때 사용자가 고르는** 구조. 둘 다 UCI로 말하니까 어댑터 하나로 붙이고, 엔진별 차이는 설정으로 흡수한다.

- **Stockfish**: 정확한 최선수, 객관적 평가 중심
- **Maia**: 인간 플레이어 수준 모델. "이 레벨 사람은 이렇게 둔다" 쪽에 강함
- 나중에 둘 다 동시에 띄워서 "Stockfish는 이렇게 두라 하고, Maia 1500은 이렇게 둔다" 비교도 가능

### LLM

- Ollama 로컬 서버 사용, OpenAI 호환 API
- 툴 콜링으로 엔진 함수 노출
- 툴 후보: `analyze_position(fen, depth|movetime)`, `best_move`, `principal_variation`, `evaluate_move(fen, move)`, `game_status`
- 대화 상태에 현재 FEN/PGN을 들고 다니면서 "그거", "이 수" 같은 지시를 해석

### 원칙

- 로컬에서만 동작 (프라이버시, 오프라인)
- 앱 형태(웹/데스크톱)는 조사 끝나고 결정. 지금은 붙일 수 있는지부터 확인
- 엔진이 계산한 숫자와 LLM이 쓴 문장을 섞지 않는다. 숫자는 엔진 것만 인용

## 지금 단계: 조사

앱은 아직 안 만든다. 아래가 실제로 되는지부터 확인한다.

1. **Ollama 모델의 툴 콜링 안정성** — 모델별 편차가 큼. 체스 봇에 쓸 만한 로컬 모델이 뭔지, 툴 호출을 얼마나 잘 지키는지
2. **Stockfish UCI 연동** — 프로세스 띄우고 depth 지정 분석, PV 파싱
3. **Maia 연동** — lc0 엔진 + 가중치로 UCI 붙이는 방식, 노드/시간 설정
4. **엔진 결과를 LLM에 어떤 포맷으로 줄지** — raw UCI info를 그대로 주면 토큰 낭비 + 해석 실패. 요약 포맷 설계
5. **응답 지연** — depth 20+ 분석이 몇 초 걸리는지, 스트리밍과 어떻게 섞을지

## 로드맵 (잠정)

- [ ] 1. PoC: Ollama 툴 콜링 + Stockfish/Maia UCI 연동 스크립트
- [ ] 2. 채팅만 되는 최소 버전 (CLI 또는 로컬 웹)
- [ ] 3. 체스보드 UI + FEN/PGN 입력/붙여넣기
- [ ] 4. 설치 플로우에서 엔진 선택 (Stockfish / Maia)
- [ ] 5. 대국 리뷰 모드, 수별 코멘트

## 문서

- [**앱 개요**](docs/architecture/overview.md) — 구조, 기술 선택, 성능 목표, 마일스톤
- [로컬 모델 실행 가능성 조사](docs/research/local-model-feasibility.md) — 이 하드웨어에서 어디까지 되는지, 툴콜링 없는 모델 우회법
- [이미지 입력 검토](docs/research/vision-input.md) — 체스판 인식에 VLM을 안 쓰는 이유
- [분석 파이프라인](docs/design/analysis-pipeline.md) — 자연어 + PGN → 엔진 분석까지의 4단계 설계
- [PGN → 엔진 → LLM 데이터 흐름](docs/design/engine-io.md) — UCI 프로토콜 전문, 파싱, 결과를 모델에 넣는 방법
- [프롬프트 세트](prompts/README.md) — 시스템 프롬프트 4종, 라우터 스키마, 수치 검증 규칙

## 스택 (잠정)

- 로컬 LLM: Ollama
- 엔진: Stockfish, Maia (UCI)
- 백엔드/툴 레이어: 미정 (Python 또는 Node — UCI 프로세스 다루기 편한 쪽)
- UI: 미정 (보드 라이브러리 chessground / chess.js 계열 후보)

## 라이선스

이 프로젝트는 MIT. 단 엔진과 모델은 각자 라이선스를 따르므로 배포할 때 별도로 확인해야 한다 (Stockfish는 GPLv3).
