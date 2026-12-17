# API 레퍼런스

`src/main/java/com/dh/product/controller/` 의 17개 컨트롤러 기준 엔드포인트 목록입니다.

## 1. 공개 · 고객 카탈로그 / 메인 / Q&A

| 컨트롤러 | 메서드 | 경로 | 설명 |
|---|---|---|---|
| `ProductController` | `GET` | `/api/products` | 공개 상품 목록 조회 |
| `ProductController` | `GET` | `/api/products/{id}` | 상품 상세 조회 |
| `ProductController` | `GET` | `/api/products/{id}/seller` | 상품 판매자 정보 조회 |
| `ProductController` | `GET` | `/api/products/{id}/policy` | 상품 판매·배송 정책 조회 |
| `CategoryController` | `GET` | `/api/categories` | 채널(`X-Channel`, 기본 `1`)별 카테고리 트리 조회 |
| `MainPageController` | `GET` | `/api/products/main/best` | 메인 베스트 상품 목록 |
| `MainPageController` | `GET` | `/api/products/main/new` | 메인 신상품 목록 |
| `MainPageController` | `GET` | `/api/products/main/by-category` | 카테고리별 추천 상품 |
| `MainPageController` | `GET` | `/api/products/main/banners` | 메인 프로모션 배너 |
| `ProductAttributeController` | `GET` | `/api/categories/{categoryId}/requirement` | 카테고리 필수 속성 요구사항 조회 |
| `ProductAttributeController` | `GET` | `/api/products/{productId}/attributes` | 상품 속성 조회 |
| `ProductVariantController` | `GET` | `/api/products/{productId}/variants` | 상품 변형(SKU) 목록 조회 |
| `ProductQaController` | `POST` | `/api/products/qa` | RAG 기반 상품 Q&A 질의 |

---

## 2. 장바구니 · 찜 · 리뷰 (고객)

| 컨트롤러 | 메서드 | 경로 | 인증/헤더 | 설명 |
|---|---|---|---|---|
| `CartController` | `GET` | `/api/cart` | 선택(`X-User-Id`) | 장바구니 조회 |
| `CartController` | `POST` | `/api/cart/items` | 선택(`X-User-Id`) | 장바구니 담기 |
| `CartController` | `PUT` | `/api/cart/items/{variantId}` | 선택(`X-User-Id`) | 장바구니 수량 변경 |
| `CartController` | `DELETE` | `/api/cart/items/{variantId}` | 선택(`X-User-Id`) | 장바구니 항목 삭제 |
| `CartController` | `DELETE` | `/api/cart` | 선택(`X-User-Id`) | 장바구니 비우기 |
| `WishlistController` | `POST` | `/api/wishlists` | 필수(`X-User-Id`) | 찜 추가/토글 |
| `WishlistController` | `GET` | `/api/wishlists` | 필수(`X-User-Id`) | 내 찜 목록 조회 |
| `WishlistController` | `GET` | `/api/wishlists/product-ids` | 필수(`X-User-Id`) | 내 찜 상품 ID 목록 |
| `WishlistController` | `DELETE` | `/api/wishlists/{productId}` | 필수(`X-User-Id`) | 찜 해제 |
| `ReviewController` | `GET` | `/api/products/{productId}/reviews` | 공개 | 상품 리뷰 목록 조회 |
| `ReviewController` | `GET` | `/api/products/{productId}/reviews/eligible` | 선택(`X-User-Id`) | 리뷰 작성 가능 여부/주문항목 확인 |
| `ReviewController` | `POST` | `/api/products/{productId}/reviews` | 회원(`X-User-Id`, `X-User-Name`) | 상품 리뷰 작성 |
| `ReviewController` | `GET` | `/api/reviews/me` | 회원(`X-User-Id`) | 내 리뷰 목록 조회 |
| `ReviewController` | `DELETE` | `/api/reviews/{reviewId}` | 회원(`X-User-Id`) | 내 리뷰 삭제 |
| `ReviewController` | `POST` | `/api/reviews/{reviewId}/report` | 회원(`X-User-Id`) | 리뷰 신고 |

