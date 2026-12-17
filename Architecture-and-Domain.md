# 아키텍처 · 도메인 모델

도메인 용어와 상태·판매 정책의 표준 기준은 [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary) 를 따릅니다.

## 1. 재고 차감 · 복구 아키텍처

재고 도메인은 트랜잭션 전파 사고(posselect #211) 이후 **경계 분리**로 설계되어 있습니다.

```mermaid
flowchart LR
    OrderAPI["order.api"] -->|"POST /internal/inventory/*"| InvCtrl["InventoryController"]
    InvCtrl --> DedSvc["InventoryDeductionService<br/>(@Transactional 없음, @CacheEvict)"]
    DedSvc --> Deductor["InventoryDeductor<br/>(@Transactional 쓰기 전담)"]
    Deductor --> DB["PostgreSQL (inventories, inventory_transactions)"]
    AdminProd["ProductService (관리자 상품수정)"] --> InvSvc["InventoryService<br/>(클래스 레벨 readOnly=true -> 합류 전용)"]
```

- **`InventoryDeductionService` (`@Transactional` 없음)**: `InventoryDeductor` 호출 바깥에서 `DataIntegrityViolationException` (주문/클레임 키 유니크 인덱스 충돌)을 잡아 중복 차감·교환·부분복원 요청을 멱등 성공으로 처리하고 현재 잔고를 반환합니다.
- **이중 방어**: 응용 계층의 이력 조회 + DB 부분 유니크 인덱스(`uq_inventory_transactions_order_active_deduct`, `uq_inventory_transactions_claim_restore`) 및 음수 방지 CHECK 제약.
- **주의**: `InventoryService` 는 클래스 레벨 `@Transactional(readOnly = true)` 가 선언되어 있어 기존 `ProductService` 쓰기 트랜잭션 합류 전용입니다. 새 쓰기 경로를 여기에 추가하면 안 됩니다.

---

## 2. Redis 캐시 전략 (`CacheNames`, `RedisConfig`)

| 캐시명 상수 | 키/값 | TTL | 값 타입 |
|---|---|---|---|
| `CacheNames.PRODUCT` (`"product"`) | 상품 ID | 10분 | `ProductResponse` |
| `CacheNames.MAIN_BEST` (`"main-best"`) | 메인 베스트 | 5분 | `List<ProductSummaryResponse>` |
| `CacheNames.MAIN_NEW` (`"main-new"`) | 메인 신상 | 5분 | `List<ProductSummaryResponse>` |
| `CacheNames.MAIN_BY_CATEGORY` (`"main-by-category"`) | 카테고리별 | 10분 | `Map<String, List<ProductSummaryResponse>>` |
| `CacheNames.MAIN_BANNERS` (`"main-banners"`) | 배너 | 10분 | `List<BannerResponse>` |

- **직렬화 분리**: Spring Boot 4 웹 계층은 Jackson 3를 쓰지만, Redis 캐시 직렬화는 기존 캐시 포맷 호환을 위해 Jackson 2(`com.fasterxml.jackson.databind.ObjectMapper`)를 사용합니다.
- **카테고리 맵 키 타입**: JSON 객체 키는 문자열이므로 `Map<String, ...>` 로 역직렬화해야 `ClassCastException` 을 피합니다.
- **새 캐시 추가 시**: `CacheNames` 와 `RedisConfig.cacheSpecs()` 양쪽에 반드시 등록해야 `cacheDefaults`(`ProductResponse` 고정) 폴백으로 인한 역직렬화 실패를 막을 수 있습니다(`MainCacheSerializationTest` 로 검증).
- **무효화**: 상품·옵션·재고 차감/복원 시 `MAIN_BEST`, `MAIN_NEW`, `MAIN_BY_CATEGORY` 및 해당 `PRODUCT` 캐시를 무효화합니다.

---

## 3. 카탈로그 · 판매자 · 검수 · 리뷰 · RAG Q&A

1. **카탈로그/변형/오퍼**: `categories` (채널별 계층, `sort_order`), `products` (`list_price`, `rating_avg`, `review_count`, `shipping_badge`, `free_shipping`, `brand`, `is_demo`), `product_options`/`product_option_values`/`product_variants`, 판매 정책(`product_policies`), 판매자 오퍼(`offers`). Hibernate `default_batch_fetch_size: 100` 으로 목록 N+1 을 완화합니다.
2. **판매자 & 파트너 검수 (`SellerController`, `PartnerController`, `SubmissionController`)**:
   - 판매자 등록·서류(`seller_documents`)·상태 이력(`seller_status_history`) 및 카테고리 권한(`seller_category_permissions`).
   - 카테고리별 필수 속성(`category_requirements`)과 상품 속성(`product_attributes`)을 채운 뒤 검수(`product_submissions`)를 제출하고, 승인(`approve`)·수정요청(`request-fix`)·재제출(`resubmit`) 흐름을 거칩니다. 상품당 미종결 검수는 1건으로 제한됩니다(`V19`).
3. **상품 리뷰 (`ReviewController`, `AdminReviewController`)**:
   - `order.api` 의 `/internal/orders/.../review-eligibility` 로 구매 확정·작성 자격을 확인한 뒤 리뷰(`product_reviews`)를 작성하고 평점·리뷰 수를 자동 집계합니다.
   - 사용자 신고(`product_review_reports`) 및 관리자 노출/숨김 모더레이션(`admin_audit_logs` 기록).
4. **RAG 상품 Q&A (`ProductQaController`, `ProductEmbeddingService`, `ProductQaService`)**:
   - PostgreSQL `vector` 확장(`product_embeddings`) + OpenAI 임베딩(`text-embedding-3-small`) 및 채팅(`gpt-4o-mini`)으로 상품 설명 기반 질의응답을 제공합니다.
   - `OPENAI_API_KEY` 미설정 시 부팅은 정상 완료되며, Q&A 호출 시점에만 `503` (`RagUnavailableException`)을 반환합니다.
