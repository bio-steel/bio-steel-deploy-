# BIOSTEEL v2 Website (https://bio-steel.kr) — Deployment Releases

바이오스틸(bio-steel.kr) v2 홈페이지 — PC형 **5탭** B2B 포털(v4.5 · 2026-12-31, 5탭 다이어트) + 6기둥 LCC 절감 산출기 — 의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 2단계면 끝)

1. 아래 **v2026.12.28-v2 ZIP 7개(`part1of7`~`part7of7`)를 모두** 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다.
   **(v4.5(2026-12-31 · 최신): `02 기술·연구` 탭 삭제 → 5탭 재번호(`01 홍보관` · `02 경제성·산출기` · `03 제품 라인업` · `04 현장 실증` · `05 FAQ·문의`) + 알짜 카드 2개 이식 · 새 공식 병기형 `BIOSTEEL®` 로고(딥 레드 + `보현채우미(주) 바이오스틸 사업부`) 전면 통일 · `세차신_카탈로그` 49.36 MB→12.02 MB · `lcc-guide-ko.mp4` CBAM 발음 「씨비에이엠」 수정 · `field-evidence-v4-ko.mp4`·OG·데모 3편 새 로고 — 배포 **142개 파일 · 311.50 MiB** · **ZIP 7개 전부 교체**. 아래 「v4.5 최종 안내」를 보세요.)**
   **(v4.4.1(2026-12-30): 잔여 문구 2건 정리 — `05 현장 실증` 「실험 6종」 04번 카드를 v4.4 다큐와 같은 **「친수성 표면 기준」**으로 교체 · 01 홍보관·02 기술·연구 캡션의 「제3자 공인 시험성적서」 문구를 **「고객 설비에서 12주 현장 파일럿으로 직접 다시 잽니다」**로 정리. 바뀐 파일은 `index.html` 1개뿐 — **`part1of7-core.zip` 1개만** 새로 받아 덮어쓰면 됩니다(나머지 6개 ZIP은 v4.4와 바이트 동일). 아래 **「v4.4.1 최종 안내」**를 보세요.)**
   (v4.4(2026-12-30): `05 현장 실증` 플래그십 다큐를 **v3.1 → v4.4**로 교체(4:29.90 · 29장면 · 59문장 · **BGM 0 · VO 단독**) — 파일 **141개** · **346.36 MiB**. ZIP 7개(`part1of7`~`part7of7`) 중 **4개 교체**(`part1of7-core` · `part2of7-catalog` · `part4of7-video` · `part6of7-video`), 3개(`part3of7`·`part5of7`·`part7of7`)는 그대로 — 아래 **「v4.4 최종 안내」**의 표를 보세요.)
   (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀립니다. 일곱 ZIP을 모두 같은 폴더에 풀면 `/www`가 곧바로 사이트 루트가 됩니다.)
2. 압축을 푼 뒤 `https://bio-steel.kr` 에서 **5탭**(KO/EN)과 문의 폼을 확인합니다.

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 이며 분할 조각(.z01/.part1)이 아닙니다. 업로드 한도(64 MiB) 때문에 파일을 7개 ZIP으로 나눠 담았을 뿐, 일곱 ZIP을 모두 같은 폴더에 풀면 배포본 **142개 파일(311.50 MiB)** 과 100% 동일해집니다.
> 기존 서버의 **`api/config.php`**(DB 비밀번호·관리자 해시 등 서버 설정)는 ZIP에 들어 있지 않으므로 덮어쓰기로 지워지지 않습니다. 기존 문의 훅(`api/inquiry.php`, `admin/`)과 같은 구조입니다.

## v4.5 최종 안내 (2026-12-31 — **5탭 다이어트** · **새 공식 병기형 `BIOSTEEL®` 로고** · **12.02 MB 카탈로그** · **CBAM 발음 수정** · ZIP 7개 전부 교체)

- **5탭 다이어트**: `02 기술·연구` 삭제 → **`01 홍보관` · `02 경제성·산출기` · `03 제품 라인업` · `04 현장 실증` · `05 FAQ·문의`** (KO/EN) · 알짜 2개 카드 이식 — `04 현장 실증` 비교표 위 「왜 저온(28~33℃)에서도 기름이 떨어지고 물이 맑게 유지될까요?」 · `02 경제성·산출기` 하단 「중대재해처벌법·산업안전보건법 대응 지원」 · `sitemap.xml` lastmod 2026-12-31
- **새 공식 병기형 `BIOSTEEL®` 로고**(딥 레드 `BIOSTEEL®` + `보현채우미(주) 바이오스틸 사업부`): 헤더·푸터·JSON-LD `Brand.logo`·OG(`og-image.jpg`)·`field-evidence-v4-ko.mp4` 배지/엔딩·데모 3편(`degrease-steel-cases`·`degrease-steel-principle`·`degrease-oil-rejection`)·포스터(`poster-field-evidence-v4.jpg`). 보현채우미 `CIRCLE 100%` 공식 CI는 그대로.
- **`세차신_카탈로그_2026-12-29.pdf`**: 49,356,160 B → **12,019,775 B (11.46 MiB)**
- **`lcc-guide-ko.mp4`**: 76.6~80.5초 CBAM 발음 「씨밤」 → **「씨비에이엠」** (영상 18편 STT 전수 검사 추가 오류 0건)
- 함께 유지(v4.4.1~v4.4.3): 「실험 6종」 04번 카드 「친수성 표면 기준」 · 01 캡션 「고객 설비에서 12주 현장 파일럿으로 직접 다시 잽니다」 · `field-evidence-v4-ko.mp4` 4:29.90 · BGM 0 · VO 단독
- 배포 **142개 파일 · 311.50 MiB (326,635,461 B)** · ZIP 7개 합계 317,548,702 B · **7개 전부 교체** · 검증: `qa/qa_v45.py` PASS fails 0 · 잔여 문구 0 · 원격 자산 7/7 SHA256 일치

| # | ZIP | 크기 | SHA256 | 상태 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of7-core.zip` | 53,462,778 B (50.99 MiB) | `228dcb75f5e44b6fba2831d090bc2a8432bfb60dd673add7daa48336e0d1c3d1` | 교체 (121파일 — `index.html` 5탭 274,912 B · `style.css` · `app.js` · `i18n.js` · `sitemap.xml` · 로고 PNG 2 · `og-image.jpg` · `poster-field-evidence-v4.jpg`) |
| 02 | `biosteel-web-v2-2026-12-28-part2of7-catalog.zip` | 12,132,402 B (11.57 MiB) | `bfdf338b74225fd10c82a75d5f053ef7e4ce83459d3d0cd6ce5863153e87228b` | 교체 (세차신 카탈로그 12.02 MB) |
| 03 | `biosteel-web-v2-2026-12-28-part3of7-video.zip` | 47,342,944 B (45.15 MiB) | `70594df79ead0d315db52fdaf2170caaa4b4a94adefb2d1d09672a2281126ab0` | 교체 |
| 04 | `biosteel-web-v2-2026-12-28-part4of7-video.zip` | 51,233,003 B (48.86 MiB) | `3b3ca604b30b13a0c832fcff3f16f4669a239cbf3b05ecad7179d6dc36bcbf64` | 교체 (`field-evidence-v4-ko.mp4` 새 로고 · `lcc-guide-ko.mp4` CBAM) |
| 05 | `biosteel-web-v2-2026-12-28-part5of7-video.zip` | 52,066,297 B (49.65 MiB) | `51175095c95c208c4e3f0ba258bd65f6e0f330ad8a67258f4535225b211224f7` | 교체 (`degrease-steel-cases.mp4` 새 로고) |
| 06 | `biosteel-web-v2-2026-12-28-part6of7-video.zip` | 51,095,756 B (48.73 MiB) | `4769b5350ae54c15e78f5b369a0d881227806dfb80a9ce79219e4b5d6e6ce488` | 교체 (`degrease-steel-principle.mp4` 새 로고) |
| 07 | `biosteel-web-v2-2026-12-28-part7of7-video.zip` | 50,215,522 B (47.89 MiB) | `65cf3e0b92e07f179d545158e4a9d72a639e2bae6bfd12b9721afec26f490898` | 교체 (`degrease-oil-rejection.mp4` 새 로고) |

- Release 페이지: https://github.com/bio-steel/bio-steel-deploy-/releases/tag/v2026.12.28-v2
- ZIP 목록·해시 원본: `work/biosteel/_release-v2/SHA256SUMS-v4.5.txt` · `release-notes-v4.5.md`

## v4.4.1 최종 안내 (2026-12-30 — **잔여 문구 2건 정리** · 05 「실험 6종」 04번 카드 → 「친수성 표면 기준」 · 01·02 캡션 「제3자 공인 시험성적서」 문구 제거 · **`part1of7-core.zip` 1개만 교체** · 영상 MP4 변경 0건)

사용자 `"고"` 승인에 따라 `bio-steel.kr`(v4.4)에 남아 있던 잔여 문구 2건을 정리했습니다. **바뀐 배포 파일은 `index.html` 1개뿐**이며 영상·이미지·CSS·JS·PDF·sitemap은 v4.4와 바이트 동일합니다.

### 1) 바뀐 문구 (전 → 후)
| 위치 | 전 (v4.4) | 후 (v4.4.1) |
|---|---|---|
| **05 현장 실증 · 「실험 6종」 04번 카드 — 제목** | `04 세척력 비교` / `Cleaning power` | **`04 친수성 표면 기준`** / `Hydrophilic surface check` |
| 04번 카드 — 조건 | `0.3t 강판 · 20℃ ↔ 65℃ · 30초 침지` / `0.3 t steel · 20 °C ↔ 65 °C · 30 s dip` | **`탈지 성공 기준 · 발수(물방울 뭉침) ↔ 친수성(물막 퍼짐)`** / `Degreasing check · water beads (oil left) ↔ water spreads (clean)` |
| 04번 카드 — 관찰 | `20℃에서 씻은 면은 물이 퍼지고, 65℃에서 씻은 면은 물방울이 맺힙니다.` / `At 20 °C the water spreads; at 65 °C it beads. (Early test at 20 °C — standard now 28–33 °C.)` | **`기름이 남으면 물방울이 뭉치고(발수), 탈지가 잘 되면 물막이 고르게 퍼집니다(친수성).`** / `If oil remains the water beads up (hydrophobic); once degreased, it spreads into an even film (hydrophilic).` |
| 04번 카드 — 한계 표기 | `접촉각 수치 미측정 · 현행 28~33℃ 재시험 대상` / `Contact angle not measured · retest at 28–33 °C` | **`정성 관찰 · 접촉각 수치 미측정`** / `Qualitative · contact angle not measured` |
| 05 「실험 6종」 리드 | `유화 vs 콜로이드 미셀화 · 기름 분해·분리 · 억포·소포 · 세척력 · 초음파 · 오일 리젝션 …` | `유화 vs 콜로이드 미셀화 · 기름 분해·분리 · 억포·소포 · **친수성 표면 기준** · 초음파 · 오일 리젝션 …` (EN `cleaning power` → `hydrophilic surface check`) |
| **01 홍보관 · 탐사 보고서 캡션** | `… BIOSTEEL® 수치는 자사 시험·모델 기준이며 제3자 공인 시험성적서는 별도입니다. 자막(.srt)은 …` | `… BIOSTEEL® 수치는 자사 시험·모델 기준이며 **고객 설비에서 12주 현장 파일럿으로 직접 다시 잽니다.** 자막(.srt)은 …` (EN `… are in-house test/model values, re-measured in a 12-week field pilot on your line. …`) |
| **02 기술·연구 · 콜로이드 미셀화 캡션** | `출처: 친환경 저온 탈지제의 주요 기술 (2025.07.09) · 1차 탈지조 카본·유분 90% 이상 제거는 자사 자료 기준이며 제3자 공인 시험성적서는 아직 없습니다. 현장 조건 …` | `출처: 친환경 저온 탈지제의 주요 기술 (2025.07.09) · 1차 탈지조 카본·유분 90% 이상 제거는 자사 자료 기준이며 **고객 설비에서 12주 현장 파일럿으로 직접 다시 잽니다.** 현장 조건 …` (EN `… re-measured in a 12-week field pilot on your line. …`) |

- 04번 카드 문구는 `05 현장 실증 v4.4`의 **S20B 「탈지 성공 기준 — 친수성 표면」** 내레이션·화면과 100% 일치시켰습니다(「기름 잔존 → 발수(물방울 뭉침)」 / 「탈지 성공 → 친수성 표면(물막 퍼짐)」 / 「탈지가 잘 된 표면은 반드시 친수성으로 나옵니다」). 6종 카드 그리드·레이아웃·카운트(6) 구조는 그대로입니다.

### 2) 변경 파일 (배포 대상 141개 중 **1개**)
| 파일 | 전 (v4.4) | 후 (v4.4.1) |
|---|---|---|
| `index.html` | 302,869 B · SHA256 `37c4c96851cc2e1dc3176b8c4219071c5fa4fb180c8646105e508d1a78403984` | **303,011 B (295.9 KB) · SHA256 `4e117b5e1dbcbba29927257cc35dca337abe24bcefd27a42d86515e0f950fdd7`** |
| 그 외 140개 파일 | — | **바이트 동일** (`i18n.js` `5e283767…`, `style.css` `19877038…`, `app.js` `7976cde5…`, `lcc-v2.js` `196740d7…`, `sitemap.xml` `f5e1bb60…`, `robots.txt` `92e09a4a…`, MP4·PDF·이미지·VTT 무변경) |

### 3) 금지어 전수 검사 (재빌드 후 · 2026-12-30)
- `index.html`: `제3자` **0** · `성적서` **0** · `아직 없습니다` **0** · `DX` **0** · `#13` **0** · `0.3t` **0** · `65℃` **0**
- `assets/js/i18n.js`: `제3자` **0** · `성적서` **0** · `아직 없습니다` **0** · `DX` **0** · `#13` **0**
- `HD`: `index.html` 25건 + `i18n.js` 7건 **전부 `풀HD` / `Full HD` / `FULL HD` / `full-HD`(화질 표기)** — 예외 0건
- 미니앱 `index.html`: 위 5개 금지어 모두 **0** (같은 카드·캡션으로 갱신)

