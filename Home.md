# 🎁 기프보따리 (Gifbottary) - C2B2C 기프티콘 종합 거래 플랫폼

> **팀명**: 6번출구  
> **프로젝트 소개**: 안 쓰는 모바일 기프티콘을 안전하게 개인 간 거래(C2C)하고, 검증된 플랫폼 공식 기프티콘(B2C)까지 할인된 가격에 쇼핑할 수 있는 **차세대 C2B2C 하이브리드 기프티콘 거래 플랫폼**입니다.  
> 핀 번호 자동 검수(미구현), 실시간 1:1 채팅 흥정, 포트원(PortOne) 결제 연동, 대규모 선착순 쿠폰 발급 동시성 제어 등 고가용성·실시간 서비스를 지향합니다.

---

## 🏛️ 서비스 핵심 아키텍처 및 도메인 구조

```mermaid
graph TB
    subgraph "Client Layer"
        Browser["Web Browser (Vanilla JS / HTML / CSS)"]
    end

    subgraph "Application Layer (Spring Boot 3)"
        Auth["회원/인증 (JWT + Spring Security)"]
        Chat["실시간 채팅 (WebSocket + STOMP)"]
        Product["기프티콘 판매/자동검수/구매 (비관적 락)"]
        Coupon["선착순 이벤트/쿠폰 (동시성 제어)"]
        Search["키워드 검색 / 인기 검색어 (QueryDSL)"]
        Payment["결제/포인트 (PortOne API 연동)"]
    end

    subgraph "Data & Infra Layer"
        MySQL[("MySQL DB<br>(영속성 데이터 / 비관적 락)")]
        Redis[("Redis Server<br>(Pub/Sub 브로드캐스팅 / 검색·인기어 캐싱)")]
    end

    Browser <==>|HTTP / REST API| Auth & Product & Coupon & Search & Payment
    Browser <==>|WebSocket / STOMP| Chat
    Chat <-->|Redis Pub/Sub| Redis
    Search <-->|Remote Cache / ZSet| Redis
    Product & Coupon & Auth & Payment <--> MySQL
```

---

## ✨ 핵심 기능 및 비즈니스 규칙

### 1. 회원 및 인증 (Authentication & Security)
- **Stateless JWT 기반 인증**: Access Token / Refresh Token 구조 및 Spring Security 필터 체인을 통한 안전한 세션 관리.
- **권한 분리 (RBAC)**: 일반 사용자(`USER`)와 플랫폼 관리자(`ADMIN`) 권한을 분리하여 관리자 전용 관리 API 접근 제어.

### 2. 기프티콘 판매 등록 & 자동 검수 (Seller Domain)
- **(미구현) 핀 번호 자동 검수 모의(Mock) 시스템**: 판매자가 등록한 기프티콘 핀 번호의 유효성을 자동 검증하여 유효/무효 상태를 즉시 분리.
- **핀 번호 암호화 영속화**: 유출 방지를 위해 DB 저장 시 양방향 암호화를 적용하여 안전하게 보관.
- **상태 전이 라이프사이클**: `[판매 중]` 상태에서 즉시 구매 완료 시 `[판매 완료]`로 상태가 정확하게 전환됨.

### 3. 개인 간 중고 즉시 구매 & 핀 번호 인도 (Buyer Domain)
- **재고 차감 비관적 락(Pessimistic Lock)**: 동일한 단건 기프티콘에 다수의 구매자가 동시에 즉시 구매를 시도할 때 동시성 충돌을 완벽 방어.
- **비즈니스 환불 불가 규칙 (C2C)**: 중고 기프티콘 특성상 즉시 구매 완료 시 마스킹 없이 핀 번호가 실시간 노출되므로, **노출 이후 단순 변심으로 인한 환불 불가** 정책 적용.
- **에스크로 정산**: 결제 완료 시 PortOne API 검증 후 판매자 계정에 대금에 해당하는 포인트 자동 지급.

