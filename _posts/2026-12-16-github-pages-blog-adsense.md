---
title: "GitHub Pages로 개발 블로그 시작하고 애드센스까지 붙이는 순서"
description: "공개 저장소 하나로 블로그를 띄우고, sitemap·canonical·JSON-LD로 색인을 준비하고, 도메인을 연결한 뒤 애드센스를 신청하는 실무 순서를 정리했습니다."
date: 2026-12-16 23:00:00 +0900
categories: [운영]
tags: [GitHubPages, Jekyll, 애드센스, SEO]
---

블로그를 시작할 때 걸리는 시간은 글 쓰는 시간이 아니라 설정에서 나옵니다. 저장소, 빌드, 색인, 도메인, 광고 승인까지 각 단계에 함정이 하나씩 있습니다. 이 글은 그 순서를 실제로 밟은 사람 기준으로 정리한 것입니다.

## 저장소 하나로 사이트가 뜬다 {#repository}

GitHub Pages에서 사용자 사이트를 만들려면 저장소 이름을 `<사용자명>.github.io`로 짓습니다. 그러면 `https://<사용자명>.github.io/`가 사이트 루트가 되고, 나중에 산 도메인을 루트에 그대로 물릴 수 있습니다. 계정당 사용자 사이트는 하나만 만들 수 있습니다.

저장소는 공개로 둡니다. 무료 플랜에서 Pages는 공개 저장소에서 동작하고, 어차피 모든 글이 공개될 블로그입니다.

빌드는 두 가지 방식이 있습니다. Actions 워크플로를 직접 쓰는 방식과, **브랜치에 올리면 Pages가 알아서 Jekyll로 빌드하는 방식**입니다. 후자는 워크플로 파일을 관리하지 않아도 되고, 저장소 권한이 좁은 환경에서도 설정이 단순합니다. Jekyll 플러그인은 GitHub Pages가 허용한 것만 쓸 수 있는데, `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-feed`는 여기 포함됩니다.

~~~yaml
# _config.yml 핵심만
url: "https://<사용자명>.github.io"
baseurl: ""
plugins:
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-feed
permalink: /posts/:title/
~~~

글은 `_posts/2026-12-16-제목-슬러그.md` 형식으로 넣습니다. 파일명 앞의 날짜와 제목이 URL의 재료이고, front matter의 `title`, `description`, `date`, `tags`가 메타 태그와 목록에 쓰입니다.

## 색인 준비: 검색엔진이 읽을 수 있게 {#seo}

여기서 "SEO 플러그인을 켰다"로 끝내면 안 됩니다. 검색엔진이 실제로 읽는 것은 다음 네 가지입니다.

1. **`/sitemap.xml`** — `jekyll-sitemap`이 자동 생성합니다. 모든 글 URL과 마지막 수정일이 들어갑니다
2. **`/robots.txt`** — 크롤링을 막을 이유가 없다면 전체 허용에 sitemap 위치만 적습니다
3. **canonical URL** — 같은 내용이 여러 주소로 열릴 때(예: `?utm=` 붙은 링크) 대표 주소를 알려 줍니다. `jekyll-seo-tag`가 글마다 넣어 줍니다
4. **구조화 데이터** — 글 페이지에 `BlogPosting` JSON-LD가 들어가면 제목·작성자·발행일을 검색엔진이 구조적으로 읽습니다

`jekyll-seo-tag`는 `<title>`, meta description, canonical, Open Graph, Twitter 카드, JSON-LD를 한 번에 만듭니다. 레이아웃 `<head>`에 한 줄 넣으면 됩니다.

{% raw %}
~~~liquid
{% seo %}
~~~
{% endraw %}

확인은 눈으로 합니다. 배포 뒤 브라우저에서 `/sitemap.xml`을 열어 글 URL이 다 들어 있는지, 글 페이지 소스에서 `canonical`과 `'"@type":"BlogPosting"'`이 보이는지 보면 됩니다.

그다음 Search Console에 사이트를 등록하고 sitemap을 제출합니다. 색인까지는 며칠이 걸릴 수 있으니, 글을 5편쯤 올린 시점에 제출하는 편이 효율적입니다.

## 도메인 연결은 순서가 있다 {#custom-domain}

도메인을 붙이는 순서를 바꾸면 보안 문제가 생깁니다. **먼저 저장소 설정에 도메인을 등록하고, 그다음 DNS를 바꿉니다.** 반대로 하면 그 사이에 다른 사람이 그 서브도메인을 가져갈 수 있습니다.

저장소 Settings → Pages → Custom domain에 도메인을 넣고 Save를 누르면, 브랜치 배포 방식에서는 루트에 `CNAME` 파일이 커밋으로 생깁니다. 그다음 DNS에서 apex 도메인(예: `example.com`)은 A 레코드로 GitHub Pages IP를 가리킵니다.

