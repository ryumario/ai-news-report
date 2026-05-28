# 📰 AI 뉴스 리포트 생성기

관심 주제를 입력하면 AI가 자동으로 뉴스 리포트를 생성해주는 대시보드 웹앱입니다.

🔗 **[라이브 데모 보기](https://[your-username].github.io/ai-news-report/)**

---

## 🚀 실행 방법

### 방법 1 — GitHub Pages (온라인)
1. 위 라이브 데모 링크 클릭

### 방법 2 — 로컬 실행
```bash
# 저장소 클론
git clone https://github.com/[your-username]/ai-news-report.git
cd ai-news-report

# index.html을 브라우저에서 열기 (별도 서버 불필요)
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

> 순수 HTML/CSS/JavaScript로 작성되어 **별도 서버나 설치 없이** 바로 실행됩니다.

---

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| **주제 입력** | 자유롭게 관심 주제를 입력하거나 빠른 태그를 클릭 |
| **리포트 생성** | 버튼 클릭 또는 Enter 키로 즉시 리포트 생성 |
| **제목** | 주제에 맞는 뉴스 기사 형식의 임팩트 있는 제목 |
| **핵심 요약** | 주제의 핵심 내용을 3~4문장으로 요약 |
| **주요 키워드** | 관련 키워드 6개를 칩(chip) 형태로 표시 |
| **핵심 인사이트** | 시장·기술·규제 등 3가지 관점의 인사이트 카드 |
| **저장** | 생성된 리포트를 브라우저 localStorage에 저장 |
| **불러오기** | 사이드바에서 저장된 리포트 클릭으로 복원 |
| **복사** | 전체 리포트를 텍스트로 클립보드 복사 |
| **인쇄** | 브라우저 인쇄 기능으로 PDF 저장 가능 |

---

## 🖥️ 스크린샷

> 좌측 다크 사이드바 + 우측 화이트 카드 대시보드 스타일

- **사이드바**: 주제 입력, 빠른 태그, 저장 목록
- **메인 영역**: 리포트 헤더 카드 + 요약/키워드/인사이트 카드 그리드

---

## 🛠️ 기술 스택

- **HTML5** — 시맨틱 마크업
- **CSS3** — CSS Variables, Grid, Flexbox, 애니메이션
- **Vanilla JavaScript** — 외부 라이브러리 없음
- **localStorage** — 클라이언트 사이드 데이터 저장

---

## 📁 파일 구조

```
ai-news-report/
└── index.html   # 전체 앱 (HTML + CSS + JS 단일 파일)
```

---

## 📄 라이선스

MIT License
