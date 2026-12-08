# 08. 기술 스택

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| OSS_BusanReuseMap | 0.1 | 2026-12-09 | 전체 |

## 1. 아키텍처 개요

MS0~MS1 단계는 **월 \$0·서버리스 정적 우선 아키텍처**로 구축해 1인이 2주 안에 지도·매칭·A/B 실험을 배포한다. 실시간 DB와 인증은 `H1`·`H2`가 검증된 뒤 MS2에서 Supabase(PostGIS + Auth)로 점진 확장한다.

```mermaid
flowchart LR
  U[수요자/공급자 브라우저] --> FE[React + TypeScript + Vite<br/>MapLibre GL JS + OpenFreeMap]
  FE --> GEO[사전 계산 정적 GeoJSON<br/>MS0~MS1]
  FE -. MS2 확장 .-> SB[(Supabase Postgres + PostGIS<br/>Auth / Storage)]
  FE --> FORM[Concierge 문의 폼<br/>Google Forms]
  FE -. 이벤트 · A/B .-> LOG[클라이언트 이벤트 로거<br/>MS2부터 PostHog]
  GH[GitHub Actions<br/>validate_prd + A/B 리포트] --> LOG
  GH --> PAGES[GitHub Pages / Cloudflare Pages]
```

## 2. 계층별 스택