### 4) ZIP 7개 (교체 **1개** · 그대로 **6개** · 모두 ≤ 60 MiB)
| # | ZIP | 크기 | SHA256 | 이번 상태 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of7-core.zip` | 53,269,438 B (50.80 MiB) | **`63b8b7e1571e43111e330c3bd7c8798c7a0e77c2a6f5d62be77c82b9f7ab779a`** | **교체** (`index.html` 303,011 B) |
| 02 | `biosteel-web-v2-2026-12-28-part2of7-catalog.zip` | 49,389,761 B (47.10 MiB) | `89005120ec7ff6b1856873a4816ef9e097f5eb05de5e16b0b2e1cd984cc99837` | 그대로 |
| 03 | `biosteel-web-v2-2026-12-28-part3of7-video.zip` | 47,283,540 B (45.09 MiB) | `d8cf45bb87d62d4987c2cbe61e5656e8f95225d6447bced49afeb7bd88975711` | 그대로 |
| 04 | `biosteel-web-v2-2026-12-28-part4of7-video.zip` | 51,388,839 B (49.01 MiB) | `e50c513467cca3322e964f9723a20914f8eb0937204dc50d709a9374e1db1c29` | 그대로 |
| 05 | `biosteel-web-v2-2026-12-28-part5of7-video.zip` | 51,779,121 B (49.38 MiB) | `02267bb7e753ec467407858c16f7087ee79d2f102cd3f5fdbc974f34d0f3b804` | 그대로 |
| 06 | `biosteel-web-v2-2026-12-28-part6of7-video.zip` | 50,840,634 B (48.49 MiB) | `94881f5756d8cea5afc7399bbb624cecc49979d5d49706da36701a16fd350bdd` | 그대로 |
| 07 | `biosteel-web-v2-2026-12-28-part7of7-video.zip` | 50,023,398 B (47.71 MiB) | `be7c0a8e456ae7c4da90b6eebeef0df1dbd3cb34df00d595e2063681f10bf51a` | 그대로 |

→ **`part1of7-core.zip` 하나만** 새로 받아 `/www`에 덮어쓰기(압축 해제)하면 끝입니다. 02~07은 v4.4와 바이트가 같습니다.

### 5) 검증 (2026-12-30)
- **Playwright `qa_v6.py`** — PC1440_KO · MOBILE390_KO · PC1440_EN **PASS fails 0** (콘솔 0 · 6탭 · 카운트 11/5/6/4 · 01 2편 · 02 영상 0 · 05 v4.4 1편 · JSON-LD 17 ↔ html 17 · 금지어 0)
- **Playwright `qa_videobar.py`** — 1440·1280·1024·390 + 미니앱 390: 보이는 플레이어 14개 **failures 0** · `.vp-bar` 겹침 **0px** · 콘솔 0
- **Playwright `qa_miniapp.py`** — 콘솔 0 · 깨진 이미지 0 · 넘침 0 · 6탭 정상
- **스크린샷**: `work/biosteel/website-v2/screenshots/PC1440_05_카드04_친수성_확인.png` (1440×900 · 05 탭 실험 6종 그리드 04번 카드)
- **미니앱** `d9699c6d-2624-492f-b150-b9e98a0beff3` 갱신(53파일 · 16.72 MB) — 뷰어 링크 유지
- **GitHub 릴리즈 `v2026.12.28-v2`**: `part1of7-core.zip`만 `--clobber` 교체 · 비로그인 HTTP 200 · 익명 다운로드 SHA256 일치

## v4.4 최종 안내 (2026-12-30 — **05 현장 실증 플래그십 다큐 v3.1 → v4.4** · 4:29.90 · 29장면 · 59문장 · **BGM 0 · VO 단독** · ZIP 4개 교체)

사용자 승인 `v4.4로 최종 반영 + 김도원 과장님 두 사이트 통합 문자 받기 (추천!)`에 따라, `05 현장 실증`의 대표 플래그십 다큐를 **v4.4**(전환 호흡 · 여운 엔딩 마감, 274/274 ALL PASS)로 교체하고 05 탭의 문구·메타데이터도 함께 갱신했습니다.

### 1) 바뀐 파일 (배포 대상 141개 중 4개 교체 · 3개 삭제)
| 파일 | 내용 |
|---|---|
| `assets/video/field-evidence-v4-ko.mp4` (신규) | **37,399,332 B (35.67 MiB)** · **4:29.90 (269.900초 · 8,097프레임 · 30fps)** · 1280×720 (web720) · H.264 High · AAC 48kHz stereo · −14.6 LUFS · True Peak −2.1 dBFS · **BGM 0 · SFX 0 · VO 단독** · **번인 자막 0** · SHA256 `d5aa47100f8ea94d7715f06233c2f7251a8edc5d195b52af803e638648c7c58b` |
| `assets/video/field-evidence-v4-ko.vtt` (신규) | 4,465 B · **59큐** · 전부 1줄(최대 24자) · **`default` CC 기본 ON** · SHA256 `191ea67e26a8ac3be97d3aa9119b90fbc93e19f73ed968d9a6b8ee894b863988` |
| `assets/img/poster-field-evidence-v4.jpg` (신규) | 1920×1080 · 164,639 B · v4.4 마스터 타이틀 프레임(`V4.4` · `04:29`) · SHA256 `8b54ce350f8177dec0daf988d5c655f0090c73180a41e22e012c873c001fe090` |
| `index.html` (295.8 KB) · `assets/js/i18n.js` · `sitemap.xml` | 05 탭 v4.4 문구(4분 30초 · 29장면 · 59문장 · BGM 0 · 내레이션 단독) · JSON-LD `VideoObject` `duration PT4M30S` · `uploadDate 2026-12-30` · `contentUrl …/field-evidence-v4-ko.mp4` · `thumbnailUrl …/poster-field-evidence-v4.jpg` · 05 탭에서 `제3자`·`성적서`·`아직 없습니다`·`DX`·`#13` 문구 삭제(「정직한 고백」 → 「현장 실측 · 모든 수치는 12주 현장 파일럿으로 다시 잽니다」) · `sitemap.xml` lastmod 2026-12-30 |
| 삭제 3개 | `assets/video/field-evidence-v3-ko.mp4` · `assets/video/field-evidence-v3-ko.vtt` · `assets/img/poster-field-evidence-v3.jpg` |

### 2) v4.4 영상에서 달라진 점 (v3.1 → v4.4)
- **길이 5:28.93 → 4:29.90 (269.900초 · 29장면 · 59문장)** — 같은 강판·같은 기름을 28~33℃로 바꾼 결과를 **원인(유화의 함정 vs 콜로이드 미셀화) → 실험 3연타(기름 분해 · 세 비커 · 초음파 1%) + 친수성 표면 기준(S20B) + 억포·소포 → 현장 5곳(D·G·A·K사·공장 바닥) → 365tCO₂e · 19.8억 → 12주 현장 파일럿 → ENDING** 순서로 한 호흡으로 따라갑니다.
- **BGM 0 · SFX 0 · VO 단독** (−14.6 LUFS · TP −2.1 dBFS) — 배경음악·효과음 완전히 제거.
- **v4.2~4.4 지시 반영 유지**: `DX/HD` 물방울 시험 삭제 · 초음파 `1%` 또렷 · 「제3자 공인 성적서 아직 없습니다」 카드 삭제 후 「12주 현장 파일럿」 풀폭 · **`친수성` 16건**. **v4.4 추가**: 장면 간 호흡(전환 여백 평균 0.708초 + 0.333초 블랙 디졸브) · `S20B` 1.0x 원본 TTS 복원(11.9초) · S29 엔딩 「탈지의 기준을 바꿉니다.」 → 「바이오스틸.」 → `BIOSTEEL®` 딥 레드 워드마크 3.77초 홀드 + 1.2초 페이드아웃.
- **자동 검증 274/274 ALL PASS** (`work/biosteel/field-evidence-v4-scratch-2026-12-29/verification-report.md`) · `DX`/`HD`/`#13`/`제3자`/`성적서`/`아직 없습니다` 0건.

### 3) ZIP 7개 (4개 교체 · 3개 그대로 · 모두 ≤ 60 MiB · 최대 50.80 MiB)
| # | ZIP | 크기 | SHA256 | 이번 상태 | 담은 것 |
|---|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of7-core.zip` | **53,269,438 B (50.80 MiB)** | `42598c63d8f8a480703c8c8dc98ad54873fc7a17c2798d38ec9285bcd3351023` | **교체** | 120개 — `index.html`(v4.4) · `style.css` · `app.js` · `i18n.js` · 이미지 81장(raw 포함) · `api/`·`admin/`·`sql/` · robots/sitemap · 소유확인 3 · `.vtt`/`.srt` 자막 · **`field-evidence-v4-ko.vtt`** · **`poster-field-evidence-v4.jpg`** · `biosteel-promo-web.mp4` · 제안서 PDF |
| 02 | `biosteel-web-v2-2026-12-28-part2of7-catalog.zip` | **49,389,761 B (47.10 MiB)** | `89005120ec7ff6b1856873a4816ef9e097f5eb05de5e16b0b2e1cd984cc99837` | **교체** | 2개 — 공정리스크 설명서 PDF · 세차신 카탈로그 PDF |
| 03 | `biosteel-web-v2-2026-12-28-part3of7-video.zip` | 47,283,540 B (45.09 MiB) | `d8cf45bb87d62d4987c2cbe61e5656e8f95225d6447bced49afeb7bd88975711` | 그대로 | 3개 — `degreasing-truth-docu.mp4`(4:27) · `prod-gang.mp4` · `prod-boiler.mp4` |
| 04 | `biosteel-web-v2-2026-12-28-part4of7-video.zip` | **51,388,839 B (49.01 MiB)** | `e50c513467cca3322e964f9723a20914f8eb0937204dc50d709a9374e1db1c29` | **교체** | 3개 — **`field-evidence-v4-ko.mp4` (v4.4 · 4:29.90 · 35.67 MiB)** · `lcc-guide-ko.mp4` · `prod-alumin.mp4` |
| 05 | `biosteel-web-v2-2026-12-28-part5of7-video.zip` | 51,779,121 B (49.38 MiB) | `02267bb7e753ec467407858c16f7087ee79d2f102cd3f5fdbc974f34d0f3b804` | 그대로 | 4개 — `biosteel-promo-en.mp4` · `degrease-steel-cases.mp4`(2:10) · `prod-cooling.mp4` · `prod-sechacin.mp4` |
| 06 | `biosteel-web-v2-2026-12-28-part6of7-video.zip` | **50,840,634 B (48.49 MiB)** | `94881f5756d8cea5afc7399bbb624cecc49979d5d49706da36701a16fd350bdd` | **교체** | 5개 — TALJICIN-강 TDS 수정본 PDF · 세차신 기술백서 PDF · `biosteel-promo-web-v2.mp4`(KO) · `degrease-steel-principle.mp4`(1:53) · `prod-soil.mp4` |
| 07 | `biosteel-web-v2-2026-12-28-part7of7-video.zip` | 50,023,398 B (47.71 MiB) | `be7c0a8e456ae7c4da90b6eebeef0df1dbd3cb34df00d595e2063681f10bf51a` | 그대로 | 4개 — `biosteel-promo-es.mp4` · `biosteel-promo-zh.mp4` · `degrease-oil-rejection.mp4`(1:51) · `prod-descaler.mp4` |

→ **ZIP 7개를 모두 `/www`에 그대로 덮어쓰기(압축 해제)하면 끝**입니다(`api/config.php`는 ZIP에 없어 기존 서버 설정 보존). 이번에는 **01·02·04·06 네 개 ZIP만 새로 받아 덮어쓰면 되고**, 03·05·07은 그대로입니다.

### 4) 검증 (2026-12-30)
- **파일**: 141개 · 346.36 MiB · ZIP 7개 각 `zipfile.testzip()` OK · 엔트리 SHA256 = `website-v2` 원본 일치 · 7개를 한 폴더에 풀면 141개 파일과 100% 일치 · 모든 ZIP ≤ 60 MiB
- **GitHub 릴리즈 `v2026.12.28-v2`**: 4개 ZIP(`part1of7·part2of7·part4of7·part6of7`) `--clobber` 교체 · 나머지 3개는 기존 자산 그대로(digest 일치) · **비로그인 다운로드 HTTP 200** · 익명 다운로드 SHA256 = 로컬 SHA256 **7/7 일치**
- **Playwright `qa_v44.py`** — PC 1440×900 · 1280×720 · 모바일 390×844 · 미니앱 390×844 **PASS fails 0**: 콘솔 오류 0 · 이미지/영상/VTT HTTP 4xx 0 · `.vp-bar` 겹침 **0.00px** · 네이티브 controls 0 · **`field-evidence-v4-ko.mp4` 실제 재생 duration 269.900초** · CC 1트랙 `showing` · activeCues **1큐 · 1줄(21자)** · `cuesTotal 59` · JSON-LD `PT4M30S` · `uploadDate 2026-12-30` · 05 탭 `DX/#13/제3자/성적서/아직 없습니다/v3.1/5:29` 0건 · `HD`는 `풀HD/Full HD`만 · 스크린샷 `work/biosteel/website-v2/screenshots/PC1440_05_v44_반영확인.png` · `MINIAPP390_05_v44_반영확인.png` → `qa/qa-v44-report.json`
- **Playwright `qa_v6.py`** — PC 1440 KO / 모바일 390 KO / PC 1440 EN 6탭 전수 **PASS fails 0** (01 2편 · 02 영상 0 · 05 v4.4 1편 + 데모 3편 · JSON-LD 17 ↔ html 17 · CC default ON = truth-docu · field-evidence-v4-ko · lcc-guide-ko만)
- **Playwright `qa_videobar.py`** — 1440·1280·1024·390 + 미니앱 390: 보이는 플레이어 14개 전부 failures 0 · 겹침 0px · 네이티브 controls 0 · 콘솔 오류 0
- **미니앱 `d9699c6d-2624-492f-b150-b9e98a0beff3` 갱신**: 53파일 · 16.72 MB · 오디오 17편(`field-evidence-v4-ko.m4a` 1.07 MB 포함) · 포스터 `poster-field-evidence-v4.jpg` · `qa_miniapp.py` 통과(콘솔 0 · 깨진 이미지 0 · 넘침 0)
- `package-report.json`(v4.4) 갱신 · 이전 v4.2 표는 `package-report-v42.json` 보관

