---
layout: post
title: "[커버드콜 이론 25] 분배금의 변동계수(CV)와 현금흐름 예측력: 고정 ATM vs ELN 액티브 vs 동적 비중 3년 실측"
date: 2027-02-04 18:16:34 +0900
category: "커버드콜 이론"
tags: ["커버드콜이론", "분배금", "변동계수", "XYLD", "QYLD", "RYLD", "JEPI", "JEPQ", "GPIX", "GPIQ"]
author: "알파인컴 랩 리서치팀"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/XYLD/"
  - "https://finance.yahoo.com/quote/QYLD/"
  - "https://finance.yahoo.com/quote/RYLD/"
  - "https://finance.yahoo.com/quote/JEPI/"
  - "https://finance.yahoo.com/quote/JEPQ/"
  - "https://finance.yahoo.com/quote/GPIX/"
  - "https://finance.yahoo.com/quote/GPIQ/"
  - "https://finance.yahoo.com/quote/%5EVIX/"
description: "커버드콜 ETF 7종(XYLD·QYLD·RYLD·JEPI·JEPQ·GPIX·GPIQ)의 3년 월별 현금 분배금을 전수 분석해 달러/원화 환산 변동계수(CV), 최고·최저 진폭, 전월 VIX 상관계수 및 15% 배당세 드래그를 비교합니다."
image: "/assets/img/posts/covered_call_theory_25_payout_cv_usd_krw.png"
---

월배당 커버드콜 ETF를 은퇴 생활비나 정기 현금흐름 용도로 편입할 때 많은 투자자가 <strong>평균 연 분배율(<code>YoC</code>)</strong>만 확인합니다. 하지만 지난 3년간(`2024-01 ~ 2026-12`) 실제로 지급된 월별 주당 현금 분배금을 전수 집계해 보면, 같은 `S&P 500`·`Nasdaq-100` 기반이라도 <strong>'이번 달 월급'이 흔들리는 폭(<code>CV</code>)은 <code>GPIX</code>(<code>6.9%</code>) 대비 <code>XYLD</code>(<code>39.2%</code>)가 <code>5.7배</code></strong>(`RYLD` `4.8%` 대비 `8.2배`)까지 벌어졌습니다.

`XYLD`는 3년간 최저 <code>$0.276</code>에서 최고 <code>$1.190</code>(연말 특별 분배 포함)까지 <strong><code>4.31배</code></strong> 출렁이며 달러 기준 변동계수(`CV`)가 <strong><code>39.2%</code></strong>(원화 환산 <strong><code>41.9%</code></strong>)에 달했습니다. 반면 같은 `S&P 500` 기반 동적 비중형 `GPIX`는 최저 <code>$0.316</code>에서 최고 <code>$0.397</code>로 <strong><code>1.26배</code></strong> 안에서 안정적으로 움직이며 `CV`가 <strong><code>6.9%</code></strong>(원화 환산 <strong><code>9.0%</code></strong>)에 불과했고, 3년 총수익률(`TR`)도 <strong><code>+56.04%</code></strong>로 `XYLD`(`+40.46%`)를 크게 앞섰습니다.

> 출처: `yfinance` 일봉 배당수정·비수정 종가 및 월별 주당 현금 분배금(`2024-01 ~ 2026-12`, 가격 기간 `2023-12-28 ~ 2026-12-29` `753거래일`), `CBOE ^VIX`(평균 `17.76`, 최저 `11.86`, 최고 `52.33`), `KRW=X` 원·달러 환율(`1,294.8 ~ 1,330.5`, 범위 `1,277.8 ~ 1,554.5`). 환전·매매수수료 제외 세전 USD 기준이며, 원화 환산 `CV`는 월말 환율을 적용해 산출했습니다.

---

## 1. 월분배금 예측력을 재는 핵심 지표: 변동계수(CV)

