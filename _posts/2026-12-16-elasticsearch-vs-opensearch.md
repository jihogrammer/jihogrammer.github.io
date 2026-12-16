---
title: "Elasticsearch와 OpenSearch, 지금 시작한다면 무엇을 고를까"
description: "7.10에서 갈라진 두 검색 엔진의 라이선스(ELv2·SSPL·AGPL vs Apache 2.0), 기능 차이, 운영 비용 구조를 공식 문서 기준으로 비교하고 선택 기준을 정리했습니다."
date: 2026-12-16 21:00:00 +0900
categories: [검색]
tags: [Elasticsearch, OpenSearch, 검색엔진선택]
---

두 제품을 고르는 질문은 대개 "어느 쪽이 더 좋은가"로 시작하지만, 실제로 답을 가르는 건 라이선스와 운영 주체입니다. 기능 목록은 몇 달이면 서로 따라잡고, 한번 정한 엔진은 3~5년을 갑니다. 그래서 이 글은 라이선스 → 갈라진 지점 → 비용 구조 → 선택 기준 순서로 정리합니다.

## 라이선스가 먼저다 {#license-first}

2021년 Elasticsearch 7.11부터 Elasticsearch와 Kibana는 Elastic License 2.0(ELv2) 또는 SSPL로 배포됐습니다. 이 둘은 OSI 승인 오픈소스 라이선스가 아니고, 특히 ELv2는 **소프트웨어를 관리형 서비스로 제공하는 것을 금지**합니다. AWS가 이 때 OpenSearch를 만들었습니다.

그 뒤 2024년 8월 29일, Elastic은 기존 두 라이선스를 유지하면서 **AGPL v3를 추가 옵션으로** 넣었습니다. AGPL은 OSI 승인 라이선스이므로, 이 선택지를 고르면 Elasticsearch를 다시 오픈소스로 쓸 수 있습니다. 여기서 중요한 건 "셋 중 하나를 고른다"는 구조입니다. 배포판에 따라, 또는 여러분이 코드를 수정해 서비스로 제공할 계획에 따라 유리한 라이선스가 달라집니다.

OpenSearch는 다릅니다. Elasticsearch 7.10.2와 Kibana 7.10.2에서 갈라져 나온 포크이고, 프로젝트 전체가 **Apache License 2.0**입니다. 문서에 적힌 대로 사용·수정·확장·상업화·재판매에 제약이 적습니다. "관리형 서비스로 팔아도 되는가"라는 질문에는 OpenSearch가 명확하게 예스라고 답합니다.

| 항목 | Elasticsearch | OpenSearch |
| --- | --- | --- |
| 라이선스 | ELv2 / SSPL / AGPL v3 (선택) | Apache License 2.0 |
| 갈라진 기준 버전 | — (현재 계속 개발) | Elasticsearch 7.10.2 포크 |
| 1.0 출시 | — | 2021년 7월 |
| 관리형 서비스 제공 | ELv2에서는 제한, AGPL은 조건 충족 시 가능 | 가능 |

## 7.10 이후로 API가 갈라졌다 {#fork-drift}

포크 시점이 7.10이므로, 그 뒤에 추가된 기능은 서로 없습니다. 예를 들어 하이브리드 검색을 `retriever` 아래 `rrf`로 조합하는 방식은 Elasticsearch 문서에만 있습니다. 반대로 OpenSearch 쪽에도 같은 목적의 기능이 있지만 질의 문법은 다릅니다. 문서를 검색할 때 버전을 반드시 확인해야 하는 이유입니다.

호환성은 어디까지 되나. OpenSearch 문서는 다음을 보장합니다.

- OpenSearch는 Elasticsearch 7.10의 REST API와 역호환됩니다(수집·검색·관리)
- Elasticsearch 6.0~7.10에서 만든 인덱스를 읽을 수 있습니다
- Elasticsearch 7.0~7.10에서 롤링 업그레이드가 됩니다(6.x는 클러스터 재시작 필요)
- 다만 Elasticsearch 7.10용 클라이언트라도 버전 체크 코드가 있으면 동작하지 않을 수 있습니다

그래서 "Elasticsearch 7.x를 쓰다가 OpenSearch로 옮긴다"는 비교적 매끄럽고, "OpenSearch에서 Elasticsearch 최신으로 돌아온다"는 재색인이 필요한 방향입니다. 이 비대칭을 처음부터 알고 있어야 나중에 갈아타기가 두렵지 않습니다.