## v4.2 최종 안내 (2026-12-29 밤 — **중복 ZERO 최종**: 01 홍보관 **2편** · 02 기술·연구 **영상 0편** · 05 현장 실증 **v3.1** 1편 · **ZIP 7개(`part1of7`~`part7of7`) 전부 새로 받기**)

사용자 승인 `✨ 완벽! 5곳 수정 + 01(2편)·02(영상 없음)·05(v3.1 1편)으로 깔끔 확정 (추천!)`에 따라 **현장 실증 v3.1**(5곳 과학·시각 수정본, KO)을 `05 현장 실증`의 유일한 대표 영상으로 올리고 01·02·05의 중복을 모두 정리했습니다.

### 1) 탭별 최종 배치 (확정)
| 탭 | 영상 | 변경 |
|---|---|---|
| **01 홍보관** | **2편** — ① 탐사 보고서 「세척조의 진실」 ② BIOSTEEL® 기업 홍보영상 4개 국어(한·영·스·중) | ③ 현장 실증 v2 플래그십 다큐(KO·EN) 카드 **완전 삭제** — `3]` 섹션 수정·삭제, 01은 이제 1]·2]만 |
| **02 기술·연구** | **0편** | `tech-research-ko.mp4/.vtt` 영상 카드·포스터·파일 **완전 제거** → 글·다이어그램(콜로이드 미셀화 · 자연평형루프 · 안전/법적 지원)만 유지 |
| **03 경제성·산출기** | 1편 (`lcc-guide-ko`) | 유지 (LCC 가이드 v2.1 + 시뮬레이터 + 6대 경영가치 워터폴) |
| **04 제품 라인업** | 7편 (`prod-*`) + 세차신 선박·항공·중장비 | 유지 |
| **05 현장 실증** | **v3.1 KO 딱 1편** + 16:9 데모 3편(`degrease-steel-cases` · `principle` · `oil-rejection`) | 구 `field-evidence-v2-ko/en` 삭제 · 11행 비교표 · 12주 파일럿 · PDF 등 유지 |
| **06 FAQ·문의** | — (PDF 5종) | 유지 (원액 pH 13.2/13.5 0건 · TALJICIN-강 TDS 수정본 포함) |

### 2) 바뀐 파일
| 파일 | 내용 |
|---|---|
| `assets/video/field-evidence-v3-ko.mp4` (신규) | **36.95 MiB (38,745,574 B)** · 5:28.93 (328.933초 · 9,868프레임 · 30fps) · 1280×720 (web720) · H.264 High · AAC 48kHz stereo · −14.5 LUFS · True Peak −2.1 dBFS · **번인 자막 0** · SHA256 `e928de9989283f0446ca94456bf15ebdb609e23f6d63f00b0f9ddb6ef96ce9bd` |
| `assets/video/field-evidence-v3-ko.vtt` (신규) | 5,834 B · **79큐** · 전부 1줄(최대 24자) · **`default` CC 기본 ON** · SHA256 `2ed40ba3690e05fba9fbf51fc478b0d0dc34448b428c03721e4360da3d238644` |
| `assets/img/poster-field-evidence-v3.jpg` (신규) | 1920×1080 · 157,265 B · v3.1 마스터 타이틀 프레임 · SHA256 `f527fda573a8b8968f53cd6dea5d87f640c38e9dfbb3f00412fe3f844a7f5f94` |
| `index.html` (295.8 KB) · `assets/js/i18n.js` | 01·02·05 재배치 · **JSON-LD `VideoObject` 17건 = 실제 `<video controls>` 17개와 1:1** · `<title>`·meta·EN i18n(Field Evidence v3.1 · Media Hall 2편) 갱신 |
| 삭제(9개 + raw 4) | `assets/video/tech-research-ko.mp4`·`.vtt` · `field-evidence-v2-ko.mp4`·`.vtt` · `field-evidence-v2-en.mp4`·`.vtt` · `img/poster-tech-research-ko.jpg` · `img/poster-field-evidence-v2.jpg` · `img/raw/` 구 포스터 4장 |

### 3) 현장 실증 v3.1 (KO) — 5곳 과학·시각 수정
1. **유화의 대가(0:31)** — 흐릿한 #11 풀블리드 배경 제거 → 다크 스틸 HUD + 세척조 단면 도식 + 대비 플레이트 위 게이지·숫자(10%→100%)
2. **훅(0:08)** — `#12` 교반 비커 완전 제거 → 무인 고온 세척조 스팀(재현 이미지 · 사람 없음) → 28~33℃ 저온 세척 라인 크로스페이드 (60~80℃ 직관 표시)
3. **결과 ④(2:05)** — VO·화면 모두 "기름이 남으면 표면장력으로 물방울 뭉침(탈지 실패) / 기름이 지워지면 물막이 쫙 퍼짐(탈지 성공·친수성)" · 좌 DX(20℃)·우 HD(65℃) 방향 확정 · 조건 `0.3t 강판 · 자사 20℃ vs 기존 65℃ · 30초 침지 후 수세`
4. **유화 설명(0:28)** — 캡슐·미셀 고리 제거 → 기름과 물·약액이 검고 탁하게 뒤섞여 **층 분리 없음**(탁도 미터 · "탁한 유화액 — 층 분리 ✗ · 다시 꺼낼 수 없음"). 미셀 고리는 바로 다음 `micelled`에만
5. **결론 ④(2:12.6~)** — **"탈지가 잘 된 표면은, 반드시 친수성으로 나옵니다."** 고정 + 물방울 뭉침(탈지 실패) vs 물막 퍼짐(탈지 성공 · 친수성) 비교 도식
- 재스터디 반영: `#20` 크롭으로 상단 자막·하단 구 제품명 라벨 0px · `#28` 15분 정착 결과 구간(894 s~)으로 교체 · A사 교체 전 얼굴·휴대폰 컷 제외(첫 2.2초 와이드 슬로우) · `foam` 장면 자체 라벨 "스틸클리너"→"탈지신-강(鋼)".
- 자동 검증 **177/177 ALL PASS** (`work/biosteel/field-evidence-v3-unified-2026-12-29/verification-report.md`) · BGM/VO 평균 −25.56 dB · 글씨 레이어 0px · AI 사람 0 · `BIOSTEEL®` 단독 엔딩 · 검증 스틸 `check-v31/1_0m31s.jpg` · `2_0m08s.jpg` · `3_2m05s.jpg` · `4_0m28s.jpg` · `5_2m09s.jpg`.

### 4) ZIP 7개 (모든 ZIP 새 내용 · 모두 ≤ 60 MiB · 최대 50.81 MiB)
| # | ZIP | 크기 | SHA256 | 담은 것 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of7-core.zip` | **53,280,491 B (50.81 MiB)** | `0476b926c48682f51b04ff4f6434ec89cd1c004f6c70b10fdc4ea392003f2bae` | 120개 — `index.html`·`style.css`·`app.js`·`i18n.js`·이미지 81장(raw 포함)·`api/`·`admin/`·`sql/`·robots/sitemap·소유확인 3·`.vtt`/`.srt` 자막·`biosteel-promo-web.mp4`·제안서 PDF(01) |
| 02 | `biosteel-web-v2-2026-12-28-part2of7-catalog.zip` | **51,716,117 B (49.32 MiB)** | `76dad2b2f6655fe2c763e1143eb41d9e788764adccf5c95b17df0a31dab4a303` | 2개 — `세차신_카탈로그_2026-12-29.pdf` · `TALJICIN-강_TDS_2026-12-29_수정본.pdf` |
| 03 | `biosteel-web-v2-2026-12-28-part3of7-video.zip` | **47,283,540 B (45.09 MiB)** | `d8cf45bb87d62d4987c2cbe61e5656e8f95225d6447bced49afeb7bd88975711` | 3개 — `degreasing-truth-docu.mp4`(4:27) · `prod-gang.mp4` · `prod-boiler.mp4` |
| 04 | `biosteel-web-v2-2026-12-28-part4of7-video.zip` | **49,042,622 B (46.77 MiB)** | `af9b3e96b4fc804410954b337f4fea665f910271ad308eb1973ef0cdad6e65a1` | 4개 — **`field-evidence-v3-ko.mp4`(v3.1 · 5:29)** · `prod-soil.mp4` · 공정리스크 설명서 PDF · 세차신 기술백서 PDF |
| 05 | `biosteel-web-v2-2026-12-28-part5of7-video.zip` | **51,779,121 B (49.38 MiB)** | `02267bb7e753ec467407858c16f7087ee79d2f102cd3f5fdbc974f34d0f3b804` | 4개 — `biosteel-promo-en.mp4` · `degrease-steel-cases.mp4`(2:10) · `prod-cooling.mp4` · `prod-sechacin.mp4` |
| 06 | `biosteel-web-v2-2026-12-28-part6of7-video.zip` | **52,180,541 B (49.76 MiB)** | `c481be89dd37f9250c5a3f9cb0825fa25d6ca6eb1716fee9b05ab3d1802b4e32` | 4개 — `biosteel-promo-web-v2.mp4`(KO) · `degrease-steel-principle.mp4`(1:53) · `lcc-guide-ko.mp4`(4:02) · `prod-alumin.mp4` |
| 07 | `biosteel-web-v2-2026-12-28-part7of7-video.zip` | **50,023,398 B (47.71 MiB)** | `be7c0a8e456ae7c4da90b6eebeef0df1dbd3cb34df00d595e2063681f10bf51a` | 4개 — `biosteel-promo-es.mp4` · `biosteel-promo-zh.mp4` · `degrease-oil-rejection.mp4`(1:51) · `prod-descaler.mp4` |

→ **7개 ZIP을 모두 `/www`에 그대로 덮어쓰기(압축 해제)하면 끝**입니다(`api/config.php`는 ZIP에 없어 기존 서버 설정 보존).

### 5) 검증 (2026-12-29 밤)
- **파일**: 141개 · 347.63 MiB · ZIP 7개 각 `zipfile.testzip()` OK · 엔트리 SHA256 = `website-v2` 원본 일치 · 7개를 한 폴더에 풀면 141개 파일과 100% 일치(누락·중복 0) · 모든 ZIP ≤ 60 MiB
- **GitHub 릴리즈 `v2026.12.28-v2`**: 옛 `part*of7` 자산 7개 전부 삭제 후 새 7개 업로드(잔존 0) · **비로그인 다운로드 HTTP 200** · 익명 다운로드 SHA256 = 로컬 SHA256 **7/7 일치** · 자산 digest 일치
- **Playwright `qa_v6.py`** — PC 1440 KO / 모바일 390 KO / PC 1440 EN 6탭 전수 **PASS fails 0**: 콘솔 오류 0 · 페이지 오류 0 · 깨진 이미지 0 · 가로 넘침 0 · `.vp-bar` 겹침 0px · 16:9 · **01 홍보관 `section-media-docu` 1 + `section-media-film` 1(영상 5태그 → 보이는 2편) · 02 기술·연구 `<video>` 0 · 05 플래그십 v3.1 1편** · JSON-LD 17 ↔ html 17 (ldOnly/htmlOnly 0) · CC default ON = truth-docu · field-evidence-v3-ko · lcc-guide-ko만 · 금지어 0 · pH 13.2/13.5 0
- **Playwright `qa_videobar.py`** — 1440×900 · 1280×720 · 1024×768 · 390×844 + 미니앱 390×844: 보이는 플레이어 **14개**(01: 2 · 02: 0 · 03: 1 · 04: 7 · 05: 4) 전부 failures 0 · 재생 바 겹침 0px · 네이티브 controls 0 · 콘솔 오류 0
- **미니앱 `d9699c6d-2624-492f-b150-b9e98a0beff3` 갱신**: 52파일+페이지 · 53파일 · 16.95 MB · 오디오 17편(`field-evidence-v3-ko.m4a` 포함) · 6탭 전환·버튼 내비·산출기·문의 핸드오프 통과 · `qa_miniapp.py` 콘솔 0 · 깨진 이미지 0 · 넘침 0
- 스크린샷: `work/biosteel/website-v2/screenshots/PC1440_스틸_6탭_홍보관.png` · `PC1440_스틸_02_기술연구_영상0편.png` · `PC1440_스틸_05_현장실증_v31.png` · `PC1440_스틸_05_현장실증_비교표11행.png` · `PC1440_스틸_05_현장실증_12주파일럿.png` · `PC1440_스틸_06_자료실_PDF5종.png` · `PC1440_스틸_04_제품라인업_중복삭제.png` · `PC1440_스틸_04_세차신_선박항공.png` · `PC1440_스틸_03_경제성_가치워터폴.png` · `PC1440_스틸_02_기술연구_콜로이드미셀화.png` · `PC1440_스틸_02_기술연구_안전법적지원.png`
- `package-report.json`(v4.2) 갱신 · 이전 v4.1 표는 `package-report-v41.json` 보관

## v4.1 최종 안내 (2026-12-29 저녁 — **02 기술·연구 v3 영상 교체** · **ZIP 7개(`part1of7`~`part7of7`) 전부 새로 받기** · 파일명은 v4.0과 동일)

사용자 승인 `👍 이대로 bio-steel.kr 02탭 + GitHub 교체 (추천!)`에 따라 **`02 기술·연구` 핵심 영상**을 **v2 → v3**로 교체했습니다. v4.0 ZIP과 **파일명은 같지만 7개 모두 내용이 바뀌었으니** `/www`에 7개를 모두 새로 받아 그대로 덮어쓰기(압축 해제)해 주세요.

