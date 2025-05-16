Spring Boot 애플리케이션에 Redis 캐싱을 적용한 뒤, Locust를 활용해 **대량 동시 요청 부하 테스트**를 진행한 결과를 정리했습니다.  

## 테스트 목적

- 장바구니 조회 요청(GET)을 Redis로 캐싱하여, 대규모 트래픽 상황에서 **DB 의존성 감소** 및 **응답 속도 향상**을 검증
- 쓰기 요청(POST/PUT/DELETE)에 대한 **캐시 무효화(Evict)** 적용 후에도 **정합성 유지 및 성능 안정성** 확인

---

## 테스트 환경

| 구성 요소         | 기술 스택                          |
|------------------|------------------------------------|
| Application      | Spring Boot 3.2                    |
| DB               | MariaDB                            |
| Cache            | Redis (Lettuce 클라이언트)         |
| 부하 테스트 도구 | Locust 2.37.1                      |

---

## 캐싱 설정

```java
@Cacheable(key = "#user.userIdx")
public CartResponseDto getCart(User user) { ... }

@CacheEvict(key = "#user.userIdx", allEntries = true)
public void addToCart(...) { ... } // update, delete, clear에 동일 적용
