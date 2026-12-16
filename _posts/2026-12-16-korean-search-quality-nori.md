---
title: "한국어 검색 품질, nori 기본값에서 무너지는 지점"
description: "Elasticsearch nori 분석기의 기본값(decompound_mode=discard)이 왜 복합어 검색을 놓치는지, 색인 분석기와 검색 분석기를 나누고 동의어·사용자 사전을 얹는 순서를 정리했습니다."
date: 2026-12-16 19:00:00 +0900
categories: [검색]
tags: [Elasticsearch, nori, 한국어검색, BM25]
---

한국어 검색이 이상할 때 원인은 대개 두 곳 중 하나입니다. **색인된 토큰과 사용자가 입력한 토큰이 다르거나**, 토큰은 같은데 **점수가 엉뚱한 문서를 위로 올리는** 경우입니다. 이 글은 앞쪽, 그러니까 nori 분석기 설정에서 무너지는 지점을 다룹니다.

결론부터 적으면 이렇습니다. 기본 `nori` 분석기는 복합어를 쪼개서 원형을 버리고(`decompound_mode: discard`), 검색 시점에만 동의어를 얹을 수 있는데 이 두 가지를 모르고 색인하면 "가곡역"으로 검색했을 때 "가곡역" 문서가 안 나오는 일이 생깁니다.

## nori가 하는 일 {#what-nori-does}

nori는 mecab-ko-dic 사전을 쓰는 한국어 형태소 분석기입니다. `nori` 분석기 하나는 다음 네 가지를 묶은 것입니다.

- `nori_tokenizer` — 문장을 형태소로 나눈다
- `nori_part_of_speech` — 지정한 품사 태그의 토큰을 버린다(조사·어미 정리에 쓴다)
- `nori_readingform` — 한자를 한글 독음으로 바꾼다
- `lowercase` — 영문을 소문자로

여기서 검색 품질을 실제로 흔드는 건 토크나이저의 `decompound_mode`입니다.

## 기본값 discard가 만드는 구멍 {#discard-mode}

`decompound_mode`는 복합어를 어떻게 다룰지 정합니다. 공식 문서의 예시를 그대로 옮기면 이렇습니다.

| 모드 | `가곡역`의 토큰 |
| --- | --- |
| `none` | 가곡역 |
| `discard` (기본값) | 가곡, 역 |
| `mixed` | 가곡역, 가곡, 역 |

`discard`는 복합어를 분해하고 **원형을 버립니다.** 색인에 `가곡역`이라는 토큰이 없으니, 사용자가 "가곡역"을 입력했을 때 검색 시점 분석기가 같은 방식으로 `가곡, 역`으로 쪼개면 그나마 맞습니다. 문제는 검색 분석기를 따로 두거나, 사용자가 "가곡역맛집"처럼 붙여 썼을 때입니다. 쪼개지는 단위가 어긋나면서 매칭이 끊깁니다.

`mixed`는 원형을 남기면서 분해도 같이 색인합니다. 문서에 따르면 `mixed` 모드에서 `세종시`는 `세종시`(positionLength 2), `세종`, `시` 세 토큰으로 나옵니다. 원형과 분해형이 같은 위치에 겹쳐 있으니, "세종시"로도 "세종"으로도 걸립니다. 색인 크기가 조금 늘어나는 대신 재현율(recall)을 지키는 쪽입니다.

먼저 무엇이 색인되는지 눈으로 확인하는 게 좋습니다.

~~~text
GET /products/_analyze
{
  "tokenizer": "nori_tokenizer",
  "text": "가곡역 맛집",
  "explain": true
}
~~~

`explain: true`를 붙이면 토큰마다 품사 태그와 위치가 같이 나옵니다. 여기서 `decompound_mode`를 `mixed`로 바꿔 같은 요청을 다시 던져 보면 두 결과의 차이가 바로 보입니다. 이 확인 없이 설정을 바꾸는 건 운에 맡기는 일입니다.

## 색인 분석기와 검색 분석기를 나눈다 {#split-analyzers}

실무에서 가장 자주 나오는 실수는 두 분석기를 하나로 쓰는 것입니다. 색인은 한 번만 하고, 검색은 설정을 바꿔 가며 계속 튜닝합니다. 그러니 색인은 안정적으로, 검색은 유연하게 두는 게 맞습니다.

