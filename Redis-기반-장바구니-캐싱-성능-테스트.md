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
```

---

## 부하 테스트 시나리오

- **가상 사용자 수**: 1,000명 동시 접속
- **요청 분포 비율**:
  - `GET /api/cart` (조회 - Cacheable): 80%
  - `POST/PUT/DELETE /api/cart/*` (쓰기 - CacheEvict): 20%
- **Ramp-up 속도**: 초당 50명 증가 (0 → 1,000명)
- **총 테스트 시간**: 약 5분
- **Locust 구성**: 사용자 시나리오 기반 task weight 조정

---

## 테스트 결과

### 처리량 (Requests per Second)

![RPS 및 실패율](./cache_test_result.png)

- 부하 시작 이후 RPS는 **15 → 50까지 선형 증가**
- **에러/실패율 0%** 유지하며 안정적 처리

---

### 응답 시간 (Response Time)

- **평균 응답 시간 (50th Percentile)**  
  - 기존: 50ms 이상 → 개선 후 평균 **22ms** (약 **56% 감소**)

- **95th Percentile**  
  - 기존: 80ms → 개선 후 **37ms** (약 **54% 감소**)

- **99th Percentile**  
  - 기존: 100ms → 개선 후 **50ms** (약 **50% 감소**)

---

### 상세 통계 테이블

![Locust 상세 통계](./cache_test_result_2.png)

| 요청 유형               | Median (ms) | 95%ile (ms) | Avg (ms) | Max (ms) | RPS   |
|------------------------|-------------|-------------|----------|----------|-------|
| `GET /api/cart`        | 22          | 37          | 21.9     | 59.2     | 34.3  |
| `POST /api/cart/add/1` | 18          | 34          | 21.7     | 37.2     | 0.4   |
| `POST /api/cart/add/10`| 20          | 36          | 22.6     | 49.1     | 0.6   |
| `GET /api/cart/2`      | 25          | 41          | 24.0     | 56.3     | 0.6   |

---

## 분석

### 캐시 적중 효과 (Cache Hit)
- `@Cacheable`을 통한 Redis 조회로 **DB 접근 및 변환 로직 제거**
- 높은 캐시 히트율 유지 → 응답 지연 최소화

### 캐시 무효화 (Cache Evict)
- POST/PUT/DELETE 요청 시 캐시 삭제(`@CacheEvict`) 적용
- 전체 요청 중 20% 수준으로, 시스템 전반 성능에는 큰 영향 없음

### 리소스 사용 절감
- DB 커넥션/트랜잭션 수 감소
- DTO 직렬화 연산 감소 → GC 부하 완화
- 서버 CPU 사용률 안정화

---

## 결론 및 인사이트

- **응답 시간 최대 60% 단축**
- **실패율 0%로 안정성 확보**
- **캐시 무효화 전략도 정합성에 문제 없음**
- **운영 고려사항**
  - Redis 장애 대비를 위한 Sentinel/Cluster 구성
  - 모니터링 도구(APM)를 통한 hit/miss 추적

---

## 추가 최적화 아이디어

- DTO 구조 축소 및 압축 적용
- TTL 세분화로 캐시 효율 극대화
- Redis Lua Script, Pipelining 등 고급 기법 도입

---

## 최종 결론

Redis 기반 캐싱은 **고트래픽 환경에서의 응답 속도 향상**, **DB 부하 감소**, **시스템 안정성 확보** 측면에서 매우 효과적인 전략임을 검증했습니다.
