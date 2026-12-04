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

Product manager with a backend engineering background. I work at the boundary between product requirements and system design — translating business needs into API contracts, data models and delivery plans, and validating them against the actual system before development begins.

백엔드 개발 경력을 갖춘 PM입니다. 제품 요구사항과 시스템 설계의 경계에서 일하며, 비즈니스 요구를 API 명세·데이터 모델·개발 계획으로 구체화하고, 개발 착수 전에 실제 시스템을 기준으로 검증합니다.

<br>

## Approach · 일하는 방식

**Requirements validated against the system**<br>
Before a requirement reaches engineering, I check it against existing APIs, data flows and schema constraints. Requests that conflict with the system are renegotiated on technical grounds rather than passed downstream.<br>
요구사항은 개발팀에 전달하기 전에 기존 API·데이터 흐름·스키마 제약과 대조해 검증합니다. 시스템과 충돌하는 요구는 그대로 넘기지 않고, 기술적 근거를 바탕으로 재조율합니다.

**Flow-first specification**<br>
User flows and system flows are defined as flowcharts and signed off by both client and engineering before implementation. Scope is fixed early, which reduces rework from late requirement changes.<br>
사용자 흐름과 시스템 흐름을 플로우차트로 정의하고, 구현 전에 고객사와 개발팀 양측의 합의를 받습니다. 범위를 초기에 확정해 후반부 요구사항 변경으로 인한 재작업을 줄입니다.

**Interface and data verification**<br>
APIs are called directly and cross-checked against database values before frontend handoff. Data migrations are verified with predefined error cases and reconciliation checks.<br>
API는 프론트엔드 인계 전에 직접 호출해 DB 값과 대조 검증합니다. 데이터 마이그레이션은 오류 케이스를 사전에 정의하고 정합성 대조로 검증합니다.

**Constraint-aware LLM integration**<br>
For LLM-based features, the data path is designed around model limits — upstream data is pre-processed and cached, payloads are reduced to fit the context window, and token and API costs are kept under control.<br>
LLM 기반 기능은 모델의 제약을 기준으로 데이터 경로를 설계합니다. 외부 데이터를 사전 가공·캐싱하고, 컨텍스트 윈도우에 맞게 입력을 줄이며, 토큰과 API 비용을 관리합니다.

**Hands-on where domain depth matters**<br>
When a component depends on complex domain logic, I take its design and implementation end to end rather than handing over a specification.<br>
복잡한 도메인 로직이 필요한 구간은 명세만 넘기지 않고, 설계부터 구현까지 직접 맡아 끝까지 책임집니다.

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