주당 분배금의 단순 표준편차(`σ`)는 주가가 높은 ETF(`JEPQ`, 평균 <code>$0.546</code>)와 낮은 ETF(`RYLD`, 평균 <code>$0.157</code>)를 공정하게 비교하기 어렵습니다. 그래서 평균 대비 상대적인 흔들림을 재는 <strong>변동계수(Coefficient of Variation, <code>CV</code>)</strong>를 사용합니다.

$$\text{CV} = \frac{\sigma_{\text{월분배금}}}{\mu_{\text{월분배금}}} \times 100\%$$

- <strong><code>CV</code>가 <code>10%</code> 미만</strong>: 월간 현금흐름이 예측 가능해 생활비 예산 편성에 유리한 유형.
- <strong><code>CV</code>가 <code>25%</code> 이상</strong>: 연말 특별 분배나 급격한 `VIX` 변동에 따라 월 실수령액이 크게 뛰고 줄어드는 유형.

여기에 원화 투자자에게는 달러 분배금 자체의 변동성뿐 아니라 **원·달러 환율 변동성**이 추가로 얹힙니다.

---

## 2. 7종 커버드콜 ETF 월분배금 CV·진폭·VIX 상관성 실측

![커버드콜 월분배금 변동계수(CV) 및 최고·최저 진폭·VIX 상관계수](/assets/img/posts/covered_call_theory_25_payout_cv_usd_krw.png)

아래 표는 `100% ATM` 3종(`XYLD`·`QYLD`·`RYLD`), `ELN` 액티브 2종(`JEPI`·`JEPQ`), 동적 비중 2종(`GPIX`·`GPIQ`)의 최근 3년 월별 현금 분배금 실측 요약입니다.

| 티커 (유형) | 집계 월수 | 월 평균 | 최저 ~ 최고 | 최고/최저 배수 | <strong>USD CV</strong> | <strong>KRW CV</strong> (환율 가산) | 전월 VIX 상관 | 3년 TR | 순수 주가 | 최근 12M YoC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **XYLD** (100% ATM) | `36` | <code>$0.372</code> | <code>$0.276</code> ~ <code>$1.190</code> | <strong><code>4.31×</code></strong> | <strong><code>39.2%</code></strong> | <strong><code>41.9%</code></strong> (`+2.7%p`) | `+0.06` | `+40.46%` | `+0.81%` | `10.75%` |
| **QYLD** (100% ATM) | `36` | <code>$0.179</code> | <code>$0.159</code> ~ <code>$0.339</code> | `2.13×` | `15.9%` | `17.8%` (`+2.0%p`) | `-0.12` | `+42.00%` | `-1.61%` | `12.42%` |
| **RYLD** (100% ATM) | `36` | <code>$0.157</code> | <code>$0.143</code> ~ <code>$0.168</code> | <strong><code>1.17×</code></strong> | <strong><code>4.8%</code></strong> | <strong><code>6.4%</code></strong> (`+1.6%p`) | <strong><code>-0.45</code></strong> | `+30.48%` | <strong><code>-9.05%</code></strong> | `12.10%` |
| **JEPI** (ELN 액티브) | `33*` | <code>$0.397</code> | <code>$0.289</code> ~ <code>$0.798</code> | `2.76×` | `29.0%` | `30.9%` (`+1.8%p`) | <strong><code>+0.33</code></strong> | `+30.66%` | `+3.91%` | `8.06%` |
| **JEPQ** (ELN 액티브) | `33*` | <code>$0.546</code> | <code>$0.342</code> ~ <code>$1.129</code> | `3.30×` | `28.7%` | `30.1%` (`+1.4%p`) | <strong><code>+0.31</code></strong> | `+53.47%` | `+11.22%` | <strong><code>12.66%</code></strong> |
| **GPIX** (동적 비중) | `35*` | <code>$0.358</code> | <code>$0.316</code> ~ <code>$0.397</code> | `1.26×` | `6.9%` | `9.0%` (`+2.1%p`) | `-0.03` | `+56.04%` | <strong><code>+21.73%</code></strong> | `8.60%` |
| **GPIQ** (동적 비중) | `35*` | <code>$0.441</code> | <code>$0.386</code> ~ <code>$0.519</code> | `1.34×` | `8.5%` | `10.6%` (`+2.1%p`) | `-0.10` | <strong><code>+62.79%</code></strong> | `+19.76%` | `10.90%` |

