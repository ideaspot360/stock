---
layout: post
title: "[커버드콜 이론 06] 베가(Vega)와 내재변동성(IV)의 역설: 변동성 매도와 VRP 수확의 본질"
date: 2026-12-28 09:38:29 +0900
category: "커버드콜 이론"
tags: [커버드콜이론, 옵션그릭스, 베가, 내재변동성, VRP, 변동성위험프리미엄, 블랙숄즈, 알파인컴랩]
author: "알파인컴 랩 리서치팀"
verification_date: "2026-12-15"
fact_check_sources:
  - "https://www.optionseducation.org (OCC Options Industry Council - Vega & Implied Volatility)"
  - "https://www.cboe.com (Cboe Options Institute - Volatility Risk Premium & VIX Mechanics)"
  - "Black-Scholes Option Pricing Model Simulation (K=100, r=4%, sigma=15%~45%)"
description: "옵션 베가(Vega)의 수리적 구조, 내재변동성(IV) 급등기 콜옵션 프리미엄 팽창의 역설, 그리고 커버드콜의 핵심 수익 원천인 변동성 위험 프리미엄(VRP)을 해부합니다."
image: "/assets/img/posts/theory_06_vega_curve.png"
---

시간의 흐름(**세타**)과 방향성 가속도(**델타·감마**)를 짚고 나면, 옵션 가격의 절반 이상을 좌우하는 또 하나의 축인 <strong>변동성(Volatility)</strong>이 남습니다. 커버드콜 ETF들이 시장 공포 지수(VIX)가 치솟는 시기에 오히려 더 높은 월 분배금을 지급하는 현상은 모두 <strong>베가(Vega)</strong>와 <strong>내재변동성(IV)</strong>의 역학에서 비롯됩니다.

Cboe와 미국 옵션결제공사(OCC)의 표준 교육 체계를 따라가 보면, 커버드콜 매도자가 왜 본질적으로 <strong>숏 베가(Short Vega)</strong> 포지션인지, 그리고 장기 인컴을 떠받치는 경제적 엔진인 <strong>변동성 위험 프리미엄(VRP)</strong>이 어떻게 작동하는지 수리적으로 선명하게 드러납니다.

---

## 1. 내재변동성(IV)과 베가(Vega)의 수리적 구조

블랙-숄즈 옵션 가격결정 모형에서 유럽형 콜옵션 가격 C는 주식 복제 포트폴리오의 현재 가치와 행사가격 지불 현재가치의 차이로 정의됩니다 [출처: OCC Options Industry Council · Cboe Options Institute 공식 교육 자료].

$$C = S N(d_1) - K e^{-rT} N(d_2)$$

$$d_1 = \frac{\ln(S/K) + (r + \frac{1}{2}\sigma^2)T}{\sigma\sqrt{T}}, \quad d_2 = d_1 - \sigma\sqrt{T}$$

여기서 시장이 옵션 가격에 선반영한 미래 변동성 기대치가 바로 <strong>내재변동성(IV, σ)</strong>이며, 이 내재변동성이 `1%p` 변할 때 옵션 가격이 얼마나 움직이는지를 측정하는 지표가 <strong>베가(Vega)</strong>입니다.

$$\mathcal{V} = \frac{\partial C}{\partial \sigma} = S \phi(d_1) \sqrt{T}$$

![만기별 옵션 베가 분포 ATM 최대 및 장기물 집중 원리](/assets/img/posts/theory_06_vega_curve.png)

위 블랙-숄즈 실측 곡선(`K=100`, `r=4%`, `σ=25%`)에서 확인할 수 있듯, 베가는 감마와 정반대의 만기 구조를 가집니다:

| 만기 잔존일 (DTE) | ATM 베가 (`IV 1%p`당 변동) | 구조적 특징 및 커버드콜 시사점 |
| :--- | :---: | :--- |
| <strong>90DTE (분기물)</strong> | `0.1962` | 만기가 길수록 변동성 변화에 옵션 가격이 크게 요동침 |
| <strong>30DTE (월간물)</strong> | `0.1140` | 전통 월간 커버드콜의 표준 변동성 민감도 구간 |
| <strong>7DTE (위클리)</strong> | `0.0552` | 만기가 짧아 베가 노출은 작지만, 감마·세타 민감도가 극대화됨 |

또한 베가는 모든 만기에서 **등가격(ATM) 부근일 때 최대값**을 기록하며, 깊은 내가격(ITM)이나 깊은 외가격(OTM)으로 갈수록 0에 수렴합니다.

---

## 2. 내재변동성(IV) 급등의 역설: 숏 베가 평가손 vs 신규 프리미엄 팽창

콜옵션 매수자는 양(+)의 베가를 가지므로 변동성이 오를수록 유리하지만, 콜옵션을 매도하는 커버드콜 전략은 음(-)의 베가, 즉 <strong>숏 베가(Short Vega)</strong> 포지션을 취합니다.

![내재변동성 급등에 따른 콜옵션 프리미엄 팽창 구조](/assets/img/posts/theory_06_iv_expansion.png)

