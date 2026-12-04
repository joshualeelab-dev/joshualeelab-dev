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

## Principles · 원칙

**01 &nbsp; Start with the business case.**<br>
Every engagement is tied to a measurable business outcome before scope is defined.<br>
비즈니스 케이스에서 출발한다. 모든 과제는 측정 가능한 사업 성과와 연결한 뒤에 범위를 정한다.

**02 &nbsp; Define success before design.**<br>
KPIs, baselines and targets are agreed at kickoff, not after launch.<br>
성공 기준을 설계보다 먼저 정한다. KPI·기준값·목표는 출시 후가 아니라 착수 시점에 합의한다.

**03 &nbsp; Test the riskiest assumption first.**<br>
We validate the hypothesis that could sink the project before committing budget to it.<br>
가장 위험한 가정부터 검증한다. 프로젝트를 무너뜨릴 수 있는 가설은 예산을 투입하기 전에 확인한다.

**04 &nbsp; Technical due diligence before any estimate.**<br>
Feasibility, integration points and data quality are assessed before a timeline or cost is quoted.<br>
견적 전에 기술 실사를 한다. 일정과 비용을 제시하기 전에 실현 가능성·연동 지점·데이터 품질을 평가한다.

**05 &nbsp; Scope is managed through phase gates.**<br>
Each phase has explicit entry and exit criteria, signed off by client and engineering.<br>
범위는 단계별 게이트로 관리한다. 각 단계의 진입·완료 기준을 명시하고 고객사와 개발팀이 함께 승인한다.

**06 &nbsp; Build, buy or integrate — decided on evidence.**<br>
Each component is evaluated on cost, speed and control, never chosen by default.<br>
직접 개발·도입·연동은 근거로 결정한다. 각 구성 요소를 비용·속도·통제권 기준으로 평가하며, 관행으로 정하지 않는다.

**07 &nbsp; Judge on total cost of ownership.**<br>
Run cost, API and token spend, and maintenance are weighed alongside build cost.<br>
총소유비용(TCO)으로 판단한다. 구축비뿐 아니라 운영비, API·토큰 비용, 유지보수 비용까지 함께 따진다.

**08 &nbsp; Risks are logged, owned and mitigated from day one.**<br>
A live risk register assigns an owner and a response to every material risk.<br>
리스크는 첫날부터 기록하고, 책임자를 정하고, 대응한다. 모든 주요 리스크에 담당자와 대응안을 지정해 관리한다.

**09 &nbsp; Data migration with zero tolerance for loss.**<br>
Error cases are defined in advance and every transfer is verified with reconciliation checks.<br>
데이터 손실 없는 마이그레이션을 원칙으로 한다. 오류 케이스를 사전에 정의하고, 모든 이관은 정합성 대조로 검증한다.

**10 &nbsp; Leave the client stronger than we found them.**<br>
Decision logs, documentation and knowledge transfer stay with the client after we leave.<br>
떠난 뒤에도 고객이 스스로 운영할 수 있게 한다. 의사결정 기록·문서·노하우는 고객에게 남긴다.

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