*※ 표 주석: `JEPI`·`JEPQ`(`33개월`)와 `GPIX`·`GPIQ`(`35개월`)는 데이터 제공처(`yfinance`) 배당 이력상 일부 월말 집계 누락·연초 통합 반영에 따른 실제 집계 월수입니다. 비수정 시작/종료 종가는 `XYLD` <code>$39.50</code>→<code>$39.82</code>, `QYLD` <code>$17.37</code>→<code>$17.09</code>, `RYLD` <code>$16.80</code>→<code>$15.28</code>, `JEPI` <code>$54.98</code>→<code>$57.13</code>, `JEPQ` <code>$49.98</code>→<code>$55.59</code>, `GPIX` <code>$43.99</code>→<code>$53.54</code>, `GPIQ` <code>$44.02</code>→<code>$52.72</code>입니다. 환율 가산(`+pp`) 수치는 반올림 전 원본 `CV` 차이를 기준으로 표기했습니다.*

---

## 3. 월별 궤적 해부: 연말 스파이크와 '안정적 우상향'의 차이

![전략별 월간 현금흐름(월급) 흔들림 궤적 비교](/assets/img/posts/covered_call_theory_25_payout_timeline_norm.png)

각 종목의 3년 평균 월분배금을 `100`으로 놓고 나란히 그려 보면, 숫자 뒤에 숨은 **구조적 차이 3가지**가 즉시 보입니다.

1. <strong><code>XYLD</code>·<code>QYLD</code>·<code>JEPI</code>·<code>JEPQ</code>의 급등락은 연말 분배와 VIX 연동에서 나왔다</strong>: 붉은색(`XYLD`, `QYLD`)과 노란색(`JEPI`, `JEPQ`) 선이 `2025년 초`와 `2026년 초`에 `190 ~ 320`까지 솟구친 것은 연말·연초 누적 자본차익 및 옵션 수익이 몰려 지급된 결과입니다. 특히 `ELN` 액티브형인 `JEPI`(`+0.33`)와 `JEPQ`(`+0.31`)는 전월 평균 `VIX`와 뚜렷한 양(+)의 상관관계를 보였습니다. 즉 **평온한 상승장에서는 월급이 줄어들고, 시장이 불안할 때 월급이 뛰는 구조**입니다.
2. <strong><code>RYLD</code>의 낮은 CV(<code>4.8%</code>)는 '성장'이 아니라 'NAV 하락에 따른 상한 제약'이었다</strong>: `RYLD`는 최저~최고 진폭이 `1.17×`로 7종 중 가장 좁았지만, 전월 `VIX`와 오히려 <strong><code>-0.45</code> 음(-)의 상관관계</strong>를 보였습니다. 순수 주가가 3년간 <strong><code>-9.05%</code></strong> 하락하고 총수익률도 `+30.48%`에 그친 점을 고려하면, `1%` 월간 분배율 상한 구조 아래 변동성 급등기 주가 하락이 오히려 분배금의 발목을 잡았다는 해석이 타당합니다.
3. <strong>동적 비중형(<code>GPIX</code>·<code>GPIQ</code>)은 낮은 CV와 높은 총수익률을 동시에 달성했다</strong>: `GPIX`(`CV 6.9%`, `TR +56.04%`, 순수 주가 `+21.73%`)와 `GPIQ`(`CV 8.5%`, `TR +62.79%`, 순수 주가 `+19.76%`)는 궤적이 `90 ~ 118` 대역 안에서 완만하게 우상향했습니다. 매달 비슷한 현금흐름을 원하면서 주가 잠식도 피하려는 투자자에게 가장 유리한 위험·인컴 조합을 실증했습니다.

---

