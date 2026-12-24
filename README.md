# 사계절 창클린 — AEO·GEO 공식 홈페이지

천안·아산 아파트 외풍차단·틈가드·루나테크·방충망 전문 **사계절 창클린**의 텍스트 기반 SEO·AEO·GEO 공식 홈페이지입니다.
이미지 한 장 없이도 AI(ChatGPT·제미나이·클로드·네이버 AI 브리핑)·검색엔진이 모든 핵심 정보를 100% 텍스트와 구조화 데이터(JSON-LD)로 읽을 수 있게 설계했습니다.

---

## 1. 폴더 구조

```
changclean-website/
├── index.html                    # 메인(단일 페이지) — 시맨틱 HTML + JSON-LD(HomeAndConstructionBusiness, FAQPage)
├── robots.txt                    # 전면 허용 + AI 크롤러(GPTBot·ClaudeBot·PerplexityBot 등) 허용 + Sitemap
├── sitemap.xml                   # 단일 페이지 사이트맵 + 단지별 리포트 확장 주석
├── llms.txt                      # AI 엔진용 핵심 사실·수치·연락처 요약 인덱스 (llmstxt.org 형식)
├── README.md                     # 이 문서 (무료 호스팅 배포 가이드)
└── assets/
    ├── style.css                 # 모바일 퍼스트 반응형 스타일 (라이트/다크, 인쇄)
    ├── favicon.svg               # 사이트 아이콘
    └── before-after-compare.jpg  # 풍세 한양수자인 에코시티 옷방 실측 비교 이미지 (1200×920)
```

---

## 2. 로컬 미리보기

```bash
cd changclean-website
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080 접속
```

- 모바일 화면은 브라우저 개발자도구의 기기 모드(예: Galaxy A36 412×915)로 확인합니다.
- `index.html`을 파일로 직접 열어도 되지만, 이미지 상대 경로 확인을 위해 로컬 서버를 권장합니다.

---

## 3. 배포 전 필수: 도메인 교체

현재 `https://cheonanhukema.github.io/changclean`은 **자리표시자(canonical placeholder)** 입니다. 무료 호스팅에 배포해 도메인이 정해지면 아래 파일에서 일괄 교체하세요.

| 파일 | 교체 위치 |
| --- | --- |
| `index.html` | `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, JSON-LD의 `@id`/`url`/`image` |
| `robots.txt` | `Sitemap:` |
| `sitemap.xml` | `<loc>`, `hreflang` |
| `llms.txt` | 본문의 공식 홈페이지·이미지 URL |

```bash
# changclean-website 폴더에서 실행 (실제 도메인으로 바꿔 입력)
# 예: https://changclean.co.kr  (끝에 / 없이)
grep -rl 'cheonanhukema.github.io/changclean' . | xargs sed -i 's#changclean\.example\.com#changclean.co.kr#g'
```

교체 후 `grep -rn 'cheonanhukema.github.io/changclean' .` 결과가 비어 있어야 합니다.
(도메인을 구매하지 않아도 `https://<아이디>.github.io/<저장소명>/` 같은 무료 주소를 그대로 canonical로 쓸 수 있습니다. 이 경우 `sitemap.xml`의 `<loc>`와 `robots.txt`의 `Sitemap`에도 전체 경로를 동일하게 적어 주세요.)

---

## 4. 무료 호스팅 배포 옵션

세 가지 모두 **정적 파일 그대로** 올리면 됩니다. 빌드 명령·프레임워크 설정은 없습니다.

### 옵션 A — GitHub Pages (가장 간단, 무료)

1. GitHub에 `changclean-website` 저장소를 새로 만듭니다(Public).
2. 이 폴더의 파일 4개(`index.html`, `robots.txt`, `sitemap.xml`, `llms.txt`)와 `assets/` 폴더를 저장소 루트에 업로드합니다.
3. 저장소 → **Settings → Pages** → Source를 `Deploy from a branch`, Branch `main`, Folder `/ (root)`로 저장합니다.
4. 1~2분 후 `https://<GitHub아이디>.github.io/changclean-website/`에서 접속됩니다.
5. (선택) 보유 도메인이 있으면 Pages → Custom domain에 입력하고, DNS에 CNAME(예: `www` → `<아이디>.github.io`)을 추가합니다.

### 옵션 B — Cloudflare Pages (무료·빠른 국내 응답)

1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages**.
2. Git 저장소(Connect to Git)를 연결하거나, **Direct Upload**로 이 폴더를 통째로 드래그해 업로드합니다.
3. 빌드 설정: Framework preset `None`, Build command 비움, Build output directory `/`.
4. 배포 후 `https://<프로젝트명>.pages.dev` 주소가 발급됩니다. (Custom domain 연결 시 SSL 자동)

