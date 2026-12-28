# BIOSTEEL v2 Website (https://bio-steel.kr) — Deployment Releases

바이오스틸(bio-steel.kr) v2 홈페이지 — PC형 7탭 B2B 포털 + 6기둥 LCC 절감 산출기 — 의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 2단계면 끝)

1. 아래 **v2026.12.28-v2 ZIP 5개를 모두** 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다.
   (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀립니다. 다섯 ZIP을 모두 같은 폴더에 풀면 `/www`가 곧바로 사이트 루트가 됩니다.)
2. 압축을 푼 뒤 `https://bio-steel.kr` 에서 7탭(KO/EN)과 문의 폼을 확인합니다.

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 이며 분할 조각(.z01/.part1)이 아닙니다. 업로드 한도(64 MiB) 때문에 파일을 5개 ZIP으로 나눠 담았을 뿐, 다섯 ZIP을 모두 같은 폴더에 풀면 배포본 107개 파일과 100% 동일해집니다.
> 기존 서버의 **`api/config.php`**(DB 비밀번호·관리자 해시 등 서버 설정)는 ZIP에 들어 있지 않으므로 덮어쓰기로 지워지지 않습니다. 기존 문의 훅(`api/inquiry.php`, `admin/`)과 같은 구조입니다.

## 릴리즈 v2026.12.28-v2 (2026-12-28 20:20, **v2.2 갱신 — 01 홍보관 첫 섹션 `1] 탐사 보고서 「세척조의 진실」` 삽입 + 5개 ZIP**) — 바이오스틸 v2 최종본

- Release 페이지: https://github.com/bio-steel/bio-steel-deploy-/releases/tag/v2026.12.28-v2
- ZIP 5개 합계: **230,310,018 B (219.64 MiB)** / 압축 해제 후 **235,619,979 B (224.70 MiB)** — **107개 파일**
- 구성: `index.html` · `robots.txt` · `sitemap.xml` · 검색엔진 소유확인 3개(웹 루트) · `assets/`(css·js·img·video) · `api/` · `admin/` · `sql/`
- 7탭(KO/EN): 01 홍보관 · 02 개요 · 03 기술·연구 · 04 경제성·산출기(LCC 6기둥) · 05 제품 라인업 · 06 현장 실증 · 07 FAQ·문의

### 이번 갱신 내용 (2026-12-28 20:20 — 1] 탐사 보고서 「세척조의 진실」 · 홍보관 서사 순서 · 5개 ZIP)

**1) `1] 탐사 보고서 「세척조의 진실」` — 01 홍보관 맨 첫 번째 서사 섹션으로 삽입 (신규)**

| 파일 | 규격 | 용량 |
|---|---|---:|
| `assets/video/degreasing-truth-docu.mp4` | 4:27 (267.07 s) · 1920×1080 · 30fps · H.264 High · AAC 48kHz stereo · +faststart · **자막 번인 0** (v2) | 37.91 MiB |
| `assets/img/poster-degreasing-truth-docu.jpg` | 1920×1080 포스터 (`preview-01-opening-noir.jpg` 원본) | 0.23 MiB |
| `assets/video/degreasing-truth-docu.srt` | 한국어 자막 61이벤트 (유튜브 CC용) | 5.9 KB |

