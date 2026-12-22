---
name: wf-kit
description: 와이어에 쓰는 WF Kit 컴포넌트 26개 · 색 변수 7개 · 텍스트 스타일 11개 목록
---

# WF Kit

> 06_wire-blocks 의 블록을 Figma 컴포넌트로 만든 키트입니다. 이 카드는 마크다운 파일 하나와 1:1입니다 — 머리줄 = 파일 경로, frontmatter 상자 = YAML, 제목 · 표 = 마크다운 제목 · 표, 미리보기 = 이미지(`![WF/이름](images/WF-이름.svg)`). 미리보기 안의 컴포넌트가 원본입니다.

## 1. 색 변수 (컬렉션 FS_Wireframe)

| 변수 | 값 | 쓰는 곳 |
|---|---|---|
| wf/ink | #212121 | 제목 · 본문 · 주요 버튼 채움 · 폰 테두리 · 선택 표시 |
| wf/sub | #808080 | 보조 문구 · 라벨 · 캡션 · 상태바 아이콘 · 설명 줄 |
| wf/line | #C7C7C7 | 카드 · 자리 표시 · 입력창 · 탭 바 테두리 |
| wf/shape | #D9D9D9 | 이미지 · 아바타 · 아이콘 자리 |
| wf/fill | #EDEDED | 강조 카드 · 자리 표시 · 비활성 채움 |
| wf/white | #FFFFFF | 화면 · 카드 · 보조 버튼 배경, 주요 버튼 글자 |
| wf/dim | #000000 40% | 시트 · 팝업 뒤 딤 (#000000 40%) |

## 2. 텍스트 스타일

| 스타일 | 글꼴 | 크기 · 행간 | 쓰는 곳 |
|---|---|---|---|
| wf/heading-28 | Spoqa Han Sans Neo Bold | 28 · 140% | 섹션 제목 · 큰 제목(스플래시 · 완료) |
| wf/title-24 | Spoqa Han Sans Neo Bold | 24 · 140% | 화면 제목 |
| wf/title-18 | Spoqa Han Sans Neo Bold | 18 · 140% | 카드 제목 |
| wf/label-16 | Spoqa Han Sans Neo Bold | 16 · 140% | 열 라벨 · 앱바 제목 · 시트 제목 |
| wf/button-15 | Spoqa Han Sans Neo Bold | 15 · 140% | 버튼 |
| wf/body-14 | Spoqa Han Sans Neo Regular | 14 · 140% | 본문 · 설명 · 입력 placeholder |
| wf/body-14-strong | Spoqa Han Sans Neo Bold | 14 · 140% | 목록 제목 |
| wf/small-13 | Spoqa Han Sans Neo Bold | 13 · 140% | 텍스트 버튼 |
| wf/caption-12 | Spoqa Han Sans Neo Regular | 12 · 140% | 캡션 · 설명 줄 · 자리 표시 라벨 |
| wf/caption-12-strong | Spoqa Han Sans Neo Bold | 12 · 140% | 카드 라벨 · 배지 |
| wf/tab-10 | Spoqa Han Sans Neo Medium | 10 · 140% | 하단 탭 라벨 |

## 3. 컴포넌트

화면에는 인스턴스로 쓰고 문구 속성만 바꿉니다. 크기는 화면 375 × 812, 본문 폭 339(페이지 좌우 마진 18) 기준입니다. 바텀시트 안은 좌우 마진 20(안 폭 335)입니다.

### WF/StatusBar

| 항목 | 값 |
|---|---|
| 허브 대응 | (시스템) |
| 변형 | — |
| 문구 속성 | — |
| 크기 | 375 × 40 |
| 설명 | 폰 프레임 맨 위 상태바 (높이 40). 안에 iOS 상태바 라이브러리 인스턴스(시간 · 다이나믹 아일랜드 · 배터리)가 있습니다 — 와이어에서 유일한 라이브러리 인스턴스 예외. |

![WF/StatusBar](images/WF-StatusBar.svg)

### WF/AppBar