## 4. 한국 투자자 관점: 원·달러 환율(`USD/KRW`)과 15% 배당세·절세계좌

한국 거주 투자자가 미국 상장 커버드콜을 매월 현금흐름 목적으로 보유할 때는 **달러 분배금의 흔들림에 환율과 세금 변수까지 더해** 실제 체감 월급을 계산해야 합니다.

### ① 원·달러 환율(`USD/KRW`) `100%` 환노출이 만드는 '추가 월급 변동성'

위 7종 ETF는 모두 달러(USD) 자산으로 원화 투자자에게 <strong><code>100%</code> 환노출(Unhedged)</strong> 상태입니다. 분석 기간 원·달러 환율이 최저 `1,277.8원`에서 최고 `1,554.5원`까지 오르내리면서, **7종 전 종목의 원화 환산 `CV`가 달러 기준보다 <code>+1.4%p ~ +2.7%p</code> 더 높아졌습니다.** 글로벌 위기 국면에서 달러가 강세로 돌아서면 원화 환산 주가 하락을 완화하는 <strong>환쿠션(FX Cushion)</strong>이 작동하고, `JEPI`·`JEPQ`처럼 `VIX`와 양의 상관을 가진 상품은 환율 상승과 분배금 증가가 겹치는 효과를 낼 수 있습니다. 반대로 미국 금리 인하 등으로 달러 약세가 진행되면 달러 분배금이 일정해도 원화로 바꾼 생활비 실수령액이 줄어드는 **환차손** 위험이 커집니다.

### ② 해외 직투 일반계좌(`15%` 원천징수) vs 절세계좌(`ISA`·연금저축·`IRP`)

- **해외 직투 일반계좌**: 미국 현지 배당 원천징수세 <strong><code>15%</code></strong>는 매달 지급되는 분배금 총액에 곧바로 부과됩니다. 최근 12개월 `YoC` 기준 연간 세금 드래그는 `JEPQ` <strong><code>1.90%p</code></strong>, `QYLD` `1.86%p`, `RYLD` `1.82%p`, `GPIQ` `1.64%p`, `XYLD` `1.61%p`, `GPIX` `1.29%p`, `JEPI` `1.21%p` 수준입니다. 특히 `XYLD`·`JEPQ`처럼 연말에 분배금이 한꺼번에 튀는 해에는 연간 금융소득 `2,000만 원` 초과 여부에 따라 금융소득종합과세 및 건강보험료 부담이 예상보다 갑자기 커질 수 있습니다. 매매차익에는 연간 <strong><code>250만 원</code> 기본공제 후 <code>22%</code> 양도소득세</strong>가 별도로 적용됩니다.
- **절세계좌(`ISA`·연금저축·`IRP`) 내 국내 상장 동종 ETF**: 미국 상장 ETF는 `ISA`·연금계좌에 직접 편입할 수 없으므로 국내 상장 동종 커버드콜 ETF로 대체 운용해야 합니다. `ISA`(일반형 `200만 원`, 서민형 `400만 원` 비과세 후 `9.9%` 분리과세)나 연금저축·`IRP`(과세이연 후 수령 시 `3.3% ~ 5.5%` 연금소득세)를 활용하면 원천징수 드래그와 종합과세 급변 위험을 함께 낮출 수 있습니다. 또한 해외 직투 분배금을 생활비로 쓸 때에는 매월 즉시 전액 환전하기보다 **분기·반기 단위로 분할 환전**하거나 달러 `MMF`·단기채를 버퍼로 두어 환전 스프레드와 환율 변동성 충격을 완충하는 전략이 현실적입니다.

---

## 5. 현금흐름 안정성을 높이는 실전 3원칙

