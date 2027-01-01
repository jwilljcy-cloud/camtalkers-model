# CAMTALKERS MODEL — `model.camtalkers.co.kr`

캠톡커즈 **전속 모델·크리에이터 캐스팅 전용** 매거진형 사이트입니다.
스튜디오 화보 룩북 · 캐스팅 보드(자체 프로젝트 공고) · 전속 혜택 · Model Journal(자동 칼럼) · 비공개 캐스팅 지원 폼으로 구성됩니다.

- 라이브(도메인 연결 후): <https://model.camtalkers.co.kr/>
- GitHub Pages 임시 주소: <https://jwilljcy-cloud.github.io/camtalkers-model/>
- 저장소: `jwilljcy-cloud/camtalkers-model` (public, `main` 브랜치)
- 문의처: 카카오톡 **hi2225** · 본사 대표 직통 **010-6387-7285** · 본사 <https://start.camtalkers.co.kr/>
- DNS: `model` CNAME → `jwilljcy-cloud.github.io` (도메인 관리 권한이 있는 개발자가 1줄 연결)

## 배포 방식

- **GitHub Pages → Source: Deploy from a branch → `main` / `/ (root)`**
  `main`에 커밋·푸시하면 1분 안에 그대로 반영됩니다. 별도 Actions 워크플로는 쓰지 않습니다.
- **커밋 전에 반드시 `python3 build_site.py` 를 실행**해 생성 파일(`columns/*.html`, `columns/index.html`,
  `assets/column.css`, `sitemap.xml`, `robots.txt`, `CNAME`, `index.html`의 JOURNAL 카드)을 최신으로 만든 뒤 함께 커밋합니다.
  (`bash scripts/publish.sh "커밋 메시지"` 가 빌드→커밋→푸시를 한 번에 합니다.)
- `CNAME` 파일(`model.camtalkers.co.kr`)은 빌드가 자동 생성합니다.

## 구조

```
index.html                  홈 (히어로 · 룩북 · CASTING BOARD · 전속 혜택 · JOURNAL · FAQ · 비공개 캐스팅 지원)
build_site.py               정적 빌더 (Python 3 표준 라이브러리만 · 의존성 0)
templates/
  column.html               칼럼 상세 템플릿
  archive.html              칼럼 목록(Model Journal) 템플릿
  article.css               칼럼 · 아카이브 · CTA 스타일 (빌드 시 index.html 스타일에 이어 붙음)
columns/
  posts.json                발행 글 목록(메타데이터 · FAQ). 새 글은 여기에 1개 추가
  md/{slug}.md              본문(마크다운)
  {slug}.html               (자동 생성) 칼럼 상세 — 직접 수정 금지
  index.html                (자동 생성) Model Journal 목록 — 직접 수정 금지
assets/
  hero-model.png · look-01-pure.png · look-02-chic.png · look-03-stage.png   화보 4종 (원본 · <picture> 폴백)
  taipei-booth.png          2027 대만 CooMIC 5 공고 썸네일 (원본 · 폴백)
  webp/*.webp               같은 사진의 WebP q80 (최대 폭 1080px) — 홈은 <picture>로 이쪽을 먼저 전송
  og-cover.jpg              OG/Twitter 공유 이미지 (1200×630)
  logo.png · logo-96.png · logo-160.png · favicon.png   공식 CAMTALKERS 로고
  column.css                (자동 생성) 홈 스타일 + article.css
favicon.ico · sitemap.xml · robots.txt · CNAME   (자동 생성)
.nojekyll                  GitHub Pages Jekyll 비활성화
scripts/publish.sh          빌드 + 커밋 + 푸시 헬퍼
```

## CASTING BOARD (자체 프로젝트 공고) 관리

`index.html` 의 `#casting` 섹션이 공고 보드입니다. 외부 백엔드 없이 정적으로 동작합니다.

- **필터 칩**: `button.cast-chip[data-filter="all|event|studio|campaign|creator"]` — `전체 / 해외 행사 파견 / 스튜디오 화보 / 브랜드 캠페인 / 전속 크리에이터`.
  클릭하면 `article.cast-card[data-cat]` 중 같은 카테고리만 보이고 `#castingCount`(진행 중 공고 수)가 함께 갱신됩니다.
- **공고 카드 1개**:
  ```html
  <article class="cast-card" data-cat="event" data-job="coomic-taipei">
    … 썸네일 · 태그 · 제목 · 일정/모집/조건 …
    <button class="cast-btn primary" type="button" data-interest="coomic-taipei"
            data-interest-title="2027 대만 타이베이 CooMIC 5 공식 부스 모델 파견">상세 · 지원하기 →</button>
  </article>
  ```
- **상세 · 지원하기 →**: `data-interest` 값과 같은 `option` 을 지원 폼의 `#f-interest`(관심 공고) 셀렉트에서 자동 선택하고,
  `#apply` 로 부드럽게 스크롤한 뒤 해당 항목을 강조합니다. 복사·문자 메시지에도 `· 관심 공고: …` 줄이 함께 들어갑니다.
