# 판정: "Luna가 Sonnet급"이라는 주장

## 결론부터

**절반만 맞다.** 합성 지표에서는 근접하지만, 그 근접함이 실제 코딩·에이전트
작업에서의 동급을 의미하지는 않는다. 한 줄 요약:

> Luna는 (동일 지표 기준) Haiku급이 아니라 Sonnet 문턱에 근접한 수준이지만,
> 개별 코딩·에이전트 과제 다수에서는 여전히 Sonnet이 앞선다 — "동급"이라기보단
> "근접하지만 열위".

---

## 근거 1 — 합성 지표는 정말 가깝다 (주장을 뒷받침하는 근거)

Artificial Analysis Intelligence Index v4.1(동일 하네스, 9개 평가 가중합):

| 모델 | 점수 | Sonnet 5 대비 |
|---|---|---|
| Claude Opus 5 | 61 | +8 |
| Claude Fable 5 | 60 | +7 |
| **Claude Sonnet 5** | **53** | — |
| GPT-5.6 Terra | 55 | +2 (Terra가 오히려 앞섬) |
| **GPT-5.6 Luna** | **51** | **−2** |
| Claude Haiku 4.5 | 30 | −23 |

Luna(51)와 Sonnet 5(53)의 격차는 단 2점이다. Luna와 Haiku 4.5의 격차는 21점이다.
즉 Luna는 같은 벤더 안에서도, 다른 벤더의 소형 모델과 비교해도 **Haiku급이
아니라 Sonnet 쪽에 훨씬 가깝다.** "장난감 취급하면 안 된다"는 의미에서는
주장이 정확하다.

출처: [docs/01-model-facts.md](01-model-facts.md) F2. 등급 B.

## 근거 2 — 그런데 개별 평가로 쪼개면 Sonnet이 이긴다 (주장을 약화시키는 근거)

Artificial Analysis의 Luna-vs-Sonnet 5 직접 비교 페이지가 두 모델을 10개 개별
평가로 나눠 채점한다:

- **Sonnet 5가 앞서는 7개**: BrowseComp, FrontierCode 1.1, GDP.pdf, GDPval-AA,
  HealthBench Professional, **SWE-Bench Pro**, Toolathlon
- **Luna가 앞서는 3개**: AutomationBench, BenchCAD, DeepSWE 1.1

코딩 에이전트 라우팅 결정에 가장 직접적인 평가인 SWE-Bench Pro가 Sonnet 승리
쪽에 있다는 점이 중요하다. 합성 지표 2점 차이는 "거의 모든 항목에서 근소하게
진다"가 아니라 "몇몇 항목에서 크게 이기고 다수 항목에서는 진다"의 평균일 수
있다 — 합성 점수 하나만 보면 이 비대칭이 가려진다.

출처: [artificialanalysis.ai/models/comparisons/gpt-5-6-luna-high-vs-claude-sonnet-5](https://artificialanalysis.ai/models/comparisons/gpt-5-6-luna-high-vs-claude-sonnet-5). 등급 B.

## 근거 3 — 진짜 차이는 지능이 아니라 가격·속도다

| 축 | Luna | Sonnet 5 | 배율 |
|---|---|---|---|
| 입력 단가 | $0.20/1M | $2.00/1M | Sonnet이 10.0배 비쌈 |
| 출력 단가 | $1.20/1M | $10.00/1M | Sonnet이 8.3배 비쌈 |
| 출력 속도 | 177.9 tok/s | 68.9 tok/s | Luna가 2.6배 빠름 |

이것이 OpenAI 자신이 Luna를 "속도와 비용이 핵심 제약인 고volume 작업을 위한
저추론 레인"이라고 부르는 이유다([docs/01-model-facts.md](01-model-facts.md)
F0) — 벤더 스스로도 Luna를 "Sonnet 대체재"가 아니라 "비용·속도가 지배적인
작업의 대체재"로 포지셔닝한다.

## 근거 4 — 커뮤니티 자체가 이미 이 지점을 반박하고 있었다

last30days 사회적 청취(TikTok, 2026-07-30, @estop845, 62 likes / 15 comments)에서
정확히 이 쟁점을 지적하는 코멘트가 나왔다:

> "gpt-5.6 luna dropped to 20 cents per million input tokens and the chart puts
> it right next to claude opus 5 on intelligence, so it looks like an obvious
> switch. but that's a composite score, not a measure of which model actually
> finishes the job. opus 5 still wins on agentic terminal coding..."

이 코멘트는 "Opus 5와 나란히"라고 했는데 실측 격차는 Opus 5(61) 대비 10점으로
Sonnet 5(53) 대비 2점보다 훨씬 크다 — 소셜 미디어의 벤치마크 언급 자체도
정확하지 않을 수 있다는 사례다. 다만 핵심 논지("합성 점수의 근접함 ≠ 실제
작업 완료 능력")는 위 근거 2가 수치로 뒷받침한다.

## 종합 판정

| 축 | 승자 | 격차 |
|---|---|---|
| 합성 지능 지표(AA Index) | Sonnet 5 | 근소(2점) |
| 개별 평가 승수(10개 중) | Sonnet 5 | 7 : 3 |
| SWE-Bench Pro(코딩 직결) | Sonnet 5 | 확인됨(수치 미공개, 승패만 확인) |
| 가격(입력/출력) | **Luna** | 10.0배 / 8.3배 |
| 속도(출력 tok/s) | **Luna** | 2.6배 |

**실전 함의**: "Luna 하나로 Sonnet 워크로드를 대체해도 된다"는 결론은 근거가
약하다. 반대로 "Luna는 저가·고volume 라우팅에 쓰기에 지능이 부족한 장난감
모델이다"라는 결론도 틀렸다 — 합성 지표상 Sonnet과 단 2점 차이는 실질적인
근접함이다. 정확한 실전 판단은 이 저장소의 수치가 아니라 자기 과제로 A/B를
돌리는 `model-downgrade-eval` 절차로 확정해야 한다([README.md](../README.md)
"유효 범위와 한계" 참고).