---

## 3. 파트너 API (`PartnerController`, `partner` realm)

| 메서드 | 경로 | 설명 |
|---|---|---|
| `GET` | `/api/partner/products` | 내 판매자 상품 목록 조회 |
| `GET` | `/api/partner/products/{id}` | 파트너 상품 상세 조회 |
| `POST` | `/api/partner/products` | 파트너 상품 초안 등록 |
| `PUT` | `/api/partner/products/{id}` | 파트너 상품 수정 |
| `GET` / `PUT` | `/api/partner/products/{id}/policy` | 판매·배송 정책 조회/수정 |
| `PUT` | `/api/partner/products/{id}/options` | 상품 옵션 수정 |
| `PUT` | `/api/partner/products/{id}/variants/{variantId}` | 변형 가격/재고 수정 |
| `GET` | `/api/partner/categories/{categoryId}/requirement` | 카테고리 필수 속성 조회 |
| `GET` / `PUT` | `/api/partner/products/{id}/attributes` | 상품 속성 조회/저장 |
| `POST` / `GET` | `/api/partner/products/{id}/submission` | 검수 제출 / 검수 상태 조회 |

---

## 4. 관리자 API (`staff` realm)

| 컨트롤러 | 메서드 | 경로 | 설명 |
|---|---|---|---|
| `ProductController` | `GET` | `/api/products/manage` | 관리자용 전체 상품 관리 목록 |
| `ProductController` | `POST` / `PUT` / `DELETE` | `/api/products`, `/api/products/{id}` | 상품 등록·수정·삭제 |
| `ProductController` | `PUT` | `/api/products/{id}/policy` | 상품 판매 정책 수정 |
| `ProductVariantController` | `POST` / `PUT` / `DELETE` | `/api/products/{productId}/options*`, `/variants*` | 옵션·변형(SKU) 관리 |
| `ProductAttributeController` | `PUT` | `/api/products/{productId}/attributes` | 상품 속성 수정 |
| `CategoryController` | `POST` / `PUT` / `DELETE` | `/api/categories*` | 카테고리 생성·수정·삭제 |
| `SellerController` | `GET` / `POST` / `PUT` | `/api/sellers*` | 판매자 목록·상세·등록·수정·상태전이·서류등록 |
| `SubmissionController` | `GET` / `POST` | `/api/submissions*` | 검수 목록·상세·제출·승인(`approve`)·수정요청(`request-fix`)·재제출(`resubmit`) |
| `AdminReviewController` | `GET` / `PATCH` | `/api/admin/reviews`, `/api/admin/reviews/{reviewId}/visibility` | 리뷰 관리 목록 및 노출/숨김 모더레이션 |

---

## 5. 클러스터 내부 API (`/internal/**`)

| 컨트롤러 | 메서드 | 경로 | 설명 |
|---|---|---|---|
| `InventoryController` | `POST` | `/internal/inventory/deduct` | 주문 결제 시 재고 멱등 차감 |
| `InventoryController` | `POST` | `/internal/inventory/deduct-claim` | 교환 클레임 출고분 재고 차감 |
| `InventoryController` | `POST` | `/internal/inventory/restore-partial` | 취소/반품 클레임 부분 재고 복원 |
| `InventoryController` | `POST` | `/internal/inventory/restore` | 주문 전체 재고 복원(보상 포함) |
| `InternalVariantController` | `GET` | `/internal/variants/resolve` | `order.api` 주문 시점 가격·상품명 확정 |
| `InternalOfferController` | `GET` / `POST` | `/internal/offers/resolve`, `/shipping-quote` | 오퍼 확정 및 배송비 견적 산출 |
| `InternalProductEmbeddingController` | `POST` | `/internal/embeddings/reindex` | 상품 임베딩 재색인 |