- 새 공고를 추가할 때는 (1) 카드 마크업 1개 (2) 해당 카테고리 칩 숫자 (3) `#f-interest` 옵션 1개 (4) `#castingCount` 기본값을 함께 고칩니다.
- 하단 안내 문구는 **"현재 보드는 캠톡커즈 자체 프로젝트 전용 캐스팅 공고만 게시합니다."** 를 유지합니다(외부 업체 공고 중개 문구 금지).

## 새 칼럼 발행 방법 (딱 2개 파일)

1. `columns/md/{slug}.md` 에 본문을 쓴다.
   - `slug`: 소문자·숫자·하이픈만, 예 `2027-01-04-taipei-comic-stage-prep`
   - 마크다운: `##` 소제목(필수 2개 이상 — CSS가 `01`, `02` 번호를 자동으로 붙임), `###`, 문단,
     `-` 목록, `1.` 번호 목록, `> ` 인용, `**굵게**`, `==크림슨 강조==`, `[링크](주소)`, `---` 구분선
   - 내부 링크: `[비공개 캐스팅 지원](../#apply)`, `[화보 콘셉트](../#lookbook)` (홈은 `../`, `../#앵커` 로 통일 — `../index.html` 금지)
2. `columns/posts.json` 배열에 글 1개를 추가한다.
   ```json
   {
     "slug": "2027-01-04-taipei-comic-stage-prep",
     "kind": "JOURNAL",
     "title": "칼럼 제목",
     "summary": "한 줄 요약(카드·검색결과·메타 description에 그대로 노출).",
     "date": "2027-01-04",
     "updated": "2027-01-04",
     "keywords": ["전속 모델", "모델 캐스팅"],
     "faq": [
       {"q": "질문", "a": "답변"}
     ]
   }
   ```
   - `kind`: `JOURNAL`(모델 저널) · `GUIDE`(준비 가이드) · `NOTICE`(캐스팅 소식) — 생략하면 `JOURNAL`
   - `faq`를 2~3개 넣으면 본문 아래 FAQ 아코디언과 `FAQPage` JSON-LD가 자동 생성됩니다.
3. `python3 build_site.py` → `python3 build_site.py --check` → 커밋·푸시.

## `--check` 가 검사하는 것

- **금지 표현 0건**: 공개 산출물에 나오면 안 되는 표현 목록은 `build_site.py` 안에 압축 인코딩되어 있고
  (저장소가 공개이므로 목록 원문을 파일에 그대로 두지 않음), 원본·생성물 전체를 검사해 하나라도 걸리면 빌드를 차단합니다.
  `시급`·`수수료`·`정산`·`급여` 처럼 일반 모집 사이트 문구는 오류는 아니지만 경고로 표시합니다.
- **깨진 링크 0건**: 모든 `href`/`src`(상대 경로·앵커)와 `og:image` 파일 존재 여부.
- **메타 누락 0건**: title · description · canonical · OG/Twitter · viewport · `lang="ko"` · JSON-LD 파싱 및 필수 노드
  (홈: Organization + WebSite / 칼럼: + Article + BreadcrumbList + FAQPage / 목록: + CollectionPage).
- **산출물 최신 여부**(`--check`): 생성 파일이 `build_site.py` 결과와 같은지.
- sitemap.xml URL 누락 · robots.txt Sitemap 주소 · CNAME 값.

## 콘텐츠 규칙 (요약)

- 톤: 화이트 `#FFFFFF` · 크림슨 `#C71E36` · 차콜 `#292929` · 라이트그레이 `#F3F3F3`, Pretendard + Bodoni Moda 에디토리얼 매거진.
- 주제: 전속 모델 · 스튜디오 화보 · 퍼스널 브랜딩 · 2027 대만 CooMIC 5 · 일본 프로젝트 · 비공개 캐스팅.
- 캐스팅 보드: 캠톡커즈 자체 프로젝트 공고만 게시(해외 행사 파견 · 스튜디오 화보 · 브랜드 캠페인 · 전속 크리에이터).
- 일반 모집 사이트(`start.camtalkers.co.kr`)의 시급·정산·수수료 중심 문구는 쓰지 않습니다.
- 독점성 문구는 `오직 캠톡커즈에서만`, 푸터 하단에 `일부 화보는 콘셉트 이해를 돕기 위한 에디토리얼 샘플입니다.` 한 줄.
- 지원 폼은 백엔드 없이 동작합니다: 입력 내용을 한 통의 메시지로 **복사 → 카카오톡(`hi2225`) 열기**, 문자(`010-6387-7285`) 전송 링크.
  실제 전송 없이 "접수 완료"처럼 보이는 문구는 넣지 않습니다.

## QA

`work/model-pages-qa/qa.py` — Playwright로 메인·칼럼·목록을 모바일(390×844)·데스크톱(1440×900)에서 렌더해
스크린샷 저장, 콘솔 오류 · 가로 넘침 · 금지 표현 · 링크/버튼 동작을 확인합니다.
