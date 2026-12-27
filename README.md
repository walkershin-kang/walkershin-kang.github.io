# 강여사곱창전골 오창본점 — 공식 홈페이지 v1

무료 정적 사이트입니다. 빌드·서버·DB 없이 파일만 올리면 그대로 동작합니다. (GitHub Pages / Netlify / Cloudflare Pages 모두 가능)

## 1. 파일 구성

```
gangyeosa-site/
├── index.html          # 공식 페이지 본문 + SEO·GEO 메타데이터 + JSON-LD(Restaurant, FAQPage)
├── style.css           # 흑금(Black & Gold) 테마 CSS (외부 빌드 없음)
├── robots.txt          # 검색엔진·AI 크롤러 허용 목록 + Sitemap 주소
├── sitemap.xml         # 사이트맵 (도메인 자리표시자 있음)
├── llms.txt            # AI 검색엔진용 공식 요약 백과사전
├── assets/
│   ├── banner.png      # 대표 배너 (1920×600) — 히어로 이미지
│   ├── og-image.png    # 카카오톡·SNS 공유 카드 이미지 (1200×630)
│   └── favicon.svg     # 탭 아이콘 (흑금 '강')
└── README.md
```

## 2. 공개 주소 (GitHub Pages 배포 완료)

현재 공개 주소는 GitHub Pages 사용자 사이트 **https://walkershin-kang.github.io/** 입니다.
`index.html`, `robots.txt`, `sitemap.xml`, `llms.txt` 의 주소는 모두 이 주소로 치환되어 있습니다.

나중에 `gangyeosa.com` 같은 개인 도메인을 사서 붙이면, 아래 명령으로 `walkershin-kang.github.io` 를 새 도메인으로 한 번에 바꾸거나 편집기에서 찾아 바꾸기 하세요.

```bash
# 개인 도메인으로 바꿀 때
grep -rl "walkershin-kang.github.io" index.html robots.txt sitemap.xml llms.txt | xargs sed -i 's#walkershin-kang.github.io#gangyeosa.com#g'
```

주의: 주소 끝에는 `/` 가 붙지 않게 넣고, 파일 안의 `/` 는 그대로 두세요.

주소가 들어 있는 위치 한눈에 보기:

```bash
grep -rn "walkershin-kang.github.io" index.html robots.txt sitemap.xml llms.txt
```

| 파일 | 위치 | 내용 |
| --- | --- | --- |
| `index.html` | `<link rel="canonical">` | 대표 주소 |
| `index.html` | `og:url` | 카카오톡·SNS 공유 주소 |
| `index.html` | `og:image`, `twitter:image` | 공유 카드 이미지 주소 (`/assets/og-image.png`) |
| `index.html` | JSON-LD `Restaurant` | `@id`, `url`, `image`, `logo`, `hasMenu.url` |
| `index.html` | JSON-LD `FAQPage` | `@id` |
| `sitemap.xml` | `<loc>`, `image:loc` | 사이트맵 주소 |
| `robots.txt` | `Sitemap:` | 사이트맵 주소 |
| `llms.txt` | 본문 2곳 | 공식 홈페이지 주소 |

> 나중에 `gangyeosa.com` 같은 개인 도메인을 사서 붙이면 그 주소로 다시 바꾸면 됩니다.

## 3. GitHub Pages 무료 배포 방법

1. GitHub에서 **새 저장소(Repository)** 를 만듭니다. 이름 예: `gangyeosa-site`, 공개 범위 **Public** (무료 Pages는 Public 저장소에서 동작).
2. `gangyeosa-site` 폴더 **안의 내용물**(폴더 자체가 아니라 `index.html` 등이 저장소 최상단에 오게)을 업로드합니다.
   - 웹: 저장소 → `Add file` → `Upload files` → 파일·`assets` 폴더를 끌어다 놓고 `Commit changes`.
   - 또는 명령줄: `cd gangyeosa-site && git init && git add . && git commit -m "강여사곱창전골 공식 홈페이지 v1" && git branch -M main && git remote add origin <저장소 주소> && git push -u origin main`
3. 저장소 → **Settings → Pages** → `Build and deployment` 에서
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)** → `Save`
4. 1~2분 뒤 `https://내아이디.github.io/gangyeosa-site/` 주소로 열립니다.
5. 위 2번의 도메인 치환을 마치고 다시 커밋(업로드)하면 canonical·공유 이미지·사이트맵까지 주소가 맞습니다.

### 개인 도메인(선택)

- 도메인을 사서 붙일 때: 저장소 `Settings → Pages → Custom domain` 에 도메인을 넣으면 `CNAME` 파일이 자동 생성됩니다. DNS(도메인 업체)에서 `A` 레코드를 GitHub Pages IP 4개(`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)로, `www`는 `CNAME`으로 `내아이디.github.io` 를 가리키게 하면 됩니다.
- 도메인이 정해지면 위 2번 명령으로 `walkershin-kang.github.io` 를 새 도메인으로 다시 치환하세요.

## 4. 로컬 미리보기

- `index.html` 을 브라우저로 두 번 클릭해서 열면 그대로 보입니다.
- 또는 폴더에서 `python3 -m http.server 8000` 실행 후 `http://localhost:8000` 접속.

## 5. 앞으로 수정할 때 (중요한 약속)

- **같은 정보는 모든 곳에서 똑같이** — 영업시간·주소·전화·메뉴 가격을 바꾸면 한 파일 안이라도 아래를 함께 고쳐 주세요.
  - 화면 글 (`index.html` 본문)
  - JSON-LD: `Restaurant`(주소·전화·영업시간·메뉴 가격)과 `FAQPage`(화면 FAQ 문구와 글자까지 똑같이)
  - `llms.txt` 요약
  - 바꾼 날짜를 `sitemap.xml` 의 `<lastmod>` 와 `llms.txt` 의 "최종 확인일" 에 반영
- **FAQ 문구**는 화면과 JSON-LD `FAQPage` 가 한 글자도 다르면 안 됩니다. (구글·AI 검색이 구조화 데이터를 무시할 수 있음)
- **메뉴 가격**은 확인된 것만 적습니다. 확인 안 된 메뉴는 "배달앱에서 확인" 처럼 정직하게 둡니다.
- **공개 전 소식·내부 숫자 금지** — 이 홈페이지는 누구나 보는 공개 페이지입니다. 아직 공개하지 않은 새 소식과 내부 숫자는 넣지 않습니다.
- 웹폰트는 Google Fonts(Noto Serif KR, Noto Sans KR)를 불러옵니다. 인터넷이 없거나 차단돼도 시스템 한글 폰트로 정상 표시됩니다.
