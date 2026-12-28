# BIOSTEEL v2 Website (https://bio-steel.kr) — Deployment Releases

바이오스틸(bio-steel.kr) v2 홈페이지 — PC형 7탭 B2B 포털 + 6기둥 LCC 절감 산출기 — 의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 2단계면 끝)

1. 아래 **v2026.12.28-v2 ZIP 3개를 모두** 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다.
   (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀립니다. 세 ZIP을 모두 같은 폴더에 풀면 `/www`가 곧바로 사이트 루트가 됩니다.)
2. 압축을 푼 뒤 `https://bio-steel.kr` 에서 7탭(KO/EN)과 문의 폼을 확인합니다.

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 이며 분할 조각(.z01/.part1)이 아닙니다. 업로드 한도(64 MiB) 때문에 파일을 3개 ZIP으로 나눠 담았을 뿐, 세 ZIP을 모두 같은 폴더에 풀면 배포본 101개 파일과 100% 동일해집니다.
> 기존 서버의 **`api/config.php`**(DB 비밀번호·관리자 해시 등 서버 설정)는 ZIP에 들어 있지 않으므로 덮어쓰기로 지워지지 않습니다. 기존 문의 훅(`api/inquiry.php`, `admin/`)과 같은 구조입니다.

## 릴리즈 v2026.12.28-v2 (2026-12-28, **v2.1 밝은 화이트·스틸 테마 갱신**) — 바이오스틸 v2 최종본

- Release 페이지: https://github.com/bio-steel/bio-steel-deploy-/releases/tag/v2026.12.28-v2
- ZIP 3개 합계: **158,269,216 B (150.94 MiB)** / 압축 해제 후 **160,315,553 B (152.89 MiB)** — 101개 파일
- 구성: `index.html` · `robots.txt` · `sitemap.xml` · `assets/`(css·js·img·video) · `api/` · `admin/` · `sql/`
- 7탭(KO/EN): 01 홍보관 · 02 개요 · 03 기술·연구 · 04 경제성·산출기(LCC 6기둥) · 05 제품 라인업 · 06 현장 실증 · 07 FAQ·문의

### v2.1 변경 내용 (2026-12-28 15:40 갱신 — **01 ZIP만 변경, 02·03 ZIP은 바이트 동일 유지**)

- **밝은 화이트·스틸 라이트 테마**: 배경 `#F7F9FC` · 흰 카드 `#FFFFFF` · 보더 `#E2E8F0`, 본문 `#0F172A`/`#334155`/`#475569`, 시안-틸 강조 `#0284C7`/`#0891B2`·링크 `#0369A1`/`#0E7490`·골드 `#B45309`/`#C58E2E`. 헤더·7탭 바·푸터는 화이트. 히어로 사진은 밝고 선명하게, 푸터·v1 밴드는 밝은 로열블루-틸 그라디언트. WCAG AA 명암비 본문·라벨·표·칩 모두 ≥ 4.5:1.
- **상단 7탭 내비게이션 `<button>` 전환**: 7탭 탭버튼과 이전/다음 탭을 `<button type="button" data-tab-link="…">`로 바꿔 앱 웹뷰·픽클 호스트의 `<a>` 클릭 가로채기 문제를 해결(미니앱 내부 이동 `<a>` 0개).
- **`51%`·`절감률 50%` 문구 표기 수정**: LCC 산출기 '숨은 비용' 문장의 퍼센트 중복(`51%%`) 제거, 문의 요약 `절감률 50%` 정상 표시. `%%` 잔존 0건.
- 계산 수치·콘텐츠·7탭 구조·LCC 기본값(직접비 45,560,000원 / 총 LCC 239,893,333원 /10만톤)은 v2.0과 동일합니다.
- 바뀐 파일은 **01 ZIP 안의 3개 파일**(`index.html` · `assets/css/style.css` · `assets/js/app.js`) 뿐이며, 02·03 ZIP(영상 13편)은 v2.0 업로드분과 SHA256이 같아 그대로 두었습니다.

