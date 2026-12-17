# product.api 위키

`product.api`는 PosSelect 쇼핑몰의 **카탈로그·재고·장바구니·판매자/검수·리뷰·RAG Q&A 도메인 서비스**입니다(Spring Boot `4.0.8` / Java 21 / PostgreSQL `catalogdb` + pgvector / Redis).

## 핵심 역할

- **카탈로그 & 재고**: 채널별 카테고리 계층, 상품·옵션·변형(Variant SKU), 2중 방어 기반 재고 차감/복구/부분복원/교환 차감
- **고객 기능**: 장바구니, 찜(Wishlist), 메인 큐레이션(베스트/신상/카테고리별/배너), 상품 리뷰 및 신고, pgvector 기반 RAG 상품 Q&A
- **판매자 & 검수**: 판매자(`sellers`) 온보딩·상태 전이·서류, 파트너 상품 등록/속성/판매 정책/검수(`product_submissions`), 오퍼(`offers`)
- **관리자 기능**: 상품·카테고리·판매자·검수 승인/수정요청·리뷰 노출 모더레이션(감사 로그 기록)

## 페이지

- [아키텍처 · 도메인 모델](Architecture-and-Domain) — 재고 차감 분리(`InventoryDeductor`), Redis 캐시 Spec/무효화, 판매자·검수·RAG·리뷰 구조
- [API 레퍼런스](API-Reference) — 17개 컨트롤러 기준 공개·회원·파트너·관리자·내부 API 전체 목록
- [DB 스키마 · Flyway 마이그레이션](Database-Schema-and-Migrations) — `catalogdb` Flyway `V1`~`V29` 스키마 및 pgvector·유니크 제약 요약
- [로컬 개발 · 트러블슈팅](Local-Development-and-Troubleshooting) — Testcontainers Podman 실행, Redis 캐시 직렬화 함정, `OPENAI_API_KEY` 미설정 동작

## 관련 링크

- 도메인 표준 용어(판매자·판매정책 등): [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
- 캐시 계층 결정: [ADR-0006: 캐시 계층과 캐시하면 안 되는 것](https://github.com/lee-dohyun/gateway/wiki/Architecture-Decision-Records)
