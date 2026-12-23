# 스마트 투자 계산기 모음

금·은·백금 시세, 미국 배당주 세후 수령액, 주식 물타기 평단가를 브라우저에서 바로 계산해 보는 무료 웹 계산기 4종입니다.
모든 계산은 방문자의 브라우저 안에서만 실행되며, 입력값을 서버로 보내지 않습니다. 외부 라이브러리·추적 스크립트 없이 정적 HTML로만 동작합니다.

**바로 가기:** https://nomalio.github.io/harin-invest-calc/

## 계산기 목록

| 계산기 | 설명 | 링크 |
| --- | --- | --- |
| 🥇 금 1돈·KRX 괴리율 계산기 | 국제 금 시세·환율로 금 1돈(3.75g) 환산가와 KRX 금현물 대비 괴리율(김치프리미엄) 계산 | [gold.html](https://nomalio.github.io/harin-invest-calc/gold.html) |
| 💵 미국 배당주 세후 실수령액 계산기 | 투자금·배당수익률·환율과 배당소득세 15%를 반영한 세후 수령액 계산 | [dividend.html](https://nomalio.github.io/harin-invest-calc/dividend.html) |
| 📉 주식 물타기·평단가 계산기 | 보유 수량·평단가와 추가 매수 가격·수량으로 새 평단가와 본전 수익률 계산 | [average-down.html](https://nomalio.github.io/harin-invest-calc/average-down.html) |
| 🥈 은·백금 1돈 시세 계산기 | 은(Ag)·백금(Pt) 살 때·팔 때 시세로 1돈·g 단위 차액 비교 | [silver.html](https://nomalio.github.io/harin-invest-calc/silver.html) |

- 개인정보처리방침: [privacy.html](https://nomalio.github.io/harin-invest-calc/privacy.html)
- 사이트맵: https://nomalio.github.io/harin-invest-calc/sitemap.xml

## 파일 구성

- `index.html` — 계산기 4종 메인 허브
- `gold.html`, `dividend.html`, `average-down.html`, `silver.html` — 각 계산기
- `privacy.html` — 개인정보처리방침
- `robots.txt`, `sitemap.xml` — 검색엔진 수집용

## 배포

GitHub Pages (`main` 브랜치 루트)로 자동 배포됩니다.

> 계산 결과는 참고용이며 투자 권유가 아닙니다. 실제 거래 전 시세와 세금은 증권사·금 거래처 등 공식 자료로 확인하세요.