| 계층 | 선택 | 선택 근거(MVP 관점) | 검토한 대안 | 월 비용(예상) | 리스크 / 전환 조건 |
|---|---|---|---|---|---|
| **프론트엔드** | React 18 + TypeScript + Vite + MapLibre GL JS (OpenFreeMap) | 기존 `OSS_BusanReuseMap` 코드 재사용 가능, API 키·타일 과금 없이 벡터 지도+GeoJSON 렌더링, 1인 2주 내 구축 가능 | Next.js (SSR 불필요해 오버엔지니어링), Google Maps/Mapbox (무료 구간 초과 시 과금 리스크) | \$0 (MIT/BSD 오픈소스, OpenFreeMap 무료, 확인일: 2026-12-09, https://openfreemap.org) | 국내 지번 주소 검색 요구 증가 시 카카오 로컬 API 무료 쿼터(일 30만건) 보조 연동 |
| **백엔드 / API** | MS0~MS1 없음(정적 JSON + Concierge 폼), MS2 Supabase Edge Functions | 초기 BE 0 FTE로 2주 출시 달성. 실시간 연산 불필요하므로 데이터 사전 계산 배포 | FastAPI on Render 무료 플랜 (15분 미사용 시 휴면·첫 접속 30~50초 지연 발생) | \$0 (Supabase Free 500K Edge Function 호출/월, 확인일: 2026-12-09, https://supabase.com/pricing) | 복잡한 배차·공간 최적화 연산 필요 시 MS3 이후 FastAPI 분리 |
| **데이터** | MS0~MS1 정적 GeoJSON (Python Pandas/GeoPandas 전처리), MS2 Supabase PostgreSQL + PostGIS | 시범 구역 1곳(센텀시티) 자재 수십 건은 정적 파일로 100ms 내 탐색 가능. MS2에서 반경 검색용 PostGIS로 자연 전환 | Firebase Firestore (NoSQL이라 공간 반경 쿼리·코호트 SQL 집계 불리) | \$0 (Supabase Free DB 500MB, 7일 비활성 시 일시정지, 확인일: 2026-12-09, https://supabase.com/pricing) | 실기업 등록 건수 주 20건 이상·비활성 일시정지 문제 발생 시 Pro(\$25/월) 전환 |
| **인증** | MS0~MS1 없음(익명 세션 해시), MS2 Supabase Auth | 비로그인 탐색·문의로 초기 이탈 최소화. MS2 공급자 등록 시 이메일/매직링크 즉시 도입 가능 | 자체 JWT 인증 구현 (개발·보안 유지 공수 1주 추가), Auth0 (단순 BaaS 대비 설정 중복) | \$0 (Supabase Free MAU 50,000까지, 확인일: 2026-12-09, https://supabase.com/pricing) | 기업별 세분화된 RBAC·SSO 요구 발생 시 MS3 이후 Auth0/Supabase 조직 기능 검토 |
| **호스팅 / 배포** | GitHub Pages (주) + Cloudflare Pages (대안/미러) | 정적 SPA 무료 배포, GitHub Actions와 즉시 연동, 별도 도메인 비용 없음 | Vercel Hobby (상업적 전환 시 제약), GCP Cloud Run (컨테이너 운영 공수 불필요) | \$0 (GitHub Pages 공개 레포 무료 월 100GB, Cloudflare Pages 무제한 대역폭, 확인일: 2026-12-09, https://pages.cloudflare.com) | 트래픽 급증 또는 프라이빗 저장소 제한 시 Cloudflare Pages로 단일화 |
| **분석 · 실험** | 자체 결정론적 Feature Flag(`abMatchCardLayout`) + 이벤트 JSON + MS2 PostHog | 외부 의존성 없이 MS0~MS1 A/B 분기와 이벤트 6종 즉시 검증, MS2부터 코호트·퍼널 자동화 | GA4 (A/B·제품 퍼널 코호트 분석 불편), LaunchDarkly (초기 MVP에 과한 비용) | \$0 (PostHog Free 월 100만 이벤트·100만 Feature Flag 요청, 확인일: 2026-12-09, https://posthog.com/pricing) | 이벤트 100만/월 초과 시 샘플링 적용 또는 유료 구간 전환 |
| **CI/CD** | GitHub Actions (Vitest + Playwright + `validate_prd.py` + 배포) | PR마다 코드 테스트와 PRD 규격 검증을 자동화해 품질 저하 방지 | GitLab CI / CircleCI (코드 저장소와 분리되어 설정·관리 이원화) | \$0 (공개 저장소 무제한, 비공개 월 2,000분 무료, 확인일: 2026-12-09, https://github.com/pricing) | 비공개 저장소 빌드 시간 2,000분 초과 시 캐시 최적화 또는 self-hosted runner 검토 |

### ADR-001: MS0~MS1에서 백엔드·DB 없이 정적 GeoJSON + Concierge 폼을 선택한다
- **상황**: 1인 개발·월 \$0 예산으로 2주 이내에 `H1`(수요자 문의 의향)과 `H2`(매칭 카드 UI)를 검증해야 한다.
- **결정**: MS0~MS1은 사전 계산된 정적 GeoJSON을 GitHub Pages에 배포하고, 문의는 외부 Concierge 폼으로 수동 중개한다. Supabase(PostGIS + Auth)는 `H1`·`H2` 통과 후 MS2에서 도입한다.
- **결과**: 초기 인프라·휴면(cold start) 리스크 제거 및 개발 기간 11일로 단축. 단, 실시간 재고 반영은 운영자 수동 업데이트(일 1회)로 제한된다.
- **되돌릴 조건**: 주간 실제 자재 등록/갱신 요청이 10건 이상 발생해 수동 반영이 병목이 될 때 즉시 MS2(Supabase)로 전환.

## 3. 분석 · 실험 · Feature Flag

- **Feature Flag 설계**: `config/feature-flags.json` 기반 결정론적 해시(`user_hash % 100`)로 `abMatchCardLayout`(`control` vs `treatment`)을 50:50 분기한다. 플래그 OFF 시 즉시 `control`로 폴백(kill switch)된다.
- **이벤트 수집 파이프라인**: 클라이언트에서 6종 이벤트(`05-metrics.md` §4)를 기록하고, GitHub Actions 워크플로우(`validate-prd.yml`, 주간 실험 리포트)가 임계값 미달 시 GitHub Issue를 자동 생성한다.
- **데이터 출처 명시 원칙**: 시뮬레이션/합성 데이터로 돌린 실험 리포트는 JSON과 마크다운에 `data_origin: simulation`을 강제 표기해 실측 데이터와 혼동하지 않는다.

## 4. 지금 하지 않을 것

| 하지 않을 것 | 이유 (MVP 관점) | 다시 검토할 조건 |
|---|---|---|
| 마이크로서비스 / Kubernetes / 상시 Docker 서버 | 1인 개발·월 \$0 목표에 과도한 운영 복잡도와 고정비 유발 | MAU 10만 이상 또는 독립 배포 팀 3개 이상 구성 시 |
| 유료 LLM API / 상시 GPU 기반 자재 이미지 자동 분류 | 규칙 기반 매칭 점수로도 `H1`·`H2` 검증 가능; API 비용과 지연 시간은 초기 낭비 | 공급자 등록 건수 주 50건 이상이고 수동 품목 태깅이 이탈 원인 1위일 때 |
| 배차·수거 경로 최적화 엔진(OR-Tools / NetworkX) | 시범 구역이 센텀시티 단일 산단이라 직접 픽업이 가능 | 정성 인터뷰에서 "운송/배차 불가"가 문의 포기 사유 50% 이상일 때 |
| 네이티브 모바일 앱 (iOS / Android 스토어) | 스토어 심사 기간(1~2주)이 BML 사이클 속도를 저해 | 반응형 웹/PWA에서 D14 재방문율(`M4`) ≥ 30% 확인 후 |
| 자체 실시간 채팅·결제 시스템 | Concierge(구글 폼/오픈채팅)로 거래 의향 검증 가능 | 주간 성사 거래 20건 이상 및 수수료 모델(`P4`) 확정 시 |