## 기능: 무엇을 실제로 쓰게 되는가 {#features}

기능 비교표는 금방 낡습니다. 대신 실제 프로젝트에서 먼저 부딪히는 것만 적습니다.

**Elasticsearch가 앞서는 지점**

- 한국어·일본어 등 언어 분석기와 사전 관리가 문서·예제 면에서 촘촘합니다. `nori`의 `decompound_mode`, 사용자 사전, 관리형 동의어 세트까지 한 흐름으로 설명돼 있습니다
- 벡터 검색과 BM25를 한 질의에서 합치는 API(`retriever`, RRF)가 문서화돼 있습니다
- ES|QL 같은 질의 언어와, Elastic이 직접 운영하는 관리형 서비스가 같은 회사 제품으로 이어집니다

**OpenSearch가 앞서는 지점**

- 보안, 이상 감지, 알림, 관측성이 기본 배포에 포함됩니다. 플러그인을 따로 맞출 일이 적습니다
- Apache 2.0이라 라이선스 검토를 통과시키기 쉽습니다. 특히 외부에 서비스로 제공하는 조직에서 이 항목이 결정적입니다
- AWS 관리형 서비스와의 결합이 자연스럽습니다

여기서 흔한 착각이 하나 있습니다. "오픈소스니까 기능이 더 많다"도, "상용이니까 무조건 좋다"도 아닙니다. 필요한 기능이 어느 쪽 문서에 어떻게 적혀 있는지가 기준입니다.

## 비용은 소프트웨어가 아니라 운영에서 나온다 {#cost}

라이선스 비용은 두 제품 모두 0원에서 시작할 수 있습니다. 실제 비용은 세 곳에서 발생합니다.

1. **관리형 서비스 요금** — 노드 사양과 스토리지, 그리고 어떤 기능을 쓰는지에 따라 등급이 나뉩니다. Elastic Cloud에는 구독 등급이, Amazon OpenSearch Service에는 인스턴스 과금이 있습니다. 금액은 리전과 사양에 따라 계속 바뀌므로, 견적은 각 서비스의 공식 가격표에서 현재 값으로 확인해야 합니다
2. **운영 인력** — 직접 운영하면 샤딩, 스냅샷, 업그레이드, JVM 힙 조정이 사람 시간을 먹습니다. 두 제품 모두 해당되지만, 플러그인을 직접 맞추는 쪽이 손이 더 갑니다
3. **전환 비용** — 질의 문법, 대시보드, 수집 파이프라인, 클라이언트 라이브러리가 함께 움직입니다. 엔진만 바꾸는 이벤트는 없습니다

비용 비교를 엑셀로 하고 싶다면, 소프트웨어 가격이 아니라 **3년간의 운영 인건비 + 관리형 요금 + 전환 1회 비용**으로 잡아야 실제와 가까워집니다.

## 그래서 무엇을 고를까 {#decision}

정리하면 이렇습니다.

- **검색이 제품의 핵심이고, 최신 검색·벡터 기능을 빠르게 쓰고 싶다** → Elasticsearch. 한국어 분석기 문서가 두텁고, 하이브리드 검색 API가 문서화돼 있습니다
- **로그·관측성 비중이 크고, AWS 위에서 운영하며, 라이선스 검토가 엄격하다** → OpenSearch
- **둘 다 애매하다** → 이미 팀이 운영해 본 쪽을 고르세요. 학습 비용이 기능 차이보다 큽니다

마지막으로, 결정 전에 2주만 재 보길 권합니다. 실제 데이터 100만 건을 넣고 같은 질의 50개로 다음을 비교하면 표보다 정확합니다.

- p95 검색 지연과 색인 처리량
- 형태소 분석 결과가 기대와 맞는지(`_analyze`)
- 스냅샷 복구에 걸리는 시간
- 업그레이드 한 번에 필요한 작업 목록

## 참고한 문서 {#sources}

- [Elasticsearch Is Open Source. Again! (Elastic Blog, 2024-08-29)](https://www.elastic.co/blog/elasticsearch-is-open-source-again)
- [OpenSearch FAQ — 라이선스·호환성](https://opensearch.org/faq/)
- [Reciprocal rank fusion (Elasticsearch)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)
- [nori_tokenizer (Elasticsearch)](https://www.elastic.co/docs/reference/elasticsearch/plugins/analysis-nori-tokenizer)
