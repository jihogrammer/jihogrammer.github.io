# jihogrammer.github.io

검색·백엔드·AI를 실무 관점으로 정리하는 개발 블로그. Jekyll로 만들고 GitHub Pages가 `main` 브랜치를 그대로 빌드합니다(별도 Actions 워크플로 없음).

- 사이트: <https://jihogrammer.github.io/>
- 로컬에서 미리 보기: `bundle install && bundle exec jekyll serve`

## 구조

```text
_config.yml               사이트 설정, 애드센스 ID, 플러그인
_layouts/                 default(공통) / post(글) / page(일반 페이지)
_includes/                head(SEO) · header · footer · toc(목차) · adsense(광고 슬롯)
assets/css/style.css      테마(CSS 변수, 라이트/다크, 반응형)
assets/js/site.js         테마 토글(localStorage 유지)
_posts/                   글 (파일명 `YYYY-MM-DD-슬러그.md`)
index.html                홈(최근 글)
tags.html  archive.html   태그 · 연도별 아카이브
about.md privacy.md contact.md   소개 · 개인정보처리방침 · 문의
404.html  robots.txt  ads.txt
```

## 글 추가

1. `_posts/YYYY-MM-DD-슬러그.md` 파일을 만든다. 슬러그가 URL이 된다(`/posts/슬러그/`)
2. front matter를 채운다

```yaml
---
title: "글 제목"
description: "검색 결과와 메타 description에 쓰일 한두 문장"
date: 2026-12-17 09:00:00 +0900
categories: [검색]
tags: [Elasticsearch, RAG]
---
```

3. `## 소제목 {#anchor}` 처럼 제목 뒤에 `{#id}`를 붙이면 목차에 자동으로 링크된다. `{#id}`가 없는 제목은 목차에서 빠진다
4. `main`에 푸시하면 1~2분 안에 빌드·배포된다

> 레거시 빌드는 **시간당 10회**까지만 돕니다. 짧은 시간에 여러 번 푸시하면 빌드가 밀립니다.

## SEO

`jekyll-seo-tag`가 `<title>`, meta description, canonical, Open Graph, Twitter 카드, `BlogPosting` JSON-LD를 글마다 만들어 줍니다. `jekyll-sitemap`은 `/sitemap.xml`, `jekyll-feed`는 `/feed.xml`을 생성합니다.

배포 후 확인할 것:

- `/sitemap.xml`에 글 URL이 모두 있는지
- 글 페이지 소스에 `rel="canonical"`, `"@type":"BlogPosting"`이 있는지
- `robots.txt`의 `Sitemap:` 주소가 실제 도메인인지
- Search Console에 사이트를 등록하고 sitemap 제출

## 애드센스 붙이기

1. 애드센스에서 사이트를 추가하고 심사를 요청한다(승인 전에는 광고 코드를 넣지 않는다)
2. 승인되면 `_config.yml`에 값을 채운다

```yaml
adsense_client: "ca-pub-0000000000000000"   # 게시자 ID(ca-pub- 형식)
adsense_slot_top: "1234567890"              # 글 상단 광고 단위 ID
adsense_slot_bottom: "0987654321"           # 글 하단 광고 단위 ID
```

값을 비워 두면 스크립트도 광고 슬롯도 출력되지 않습니다(`_includes/adsense.html`). 값이 있으면 `head.html`이 `adsbygoogle.js`를 불러오고, 글 상단·하단에 슬롯이 들어갑니다.

3. `ads.txt`의 주석 처리된 줄을 실제 게시자 ID로 바꾸고 `#`을 지운다

```text
google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0
```

형식과 주의사항은 [Ads.txt 가이드](https://support.google.com/adsense/answer/12171612?hl=ko) 참고.

## 도메인 연결

1. **먼저** 저장소 Settings → Pages → Custom domain에 도메인을 넣고 Save(브랜치 배포라서 `CNAME` 파일이 커밋된다)
2. 그다음 DNS에서 apex 도메인 A 레코드를 `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`으로 설정
3. `www`는 `CNAME`으로 `jihogrammer.github.io`를 가리킨다
4. 인증서가 준비되면 Enforce HTTPS를 켠다(DNS 전파까지 최대 24시간)

`url` 값도 새 도메인으로 바꿔야 canonical·sitemap이 맞습니다.

```yaml
url: "https://example.com"
```

## 문의처

`contact.md`는 지금 GitHub 프로필과 저장소 이슈로 안내합니다. 공개할 이메일이 있으면 `contact.md`에 한 줄 추가하세요. 개인정보처리방침에 적은 내용과 어긋나지 않게 유지하면 됩니다.
