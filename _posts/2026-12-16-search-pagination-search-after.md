---
title: "검색 API 페이지네이션 설계: from/size의 한계와 search_after+PIT"
description: "from/size가 1만 건에서 멈추는 이유, search_after에 tie-breaker가 필요한 이유, PIT로 페이지 간 일관성을 지키는 방법을 실제 요청 코드와 함께 정리했습니다."
date: 2026-12-16 22:00:00 +0900
categories: [검색]
tags: [Elasticsearch, 페이지네이션, 검색API설계]
---

검색 결과를 20건씩 넘겨 보는 화면은 처음엔 잘 돈다. 그런데 어떤 사용자가 뒤로 한참 넘기면 갑자기 400 에러가 나거나, 같은 문서가 두 페이지에 나오거나, 정렬이 미묘하게 흔들립니다. 세 증상 모두 원인이 다르고, 해결책도 다릅니다. 이 글은 세 가지를 순서대로 정리합니다.

## from/size가 1만 건에서 멈추는 이유 {#from-size-limit}

기본 동작은 단순합니다. `from`은 건너뛸 건수, `size`는 가져올 건수이고, `size`의 기본값은 10입니다.

~~~text
GET /_search
{
  "from": 5,
  "size": 20,
  "query": { "match": { "title": "elasticsearch" } }
}
~~~

문제는 이 요청이 **샤드마다** 처리된다는 점입니다. 각 샤드는 요청한 페이지의 문서뿐 아니라 그 앞 페이지들의 문서까지 메모리에 올린 뒤에 잘라 냅니다. 2만 번째 문서를 보려면 20,000건을 각 샤드에서 정렬해 봐야 한다는 뜻입니다. 공식 문서에도 깊은 페이지와 큰 결과 집합은 메모리·CPU를 크게 늘려 성능 저하나 노드 장애로 이어질 수 있다고 적혀 있습니다.

그래서 기본 안전장치가 있습니다. `from + size`는 인덱스 설정 `index.max_result_window`(기본값 10,000)를 넘을 수 없습니다. 이 한도를 올리면 에러는 사라지지만, 위에서 설명한 비용도 함께 올라갑니다. **한도를 올리는 건 해결이 아니라 문제를 뒤로 미루는 것입니다.**

## search_after: 값을 기억하고 그 뒤부터 {#search-after}

`search_after`는 다음 페이지를 "몇 건 건너뛰어"가 아니라 "이 값 다음부터"로 요청합니다. 마지막으로 받은 문서의 정렬 값 배열을 그대로 넘깁니다.

~~~text
GET /twitter/_search
{
  "query": { "match": { "title": "elasticsearch" } },
  "sort": [
    { "date": "asc" },
    { "tie_breaker_id": "asc" }
  ]
}
~~~

응답의 각 히트에는 `sort` 배열이 붙습니다. 마지막 히트의 값을 다음 요청의 `search_after`에 넣으면 됩니다.

~~~text
GET /twitter/_search
{
  "query": { "match": { "title": "elasticsearch" } },
  "search_after": [1463538857, "654323"],
  "sort": [
    { "date": "asc" },
    { "tie_breaker_id": "asc" }
  ]
}
~~~

여기서 지켜야 할 규칙이 있습니다.

- `query`와 `sort`는 페이지마다 **완전히 같아야** 합니다
- `sort`에 **문서마다 유일한 값**이 마지막 키로 들어가야 합니다(`tie_breaker_id` 같은 필드)
- `from`을 쓴다면 `0`(기본값)이어야 합니다

두 번째 규칙을 빼먹으면 페이지 사이에서 문서가 중복되거나 누락됩니다. 문서에 적힌 이유는 이렇습니다. Elasticsearch는 Lucene 내부 문서 ID를 tie-breaker로 쓰는데, 이 ID는 **같은 데이터의 복제본 사이에서도 다를 수 있어서** 정렬 값이 같은 문서들의 순서가 흔들립니다. 정렬 키가 유일하지 않으면 "이 값 다음"이 매번 다른 지점을 가리키게 됩니다.

## PIT: 페이지 사이에 색인이 바뀌는 문제 {#pit}

`search_after`에도 구멍이 있습니다. 페이지를 넘기는 사이에 새 문서가 색인되거나 강제 refresh가 일어나면 정렬 순서가 바뀌어서, 이미 본 문서가 다시 나오거나 못 본 문서가 사라집니다.

PIT(Point In Time)는 그 시점의 인덱스 상태를 고정합니다.

~~~text
POST /my-index-000001/_pit?keep_alive=1m
~~~

응답으로 PIT ID가 옵니다. 검색할 때는 인덱스를 경로에 쓰지 않고, PIT ID를 본문에 넣습니다.

~~~text
GET /_search
{
  "size": 100,
  "query": { "match": { "user.id": "elkbee" } },
  "pit": {
    "id": "46ToAwMDaWR5BXV1aWQy...",
    "keep_alive": "1m"
  },
  "sort": [
    { "@timestamp": { "order": "asc" } }
  ]
}
~~~