### 4. 플랫폼 공식 기프티콘 구매 & 포인트 적립 (B2C Domain)
- **안전 마스킹 및 구매 확정**: 구매 직후에는 핀 번호가 마스킹 처리되어 제공되며, 사용자가 마스킹 해제(`[확인 완료]`) 시 환불 불가 상태로 전환.
- **포인트 리워드**: 개인 간 중고 구매와 달리, 플랫폼 공식 상품 구매 후 `[확인 완료]` 전환 시 결제 금액에 따른 리워드 포인트 적립.

### 5. 복합 결제 시스템 (PortOne API & Point)
- **복합 결제 지원**: 보유한 리워드 포인트와 PG사 카드 결제(PortOne API)를 결합하여 결제 수행.

### 6. 실시간 1:1 흥정 채팅 (WebSocket + STOMP + Redis Pub/Sub)
- **구매자 ↔ 판매자 간 실시간 1:1 대화**: 웹소켓 양방향 통신 및 STOMP 프로토콜을 이용한 실시간 채팅.
- **다중 서버 브로드캐스팅**: 분산(Scale-out) 서버 환경에서도 메시지 유실이 없도록 **Redis Pub/Sub** 메시지 브로커 연동.
- **정교한 읽음 처리 (`lastReadMessageId`)**: `ChatMember` 엔티티 커서 기반으로 N인 채팅까지 확장 가능한 정확한 Unread Count 관리.

### 7. 초고속 기프티콘 검색 & 실시간 인기 검색어
- **QueryDSL 동적 검색**: 브랜드, 상품명 키워드 LIKE 검색 및 페이징.
- **Redis 원격 캐싱**: `@EnableCaching` 기반으로 검색 결과(`ProductSearchV2`) 및 인기 검색어(`PopularKeyword`)에 Redis CacheManager를 적용하여 DB I/O 부하 극소화 (TTL 및 직렬화 설정 최적화).

### 8. 대규모 선착순 프로모션 이벤트 (Concurrency Control)
- **선착순 쿠폰 발급 동시성 검증**: 한정 수량 특가, 타임세일 등 초당 100건 이상의 동시 요청이 몰리는 이벤트 시나리오에서 100% 정합성을 보장하는 쿠폰 발급 제어.

---

## 🛠️ 기술 스택 (Tech Stack)

| 구분 | 사용 기술 |
| :--- | :--- |
| **Backend Core** | Java 21, Spring Boot 4.1.0, Spring Data JPA, QueryDSL |
| **Security & Auth** | Spring Security, JWT (JSON Web Token) |
| **Realtime & Messaging**| WebSocket, STOMP, Redis Pub/Sub |
| **Database & Cache** | MySQL 8.0, Spring Data Redis, HikariCP |
| **External API** | PortOne (아임포트) 결제 API |
| **Frontend** | Vanilla JavaScript, HTML5, CSS3 |
| **Build & Test** | Gradle, JUnit 5, Mockito |

---

## 📚 깃허브 위키 목차 바로가기

저희 **6번출구** 팀이 개발하면서 깊이 있게 고민하고 최적화한 기술 아키텍처 및 트러블슈팅 문서를 아래 링크에서 확인하실 수 있습니다.

* [💡 WebSocket + STOMP 구현 시 고려한 점](https://github.com/sparta-exit6/gifbottary/wiki/WebSocket-and-STOMP)
* [💡 채팅 도메인 설계 시 고려한 점 (엔티티 매핑, 커서 페이징, Unread Count)](https://github.com/sparta-exit6/gifbottary/wiki/Chat-Domain-Design)
* [💡 채팅방 관리 시 고려한 점 (STOMP 인터셉터 인증, 라우팅, 단절 복구, 하트비트)](https://github.com/sparta-exit6/gifbottary/wiki/Chat-Room-Management)
* [💡 Redis Pub/Sub 적용 시 고려해볼 것 (캐시 비교, 다중 서버 중계, 유실 방어)](https://github.com/sparta-exit6/gifbottary/wiki/Redis-PubSub-Architecture)


