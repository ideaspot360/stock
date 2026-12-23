---
layout: default
title: 소개 (About Us)
permalink: /about.html
---

<article class="post-content">
  <header style="margin-bottom: 28px;">
    <h1>알파인컴 랩 (Alpha Income Lab) 소개</h1>
    <p style="color: var(--accent-color); font-weight: 600; font-size: 1.1rem; margin-top: 8px;">
      "{{ site.slogan }}"
    </p>
  </header>

  <p>
    <strong>『알파인컴 랩』(영문: Alpha Income Lab)</strong>은 막연한 추측이나 과장된 수익률 홍보 대신, 공개 시장 데이터와 백테스팅, 정통 기술적 분석 이론으로 금융 상품과 시장 구조를 검증하는 독립 금융 리서치 포털입니다.
  </p>

  <hr style="margin: 32px 0; border: none; border-top: 1px solid var(--border-color);">

  <h2>🔍 리서치 원칙 및 데이터 검증 기준</h2>
  <div style="display: flex; flex-direction: column; gap: 16px; margin: 24px 0;">
    <div style="padding: 18px 20px; border: 1px solid var(--border-color); background: var(--card-bg); border-radius: 8px;">
      <h3 style="font-size: 1.1rem; margin-bottom: 6px; color: var(--accent-color);">1. 공개 원천 데이터 기반 실측</h3>
      <p style="color: var(--text-muted); font-size: 0.92rem; margin-bottom: 0;">
        한국거래소(KRX), 금융감독원 전자공시시스템(DART), 각 자산운용사 공식 공시·투자설명서, Yahoo Finance 등 확인 가능한 공개 데이터를 기준으로 단순 보유(Price)와 분배금 재투자 총수익(TR)을 대칭 비교합니다.
      </p>
    </div>

    <div style="padding: 18px 20px; border: 1px solid var(--border-color); background: var(--card-bg); border-radius: 8px;">
      <h3 style="font-size: 1.1rem; margin-bottom: 6px; color: var(--accent-color);">2. 한계·위험·비용 가정의 투명한 고지</h3>
      <p style="color: var(--text-muted); font-size: 0.92rem; margin-bottom: 0;">
        표면 분배율만 강조하지 않고 최대낙폭(MDD), 상방 캡 비용, 원금 잠식(NAV Decay), 과세 체계, 환헤지 비용, 모형의 가정과 표본 한계를 함께 밝힙니다.
      </p>
    </div>

    <div style="padding: 18px 20px; border: 1px solid var(--border-color); background: var(--card-bg); border-radius: 8px;">
      <h3 style="font-size: 1.1rem; margin-bottom: 6px; color: var(--accent-color);">3. 독립성과 비권유 원칙</h3>
      <p style="color: var(--text-muted); font-size: 0.92rem; margin-bottom: 0;">
        특정 금융상품의 광고·협찬이나 매수·매도 권유, 개별 투자자문을 제공하지 않으며 교육·분석 목적의 정보만 발행합니다.
      </p>
    </div>
  </div>

  <hr style="margin: 32px 0; border: none; border-top: 1px solid var(--border-color);">

  <h2>📂 블로그 4대 핵심 카테고리</h2>
  <ul>
    <li><a href="{{ '/category/coveredcall-analysis/' | relative_url }}"><strong>📈 국내 커버드콜</strong></a>: 국내 상장 커버드콜 ETF 비교 및 본주 대비 토탈리턴(TR) 실측 백테스팅</li>
    <li><a href="{{ '/category/coveredcall-us/' | relative_url }}"><strong>🇺🇸 미국 커버드콜</strong></a>: 미국 상장 대표 커버드콜(JEPI·SPYI·GPIX·XYLD 등) 실측 비교 및 환율·절세 계좌 구조 분석</li>
    <li><a href="{{ '/category/coveredcall-theory/' | relative_url }}"><strong>🔬 커버드콜 이론</strong></a>: 옵션 프리미엄, 풋-콜 패리티, 만기 구조(DTE), 경로 의존성, 세후 복리 등 금융공학 원리 해설</li>
    <li><a href="{{ '/category/chart-theory/' | relative_url }}"><strong>📐 차트이론</strong></a>: 다우 이론, 추세선, 거래량 프로파일, 변동성 밴드, 앵커드 VWAP 등 검증된 기술적 분석 이론과 실측 대조</li>
  </ul>

  <hr style="margin: 32px 0; border: none; border-top: 1px solid var(--border-color);">

  <h3>📩 문의·오류 정정 및 운영 정책</h3>
  <p>
    데이터 오류 정정 요청, 산출 기준 문의 및 저작권 관련 사항은
    <a href="{{ '/contact.html' | relative_url }}" style="color: var(--link-color);">문의 및 편집 원칙</a> 페이지 또는 공식 이메일(<a href="mailto:{{ site.email }}" style="color: var(--link-color);">{{ site.email }}</a>)을 확인해 주십시오.
  </p>
  <p style="font-size: 0.9rem; color: var(--text-muted); margin-bottom: 0;">
    <a href="{{ '/terms.html' | relative_url }}" style="color: var(--link-color);">이용약관</a> &bull;
    <a href="{{ '/privacy.html' | relative_url }}" style="color: var(--link-color);">개인정보처리방침</a>
  </p>
</article>