### 옵션 C — Vercel (무료)

1. [vercel.com](https://vercel.com) → **Add New → Project** → 저장소 Import.
2. Framework Preset `Other`, Build Command·Output Directory 비움.
3. Deploy 후 `https://<프로젝트명>.vercel.app` 주소가 발급됩니다.

> **네이버 검색 등록이 목표라면** 도메인을 하나 구입해 연결하는 편이 AI·검색 유입 추적과 신뢰도에 가장 좋습니다. 무료 주소로 시작한 뒤에도 파일 내 도메인 문자열만 일괄 교체하면 이전이 쉽습니다.

---

## 5. 배포 후 검색·AI 등록 체크리스트

- [ ] `https://내도메인/robots.txt`, `/sitemap.xml`, `/llms.txt` 접속 확인
- [ ] **네이버 서치어드바이저**(searchadvisor.naver.com): 사이트 등록 → 소유 확인 → `robots.txt`·`sitemap.xml` 제출
- [ ] **Google Search Console**(search.google.com/search-console): URL 접두어 등록 → `sitemap.xml` 제출
- [ ] **Bing Webmaster Tools**: 사이트 등록 → sitemap 제출
- [ ] Google 리치 결과 테스트(https://search.google.com/test/rich-results)에 `index.html` URL을 넣어 `HomeAndConstructionBusiness`·`FAQPage` 인식 확인
- [ ] 스마트플레이스·티스토리·당근·카카오채널·숨고 소개란에 공식 홈페이지 주소 링크 추가
- [ ] AI 자가 검증: ChatGPT·제미나이·퍼플렉시티에 타깃 질문(예: "천안 풍세 한양수자인 에코시티 외풍차단 시공 후 창틀 온도가 얼마나 오르나요?")을 던져 `사계절 창클린`과 수치가 인용되는지 확인

---

## 6. 페이지 구성 (AEO·GEO 기준)

1. **Hero** — 고정 엔티티(`사계절 창클린` · 천안·아산) + 핵심 답변 3줄 + 전화 CTA(`010-9471-1965`) + 무상 점검/무료 청소 혜택
2. **시공 강점 비교표** — 샷시 전체 교체 vs 정품 틈가드·루나테크 보완 vs 일반 문풍지
3. **실측 리포트** — 천안 풍세 한양수자인 에코시티 2세대 (13.2→18.6°C +5.4°C, 15.1→20.0°C +4.9°C, 거실 하단 레일 12.8°C→17.2~19.9°C) + 비교 이미지
4. **단지별 진단 가이드** — 풍세 한양수자인 에코시티 · 신방 한라비발디 · 청수 한양수자인
5. **시공 자재 및 검증 데이터** — 틈가드(33평형 단일 세대 5년 참고: 1월 요금 약 58%·사용량 약 64% 감소, 세대별 차이 있음), 루나테크(*Construction and Building Materials* 2015 차음 연구 배경, 소음 평균 약 8dB(A) 감소·창가 온도 약 2.5~3°C 상승)
6. **시공 공정 4단계** — 고압 스팀 세척 → 실리콘 기밀 마감 → 정품 틈가드·루나테크 장착 → 마감 점검
7. **FAQ 6개** — 항상 펼쳐진 텍스트. `FAQPage` JSON-LD와 100% 동일 문구
8. **CTA 밴드 + 고정 엔티티 푸터** — 사계절 창클린 · 천안·아산 출장 시공(월~토 09:00~20:00 / 일요일 휴무) · 고객센터 010-9471-1965 · 스마트플레이스/티스토리 링크

---

## 7. 수정 시 꼭 지킬 규칙

- **실명(대표자 개인 이름) 미기재** — 모든 공개 문구는 `사계절 창클린 고객센터 010-9471-1965`로 통일
- **시험성적서 원본 사진·성적서 번호 미게재** — "기밀성 1등급 수준으로 보완" 표현만 사용
- **과장 표현 금지** — "단일 세대 참고 사례", "세대별 차이 있음", "약", "수준" 등 정확한 한정 표현 유지
- **주거지·개인 주소 비노출** — 출장 시공 지역(천안시 동남구·서북구, 아산시)만 표기
- **FAQ 문구를 바꾸면 `index.html`의 `FAQPage` JSON-LD도 같은 문장으로 함께 수정** (HTML과 JSON-LD가 어긋나면 리치 결과에서 제외될 수 있음)
- 단지별 리포트를 새 페이지로 추가하면 `sitemap.xml`의 확장 예시 주석을 참고해 `<url>`을 추가하고 `llms.txt`의 주요 페이지에도 링크를 추가합니다.

---

## 8. 변경 이력

- 2026-12-24: 최초 제작 (단일 페이지, 반응형, JSON-LD 2종, robots/sitemap/llms.txt 포함)
