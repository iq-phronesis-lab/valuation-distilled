<div align="center">

# 🧭 Valuation Distilled

**"밸류에이션 숫자를 받아드는 것과, 그 숫자가 어떤 가정의 함수이고 어느 조항이 그 숫자를 뒤집는지 아는 것은 다르다"**

<br/>

> *"기업가치 얼마라는 결론을 아는 것과, 가치 = 미래 현금흐름의 할인이라는 한 줄에서 모든 평가법이 유도되고 가정 1%p가 결론을 뒤흔드는 구조를 아는 것은 다르다"*

DCF가 FCF·WACC·영구성장가치까지 어떻게 완전히 유도되는지,
멀티플이 왜 DCF의 압축에 불과한지, 스타트업에선 왜 VC Method와 멱법칙이 평가를 지배하는지,
캡테이블에서 희석이 어떻게 누적되고 Term Sheet의 청산우선권·희석방지 조항이 *왜 존재하는지* —
**메커니즘과 페이오프 그래프까지** 해부해 밸류와 조항을 한 몸으로 읽는 렌즈를 손에 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-Layer_1-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Docs](https://img.shields.io/badge/Docs-36개-C9A227?style=flat-square)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Pandas](https://img.shields.io/badge/pandas-DCF·캡테이블-B8860B?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

밸류에이션 자료는 넘쳐납니다. 하지만 대부분은 **"숫자를 계산"** 하는 데서 멈춥니다.
엑셀 모델은 정교해지는데 *그 숫자를 만든 가정*과 *그 숫자를 뒤집는 조항*은 그대로 가려져 있습니다.

이 레포는 계산이 아니라 **가정의 노출**과 **조항의 페이오프**를 밸류와 한 몸으로 다룹니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "DCF로 기업가치를 구하라" | 가치 = Σ CF/(1+r)^t 한 줄에서 DCF·멀티플·VC Method가 *전부 같은 식의 변형*임을 유도하고, 기법 선택이 곧 "어느 가정을 노출하고 어느 가정을 숨길 것인가"의 선택임을 보인다 |
| "터미널 밸류를 계산하라" | TV가 가치의 70~85%를 차지하는 구조를 직접 계산 — *g 0.5%p가 정교한 5년 예측보다 결론을 더 흔든다*는 정밀한 오답을 정량화 |
| "PER이 싸다/비싸다" | PER = (1−b)(1+g)/(r−g) 으로 *분해 유도* — PER이 성장·ROE·할인율의 패키지임을 보이고, 시장 PER에서 시장이 가정한 g를 역산 |
| "청산우선권 1x participating" | 조항을 암기가 아니라 *엑싯 가치 축의 페이오프 그래프*로 — "더블 딥"을 정량화하고 *어느 엑싯 구간에서 조항이 밸류를 이기는지* 식별 |
| "옵션풀 10%를 만든다" | 풀을 프리머니에 넣는 관행이 *창업자만 희석을 부담하게 만드는* 정량 효과를 캡테이블 시뮬레이션으로 재현 |
| "100억 밸류에 투자받았다" | 프리/포스트, 청산우선권, 옵션풀 처리를 *엑싯 시나리오 3개*로 환산 — 헤드라인 밸류 순위와 창업자 실수령액 순위가 갈리는 지점 |
| 밸류에이션 기법 카탈로그 | 깊게 다룬 36개 + pandas DCF·캡테이블 시뮬레이션 + **반례 데이터베이스** + **통합 케이스**("이 회사 얼마인가"를 모든 도구로 통과) |

> **이 레포의 존재 이유**: 밸류는 점이 아니라 범위이고, 조항과 한 몸이다. 이 레포는 *가정 매트릭스*(민감도)와, 밸류·조항이 충돌할 때 *창업자 실수령액으로 환산하는 규칙*을 다룬다.

> **함께 보면 좋은 레포**: [money-and-interest-distilled](https://github.com/phronesis-lab) — 할인 원리의 척추. 병행하면 Chapter 2의 DCF 유도가 깊어집니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![What is Value](https://img.shields.io/badge/🧭_Ch1-가치란_무엇인가-D4AF37?style=for-the-badge)](./what-is-value/01-definition-of-value.md)
[![DCF](https://img.shields.io/badge/🧭_Ch2-DCF_완전_유도-C9A227?style=for-the-badge)](./dcf-derivation/01-deriving-fcf.md)
[![Multiples](https://img.shields.io/badge/🧭_Ch3-상대가치_멀티플-B8860B?style=for-the-badge)](./multiples/01-multiple-is-compressed-dcf.md)
[![Startup](https://img.shields.io/badge/🧭_Ch4-스타트업_가치평가-CD853F?style=for-the-badge)](./startup-valuation/01-why-dcf-fails.md)
[![Dilution](https://img.shields.io/badge/🧭_Ch5-희석과_캡테이블-DAA520?style=for-the-badge)](./dilution-and-captable/01-captable-math.md)
[![Term Sheet](https://img.shields.io/badge/🧭_Ch6-Term_Sheet-BDB76B?style=for-the-badge)](./term-sheet/01-liquidation-preference.md)
[![In Practice](https://img.shields.io/badge/🧭_Ch7-실전-8B7500?style=for-the-badge)](./in-practice/01-public-company-valuation.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧭 Chapter 1: 가치란 무엇인가

> **핵심 질문:** "얼마"라는 결론을 받기 전에, 그 숫자가 무엇의 함수인지 어떻게 좌표화하는가?

<details>
<summary><b>가치의 정의, 가격 vs 가치, 정밀한 오답, 누구에게의 가치인가 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 가치의 정의](./what-is-value/01-definition-of-value.md) | 가치 = 미래 현금흐름의 현재가치, *이 한 줄의 유도*(money 직결)와 모든 평가법이 놓이는 좌표 |
| [02. 가격 vs 가치](./what-is-value/02-price-vs-value.md) | 투표기와 저울(Graham), 둘의 *괴리가 기회이자 함정*이 되는 조건 |
| [03. 정밀한 오답](./what-is-value/03-precise-wrong-answer.md) | 가치평가는 점이 아니라 *범위* — 민감도가 본체라는 선언, 점 추정 단독 제시의 위험 |
| [04. 누구에게의 가치인가](./what-is-value/04-value-to-whom.md) | 지배권 프리미엄·시너지·소수지분 할인 — *같은 회사, 다른 가격*이 정당한 이유 |

</details>

<br/>

### 🧭 Chapter 2: DCF 완전 유도

> **핵심 질문:** "정교한 5년 예측"과 g 0.5%p 중 무엇이 결론을 더 흔드는가?

<details>
<summary><b>FCF 도출, WACC, CAPM, 영구성장가치, 민감도, DCF 직접 구축까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. FCF의 도출](./dcf-derivation/01-deriving-fcf.md) | EBIT에서 FCFF까지 *무엇을 빼고 더하나*(fs 직결), FCFF vs FCFE의 구분 |
| [02. 할인율 — WACC](./dcf-derivation/02-discount-rate-wacc.md) | WACC 유도 — 자본비용의 의미, *부채의 세금 방패*가 할인율에 미치는 효과 |
| [03. CAPM과 그 불만](./dcf-derivation/03-capm-and-discontents.md) | 베타의 논리와 *실증 문제*, 대안(빌드업)과 실무 타협(markets 연결) |
| [04. 영구성장가치](./dcf-derivation/04-terminal-value.md) | TV = FCF×(1+g)/(r−g) 유도, *g와 r의 줄다리기*, TV 비중 80%의 의미 |
| [05. 민감도 분석](./dcf-derivation/05-sensitivity-analysis.md) | WACC·g 매트릭스 — *가정 1%p의 가치 변동률* 계산, 정밀한 오답의 정량화 |
| [06. DCF 직접 구축](./dcf-derivation/06-building-dcf.md) | 3-statement → FCF → 가치까지 통합 실습(fs Ch5의 연장) |

</details>

<br/>

### 🧭 Chapter 3: 상대가치 — 멀티플

> **핵심 질문:** PER은 무엇의 압축이며, 그 압축 계수에 무엇이 숨어 있는가?

<details>
<summary><b>멀티플=DCF의 압축, 멀티플 패밀리, 비교기업의 환상, 함정, 업종별 멀티플까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 멀티플 = DCF의 압축](./multiples/01-multiple-is-compressed-dcf.md) | PER을 *성장·ROE·할인율의 함수*로 분해 유도(저스티파이드 PER) |
| [02. 멀티플 패밀리](./multiples/02-multiple-family.md) | PER·EV/EBITDA·PSR·PBR — *분자-분모 정합성*과 각 멀티플의 용도 |
| [03. 비교기업이라는 환상](./multiples/03-comparable-illusion.md) | 비교가능성의 실제 조건, *피어 선택이 만드는 조작 여지* |
| [04. 멀티플의 함정](./multiples/04-multiple-traps.md) | 이익 조작(fs 분식 직결)·사이클 정점 이익·일회성 항목이 멀티플을 왜곡하는 법 |
| [05. 업종별 핵심 멀티플](./multiples/05-sector-multiples.md) | 왜 그 업종은 그 멀티플인가 — *현금흐름 구조로 설명* |

</details>

<br/>

### 🧭 Chapter 4: 스타트업 가치평가

> **핵심 질문:** 음의 현금흐름·극단 분산의 세계에서 가치는 무엇에 기생하는가?

<details>
<summary><b>DCF가 안 통하는 이유, VC Method, 멱법칙, 단계별 관행, 최근 라운드 함정, SAFE까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. DCF가 안 통하는 이유](./startup-valuation/01-why-dcf-fails.md) | 음의 현금흐름·극단 분산·옵션성 — *그래도 원리는 같다*는 연결 |
| [02. VC Method 유도](./startup-valuation/02-vc-method.md) | 엑싯 가치×목표 배수에서 현재 밸류 *역산*, 가정의 노출 |
| [03. 멱법칙 포트폴리오](./startup-valuation/03-power-law-portfolio.md) | *한 건이 펀드를 만드는* VC 수익 구조가 개별 평가에 미치는 영향(mm 멱법칙 직결) |
| [04. 단계별 관행](./startup-valuation/04-stage-conventions.md) | 시드~시리즈B의 밸류 형성 로직, *한국 시장의 레인지와 동학* |
| [05. 최근 라운드의 함정](./startup-valuation/05-recent-round-traps.md) | 비교거래·시장 분위기의 외삽, *다운라운드 회피 심리* |
| [06. SAFE·전환사채](./startup-valuation/06-safe-and-notes.md) | 가격을 미루는 구조 — *캡·디스카운트의 페이오프* |

</details>

<br/>

### 🧭 Chapter 5: 희석과 캡테이블

> **핵심 질문:** 같은 "100억 밸류"의 두 의미, 그리고 누가 희석을 부담하는가?

<details>
<summary><b>캡테이블 수학, 프리 vs 포스트, 희석의 누적, 옵션풀 셔플, ESOP까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 캡테이블 수학](./dilution-and-captable/01-captable-math.md) | 지분율·신주 발행·기존 주주 희석의 *기본 연산* |
| [02. 프리 vs 포스트 머니](./dilution-and-captable/02-pre-vs-post-money.md) | 정의와 혼동이 만드는 실수 — *같은 "100억 밸류"의 두 의미* |
| [03. 희석의 누적](./dilution-and-captable/03-cumulative-dilution.md) | 시드→C까지 시뮬레이션, *창업자 지분의 전형적 경로* |
| [04. 옵션풀 셔플](./dilution-and-captable/04-option-pool-shuffle.md) | 풀을 프리머니에 넣는 관행의 *정량 효과*(누가 희석을 부담하나) |
| [05. ESOP·스톡옵션](./dilution-and-captable/05-esop-stock-options.md) | 부여·베스팅·행사의 구조, *직원 관점의 가치 계산* |

</details>

<br/>

### 🧭 Chapter 6: Term Sheet — 조항의 존재 이유

> **핵심 질문:** 조항은 엑싯 가치 축의 어느 구간에서 밸류를 이기는가?

<details>
<summary><b>청산우선권, 참가적 우선주, 희석방지, 지배 구조 조항, 조항 vs 밸류까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 청산우선권](./term-sheet/01-liquidation-preference.md) | 1x non-participating의 *페이오프 그래프*, 다운사이드 보호의 수학 |
| [02. 참가적 우선주·캡](./term-sheet/02-participating-preferred.md) | 페이오프가 어떻게 달라지나 — *"더블 딥"의 정량화*(dec 옵션성 직결) |
| [03. 희석방지](./term-sheet/03-anti-dilution.md) | 풀래칫 vs 가중평균 — *다운라운드에서 누가 얼마나 보호받나* |
| [04. 이사회·동의권·드래그얼롱](./term-sheet/04-board-control-rights.md) | 지배 구조 조항의 가격 — *통제권과 밸류의 교환* |
| [05. 조항 vs 밸류](./term-sheet/05-terms-vs-valuation.md) | 높은 밸류+나쁜 조항 < 낮은 밸류+깨끗한 조항인 *시나리오 계산*(negotiation 예고) |

</details>

<br/>

### 🧭 Chapter 7: 실전

> **핵심 질문:** "이 회사 얼마인가"라는 질문 하나를 모든 도구로 통과시키면 무엇이 남는가?

<details>
<summary><b>상장사 풀 밸류에이션, 라운드 시뮬레이션, 거짓말하는 법, 협상에서의 가치, 종합까지 (5개 문서)</b></summary>

<br/>

> 이 챕터는 두 개의 연속 케이스 — **한맥소재**(상장사)와 **루멘랩**(스타트업) — 의 숫자를 문서끼리 이어 써서, 흩어진 도구를 하나의 회사 위에서 통합합니다.

| 문서 | 다루는 내용 |
|------|------------|
| [01. 상장사 풀 밸류에이션](./in-practice/01-public-company-valuation.md) | 한맥소재 1개를 *DCF+멀티플 교차*로, 가정 공개 |
| [02. 라운드 시뮬레이션](./in-practice/02-round-simulation.md) | 가상 스타트업 시드→A→B — *밸류·조항·캡테이블 동시 추적* |
| [03. 가치평가로 거짓말하는 법](./in-practice/03-lying-with-valuation.md) | TV 부풀리기·피어 체리피킹·옵션풀 트릭 — *방어용 카탈로그* |
| [04. 협상에서의 가치](./in-practice/04-value-in-negotiation.md) | 가치 범위 산정과 *BATNA 설정*(negotiation 직결), 다운라운드의 결정 |
| [05. 종합](./in-practice/05-synthesis.md) | "이 회사 얼마인가" 하나를 *모든 도구로 통과*시키는 통합 케이스 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 투자 유치를 앞두고 밸류와 조항의 트레이드오프를 빠르게 잡고 싶은 창업가 (2주)</b></summary>

<br/>

**Week 1 — 밸류의 정체와 캡테이블**
```
Ch1-03  정밀한 오답          (점이 아니라 범위)
Ch5-02  프리 vs 포스트 머니
Ch5-03  희석의 누적
Ch5-04  옵션풀 셔플
```

**Week 2 — 조항의 페이오프**
```
Ch6-01  청산우선권
Ch6-02  참가적 우선주·캡
Ch6-05  조항 vs 밸류
Ch7-02  라운드 시뮬레이션    (밸류·조항·캡테이블 동시 추적)
```

</details>

<details>
<summary><b>🔵 밸류에이션 전체를 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 가치란 무엇인가
Week 2  Chapter 2 전체 — DCF 완전 유도
Week 3  Chapter 3 전체 — 상대가치(멀티플)
Week 4  Chapter 4 전체 — 스타트업 가치평가
Week 5  Chapter 5 전체 — 희석과 캡테이블
Week 6  Chapter 6 전체 — Term Sheet
Week 7  Chapter 7 전체 — 실전
```

</details>

<details>
<summary><b>🔴 "이 DCF를 믿어도 되나"를 판별하고 싶은 투자자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (DCF 모델을 손으로 돌리며 진행)

Step 1  Ch2-01  FCF의 도출       — 분자를 의심하기
Step 2  Ch2-02  할인율 WACC      — 분모를 의심하기
Step 3  Ch2-04  영구성장가치     — TV 지배 구조
Step 4  Ch2-05  민감도 분석      — 가정 1%p의 변동률
Step 5  Ch3-01  멀티플=DCF의 압축 — 시장이 가정한 g 역산
Step 6  Ch3-04  멀티플의 함정    — 이익 조작·정점 이익
Step 7  Ch7-01  상장사 풀 밸류에이션 — DCF+멀티플 교차

각 문서의 "📜 사례"와 "🔨 반례" 섹션에서 모델이 성공/실패한 실제 기록을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *결정* |
| 🌍 **어디서 마주치나** | 협상·투자·계약에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 왜 그렇게 작동하는가 (공식 유도·페이오프 그래프) |
| 📜 **사례** | 공개 딜·다운라운드·상장 실례 |
| 🔨 **반례** | *공식이 무의미해지는 조건* — TV 지배 모델·비교 불가 피어 (이 레포의 심장) |
| 🧬 **횡단 연결** | 다른 레이어에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포에서 **⚙️ 메커니즘은 공식 유도와 페이오프 그래프**, **📜 사례는 공개 딜·다운라운드·상장 실례**, **🔨 반례는 "공식이 무의미해지는 조건"**(TV 지배 모델·비교 불가 피어)이 중심입니다. 모든 기법은 *적용 불가 조건*을 명시합니다 — 예: VC Method는 엑싯 시장 가정에 전부 기생합니다.

### 🔨 반례 데이터베이스 (맛보기)

각 챕터에서 *밸류에이션이 실제로 무너진* 공개 사례를 가져옵니다. 기법은 성공 사례와 같은 비중으로 실패 사례를 함께 봅니다.

| 챕터 | 평가가 무너진 실제 사례 |
|------|------------------------|
| 1. 가치란 무엇인가 | 닷컴 버블의 "클릭당 가치" · 같은 회사 다른 가격(지배권 프리미엄 분쟁) |
| 2. DCF 완전 유도 | TV가 90%인 성장주 모델 · 마이너스 WACC−g 분모 · 영구성장 g가 GDP를 넘는 모델 |
| 3. 상대가치(멀티플) | HMM 운임 정점의 저PER 함정(조선·해운 시클리컬) · WeWork S-1의 "커뮤니티 조정 EBITDA" |
| 4. 스타트업 | 2021 고밸류 라운드 → 2022 빙하기 다운라운드 · Klarna 85% 밸류 증발 · 엑싯 가정에 전부 기생하는 VC Method |
| 5. 희석·캡테이블 | 옵션풀 프리머니 트릭으로 가려진 실효 희석 · 다운라운드 풀래칫 폭발 |
| 6. Term Sheet | 참가적 우선주 더블 딥으로 헤드라인 밸류가 무의미해진 엑싯 · 풀래칫 트리거 |
| 7. 실전 | 높은 밸류+나쁜 조항 < 낮은 밸류+깨끗한 조항이 역전된 실제 엑싯(루멘랩 케이스) |

---

## 🔬 검증 프로토콜

> DCF 모델 구축 + 캡테이블 시뮬레이션 + 페이오프 그래프 + 공개 딜 역산. 핵심은 **"모델의 수학적 골격을 코드로 재현하고, 민감도와 페이오프로 경계를 친다"** 입니다.
>
> 각 문서의 코드는 `pip install pandas numpy matplotlib` 환경(또는 스프레드시트)에서 문서 위에서부터 순서대로 실행됩니다(뒤 블록은 앞 블록의 변수를 이어 씁니다).

```python
# 환경: Python 3 + pandas (또는 스프레드시트)

# 1) DCF 풀 모델 + 민감도  ── 이 레포의 척추
#    실제 상장사 공시로 FCF 추정 → WACC×g 매트릭스(5×5) 가치 산출
#    → TV 비중 계산, WACC ±1%p의 가치 변동률 → "정밀한 오답" 정량화

# 2) 저스티파이드 PER 유도 검증
#    PER = (1−b)(1+g)/(r−g) 에 실제 기업 수치 대입
#    → 시장 PER과의 괴리 = 시장이 가정하는 g 역산

# 3) 캡테이블 희석 시뮬레이션
#    시드(20%)→A(20%)→B(15%)→C(12%) 발행 + 라운드별 옵션풀 10%
#    → 창업자 지분 경로 출력, 옵션풀 프리/포스트 처리 차이 정량화

# 4) 청산우선권 페이오프
#    투자 100억(지분 20%), 1x non-part / 1x part / 2x 세 조항
#    → 엑싯 가치 0~2000억 축에서 투자자·창업자 수령액 그래프
#    → "어느 엑싯 구간에서 조항이 밸류보다 중요한가" 식별

# 5) VC Method 역산
#    공개된 라운드 1건: 밸류에서 투자자의 암묵 엑싯 가정 역산
#    → 그 가정의 현실성을 비교거래로 검증

# 6) SAFE 전환 시뮬레이션
#    캡 50억·디스카운트 20% SAFE → 다음 라운드 밸류 30/50/100억에서
#    전환 지분 계산 → 캡과 디스카운트 중 무엇이 작동하는지
```

---

## 🧠 핵심 분석 대상

```
모든 평가법은 한 줄의 변형 (L1 척추의 전개):
  가치 = Σ CF_t / (1+r)^t                    ← money에서 유도한 원리
   ├─ 전부 추정해 합산        → DCF
   ├─ 정상 이익 × 압축 계수   → 멀티플 (계수 = 성장·리스크의 패키지)
   └─ 엑싯 한 점만 추정해 역산 → VC Method
  → 기법 선택 = "어느 가정을 노출하고 어느 가정을 숨길 것인가"의 선택

TV의 지배 (DCF의 아킬레스건):
  5년 예측 + 영구성장가치(TV)에서 TV 비중이 70~85%가 흔하다
  TV = FCF×(1+g)/(r−g)  ← 분모가 r−g라서
  r=10%, g=3% → 분모 7% / g를 4%로 → 분모 6% → TV +17%
  → "정교한 5년 예측"보다 g 0.5%p가 결론을 더 흔든다
  → DCF 검토의 첫 질문: "TV 비중과 g의 근거는?"

청산우선권 페이오프 (조항이 밸류를 이기는 구간):
  투자 100억, 지분 20%, 1x non-participating
  수령액
   │        지분 전환이 유리 ╱ (엑싯 > 500억)
   │                      ╱
  100├──────────────────╱   ← 우선권 구간 (엑싯 100~500억: 무조건 100억)
   │      ╱
   0└──╱──────────────────→ 엑싯 가치
  → 엑싯 300억이면: 투자자 100억(33%), 창업자 몫은 지분율보다 작다
  → "포스트 500억 밸류"의 진짜 의미는 조항과 함께만 정해진다

옵션풀 셔플:
  포스트 125억, 투자 25억, "풀 10%는 프리머니에서"
  → 풀 희석을 기존 주주(창업자)만 부담, 투자자 지분은 무손
  → 실효 프리머니 = 명목 프리머니 − 풀 가치: 협상 시 환산해 비교하라

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 밸류는 조항과 한 몸이다 — 헤드라인 숫자 단독 비교를 거부한다
  Boundary  : 조항이 표준(1x non-part, 가중평균)으로 고정된 시장·단계에선
              밸류 비교가 유효하다 — 이때는 조항 협상 여지 자체가 작다
  Rule      : 모든 오퍼는 엑싯 시나리오 3개(낮음·기대·높음)에서 창업자
              실수령액으로 환산해 비교한다. 환산 결과가 헤드라인 밸류
              순위와 다르면 조항이 범인이다 — 그 조항부터 협상한다
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  money-and-interest-distilled     → 할인 — 이 레포는 그 척추의 기업 스케일 전개
  financial-statements-distilled   → FCF의 제조처 (분자의 출처)

🤝 시너지
  unit-economics-distilled         → 스타트업 가치의 미시 기초
  decision-theory-distilled        → Term Sheet 조항 = 옵션 페이오프

🧬 수렴
  negotiation-distilled       (L2) → 밸류·조항 협상의 실전
  markets-investing-distilled       → 가격 vs 가치, 시장이 주는 할인율
  strategy-moats-distilled    (L3) → 해자가 영구성장 g의 정당화 근거
```

---

## 🙏 Reference

- Aswath Damodaran, *Investment Valuation* / *The Little Book of Valuation* + NYU 강의·블로그
- McKinsey, *Valuation: Measuring and Managing the Value of Companies*
- *Venture Deals* — Brad Feld & Jason Mendelson (Term Sheet의 표준 해설)
- *Secrets of Sand Hill Road* — Scott Kupor (VC 시점의 구조)
- Fred Wilson, "AVC" 블로그 (라운드·희석 실무)
- 한국벤처투자·KVCA 공개 자료 (국내 라운드 관행)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧭 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"밸류에이션 숫자를 받아드는 것과, 그 숫자가 어떤 가정의 함수이고 어느 조항이 그 숫자를 뒤집는지 아는 것은 다르다"**

</div>