| 항목 | 값 |
|---|---|
| 허브 대응 | App Bar |
| 변형 | Type=Back / Type=Root |
| 문구 속성 | title = "지원 기기" |
| 크기 | 339 × 22 |
| 설명 | Back: ‹ + 제목 Bold 16 (탭 첫 화면에서 들어간 화면). Root: 제목 Bold 24 + 아바타 (탭 첫 화면). 허브: App Bar |

![WF/AppBar](images/WF-AppBar.svg)

### WF/Button

| 항목 | 값 |
|---|---|
| 허브 대응 | Button |
| 변형 | Style=Primary, State=Default / Style=Primary, State=Disabled / Style=Secondary, State=Default / Style=Secondary, State=Disabled |
| 문구 속성 | label = "시작하기" |
| 크기 | 339 × 53 |
| 설명 | 높이 53 · 모서리 12 · 폭 채움. Primary = 주요 행동 1개, Secondary = 보조. 허브: Button |

![WF/Button](images/WF-Button.svg)

### WF/TextButton

| 항목 | 값 |
|---|---|
| 허브 대응 | Button (Text) |
| 변형 | — |
| 문구 속성 | label = "회원가입" |
| 크기 | 48 × 26 |
| 설명 | 글자 버튼 Bold 13. 여러 개는 「 \| 」로 구분. 허브: Button (Text) |

![WF/TextButton](images/WF-TextButton.svg)

### WF/Input

| 항목 | 값 |
|---|---|
| 허브 대응 | Textfields |
| 변형 | State=Default / State=Focused |
| 문구 속성 | placeholder = "이메일" |
| 크기 | 339 × 50 |
| 설명 | 입력창 · 모서리 10 · line 테두리. 입력 중은 Focused. 허브: Textfields |

![WF/Input](images/WF-Input.svg)

### WF/Card

| 항목 | 값 |
|---|---|
| 허브 대응 | Container |
| 변형 | Fill=White / Fill=Gray |
| 문구 속성 | eyebrow = "멤버십" · title = "무료 체험 이용권 (D-7)" · description = "신규 가입 시 자동 지급 · 만료 시 멤버십 안내로 이동" |
| 크기 | 339 × 113 |
| 설명 | 안쪽 16 · 모서리 12 · line 테두리. Gray = 강조 카드. 안에 버튼 · 목록을 더 넣을 때는 이 카드를 복제해 프레임으로 씁니다. 허브: Container |

![WF/Card](images/WF-Card.svg)

### WF/ListRow

| 항목 | 값 |
|---|---|
| 허브 대응 | List |
| 변형 | — |
| 문구 속성 | title = "Galaxy Watch 7" · description = "연결 가능" · action = "연결" |
| 크기 | 339 × 56 |
| 설명 | 썸네일 40 + 제목 + 보조 + 오른쪽 동작. 허브: List |

![WF/ListRow](images/WF-ListRow.svg)

### WF/Placeholder

| 항목 | 값 |
|---|---|
| 허브 대응 | (이미지 · 지도 · 차트) |
| 변형 | — |
| 문구 속성 | label = "워치 일러스트 · 페어링 안내" |
| 크기 | 339 × 120 |
| 설명 | 이미지 · 일러스트 · 지도 · 차트 자리. 들어갈 내용을 라벨로 적고 크기는 인스턴스에서 바꿉니다. |

![WF/Placeholder](images/WF-Placeholder.svg)

### WF/Avatar

| 항목 | 값 |
|---|---|
| 허브 대응 | (이미지) |
| 변형 | Size=32 / Size=96 |
| 문구 속성 | — |
| 크기 | 32 × 32 |
| 설명 | 아바타 · 로고 · 아이콘 자리 원. 32 = 앱바, 96 = 스플래시 · 완료. |

![WF/Avatar](images/WF-Avatar.svg)

### WF/Radio

| 항목 | 값 |
|---|---|
| 허브 대응 | Radio |
| 변형 | Selected=On / Selected=Off |
| 문구 속성 | — |
| 크기 | 20 × 20 |
| 설명 | 라디오 20. 선택 = ink 두꺼운 테두리. 고르는 카드는 카드 테두리를 ink 2 로. 허브: Radio |

