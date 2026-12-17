# esquisse-skill (한국어 문서)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![English Docs](https://img.shields.io/badge/Docs-English-blue)](../README.md)

**AI한테 다 만들어 달라고 했다가 다시 뜯어고친 적 있나요?**
`esquisse`는 본작업 전에 딱 10초, 15~20줄짜리 밑그림을 한 화면에 먼저 보여줍니다.
어려운 용어도, 끝없는 질문도 없습니다. 눈으로 확인하고 **`GO`**만 치세요.

미술과 건축에서 **에스키스(esquisse)**는 큰 작업을 시작하기 전 구도, 비율, 동선, 명암을 빠르게 잡아보는 밑그림입니다. 전문가는 자연스럽게 거치는 이 단계를, AI로 작업하는 비전문가는 건너뛰고 바로 결과물부터 시키다가 크레딧과 시간을 날리기 쉽습니다. `esquisse` 스킬은 그 습관을 자동으로 붙여줍니다.

## 기존 스킬과 다른 점

| 스킬 | 역할 | 방식 |
| :--- | :--- | :--- |
| `superpowers:brainstorming` | 아이디어 탐색 / 요구사항 정리 | 여러 턴 질문 -> 설계 문서(PRD) |
| **`esquisse`** | **착수 직전 밑그림 & 크레딧 방어 게이트** | **1화면 스케치 -> `GO` -> Stage 1만 실행** |

두 스킬은 충돌하지 않고 `brainstorm -> esquisse -> build` 순서로 같이 쓸 수 있습니다.

## 한눈에 보는 4블록 결과물

1. **확보된 재료 (`Have / Missing / Placeholder`)** - 확보됨 / 확인 필요 / 임시 대체로 나눠 없는 에셋을 지어내는 실수를 막습니다.
2. **밑그림 (`Rough Sketch`)** - 시각·3D·UI·영상 작업은 `1U` 기준 단위와 `70/20/10` 균형으로, 문서·코드·발표자료·자동화는 억지 비율 없이 **3~5줄 구조 지도**로 보여줍니다.
3. **먼저 막을 함정 & Stage 1 확인 기준** - 실패하기 쉬운 지점 2~3개와 **Stage 1 통과 기준 1줄**만 먼저 제시합니다(2·3단계 상세는 1단계 통과 후 확인).
4. **승인 게이트 (`Go or Tweak?`)** - `GO` 전에는 읽기 전용으로 대기하고, 승인 후에는 **Stage 1만 실행**한 뒤 멈춰서 검증합니다.

## 설치 방법

### Claude Code
```bash
git clone https://github.com/heukya/esquisse-skill.git ~/.claude/skills/esquisse
```

### Cursor / Codex / Gemini 등 기타 에이전트
저장소의 `SKILL.md` 파일을 사용 중인 에이전트의 스킬 폴더에 복사하거나, 프로젝트 규칙 파일(예: `.cursor/rules/esquisse.md`)에 넣어 바로 사용할 수 있습니다.

## 실전 예시 3종

- [01 - 동네 빵집 예약 웹사이트](../examples/01-web-app-landing.md)
- [02 - 3D 보스전 아레나 맵](../examples/02-visual-3d-arena.md)
- [03 - 임원 보고용 전략 슬라이드](../examples/03-strategy-deck.md)

## 라이선스

MIT License. 상업/비상업 자유롭게 사용·수정·배포할 수 있습니다.