1. <strong>'평균 분배율' 옆에 반드시 'CV(변동계수)'를 나란히 적으라</strong>: `XYLD`(`10.75%`)와 `GPIQ`(`10.90%`)는 연 분배율이 거의 같지만, 달러 `CV`는 <strong><code>39.2%</code> vs <code>8.5%</code></strong>로 `4.6배` 차이 납니다. 생활비 계획은 평균이 아니라 '최저 월 기준'으로 세워야 흔들리지 않습니다.
2. **연말 특별 분배 스파이크를 경상 월급으로 착각하지 마라**: `XYLD`(최고 <code>$1.190</code>)나 `JEPQ`(최고 <code>$1.129</code>)의 고점 지급액은 일시적 성격이 강합니다. 예산 편성 시에는 `12개월` 평균이 아닌 <strong>중앙값(Median)이나 하위 <code>25%</code> 월분배금</strong>을 기준선으로 잡는 편이 안전합니다.
3. **고정 `100% ATM`보다 동적 비중형(<code>GPIX</code>·<code>GPIQ</code>)의 총수익·예측력 균형을 점검하라**: 이번 3년 실측에서 `GPIX`와 `GPIQ`는 낮은 `CV`(`6.9% ~ 8.5%`), 양호한 순수 주가 상승(`+19.76% ~ +21.73%`), 최상위권 총수익률(`+56.04% ~ +62.79%`)을 동시에 입증했습니다.

---

## 연계 리서치 (내부 참고 글)

- [커버드콜 이론 22 커버드콜 ETF vs 자가배당(SPY+초단기국채 SGOV): 선형 위험 축소와 비선형 옵션 손익 실측 비교](/%EC%BB%A4%EB%B2%84%EB%93%9C%EC%BD%9C%20%EC%9D%B4%EB%A1%A0/2027/01/29/covered-call-theory-22-blend-spy-sgov-vs-covered-calls.html)
- [커버드콜 이론 23 기초자산 변동성과 VRP의 양날의 검: 채권(TLTW)·지수(RYLD·XYLD·QYLD)·단일종목(NVDY·TSLY) 8쌍 실측 비교](/%EC%BB%A4%EB%B2%84%EB%93%9C%EC%BD%9C%20%EC%9D%B4%EB%A1%A0/2027/01/31/covered-call-theory-23-volatility-ladder-alpha-mdd.html)
- [커버드콜 이론 24 인컴 전략 3파전: 커버드콜(XYLD·GPIX·JEPI) vs 배당성장(SCHD·VIG) vs 고배당(HDV) 3년 실측 비교](/%EC%BB%A4%EB%B2%84%EB%93%9C%EC%BD%9C%20%EC%9D%B4%EB%A1%A0/2027/02/02/covered-call-theory-24-cc-vs-dividend-growth-vs-high-yield.html)

<div class="post-disclaimer">
  <strong>법적 고지 및 데이터 이용 안내</strong><br>
  <em>본 콘텐츠는 금융공학, 시장 구조, ETF 및 파생상품에 대한 객관적 연구와 정보 제공을 목적으로 작성된 교육·분석 자료이며, 자본시장과 금융투자업에 관한 법률상 특정 금융투자상품의 매수·매도를 권유하거나 개별 자문을 제공하는 행위가 아닙니다. 본문에 수록된 시세, 분배금, 수익률, 총보수 및 백테스팅 지표는 작성 시점의 공개 시장 데이터와 공시 자료를 바탕으로 산출되었으나, 외부 데이터 제공처의 집계 시차, 배당락·수정주가 반영 방식, 세율·거래비용 가정 및 산출 기준의 차이 등으로 인해 실제 수치와 일부 상이하거나 예기치 않은 오차가 포함될 수 있습니다. 중요한 의사결정에 앞서서는 한국거래소(KRX), 금융감독원 전자공시시스템(DART) 및 각 자산운용사의 공식 공시·투자설명서를 통해 최신 원천 수치를 직접 확인하시기 바랍니다. 시장 변동성에 따라 원금의 일부 또는 전액 손실이 발생할 수 있으며, 과거의 성과나 백테스팅 결과가 미래의 수익을 보장하지 않습니다. 모든 의사결정과 그에 따른 결과 및 법적 책임은 독자 본인에게 귀속됩니다.</em>
</div>
