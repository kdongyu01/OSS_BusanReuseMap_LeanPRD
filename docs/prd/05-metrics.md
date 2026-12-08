# 05. 지표

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| OSS_BusanReuseMap | 0.1 | 2026-12-09 | H1, H2, H3, H4 |

## 1. North Star Metric

- **주간 유효 잔여자재 연결 요청 수 (Weekly Qualified Reuse Inquiries)**: 지도·매칭 카드에서 자재 상세를 확인한 뒤 실제 픽업·연결 의사를 담아 문의 요청(`material_inquiry_clicked`)을 완료한 주간 건수.
- **선정 이유**: 단순 지도 조회나 가입자 수는 자원 재사용이라는 핵심 가치를 증명하지 못한다. 수요자가 자재 규격·거리·상차 조건을 확인하고 실제 연결 행동으로 이어질 때만 공급자·수요자 양쪽의 가치가 발생한다.

## 2. AARRR 지표

| ID | 단계 | 지표 | 정의(계산식) | 현재/기준값 | 목표(MVP) | 검증 가설 |
|---|---|---|---|---|---|---|
| M1 | Activation | 매칭 카드 대비 문의 클릭률 | `material_inquiry_clicked` 수 / `match_card_viewed` 수 × 100 | 0% (신규) | ≥ 35% | H1 |
| M2 | Activation | A/B `treatment` 문의 전환율 | `treatment` 군 문의 클릭 세션 / `treatment` 군 카드 조회 세션 × 100 | control 기준 30% [가정] | ≥ 45% (control 대비 +10%p↑) | H2 |
| M3 | Activation | 2분 내 자재 등록 완료율 | 120초 이내 `material_registered` 완료 건 / 등록 시작 건 × 100 | 0% (신규) | ≥ 60% | H3 |
| M4 | Retention | D14 재방문율 | 첫 등록·문의 후 14일 내 재방문 사용자 / 코호트 전체 사용자 × 100 | 0% (신규) | ≥ 30% | H3 |
| M5 | Referral | 공유 기반 초대 계수 (K-factor) | `share_card_clicked` 링크로 유입된 신규 활성 사용자 / 기존 활성 사용자 | 0 (신규) | ≥ 0.30 | H4 |
| M6 | Revenue | 유료 ESG 리포트 전환 의향 | 유료 안내 클릭 수 / 활성 공급자 수 | 0 (신규) | 측정만 | — |

> **목표치 산출 근거**: B2B/지역 매칭 초기 얼리어답터(N=10~30) 대상 Concierge·단일 기능 MVP 기준, 문제에 공감하는 타깃이라면 탐색 대비 문의 전환 35% 이상(`M1`), 강조 UI 적용 시 +10%p 이상 상승(`M2`)을 의미 있는 가치 신호로 설정했다. (출처: *Lean Analytics* 초기 마켓플레이스 활성화 기준 및 프로젝트 초기 가정 `[가정]`, 확인일: 2026-12-09)

## 3. Actionable vs Vanity

| 구분 | 지표 | 우리가 취하는 태도 및 이유 |
|---|---|---|
| **Actionable** | `M1` 문의 클릭률, `M2` A/B 전환율 차이, `M3` 2분 등록 완료율, `M4` D14 재방문율 | 가설 `H1`~`H3`의 참/거짓을 직접 판별하며, 임계값 미달 시 즉시 UI 수정 또는 Pivot(`P1`~`P3`)으로 이어진다. |
| **Vanity (제외)** | 누적 페이지뷰(PV), 누적 방문자 수 | 단순 홍보나 새로고침으로 부풀려지며, 사용자가 잔여자재 매칭에 실제 가치를 느꼈는지 알려주지 않는다. |
| **Vanity (제외)** | 누적 자재 등록 건수(만료 미제외) | 실제 문의나 연결 없이 오래된 재고가 쌓이기만 하면 오히려 수요자 이탈을 유발한다. |
| **Vanity (제외)** | GitHub Star 수 / 랜딩 체류 시간 | 개발자 관심도 지표일 뿐, 산업단지 잔여자재 매칭의 시장 적합성(PMF)과는 무관하다. |

## 4. 측정 방법과 이벤트

- **수집 도구**: MS0~MS1은 클라이언트 결정론적 이벤트 로거(로컬/JSON 내보내기) + GitHub Actions 자동 집계 스크립트(`run-lean-experiment.mjs` 패턴) + Google Forms/스프레드시트(Concierge 문의 기록). MS2부터 PostHog 무료 플랜 연동.
- **이벤트 명세** (`04-requirements.md` §3과 1:1 일치):
  - `map_marker_clicked`: 지도에서 센텀시티 자재 마커를 클릭했을 때 (`material_id`, `category`)
  - `match_card_viewed`: 조건 매칭 점수 카드가 화면에 노출·열람되었을 때 (`material_id`, `match_score`, `variant`)
  - `material_inquiry_clicked`: 수요자가 문의/연결 요청 버튼을 클릭했을 때 (`material_id`, `variant`, `distance_km`)
  - `material_registered`: 공급자가 자재 등록 폼을 제출 완료했을 때 (`category`, `duration_sec`, `has_photo`)
  - `ab_variant_assigned`: Feature Flag(`abMatchCardLayout`)로 `control`/`treatment`가 결정론적 할당되었을 때 (`variant`, `user_hash`)
  - `share_card_clicked`: 절감 효과 요약 카드 공유 버튼을 클릭했을 때 (`material_id`, `channel`)