![WF/Radio](images/WF-Radio.svg)

### WF/Check

| 항목 | 값 |
|---|---|
| 허브 대응 | Checkbox |
| 변형 | Selected=On / Selected=Off |
| 문구 속성 | — |
| 크기 | 20 × 20 |
| 설명 | 체크박스 20 · 모서리 4. 허브: Checkbox |

![WF/Check](images/WF-Check.svg)

### WF/Chip

| 항목 | 값 |
|---|---|
| 허브 대응 | Chips |
| 변형 | Selected=On / Selected=Off |
| 문구 속성 | label = "전체" |
| 크기 | 50 × 32 |
| 설명 | 정렬 · 필터 칩. 선택 = ink 채움. 허브: Chips |

![WF/Chip](images/WF-Chip.svg)

### WF/Tab

| 항목 | 값 |
|---|---|
| 허브 대응 | Tab |
| 변형 | Selected=On / Selected=Off |
| 문구 속성 | label = "진행 중" |
| 크기 | 66 × 44 |
| 설명 | 상단 탭 한 칸. 탭 묶음은 가로 오토 레이아웃에 칸을 FILL 로. 선택 = ink 밑줄 2. 허브: Tab |

![WF/Tab](images/WF-Tab.svg)

### WF/TabBar

| 항목 | 값 |
|---|---|
| 허브 대응 | Bottom Navigation |
| 변형 | — |
| 문구 속성 | tab1 = "홈" · tab2 = "라운드" · tab3 = "기록" · tab4 = "연습" · tab5 = "설정" |
| 크기 | 339 × 72 |
| 설명 | 하단 탭 높이 72 · 위 line 테두리 · 5칸. 첫 칸이 선택(ink). 다른 탭이 선택이면 색만 바꿉니다. 허브: Bottom Navigation |

![WF/TabBar](images/WF-TabBar.svg)

### WF/BottomSheet

| 항목 | 값 |
|---|---|
| 허브 대응 | Bottom Sheet |
| 변형 | — |
| 문구 속성 | title = "매장 선택" |
| 크기 | 375 × 289 |
| 설명 | 바텀시트 · 위 모서리 20 · 좌우 마진 20(안 폭 335) · 핸들 · 제목 · 닫기 + contents + 하단 버튼. contents 는 자리 표시 인스턴스를 실제 블록으로 바꿔 씁니다. 화면에는 WF/Dim 위에 놓습니다. 허브: Bottom Sheet |

![WF/BottomSheet](images/WF-BottomSheet.svg)

### WF/Popup

| 항목 | 값 |
|---|---|
| 허브 대응 | Popup |
| 변형 | — |
| 문구 속성 | title = "결제에 실패했어요" · body = "결제 수단을 확인하고 다시 시도해 주세요." |
| 크기 | 320 × 175 |
| 설명 | 팝업 · 모서리 16 · 버튼 1~2개(한 개면 왼쪽 버튼 숨김). 화면에는 WF/Dim 위 가운데. 허브: Popup |

![WF/Popup](images/WF-Popup.svg)

### WF/Toast

| 항목 | 값 |
|---|---|
| 허브 대응 | Toast |
| 변형 | — |
| 문구 속성 | label = "저장했어요" |
| 크기 | 339 × 48 |
| 설명 | 토스트 · 화면 하단(하단 탭 · 버튼 위 12). 허브: Toast |

![WF/Toast](images/WF-Toast.svg)

### WF/Dim

