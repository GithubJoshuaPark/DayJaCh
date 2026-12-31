# DayJaCh

매일 아침 7시(KST) 말씀 루틴의 **일본어(초급)** · **중국어 간체(생초보)** 성경 해설을 모바일 3D 플립 카드, 단어별 토큰 검색, JSON 백업/가져오기, 인쇄용 단어장 PDF로 익히는 정적 웹 학습 앱입니다.

- **공개 URL:** https://githubjoshuapark.github.io/DayJaCh/
- **저장소:** https://github.com/GithubJoshuaPark/DayJaCh

## 주요 기능

- **3D 플립 카드:** 앞면(한글 개역개정 · 영문 NIV 말씀)을 탭하면 뒷면(日本語 / 中文 간체) 해설로 전환됩니다.
- **토큰 단위 검색:** 여러 단어를 띄어 쓰면(`力量 힘 強` 등) 모든 토큰을 포함하는 카드만 즉시 필터링합니다.
- **의미 단위 병음 · 한글 발음:** 중국어 간체는 성조가 표시된 병음(Pinyin)과 한글 발음을 의미 단위로 나란히 제공합니다.
- **JSON 자료 구조 & 동기화:** `data.json`을 자동 병합하며, `···` 메뉴에서 JSON 내보내기·복사·추가(가져오기)가 가능합니다.
- **단어장 PDF 출력:** A4 인쇄 레이아웃(`window.print()`)으로 한국어·일본어·중국어 깨짐 없이 단어장을 PDF로 저장합니다.
- **다국어 · PWA 지원:** `한 / En` 전환(`?lang=ko`, `?lang=en`), 모바일 홈 화면 추가(아이콘·`manifest.webmanifest`), OG/Twitter 미리보기를 기본 제공합니다.

## 아키텍처 & 데이터 흐름

```mermaid
flowchart LR
    A["매일 07:00 말씀 확인"] --> B["일본어 · 중국어 간체 해설 생성"]
    B --> C["data.json 누적 업데이트"]
    C --> D["index.html (GitHub Pages)"]
    D --> E["3D 플립 카드 · 토큰 검색"]
    D --> F["localStorage 캐시 & JSON 입출력"]
    D --> G["A4 단어장 PDF 출력"]
```

## 디렉터리 구조

```text
DayJaCh/
├── index.html             # 단일 진입 정적 웹 앱 (UI/CSS/JS 통합)
├── data.json              # 말씀 카드 누적 JSON 데이터
├── manifest.webmanifest   # PWA 매니페스트
├── apple-touch-icon.png   # 180x180 iOS 홈 화면 아이콘
├── icon-192.png           # 192x192 PWA 아이콘
├── icon-512.png           # 512x512 PWA 아이콘
├── favicon-32.png         # 32x32 파비콘
├── og-image.png           # 1200x630 SNS 공유 미리보기
└── README.md
```

## 실행 및 배포

- **로컬 확인:** 정적 파일 서버(`python3 -m http.server 8000`)로 실행 후 `http://localhost:8000/` 접속
- **GitHub Pages 배포:** `main` 브랜치 / `/ (root)` 폴더 배포
- **업데이트 후 이전 화면이 보일 때:** 열려 있는 탭 또는 홈 화면 앱을 완전히 닫았다가 다시 여세요.