PIT를 쓰면 `_shard_doc`이라는 tie-breaker가 자동으로 붙습니다. 문서에 따르면 `_shard_doc`은 PIT 안에서 문서마다 유일하고 값이 변하지 않으므로, 정렬 키를 따로 만들 필요가 없습니다. 정렬을 `_shard_doc` 기준으로 하고 전체 건수를 세지 않으면 가장 빠른 경로가 됩니다.

주의할 점 두 가지.

1. **응답의 `pit_id`를 다음 요청에 써야 합니다.** PIT ID는 요청마다 갱신될 수 있습니다
2. **다 쓴 PIT는 닫아야 합니다.** `keep_alive`가 지나면 자동으로 정리되지만, 사용량이 많은 서비스에서는 명시적으로 닫는 편이 안전합니다

## 실제 루프 코드 {#code}

문서의 규칙을 그대로 코드로 옮기면 이렇게 됩니다. `httpx` 기준이고, 정렬에 유일한 키(`_id`)를 넣었습니다.

~~~python
import httpx

BASE = "http://localhost:9200"
INDEX = "documents"

def search_all(query: dict, size: int = 100, max_pages: int = 50):
    with httpx.Client(base_url=BASE, timeout=30) as client:
        pit = client.post(f"/{INDEX}/_pit", params={"keep_alive": "1m"})
        pit.raise_for_status()
        pit_id = pit.json()["id"]

        search_after = None
        try:
            for _ in range(max_pages):
                body = {
                    "size": size,
                    "query": query,
                    "pit": {"id": pit_id, "keep_alive": "1m"},
                    "sort": [{"_shard_doc": "asc"}],
                    "track_total_hits": False,
                }
                if search_after:
                    body["search_after"] = search_after

                res = client.post("/_search", json=body)
                res.raise_for_status()
                data = res.json()

                pit_id = data.get("pit_id", pit_id)  # 갱신된 PIT ID 유지
                hits = data["hits"]["hits"]
                if not hits:
                    break

                yield from hits
                search_after = hits[-1]["sort"]
        finally:
            client.delete("/_pit", json={"id": pit_id})
~~~

포인트는 세 가지입니다. PIT ID를 매 응답에서 갱신할 것, `search_after`에 마지막 히트의 `sort` 배열을 그대로 넣을 것, `finally`에서 PIT를 닫을 것.

## 무한 스크롤과의 접점 {#infinite-scroll}

무한 스크롤은 `search_after`와 잘 맞습니다. 다음 페이지를 "현재까지 본 마지막 문서 다음"으로 요청하면 되니까요. 대신 설계 결정이 두 개 남습니다.

- **PIT 수명을 UI 세션에 맞춘다.** `keep_alive`를 1분으로 두고, 스크롤이 멈추면 PIT가 정리됩니다. 사용자가 5분 뒤에 다시 내리면 그때는 새 PIT를 열고 처음부터 이어 붙이거나, 커서를 무효화하고 목록을 새로 고쳐야 합니다
- **새 문서의 노출을 포기한다.** PIT를 유지하는 동안 새로 색인된 문서는 목록에 나타나지 않습니다. 실시간성이 중요한 피드라면 이 트레이드오프를 제품 결정으로 올려야 합니다

## 전체 건수를 셀 때의 함정 {#total-hits}

`hits.total`은 기본적으로 10,000건까지만 정확히 셉니다. 그보다 많으면 `"relation": "gte"`로 돌아와서, 값이 "적어도 이만큼"이라는 뜻이 됩니다. 화면에 "총 12,345건"처럼 정확한 숫자를 띄우려면 `track_total_hits: true`를 켜야 하고, 그만큼 느려집니다. 문서에 적힌 대로 `true`는 Max WAND 최적화를 끄기 때문에 비용이 실제로 붙습니다.

정확한 총건수가 정말 필요한 화면인지 먼저 물어보세요. "1만 건 이상"만 보여 줘도 되는 경우가 많습니다.

## 체크리스트 {#checklist}

- 정렬 마지막 키가 문서마다 유일한가
- 페이지 사이에 `query`와 `sort`가 완전히 같은가
- PIT를 열었으면 닫았는가
- `hits.total`을 정확히 쓸 화면인가
- `from/size`를 여전히 깊게 쓰는 화면이 남아 있지 않은가
- 여러 인덱스를 함께 볼 때 `date`/`date_nanos`가 섞여 있지 않은가(섞여 있으면 `numeric_type`과 `format`을 맞춰야 합니다)

## 참고한 문서 {#sources}

- [Paginate search results](https://www.elastic.co/guide/en/elasticsearch/reference/current/paginate-search-results.html)
- [The _search API — track_total_hits](https://www.elastic.co/docs/solutions/search/the-search-api)
- [Search API 레퍼런스](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-search)
