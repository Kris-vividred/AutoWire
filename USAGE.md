---
name: usage
description: AutoWire 사용방법 — 설치부터 기획서 → 와이어 → 전달까지 명령 순서
---

# AutoWire 사용방법

> 앱 기획서를 Claude Code 로 Figma 그레이스케일 와이어프레임으로 만드는 방법입니다. 규칙은 이 폴더의 문서(01~13 · wf-kit.md)에 있고, 이 문서는 실제로 쓰는 순서만 정리합니다.

## 1. 준비

| 항목 | 내용 |
|---|---|
| Claude Code | 데스크톱 앱 Code 탭 또는 터미널 `claude` |
| Figma 연결 | Figma MCP 로그인 (`/mcp` 에서 figma 인증) |
| 가이드 | 이 폴더 `wireframe-start/` (GitHub Kris-vividred/AutoWire) |
| WF Kit 원본 | Figma 파일 2027 A.I. › `.FS_Wireframe` 페이지 › WF Kit 카드 |
| 기획서 | Claude Docs · Google Docs 링크 |
| 작업 파일 | 와이어를 그릴 Figma 파일 링크 (기획서 정리 · IA · Wireframe · Review 페이지가 들어감) |

## 2. 설치

스킬 9개 · 에이전트 5개를 작업 폴더의 `.claude/` 에 복사합니다.

```bash
cd "<작업 폴더>"
mkdir -p .claude/skills .claude/agents
cp -R "wireframe-start/6_에이전트·스킬/skills/"* .claude/skills/
cp "wireframe-start/6_에이전트·스킬/agents/"*.md .claude/agents/
```

- 설치 뒤 새 세션을 열어야 `/wire-screen` 같은 명령이 보입니다.
- 모든 폴더에서 쓰려면 `.claude/` 대신 `~/.claude/` 에 복사합니다.
- 같은 자리에 이름이 같은 스킬이 이미 있으면 덮어쓰지 말고 이름 앞에 `app-` 를 붙여 설치합니다(폴더 이름 · `name:` · 안에서 부르는 에이전트 이름까지). 이때 명령은 `/app-wire-screen` 처럼 씁니다.
- 원본은 `6_에이전트·스킬/` 입니다. 원본을 고치면 다시 복사합니다.

## 3. 처음 한 번 읽기

필수 4개만 읽어도 시작할 수 있습니다.

| 문서 | 핵심 |
|---|---|
| 01 wireframe-rules | 기획서 1순위 · 와이어 2순위 · 모르면 "기획 확인 필요" |
| 04 grayscale | 그레이 6단계만 · 강조는 굵기 · 채움 · 크기 |
| 05 frame-naming | A1 · 앱 설치 · 스플래시 (상태) 형식 |
| 06 wire-blocks | WF Kit 블록 ↔ 허브 App 컴포넌트 |

와이어를 시작하기 전에 00_START.md 의 **기획서 준비 점검표 10개**를 확인합니다.

## 4. 작업 순서

| # | 명령 | 언제 | 결과 | 확인할 사람 |
|---|---|---|---|---|
| 1 | `/spec-import <기획서 링크>` | 새 기획서를 받았을 때 | 기획서 정리 페이지 (탭 = 프레임) + 스냅샷 | 기획 |
| 2 | `/screen-list [탭 · 장]` | 기획서 정리 뒤 | 화면 목록 표 + 질문 목록 | 기획 승인 후 다음 단계 |
| 3 | `/ia-flow` | 화면 목록 확정 뒤 | IA 트리 · 플로우차트 | 기획 |
| 4 | `/wire-screen <섹션 · 장 또는 화면 코드>` | 한 행(기획서 장)씩 | 폰 프레임 375 × 812 화면 열 + 설명 줄 | — |
| 5 | `/wire-states <화면 코드>` | 기본 화면을 그린 뒤 | 빈 · 로딩 · 에러 · 비활성 · 권한 · 시트 · 팝업 상태 행 | — |
| 6 | `/copy-wash [섹션]` | 다 그린 뒤 · 리뷰 전 | 문구 수정 표 · 용어 표 | 기획 |
| 7 | `/wire-check [섹션]` | 리뷰 전 · 전달 전 | 점검 표 + PASS / HOLD | 기획 · 디자이너 |
| 8 | `/wire-handoff` | PASS 뒤 | 전달 목록 · 퍼블 점검표 준비 상태 · 남은 결정 | 디자이너 |
| — | `/spec-sync` | 기획서가 바뀌었거나 와이어를 크게 고친 뒤 | 대조 표 · 영향 화면 · 변경 이력 | 기획 |

