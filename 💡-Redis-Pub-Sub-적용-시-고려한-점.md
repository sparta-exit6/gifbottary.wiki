

단일 서버 환경에서 다중 서버(Scale-out) 환경으로 전환할 때 발생하는 실시간 채팅 메시지 누락 문제의 원인과, 이를 해결하기 위해 도입한 **Redis Pub/Sub**의 특성, 한계점, 그리고 우리 프로젝트의 보완 전략을 정리합니다.

---

## 1. 단일 서버에서는 잘 동작하던 채팅이 서버를 2대로 늘리면 왜 메시지가 누락될 수 있을까?

### 🚫 인메모리 브로커의 고립성 문제
WebSocket 및 STOMP 연결은 클라이언트 브라우저와 특정 서버 인스턴스의 JVM 메모리 상에 유지되는 **Stateful TCP 연결**입니다. 단일 서버 환경에서는 모든 접속 세션이 한 대의 서버 메모리에 존재하므로 문제없이 브로드캐스팅됩니다.

하지만 로드 밸런서 뒤에 서버가 A, B 2대로 늘어나면 다음과 같은 **메시지 고립 및 누락 현상**이 발생합니다.

```mermaid
graph LR
    UserA["유저 A"] -->|"1. 소켓 연결 (서버 A 접속)"| ServerA["Spring Server A (Port 8080)"]
    UserB["유저 B"] -->|"2. 소켓 연결 (서버 B 접속)"| ServerB["Spring Server B (Port 8081)"]
    
    UserA -->|"3. 메시지 전송"| ServerA
    ServerA -->|"4. 자신의 RAM에서만 구독자 탐색"| ServerA
    ServerA -.->|"전달 실패 (유실)"| UserB
```

1. **세션 분할 접속**: 유저 A는 서버 A(8080)에, 유저 B는 서버 B(8081)에 웹소켓 연결이 맺어집니다.
2. **타 서버 세션 인식 불가**: 유저 A가 채팅방 100번에 메시지를 보내면, 서버 A의 내장 브로커(`SimpleBroker`)는 **오직 자신의 JVM RAM 안에 있는 세션 명부**만 확인합니다.
3. **메시지 누락 발생**: 서버 A는 서버 B에 유저 B가 접속해 있다는 사실을 알 수 없으므로, 유저 B에게 메시지를 쏘지 못하고 누락되어 버립니다.

---

## 2. Redis Pub/Sub과 Redis Cache의 차이

우리 프로젝트는 기존 검색 및 랭킹 기능에서 **Redis Cache**를, 실시간 채팅 중계에서 **Redis Pub/Sub**을 사용하고 있습니다. 두 기능은 목적과 동작 원리가 완전히 다릅니다.

| 비교 항목 | Redis Cache (Key-Value Storage) | Redis Pub/Sub (Message Broadcasting) |
| :--- | :--- | :--- |
| **작동 원리** | 데이터를 메모리/디스크에 Key-Value로 저장하고 조회 | 데이터를 저장하지 않고 채널 구독자들에게 **즉시 전파(Fire-and-Forget)** 후 소멸 |
| **데이터 영속성** | **있음 (Persistent)**<br>TTL 설정 시간 동안 메모리에 유지됨 | **없음 (Zero Persistence)**<br>발행 시점에 듣는 사람이 없으면 허공에 소멸 |
| **소비자 특성** | 클라이언트가 필요할 때 Key로 Pull(능동 조회) | 채널을 구독(`Subscribe`)한 리스너들에게 Push(수동 수신) |
| **우리 프로젝트 적용** | 🔍 **상품 검색 결과 캐시 (`ProductSearchV2`)**<br>🔥 **인기 검색어 랭킹 조회 (`PopularKeyword`)** | 💬 **다중 서버 채팅 브로드캐스팅 (`chat-room:*`)**<br>🔔 **채팅방 입장/퇴장 시스템 알림 중계** |

```mermaid
sequenceDiagram
    participant Sender as 발행 서버 (Server A)
    participant Redis as Redis Pub/Sub 채널 (chat-room:100)
    participant SubA as 구독 서버 A (Server A)
    participant SubB as 구독 서버 B (Server B)

    Sender->>Redis: convertAndSend("chat-room:100", json)
    Note over Redis: 저장 없이 모든 구독 서버에 즉시 복제 송출
    Redis-->>SubA: onMessage 수신 -> 소켓 전송
    Redis-->>SubB: onMessage 수신 -> 소켓 전송 (유저 B 수신 완료!)
```

---

## 3. Redis Pub/Sub의 한계

### ⚠️ Redis Pub/Sub의 한계점 (`Fire-and-Forget` 특성)
Redis Pub/Sub은 가볍고 빠르지만, 메시징 큐가 아니기 때문에 다음과 같은 구조적 한계가 있습니다.

1. **네트워크 장애 시 메시지 증발**: 메시지를 발행하는 순간 특정 구독 서버가 재시작 중이거나 일시적 네트워크 단절 상태라면, 해당 서버는 그 메시지를 받지 못하며 Redis는 이를 다시 보내주지 않습니다.
2. **수신 확인 보장 없음**: 메시지가 클라이언트까지 실제로 도착했는지 확인하는 메커니즘이 없습니다. (At-most-once, 최대 1회 전송).

### 🛡️ 우리 프로젝트의 보완 전략 및 고도화 방향

#### 1. [우리 프로젝트 적용] DB 우선 영속화 + 커서 페이징 폴백
우리는 실시간 브로드캐스트 유실 가능성에 대비해 **데이터 정합성 보장 아키텍처**를 구축했습니다.

- **선 DB 저장, 후 Redis 발행**: 메시지 발생 시 무조건 MySQL DB에 먼저 영속화한 후 Redis 채널로 발행합니다.
- **재조회 동기화 보완**: 일시적 브로드캐스트 누락이 발생하더라도, 사용자가 채팅방 목록을 새로고침하거나 네트워크 단절 후 재연결될 때 **`lastReadMessageId` 기반 커서 페이징 조회 API**를 통해 DB에서 원본 데이터를 100% 동기화하여 완벽한 복구를 이뤄냅니다.

#### 2. [추후 고도화 대안 A] Redis Streams 전환 (At-least-once 보장)
실시간 푸시 자체의 신뢰성을 더욱 극대화해야 할 경우, Redis 5.0부터 지원되는 **Redis Streams**로 업그레이드할 수 있습니다.
- 메시지를 채널에 흘려보내고 끝내는 것이 아니라, **스트림 로그에 누적 저장**합니다.
- 소비자 그룹과 **수신 확인** 메커니즘을 지원하여, 특정 서버가 다운되더라도 보류 중인 메시지를 재처리해 유실을 원천 봉쇄할 수 있습니다.

#### 3. [추후 고도화 대안 B] 트랜잭셔널 아웃박스 패턴 (Transactional Outbox Pattern)
DB 저장과 Redis 발행 사이의 원자성을 보장하기 위한 아키텍처입니다.
- DB에 메시지를 저장할 때 `is_published = false` 상태로 함께 저장합니다.
- 별도의 비동기 스케줄러가 발행 성공 시 `true`로 변경하고, 실패 내역만 모아 자동 재발행하여 완벽한 보상 트랜잭션을 수행합니다.
