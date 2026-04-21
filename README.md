# 광흥교회 QT — 일어나 빛을 발하는 하루

매일 말씀 묵상을 위한 광흥교회 QT 웹서비스입니다.

## 기능

- **오늘의 QT** — 날짜 자동 감지, 본문·묵상·핵심 말씀·질문 표시
- **완료 표시** — 타이틀 바 뱃지로 묵상 완료 확인
- **묵상 노트** — 질문별 답변 입력, 기기에 로컬 저장
- **달력 뷰** — 5~8월 전체 묵상 현황
- **글자 크기 조절** — 보통 / 크게 / 아주 크게
- **123일치 QT 데이터** 내장 (2026년 5월 1일 ~ 8월 31일)

## 기술 스택

- 순수 HTML / CSS / JS (프레임워크 없음)
- 데이터 저장: localStorage (로그인 불필요)
- 배포: Vercel (정적 호스팅)
- 폰트: Google Fonts (Noto Serif KR, Noto Sans KR)

## 파일 구조

```
ghdaily/
├── public/
│   └── index.html       ← 메인 앱 (123일 데이터 내장)
├── data/
│   └── qt_data.json     ← 원본 파싱 데이터 (123개 항목)
├── vercel.json          ← Vercel 배포 설정
└── README.md
```

## 배포

Vercel에 GitHub 저장소를 연결하면 push 시 자동 배포됩니다.

## QT 데이터 구조

`data/qt_data.json`은 PDF QT 자료에서 파싱한 구조화 데이터입니다.

| 필드 | 설명 |
|------|------|
| `date` | 날짜 (예: "5월1일") |
| `bible_ref` | 성경 본문 참조 |
| `body_summary` | 본문 내용 요약 |
| `meditation` | 오늘의 묵상 |
| `daily_meditation` | 핵심 묵상 문장 |
| `questions` | 묵상 질문 (3개) |

## 새 QT 자료 추가

새 PDF가 나오면 파싱 스크립트로 `data/qt_data.json`을 갱신하고,
`public/index.html` 내 `QT_RAW` 배열도 업데이트합니다.

## 라이선스

광흥교회 내부 사용 목적으로 제작되었습니다.