- 실제 보도·정부·기관 공식 자료 기반의 4막 21장면 탐사 보고서 — ACT 1 반복되는 사고, 보이지 않는 증기 → ACT 2 펄펄 끓는 세척조, 사라지지 않는 폐수와 비용 → ACT 3 조여 오는 법의 그물과 탄소의 청구서 → ACT 4 그런데, 정말 다른 길은 없는 걸까?(28~33℃ 저온탈지) — 엔딩은 공식 보현채우미 `환경의 약속 CIRCLE 100%` CI + `bio-steel.kr`.
- 카드: **16:9 풀HD 피처드 카드**(영상 + 우측 브리핑 패널: `4:27 · 16:9 풀HD` · `탐사 보고서 · BIOSTEEL®` · 요약 · 4칩 · `.srt` 내려받기 버튼) + 아래 **4막 요약 카드 4장** + 출처·가드레일 캡션.
- 검수(v2): 흔들림 **0.0000** (정적 구간 변화 0쌍) · 자막 중복/겹침 **0** · `CASE FILE 01` 잘림 복구 · 오디오 비트 동일 · 공식 CI 상관 1.000 — 40/40 PASS. NDA 수치(pH 13.2 등) 0건 · 금지 브랜드 0건.
- `01 홍보관` 서사 순서 (사용자 확정):
  1. **1] 탐사 보고서 「세척조의 진실」** *(사고·폐수·규제·CBAM)*
  2. **2] BIOSTEEL® 기업 홍보영상** *(28~33℃ 저온탈지 해법 — 한국어 · English · Español · 中文)*
  3. **3] 16:9 풀HD 현장 실증 영상 3편** *(사례편 · 기술원리편 5단계 · 오일 리젝션)*
  4. 제품별 솔루션 영상 7편 *(제품 라이브러리 — 그대로 유지)*
- 섹션 제목에 `1]` `2]` `3]` 번호를 붙이고, 히어로 첫 CTA를 `탐사 보고서 보기`(`#mediaDocu`)로 바꿨습니다. 미니앱에서 `data-bs-href` 섹션 링크가 움직이지 않던 문제도 함께 고쳤습니다(`app.js`).
- JSON-LD `VideoObject` **12건**으로 갱신 — `degreasing-truth-docu`: `duration PT4M27S` · `uploadDate 2026-12-28` · `inLanguage ko` (전 항목 `inLanguage ko` 명시). `<title>`·meta description·keywords도 탐사 보고서를 앞세워 갱신.

**2) 5개 ZIP으로 분할 (새 탐사 보고서 영상 37.91 MiB 추가 → 60 MiB 한도 유지)**

| # | ZIP 파일 | 크기 | SHA256 | 들어 있는 내용 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | 26,971,824 B (25.72 MiB) | `b49a04edfb72e117215eb2fdf6adb92bdf45a6b536bb383bf8c564fedc865133` | 91개 파일 — `index.html`, `robots.txt`, `sitemap.xml`, **소유확인 3개**, `api/`, `admin/`, `sql/`, `assets/css`, `assets/js`, `assets/img`(신규 탐사 다큐 포스터 포함), `assets/video/*.srt`(신규 `degreasing-truth-docu.srt` 포함) |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | 55,364,825 B (52.80 MiB) | `1bcb6a62ceb5224170bfe5f5f40994bc3b3ab5221a4acebc1ed3610b85985332` | 2개 파일 — `degrease-steel-cases.mp4`(2:10), `degrease-steel-principle.mp4`(1:53) |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | 55,121,464 B (52.57 MiB) | `2488712018bea982a3ed56da131c114e206a626d8c14b1d54059f4ec8200d70e` | 4개 파일 — `degrease-oil-rejection.mp4`(1:51) + `biosteel-promo-web-v2.mp4`, `biosteel-promo-en.mp4`, `biosteel-promo-es.mp4` |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 9개 파일 — `biosteel-promo-zh.mp4`, `biosteel-promo-web.mp4` + 제품별 솔루션 영상 7편(`prod-alumin`, `prod-boiler`, `prod-cooling`, `prod-descaler`, `prod-gang`, `prod-sechacin`, `prod-soil`) |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 1개 파일 — **신규** `degreasing-truth-docu.mp4` (4:27 · 1920×1080 풀HD · 37.91 MiB 원본) |

- part2~part4는 이전 part2of4~part4of4와 **바이트 동일**(SHA256 동일)이고, 새로 달라진 것은 **part1 (core)** 과 **part5** 뿐입니다. 예전 `…of4` 4개 자산은 Release에서 내렸습니다.
- 모든 ZIP이 **60 MiB 이하** (최대 53.64 MiB).