### 1) 바뀐 파일 — 배포 대상 150개 중 **딱 2개**
| 파일 | v2 (이전) | v3 (교체) |
|---|---|---|
| `assets/video/tech-research-ko.mp4` | 15,309,055 B (14.60 MiB) · 2:28.87 · SHA256 `be14facd…9ac2c` | **23,322,306 B (22.24 MiB)** · **2:29.03 (149.033초 · 4,471프레임 · 1280×720 30fps · H.264 High · AAC 48kHz)** · SHA256 **`462af301299bcac290e94ed9bd771b2899a2ae81c8d5d3b0399d1a8b816f6251`** |
| `assets/video/tech-research-ko.vtt` | 2,635 B · 36큐 1줄 · 마지막 큐 `환경의 약속 · 보현채우미` | **2,631 B** · 36큐 1줄(최대 24자) · **마지막 큐 `바이오스틸 · bio-steel.kr`** · SHA256 **`8e27a4b2c839d541acf99cc5594693d96e1bef08ba642c29687cf69057993191`** |

- **나머지 148개 파일은 v4.0과 바이트 동일** — `index.html` · `style.css` · `app.js` · `i18n.js` · 이미지 · PDF 5종 · 다른 영상 15편 모두 그대로입니다. `index.html` · JSON-LD `VideoObject` 의 길이 표기(`PT2M29S` · `2분 29초`)는 v2·v3 모두 2:29라 **HTML 수정 없음**.

### 2) v3 영상에서 달라진 점 (사용자 지시 3건 100% 반영)
- **AI 같은 사람 컷 0컷**: v2의 AI 생성 인물·연구원·작업자 배경 이미지 8장 전부 사용 중단 → 실제 촬영 원본(세척조 액면·교반 비커·3비커 실험 등) + 모션 그래픽으로 교체 (얼굴·손·AI 인물 0).
- **자료화면 정지 컷 → 생동감 있는 모션 그래픽**: 콜로이드 미셀화 연속 애니메이션(수집→미셀 고리→상승→오일층 합류→강판 기름막 감소) · 나노 뷰포트 · 온도 게이지(20→78℃ / 78→30.5℃) · 8시간 주기 다이얼 · 수치 카운트업 · 오일 리젝션 탱크 · 단계별 스태거 등장. 실험 ①·②(`#28` 3비커 · `#18` 오일-수)는 **원인 → 실험 → 결과 → 결론** 4단 구성 유지.
- **깔끔한 BIOSTEEL® 단독 엔딩**: `보현채우미` · `환경의 약속 CIRCLE 100%` · CI 로고 제거 → 화이트 플레이트 + 공식 딥 레드 **BIOSTEEL®** 워드마크 + "탈지의 기준을 바꿉니다." + `bio-steel.kr` (마지막 내레이션도 "바이오스틸."로 교체, 본편 S19 하단 법적 고지는 유지).
- 음량 **−14.5 LUFS** · True Peak −2.1 dBFS · 자막 36큐 전부 1줄 · 번인 자막 0 · 금지어(`보현채우미`·`환경의 약속`·`CIRCLE 100` 포함) 0건.

### 3) ZIP 7개 재배치 (v3 영상이 +7.64 MiB 커져 60 MiB 한도 때문에 파트 구성을 다시 배분 · **이름·개수 그대로 `part1of7`~`part7of7`**)
| # | ZIP | 크기 | SHA256 | 담은 것 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of7-core.zip` | **58,990,591 B (56.26 MiB)** | `fdb9b96d0e8da2b50b003f679c04c57397b4d469ab629ae185e977b71296c331` | 127개 — index.html·css·js·images(raw 8K 포함)·api/admin/sql·robots/sitemap·SEO 확인파일·**vtt 자막(tech-research-ko.vtt 포함)**·`biosteel-promo-web.mp4`·제안서 PDF |
| 02 | `biosteel-web-v2-2026-12-28-part2of7-catalog.zip` | **60,667,420 B (57.86 MiB)** | `19ba698f854022a8a14b4535112f50072464db867b250d1d754df6a377e3a6d0` | 3개 — `세차신_카탈로그_2026-12-29.pdf` · `biosteel-promo-es.mp4` · 공정리스크 설명서 PDF |
| 03 | `biosteel-web-v2-2026-12-28-part3of7-video.zip` | **58,461,035 B (55.75 MiB)** | `27a4ea8eec54e3392e7763c958c26a3a8f3e07d7b70515551d112e058565c147` | 3개 — `degreasing-truth-docu.mp4` · `biosteel-promo-web-v2.mp4` · `biosteel-promo-en.mp4` |
| 04 | `biosteel-web-v2-2026-12-28-part4of7-video.zip` | **61,140,397 B (58.31 MiB)** | `2a250317e761271c355b26e3e0eb8f3ca5bac8eb585d60511c64b7c80861b28e` | 2개 — `field-evidence-v2-ko.mp4` · `degrease-steel-principle.mp4` |
| 05 | `biosteel-web-v2-2026-12-28-part5of7-video.zip` | **57,389,942 B (54.73 MiB)** | `7da0159c41a402abbc8982fa8b847eed87fef03b3ddfc94642d743bf378539d4` | 2개 — `field-evidence-v2-en.mp4` · **`tech-research-ko.mp4` (v3)** |
| 06 | `biosteel-web-v2-2026-12-28-part6of7-video.zip` | **57,946,390 B (55.26 MiB)** | `b3f20bc42803250c61dee4b1a636ef822c3a6f8cc783a46fa24ceb62b6f72401` | 3개 — `degrease-steel-cases.mp4` · `degrease-oil-rejection.mp4` · `세차신_기술백서_2026-12-29.pdf` |
| 07 | `biosteel-web-v2-2026-12-28-part7of7-video.zip` | **60,677,654 B (57.87 MiB)** | `06d37f7eaecf073ec9a9b6743d07cde52d960728c270dae4d764c217b7f78aa6` | 10개 — `biosteel-promo-zh.mp4` · `lcc-guide-ko.mp4` · `prod-*.mp4` 7편 · TALJICIN-강 TDS 최종 수정본 PDF |

→ **7개 ZIP을 모두 `/www`에 그대로 덮어쓰기(압축 해제)하면 끝**입니다(`api/config.php`는 ZIP에 없어 기존 서버 설정 보존). 영상·자막 파일명이 같아 브라우저 캐시가 남으면 **Ctrl+F5** 한 번. 7개 ZIP 합계 **396.04 MiB** · 최대 58.31 MiB(≤ 60 MiB 한도, 최소 여유 1.69 MiB) · 파일 수 150개 · 총 **426,116,226 B (406.38 MiB)**.

### 4) 검증 (2026-12-29)
- **ZIP 7개**: `zipfile.testzip()` OK · 각 엔트리 SHA256 = `website-v2` 원본 일치 · 7개를 한 폴더에 풀면 **150개 파일 · 426,116,226 B**가 배포본과 **해시 100% 일치**(누락·중복·찌꺼기 0) · 모든 ZIP ≤ 60 MiB
- **GitHub 릴리즈 `v2026.12.28-v2`**: 자산 7개 전부 v4.1로 교체(이전 `part*of7` 자산 잔존 0) · **비로그인 HTTP 200** · 익명 다운로드 SHA256 = 로컬 SHA256 일치
- **Playwright `qa_videobar.py`** (1440×900 · 1280×720 · 1024×768 · 390×844 + 미니앱 390×844): 18 players 전부 **failures=0** · 재생 바 겹침 **0px** · 네이티브 `controls` 0 · 콘솔 오류 **0** → `qa/qa-videobar-report.json`
- **02 기술·연구 v3 집중 검증**: `tech-research-ko.mp4` 로드 **duration 149.033초(0:00 / 2:29)** · 1280×720 · `contain` · **CC default ON(showing, 36큐 전부 1줄)** · t=145.9s 활성 큐 **`바이오스틸 · bio-steel.kr`** · 재생 정상(`paused:false`) · 재생 바 겹침 0px · 콘솔 오류 0 → `qa/qa-techres-v3-report.json` · 스크린샷 `screenshots/02_기술연구_v3_엔딩_자막바이오스틸.png` · `screenshots/02_기술연구_v3_카드_엔딩프레임.png`
- `qa_v6.py` PC 1440 KO / 모바일 390 6탭 전수 **PASS fails 0** · `qa_miniapp.py` 통과 (콘솔 오류 0 · 깨진 이미지 0 · 가로 넘침 0)
- **미니앱 `d9699c6d-2624-492f-b150-b9e98a0beff3` 갱신**: 56파일 · 19.13 MB · `tech-research-ko.m4a` **616,251 B · 149.03초 (v3 음성)** · 6탭 전환·버튼 내비·산출기·문의 핸드오프 통과
- `package-report.json`(v4.1) 갱신, 이전 v4.0 표는 `package-report-v40.json` 에 보관

## v4.0 최종 안내 (2026-12-29 — **6탭 다이어트 + 05 현장 실증 v2 + PDF 5종 + 세차신 선박·항공·중장비 + 02 기술·연구 v2 영상** · **ZIP 7개 전부 새로 받기**)

> ⚠️ 이하는 v4.0 시점의 이력입니다 — **최신 ZIP 표·SHA256 은 위 「v4.1 최종 안내」를 보세요.**

사용자가 확정한 「홈피 다이어트」 설계를 그대로 반영했습니다 — **중복 0 · 빈 번호 0의 `01~06` 6탭**으로 재정렬하고, `05 현장 실증 v2` 플래그십 다큐·11행 비교표·12주 파일럿, `02 기술·연구` 콜로이드 미셀화·안전·법적 지원, `03 경제성` 6대 경영가치 워터폴, `06 FAQ·문의` 공식 PDF 5종을 넣었습니다.

### 1) 6탭 구조 (구 `02 개요` 통째 삭제 · 번호 01→06 빈칸 없음)
| 탭 | 내용 |
|---|---|
| **01 홍보관** | 대표 딱 3편 — ① 탐사 보고서 「세척조의 진실」 ② BIOSTEEL® 기업 홍보영상 4개 국어 ③ **현장 실증 v2 플래그십 다큐(KO·EN)** *(구 `3] 16:9 현장 실증 3편`·`제품별 솔루션 영상 7편`은 01에서 삭제)* |
| **02 기술·연구** (구 03) | **유화에서 콜로이드 미셀화로 — 02 기술·연구 v2 영상**(2:28.87 · CC 기본 ON 1줄) · **콜로이드 미셀화(나노 입자화 분산)** 신규 섹션 · **안전·법적 리스크 대응 지원**(중대재해처벌법·산업안전보건법, “면책 보장 아님” 고지) · 기존 R&D·9 STEP·표면과학 |
| **03 경제성·산출기** (구 04) | LCC 가이드 v2.1 + 시뮬레이터 + **6대 경영가치 워터폴**(TCO·OEE·QUALITY·SAFETY·LEGAL RISK·ESG, “현장 실증 전 목표 모델”, **19.8억/365t** 12-17 통일값, 표준 제안서 PDF 20억/1,200t 비교 각주) + 탄소·CBAM |
| **04 제품 라인업** (구 05) | 제품 카드 6종의 **상단 중복 사진 삭제**(영상 플레이어 카드만 한 번) · **세차신 멀티섹터 밴드** — 선박·항공·상용·중장비 8K 무텍스트 실사 3장 + SAN 카드 항공기 사진 교체 |
| **05 현장 실증 v2** (구 06) | **KO 5:34 · EN 5:21 플래그십 다큐**(web720 · 1줄 .vtt 기본 ON) · **11행 비교표** · **실험 6종 + DPF 확장 사례** · **D사·G사(4K CNC)·A사·K사·공장 바닥** · **16:9 데모 3편(단일 소유)** · **12주 파일럿 4단계 + 실측 5항목** · “정직한 고백”(제3자 공인 없음) |
| **06 FAQ·문의** (구 07) | FAQ + **자료실 공식 PDF 5종** + 문의 폼 |

### 2) 새로 넣은 파일 (150개 · 398.73 MiB)
- **영상**: `field-evidence-v2-ko.mp4`(34.07 MiB) · `field-evidence-v2-en.mp4`(33.82 MiB) · `tech-research-ko.mp4`(14.60 MiB · v2) + `field-evidence-v2-{ko,en}.vtt` · `tech-research-ko.vtt`
- **PDF 5종 (`assets/docs/`)**: `BIOSTEEL_탈지신-강_공정리스크관리_제안서.pdf`(484,563 B) · `…_설명서.pdf`(923,751 B) · `세차신_기술백서_2026-12-29.pdf`(5,701,205 B) · `세차신_카탈로그_2026-12-29.pdf`(49,356,160 B) · **`TALJICIN-강_TDS_2026-12-29_수정본.pdf`(3,769,789 B — 19:33 최종본: 헤더·푸터 `BIOSTEEL®` 통일 · 구리 주소 · www.bio-steel.kr · SHA256 `6ca8dbd3720f4e71bd7bbae442c2df9621cde3499289e5bd2c848b9a5971068f`)**
- **이미지**: `poster-field-evidence-v2.jpg` · `poster-tech-research-ko.jpg` · `sechacin-{marine,aviation,heavy}.jpg` · `sechacin-san.jpg`(항공기로 교체) + 8K 마스터 `assets/img/raw/*-8k.jpg` 5장
- **HTML/CSS/JS**: `index.html` · `assets/css/style.css`(portal.css v4.0 블록) · `assets/js/app.js`(6탭 라우터·TAB_ALIAS) · `assets/js/i18n.js`(6탭 meta·`.sr-only` 등)