| 항목 | 값 |
|---|---|
| 허브 대응 | (딤) |
| 변형 | — |
| 문구 속성 | — |
| 크기 | 375 × 812 |
| 설명 | 시트 · 팝업 뒤 딤 (#000000 40%). 폰 프레임 Body 위에 절대 위치로 놓습니다. |

![WF/Dim](images/WF-Dim.svg)

### WF/Marker

| 항목 | 값 |
|---|---|
| 허브 대응 | (주석) |
| 변형 | — |
| 문구 속성 | number = "1" |
| 크기 | 20 × 20 |
| 설명 | 주석 번호 마커 20 (11_annotation). 폰 프레임 밖 설명 패널 번호와 맞춥니다. |

![WF/Marker](images/WF-Marker.svg)

### WF/Custom/DateChip

| 항목 | 값 |
|---|---|
| 허브 대응 | (없음) |
| 변형 | Selected=On / Selected=Off |
| 문구 속성 | weekday = "목" · day = "3" · month = "12월" (On만) |
| 크기 | 60 × 76 |
| 설명 | 날짜 한 칸(요일 · 일). 선택 = ink 채움, 선택 칸에만 월 표시. 허브 없음 — 시안 때 컴포넌트 필요. |

![WF/Custom/DateChip](images/WF-Custom-DateChip.svg)

### WF/Custom/DateStrip

| 항목 | 값 |
|---|---|
| 허브 대응 | (없음) |
| 변형 | — |
| 문구 속성 | (안쪽 DateChip 의 weekday · day · month) |
| 크기 | 339 × 76 |
| 설명 | 날짜 가로 스트립 · DateChip 7칸. 넘치는 칸은 잘림(가로 스크롤). 칸 수가 적으면 남는 칸을 숨깁니다. 허브 없음. |

![WF/Custom/DateStrip](images/WF-Custom-DateStrip.svg)

### WF/Custom/TimeChip

| 항목 | 값 |
|---|---|
| 허브 대응 | (없음) |
| 변형 | State=Available / State=Disabled |
| 문구 속성 | time = "12:30" · status = "가능" |
| 크기 | 77 × 57 |
| 설명 | 시간 칩(시각 + 상태). 마감 · 휴무는 Disabled(fill 채움 + sub 글자). 4칸 줄바꿈 기준 폭 77. 허브 없음. |

![WF/Custom/TimeChip](images/WF-Custom-TimeChip.svg)

### WF/Custom/ViewToggle

| 항목 | 값 |
|---|---|
| 허브 대응 | (없음) |
| 변형 | View=List / View=Map |
| 문구 속성 | — |
| 크기 | 92 × 35 |
| 설명 | 목록 / 지도 보기 전환 토글. 선택 쪽이 ink 채움. 허브 없음. |

![WF/Custom/ViewToggle](images/WF-Custom-ViewToggle.svg)

### WF/Custom/BayTimetable

| 항목 | 값 |
|---|---|
| 허브 대응 | (없음) |
| 변형 | — |
| 문구 속성 | — |
| 크기 | 339 × 162 |
| 설명 | 타석 × 시간표 예시(행 = 타석, 열 = 시간). 비어 있음 = white, 예약 있음 = fill, 선택 = ink. 칸 상태는 예시로만 씁니다. 허브 없음. |

![WF/Custom/BayTimetable](images/WF-Custom-BayTimetable.svg)

### WF/Custom/Stepper

| 항목 | 값 |
|---|---|
| 허브 대응 | (없음) |
| 변형 | — |
| 문구 속성 | value = "2명" |
| 크기 | 121 × 32 |
| 설명 | 수량 스테퍼(− 값 +). 허브 없음. |

![WF/Custom/Stepper](images/WF-Custom-Stepper.svg)

### WF/Custom/ProgressBar

| 항목 | 값 |
|---|---|
| 허브 대응 | (없음) |
| 변형 | — |
| 문구 속성 | — |
| 크기 | 339 × 6 |
| 설명 | 남은 시간 진행 바. 강조 카드(fill) 위에 놓습니다. 허브 없음. |

![WF/Custom/ProgressBar](images/WF-Custom-ProgressBar.svg)

### Phone template

| 항목 | 값 |
|---|---|
| 쓰는 법 | 이 화면 틀을 복제해서 새 화면을 시작합니다. Status bar → Body → Tab bar 구조, 라벨(위) · 설명 줄(아래) 포함. |
| 크기 | 375 × 812 |

![Phone template](images/Phone-template.svg)
