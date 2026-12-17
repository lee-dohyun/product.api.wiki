# DB 스키마 · Flyway 마이그레이션

`product.api`는 PostgreSQL `catalogdb` (pgvector 확장 포함)를 사용하며 `ddl-auto: validate` + `flyway.enabled: true` 로 운영됩니다.

## 도메인별 스키마 진화 (`V1` ~ `V29`)

### 카탈로그 · 옵션 · 메인 · 데모 시드 (`V1` ~ `V13`, `V18`)
| 버전 | 내용 |
|---|---|
| `V1` | `categories`, `products`, `product_images`, `inventories`, `inventory_transactions` |
| `V2` | `product_options`, `product_option_values`, `product_variants`, `product_variant_option_values` 및 `inventories.variant_id` (`uq_inventories_variant_id`) |
| `V4` | `channels` 및 `categories.channel_id` (채널별 카테고리명 유니크 제약) |
| `V5`, `V7` | `banners` 테이블 및 배너 배경 색상 디자인 토큰 정정 |
| `V6`, `V12` | `wishlist_items` (찜) 및 `fk_wishlist_product` CASCADE 삭제 |
| `V8`~`V11` | `categories`/`products`/`banners` `is_demo` 플래그 및 데모 카탈로그 시드/이미지 갱신 |
| `V13` | `products` 표시 속성 추가 (`list_price`, `rating_avg`, `review_count`, `shipping_badge`, `free_shipping`, `brand`) |
| `V18` | `categories.sort_order` 및 `idx_categories_channel_sort` |

### 재고 멱등성 · 부분복원 · 교환 (`V3`, `V24` ~ `V26`)
| 버전 | 내용 |
|---|---|
| `V3` | `uq_inventory_transactions_order_deduct` 부분 유니크 인덱스, 음수 재고 방지 CHECK 제약 |
| `V24` | `inventory_transactions` 취소/역전 표시 및 `uq_inventory_transactions_order_active_deduct` |
| `V25` | 클레임 부분 복원/차감 멱등용 `uq_inventory_transactions_claim_restore` |
| `V26` | `inventory_transactions_type_check` 에 교환(`EXCHANGE`) 유형 확장 |

### 판매자 · 검수 · 정책 · 오퍼 (`V14`, `V16` ~ `V17`, `V19` ~ `V23`)
| 버전 | 내용 |
|---|---|
| `V14` | `sellers`, `seller_documents`, `seller_status_history`, `products.seller_id`/`status` |
| `V16` | `category_requirements`, `product_attributes`, `seller_category_permissions`, `product_submissions`, `submission_issues` |
| `V17` | `offers` (변형별 판매자 오퍼) |
| `V19` | `uq_product_submissions_open_per_product` (상품당 미종결 검수 1건 제한) |
| `V20`~`V23` | `product_policies` (판매·배송 정책), 배송 배지 명칭 정정, 생활용품/가전 고시 요구사항 |

### RAG 임베딩 · 리뷰 · 감사 로그 · 성능 인덱스 (`V15`, `V27` ~ `V29`)
| 버전 | 내용 |
|---|---|
| `V15` | `CREATE EXTENSION IF NOT EXISTS vector`, `product_embeddings` 테이블 |
| `V27` | `admin_audit_logs` 테이블 및 조회 인덱스 |
| `V28` | `product_reviews`, `product_review_reports` (평점/리뷰 모더레이션) |
| `V29` | `idx_product_images_product_id`, `idx_products_status_id_desc`, `idx_products_cat_status_id_desc`, `idx_inventory_transactions_inventory_id` 성능 인덱스 4종 |

## 스키마 변경 주의사항
- `V*__*.sql` 기배포 파일 수정 금지.
- push 직전 `git fetch && git ls-tree origin/main src/main/resources/db/migration/` 로 다음 버전 번호 충돌을 확인합니다.
- `@Enumerated(EnumType.STRING)` 값 추가 시 PostgreSQL 기존 `CHECK` 제약도 `ALTER` 로 넓혀야 합니다(`V26` 참고).