### 3) 지킨 규칙
- 공식 딥레드 **BIOSTEEL®** 워드마크 + **보현채우미 CIRCLE 100%** CI 그대로
- 전 영상 `.vp` 외부 재생 바(**네이티브 controls 0 · 겹침 0px · 16:9 contain**) — 통제 영상 21개(+인트로 1)
- **CC 1줄 규칙**: `<track default>` 있는 5편(탐사 보고서·field-evidence-v2 KO/EN·tech-research-ko·lcc-guide-ko)만 기본 ON, 나머지 OFF
- 금지어 0건: 타 브랜드·타 사업 / 고객사 실명(동국·구미·광성) / `stay home` / `클로이드`·`아인` / `매우 낮음`(거품) — **거품은 “정성 관찰 · 수치 미측정”**, `#21 억포·소포` 과장 표현 삭제 · **원액 pH 숫자(13.2/13.5) 공개 HTML 0건 → “강알칼리성 · 최신 SDS 기준”**
- JSON-LD `VideoObject` 16건(신규 3: field-evidence-v2 KO/EN·tech-research-ko) · `sitemap.xml` lastmod 2026-12-29

### 4) ZIP 7개 (각 ≤ 60 MiB · **기존 part*of5 5개는 삭제됨**)
| # | ZIP | 크기 | SHA256 | 담은 것 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of7-core.zip` | **58,990,585 B (56.26 MiB)** | `da50f84ce77291476452cb11c1cca68bd91245160aee9188d768d0409b967458` | 127개 — index.html·css·js·images(raw 8K 포함)·api/admin/sql·robots/sitemap·SEO 확인파일·`biosteel-promo-web.mp4`·제안서 PDF |
| 02 | `biosteel-web-v2-2026-12-28-part2of7-catalog.zip` | **59,909,195 B (57.13 MiB)** | `7dc77152ec750975c5794684e0dac1d6635614267f18de1d4ea4b44921906a32` | 2개 — `세차신_카탈로그_2026-12-29.pdf` · `biosteel-promo-es.mp4` |
| 03 | `biosteel-web-v2-2026-12-28-part3of7-video.zip` | **56,282,993 B (53.68 MiB)** | `5d9c58066c28ab6b4d86a2d656b84fbb2c47f60ff4a62b6215bf8e8cb35d68e7` | 3개 — `degreasing-truth-docu.mp4` · `tech-research-ko.mp4` · `세차신_기술백서_2026-12-29.pdf` |
| 04 | `biosteel-web-v2-2026-12-28-part4of7-video.zip` | **58,167,061 B (55.47 MiB)** | `064e131ff7997bc3701b8ed56e66f163c15001f6afc401ddee683a72838d24f5` | 3개 — `field-evidence-v2-ko.mp4` · `degrease-oil-rejection.mp4` · 공정리스크 설명서 PDF |
| 05 | `biosteel-web-v2-2026-12-28-part5of7-video.zip` | **56,319,910 B (53.71 MiB)** | `d34a47114025b87d764ae97a2b0ab2de52643fb6e7033eae142a7b810eb10e51` | 3개 — `field-evidence-v2-en.mp4` · `biosteel-promo-web-v2.mp4` · `biosteel-promo-en.mp4` |
| 06 | `biosteel-web-v2-2026-12-28-part6of7-video.zip` | **59,714,016 B (56.95 MiB)** | `b94842cd6372e29eb0257b4713115e2a359b8e1d74cd02d1aab87ef736c9c73a` | 3개 — `degrease-steel-cases.mp4` · `degrease-steel-principle.mp4` · **TALJICIN-강 TDS 최종 수정본** |
| 07 | `biosteel-web-v2-2026-12-28-part7of7-video.zip` | **57,593,073 B (54.93 MiB)** | `67c5cf8105d719f027025b2d6de50762a6d0c381348dcdcf81dcb5092559f935` | 9개 — `biosteel-promo-zh.mp4` · `lcc-guide-ko.mp4` · `prod-*.mp4` 7편 |

→ **7개 ZIP을 모두 `/www`에 그대로 풀면** 배포본 150개 파일이 완성됩니다(`api/config.php`는 ZIP에 없어 기존 서버 설정 보존). 업로드 후 **HTTP 200 · 전 ZIP SHA256 일치 · 7개 압축 해제 결과가 배포본 150개와 해시 100% 일치**를 확인했습니다.

### 5) 검증 (Playwright · 로컬 HTTP 서버)
- **PC 1440×900 (KO·EN) · Mobile 390×844 (KO) × 6탭 전수**: 콘솔 오류 **0** · 페이지 오류 **0** · 이미지 깨짐 **0** · 가로 넘침 **0** · 탭 6개 `01~06` · 한 번에 패널 1개 · `aria-selected` 정상 → `qa/qa-v6-report.json` **PASS**
- **영상**: `.vp` 21개 — 네이티브 `controls` 0 · 재생 바 겹침 **0px** · 16:9 contain · CC 기본값 5편 ON / 나머지 OFF → `qa/qa-videobar-report.json` (1440/1280/1024/390 + 미니앱 390 전부 failures=0)
- **PDF 5종**: 링크 5개 = 파일 5개 존재(소문자·대소문자 일치) 확인
- **구조 카운트**: 비교표 11행 · 현장 5 · 실험 6 · 파일럿 4단계 + 실측 5 · 자료실 5 · 섹터 3 · 워터폴 6기둥 · 제품 상단 사진 0
- **미니앱 `d9699c6d-2624-492f-b150-b9e98a0beff3`** 갱신: 56파일 · 19.13 MB(한도 80/30,720) · 6탭 전환·버튼 내비·산출기·문의 핸드오프 통과 · PDF 링크는 용량 제한으로 `https://bio-steel.kr/assets/docs/…` 절대 링크
- 증빙 스크린샷: `screenshots/PC1440_스틸_6탭_홍보관.png` · `PC1440_스틸_04_제품라인업_중복삭제.png` · `PC1440_스틸_04_세차신_선박항공.png` · `PC1440_스틸_05_현장실증_v2.png` · `PC1440_스틸_06_자료실_PDF5종.png` (+ 비교표 11행 · 12주 파일럿 · 02 기술연구 v2/미셀화/안전지원 · 03 가치워터폴)

## v3.0 최종 델타 안내 (2026-12-29 17:45 — **part1of5-core.zip 하나만** 덮어쓰기 · BIOSTEEL® 공식 고정 워드마크 로고 반영)

- **바뀐 ZIP은 `part1of5-core.zip` 하나입니다.** 사용자가 2026-12-29 「바이오스틸 이걸로 고정 기억해줘 수정들하고」로 확정한 **BIOSTEEL® 공식 워드마크 로고(딥 레드 #B01F24)** 를 사이트 헤더·푸터에 반영했습니다.
- **공식 로고 이미지**: 사용자 원본 JPEG(`KakaoTalk_20261229_171137771-…jpg`)에서 흰 배경을 색-알파(color-to-alpha) 방식으로 제거한 **투명 PNG 1248×211** — `assets/img/logo-biosteel-official.png` (35,506 B). 안티앨리어싱 경계에 흰 테두리(white halo) 0.
- **반영 위치**:
  - **헤더**: 보현채우미(주) 공식 CI(`ci-bohyun-chaeumi-official.jpg`, 그대로 유지) + 구분선 + **BIOSTEEL® 워드마크 이미지** + `보현채우미(주)` 소제목 — 기존 텍스트 `BIOSTEEL` 자리를 교체. 모바일(≤760px)에서도 워드마크가 보이도록 표시(화면폭별 크기 조정).
  - **푸터**: 보현채우미(주) 공식 CI 판 + 구분선 + **BIOSTEEL® 워드마크 이미지** — 기존 텍스트 `BIOSTEEL` 자리를 교체.
  - **JSON-LD** `Organization.brand.logo` → `https://bio-steel.kr/assets/img/logo-biosteel-official.png`.
  - **CSS** `assets/css/style.css` 끝에 `.brand-wordmark` · `.f-wordmark` 크기/화면폭별(≤1120 / ≤760 / ≤420 / ≤380 / ≤340px) 규칙 추가.
- **유지된 것**: 보현채우미(주) 공식 CI 그대로 · v2.7 외부 재생 바(네이티브 `controls` 0) · v2.8 CC 기본값(단일 자막) · v2.9 새 8K 포스터 16장 · MP4 16편·자막·JS 그대로 — **`part2of5`~`part5of5` 바이트 동일**.
- **바뀐 파일 (part1 107개 중 3개 + 신규 1)**: `index.html` · `assets/css/style.css` · **신규 `assets/img/logo-biosteel-official.png`**. 나머지 103개는 바이트 동일.
- **검증 (Playwright 1440×900 · 390×844 · KO/EN)**: 가로 넘침 0 · 로고 이미지 정상 로드(헤더 142×24 · 모바일 89×15 · 푸터 130×22) · 콘솔/페이지 오류 0 · 이미지 깨짐 0 · 너비 스캔 320~1920px 전 탭 0건. 헤더/푸터 스크린샷 `work/logo-update-2026-12-29/shots/biosteel_*`. `qa/qa.py` · `qa_videobar.py` · `qa_miniapp.py` 전부 통과. 미니앱 `d9699c6d-2624-492f-b150-b9e98a0beff3` 갱신 완료.

| # | ZIP | 크기 | SHA256 | 상태 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | **41,988,076 B (40.04 MiB)** | `363600d606f66473146ce782efcd7c81ca21d9a9fada2ae8dbf27a393ce96614` | **이번에 교체 (v3.0)** · **107개 파일** |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | 56,629,435 B (54.01 MiB) | `3a76b033de8040f87993c6b18eb59df8b3b5f572ea861457b28f4949185edf7f` | 변경 없음 |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | 55,791,490 B (53.21 MiB) | `ce58410a3de6a57e4fe1678fdee6a7e9e716401868fd731fcd1cdd75aaad0d0e` | 변경 없음 |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 변경 없음 |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 변경 없음 |

→ `/www`에 위 **`part1of5-core.zip` 하나만** 받아 기존 파일 위에 그대로 압축 해제(덮어쓰기)하시면 끝입니다. (`api/config.php`는 ZIP에 없어 지워지지 않습니다. 파일명이 같아 브라우저 캐시가 남으면 Ctrl+F5 한 번.)

## v2.9 최종 델타 안내 (2026-12-29 16:40 — **part1of5-core.zip 하나만** 덮어쓰기 · 전 영상 스타트 배경(포스터) 개별 교체)

- **바뀐 ZIP은 `part1of5-core.zip` 하나입니다.** 사용자 신고 「파머·스틸 영상 스타트 배경화면이 ... 너무 써서 많이 보니깐 본거 또보는 느낌이야 · 영상 스타트 배경화면을 각각 내용에 맞게 다르게 만들어줘」에 따라, **바이오스틸 16편 영상의 스타트 배경(포스터)을 영상마다 내용에 맞는 서로 다른 16:9 실사 사진**으로 전부 바꿨습니다.
- **무엇이 문제였나**: ① `promo-poster.jpg` **1장이 기업 홍보영상 4개 국어(한·영·스·중) + 인트로 스플래시에 5번 중복** ② 탐사 보고서·사례편·원리편·오일편·LCC 가이드가 전부 「흰 바탕 + 큰 글씨 카드」 5장으로 서로 비슷 ③ 제품 7편은 제품 사진(`lineup-*.jpg` 1600×1200 4:3 · `product-taljisin-*.jpg` · `sechacin-application.jpg`)을 그대로 포스터로 재사용.
- **새 포스터 16장 (글자·로고·배지 없음 · 8K 마스터 7680×4320 → 웹용 1920×1080 JPEG q84)**:
  - 기업 홍보영상 4개 국어가 **언어별 4장**: KO `promo-poster.jpg`(해 뜨는 철강 공장 코일) · EN `promo-poster-en.jpg`(거대 강철 코일 클로즈업) · ES `promo-poster-es.jpg`(노을 항만 · 배에 선적하는 코일) · ZH `promo-poster-zh.jpg`(로봇 암 · 붉게 달군 강판 라인).
  - 탐사 보고서 `poster-degreasing-truth-docu.jpg`(김이 오르는 탈지조 · 노란 안전선 · 어두운 공장) · 사례편 `poster-degrease-steel-cases.jpg`(자동 코일 세척 라인) · 원리편 `poster-degrease-steel-principle.jpg`(유화 캡슐 매크로) · 오일편 `poster-degrease-oil-rejection.jpg`(기름층이 분리된 유리 실린더) · LCC 가이드 `poster-lcc-guide-ko.jpg`(햇살 드는 임원 회의실 · 공장 전경).
  - 제품 7편은 각각 새 전용 포스터: `poster-prod-gang.jpg`(물세척 중인 강철 코일) · `poster-prod-alumin.jpg`(알루미늄 정밀 부품) · `poster-prod-soil.jpg`(오염 토양 ↔ 복원 토양 단면) · `poster-prod-descaler.jpg`(깨끗해진 열교환기 튜브) · `poster-prod-boiler.jpg`(보일러실) · `poster-prod-cooling.jpg`(햇살 속 냉각탑 수증기) · `poster-prod-sechacin.jpg`(세차장을 나오는 차량).
- **바뀐 파일 (part1 106개 중 17개)**: `index.html`(`poster=""` **17곳** — 홍보 EN/ES/ZH 3 + 제품 7편 × 2곳 = 14 — 의 경로 + `VideoObject` thumbnailUrl 7곳) · 교체 6장(`promo-poster.jpg` · `poster-degreasing-truth-docu.jpg` · `poster-degrease-steel-cases.jpg` · `poster-degrease-steel-principle.jpg` · `poster-degrease-oil-rejection.jpg` · `poster-lcc-guide-ko.jpg`) · **신규 10장**(`promo-poster-en/es/zh.jpg` 3 · `poster-prod-*.jpg` 7). 그 밖에 `build.py`(ZIP 미포함)의 `apply_poster_map()` · `video_jsonld()` 만 수정.
- **안 바뀐 것**: MP4 16편·자막·CSS·JS(`app.js`·`i18n.js`·`lcc-v2.js`)·제품 사진(`lineup-*.jpg`·`product-taljisin-*.jpg`·`sechacin-*.jpg`)·`poster-degrease-*` 외 이미지 전부 **바이트 동일** · v2.7 외부 재생 바 · v2.8 CC 기본값 그대로. **`part2of5`~`part5of5` 바이트까지 동일 — 다시 받지 않아도 됩니다.**

| # | ZIP | 크기 | SHA256 | 상태 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | **41,952,214 B (40.01 MiB)** | `09d9195cb4f39dd712dbd7862ba9860c19a5e9a2eec704f9de0386c6bc24c67a` | **이번에 교체 (v2.9)** · **106개 파일** |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | 56,629,435 B (54.01 MiB) | `3a76b033de8040f87993c6b18eb59df8b3b5f572ea861457b28f4949185edf7f` | 변경 없음 |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | 55,791,490 B (53.21 MiB) | `ce58410a3de6a57e4fe1678fdee6a7e9e716401868fd731fcd1cdd75aaad0d0e` | 변경 없음 |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 변경 없음 |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 변경 없음 |

→ `/www`에 위 **`part1of5-core.zip` 하나만** 받아 기존 파일 위에 그대로 압축 해제(덮어쓰기)하시면 끝입니다. (`api/config.php`는 ZIP에 없어 지워지지 않습니다. 브라우저 캐시가 남으면 Ctrl+F5 한 번. 새 포스터 파일명은 같으므로(`promo-poster.jpg`, `poster-*.jpg`) 서버 덮어쓰기만으로 바로 바뀝니다.)

- **검증 (Playwright · 로컬 HTTP 서버 · 1440×950 · 7탭)**: 바이오스틸 16편 포스터 **16/16 디코드(1920×1080)** · 영상별 포스터 중복 **0** · 기업 홍보영상 4개 국어가 한 장을 공유하던 것 **0**(언어별 4장) · 보이는 이미지 깨짐 0 · 콘솔 오류 0 · 페이지 오류 0 · HTTP 4xx/5xx 0 → `work/poster-audit-2026-12-29/poster-qa-report.json`. 정적: `index.html`의 `poster=""` 27곳 중 16개 포스터 전부 실재 · **중복 MD5 0** · 교차 브랜드 0.
- **미리보기**: 전/후 콘택트 시트 `work/poster-audit-2026-12-29/bs_posters_before.jpg` · `bs_posters_after.jpg`. 8K 마스터 `work/poster-masters-2026-12-29/masters/biosteel/`.

## v2.8 최종 델타 안내 (2026-12-29 15:40 — **part1of5-core.zip 하나만** 덮어쓰기 · 자막 이중 표시(CC 강제 켜짐) 수정)

- **바뀐 ZIP은 `part1of5-core.zip` 하나입니다.** 2026-12-29 1차 외부 재생 바(v2.7)의 `initVideoPlayers()` 가 WebVTT `<track>` 이 있는 영상에 `ccTrack.mode = "showing"` 을 강제로 걸어, 영상에 이미 새겨진(번인) 자막 위에 WebVTT 자막이 겹쳐 **자막이 두 줄로 보이던 문제**를 고쳤습니다 (사용자 신고: 「파머·스틸 홈피 영상 모두 체크 자막이 하나만 나와야지」).
- **수정 내용 (`assets/js/app.js` · `index.html`)**:
  - 강제 `showing` 삭제 — `.vtt` 캡션 트랙만 사용, **한 번에 한 트랙만 `showing`**(나머지는 `disabled`). CC 기본값은 **OFF** 이고, `<track default>` 가 붙은 영상(또는 `data-cc-default="on"`)만 기본 ON 입니다.
  - **번인 자막이 없는 영상 2편 → CC 기본 ON (한국어 자막 1줄)**: ① `1] 탐사 보고서 「세척조의 진실」` — `degreasing-truth-docu.vtt` **신규**(WebVTT 61큐 · 기존 `.srt` 를 WebVTT로 변환, `<track default>` 로 연결 · `.srt` 내려받기 링크는 그대로) ② `04 경제성·산출기 가이드` — `lcc-guide-ko.vtt` 67큐 그대로 `default`.
  - **번인 자막이 있는 기업 홍보영상 4개 국어**(`biosteel-promo-web-v2.mp4` · `-en` · `-es` · `-zh`) → CC 기본 OFF · 해당 `<track>` 은 `.srt`(내려받기·유튜브용)라 브라우저 캡션 트랙으로 쓰지 않고 CC 버튼을 띄우지 않습니다 → **화면에는 번인 자막 1줄만**.
  - CC 버튼을 누르면 OFF ↔ ON (트랙 1개 영상은 단순 토글), `aria-pressed`·`aria-label`(자막 켜기/끄기 · KO/EN) 동기화. `loadedmetadata`·`play` 때도 상태를 다시 고정.
- **바뀐 파일 (part1 96개 중 3개)**: `index.html` (탐사 보고서 `<track>` → `degreasing-truth-docu.vtt` `default` · CC 버튼 2개 상태) · `assets/js/app.js` (CC 로직) · **신규 `assets/video/degreasing-truth-docu.vtt`** (5,955 B · 61큐). 나머지 93개 + part2~5의 mp4 16개 = **바이트 동일**.
- `part2of5-video.zip` · `part3of5-video.zip` · `part4of5-video.zip` · `part5of5-video.zip` 는 **바이트까지 동일 — 다시 받지 않아도 됩니다.**

| # | ZIP | 크기 | SHA256 | 상태 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | **37,080,014 B (35.36 MiB)** | `0ec17113265204eb488a01ef70e988e1e87227265ce966a2592f25ffb2bc452d` | **이번에 교체 (v2.8)** · **96개 파일** |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | 56,629,435 B (54.01 MiB) | `3a76b033de8040f87993c6b18eb59df8b3b5f572ea861457b28f4949185edf7f` | 변경 없음 |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | 55,791,490 B (53.21 MiB) | `ce58410a3de6a57e4fe1678fdee6a7e9e716401868fd731fcd1cdd75aaad0d0e` | 변경 없음 |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 변경 없음 |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 변경 없음 |

→ `/www`에 위 **`part1of5-core.zip` 하나만** 받아 기존 파일 위에 그대로 압축 해제(덮어쓰기)하시면 끝입니다. (`api/config.php`는 ZIP에 없어 지워지지 않습니다.)

- **확인 1 — 01 홍보관 「1] 탐사 보고서 「세척조의 진실」」**: 재생하면 아래에 **한국어 자막 한 줄**만 보입니다(CC 버튼 켜진 상태). 자막이 두 겹으로 보이면 브라우저 캐시입니다 — Ctrl+F5.
- **확인 2 — 01 홍보관 기업 홍보영상 4개 국어(KO·EN·ES·ZH)**: 영상에 새겨진 자막 **한 줄**만 보이고, CC 버튼은 표시되지 않습니다.
- **확인 3 — 04 경제성·산출기 가이드 영상**: 한국어 자막 **한 줄** · CC 버튼 켜진 상태.
- **검증 (Playwright · 로컬 HTTP 서버 · 1440×950)** — `work/cc-audit-2026-12-29/verify_cc.py` → `cc-report-bs.json`:
  - 26개 플레이어 전수: 네이티브 `<video controls>` **0** · `.vp-bar` 겹침 **0px** · 콘솔 오류 **0** · 페이지 오류 **0**.
  - `degreasing-truth-docu`: `ko showing` · 61큐 · 자막 구간 중간(1:15 · 2:38 · 3:53)에서 **activeCues 1** → 1줄 · CC `aria-pressed="true"` · 클릭 시 OFF↔ON.
  - `lcc-guide-ko`: `ko showing` · 67큐 · 중간(1:06 · 2:29 · 3:27) **activeCues 1** · CC `aria-pressed="true"` · 클릭 시 OFF↔ON.
  - `biosteel-promo-web-v2` · `-en` · `-es` · `-zh`: CC 버튼 없음 · 트랙 `disabled` · activeCues 0 → **번인 자막 1줄만**.
  - 나머지 19개 플레이어(현장 실증 3편·제품 솔루션 7편 × 탭)는 캡션 트랙 없음 · CC 버튼 없음.
  - 스크린샷: `work/cc-audit-2026-12-29/shots/bs_00_degreasing-truth-docu.png` · `bs_15_lcc-guide-ko.png` · `bs_01_biosteel-promo-web-v2.png` 등.
