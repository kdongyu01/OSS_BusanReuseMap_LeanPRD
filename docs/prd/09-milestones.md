# 09. 마일스톤

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| OSS_BusanReuseMap | 0.2 | 2026-12-09 | H1, H2, H3, H4 |

## 1. 마일스톤 개요

| ID | 이름 | 기간 | 검증 가설 | 핵심 산출물 | 종료 조건 (M# 목표) | No-Go 시 |
|---|---|---|---|---|---|---|
| MS0 | 문제·문의 의향 검증 | W1~W2 | H1 | 센텀시티 정적 지도+목록 MVP, Concierge 문의 폼, 수요자 10명 테스트 | `M1` 문의 클릭률 ≥ 35% | P1 또는 P2 검토 |
| MS1 | 매칭 UI 가치 검증 | W3~W4 | H2 | `abMatchCardLayout` A/B 실험, 이벤트 리포트 자동화 | `M2` treatment 전환율 ≥ 45% (control 대비 +10%p↑) | P2 검토 |
| MS2 | 공급자 등록·리텐션 검증 | W5~W6 | H3 | 모바일 2분 간소화 등록 폼, Supabase PostGIS 연동, 입주기업 5개사 테스트 | `M3` 등록 완료율 ≥ 60%, `M4` D14 재방문율 ≥ 30% | P3 검토 |
| MS3 | 공유·성장 엔진 검증 | W7~W8 | H4 | 절감 비용/탄소 요약 카드 공유 기능, 커뮤니티 유입 실험 | `M5` K-factor ≥ 0.30 | P4 검토 |

## 2. 마일스톤 상세

### MS0 — 문제·문의 의향 검증 (W1~W2)
- 검증 가설: H1 "센텀시티 인근 수요자가 지도·매칭 카드를 보고 실제로 문의/연결 요청을 클릭한다"
- MVP 유형: Single-feature + Wizard of Oz(정적 GeoJSON) + Concierge 문의 폼
- 산출물: 센텀시티 시범 자재 12건 지도/목록 배포(GitHub Pages), Concierge 문의 폼, 잠재 수요자 10명(최소 5명) 정량·정성 테스트 로그
- 종료 조건: M1 매칭 카드 대비 문의 클릭률 ≥ 35% (N ≥ 10 기준)
- Go: **[Cycle 1 잠정 Go — 시뮬레이션 40.0% 통과]** MS1 착수 (`abMatchCardLayout` A/B 실험에 사진·상차 배지 반영 + 잠재 수요자 5명 이상 실측 재검증 병행)
- No-Go: M1 < 20% → Pivot 옵션 P1(대학·공방 소량 수요 집중) 또는 P2(주간 알림 다이제스트 축소) 실행. 20~34% → 자재 정보·사진 보완 후 1사이클 재실험
- 담당: PM(본인 0.4 FTE), 풀스택(본인 0.6 FTE)

### MS1 — 매칭 UI 가치 검증 (W3~W4)
- 검증 가설: H2 "매칭 점수 배지·상차 조건 강조 카드(`treatment`)가 기본 목록(`control`)보다 문의 전환율이 높다"
- MVP 유형: Feature Flag 기반 A/B 실험 웹앱
- 산출물: `abMatchCardLayout` 50:50 분기, 6종 이벤트 로깅, GitHub Actions A/B 리포트
- 종료 조건: M2 `treatment` 문의 전환율 ≥ 45% 및 `control` 대비 +10%p 이상 우위 (세션 N ≥ 40)
- Go: `treatment` 레이아웃 기본값 확정 후 MS2 착수(UX 외주·Supabase PostGIS 도입)
- No-Go: M2 < 25% 또는 `control` 대비 유의미한 개선 없음 → Pivot 옵션 P2(지도 대신 조건 맞춤 알림 단일 기능) 검토. 25~44% → 점수 근거 툴팁 추가 후 1사이클 재실험
- 담당: PM(본인), 풀스택(본인), 도메인 자문(0.1 FTE)

### MS2 — 공급자 등록·리텐션 검증 (W5~W6)
- 검증 가설: H3 "입주기업 현장 담당자가 모바일 폼으로 2분 내 자재를 등록하고 14일 내 재방문한다"
- MVP 유형: Supabase PostGIS + 모바일 간소화 등록 프로토타입
- 산출물: 단위 프리셋·사진 메타 등록 폼, Supabase DB/Auth, 입주기업 5개사 이상 온보딩
- 종료 조건: M3 2분 내 등록 완료율 ≥ 60% 및 M4 D14 재방문율 ≥ 30%
- Go: MS3 착수(성장·공유 기능 개발)
- No-Go: M3 < 35% 또는 M4 < 15% → Pivot 옵션 P3(공급자 직접 등록 포기, 관리공단·중개사 엑셀 일괄 업로드 도구로 전환) 실행
- 담당: PM(본인), 풀스택(본인), UX 디자인 외주(0.2 FTE), 공간 DB 협업(0.3 FTE)

### MS3 — 공유·성장 엔진 검증 (W7~W8)
- 검증 가설: H4 "절감 효과 요약 카드 공유를 통해 신규 활성 사용자가 자연 유입된다"
- MVP 유형: 공유 카드 + 추천 링크 트래킹
- 산출물: 비용/탄소 절감 요약 카드 생성기, `share_card_clicked` 추적, 부산 공방·산단 커뮤니티 배포
- 종료 조건: M5 초대 계수(K-factor) ≥ 0.30
- Go: 부산 타 산업단지(사상·녹산 등) 확장 로드맵 수립
- No-Go: M5 < 0.10 → Pivot 옵션 P4(자연 확산 대신 기업 ESG 리포트 B2B 구독 수익화) 검토
- 담당: PM(본인), 풀스택(본인), UX/그로스 지원(0.2 FTE)

## 3. GitHub 매핑

| PRD 요소 | GitHub 매핑 | 운영 규칙 |
|---|---|---|
| 마일스톤 `MS0`~`MS3` | GitHub Milestones (`MS0-Problem`, `MS1-Value-AB`, `MS2-Supply-Retention`, `MS3-Growth`) | 각 2주 단위 due date 설정 |
| 가설 `H1`~`H4` | Issue (`.github/ISSUE_TEMPLATE/experiment.md`), 라벨 `hypothesis` | 본문에 리스크 점수와 `M#` 목표 명시 |
| 실험 `E1`~`E4` | Issue, 라벨 `experiment`, GitHub Projects 보드 | `Backlog → Running(WIP≤2) → Analysis → Shipped/Killed` |
| MVP In 기능 | Issue, 라벨 `mvp`, 본문에 `Validates: H#` | `Validates:` 없는 PR은 리뷰에서 반려 |
| 형식 검증 | GitHub Actions (`validate-prd.yml`) | `docs/prd/**` PR마다 `validate_prd.py` 자동 실행 |

## 4. 일정

```mermaid
gantt
  title OSS_BusanReuseMap BML 마일스톤 (8주)
  dateFormat  YYYY-MM-DD
  section MS0 문제·문의 의향 검증 (H1)
  정적 지도·Concierge MVP 구축      :ms0a, 2026-12-09, 5d
  수요자 테스트 및 E1 분석           :ms0b, after ms0a, 9d
  section MS1 매칭 UI 가치 검증 (H2)
  A/B 플래그·이벤트 로거 배포        :ms1a, after ms0b, 4d
  E2 A/B 실험 및 판정               :ms1b, after ms1a, 10d
  section MS2 공급자 등록·리텐션 (H3)
  모바일 등록 폼·Supabase 연동       :ms2a, after ms1b, 6d
  입주기업 온보딩 및 D14 측정        :ms2b, after ms2a, 8d
  section MS3 공유·성장 엔진 (H4)
  절감 요약 카드 공유 구현           :ms3a, after ms2b, 4d
  커뮤니티 유입 E4 측정              :ms3b, after ms3a, 10d
```