- 4 → 5 는 화면 묶음마다 되풀이합니다.
- 7 에서 HOLD 가 나오면 고칠 목록을 고친 뒤 다시 실행합니다.
- 기획서와 와이어가 다르면 Claude 가 어느 쪽을 맞출지 먼저 묻습니다. 묻지 않고 고치지 않습니다.

## 5. 명령 예시

```
/spec-import https://docs.google.com/document/d/…
/screen-list A. 설치 · 계정 · 멤버십
/wire-screen A1
/wire-states A5
/wire-check A. 설치 · 계정 · 멤버십
```

명령 없이 말로 해도 됩니다: "A1 와이어 그려줘", "A 섹션 점검해줘".

## 6. 에이전트

명령이 안에서 부르는 일꾼입니다. 직접 부를 때는 "wire-reviewer 로 점검해줘" 처럼 이름을 말합니다.

| 에이전트 | 하는 일 | 쓰는 명령 |
|---|---|---|
| spec-reader | 기획서에서 화면 · 상태 · 권한 · 동작 · 하단 탭 노출 뽑기 (그리지 않음) | /screen-list |
| wireframe-builder | WF Kit 블록으로 폰 화면 열 조립 | /wire-screen |
| copy-washer | 해요체 · 용어 · 표기 정리 (뜻은 바꾸지 않음) | /copy-wash |
| wire-reviewer | 규칙 점검 · PASS / HOLD (고치지 않음) | /wire-check |
| spec-sync-checker | 기획서 ↔ 와이어 차이 찾기 | /spec-sync |

## 7. 결과물 위치

| 결과물 | Figma 페이지 |
|---|---|
| 기획서 정리 | 기획서 정리 |
| 화면 목록 표 · WF Kit · 범례 · 용어 표 | Wireframe 맨 위 |
| IA 트리 · 플로우차트 | IA · Flowchart |
| 화면 · 상태 와이어 | Wireframe (섹션 = 기획서 묶음, 행 = 장, 열 = 화면) |
| 리뷰 노트 (MEETING NOTE 형식) | Review |
| 변경 이력 | Change Log |

## 8. 꼭 지킬 것

- 폰 프레임 375 × 812 (테두리 #212121 2 · 모서리 40), 페이지 좌우 마진 18 · 바텀시트 좌우 마진 20.
- 그레이 6단계만 씁니다. 브랜드 색 · 그림자 · 실제 이미지는 넣지 않습니다(WF/Placeholder 로 자리만).
- 문구는 해요체, 기획서 문구 그대로 씁니다. 미확정은 꼬리표 "기획 확인 필요".
- 기획서에 없는 화면 · 상태 · 동작은 그리지 않고 "기획 확인 필요" · "기획 없음"으로 남깁니다.
- 라이브러리 컴포넌트(색 있는 것)는 와이어에서 쓰지 않습니다. 예외는 WF/StatusBar 안의 iOS 상태바뿐입니다.

## 9. 막힐 때

| 상황 | 할 일 |
|---|---|
| `/wire-screen` 이 안 보인다 | 설치 위치 확인 → 새 세션 열기 (app- 로 설치했다면 `/app-wire-screen`) |
| Figma 에 못 그린다 | `/mcp` 에서 Figma 인증 · 작업 파일 편집 권한 확인 |
| WF Kit 이 작업 파일에 없다 | /wire-screen 이 처음 실행될 때 .FS_Wireframe 의 키트를 Wireframe 맨 위로 복사합니다 |
| 화면 코드가 없다 | 임시 코드 X-1 … + "기획 확인 필요" (05) |
| 하단 탭을 어디에 둘지 모르겠다 | 기획서 규칙, 없으면 탭 첫 화면에만 (07) |
| 그 밖의 경우 | 00_START.md "자주 막히는 곳" 표 |