- **미니앱**: `d9699c6d-2624-492f-b150-b9e98a0beff3` 갱신 완료 (47파일 · 14.37 MB · 새 `app.js` 인라인 · `<track>` 0 · CC 버튼 2개 숨김 · 콘솔 오류 0).
- **GitHub 릴리즈 `v2026.12.28-v2` 자산**: `part1of5-core.zip` digest = 로컬 SHA256 `0ec17113…2bc452d` 일치 · 비로그인 `curl -sIL` **HTTP 200** · Content-Length 37,080,014 · 익명 다운로드 SHA256 일치 · `zipfile.testzip()` OK · 엔트리 96개.

## v2.7 최종 델타 안내 (2026-12-29 12:20 — **part1of5-core.zip 하나만** 덮어쓰기 · 전 영상 외부 재생 바)

- **바뀐 ZIP은 `part1of5-core.zip` 하나입니다.** 전 영상의 재생 바를 영상 «바로 아래» 별도 행으로 옮겨, 크롬/엣지의 회색 재생 바가 포스터·영상 하단 글씨를 가리던 문제를 없앴습니다 (HTML/CSS/JS 3개 파일만 변경 · mp4 0건 변경).
- `part2of5-video.zip` · `part3of5-video.zip`(v2.6 12-29 실증 영상 3편 리마스터 그대로) · `part4of5` · `part5of5` 는 **바이트까지 동일 — 다시 받지 않아도 됩니다.**

| # | ZIP | 크기 | SHA256 | 상태 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | **37,076,798 B (35.36 MiB)** | `e267f85ecca2c25b982792f631e170cbcdaf32cd19486051d79d92ae1ba93daf` | **이번에 교체 (v2.7)** |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | 56,629,435 B (54.01 MiB) | `3a76b033de8040f87993c6b18eb59df8b3b5f572ea861457b28f4949185edf7f` | 변경 없음 (v2.6) |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | 55,791,490 B (53.21 MiB) | `ce58410a3de6a57e4fe1678fdee6a7e9e716401868fd731fcd1cdd75aaad0d0e` | 변경 없음 (v2.6) |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 변경 없음 |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 변경 없음 |

→ `/www`에 위 **`part1of5-core.zip` 하나만** 받아 기존 파일 위에 그대로 압축 해제(덮어쓰기)하시면 끝입니다. (`api/config.php`는 ZIP에 없어 지워지지 않습니다.)
- **확인 1 — 04 경제성·산출기 가이드 영상**: 영상 안에 겹쳐 뜨던 회색 재생 바가 사라지고, 영상 «바로 아래» 짙은 남색 컨트롤 행(▶ 재생 · `0:00 / 4:02` · 탐색 바 · 음소거 · CC · 전체화면)이 따로 놓입니다. 포스터 맨 아래 `고온 가열 60~80°C · 폐수·슬러지 · 배출권 · EU CBAM` 줄이 재생 중에도 100% 보입니다.
- **확인 2 — 01 홍보관(탐사 보고서 · 기업 홍보영상 4개 국어 · 현장 실증 3편 · 제품 솔루션 7편) · 05 제품 라인업(솔루션 영상 7편) · 06 현장 실증(3편)**: 전 영상이 같은 외부 컨트롤 행으로 바뀌었고, 영상은 `object-fit: contain`(16:9 프레임 전체 그대로, 좌우/상하 잘림 없음)으로 표시됩니다. 영상 화면을 클릭하면 재생/일시정지됩니다. (브라우저 캐시가 남으면 Ctrl+F5 한 번)

### 이번 갱신 내용 (2026-12-29 12:20 — v2.7 · 전 영상 외부 재생 바 · 겹침 0px)

- **바뀐 파일 3개** (part1 95개 중): `index.html` 269,423 → **319,757 B** · `assets/css/style.css` 148,087 → **152,087 B** · `assets/js/app.js` 25,014 → **32,891 B**. 나머지 92개 파일 + part2~5의 mp4 16개 = 바이트 동일.
- **구현**: `build.py` `enhance_video_players()` — `<video controls>` **26개**(인트로 스플래시 autoplay 1개는 원래 controls 없음 → 그대로)를 `.vp`(`.vp-stage` 영상 + `.vp-bar` 외부 컨트롤 행)으로 감쌈. 네이티브 `controls` 속성 **0개**.
- **컨트롤 행**: ▶ 재생/일시정지 · 시간(`0:00 / 4:02`, `preload="none"` 영상은 카드에 적힌 길이를 먼저 표시) · 탐색 슬라이더 · 음소거 · **CC**(한국어 WebVTT `.vtt` 자막이 있는 가이드 영상만) · 전체화면. 실제 `<button>`·`range` 라 키보드(Enter/Space·화살표) 동작, ARIA 라벨은 KO/EN 자동 전환. 영상 프레임 클릭 = 재생/일시정지. 전체화면은 `.vp` 래퍼 전체(재생 바 포함).
- **CSS**: `.mv-video, .film-video, .prod-video-el, .lgc-video { object-fit: contain }` · `.mv-16x9.mv-feature .mv-video { height: auto }`(우측 잘림 원인 제거) · `.lgc-video-wrap` flex column(영상+바 세로 배치).
- **미니앱**: `mini-app update d9699c6d-2624-492f-b150-b9e98a0beff3` 완료 (47파일 · 14.37 MB · 페이지 596 KB · m4a 16편 그대로). 미니앱 가이드 영상은 나레이션 오디오 재생 중에도 포스터가 그대로 보이고 하단 스트립 100% 노출(브라우저 고정 회색 바 없음). 미니앱은 자막 트랙이 없어 CC 버튼 숨김.

### 검증 기록 (2026-12-29 12:20, v2.7)