| # | ZIP 파일 | 크기 | SHA256 | 들어 있는 내용 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of3-core.zip` | 57,393,389 B (54.73 MiB) | `9a2ee88ab229795a6f7bf8c3a5dfba367aa6d185fb634d85cc80587418b8883a` | 88개 파일 — `index.html`, `robots.txt`, `sitemap.xml`, `api/`, `admin/`, `sql/`, `assets/css`, `assets/js`, `assets/img`(8K 히어로·배경·제품·CI 포함), `assets/video/*.srt`, 06 현장 실증 영상 2편(`degrease-steel-cases.mp4` · `degrease-steel-principle.mp4`) ← **v2.1로 갱신** |
| 02 | `biosteel-web-v2-2026-12-28-part2of3-video.zip` | 55,399,515 B (52.83 MiB) | `dc4d0dd1421053f26dd615989948dcf3323a5c851ee9e97af86b49f3289b814f` | 5개 파일 — `assets/video/` 기업 홍보·표면과학 영상 5편: `degrease-oil-rejection.mp4`, `biosteel-promo-es.mp4`, `biosteel-promo-web-v2.mp4`, `biosteel-promo-en.mp4`, `biosteel-promo-zh.mp4` (변경 없음) |
| 03 | `biosteel-web-v2-2026-12-28-part3of3-video.zip` | 45,476,312 B (43.37 MiB) | `0d90574ec810c7eba14108ffb8a0fee918ab7ff459e902f44068b34905416c0a` | 8개 파일 — `assets/video/` 기업 홍보·제품 영상 8편: `biosteel-promo-web.mp4`, `prod-alumin.mp4`, `prod-boiler.mp4`, `prod-cooling.mp4`, `prod-descaler.mp4`, `prod-gang.mp4`, `prod-sechacin.mp4`, `prod-soil.mp4` (변경 없음) |

다운로드 직링크 (전부 같은 규칙): `https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/<ZIP 파일명>`

- 01: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part1of3-core.zip
- 02: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part2of3-video.zip
- 03: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part3of3-video.zip

### 압축을 풀면 생기는 구조 (`/www` 기준)

```
/www/
  index.html                                  ← 01 ZIP
  robots.txt · sitemap.xml
  api/ (inquiry.php, lib.php, config.sample.php, tools/, logs/)
  admin/ (index.php)
  sql/ (schema.sql)
  assets/
    css/style.css
    js/{i18n.js, lcc-v2.js, app.js}
    img/ (히어로·배경·제품·CI 등)
    video/ (.mp4 15편 + .srt 자막)
```

### 검증 기록 (2026-12-28 v2.1 갱신)

- ZIP 3개 모두 `zipfile.testzip()` OK · 엔트리 합계 101개 = `website-v2` 배포 대상 파일 101개와 1:1 일치(누락·중복 0) · 각 엔트리 SHA256이 원본과 일치
- v2.0 대비 바뀐 파일 3개(`index.html` · `assets/css/style.css` · `assets/js/app.js`, 모두 01 ZIP) / 나머지 98개 파일·02·03 ZIP은 바이트 동일
- ZIP에 `src/` · `qa/` · `screenshots/` · `miniapp/` · `audit-notes-v2.md` · `README.md` 등 비배포 파일 0개
- 브랜드 스캔(텍스트 32파일): `바이오파머`·`BIOFARMER`·`bio-farmer`·`쓰리고`·`3GO`·`토드페인트`·`온새미로`·`onsemiro`·`stay home`·`DPF`·`%%` 모두 **0건**
- GitHub 자산 다이제스트 = 로컬 SHA256 일치, 비로그인 `curl -sI -L` **HTTP 200 OK** + `Content-Length` 일치, 익명 다운로드 후 SHA256 일치
