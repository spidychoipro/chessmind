# chessmind

Ollama로 돌리는 로컬 LLM과 체스 엔진(Stockfish / Maia)을 연결한 **체스 전용 채팅 어시스턴트**입니다. 대화는 LLM이, 계산은 엔진이 맡고, 답변은 엔진 결과를 근거로 합니다.

> 문서: [앱 개요](docs/architecture/overview.md) · [로컬 모델 실행 가능성](docs/research/local-model-feasibility.md) · [엔진 I/O](docs/design/engine-io.md) · [분석 파이프라인](docs/design/analysis-pipeline.md) · [프롬프트](prompts/README.md)  
> 언어: [English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

## 왜 만들었나

일반 LLM은 체스판을 정확히 “보지” 못해서, FEN만으로 평가값이나 최선수를 지어내기 쉽습니다. 반대로 엔진은 정확하지만 말이 없습니다. chessmind는 역할을 나눕니다.

- **엔진(Stockfish / Maia)**: 평가값, 최선수, 주요 수순(PV), 전술 계산
- **LLM**: 의도 파악, 설명, 후속 질문
- **이 앱**: 엔진 결과를 구조화해 LLM에 넘기고, 숫자가 날조되지 않았는지 검증

## 동작 방식(요약)

1. 사용자가 메시지(선택적으로 PGN/FEN 또는 “NxF7이 실수였나?” 같은 질문)를 보냅니다.
2. 명확하면 코드가 먼저 라우팅합니다(PGN만 온 경우 → 대국 전체 리뷰). 애매하면 작은 **라우터** 모델이 어느 수/비교를 볼지 JSON으로 고릅니다.
3. 백엔드가 해당 국면에 대해 엔진을 돌리고 **정규화된 리포트**를 만듭니다.
4. **내레이터** 모델이 리포트를 문장으로 풀고, 숫자·SAN은 리포트 기준으로 검증합니다.

## 현재 상태

**조사·설계 단계**입니다. 완전한 앱은 아직 없고, 로컬 모델의 JSON 라우팅 검증, UCI 프로토타입, 리포트 스키마·검증 규칙을 다듬는 중입니다.

## 추천 모델

공개된 CPU 중심 벤치마크(도구/JSON 라우팅)와 RAM·지연 시간 트레이드오프를 기준으로 정리했습니다. 실제 속도는 CPU, 양자화, thinking 옵션에 크게 좌우됩니다.

### A) 이 컴퓨터(테스트 프로필: Ryzen 3 7320U, 15 GB RAM, Radeon 610M, CPU 추론)

| 앱에서 쓰는 용도 | 모델(Ollama 태그) | 대략 다운로드(Q4) | 메모 |
| --- | --- | --- | --- |
| **라우터(슬롯 추출)** | `qwen3:0.6b` | ~0.4 GB | 이 클래스에서 균형이 괜찮음. thinking은 **끄기**. |
| **내레이터/대국 리뷰** | `qwen3:1.7b` | ~1.1 GB | 소형 모델 중 라우팅/JSON 품질이 좋은 편이지만, 이 CPU에서는 긴 답 하나에 **약 20–30초** 걸릴 수 있음. thinking **끄기**. |
| **빠른 대안(내레이터)** | `lfm2.5:1.2b` | ~0.7 GB | 훨씬 빠름. 프롬프트를 엄격히 하고 숫자 검증을 하면 충분한 경우가 있음. |
| **폴백** | — | — | LLM 없이 슬래시 명령/템플릿으로 엔진 결과만 출력. 앱은 동작 가능. |

이 머신에서는 대화용으로 `qwen3:4b` 이상은 보통 너무 느립니다. Qwen3 계열은 공격적인 양자화가 JSON/도구 신뢰도를 떨어뜨릴 수 있어, 표준 Ollama Q4를 쓰고 `prompts/test-set.md`로 검증하는 것을 권장합니다.

```bash
ollama pull qwen3:0.6b
ollama pull qwen3:1.7b
# 선택
ollama pull lfm2.5:1.2b
```

### B) 더 좋은 PC일 때(일반 가이드)

대략 현대 6–8코어 이상, 싱글 스레드가 좋은 CPU와 **16–32 GB RAM**, 또는 NVIDIA GPU(CUDA)가 있으면 더 큰 instruct 모델이 편해집니다.

| 구간 | 예시(Ollama) | 메모 |
| --- | --- | --- |
| 가벼움(8–16 GB RAM) | `qwen2.5:3b-instruct`, `phi4-mini`, `gemma3:4b` | 지연 감수 시 1.7B보다 나은 설명 가능 |
| 중간(16–32 GB RAM 또는 VRAM 6–8 GB) | `qwen2.5:7b-instruct`, `qwen3:8b`(환경에 따라) | 설명 품질 향상, JSON 라우팅은 반드시 검증 |
| 더 높은 품질(GPU 권장) | JSON 규율이 좋은 큰 instruct 모델 | 체스 사실은 여전히 엔진이 기준 |

**원칙:** 라우팅은 가능하면 API에서 JSON 스키마를 강제하고, 내레이션은 점수보다 “숫자 검증이 되는가”가 중요하며, 평가값은 절대 LLM을 믿지 않습니다.

## 이미지(보드 사진)

작은 VLM으로 사진에서 정확한 FEN을 뽑는 것은 권장하지 않습니다. 기물 하나만 틀려도 분석이 엉키고, 잘못된 FEN을 자동으로 잡기 어렵습니다. 우선 **FEN/PGN 붙여넣기**를 사용하세요. 자세한 내용은 [vision-input](docs/research/vision-input.md)을 참고하세요.

## 문서

- [앱 개요](docs/architecture/overview.md)
- [로컬 모델 실행 가능성](docs/research/local-model-feasibility.md)
- [이미지 입력 검토](docs/research/vision-input.md)
- [분석 파이프라인](docs/design/analysis-pipeline.md)
- [엔진 I/O(UCI)](docs/design/engine-io.md)
- [프롬프트](prompts/README.md)

## 엔진

Stockfish(및 Maia를 쓴다면 lc0·가중치)는 설치 시 공식 소스에서 **항상 최신 안정(stable) 릴리스**를 받는 것을 권장합니다. 특별한 이유가 없다면 오래된 바이너리에 고정하지 마세요. 최신 안정 버전에는 보통 버그 수정과 성능 개선이 포함됩니다.

## 라이선스

MIT. 엔진·모델 가중치는 각자 라이선스(예: Stockfish GPLv3)가 있으니 배포 전에 확인하세요.