- **Playwright (`qa/qa_videobar.py` → `qa/qa-videobar-report.json`)**: website-v2 1440×900 · 1280×720 · 1024×768 · 390×844(+추가 1920×1080 · 1366×768 · 1280×800 · 768×1024) · miniapp 390×844 — 탭별 활성 플레이어 **23개**(전체 26개 중 비활성 언어 탭 3개 제외) 전수: 네이티브 `controls` **0** · `object-fit: contain` **100%** · 16:9 비율 **100%** · **`bar.top − video.bottom = 0px` → 겹침 0.00px 전수** · 우측 클립 0px · 페이지 가로 넘침 0 · 콘솔 오류 **0** · 페이지 오류 **0**.
- **가이드 영상 상호작용(웹 1440)**: 프레임 클릭 재생(t 0.8s) → 탐색 8s 이동(`0:08 / 4:02`) → 일시정지 → 음소거/해제 → CC 끄기/켜기(67큐, showing↔hidden) → 키보드 Enter 재생/정지 → 전체화면 진입/종료 → EN 라벨(`Play` / `Video playback controls`) 전환 모두 PASS.
- **미니앱 상호작용(390)**: 프레임 클릭 → 재생(t 0.86s) → `0:08 / 4:02` → 일시정지 PASS · 재생 중 겹침 0px(gap 0) · 콘솔 오류 0.
- **스크린샷**: `screenshots/PC1440_04_가이드_재생중_안가림.png`(0:08 재생 중) · `PC1440_04_가이드_5초_하단텍스트_완전노출.png`(5초 Beat A — 사진 속 그 하단 줄) · `MINIAPP390_04_가이드_재생중_안가림.png` · 01 홍보관/05 제품/06 현장 1440·390.
- **기존 QA 재실행**: `qa/qa.py` 콘솔 0 · pageerror 0 · overflow 0 · broken 0 · brand 0 · guide 242.83s · 67큐 / `qa/qa_miniapp.py` 콘솔 0 · overflow false.
- **GitHub 릴리즈 `v2026.12.28-v2` 자산**: `part1of5-core.zip` digest = 로컬 SHA256 `e267f85e…1ba93daf` 일치 · 비로그인 `curl -sIL` **HTTP 200** · Content-Length 37,076,798 · 익명 다운로드 SHA256 일치 · `zipfile.testzip()` OK · 엔트리 95개 · ZIP 안 `index.html` `.vp` 래퍼 26개 · `controls` 0개.

## v2.6 최종 델타 안내 (2026-12-29 11:45 — **part1of5 + part2of5 + part3of5 세 ZIP** 덮어쓰기)

- **바뀐 ZIP은 `part2of5-video.zip` · `part3of5-video.zip`(이번 12-29 실증 영상 3편 교체) + `part1of5-core.zip`(v2.5 최종 가이드 영상·배지 — 아직 안 올리셨다면 함께 올려 주세요. 2026-12-29 11:45 기준 실서버 `lcc-guide-ko.mp4` 404 = 미반영 확인).**

| # | ZIP | 크기 | SHA256 | 상태 |
|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | 37,069,054 B (35.35 MiB) | `116d371c32fa915295a5ed4830916e6ccb05e9d5a3bbc1be63dd251c307b11a3` | v2.5 최종 그대로 — **같이 덮어쓰기** |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | 56,629,435 B (54.01 MiB) | `3a76b033de8040f87993c6b18eb59df8b3b5f572ea861457b28f4949185edf7f` | **이번에 교체** (사례편 · 기술원리편) |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | 55,791,490 B (53.21 MiB) | `ce58410a3de6a57e4fe1678fdee6a7e9e716401868fd731fcd1cdd75aaad0d0e` | **이번에 교체** (오일 리젝션편 + 기업 홍보영상 web-v2/en/es) |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 변경 없음 |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 변경 없음 |

→ `/www`에 위 **세 ZIP(01·02·03)만** 받아 기존 파일 위에 그대로 압축 해제(덮어쓰기)하시면 끝입니다. (part4·part5는 그대로 두세요. `api/config.php`는 ZIP에 없어 지워지지 않습니다.)
- **확인 1 — 04 경제성·산출기**: 맨 위 **다크 인트로 포스터** + `GUIDE · 4분 02초` 가이드 영상(4:02.82 · 21장면 · 67큐), 입력칸 배지 **🔵 공장 입력 / 🟡 예상 기본값**.
- **확인 2 — 01 홍보관 → 3] 현장 실증 영상 / 06 현장 실증**: 세 영상 모두 **맨 처음 약 1.6초에 새 `PROLOGUE` 타이틀 카드**(사례편 「탈지신-강(鋼) · 현장적용편」 / 원리편 「기술원리편」 / 오일편 「탈지신-유(油) · 오일리젝션 실험」)가 보이면 12-29 리마스터 반영 완료입니다. (브라우저 캐시가 남으면 Ctrl+F5 한 번)
- 영상 오른쪽 아래 자막(CC) 버튼으로 한국어 자막이 켜집니다. (`assets/video/lcc-guide-ko.vtt` · 67큐)

## 릴리즈 v2026.12.28-v2 (2026-12-29 11:45, **v2.6 최종 — 실증 영상 3편 12-29 리마스터 교체(새 `PROLOGUE` 오프닝 카드) + v2.5 최종 가이드 영상 v2.1 · 4:02.82 · 21장면 · 67큐 + LCC 배지 UX 🔵 공장 입력 / 🟡 예상 기본값 · part2·part3 교체 + part1 그대로**) — 바이오스틸 v2 최종본

- Release 페이지: https://github.com/bio-steel/bio-steel-deploy-/releases/tag/v2026.12.28-v2
- ZIP 5개 합계: **242,341,884 B (231.12 MiB)** — **111개 파일** (파일 구성은 v2.3과 동일, 내용만 갱신)
- v2.6에서 **바뀐 ZIP은 `part2of5-video.zip` · `part3of5-video.zip`** 이고, `part1of5-core.zip`은 v2.5 최종 그대로(아직 실서버 미반영), part4·part5는 v2.2와 바이트 동일입니다.
- 구성: `index.html` · `robots.txt` · `sitemap.xml` · 검색엔진 소유확인 3개(웹 루트) · `assets/`(css·js·img·video) · `api/` · `admin/` · `sql/`
- 7탭(KO/EN): 01 홍보관 · 02 개요 · 03 기술·연구 · 04 경제성·산출기(LCC 6기둥 + 산출기 사용법 영상) · 05 제품 라인업 · 06 현장 실증 · 07 FAQ·문의

### 이번 갱신 내용 (2026-12-29 11:45 — v2.6 최종 · 실증 영상 3편 12-29 리마스터 교체)

**1) 16:9 풀HD 실증 영상 3편 — 12-29 최종 리마스터(새 `PROLOGUE` 오프닝 카드)로 교체**

| 파일 | 길이 | 규격 | 용량 (이전 → 지금) | SHA256 |
|---|---:|---|---:|---|
| `assets/video/degrease-steel-cases.mp4` | 2:10 (129.6 s) | 1920×1080 · 30fps · H.264 High · yuv420p · AAC 48kHz · +faststart | 28.21 → **28.94 MiB** (30,343,794 B) | `2b06d3f35fa966097ddcc64d1de795f1593b2337ca0e9c98830585b4a5f2dca7` |
| `assets/video/degrease-steel-principle.mp4` | 1:53 (113.2 s) | 동일 | 24.80 → **25.27 MiB** (26,501,923 B) | `d2eb56d272d22057397eb895e78cf187e142e94d12066cf176772c98217e3ca3` |
| `assets/video/degrease-oil-rejection.mp4` | 1:51 (111.0 s) | 동일 | 21.06 → **21.70 MiB** (22,755,026 B) | `a526007c975c3460bb424e8ede668a25598ee9af43c064ebd104133e02e5db27` |

- 12-28판과 **길이·음성·본편 100% 동일**. 전 프레임 SSIM/PSNR + PCM 비교: 차이는 **첫 49프레임(0.000–1.633 s)에만** 존재(프레임 1–48 SSIM 0.82–0.94, 프레임 50부터 전 구간 SSIM 0.987–0.997 = 재인코딩 차이), 오디오는 세 편 모두 샘플 단위 동일(0.5 s 창 전부 상관 1.0000, 최대차 0.0000).
- **새 오프닝 카드(세 편 공통)**: 0.0초부터 `PROLOGUE` 타이틀 카드가 완전히 떠 있음 → 1.4 s 부근에서 기존 카드로 크로스페이드 → 1.633 s 이후 이전판과 동일. 사례편 `탈지신-강(鋼) / 현장적용편` + 5개 현장 목록 · 원리편 `기술원리편` + 5개 실험 목록 · 오일편 `탈지신-유(油) / 오일리젝션 실험` + 8단계 목록. 금지 브랜드·구 로고·DPF·pH 표기 0건.
- 파일 이름·개수 그대로(`degrease-*.mp4` 3편) — **`index.html` · JSON-LD(`PT2M10S` · `PT1M53S` · `PT1M51S`, `uploadDate 2026-12-28`) · 포스터 3장 · 자막 무변경**. 카드에 적힌 재생시간(2:10 / 1:53 / 1:51)·해상도 표기가 새 영상과 그대로 일치합니다.
- pH 13.2 마스크(원리편 「핵심 지표」 타일·하단 자막, 사례편 10대 산업 각주)는 12-28판과 동일 위치에 유지 — 템플릿 상관 타일 0.987→0.439 · 자막 0.900→0.381 · 각주 0.841→0.631 (PASS).

**2) ZIP 구성 (v2.6 — part2·part3 교체, part1은 v2.5 최종 그대로)**

| # | ZIP 파일 | 크기 | SHA256 | 이번 변경 | 들어 있는 내용 |
|---|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | 37,069,054 B (35.35 MiB) | `116d371c32fa915295a5ed4830916e6ccb05e9d5a3bbc1be63dd251c307b11a3` | 그대로 (v2.5) | 95개 파일 — `index.html`, `robots.txt`, `sitemap.xml`, 소유확인 3개, `api/`, `admin/`, `sql/`, `assets/css`, `assets/js`, `assets/img`, `assets/video/*.srt`+`*.vtt`, **`lcc-guide-ko.mp4`(v2.1 최종)** |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | **56,629,435 B (54.01 MiB)** | `3a76b033de8040f87993c6b18eb59df8b3b5f572ea861457b28f4949185edf7f` | **교체** | 2개 파일 — `degrease-steel-cases.mp4`(12-29), `degrease-steel-principle.mp4`(12-29) |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | **55,791,490 B (53.21 MiB)** | `ce58410a3de6a57e4fe1678fdee6a7e9e716401868fd731fcd1cdd75aaad0d0e` | **교체** | 4개 파일 — `degrease-oil-rejection.mp4`(12-29) + `biosteel-promo-web-v2.mp4`, `biosteel-promo-en.mp4`, `biosteel-promo-es.mp4`(변경 없음) |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 그대로 | 9개 파일 — `biosteel-promo-zh/web.mp4` + 제품별 솔루션 영상 7편 |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 그대로 | 1개 파일 — `degreasing-truth-docu.mp4` |

- 모든 ZIP ≤ 60 MiB (최대 54.01 MiB). 다운로드 직링크: `https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/<ZIP 파일명>`
- 02: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part2of5-video.zip
- 03: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part3of5-video.zip

**3) 김도원 과장님 — `part1of5-core.zip` · `part2of5-video.zip` · `part3of5-video.zip` 세 개 덮어쓰기**

1. 위 세 ZIP(01·02·03)을 내려받습니다. (part4·part5는 그대로 두세요.)
2. `/www` 폴더에 그대로 압축 해제 — 기존 파일을 덮어씁니다. `api/config.php`는 ZIP에 없으므로 지워지지 않습니다.
3. 확인 — ① `https://bio-steel.kr` → **04 경제성·산출기** 맨 위 다크 인트로 포스터 + `GUIDE · 4분 02초` + 배지 🔵 공장 입력 / 🟡 예상 기본값 ② **01 홍보관 → 3] 현장 실증 영상** 세 편 첫 1.6초의 새 `PROLOGUE` 카드. (캐시가 남으면 Ctrl+F5)

### 검증 기록 (2026-12-29 11:45, v2.6 최종 — 12-29 실증 영상 3편 교체)

- ZIP 5개 `zipfile.testzip()` OK · 엔트리 합계 95+2+4+9+1 = **111개** = `website-v2` 배포 대상 111개와 1:1 일치 · 각 엔트리 SHA256이 원본과 일치
- ZIP 안 실증 영상 3개 SHA256 = 12-29 리마스터 원본(`biosteel-cases/principle/oil-rejection-16x9-1080p.mp4`)과 일치 · `ffprobe` 129.6 / 113.2 / 111.0 s · 1920×1080 · 30fps · h264 yuv420p · +faststart
- **Playwright (로컬 HTTP · Chromium, `qa/qa_demo3.py` → `qa/qa-demo3-report.json`)**: 01 홍보관 `#mediaDemos` 3편 · 06 현장 실증 `#fieldFilms` 3편 — **6/6** `loadedmetadata` 후 `readyState 4` · duration 129.6 / 113.2 / 111.0 s · 1920×1080 · 재생 1.2초 뒤 `currentTime 1.16 s` 진행 · `error null` · **콘솔 오류 0 · 페이지 오류 0**
- **사이트 전체 QA (`qa/qa.py` → `qa/qa-report.json`) 재실행**: 콘솔 오류 **0** · 페이지 오류 **0** · overflow **0** · 깨진 이미지 **0** · 브랜드 스캔 **0** · 7탭 `<button>` 7/7 · 가이드 영상 242.83 s · 1280×720 · 67큐 · LCC 기본값 239,893,333원 불변 · JSON-LD 13건
- **금지어 스캔 (새 mp4 3편)**: 메타데이터 태그 0건(encoder/handler만) · 한국어 금지어 0건. H.264 비트스트림 우연 일치 `3GO`/`DPF`(사례 1/2 · 원리 2/0 · 오일 1/3건 — 비텍스트 문맥, 12-28판·리마스터 검증 리포트와 동일한 오탐)만 존재
- GitHub 자산 다이제스트 = 로컬 SHA256 일치 · 비로그인 `curl -sI -L` **HTTP 200 OK** + `Content-Length` 일치 · 익명 다운로드 SHA256 일치
- v2.1 영상 자체 검증 109/109 PASS · 미니앱 갱신 등 v2.5 기록은 아래 '이전 갱신 내용 (v2.5 최종)' 참고