다운로드 직링크 (전부 같은 규칙): `https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/<ZIP 파일명>`

- 01: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part1of5-core.zip
- 02: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part2of5-video.zip
- 03: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part3of5-video.zip
- 04: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part4of5-video.zip
- 05: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part5of5-video.zip

### 압축을 풀면 생기는 구조 (`/www` 기준)

```
/www/
  index.html                                  ← 01 core ZIP
  robots.txt · sitemap.xml
  googlea01f797052bb2440.html                  ← Google Search Console 소유확인
  BingSiteAuth.xml                             ← Bing Webmaster Tools 소유확인
  00d8b31474048ea0c2bcd208dc8348e8.txt         ← 네이버 서치어드바이저 소유확인
  api/ (inquiry.php, lib.php, config.sample.php, tools/, logs/)
  admin/ (index.php)
  sql/ (schema.sql)
  assets/
    css/style.css
    js/{i18n.js, lcc-v2.js, app.js}
    img/ (히어로·배경·제품·CI · 16:9 포스터 3장 + 탐사 다큐 포스터 1장)
    video/ (.mp4 16편[16:9 리마스터 3편 + 탐사 보고서 1편 포함] + .srt 자막 12개)
```

### 이전 갱신 내용 (같은 릴리즈, 2026-12-28 16:25 — v2.1 16:9 풀HD 리마스터 3편 + 검색엔진 소유확인 파일 · 4개 ZIP)

**1) 현장 실증 영상 3편 — 세로형(9:16 · 720×1280) → 16:9 풀HD(1920×1080) 리마스터로 교체**

| 파일 | 길이 | 용량 | 내용 |
|---|---|---:|---|
| `assets/video/degrease-steel-cases.mp4` | 2:10 (129.6 s) | 28.21 MiB | 탈지신-강(鋼) 현장 적용 사례편 — 다섯 현장 |
| `assets/video/degrease-steel-principle.mp4` | 1:53 (113.2 s) | 24.80 MiB | 탈지신-강(鋼) 기술원리편 — 5단계 비교 실험 |
| `assets/video/degrease-oil-rejection.mp4` | 1:51 (111.0 s) | 21.06 MiB | 탈지신-유(油) 오일 리젝션 실험편 |

- 포스터 3장(`poster-degrease-steel-cases.jpg` · `poster-degrease-steel-principle.jpg` · `poster-degrease-oil-rejection.jpg`)도 1920×1080 오프닝 훅 프레임으로 교체.
- **01 홍보관 · 06 현장 실증** 두 탭의 시연 카드 3장을 `mv-grid-16x9` / `mv-16x9` **16:9 와이드스크린 카드**로 교체 — 첫 편(현장 적용 사례편)은 전체 폭 피처드 카드(16:9 영상 + 우측 해설 패널), 나머지 두 편은 2열 16:9 카드, 모바일은 1열. 세로 9:16 카드(`mv-vertical`)는 HTML에서 0개.
- 재생시간·해상도 표기 갱신: `1:57→2:10`, `1:41→1:53`, `1:39→1:51` / `720×1280 세로형` → **`1920×1080 풀HD (16:9)`** / JSON-LD `VideoObject` duration **`PT2M10S`·`PT1M53S`·`PT1M51S`**.
- 픽클 미니앱(`d9699c6d-2624-492f-b150-b9e98a0beff3`)도 같은 16:9 카드로 갱신, 나레이션 오디오(m4a) 3편도 새 길이(2:10/1:53/1:51)로 재생성.

**2) 검색엔진 소유확인 파일 3개 — `/www` 루트에 추가 (01 core ZIP 안)**

