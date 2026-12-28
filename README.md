# BIOSTEEL v2 Website (https://bio-steel.kr) — Deployment Releases

바이오스틸(bio-steel.kr) v2 홈페이지 — PC형 7탭 B2B 포털 + 6기둥 LCC 절감 산출기 — 의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 2단계면 끝)

1. 아래 **v2026.12.28-v2 ZIP 3개를 모두** 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다.
   (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀립니다. 세 ZIP을 모두 같은 폴더에 풀면 `/www`가 곧바로 사이트 루트가 됩니다.)
2. 압축을 푼 뒤 `https://bio-steel.kr` 에서 7탭(KO/EN)과 문의 폼을 확인합니다.

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 이며 분할 조각(.z01/.part1)이 아닙니다. 업로드 한도(64 MiB) 때문에 파일을 3개 ZIP으로 나눠 담았을 뿐, 세 ZIP을 모두 같은 폴더에 풀면 배포본 101개 파일과 100% 동일해집니다.
> 기존 서버의 **`api/config.php`**(DB 비밀번호·관리자 해시 등 서버 설정)는 ZIP에 들어 있지 않으므로 덮어쓰기로 지워지지 않습니다. 기존 문의 훅(`api/inquiry.php`, `admin/`)과 같은 구조입니다.

## 릴리즈 v2026.12.28-v2 (2026-12-28) — 바이오스틸 v2 최종본

- Release 페이지: https://github.com/bio-steel/bio-steel-deploy-/releases/tag/v2026.12.28-v2
- ZIP 3개 합계: **158,267,721 B (150.94 MiB)** / 압축 해제 후 **160,309,730 B (152.88 MiB)** — 101개 파일
- 구성: `index.html` · `robots.txt` · `sitemap.xml` · `assets/`(css·js·img·video) · `api/` · `admin/` · `sql/`
- 7탭(KO/EN): 01 홍보관 · 02 개요 · 03 기술·연구 · 04 경제성·산출기(LCC 6기둥) · 05 제품 라인업 · 06 현장 실증 · 07 FAQ·문의
- 이번 최종본에서 LCC 산출기 문구의 퍼센트 중복 표기 1곳과 문의 요약 문구의 퍼센트 표기를 정리했습니다(계산 수치·디자인 변경 없음).

| # | ZIP 파일 | 크기 | SHA256 | 들어 있는 내용 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of3-core.zip` | 57,391,894 B (54.73 MiB) | `0fc96d83d170f141d96aec00397f00e97b3e3eb440422890cdc89a41ba2cf422` | 88개 파일 — `index.html`, `robots.txt`, `sitemap.xml`, `api/`, `admin/`, `sql/`, `assets/css`, `assets/js`, `assets/img`(8K 히어로·배경·제품·CI 포함), `assets/video/*.srt`, 06 현장 실증 영상 2편(`degrease-steel-cases.mp4` · `degrease-steel-principle.mp4`) |
| 02 | `biosteel-web-v2-2026-12-28-part2of3-video.zip` | 55,399,515 B (52.83 MiB) | `dc4d0dd1421053f26dd615989948dcf3323a5c851ee9e97af86b49f3289b814f` | 5개 파일 — `assets/video/` 기업 홍보·표면과학 영상 5편: `degrease-oil-rejection.mp4`, `biosteel-promo-es.mp4`, `biosteel-promo-web-v2.mp4`, `biosteel-promo-en.mp4`, `biosteel-promo-zh.mp4` |
| 03 | `biosteel-web-v2-2026-12-28-part3of3-video.zip` | 45,476,312 B (43.37 MiB) | `0d90574ec810c7eba14108ffb8a0fee918ab7ff459e902f44068b34905416c0a` | 8개 파일 — `assets/video/` 기업 홍보·제품 영상 8편: `biosteel-promo-web.mp4`, `prod-alumin.mp4`, `prod-boiler.mp4`, `prod-cooling.mp4`, `prod-descaler.mp4`, `prod-gang.mp4`, `prod-sechacin.mp4`, `prod-soil.mp4` |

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

### 검증 기록 (2026-12-28)

- ZIP 3개 모두 `zipfile.testzip()` OK · 엔트리 합계 101개 = `website-v2` 배포 대상 파일 101개와 1:1 일치(누락·중복 0) · 각 엔트리 SHA256이 원본과 일치
- ZIP에 `src/` · `qa/` · `screenshots/` · `miniapp/` · `audit-notes-v2.md` · `README.md` 등 비배포 파일 0개
- 브랜드 스캔(타 사업명·`stay home`·`DPF`·중복 퍼센트 표기): 빌드 산출물 0건
