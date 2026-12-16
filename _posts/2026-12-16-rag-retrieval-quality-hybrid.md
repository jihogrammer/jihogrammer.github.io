---
title: "RAG에서 답변 품질을 결정하는 건 검색이다"
description: "BM25와 벡터 검색을 RRF로 합치는 방법, 청킹 크기를 정하는 기준, 리랭킹 위치, 그리고 검색만 따로 재는 평가 방법을 Elasticsearch 문서 기준으로 정리했습니다."
date: 2026-12-16 20:00:00 +0900
categories: [검색]
tags: [RAG, 하이브리드검색, Elasticsearch, 벡터검색]
---

RAG가 이상하게 답할 때 생성 모델을 바꾸는 건 대개 순서가 틀렸습니다. 근거 문서에 정답이 없는데 프롬프트로 메울 수는 없기 때문입니다. 검색이 상위 10건 안에 정답 청크를 못 넣으면 그 뒤 단계는 전부 손실입니다. 이 글은 그 앞단, 검색 쪽에서 실제로 손대는 것들을 정리합니다.

## BM25와 벡터, 둘 다 필요하다 {#why-hybrid}

BM25는 질의 단어가 문서에 있는지를 봅니다. 고유명사, 제품 코드, 오타 없는 정확한 표현에서 강합니다. 대신 "환불 어떻게 해"와 "반품 절차"처럼 단어가 겹치지 않는 질의에는 약합니다.

벡터 검색은 의미가 가까운 청크를 찾습니다. 대신 모델이 학습하지 못한 사내 용어나 신조어, 그리고 숫자·코드 같은 토큰에서는 BM25보다 자주 틀립니다. 두 방식의 실패 지점이 서로 다르기 때문에 합치는 것이 의미가 있습니다.

## RRF로 합친다 {#rrf}

점수 스케일이 다른 두 검색 결과를 더하려면 정규화가 필요합니다. RRF(Reciprocal Rank Fusion)는 점수 대신 **순위**만 씁니다. 문서 d의 점수는 각 결과 집합에서의 순위의 역수를 더한 값입니다.

~~~text
score(d) = Σ 1 / (k + rank(result(q), d))
~~~

Elasticsearch는 `retriever` 아래 `rrf`로 이걸 제공합니다. 공식 문서의 예시를 그대로 옮기면 이렇습니다.

~~~json
GET example-index/_search
{
  "retriever": {
    "rrf": {
      "retrievers": [
        {
          "standard": {
            "query": { "term": { "text": "shoes" } }
          }
        },
        {
          "knn": {
            "field": "vector",
            "query_vector": [1.25, 2, 3.5],
            "k": 50,
            "num_candidates": 100
          }
        }
      ],
      "rank_window_size": 50,
      "rank_constant": 20
    }
  }
}
~~~

문서에 적힌 기본값과 제약은 다음과 같습니다.

- `rank_constant` 기본값은 60이고, 값이 클수록 하위 순위 문서의 영향이 커집니다
- `rank_window_size` 기본값은 `size`이고, `size`보다 작을 수 없습니다
- 자식 리트리버는 최소 2개가 필요합니다
- `rrf`는 aggregation, `from`, suggester, highlighting, collapse는 지원하지만 `scroll`, `sort`, `rescore`는 지원하지 않습니다
- 하위 검색을 `sub_searches`로 조합하는 방식은 더 이상 지원되지 않고, `retriever` API를 써야 합니다

실무에서 자주 걸리는 것은 마지막 항목입니다. 예전 예제를 그대로 가져오면 `rank: { rrf: {} }`와 `sub_searches` 조합이 동작하지 않습니다.

`k`와 `num_candidates`도 감으로 정하면 안 됩니다. 문서 설명대로 `num_candidates`는 후보를 얼마나 넓게 볼지(정확도), `k`는 최종적으로 몇 개를 가져올지(비용)를 정합니다. RAG에서는 최종 답변에 쓸 청크가 5~10개라도, 후보는 100개 이상 봐야 리랭킹이 의미를 가집니다.

## 청킹은 크기보다 경계가 중요하다 {#chunking}

"몇 자로 자르면 되나"에 정답은 없습니다. 대신 지킬 만한 규칙은 있습니다.

- **문서 구조를 먼저 존중한다.** 제목, 소제목, 목록 단위로 자르고, 그래도 길면 그 안에서 다시 자른다
- **청크마다 맥락을 붙인다.** 문서 제목과 소제목을 청크 앞에 붙여 두면, 검색된 청크 하나만 보고도 무슨 문서의 어느 부분인지 알 수 있다
- **오버랩은 문장 경계에서 준다.** 문장 중간에서 잘린 청크는 어떤 모델로도 복구되지 않는다
- **표와 코드는 따로 다룬다.** 표를 문장처럼 잘라 임베딩하면 숫자와 헤더의 대응이 깨진다