### 이전 갱신 내용 (2026-12-29 11:35 — v2.5 최종 · 가이드 영상 v2.1 + LCC 배지 UX)

**1) 산출기 가이드 영상 v2.1 — 다크 시네마틱 '경각심' 인트로(16.90초) + 새 장면 `s08_read_report` + 새 배지 `s15` → 4:02.82 (242.82 s) · 21장면 · 67큐**

| 파일 | 규격 | 용량 |
|---|---|---:|
| `assets/video/lcc-guide-ko.mp4` | **4:02.82 (242.82 s) · 21장면(다크 인트로 2 + 본편 19)** · 1280×720 · 16:9 · 30fps · H.264 High · 고정 QP 22(픽셀 고정) · AAC 48kHz stereo · +faststart · **자막 번인 0** | 9.99 MiB (10,475,159 B) |
| `assets/video/lcc-guide-ko.srt` | 한국어 자막 **67큐** (인트로 4 + 본편 63, 0.000 s 동기) — 유튜브·외부 CC용 | 5.8 KB (5,981 B) |
| `assets/video/lcc-guide-ko.vtt` | WEBVTT 한국어 자막 **67큐** — 브라우저 네이티브 CC | 5.7 KB (5,797 B) |
| `assets/img/poster-lcc-guide-ko.jpg` | 1280×720 포스터 — 다크 인트로 Beat A 키프레임 | 0.17 MiB (181,848 B) |

- **다크 인트로 (0:00–0:16.90)** — 어두운 철강 공장(① 고온 탈지조 증기 ② 코일 라인) 위 고대비 정적 타이포(생성 일러스트, 텍스트 없음).
  - **Beat A (7.63 s)**: 경고 배지 `경고 · 원가와 탄소의 이중 압박` · 헤드라인 **`경쟁사는 이미 전기료와 탄소 비용을 줄이기 시작했습니다`** · 스트립 `고온 가열 60~80°C` · `폐수·슬러지` · `배출권 · EU CBAM`.
  - **Beat B (9.27 s)**: 앰버 배지 `지금 확인하지 않으면, 매년 쌓이는 손실` · 헤드라인 **`그렇다면 우리 공장은,` / `매년 얼마가 더 새고 있을까요?`** · 스트립 `✓ 바꾸지 않더라도 먼저 확인` · `✓ 우리 공장 숫자로 바로 계산` · `✓ 1장 PDF 보고 근거`.
  - 나레이션 (`ko-kr-storyteller-1`, 1.0x): A `경쟁사는 이미 세척조에서 전기료와 탄소 비용을 줄이기 시작했습니다.` / B `그렇다면 우리 공장은, 매년 얼마가 더 새고 있을까요? 당장 바꾸지 않더라도, 오늘 이 숫자만큼은 꼭 확인해 두세요.`
  - h1 → s00은 **화이트 플래시(xfade fadewhite)**, 저역 펄스 드론 + 라이저 + 우시 + 에어리 차임(통합 −14.4 LUFS).
- **새 장면 `s08_read_report` (「결과표, 딱 이 3군데만 보세요!」, 26.4 s)** — 스택형 차트(`s09`) 바로 뒤·서류 가이드(`s10`) 앞에 삽입. 실제 결과 카드 + **업데이트된 1장 리포트 PDF 표**에 3개의 번호 하이라이트 링: ① 맨 위 큰 숫자 `239,893,333원 / 10만톤` (약품비 증가분까지 다 빼고도 실제로 남는 순절감액) · ② `5년 누적 28억 7,872만 원 · 투자회수 2.1개월` (결재·보고 때 가장 먼저 보는 핵심 두 숫자) · ③ 항목별 `+ / −` 부호(−는 더 드는 돈, +는 아끼는 돈, 맨 아래 합계가 결과).
- **새 배지 `s15` 재구성 (15.7 s)** — 범례 원문 + 두 카드: **🔵 파란 배지 공장 입력** = 우리 회사 거래명세서·고지서·가동 일지 숫자(바꿀수록 정확해집니다!) / **🟡 노란 배지 예상 기본값** = 바이오스틸·표준 기준 참고값(모르면 그대로 두셔도 됩니다!). `s02`·`s03`·`s04`·`s05`·`s06`·`s10`~`s13` 등 화면 캡처도 **업데이트된 사이트에서 다시 캡처**해 영상 속 배지가 홈페이지와 100% 일치합니다(옛 `자료 기반` / `예시 가정` 문구 0건).
- 나머지 본편 장면 s00·s01·s07·s08·s09·s14·s16·s17 은 v1 그대로(타이밍 알고리즘 동일, 정지 지터 0.0000, 공식 CIRCLE 100% CI).
- 카드 문구: 배지 `GUIDE · 4분 02초` · 부제 `4분 투자로 …` · 칩 `실제 화면 21장면` · JSON-LD `duration PT4M2S` · `uploadDate 2026-12-29`.

**2) LCC 입력칸 배지 UX — 🔵 공장 입력 / 🟡 예상 기본값**

- 39개 입력칸 + `스팀·가열 사용`·`연료 종류` 선택까지: **🔵 공장 입력 23곳** (파란 배지 `#E0F2FE`/`#0369A1`) — 거래명세서·고지서·가동 일지 숫자 / **🟡 예상 기본값 20곳** (앰버 배지 `#FEF3C7`/`#92400E`) — 바이오스틸·표준·정책 참고값.
- 상단 범례: **`● 공장 입력`** — *우리 회사 거래명세서·고지서·가동 일지 숫자 (바꿀수록 정확해집니다)* · **`● 예상 기본값`** — *바이오스틸·표준 기준 참고값 (모르면 그대로 두셔도 됩니다)*. EN: `Factory input` / `BioSteel estimate`.
- 계산식·ID·기본값·**239,893,333원 / 10만톤** 출력은 **100% 그대로**.

**3) ZIP 구성 (v2.5 — part1of5 하나만 교체)**

| # | ZIP 파일 | 크기 | SHA256 | v2.3 대비 | 들어 있는 내용 |
|---|---|---|---|---|---|
| 01 | `biosteel-web-v2-2026-12-28-part1of5-core.zip` | **37,069,054 B (35.35 MiB)** | `116d371c32fa915295a5ed4830916e6ccb05e9d5a3bbc1be63dd251c307b11a3` | **교체** | 95개 파일 — `index.html`, `robots.txt`, `sitemap.xml`, 소유확인 3개, `api/`, `admin/`, `sql/`, `assets/css`, `assets/js`, `assets/img`, `assets/video/*.srt`+`*.vtt`, **`lcc-guide-ko.mp4`(v2.1 최종)** |
| 02 | `biosteel-web-v2-2026-12-28-part2of5-video.zip` | 55,364,825 B (52.80 MiB) | `1bcb6a62ceb5224170bfe5f5f40994bc3b3ab5221a4acebc1ed3610b85985332` | 동일 | 2개 파일 — `degrease-steel-cases.mp4`, `degrease-steel-principle.mp4` |
| 03 | `biosteel-web-v2-2026-12-28-part3of5-video.zip` | 55,121,464 B (52.57 MiB) | `2488712018bea982a3ed56da131c114e206a626d8c14b1d54059f4ec8200d70e` | 동일 | 4개 파일 — `degrease-oil-rejection.mp4` + `biosteel-promo-web-v2/en/es.mp4` |
| 04 | `biosteel-web-v2-2026-12-28-part4of5-video.zip` | 56,240,668 B (53.64 MiB) | `193bcbab2a76c7841c93e0638301f888c1d66cf1b6cb5005aef6e97627b37d33` | 동일 | 9개 파일 — `biosteel-promo-zh/web.mp4` + 제품별 솔루션 영상 7편 |
| 05 | `biosteel-web-v2-2026-12-28-part5of5-video.zip` | 36,611,237 B (34.92 MiB) | `dc791734872d742c852ca739254f56d4c8059ea6ab415274b1ef97ad222c1501` | 동일 | 1개 파일 — `degreasing-truth-docu.mp4` (4:27 · 1920×1080 풀HD) |

- 모든 ZIP ≤ 60 MiB (최대 53.64 MiB).
- 다운로드 직링크: `https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/<ZIP 파일명>`
- 01: https://github.com/bio-steel/bio-steel-deploy-/releases/download/v2026.12.28-v2/biosteel-web-v2-2026-12-28-part1of5-core.zip

**4) 김도원 과장님 — `part1of5-core.zip` 하나만 덮어쓰기**

1. `biosteel-web-v2-2026-12-28-part1of5-core.zip` (35.35 MiB) 하나만 내려받습니다. (part2~5는 그대로 두세요.)
2. `/www` 폴더에 그대로 압축 해제 — 기존 파일을 덮어씁니다. `api/config.php`는 ZIP에 없으므로 지워지지 않습니다.
3. `https://bio-steel.kr` → **04 경제성·산출기** 탭 맨 위에 **다크 인트로 포스터**와 `GUIDE · 4분 02초` 영상, 입력칸 배지 **🔵 공장 입력 / 🟡 예상 기본값**이 보이면 반영 완료입니다. (캐시가 남으면 Ctrl+F5)
4. 영상 오른쪽 아래 자막(CC) 버튼으로 한국어 자막이 켜집니다. (`lcc-guide-ko.vtt` · 67큐)

### 검증 기록 (2026-12-29 11:35, v2.5 최종)

- ZIP 5개 모두 `zipfile.testzip()` OK · 엔트리 합계 95+2+4+9+1 = **111개** = `website-v2` 배포 대상 111개 파일과 1:1 일치(누락·중복 0) · 각 엔트리 SHA256이 원본과 일치
- part1 안 `lcc-guide-ko.mp4` MD5 `15dd474aabfd531bc4b89196df2ebf3d` = v2.1 최종 `biosteel-lcc-guide-v2_1-ko-web720.mp4` 원본과 일치 · `.srt` MD5 `a124fe77bd588d9f9b56f116144a18be` · `.vtt` MD5 `18a66bdb2da0974f04260f0838c65883` (각 67큐) · `poster-lcc-guide-ko.jpg` 1280×720 · `index.html`에 `>공장 입력<` 23곳 · `>예상 기본값<` 20곳 · `src-tag doc` 0 · `GUIDE · 4분 02초` · `PT4M2S`
- v2.1 영상 자체 검증 `v2_1/verification-report.md`: **109/109 PASS** — master 1920×1080 QP14 (35.13 MiB) · web720 1280×720 QP22 (9.99 MiB) · chat 1280×720 QP21 (13.31 MiB ≤ 13.5) · 길이 242.82 s · 7,285 frames · 21장면 · 자막 67큐 · 세 파일 모두 −14.4 LUFS · bt709(tv) · faststart · 정지 지터 **0.0000** (마스터·chat·web720) · 공식 CI 엔딩 상관 0.9999 · 금지어 0 · 옛 `자료 기반`/`예시 가정` 0
- Playwright QA (PC 1440×900 · 모바일 390×844 · KO/EN · 로컬 HTTP): 콘솔 오류 **0** · 페이지 오류 **0** · overflow **0** · 깨진 이미지 **0** · 브랜드 스캔 **0** · 7탭 `<button>` 7/7
- 가이드 영상 실측: `duration 242.83 s` · `1280×720` · `readyState 4` · `.vtt` **67큐 로드 · mode=showing**
- LCC 기본값 불변: 직접 운영비 **45,560,000원** · 총 LCC **239,893,333원 / 10만톤** · CO₂ 875 tCO₂e · Payback 2.1개월
- 배지 실측: 입력칸 배지 **공장 입력 23 / 예상 기본값 20** (KO·EN `Factory input` / `BioSteel estimate`) · 스크린샷 `screenshots/PC1440_04_산출기_v2_1_가이드영상_카드.png` · `PC1440_04_경제성_배지_공장입력_예상기본값.png` · `_배지_전력온도.png` · `_배지_탄소CBAM.png` · `PC1440_EN_04_경제성_배지.png` · `MOBILE390_04_경제성_배지.png`
- 미니앱(픽클 `d9699c6d-2624-492f-b150-b9e98a0beff3`) 갱신: 47개 파일(페이지 1 + 46) · 14.31 MB (페이지 536 KB) · `lcc-guide-ko.m4a` **242.82 s** (0.83 MB) · 포스터 1280×720 · `<track>` 0 · 콘솔 오류 0 · `GUIDE · 4분 02초`
- GitHub 자산 다이제스트 = 로컬 SHA256 일치, 비로그인 `curl -sI -L` **HTTP 200 OK** + `Content-Length` 일치, 익명 다운로드 후 SHA256 일치

## 이전 릴리즈 기록 — v2.2 (2026-12-28 20:20, 01 홍보관 첫 섹션 `1] 탐사 보고서 「세척조의 진실」` 삽입 + 5개 ZIP)

- Release 페이지: https://github.com/bio-steel/bio-steel-deploy-/releases/tag/v2026.12.28-v2
- ZIP 5개 합계: **230,310,018 B (219.64 MiB)** / 압축 해제 후 **235,619,979 B (224.70 MiB)** — **107개 파일**
- 구성: `index.html` · `robots.txt` · `sitemap.xml` · 검색엔진 소유확인 3개(웹 루트) · `assets/`(css·js·img·video) · `api/` · `admin/` · `sql/`
- 7탭(KO/EN): 01 홍보관 · 02 개요 · 03 기술·연구 · 04 경제성·산출기(LCC 6기둥) · 05 제품 라인업 · 06 현장 실증 · 07 FAQ·문의

### 이전 갱신 내용 (2026-12-28 20:20 — 1] 탐사 보고서 「세척조의 진실」 · 홍보관 서사 순서 · 5개 ZIP)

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
    img/ (히어로·배경·제품·CI · 16:9 포스터 3장 + 탐사 다큐 포스터 1장 + 산출기 가이드 포스터 1장)
    video/ (.mp4 17편[16:9 리마스터 3편 + 탐사 보고서 1편 + 산출기 가이드 1편 포함] + .srt 자막 13개 + .vtt 자막 1개)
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