위 30DTE 시뮬레이션(`K=100`, `r=4%`)은 변동성 국면 전환이 콜옵션 가격을 얼마나 극적으로 바꾸는지 보여줍니다:

1. <strong>저변동성 장세 (<code>IV = 15%</code>)</strong>: ATM 콜옵션 이론 가격은 `1.88`로, 매도 시 수취할 수 있는 분배금 재원이 얇아집니다.
2. <strong>보통 장세 (<code>IV = 25%</code>)</strong>: ATM 콜옵션 가격이 `3.02`로 상승합니다.
3. <strong>공포 장세 (<code>IV = 45%</code>)</strong>: ATM 콜옵션 가격이 **`5.30`**까지 팽창해 저변동성 국면 대비 **약 `2.82배`** 커집니다.

여기서 커버드콜 투자자가 반드시 구분해야 할 <strong>숏 베가의 역설</strong>이 발생합니다. VIX가 급등하는 순간 이미 매도해 둔 기존 콜옵션은 가격이 부풀어 오르며 장부상 평가손실(Mark-to-Market Loss)을 유발하지만, 그 다음 만기 롤오버 시점에는 부풀어 오른 내재변동성 덕분에 **평소보다 훨씬 높은 신규 옵션 프리미엄을 수취**해 분배금 재원을 키울 수 있게 됩니다.

---

## 3. 커버드콜의 장기 수익 엔진: 변동성 위험 프리미엄(VRP)

그렇다면 매도자가 숏 감마와 숏 베가라는 불리한 위험을 떠안으면서도 장기적으로 프리미엄을 수취할 수 있는 이유는 무엇일까요? 그 해답은 옵션 시장의 구조적 초과수익 원천인 <strong>변동성 위험 프리미엄(VRP, Volatility Risk Premium)</strong>에 있습니다.

- <strong>내재변동성(IV) > 실현변동성(RV)</strong>: 시장 참여자와 기관 투자자들은 포트폴리오 하락을 방어하기 위해 상시적으로 옵션 보험을 매수하려는 경향이 강합니다. 이 보험 수요 때문에 시장에 형성되는 내재변동성(IV)은 사후에 실제로 나타나는 **실현변동성(RV)**보다 평균적으로 높게 형성됩니다.
- **실전 시사점**: 커버드콜은 본질적으로 변동성 보험을 시장에 팔아 **IV와 RV 사이의 구조적 격차(VRP)**를 현금흐름으로 수확하는 전략입니다. 따라서 평소 IV가 과도하게 눌린 저변동성 구간보다 변동성이 적정 수준 이상으로 유지되다가 안정을 찾아가는(IV 하락) 국면에서 숏 베가 이익이 극대화됩니다.

---


## 연계 리서치 (내부 참고 글)

- [커버드콜 이론 05 델타(Delta)와 감마(Gamma)의 역학: 상방 캡핑 메커니즘과 0DTE 숏 감마 리스크](/%EC%BB%A4%EB%B2%84%EB%93%9C%EC%BD%9C%20%EC%9D%B4%EB%A1%A0/2026/12/26/covered-call-theory-05-delta-and-gamma-dynamics.html)
- [커버드콜 이론 07 원금 잠식(NAV Decay)과 역복리(Reverse Compounding)의 수학: ROC 분배금 착시와 총수익(TR) 보존 조건](/%EC%BB%A4%EB%B2%84%EB%93%9C%EC%BD%9C%20%EC%9D%B4%EB%A1%A0/2026/12/30/covered-call-theory-07-nav-decay-reverse-compounding.html)


<div class="post-disclaimer">
  <strong>법적 고지 및 데이터 이용 안내</strong><br>
  <em>본 콘텐츠는 금융공학, 시장 구조, ETF 및 파생상품에 대한 객관적 연구와 정보 제공을 목적으로 작성된 교육·분석 자료이며, 자본시장과 금융투자업에 관한 법률상 특정 금융투자상품의 매수·매도를 권유하거나 개별 자문을 제공하는 행위가 아닙니다. 본문에 수록된 시세, 분배금, 수익률, 총보수 및 백테스팅 지표는 작성 시점의 공개 시장 데이터와 공시 자료를 바탕으로 산출되었으나, 외부 데이터 제공처의 집계 시차, 배당락·수정주가 반영 방식, 세율·거래비용 가정 및 산출 기준의 차이 등으로 인해 실제 수치와 일부 상이하거나 예기치 않은 오차가 포함될 수 있습니다. 중요한 의사결정에 앞서서는 한국거래소(KRX), 금융감독원 전자공시시스템(DART) 및 각 자산운용사의 공식 공시·투자설명서를 통해 최신 원천 수치를 직접 확인하시기 바랍니다. 시장 변동성에 따라 원금의 일부 또는 전액 손실이 발생할 수 있으며, 과거의 성과나 백테스팅 결과가 미래의 수익을 보장하지 않습니다. 모든 의사결정과 그에 따른 결과 및 법적 책임은 독자 본인에게 귀속됩니다.</em>
</div>