| 파일 | 크기 | 용도 | 확인 URL |
|---|---:|---|---|
| `googlea01f797052bb2440.html` | 53 B | Google Search Console 소유확인 (HTML 파일) | https://bio-steel.kr/googlea01f797052bb2440.html |
| `BingSiteAuth.xml` | 85 B | Bing Webmaster Tools 소유확인 | https://bio-steel.kr/BingSiteAuth.xml |
| `00d8b31474048ea0c2bcd208dc8348e8.txt` | 32 B | 네이버 서치어드바이저 소유확인 | https://bio-steel.kr/00d8b31474048ea0c2bcd208dc8348e8.txt |

- `UPLOAD-README.txt` · `verification-values.md` 는 웹 루트에 넣지 않았습니다(ZIP에 0개).

**3) 당시 4개 ZIP으로 분할 (v2.2에서 5개 ZIP으로 재분배 — 예전 `…of4` 4개 자산은 내림)**

- 16:9 리마스터 3편 교체로 배포본 전체가 150.94 → 184.49 MiB 로 커져 **4개 ZIP(part1of4 ~ part4of4)** 으로 재분배했었습니다.

### 이전 갱신 내용 (같은 릴리즈, 2026-12-28 15:40 — v2.1 밝은 화이트·스틸 테마)

- **밝은 화이트·스틸 라이트 테마**: 배경 `#F7F9FC` · 흰 카드 `#FFFFFF` · 보더 `#E2E8F0`, 본문 `#0F172A`/`#334155`/`#475569`, 시안-틸 강조 `#0284C7`/`#0891B2`·링크 `#0369A1`/`#0E7490`·골드 `#B45309`/`#C58E2E`. 헤더·7탭 바·푸터는 화이트. 히어로 사진은 밝고 선명하게, 푸터·v1 밴드는 밝은 로열블루-틸 그라디언트. WCAG AA 명암비 본문·라벨·표·칩 모두 ≥ 4.5:1.
- **상단 7탭 내비게이션 `<button>` 전환**: 7탭 탭버튼과 이전/다음 탭을 `<button type="button" data-tab-link="…">`로 바꿔 앱 웹뷰·픽클 호스트의 `<a>` 클릭 가로채기 문제를 해결(미니앱 내부 이동 `<a>` 0개).
- **`51%`·`절감률 50%` 문구 표기 수정**: LCC 산출기 '숨은 비용' 문장의 퍼센트 중복(`51%%`) 제거, 문의 요약 `절감률 50%` 정상 표시. `%%` 잔존 0건.
- 계산 수치·콘텐츠·7탭 구조·LCC 기본값(직접비 45,560,000원 / 총 LCC 239,893,333원 /10만톤)은 v2.0과 동일합니다.

### 검증 기록 (2026-12-28 20:20, 탐사 보고서 삽입 + 5개 ZIP)

