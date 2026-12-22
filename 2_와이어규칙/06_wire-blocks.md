---
name: wire-blocks
description: WF Kit 블록 목록과 허브 App 컴포넌트 대응
---

# 와이어 블록 (WF Kit)

> WF Kit 은 허브 App 컴포넌트의 회색 버전입니다. 블록과 허브 컴포넌트를 1:1로 맞춰 두면 시안에서 인스턴스 교체만으로 바뀝니다. 원본 키트는 7_WF Kit/wf-kit.md 카드에 있고, 프로젝트 파일에서는 Wireframe 페이지 맨 위 "WF Kit (local components)" 프레임에 복사해서 씁니다.

## 1. 블록 목록

| 블록 | 허브 대응 | 와이어 값 |
|---|---|---|
| WF/StatusBar | (시스템) | 높이 40 · 안에 iOS 상태바 라이브러리 인스턴스(시간 · 다이나믹 아일랜드 · 배터리). 와이어에서 유일하게 허용하는 라이브러리 인스턴스 |
| WF/AppBar | App Bar | ‹ 뒤로 + 제목 Bold 16. 탭 첫 화면은 제목 Bold 24 + 오른쪽 아바타 · 아이콘 자리 |
| WF/Button · Primary | Button | 높이 53 · 모서리 12 · ink 채움 · white Bold 15 · 폭 채움 |
| WF/Button · Secondary | Button | white 채움 · ink 테두리 1 · ink 글자 |
| WF/TextButton | Button (Text) | 글자만 Bold 13 ink, 여러 개는 「 \| 」 로 구분 |
| WF/Input | Textfields | line 테두리 1 · 모서리 10 · placeholder Regular 14 sub |
| WF/Card | Container | 안쪽 16 · 모서리 12 · line 테두리 1 · white 또는 fill 채움 · 안 간격 10 |
| WF/ListRow | List | shape 자리 40 + 제목 Bold 14 + 보조 Regular 12 sub + 오른쪽 동작 |
| WF/Placeholder | (이미지 · 지도 · 차트) | fill 채움 · line 테두리 1 · 모서리 10 · 가운데 내용 설명 Regular 12 sub |
| WF/Avatar | (이미지) | shape 원 32 · 96 |
| WF/Radio · WF/Check | Radio · Checkbox | 선택: 라디오 ink 두꺼운 테두리 · 체크 ink 채움 + white 체크 · 고르는 카드 테두리 ink 2 / 미선택: sub 테두리 |
| WF/Chip | Chips | 모서리 999 · line 테두리 · 선택 ink 채움 |
| WF/Tab | Tab | 선택 ink 글자 + 밑줄 2, 미선택 sub 글자 |
| WF/TabBar | Bottom Navigation | 높이 72 · 위 line 테두리 · 5칸 · 선택 ink 원 / 나머지 shape 원 + 라벨 10 |
| WF/BottomSheet | Bottom Sheet | 위 모서리 20 · 좌우 마진 20 · 핸들 · 제목 · 닫기 + 내용 + 하단 버튼 |
| WF/Popup | Popup | 모서리 16 · 제목 · 본문 · 버튼 1~2개 · 뒤 딤 #000 40% |
| WF/Toast | Toast | ink 채움 · white 글자 · 모서리 12 · 하단 |

- 허브 컴포넌트 이름이 바뀌면 이 표를 먼저 고칩니다(퍼블 가이드의 위젯 대응 표와 같은 이름).

## 2. 허브에 없는 UI

- WF/Custom/이름 블록으로 만들고, 설명 줄에 "허브 없음 — 시안 때 허브 규칙대로 컴포넌트 추가" 를 적습니다.

## 3. 블록 쓰는 법

- 화면에는 인스턴스로 씁니다. 블록 안 문구만 바꾸고 크기 · 색은 바꾸지 않습니다.
- 블록 값이 바뀌면 WF Kit 컴포넌트만 고쳐 전체에 반영합니다.

## 4. 키트 위치

- WF Kit 은 7_WF Kit/wf-kit.md 카드에 있습니다. 컴포넌트 26개(위 표 17종 + WF/Dim · WF/Marker + WF/Custom 7개)가 카드 안 미리보기에 원본으로 들어 있습니다.
- 색은 변수 컬렉션 FS_Wireframe 의 wf/ink · sub · line · shape · fill · white · dim 7개에, 글자는 텍스트 스타일 wf/heading-28 ~ wf/tab-10 11개에 연결되어 있습니다.
- wf-kit.md 맨 아래 Phone template(A5 홈 예시)을 복제해서 새 화면을 시작합니다. Status bar → Body → Tab bar 구조가 들어 있습니다.