~~~text
PUT /products
{
  "settings": {
    "index": {
      "analysis": {
        "tokenizer": {
          "nori_mixed": {
            "type": "nori_tokenizer",
            "decompound_mode": "mixed"
          }
        },
        "filter": {
          "synonym_search": {
            "type": "synonym_graph",
            "synonyms_path": "analysis/synonyms_ko.txt",
            "updateable": true
          }
        },
        "analyzer": {
          "ko_index": {
            "type": "custom",
            "tokenizer": "nori_mixed",
            "filter": ["nori_part_of_speech", "lowercase"]
          },
          "ko_search": {
            "type": "custom",
            "tokenizer": "nori_mixed",
            "filter": ["nori_part_of_speech", "lowercase", "synonym_search"]
          }
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "ko_index",
        "search_analyzer": "ko_search"
      },
      "body": {
        "type": "text",
        "analyzer": "ko_index",
        "search_analyzer": "ko_search"
      }
    }
  }
}
~~~

핵심은 `synonym_graph`가 **검색 분석기 전용**이라는 점입니다. 공식 문서에도 색인 시점에 동의어를 적용하려면 `synonym` 필터를 쓰라고 나옵니다. `synonym_graph`는 여러 단어로 된 동의어를 위치 그래프로 처리하는데, 이걸 색인에 넣으면 문서 하나가 의도하지 않은 위치까지 확장되면서 색인이 부풀고, 나중에 동의어를 고치려면 재색인을 해야 합니다.

동의어 파일은 이런 식으로 씁니다. 쉼표는 같은 뜻 묶음, `=>`는 왼쪽을 오른쪽으로 바꾸는 명시적 규칙입니다.

~~~text
# config/analysis/synonyms_ko.txt
노트북, 랩탑, laptop
아이폰, 아이폰14, iphone
에어컨 => 에어컨디셔너
~~~

`updateable: true`를 두면 파일을 고친 뒤 `POST /products/_reload_search_analyzers`로 재색인 없이 반영됩니다. 문서에 나오는 대로 동의어 필터를 여러 개 체인으로 잇는 대신, 관리형 동의어 세트(`synonyms_set`)를 쓰거나 한 필터에 여러 파일을 모으는 편이 동작이 예측 가능합니다.

주의할 점이 하나 더 있습니다. 동의어 필터 **앞에 있는** 토큰 필터가 동의어 파일의 각 줄에도 그대로 적용됩니다. nori 뒤에 동의어 필터를 두면 사전 파일의 단어도 nori로 분석되므로, 사전에 넣은 표현이 실제로 어떤 토큰이 되는지 `_analyze`로 확인해야 합니다.

## 사용자 사전은 마지막 수단으로 {#user-dictionary}

신조어나 제품명은 mecab-ko-dic에 없습니다. 이때 `user_dictionary`(파일)나 `user_dictionary_rules`(인라인)로 명사를 추가합니다. 형식은 첫 토큰이 추가할 명사, 뒤에 분해 결과를 선택적으로 적습니다.

~~~json
{
  "settings": {
    "index": {
      "analysis": {
        "tokenizer": {
          "nori_user": {
            "type": "nori_tokenizer",
            "decompound_mode": "mixed",
            "user_dictionary_rules": ["셀프체크아웃", "셀프체크아웃 셀프 체크아웃"]
          }
        }
      }
    }
  }
}
~~~

인라인 규칙은 인덱스 설정에 들어가므로, 바꾸려면 인덱스를 다시 만들어야 합니다. 사전이 자주 바뀌는 서비스라면 토크나이저 정의에 넣기보다, 애초에 검색 시점 동의어나 별도 사전 관리로 푸는 편이 운영이 편합니다. `lenient: true`는 사전에 중복 항목이 있을 때 오류 대신 무시하게 해 줍니다.

## 점수는 그 다음 문제다 {#bm25-boost}

분석기가 맞으면 그다음이 점수입니다. Elasticsearch 기본 유사도는 BM25이고, 필드 가중은 `boost`로 줍니다.

~~~text
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "가곡역 맛집",
      "fields": ["title^3", "body"],
      "minimum_should_match": "70%"
    }
  }
}
~~~

`title^3`은 제목에서 맞은 문서를 위로 올리라는 뜻입니다. 여기서 자주 하는 실수는 숫자를 감으로 정하고 끝내는 것입니다. `3`이 좋은 값인지는 판단셋(질의 30~50개와 정답 문서)을 만들어 재 보기 전에는 알 수 없습니다. BM25의 `k1`(용어 빈도 포화)과 `b`(문서 길이 정규화)도 마찬가지로, 문서 길이가 크게 다른 인덱스에서 기본값이 불리하게 작동할 때만 건드리는 게 좋습니다.

## 확인 순서 {#checklist}

색인 전에 이 순서로 확인하면 대부분의 문제를 미리 잡습니다.

1. `_analyze`로 대표 문장 10개를 색인 분석기와 검색 분석기로 각각 돌려 토큰을 비교한다
2. 복합어가 많은 도메인어면 `decompound_mode: mixed`를 검토한다
3. 동의어는 검색 분석기에만 넣고, `_reload_search_analyzers`로 반영되는지 확인한다
4. `_explain`으로 상위 5건의 점수 근거를 읽는다
5. 판단셋으로 재현율과 상위 정확도를 재고 나서 boost를 만진다

## 참고한 문서 {#sources}

- [Korean (nori) analysis plugin](https://www.elastic.co/docs/reference/elasticsearch/plugins/analysis-nori)
- [nori analyzer](https://www.elastic.co/docs/reference/elasticsearch/plugins/analysis-nori-analyzer)
- [nori_tokenizer](https://www.elastic.co/docs/reference/elasticsearch/plugins/analysis-nori-tokenizer)
- [Synonym graph token filter](https://www.elastic.co/docs/reference/text-analysis/analysis-synonym-graph-tokenfilter)
