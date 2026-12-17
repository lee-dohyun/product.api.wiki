# 로컬 개발 · 트러블슈팅

## 1. 빌드 및 테스트

- **스택**: Java 21, Spring Boot `4.0.8`, Gradle Wrapper (`./gradlew`)
- **서브에이전트 가드**: 엔티티/마이그레이션 변경 시 `flyway-migration-guard`, 캐시/상품/재고 쓰기 변경 시 `cache-invalidation-guard` 를 사전 점검합니다.

```bash
# Testcontainers(PostgreSQL/Redis) 포함 전체 테스트 실행
DOCKER_HOST="unix:///run/user/1000/podman/podman.sock" TESTCONTAINERS_RYUK_DISABLED=true ./gradlew test

# 단일 테스트 클래스
./gradlew test --tests com.dh.product.config.MainCacheSerializationTest
```

푸시 전 `scripts/verify.sh` 가 테스트를 자동 검증합니다.

---

## 2. 환경변수 (`application.yml`)

| 환경변수 | 기본값 | 용도 |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | `catalog-postgres.customer...:5432/catalogdb` | PostgreSQL 연결 |
| `REDIS_HOST`, `REDIS_PORT` | `redis-service.customer...:6379` | Redis 캐시·장바구니 |
| `STAFF_REALM_URL` | `http://keycloak-service.keycloak.svc.cluster.local/realms/staff` | 관리자(`staff` realm) JWT 검증 |
| `ORDER_API_BASE_URL` | `http://order-api.customer.svc.cluster.local:8080` | 리뷰 작성 자격 조회 등 |
| `OPENAI_API_KEY` | (빈 값) | RAG Q&A 임베딩/채팅 키 |
| `OPENAI_EMBEDDING_MODEL`, `OPENAI_CHAT_MODEL` | `text-embedding-3-small`, `gpt-4o-mini` | RAG 사용 모델 |

---

## 3. 주요 함정과 운영 메모

1. **`OPENAI_API_KEY` 미설정 시 동작**: 키가 비어 있어도 서비스 부팅은 정상적으로 성공하지만, `/api/products/qa` 호출 시 `RagUnavailableException` 으로 `503` 을 반환합니다.
2. **캐시 무효화 누락 방지**: 상품/옵션/재고를 변경하는 쓰기 경로는 `CacheNames` 상수로 `@CacheEvict` 또는 `CacheManager` 무효화를 반드시 동반해야 합니다.
3. **Hibernate N+1 방지**: `spring.jpa.properties.hibernate.default_batch_fetch_size: 100` 으로 이미지/옵션 지연 로딩을 `IN` 배치로 묶습니다.
4. **Boot 4 Jackson 2/3 공존**: 웹 계층은 Jackson 3(`tools.jackson`), Redis 캐시/장바구니/검수는 Jackson 2(`com.fasterxml`)를 의도적으로 병행합니다(`build.gradle` 주석 참고).
5. **로컬 Testcontainers 소켓**: Podman 환경에서 `DOCKER_HOST` 및 `TESTCONTAINERS_RYUK_DISABLED=true` 없이 실행하면 통합 테스트가 실패합니다.
