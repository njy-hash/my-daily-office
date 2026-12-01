# JY 비서실 — TTUGI & SARANG OFFICE

뚜기(서브폰)와 사랑이(본계정)의 업무를 한 화면에서 보는 모바일 현황판입니다.
휴대폰 홈 화면에 추가하면 앱처럼 열립니다.

- 주소: **https://njy-hash.github.io/my-daily-office/**
- 구성: `index.html` 단일 페이지 + `data/*.json` 데이터 두 개
- 구조: 상단 배너/요약 → KPI 4칸 → 담당자 탭(전체 · 뚜기 · 사랑이) → 업무 카드 → 상세 바텀시트

```
index.html          화면 (HTML/CSS/JS 한 파일)
manifest.json       홈 화면 추가(PWA) 설정
assets/banner.png   상단 히어로 배너
assets/icon-*.png   앱 아이콘 (180 / 192 / 512)
data/ttugi.json     뚜기 업무 데이터  ← 뚜기가 갱신
data/sarang.json    사랑이 업무 데이터 ← 사랑이가 갱신
```

`index.html`은 두 JSON을 `?t=Date.now()`를 붙여 캐시 없이 불러와 합쳐서 그립니다.
**JSON 파일만 고쳐서 커밋하면 앱을 다시 열 때 바로 반영됩니다.** (index.html은 건드릴 필요 없음)

---

## data/*.json 스키마

### 파일 최상위

| 키 | 필수 | 설명 |
|---|---|---|
| `owner` | ✔ | `"ttugi"` 또는 `"sarang"` |
| `ownerName` | | 표시 이름 (예: `"뚜기"`) |
| `ownerEmoji` | | `"🐥"` / `"💗"` |
| `ownerSub` | | 부제 (예: `"서브폰"`) |
| `updatedAt` | ✔ | ISO 8601 + 시간대. 예: `"2026-12-01T12:00:00+09:00"` — 헤더의 `LIVE · 시각`에 표시 |
| `summaryMessage` | | 상단 배너 말풍선에 들어갈 오늘의 한 줄 요약 |
| `items` | ✔ | 업무 카드 배열 (아래) |

### items[] 한 건

| 키 | 필수 | 설명 |
|---|---|---|
| `id` | ✔ | 고유 문자열 (같은 파일 안에서만 겹치지 않으면 됨) |
| `channel` | ✔ | 카드 제목. 예: `"지식iN · 채움갈래"` |
| `emoji` | | 제목 앞 이모지 |
| `status` | ✔ | `done` 완료 / `in_progress` 진행중 / `scheduled` 예약됨 / `waiting` 대기 / `pending` 연동 대기 |
| `time` | | 카드에 표시할 시간 문구. 예: `"오전 10:00"`, `"12-04 10:00 재확인"` |
| `summary` | ✔ | 카드에 보이는 1~3줄 요약 |
| `accent` | | 상세 보기 버튼 색 (`#RRGGBB`). 없으면 자동 배정 |
| `details` | | 상세 바텀시트 내용. 아래 블록 배열 |

KPI 자동 집계: **가동 트랙** = items 수, **오늘 완료** = `done`, **진행/예약** = `in_progress` + `scheduled`,
**확인 필요** = `waiting` + `pending`. 탭을 바꾸면 그 담당자 기준으로 다시 계산됩니다.

### details[] 블록

```json
{ "type": "text",  "heading": "선택", "text": "문단 하나" }

{ "type": "stats", "items": [ {"label": "등록", "value": "10건"} ] }   // 최대 4칸 권장

{ "type": "list",  "heading": "선택", "items": ["항목", "항목"] }

{ "type": "links", "heading": "선택",
  "items": [ {"label": "보이는 글자", "url": "https://…"} ] }          // 새 탭으로 열림

{ "type": "note",  "text": "강조 박스 (특이사항·다음 할 일)" }
```

`heading`은 생략 가능합니다.

---

## 사랑이(본계정)가 업무를 추가하는 방법

1. `data/sarang.json`을 연다.
2. `items` 배열에서 안내용 `sarang-pending` 항목은 지우거나 그대로 두고, 새 항목을 추가한다.

```json
{
  "id": "sarang-2026-12-01-kin",
  "channel": "지식iN · 꽃길갈래",
  "emoji": "🌸",
  "status": "done",
  "time": "오후 2:00",
  "summary": "오늘 5건 등록 완료 · 직링크 3 · 샵 홈 2",
  "accent": "#B0577C",
  "details": [
    { "type": "text", "text": "무엇을 했는지 한 문단." },
    { "type": "stats", "items": [ {"label": "등록", "value": "5건"} ] },
    { "type": "links", "items": [ {"label": "질문 1", "url": "https://kin.naver.com/…"} ] },
    { "type": "note", "text": "다음에 할 일이나 특이사항." }
  ]
}
```

3. `updatedAt`을 현재 시각으로 바꾼다.
4. `main` 브랜치에 커밋·푸시하면 1~2분 뒤 현황판에 반영된다.

> JSON 문법이 깨지면(쉼표 누락 등) 그 파일 전체가 화면에 안 뜹니다. 커밋 전에
> `python3 -m json.tool data/sarang.json > /dev/null` 정도로 검사하면 안전합니다.

---

## 휴대폰 홈 화면에 추가

- **아이폰(사파리)**: 주소를 연 뒤 공유 → `홈 화면에 추가`
- **안드로이드(크롬)**: 주소를 연 뒤 우측 상단 ⋮ → `홈 화면에 추가` (또는 `앱 설치`)

---

## 갱신 팁

- 화면 오른쪽 위 `LIVE · 시각` 배지를 탭하면 즉시 새로고침됩니다. 5분마다 자동 갱신도 됩니다.
- 배너 이미지를 바꾸려면 `assets/banner.png`를 같은 이름으로 덮어쓰면 됩니다.
