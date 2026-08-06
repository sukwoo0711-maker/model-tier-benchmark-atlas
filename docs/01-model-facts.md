# 모델 사실관계 — 10개 모델 전체

확인 일자: 2026-08-06. 각 수치에 검증 등급을 붙였다.

검증 등급:
- **A** — 벤더 1차 문서(openai.com, anthropic.com 공식 발표) 또는 그것을 그대로
  인용한 2차 매체(HN/Techmeme에 걸린 원문 인용문)
- **B** — 집계 벤치마크 사이트([Artificial Analysis](https://artificialanalysis.ai))
  단독 수치. 이 저장소 수치의 대다수가 이 등급이다.
- **C** — SEO형 비교 블로그·2차 보도 단독. 표에는 쓰지 않고 교차검증용으로만 인용.

> **수치 등급 경고.** AA Intelligence Index는 **하나의 제3자 집계 방법론**이다.
> 다른 집계(LMArena, SWE-bench 리더보드, Vals AI)는 가중치가 달라 순위가 달라질 수
> 있다. 방향 참고용으로 쓰고, 구매·라우팅 판단은 `model-downgrade-eval` 절차로
> 자기 과제에 재서 확정한다.

---

## F0. Sol · Terra · Luna는 무엇인가

OpenAI가 2026-07-09에 GPT-5.6을 세 개 능력 티어로 나눠 출시했다. 하나의 모델이
아니라 같은 세대 안에서 추론 깊이·비용·속도가 다른 세 개 별도 슬러그다
(`gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna` — 슬러그는
[[codex-subagent-routing]] EVIDENCE.md에서 로컬 카탈로그로 실측 확인됨).

OpenAI 자신의 티어 설명(YouTube 트랜스크립트로 확인된 공식 포지셔닝 문구, 등급 A급
2차 인용):

| 티어 | 공식 포지셔닝 |
|---|---|
| Sol | "장기 실행 코딩 레인 — 파일·테스트·후속 수정에 걸친 지속성이 필요한 작업" |
| Terra | "스코프가 정해진 구현과 1차 리뷰를 위한 저비용 경로" |
| Luna | "속도와 비용이 핵심 제약인 고volume 작업을 위한 저추론 레인" |

등급: **A** (WorldofAI 채널 트랜스크립트가 OpenAI 발표문을 그대로 인용,
2026-07-10). 출처: [YouTube](https://www.youtube.com/watch?v=FU0cl9_3DUQ)

---

## F1. 출시 시점 및 세대 계보

| 모델 | 출시일 | 비고 | 등급 |
|---|---|---|---|
| Claude Haiku 4.5 | 2025-10-15 | Claude 5 리프레시 이전 세대. "Claude 4.5 Haiku"로도 표기됨 | B |
| GPT-5.4 | 2026-03-05 | 현재 단종(OpenAI가 GPT-5.5로 대체) | B |
| Gemini 3.1 Pro (Preview) | 2026-02 | 현 프론티어 Pro. [[gemini-model-tier-routing]]에서도 같은 결론 | A/B |
| GPT-5.5 | 2026-04-23 | GPT-5.6 Sol의 직전 세대 | B |
| Claude Fable 5 | 2026-06-09 | Claude 5 계열 프리미엄/창작 특화 모델 | B |
| Claude Sonnet 5 | 2026-06-30 | Claude 5 계열 균형형 중간 티어 | B |
| GPT-5.6 (Sol/Terra/Luna) | 2026-07-09 | GA. ChatGPT·Codex·API 동시 출시 | A(가격, HN 경유 openai.com 인용) / B(벤치마크) |
| Claude Opus 5 | 2026-07-24 | Claude 5 계열 최상위 플래그십 | A (anthropic.com 공식 발표) |

참고(비교표에는 미포함): **Claude Mythos** — 2026-04-07 발표된 Anthropic의
비공개·미출시 최상위 모델. [docs/03-open-questions.md](03-open-questions.md) OQ4 참고.

---

## F2. Artificial Analysis Intelligence Index v4.1 — 동일 하네스 비교축

9개 평가(GDPval-AA v2, τ³-Banking, Terminal-Bench v2.1, SciCode, Humanity's Last
Exam, GPQA Diamond, CritPt, AA-Omniscience, AA-LCR)의 가중 합성 지표. 이 저장소가
쓰는 **유일한 벤더 간 절대 비교축**이다. 등급 **B**.

| 모델 | 추론강도 | AA Index v4.1 | 출처 |
|---|---|---|---|
| Claude Opus 5 | max | **61** | [artificialanalysis.ai/models/claude-opus-5](https://artificialanalysis.ai/models/claude-opus-5) |
| Claude Opus 5 | xhigh | 60 | 상동 |
| Claude Fable 5 | max (Opus 4.8 폴백) | **60** | [artificialanalysis.ai/models/claude-fable-5](https://artificialanalysis.ai/models/claude-fable-5) |
| Claude Opus 5 | high | 59 | [artificialanalysis.ai/models](https://artificialanalysis.ai/models) |
| GPT-5.6 Sol | max | **59** | [artificialanalysis.ai/models/gpt-5-6-sol](https://artificialanalysis.ai/models/gpt-5-6-sol) |
| GPT-5.5 | xhigh | **55** | [artificialanalysis.ai/models/gpt-5-5](https://artificialanalysis.ai/models/gpt-5-5) |
| GPT-5.6 Terra | max | **55** | [artificialanalysis.ai/models/gpt-5-6-terra](https://artificialanalysis.ai/models/gpt-5-6-terra) |
| GPT-5.6 Terra | xhigh | 52 | [검색 스냅샷](https://artificialanalysis.ai/models/gpt-5-6-terra-xhigh) |
| GPT-5.5 | high | 53 | [검색 스냅샷](https://artificialanalysis.ai/models/comparisons/gpt-5-5-high-vs-gpt-5-4) |
| Claude Sonnet 5 | max (Adaptive) | **53** | [artificialanalysis.ai/models/claude-sonnet-5](https://artificialanalysis.ai/models/claude-sonnet-5) |
| GPT-5.6 Terra | high | 49 | 검색 스냅샷 |
| GPT-5.5 | medium | 50 | 검색 스냅샷 |
| GPT-5.4 | xhigh | **51** | [artificialanalysis.ai/models/gpt-5-4](https://artificialanalysis.ai/models/gpt-5-4) |
| GPT-5.6 Luna | max | **51** | [artificialanalysis.ai/models/gpt-5-6-luna](https://artificialanalysis.ai/models/gpt-5-6-luna) |
| GPT-5.6 Terra | medium | 46 | 검색 스냅샷 |
| GPT-5.6 Luna | high | 46 | [비교 페이지](https://artificialanalysis.ai/models/comparisons/gpt-5-6-luna-high-vs-claude-sonnet-5) |
| Gemini 3.1 Pro (Preview) | — | **46** | [artificialanalysis.ai/models/gemini-3-1-pro-preview](https://artificialanalysis.ai/models/gemini-3-1-pro-preview) (v4.1 페이지 명시값) |
| GPT-5.6 Terra | low | 40 | 검색 스냅샷 |
| GPT-5.6 Terra | non-reasoning | 34 | 검색 스냅샷 |
| Claude Haiku 4.5 | reasoning | **30** | [artificialanalysis.ai/models/claude-4-5-haiku](https://artificialanalysis.ai/models/claude-4-5-haiku) |
| Claude Haiku 4.5 | non-reasoning | 24 | 상동 |

**읽는 법**: 볼드 처리한 행이 README 비교표에 쓴 "각 모델의 최고 공개 추론강도"
값이다. 같은 모델이라도 추론강도를 낮추면 점수가 큰 폭으로 떨어진다(예: Terra는
max 55 → non-reasoning 34, 21점 차). 추론강도를 명시하지 않은 "이 모델이 X점"이라는
주장은 어느 강도인지부터 확인해야 한다 — [docs/03-open-questions.md](03-open-questions.md) OQ1.

### 보조 지표 — AA Coding Agent Index

AA가 별도로 발표하는 코딩 에이전트 전용 합성 지표(Codex 하네스 기준, 세 개
평가의 조합). GPT-5.6 계열만 직접 확인됨(등급 B) — Claude/Gemini 동일 지표 값은
미확인.

| 모델 | Coding Agent Index (max) |
|---|---|
| GPT-5.6 Sol | 80 (전 3개 평가에서 1위) |
| GPT-5.6 Terra | 77 |
| GPT-5.6 Luna | 75 |

출처: [Artificial Analysis — GPT-5.6 has landed](https://artificialanalysis.ai/articles/gpt-5-6-has-landed). 등급 **B**.

### 보조 지표 — Terminal-Bench 2.1 (2차 출처, 등급 C — 표에 미채택)

여러 SEO형 비교 블로그가 "Sol Ultra 91.9%, base Sol 88.8%, Claude Mythos 5
88.0%, GPT-5.5 88.0%"를 인용했다. Mythos는 비공개 모델이라 이 비교 자체가
이상하고(OQ4), 원출처가 벤더 공식 문서가 아니라 집계 블로그 재인용이라 이 저장소
비교표에는 반영하지 않았다. 방향성 참고로만 남긴다.

---

## F3. 가격 (1M 토큰 기준, 2026-08-06 기준 현재가)

| 모델 | 입력 | 출력 | 등급 |
|---|---|---|---|
| Claude Fable 5 | $10.00 | $50.00 | B |
| Claude Opus 5 | $5.00 | $25.00 | A (anthropic.com) |
| GPT-5.6 Sol | $5.00 | $30.00 | A (openai.com, HN 경유 인용) |
| GPT-5.5 | $5.00 | $30.00 | B |
| GPT-5.4 | $2.50 | $15.00 | B |
| GPT-5.6 Terra | $2.00 | $12.00 | A (가격 인하 공지, 아래 표) |
| Gemini 3.1 Pro (Preview) | $2.00 | $12.00 | B |
| Claude Sonnet 5 | $2.00 | $10.00 | B |
| Claude Haiku 4.5 | $1.00 | $5.00 | B |
| GPT-5.6 Luna | $0.20 | $1.20 | A (가격 인하 공지, 아래 표) |

### GPT-5.6 가격 인하 이력 (2026-07-30) — 교차검증됨

[[codex-subagent-routing]]에서 CNBC·VentureBeat·Axios 3개 매체로 확인한 인하폭을
Artificial Analysis의 **현재가**와 대조하면 정확히 일치한다:

| 모델 | 출시가(07-09) | 현재가(07-30~) | 인하율 | 정합성 |
|---|---|---|---|---|
| Sol | $5.00 / $30.00 | $5.00 / $30.00 | 0% | ✅ AA 현재가와 일치 |
| Terra | $2.50 / $15.00 | $2.00 / $12.00 | −20% | ✅ 2.50×0.8=2.00, 15×0.8=12.00 정확히 일치 |
| Luna | $1.00 / $6.00 | $0.20 / $1.20 | −80% | ✅ 1.00×0.2=0.20, 6.00×0.2=1.20 정확히 일치 |

출시가 출처: Hacker News에 걸린 openai.com 원문 인용 —
"GPT-5.6 Sol costs $5 per 1M input tokens and $30 per 1M output tokens, GPT-5.6
Terra costs $2.50 and $15, and GPT-5.6 Luna costs $1 and $6"
([openai.com/index/gpt-5-6/](https://openai.com/index/gpt-5-6/), 2026-07-09,
Hacker News 경유). 등급 **A**.

이 정합성 자체가 이 저장소가 쓰는 AA 수치들의 신뢰도를 뒷받침하는 근거다 — 서로
무관한 두 출처(뉴스 3사의 인하율, AA의 현재가)가 소수점까지 일치한다.

---

## F4. 속도·컨텍스트

| 모델 | 출력 속도(tok/s) | 컨텍스트 | 등급 |
|---|---|---|---|
| GPT-5.6 Luna | 177.9 | 1M | B |
| Gemini 3.1 Pro (Preview) | 126.3 | 1M | B |
| GPT-5.4 | 124.3 | 1M | B |
| GPT-5.6 Terra | 123.2 | 1M | B |
| Claude Haiku 4.5 | 89.9 | 200k | B |
| GPT-5.5 | 73.8 | 922k | B |
| Claude Fable 5 | 71.7 | 1M | B |
| Claude Sonnet 5 | 68.9 | 1M | B |
| GPT-5.6 Sol | 63.7 | 1M | B |
| Claude Opus 5 | 53.3 | 1M | B |

**관측**: Luna는 표 안에서 속도가 가장 빠르면서(177.9 tok/s) 가장 저렴하다. 코딩
지능(AA Index 51)은 최하위권이 아니라 중위권(10개 중 8위, Gemini 3.1 Pro·Haiku
4.5만 하회)이다 — "느리고 비싸야 똑똑하다"는 통념이 이 10개 모델 사이에서는
깨진다. [[gemini-model-tier-routing]]에서 확인한 "세대차가 티어이름을 이긴다"는
발견과 같은 계열의 패턴.

---

## F5. Claude Opus 5 공식 발표 수치 (anthropic.com, 등급 A)

- 출시일: 2026-07-24
- 가격: Opus 4.8과 동일 유지 ($5/$25)
- Frontier-Bench v0.1: "다른 모든 모델을 능가하며, Opus 4.8 대비 2배 이상 성능,
  과제당 비용은 더 낮음"
- CursorBench 3.2: 최대 추론강도에서 "Fable 5 최고점의 0.5% 이내, 비용은 절반"
- ARC-AGI 3: "차순위 모델의 3배" 점수
- Zapier AutomationBench: "동일 비용당 통과율이 차순위 모델의 약 1.5배"
- OSWorld 2.0: "Fable 5 최고 결과를 능가, 비용은 1/3 조금 넘는 수준"
- 생명과학: 유기화학 +10.2%p, 단백질 예측 +7.7%p (Opus 4.8 대비)
- 안전성 노트: "사이버보안 과제와 생물학 연구 능력에서는 여전히 Mythos 5에 뒤진다"
  → Mythos는 미공개 모델. OQ4 참고.

출처: [anthropic.com/news/claude-opus-5](https://www.anthropic.com/news/claude-opus-5)

---

## 출처 요약

- [Artificial Analysis](https://artificialanalysis.ai) — 모델별 페이지·비교
  페이지·"GPT-5.6 has landed" 아티클 (등급 B, 이 저장소 수치의 대다수)
- [openai.com/index/gpt-5-6/](https://openai.com/index/gpt-5-6/) — 공식 발표(직접
  fetch는 403으로 막혀 HN 인용을 경유해 확인, 등급 A)
- [anthropic.com/news/claude-opus-5](https://www.anthropic.com/news/claude-opus-5) — 공식 발표 (등급 A)
- CNBC·VentureBeat·Axios (2026-07-30 가격 인하 보도, [[codex-subagent-routing]]에서
  이미 검증) — 등급 A
- last30days 사회적 청취 결과(Reddit/HN/YouTube/TikTok/Instagram/GitHub/Digg,
  2026-07-07~08-06) — 정성적 맥락 및 클레임 출처, 수치 등급에는 미반영
