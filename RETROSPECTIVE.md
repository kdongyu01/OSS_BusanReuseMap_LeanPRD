# 과제 5 회고 (`RETROSPECTIVE.md`)

- **대상 프로젝트**: `OSS_BusanReuseMap` (부산 센텀시티 일반산업단지 잔여자재 공동활용 매칭 지도)
- **작성일**: 2026-12-09

---

## 1. Skill 초안에서 가장 크게 틀렸던 부분과 해결 방식 (Skill 수정 vs 수동 수정)

이번 과제에서 가장 먼저 체감한 점은, **"좋은 PRD를 직접 쓰는 것"과 "좋은 PRD를 일관되게 생성하는 Skill을 설계하는 것"은 전혀 다른 문제**라는 사실이었다.

| 발견된 문제 | 원인 | 해결 방식 | 결과 |
|---|---|---|---|
| **1) MVP `In` 범위 과팽창** (`03-solution-and-mvp.md`) | 초안 생성 시 "회원가입/로그인"과 "실시간 채팅"이 `In`으로 들어가 1인 구축 기간이 3주 이상으로 늘어남 | **Skill 수정 + 재생성**: `SKILL.md` 3단계(`MVP`)에 "가설 `H#` 없는 기능은 예외 없이 `Out`으로 이동, 코드 없는 Concierge 우선, 1인 2주 상한" 지시 강화 + `references/mvp-and-milestone-guide.md` §1.5에 B2B 매칭용 Concierge 가이드 추가 | 로그인·채팅이 `Out`으로 분리되고 1인 11일(2주 이내) 범위로 수렴 |
| **2) `04`/`05` 트래킹 이벤트명 불일치 및 검증 스크립트 오탐** | 초안에서 `04 §3`과 `05 §4`의 이벤트 이름이 어긋났고, 커스텀 규칙 `rule_events_match`를 추가했더니 `05 §4`의 페이로드 속성(`material_id`, `distance_km`)까지 이벤트명으로 오탐 | **Skill 수정 + 검증 스크립트 정교화**: `SKILL.md` 4단계 교차 점검에 `snake_case` 이벤트 1:1 일치 규칙을 명시하고, `validate_prd.py`의 `rule_events_match`가 불릿 선두의 이벤트명만 파싱하도록 정규식 개선 | 6종 이벤트(`map_marker_clicked` 등) 100% 일치 + 오탐 제거 |
| **3) 기술 스택 가격·무료 한도의 사실성** (`08-tech-stack.md`) | AI가 생성한 무료 티어 설명에 Supabase 7일 비활성 일시정지나 Render 15분 휴면 지연 같은 실무 제약과 확인 출처가 빠짐 | **수동 검토 + Skill 보강**: 공식 가격 페이지(OpenFreeMap, Supabase, Cloudflare Pages, PostHog, GitHub)를 직접 대조해 URL·확인일을 수동 기입하고, `SKILL.md`에 "가격은 공식 출처 URL·확인일 또는 `[확인 필요]` 표기" 원칙 추가 | `08-tech-stack.md`의 월 \$0 운영 리스크가 실행 가능한 수준으로 구체화 |

---

## 2. Skill 지시문 개선의 Before / After

### 사례 1 — MVP 범위 축소 (`SKILL.md` 3단계 + `references/mvp-and-milestone-guide.md`)

- **Before (개선 전 지시문)**: "MVP 범위 표를 In/Out으로 나누어 작성한다."
  - *산출물*: 회원가입, 로그인, 지도 탐색, 실시간 채팅, 자재 등록, 알림이 모두 `In`에 포함됨. 1인 개발 기준 3~4주 소요되는 "완제품 축소판"이 생성됨.
- **After (개선 후 지시문)**: "가설 `H#`와 연결되지 않는 기능은 `Out`으로 보낸다(예외는 `측정 장치`·`최소 동작`뿐). 문제·수요 확인 단계라면 Concierge/Wizard of Oz를 우선 검토하며, 1인 구축 합계가 2주를 넘으면 치명도가 낮은 가설부터 `Out`으로 내린다."
  - *산출물*: `03-solution-and-mvp.md`의 `In`이 6개 핵심 항목(구축 11일)으로 압축되고, 로그인·채팅·배차 최적화·부산 전역 확장이 명확한 재검토 조건과 함께 `Out`으로 이동함.

### 사례 2 — 이벤트 교차 검증 자동화 (`validate_prd.py` 커스텀 규칙)

- **Before**: `04-requirements.md`와 `05-metrics.md`의 이벤트 이름 일치를 눈으로만 확인해, 문서 수정 시 이름 불일치가 쉽게 발생.
- **After**: `CUSTOM_RULES`에 `rule_events_match`(불릿 선두 `snake_case` 대조), `rule_team_fte_and_milestones`, `rule_experiment_thresholds` 3종을 등록. 실제로 `05 §4` 페이로드 속성 오탐 케이스를 발견·수정하며 검증기 자체의 신뢰도까지 높일 수 있었음.

---

## 3. 실제 팀 프로젝트에 적용한다면 추가할 확장 방향

1. **수치 교차 일관성 자동 파서 추가**: 현재 `validate_prd.py`는 형식과 ID 존재 여부만 검사하고, `03`(성공 기준)·`05`(목표치)·`06`(통과 임계값)·`09`(종료 조건)의 **숫자가 실제로 동일한지**는 사람과 모델의 4단계 점검에 의존한다. 정규식 기반의 `M# → 숫자` 매핑 비교 규칙을 `CUSTOM_RULES`에 추가하면 `cycle` 모드 갱신 시 숫자 불일치를 원천 차단할 수 있다.
2. **GitHub Issues / Projects 양방향 동기화**: `09-milestones.md` §3의 GitHub 매핑 표를 단순 문서에 두지 않고, `gh` CLI 또는 GitHub Actions 스크립트와 연결해 `H#`·`E#`·`MS#` 변경 시 실제 GitHub Milestone과 Experiment Issue가 자동 생성·갱신되도록 확장하고 싶다.
3. **실측 데이터 파이프라인 직결**: 현재 Cycle 1은 `data_origin: simulation`으로 검증 구조를 완성해 둔 상태다. 실제 팀 운영에서는 Google Forms/PostHog API에서 CSV를 내려받아 `experiments/cycle-N/`에 저장하면, `/lean-prd cycle`이 자동으로 CSV를 집계해 임계값 대조와 `11-bml-log.md` 초안을 생성하도록 스크립트를 결합하면 BML 회전 속도를 크게 높일 수 있다.
