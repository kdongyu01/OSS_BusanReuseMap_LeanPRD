# OSS_BusanReuseMap — BML 기반 Lean PRD Skill 구축 (과제 5)

부산 해운대구 센텀시티 일반산업단지의 잔여자재와 인근 소규모 공방·제조·메이커 수요자를 지도와 조건 기반 매칭 점수로 연결하는 `OSS_BusanReuseMap`을 대상으로, **Build-Measure-Learn(BML) 기반 Lean PRD Agent Skill(`lean-prd`)**을 구축하고 12개 개별 PRD 생성·검증·BML 1사이클 실행까지 완수한 저장소입니다.

---

## 1. 저장소 구성

```text
.
├── .claude/skills/lean-prd/          # Part A: 완성된 lean-prd Agent Skill
│   ├── SKILL.md                      #   generate / cycle 모드 워크플로우 (154줄)
│   ├── references/                   #   도메인 보강 완료 (GIS·무료 스택, B2B Concierge)
│   ├── assets/prd-templates/         #   00~11 템플릿
│   └── scripts/validate_prd.py       #   기본 11종 + 커스텀 3종 자동 검증 스크립트
├── .github/
│   ├── ISSUE_TEMPLATE/experiment.md  # 가설·실험 이슈 템플릿
│   └── workflows/validate-prd.yml    # PR/Push마다 validate_prd.py 자동 실행 (가점)
├── docs/
│   ├── prd/                          # Part B: 12개 개별 PRD (00-*.md ~ 11-*.md, v0.2)
│   │   └── VALIDATION.txt            #   validate_prd.py --strict 통과 로그
│   └── skill-session.md              # Skill 호출·되물음·Before/After 개선 기록
├── experiments/
│   └── cycle-1/                      # Part C: E1(H1) BML Cycle 1 증빙 (시뮬레이션 명시 + 실측 가이드)
└── RETROSPECTIVE.md                  # Part D: Skill 설계·개선 회고
```

## 2. 검증 스크립트 실행 방법

```bash
python3 .claude/skills/lean-prd/scripts/validate_prd.py docs/prd --strict
```

검증 결과를 파일로 저장하려면:

```bash
python3 .claude/skills/lean-prd/scripts/validate_prd.py docs/prd --strict | tee docs/prd/VALIDATION.txt
```

## 3. 커스텀 검증 규칙 (Part A-3)

`validate_prd.py`의 `CUSTOM_RULES`에 아래 3개 규칙을 추가했습니다.
1. `rule_events_match`: `04-requirements.md` §3과 `05-metrics.md` §4의 `snake_case` 트래킹 이벤트 1:1 일치 검사
2. `rule_team_fte_and_milestones`: `07-team.md` §1 역할 표의 투입(FTE) 숫자 및 담당 마일스톤(`MS#`) 누락 검사
3. `rule_experiment_thresholds`: `06-experiment-plan.md` §2 `E#` 블록 존재 및 §3 통과/실패 숫자 임계값·회색 지대 규칙 검사

## 4. 주요 문서 바로가기

- [00. 제품 개요 (Lean Canvas · 문서 맵)](docs/prd/00-overview.md)
- [01. 문제와 가설 (H1~H4)](docs/prd/01-problem-and-hypotheses.md)
- [11. BML 로그 (Cycle 0 · Cycle 1 · 검토 메모)](docs/prd/11-bml-log.md)
- [Cycle 1 실험 증빙 및 실측 교체 가이드](experiments/cycle-1/README.md)
- [Skill 호출·개선 기록](docs/skill-session.md)
- [과제 회고 (RETROSPECTIVE.md)](RETROSPECTIVE.md)
