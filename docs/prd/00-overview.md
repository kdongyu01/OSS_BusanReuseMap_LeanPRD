# 00. 제품 개요

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| OSS_BusanReuseMap | 0.2 | 2026-12-09 | H1, H2, H3, H4 |

> **적용된 초기 가정 (`[가정]`)**: 시범 지역은 부산 센텀시티 일반산업단지 1개소, 팀은 1인 개발(PM 0.4 + 풀스택 0.6 FTE), 월 예산 \$0, 기간 8주(MS0~MS3 각 2주), MS0~MS1은 공개·합성 데이터(화면 명시)로 수요자 의향을 먼저 검증한다.

## 1. 한 줄 정의

**부산 센텀시티 인근 소규모 제조·공방·메이커 수요자**가 **소량 자재 조달 비용과 주변 잔여자재 정보 부족**을 겪을 때 **OSS_BusanReuseMap**으로 **지도와 조건 기반 매칭 점수를 통해 근거리 잔여자재를 1분 안에 탐색하고 즉시 연결 요청**을 얻는다.

## 2. 비전과 현재 단계

- **비전**: 산업단지에서 폐기되던 잔여자재를 근거리 수요자와 연결해 폐기 비용과 탄소 배출을 줄이는 오픈소스 지역 자원 순환 지도.
- **현재 단계**: `v0.2` — Cycle 1(`E1`, 시뮬레이션 `M1`=40.0%) 잠정 Persevere 반영 완료. 사진·상차 배지를 추가한 MS1(`E2` A/B 실험) 및 잠재 수요자 5명+ 실측 검증 준비 중.

## 3. Lean Canvas 요약

| 항목 | 요약 | 상세 |
|---|---|---|
| **문제** | 산단 잔여자재는 폐기비로 소각되고, 인근 소량 수요자는 비싼 소매가·배송비로 구매 | [01-problem-and-hypotheses.md](01-problem-and-hypotheses.md) |
| **고객 세그먼트** | 1순위: 센텀시티 인근 소규모 공방·메이커·캡스톤 팀 / 2순위: 입주기업 현장·ESG 담당자 | [02-target-customer.md](02-target-customer.md) |
| **고유 가치 제안** | 센텀시티 한정 초협소화 지도 + 조건 기반 매칭 점수 + 비로그인 1클릭 Concierge 연결 | [03-solution-and-mvp.md](03-solution-and-mvp.md) |
| **솔루션** | Single-feature 지도/매칭 카드 + Wizard of Oz 정적 GeoJSON + Concierge 문의 폼 | [03-solution-and-mvp.md](03-solution-and-mvp.md) |
| **채널** | 대학 공과대·메이커스페이스 단톡방, 해운대·센텀 공방 방문/DM, 산단 관리사무소 네트워크 | [02-target-customer.md](02-target-customer.md) |
| **수익 흐름** | MS0~MS3 무료 운영(검증 우선), 추후 B2B ESG 절감 리포트 구독(`M6` 측정만 / `P4`) | [05-metrics.md](05-metrics.md), [10-risks-and-pivot.md](10-risks-and-pivot.md) |
| **비용 구조** | 월 \$0 목표 (GitHub Pages·OpenFreeMap·Supabase/PostHog 무료 티어), MS2 UX 외주 조건부 투입 | [07-team.md](07-team.md), [08-tech-stack.md](08-tech-stack.md) |
| **핵심 지표** | NSM: 주간 유효 문의 수 / `M1` 문의 클릭률 ≥ 35%, `M2` A/B 전환율 ≥ 45%, `M3` ≥ 60%, `M4` ≥ 30%, `M5` ≥ 0.30 | [05-metrics.md](05-metrics.md) |
| **경쟁 우위** | 센텀시티 산업단지 특화 규격·상차 메타데이터와 오픈소스 기반 투명한 매칭·실험 파이프라인 | [08-tech-stack.md](08-tech-stack.md) |

## 4. 문서 맵

| # | 파일 | 역할 |
|---|---|---|
| 00 | [00-overview.md](00-overview.md) | 제품 한 줄 정의, 비전, Lean Canvas 요약, 전체 문서 맵 |
| 01 | [01-problem-and-hypotheses.md](01-problem-and-hypotheses.md) | 문제 정의, 현재 대안, 가치·성장 가설(`H1`~`H4`) 및 리스크 순위 |
| 02 | [02-target-customer.md](02-target-customer.md) | 고객 세그먼트, 수요자·공급자 페르소나, 첫 10명 확보 채널 |
| 03 | [03-solution-and-mvp.md](03-solution-and-mvp.md) | 솔루션 개요, 하이브리드 MVP 유형, In/Out 범위, 숫자 성공 기준 |
| 04 | [04-requirements.md](04-requirements.md) | MVP 사용자 스토리, 기능/비기능 요구사항, 이벤트 명세, MoSCoW |
| 05 | [05-metrics.md](05-metrics.md) | North Star Metric, AARRR 지표(`M1`~`M6`), Actionable vs Vanity, 이벤트 |
| 06 | [06-experiment-plan.md](06-experiment-plan.md) | 가설별 실험(`E1`~`E4`) Build/Measure/Learn, 통과/실패 임계값, 샘플 |
| 07 | [07-team.md](07-team.md) | 1인+도구+외주 역할 분해, FTE, 마일스톤별 팀 성장, 의사결정 규칙 |
| 08 | [08-tech-stack.md](08-tech-stack.md) | 아키텍처, 7계층 6열 스택 표(가격 출처), ADR-001, Feature Flag, 지금 안 할 것 |
| 09 | [09-milestones.md](09-milestones.md) | 검증 단위 마일스톤(`MS0`~`MS3`), 숫자 종료 조건, Go/No-Go, GitHub 매핑 |
| 10 | [10-risks-and-pivot.md](10-risks-and-pivot.md) | 리스크 레지스터, 숫자 Pivot 트리거(`T1`~`T4`), 옵션(`P1`~`P4`), Kill 조건 |
| 11 | [11-bml-log.md](11-bml-log.md) | Cycle 0 가정 스냅샷, BML 사이클 실행 로그, AI 산출물 검토 메모 |
