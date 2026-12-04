<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="APEX &amp; Co. — Strategy &amp; Engineering" width="100%">
  </picture>
</p>

<p align="center">
  <b>Designing and connecting the space between technology and strategy.</b><br>
  기술과 기획, 그 사이를 설계하고 연결합니다.
</p>

<br>

A developer turned product manager. I verify technical feasibility before it reaches engineers, map the whole flow before anything is built, and design and build it myself when that is the faster path.

개발자 출신 PM입니다. 기술 타당성은 개발팀에 넘기기 전에 직접 검증하고, 개발 착수 전에 전체 흐름을 설계하며, 그게 더 빠르면 직접 설계하고 개발합니다.

<br>

## How I Work · 일하는 방식

**Verify the technology, not just the spec**<br>
I check APIs, data flows and DB structures first-hand, and push back on unrealistic requirements with technical evidence.<br>
기획서만이 아니라 기술을 검증합니다. API·데이터 흐름·DB 구조를 직접 확인하고, 무리한 요구사항은 기술 근거로 조정합니다.

**Design the whole flow up front**<br>
Flowcharts are agreed with clients and engineers before development starts, so requirements don't flip after the build.<br>
개발 전에 전체 흐름을 설계합니다. 플로우차트로 고객사와 개발팀의 합의를 먼저 받아, 개발 후 요구사항 번복을 막습니다.

**Start from the problem**<br>
Every feature — even a single button — has to answer why it is needed.<br>
기능이 아니라 문제 정의에서 시작합니다. 버튼 하나도 '왜 필요한가'부터 검증합니다.

**Build it when it's faster**<br>
Where a part needs deep domain understanding, I design and code it myself.<br>
더 빠르면 직접 만듭니다. 도메인 이해가 깊이 필요한 부분은 직접 설계하고 개발합니다.

<br>

## Selected Work · 주요 프로젝트

### Adplorer
**GPT-4 marketing automation platform** · PM, from planning to launch<br>
GPT-4 기반 AI 마케팅 자동화 플랫폼 · PM, 기획부터 출시까지

Keyword → search volume, CPC and SERP data → persona → ad copy and strategy → output formatted for Instagram, Google and YouTube.<br>
키워드 → 검색량·CPC·SERP 수집 → 페르소나 생성 → 광고 카피·전략 도출 → 인스타그램·구글·유튜브 규격으로 자동 변환

- **Problem** — Feeding full DataForSEO API responses into GPT overflowed the context window.<br>
  **문제** — DataForSEO API 응답 전체를 GPT에 넣으면 컨텍스트 윈도우를 초과했습니다.
- **Decision** — Store responses in a DB first, parse out only the meaningful fields, and set a short-key JSON convention.<br>
  **결정** — API 응답을 DB에 1차 저장하고, 유의미한 데이터만 추출하는 파싱 로직과 JSON 키 단축 규약을 설계했습니다.
- **Result** — Lower token usage, faster processing, and fewer paid API calls for repeat keywords.<br>
  **결과** — 토큰 사용량 절감, 처리 속도 향상, 동일 키워드 재조회 시 API 비용 절감.

### MUJI
**Official online store renewal** · PM<br>
무인양품 공식몰 리뉴얼 · PM

- Screened technically unrealistic client requests at the PM level before they reached engineering.<br>
  고객사의 기술적으로 무리한 요구사항을 개발팀에 넘기기 전 PM 선에서 판단해 차단했습니다.
- Tested backend APIs in Postman against DB values before handing them to frontend.<br>
  백엔드 API를 프론트엔드 인계 전 Postman으로 직접 호출하고 DB 값과 대조해 검증했습니다.
- Made flowchart sign-off by client and engineers mandatory before development, preventing rework.<br>
  개발 착수 전 플로우차트 합의를 필수 절차로 운영해 요구사항 번복으로 인한 재개발을 막았습니다.
- Took part in payment, order and in-store stock API design, and validated the migration of point and CRM data managed by MUJI Japan.<br>
  결제·주문·오프라인 재고 조회 API 설계에 참여하고, 일본 본사 관리 포인트·CRM 데이터 마이그레이션의 정합성을 검증했습니다.

### Arc'teryx · Black Yak · Patagonia
**WMS & CRM system renewal** · Backend<br>
WMS·CRM 시스템 리뉴얼 · 백엔드

- Migrated legacy data — tens of thousands of members and hundreds of thousands of logistics records — to a new WMS.<br>
  레거시 시스템을 신규 WMS로 전환하며 회원 수만 명, 물류 데이터 수십만 건을 마이그레이션했습니다.
- API design and integration, data-integrity checks with defined error cases, and query tuning.<br>
  API 설계·연동, 오류 케이스 정의를 통한 데이터 정합성 검증, 쿼리 튜닝을 수행했습니다.

### Commerce SI Solution
**In-house e-commerce platform** · Planning, design, development<br>
자체 이커머스 SI 솔루션 · 기획, 설계, 개발

- Built a platform covering sign-up, products, orders, shipping and reviews, with admin settings reflected on the storefront in real time.<br>
  회원가입·상품·주문·배송·리뷰를 아우르고, 관리자 설정이 프론트에 실시간 반영되는 솔루션을 기획하고 개발했습니다.
- Solved an option-structure mismatch with an external review service by building a batch that parses nested product options and converts them in bulk.<br>
  외부 리뷰 솔루션과의 상품 옵션 구조 불일치를, 옵션을 자동 파싱·변환해 일괄 전송하는 배치로 해결했습니다.

<br>

## Background · 소속

**Researcher** — AI Performance Center, Graduate School of Management of Technology, Sogang University<br>
서강대학교 기술경영전문대학원 AI Performance Center 연구원

<br>

<p align="center">
  <a href="mailto:joshualeelab@gmail.com">joshualeelab@gmail.com</a>
</p>
