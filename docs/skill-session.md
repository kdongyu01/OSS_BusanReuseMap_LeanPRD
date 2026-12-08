# Skill 호출 및 개선 기록 (`docs/skill-session.md`)

- **실행 환경**: Antigravity / Claude Code Agent Skill 규격 (`.claude/skills/lean-prd/SKILL.md` 로컬 스킬)
- **대상 아이디어**: `OSS_BusanReuseMap` — 부산 센텀시티 일반산업단지 잔여자재 공동활용 매칭 지도

---

## 1. 최초 호출 (`generate` 모드 — v0.1)

### 사용자 입력 프롬프트
> `/lean-prd` 부산 센텀시티 일반산업단지에서 발생하는 잔여자재와 인근 소규모 공방·제조 수요자를 지도와 매칭 점수로 연결하는 웹 서비스 PRD를 만들어줘.

### Skill 되물음 (최대 5개 일괄 질문) 및 답변 요약
1. **타깃 고객 / 첫 10명**: 부산 센텀시티 인근 소규모 공방·메이커·대학 캡스톤 팀(수요자 1순위) 및 센텀시티 입주기업 현장 담당자(공급자 2순위). 첫 10명은 대학 공과대·메이커스페이스 단톡방 6명 + 해운대/센텀 공방 방문·DM 4명.
2. **핵심 문제와 현재 대안**: 공급자는 폐기비를 내고 버리고, 수요자는 소량 자재를 비싼 소매가+배송비로 구매. 대안(당근·오픈채팅·공공 포털)은 산업 자재 규격 필터와 산단 단위 공간 탐색이 불편.
3. **팀과 시간 제약**: 1인 개발(본인, AI·웹 개발 가능, 주 40시간 / 1.0 FTE).
4. **예산과 플랫폼**: 초기 월 \$0 목표, 반응형 웹 지도(React + TypeScript + Vite + MapLibre GL JS + OpenFreeMap, GitHub Pages 우선).
5. **검증 목표 기간**: 전체 8주(MS0~MS3 각 2주), 첫 MVP 구축은 1인 2주 이내.

---

## 2. 1차 검증 실패 및 Skill 개선 (Before → After)

### 1차 `validate_prd.py` 실행에서 적발된 문제
1. `03-solution-and-mvp.md` 초안에서 "회원가입/로그인"과 "실시간 채팅"이 `In`으로 분류되어 1인 구축 기간이 3주 이상으로 부풀려짐.
2. 커스텀 규칙 `rule_events_match`가 `04 §3`의 이벤트 이름(`inquiry_click`)과 `05 §4`의 이벤트 이름(`material_inquiry_clicked`) 불일치를 `FAIL`로 적발.
3. `08-tech-stack.md` 초안에 무료 플랜 가격 근거 URL과 휴면(cold start) 조건이 누락됨.

### 조치 (Skill 지시문 개선 + 수동 검토)
- `SKILL.md` 3단계·4단계에 **"04 §3과 05 §4의 `snake_case` 이벤트명 1:1 일치 검사"**와 **"공식 가격 페이지 URL·확인일 및 무료 플랜 휴면/한도 표기"** 규칙을 명시하고 `references/team-and-tech-stack-guide.md`에 GIS·무료 운영 원칙을 보강.
- Skill을 재적용하고 수동 검토(공식 가격 페이지 대조 및 In/Out 재조정)를 마친 뒤 `11-bml-log.md`의 `## 검토 메모`에 기록.
- 재검증 결과: `validate_prd.py docs/prd --strict` **FAIL 0 · WARN 0 · ok 14 (통과)**.

---

## 3. Cycle 1 호출 (`cycle` 모드 — v0.2)

### 사용자 입력 프롬프트
> `/lean-prd cycle` E1(H1 검증) 결과를 반영해줘. 실제 입주기업·수요자 현장 데이터 확보 전이라 10인 잠재 수요자 시나리오 시뮬레이션(`data_origin: simulation`)으로 진행했고, M1 문의 클릭률 40.0%(10명 중 4명, 카드 열람 20회 중 8회)로 통과 임계값(35%)은 넘었지만 정성 피드백에서 "자재 실물 사진 부족"과 "상차/픽업 가능 시간 미표기"가 반복 지적됐어. 잠정 Persevere(실측 재검증 조건부)로 반영하고 관련 섹션을 v0.2로 올려줘.

### Skill 처리 결과
- `06-experiment-plan.md` §3 임계값(통과 ≥ 35%) 대조 확인 및 시뮬레이션 데이터 한계 명시.
- `11-bml-log.md`에 `## Cycle 1` 7개 필수 필드 기록 및 `## 사이클 요약` 갱신.
- 결정(잠정 Persevere + 실측 전제 조건부 MS1 진입)에 따라 `01-problem-and-hypotheses.md`, `03-solution-and-mvp.md`, `09-milestones.md`, `00-overview.md`를 `v0.2`로 갱신 후 `validate_prd.py` 재통과 확인.