~~~text
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
~~~

IPv6를 쓴다면 AAAA 레코드도 추가합니다. `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`입니다. `www` 서브도메인은 `CNAME`으로 `<사용자명>.github.io`를 가리키면 되고, apex와 `www`를 둘 다 설정하면 GitHub Pages가 자동으로 리다이렉트를 만듭니다.

DNS 전파는 최대 24시간이 걸릴 수 있습니다. 인증서 발급 뒤 **Enforce HTTPS**를 켜고, 이 옵션이 나타나기까지도 시간이 걸릴 수 있습니다.

## 애드센스: 신청 전에 갖춰야 할 것 {#adsense}

애드센스 가입 자격은 문서 기준으로 세 가지입니다. **만 19세 이상**, **정책을 준수하는 독창적인 자체 콘텐츠**, 그리고 **사이트의 HTML 소스를 확인할 수 있는 소유권**. 마지막 항목 때문에 GitHub Pages처럼 정적 사이트도 문제없이 신청할 수 있습니다.

심사에서 실제로 문제가 되는 건 콘텐츠 양과 신뢰 정보입니다. 신청 전에 다음을 갖추세요.

- 글이 충분히 있는가. 목록만 있는 빈 사이트, 다른 곳에서 복사한 글은 반려 사유입니다
- **소개·개인정보처리방침·문의** 페이지가 있는가. 광고 쿠키를 쓰면 개인정보처리방침에 그 내용이 있어야 합니다
- 내비게이션이 동작하는가. 링크가 404로 가면 심사자가 볼 수 없습니다

광고 코드는 승인 뒤에 넣는 게 안전합니다. 승인 전에 빈 광고 영역을 만들어 두면 정책 위반이 될 수 있으므로, `_config.yml`에 광고 클라이언트 ID를 비워 두고 값이 있을 때만 스크립트와 슬롯이 출력되게 만들어 두는 방식이 좋습니다.

{% raw %}
~~~liquid
{%- if site.adsense_client != "" %}
  <ins class="adsbygoogle"
       data-ad-client="{{ site.adsense_client }}"
       data-ad-slot="{{ site.adsense_slot_top }}"></ins>
{%- endif %}
~~~
{% endraw %}

승인되면 게시자 ID로 `ads.txt`를 채웁니다. 애드센스가 알려 주는 형식은 아래 한 줄이고, 파일은 사이트 **루트**에 있어야 합니다(`example.com/ads.txt`). ads.txt는 필수는 아니지만 권장되며, 파일을 고친 뒤 애드센스에 반영되기까지는 며칠이 걸릴 수 있습니다.

~~~text
google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0
~~~

## 운영에서 걸리는 제약 {#limits}

GitHub Pages에는 공식적인 사용 한도가 있습니다. 글을 쓰는 블로그에는 여유가 크지만 알아 두면 좋습니다.

- 게시된 사이트 크기 1GB, 대역폭 월 100GB(소프트 한도)
- 레거시 빌드는 **시간당 10회**까지. 짧은 시간에 여러 번 푸시하면 빌드가 밀립니다
- 배포는 10분 안에 끝나야 합니다

그리고 약관도 읽어야 합니다. 문서에 적힌 대로 GitHub Pages는 온라인 사업·전자상거래·SaaS를 운영하는 무료 호스팅 용도로 쓰도록 허용된 서비스가 아닙니다. 광고를 붙인 개인 블로그는 널리 쓰이지만, 이 문구가 본인의 수익화 계획과 충돌하지 않는지는 직접 판단해야 할 부분입니다. 커머스나 유료 서비스가 붙는 순간 호스팅을 옮기는 게 맞습니다.

## 순서 요약 {#summary}

1. `<사용자명>.github.io` 공개 저장소를 만든다
2. Jekyll 테마와 `_config.yml`, 글을 올리고 Pages가 빌드하는지 확인한다
3. `/sitemap.xml`, `/robots.txt`, canonical, JSON-LD를 실제 페이지에서 확인한다
4. 소개·개인정보처리방침·문의 페이지를 만든다
5. 도메인을 쓸 거라면 설정에 먼저 등록하고, 그다음 DNS를 바꾼다. HTTPS를 켠다
6. 글을 5편 이상 올린 뒤 애드센스를 신청한다
7. 승인되면 게시자 ID로 광고 코드와 `ads.txt`를 채운다

## 참고한 문서 {#sources}

- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [애드센스 자격 요건](https://support.google.com/adsense/answer/9724?hl=ko)
- [Ads.txt 가이드](https://support.google.com/adsense/answer/12171612?hl=ko)
- [jekyll-seo-tag](https://github.com/jekyll/jekyll-seo-tag)