- ZIP 5개 모두 `zipfile.testzip()` OK · 엔트리 합계 91+2+4+9+1 = **107개** = `website-v2` 배포 대상 107개 파일과 1:1 일치(누락·중복 0) · 각 엔트리 SHA256이 원본과 일치
- 이전 배포본(4개 ZIP · 104개 파일)과 다른 파일은 **7개** — `index.html`, `assets/css/style.css`, `assets/js/app.js`, `assets/js/i18n.js`, `assets/img/poster-degreasing-truth-docu.jpg`(신규), `assets/video/degreasing-truth-docu.mp4`(신규), `assets/video/degreasing-truth-docu.srt`(신규). 나머지 **100개 파일은 바이트 동일**
- ZIP에 `src/` · `qa/` · `screenshots/` · `miniapp/` · `audit-notes-v2.md` · `README.md` · `UPLOAD-README.txt` · `verification-values.md` · `build*.py` · `package_v22.py` 등 비배포 파일 **0개**
- 모든 ZIP ≤ 60 MiB: 25.72 / 52.80 / 52.57 / 53.64 / 34.92 MiB
- Playwright QA(PC 1440×900 · 모바일 390×844 · KO/EN · 7탭 `<button>` 7/7): 콘솔 오류 **0** · 페이지 오류 **0** · 가로 넘침(overflow) **0** · 깨진 이미지 **0**
- 01 홍보관 섹션 순서 **KO·EN·모바일 모두** `mediaDocu → mediaFilm → mediaDemos → mediaProducts`, 제목 `1] 탐사 보고서 「세척조의 진실」` · `2] BIOSTEEL® 기업 홍보영상` · `3] 16:9 풀HD 현장 실증 영상 (3편)`. 탐사 카드 렌더 비율 **1.778 (16:9)** · `<video width="1920" height="1080">` · `4:27 · 16:9 풀HD` · `.srt` 트랙 `degreasing-truth-docu.srt` · 4막 카드 4장 · 칩 4개. 폭 390~1440 전수(390/768/920/1024/1200/1239/1240/1280/1440)에서도 16:9 유지(≤1239px에서는 영상 위·본문 아래로 쌓임)
- JSON-LD: `VideoObject` 12건 · `degreasing-truth-docu` → `duration PT4M27S` · `uploadDate 2026-12-28` · `inLanguage ko`
- 브랜드 스캔(텍스트): `바이오파머`·`BIOFARMER`·`bio-farmer`·`농업`·`배추`·`쓰리고`·`3GO`·`토드페인트`·`온새미로`·`onsemiro`·`stay home`·`safe home`·`DPF` 모두 **0건** · `%%` **0** · `vertical 9:16`·`세로형` 잔존 **0**
- LCC 기본값 불변(직접비 45,560,000원/10만톤 · 총 LCC 239,893,333원/10만톤) · 문의 자동 작성 449자 · 언어 토글 정상
- 미니앱(픽클 `d9699c6d-2624-492f-b150-b9e98a0beff3`) QA: 45개 파일 · 13.17 MB(페이지 530 KB · 최대 `degreasing-truth-docu.m4a` 1.06 MB) ≤ 한도(80파일/30 MB/5 MB/20 MB) · 7탭 `<button>` 7/7 · `data-bs-href` 버튼 31 · 내부 `<a href="#…">` 0 · 콘솔 오류 0 · overflow 0 · 깨진 이미지 0 · 탐사 나레이션 m4a **267.05 s** · 히어로 `탐사 보고서 보기` → `#mediaDocu` 스크롤 확인
- GitHub 자산 다이제스트 = 로컬 SHA256 일치, 비로그인 `curl -sI -L` **HTTP 200 OK** + `Content-Length` 일치, 익명 다운로드 후 SHA256 일치

### 검증 기록 (2026-12-28 16:25, v2.1 16:9 리마스터 + SEO 파일 반영 후 — 이력)

- ZIP 4개 모두 `zipfile.testzip()` OK · 엔트리 합계 89+2+4+9 = **104개** = `website-v2` 배포 대상 104개 파일과 1:1 일치(누락·중복 0) · 각 엔트리 SHA256이 원본과 일치
- 이전 배포본과 다른 파일은 12개(이번 변경 9개: `index.html`, `assets/css/style.css`, `assets/js/i18n.js`, 16:9 포스터 3장, 16:9 리마스터 mp4 3편 + 신규 소유확인 3개), 나머지 92개 파일은 바이트 동일
- 모든 ZIP ≤ 60 MiB: 25.49 / 52.80 / 52.57 / 53.64 MiB
- Playwright QA(PC 1440×900 · 모바일 390×844 · KO/EN · 7탭 `<button>` 7/7): 콘솔 오류 0 · 페이지 오류 0 · 가로 넘침(overflow) 0 · 깨진 이미지 0 · 16:9 카드 3장 모두 렌더 비율 **1.778 (16:9)**
- 브랜드 스캔(텍스트 35파일): 금지 브랜드·`%%` 모두 **0건**
- GitHub 자산 다이제스트 = 로컬 SHA256 일치, 비로그인 `curl -sI -L` **HTTP 200 OK** + `Content-Length` 일치, 익명 다운로드 후 SHA256 일치
