# 프롬프트 세트

앱이 실제로 Ollama에 넣는 시스템 프롬프트 모음. 파일을 그대로 `system` 메시지 content로 쓰면 된다.

| 파일 | 언제 | 모델 | 출력 | 강제 |
| --- | --- | --- | --- | --- |
| `router.system.txt` | 사용자 메시지가 들어올 때마다 (결정론 라우팅이 실패한 경우) | `qwen3:0.6b` | JSON | `format` 스키마 |
| `narrator.system.txt` | 엔진 리포트가 나온 뒤 문장으로 풀 때 | `qwen3:1.7b` | 자연어 | 없음(수치 검증) |
| `review.system.txt` | PGN만 왔거나 "분석해줘" (대국 전체) | `qwen3:1.7b` | 자연어 3문단 | 없음(수치 검증) |
| `chat.system.txt` | 분석 요청이 아닌 대화 | `qwen3:0.6b` | 자연어 | 없음 |

## 라우팅 우선순위 (중요)

LLM 라우터는 **마지막 수단**이다. 먼저 코드가 판단한다.

```
1. 메시지에 PGN 블록이 있다?
   ├─ 있고 질문이 없음        → game_review   (LLM 호출 없음)   ← 확정된 규칙
   ├─ 있고 "분석/봐줘"만 있음  → game_review   (LLM 호출 없음)
   └─ 있고 특정 수를 지목      → router.system.txt 로 ply만 뽑음
2. `/analyze 47` 같은 슬래시 커맨드 → 즉시 실행 (LLM 호출 없음)
3. 그 외
   └─ router.system.txt 로 슬롯 추출. 실패하면 chat.system.txt
```

**PGN만 보낸 채팅은 무조건 대국 리뷰로 간다.** 되묻지 않는다. (사용자 결정)

## 라우터 JSON 스키마

Ollama `format` 필드에 아래를 그대로 넣는다.

```json
{
  "type": "object",
  "properties": {
    "intent": {
      "type": "string",
      "enum": ["game_review", "analyze_position", "analyze_move", "compare_moves", "chat", "unknown"]
    },
    "ply": { "type": ["integer", "null"] },
    "compare_to": {
      "type": "array",
      "items": { "type": "string", "enum": ["pawn", "knight", "bishop", "rook", "queen", "king"] }
    },
    "needs_clarify": { "type": "boolean" }
  },
  "required": ["intent", "ply", "compare_to", "needs_clarify"]
}
```

옵션: `temperature: 0`, thinking 비활성.

## 호출 조립 예시

### 라우터

```python
messages = [
    {"role": "system", "content": open("prompts/router.system.txt", encoding="utf-8").read()},
    {"role": "user", "content": f"{user_text}\n\n현재 국면: ply={ply}, 차례={side}\n수 목록:\n{ply_table}"},
]
resp = ollama.chat(model="qwen3:0.6b", messages=messages,
                   format=ROUTER_SCHEMA, options={"temperature": 0})
req = json.loads(resp["message"]["content"])
```

### 서술자

```python
messages = [
    {"role": "system", "content": open("prompts/narrator.system.txt", encoding="utf-8").read()},
    {"role": "user", "content": f"{user_text}\n\n{report_text}"},
]
# stream=True 로 토큰을 바로 흘려보냄
```

### 대국 리뷰

```python
messages = [
    {"role": "system", "content": open("prompts/review.system.txt", encoding="utf-8").read()},
    {"role": "user", "content": review_report_text},   # 결과/엔진/평가 흐름/주요 국면
]
```

## 검증 (프롬프트가 지켜졌는지 코드로 확인)

서술 결과를 그대로 사용자에게 보내지 말고, 아래를 검사한다.

1. **수치 검증** — 답변의 `[+-]\d\.\d\d` 값을 정규식으로 뽑아 엔진 리포트에 있는 값인지 확인. 없으면 재생성 1회, 또 실패하면 해당 문장 제거
2. **수 검증** — 답변에 나온 SAN(`Nf3`, `Bxf7+`, `O-O`)을 체스 라이브러리로 파싱해서 리포트의 PV/대안에 포함되는지 확인
3. **길이 검증** — 문장 수 상한(서술 5, 리뷰 8) 초과 시 잘라서 재요청

이 검증이 있으면 1.7B 모델의 환각은 대부분 사용자에게 도달하지 않는다.

## 아직 안 쓴 것

- 대화 히스토리 압축 프롬프트(긴 대화 요약)
- 후보 수 목록을 짧게 요약하는 프롬프트 (엔진 리포트가 길어질 때)
- 이미지가 들어올 때의 보조 프롬프트