짧은 파이썬 함수 하나로 문장 경계를 지키는 분할은 이렇게 됩니다.

~~~python
def chunk(text, size=600, overlap=100):
    """문장 경계에서 자르는 단순 분할. size와 overlap은 글자 수 기준."""
    if not text:
        return []
    chunks, start = [], 0
    while start < len(text):
        end = min(start + size, len(text))
        cut = text.rfind(".", start, end)
        if cut != -1 and cut - start > size * 0.6:
            end = cut + 1
        chunks.append(text[start:end].strip())
        if end >= len(text):
            break
        start = max(end - overlap, start + 1)
    return chunks
~~~

크기는 600자 근처에서 시작해 평가로 옮기는 편이 낫습니다. 청크가 크면 한 청크에 여러 주제가 섞여 검색 정확도가 떨어지고, 작으면 문맥이 끊깁니다. 판단 기준은 감이 아니라 다음 항목의 수치입니다.

## 리랭킹은 2단계로 붙인다 {#reranking}

1단계는 넓게(수십~수백 건), 2단계는 좁게(정답 후보 5~10건) 가져오는 구조가 비용과 품질의 균형점입니다. Elasticsearch에는 `rescore`가 있어서 1단계에서 가져온 상위 문서만 비싼 알고리즘으로 다시 정렬할 수 있습니다. 문서 기준으로 `window_size` 기본값은 10이고, 일반적으로 상위 100~500건에 적용합니다.

~~~json
POST /chunks/_search
{
  "query": {
    "match": { "text": "환불 절차" }
  },
  "rescore": {
    "window_size": 50,
    "query": {
      "rescore_query": {
        "match_phrase": { "text": { "query": "환불 절차", "slop": 2 } }
      },
      "query_weight": 0.7,
      "rescore_query_weight": 1.2
    }
  }
}
~~~

`rescore`는 원 질의 점수와 재점수 점수를 선형 결합하고, `query_weight`와 `rescore_query_weight`로 비중을 조절합니다. 여기서 주의할 점이 하나 있습니다. **명시적인 `sort`가 있으면 `rescore`는 오류를 냅니다.** 최신순 정렬을 하면서 리랭킹도 하려면, 정렬을 점수 기준으로 두고 시간 필터를 질의에 넣는 식으로 바꿔야 합니다.

## 평가를 검색 따로, 답변 따로 {#evaluation}

RAG 평가에서 가장 흔한 실수는 답변 품질만 보는 것입니다. 그러면 검색이 틀린 건지 생성이 틀린 건지 알 수 없습니다. 검색은 질의 30~50개와 정답 청크 목록으로 따로 잽니다.

~~~python
def recall_at_k(retrieved, relevant, k=10):
    """상위 k개 안에 정답 청크가 얼마나 들어왔는지."""
    if not relevant:
        return 0.0
    return len(set(retrieved[:k]) & set(relevant)) / len(relevant)

def mrr(retrieved, relevant):
    """첫 정답 청크의 순위 역수."""
    for i, doc_id in enumerate(retrieved, start=1):
        if doc_id in relevant:
            return 1.0 / i
    return 0.0
~~~

재현율은 "정답이 후보에 들어왔나", MRR은 "정답이 얼마나 위에 있나"를 봅니다. 답변 품질이 떨어질 때 이 두 수치가 함께 떨어지면 검색 문제, 재현율은 그대로인데 MRR만 떨어지면 리랭킹이나 프롬프트 문제로 좁혀집니다. 이 구분이 없으면 파라미터를 바꿀 때마다 무엇이 좋아졌는지 알 수 없습니다.

## 자주 밟는 함정 {#pitfalls}

- **임베딩 모델을 바꾸면 전체 재색인이다.** 차원이 달라지면 `dims`도 바뀌므로 인덱스를 새로 만들어야 합니다. 모델 교체 비용을 처음부터 계산에 넣어야 합니다
- **권한·날짜 필터를 나중에 걸면 안 된다.** 검색 결과를 받은 뒤 애플리케이션에서 거르면 상위 k개가 비어 버립니다. 질의 안에서 사전 필터로 걸어야 합니다
- **`k`만 늘리면 좋아질 것 같지만 아니다.** 노이즈 청크가 늘면 생성 모델이 엉뚱한 근거를 인용합니다. 늘릴 것은 `num_candidates`이고, 최종 청크 수는 따로 정해야 합니다
- **`dense_vector`는 기본적으로 `_source`에 안 들어간다.** 응답 크기를 줄이려는 기본 동작이므로, 벡터를 다시 꺼내야 하는 설계라면 `fields`나 `_source` 설정을 확인해야 합니다

## 참고한 문서 {#sources}

- [Reciprocal rank fusion](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)
- [Retrievers](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers)
- [Rescore search results](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/rescore-search-results)
- [Dense vector field type](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dense-vector)
