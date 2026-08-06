# model-tier-benchmark-atlas

OpenAI Codex/GPT-5.6의 새 티어 이름(Sol · Terra · Luna)과 GPT-5.5 · GPT-5.4, Google
Gemini Pro, Anthropic Claude(Opus 5 · Fable 5 · Sonnet 5 · Haiku 4.5)를 **동일 지표
기준으로** 나란히 놓고 비교한 근거 조사. 발단은 "Luna가 Sonnet급이다"라는 커뮤니티
주장을 실제 수치로 검증해 달라는 요청이었다.

확인 일자: 2026-08-06. 방법론은 [gemini-model-tier-routing](https://github.com/sukwoo0711-maker/gemini-model-tier-routing)과
[codex-subagent-routing](https://github.com/sukwoo0711-maker/codex-subagent-routing)을 그대로 따른다 — 수치마다
검증 등급(A/B/C)을 붙이고, 벤더가 다른 모델은 **동일 하네스로 측정한 합성 지표
하나**로만 절대 비교한다.

## TL;DR

**"Luna가 Sonnet급"은 절반만 맞다.** 동일 하네스 합성 지표(Artificial Analysis
Intelligence Index v4.1)에서 GPT-5.6 Luna(51)는 Claude Sonnet 5(53)와 딱 2점 차이로,
확실히 Haiku급(30)이 아니라 Sonnet 문턱에 근접해 있다. 하지만 같은 축을 구성하는
개별 평가 10개 중 7개에서는 Sonnet 5가 이긴다(Luna는 3개). 합성 지표의 근접함이
개별 코딩·에이전트 과제에서의 우위로 이어지지는 않는다. 대신 Luna가 압도적으로
이기는 축은 따로 있다 — 가격(입력 10배·출력 8.3배 저렴)과 속도(출력 토큰 처리량
약 2.6배). 자세한 근거는 [docs/02-luna-vs-sonnet-verdict.md](docs/02-luna-vs-sonnet-verdict.md).

## 한눈에 보는 비교표

Artificial Analysis Intelligence Index v4.1, 각 모델이 공개적으로 제공하는
**최고 추론강도** 기준. 등급 **B**(벤더 직접 발표가 아닌 제3자 집계 사이트, 단
가격 인하율 등 교차검증 가능한 수치는 직접 계산으로 재확인).

| 순위 | 모델 | 벤더 | 티어/포지셔닝 | AA Index v4.1 | 추론강도 | 가격(입력/출력, $/1M) | 속도(tok/s) | 컨텍스트 | 출시일 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Claude Opus 5 | Anthropic | 최상위 플래그십 | **61** | max | $5.00 / $25.00 | 53.3 | 1M | 2026-07-24 |
| 2 | Claude Fable 5 | Anthropic | 프리미엄/창작 플래그십 | **60** | max (Opus 4.8 폴백) | $10.00 / $50.00 | 71.7 | 1M | 2026-06-09 |
| 3 | GPT-5.6 Sol | OpenAI | 장기 실행 코딩 플래그십 | **59** | max | $5.00 / $30.00 | 63.7 | 1M | 2026-07-09 |
| 4 | GPT-5.5 | OpenAI | Sol의 전세대 플래그십 | **55** | xhigh | $5.00 / $30.00 | 73.8 | 922k | 2026-04-23 |
| 5 | GPT-5.6 Terra | OpenAI | 스코프 구현·1차 리뷰 | **55** | max | $2.00 / $12.00 | 123.2 | 1M | 2026-07-09 |
| 6 | Claude Sonnet 5 | Anthropic | 균형형 중간 티어 | **53** | max | $2.00 / $10.00 | 68.9 | 1M | 2026-06-30 |
| 7 | GPT-5.4 | OpenAI | 2세대 전(단종) | **51** | xhigh | $2.50 / $15.00 | 124.3 | 1M | 2026-03-05 |
| 8 | **GPT-5.6 Luna** | OpenAI | 고volume·저추론 레인 | **51** | max | $0.20 / $1.20 | 177.9 | 1M | 2026-07-09 |
| 9 | Gemini 3.1 Pro (Preview) | Google | 현 프론티어 Pro | **46** | — | $2.00 / $12.00 | 126.3 | 1M | 2026-02 |
| 10 | Claude Haiku 4.5 | Anthropic | 소형·고속 티어 | **30**/24 | reasoning/non | $1.00 / $5.00 | 89.9 | 200k | 2025-10-15 |

전체 근거·출처는 [docs/01-model-facts.md](docs/01-model-facts.md).

## 시각화

정적 HTML 차트: **[docs/chart.html](docs/chart.html)** — 막대그래프(AA Index, Luna·Sonnet
강조)와 산점도(가격 대비 지능, 벤더별 색)를 함께 담았다. 브라우저에서 열면 되고
외부 의존성이 없다(GitHub Pages로 호스팅해도 그대로 동작).

## 문서 구성

- [docs/01-model-facts.md](docs/01-model-facts.md) — 모델별 사실관계(출시일·벤치마크·가격·공식 포지셔닝), 등급별 출처
- [docs/02-luna-vs-sonnet-verdict.md](docs/02-luna-vs-sonnet-verdict.md) — "Luna가 Sonnet급인가"에 대한 근거 기반 판정
- [docs/03-open-questions.md](docs/03-open-questions.md) — 미해결 쟁점(추론강도 명칭 비교가능성, 이상치, Claude Mythos 등)
- [docs/chart.html](docs/chart.html) — 시각화

## 조사 방법

1. `last30days` 스킬로 최근 30일 Reddit·HN·YouTube·TikTok·Instagram·GitHub·Digg에서
   GPT-5.6 Sol/Terra/Luna와 Claude/Gemini에 대한 실제 논의를 수집 (X/Twitter는 이 환경에
   미설정이라 커버리지에서 빠짐 — [docs/03-open-questions.md](docs/03-open-questions.md) OQ5 참고).
2. 소셜 수집에서 나온 구체적 수치·주장을 Artificial Analysis 모델별 페이지·비교
   페이지, OpenAI/Anthropic 공식 발표로 1차 확인.
3. 가격 인하율(Terra −20%, Luna −80%, 2026-07-30) 등 교차 검증 가능한 수치는 인하
   전/후 가격을 직접 대조해 정합성을 확인.
4. 수치마다 등급을 매기고, 불확실하거나 상호 모순되는 값은 감추지 않고
   [docs/03-open-questions.md](docs/03-open-questions.md)에 남김.

## 유효 범위와 한계

- 모든 절대 수치는 Artificial Analysis라는 **단일 제3자 집계 사이트**의 방법론
  기준이다. LMArena Elo, SWE-bench 리더보드, Vals AI 등 다른 집계는 가중치가 달라
  순위가 달라질 수 있다 — 이 저장소는 그 교차비교를 하지 않았다(OQ6).
  구매·라우팅 결정을 이 표 하나에 걸지 않는다. 자기 과제로 실측하려면
  [model-downgrade-eval](https://github.com/sukwoo0711-maker) 절차를 쓴다.
- "최고 추론강도" 기준 비교이므로, 실제 운용에서 더 낮은 추론강도를 쓴다면
  이 표의 격차는 좁혀지거나 뒤집힐 수 있다.
- GPT-5.6 계열의 "max"와 GPT-5.4/5.5의 "xhigh"가 명칭은 다르지만 같은
  "벤더가 제공하는 최고 단계"라는 의미로 나란히 놓았다. 엄밀한 동급 여부는
  미확인(OQ1).
- 확인 시점(2026-08-06) 이후 가격 개정이나 새 point release가 나오면 이 표는
  죽는다. 각 수치의 만료 조건은 docs/01-model-facts.md에 명시.

원문·인접 조사: [[codex-subagent-routing]](https://github.com/sukwoo0711-maker/codex-subagent-routing)의
Sol/Terra/Luna 라우팅 규칙, [[gemini-model-tier-routing]](https://github.com/sukwoo0711-maker/gemini-model-tier-routing)의
Gemini 내부 티어 조사와 같은 계열의 후속 조사다.
