실시간 채팅 서비스를 구축하면서 단순 REST API(HTTP)나 순수 WebSocket이 아닌 **WebSocket + STOMP (Pub/Sub)** 구조를 선택하고 구현한 기술적 배경과 장점을 정리합니다.

---

## 1. WebSocket과 HTTP의 차이는 무엇이고, 왜 채팅에는 WebSocket을 사용할까?

### 🌐 HTTP vs WebSocket 비교표

| 비교 항목 | HTTP (REST API) | WebSocket |
| :--- | :--- | :--- |
| **연결 방식** | **비연결성 (Stateless)**<br>요청(Request) 시에만 연결되고 응답(Response) 후 끊어짐 | **지속 연결 (Stateful)**<br>최초 핸드셰이크 이후 연결이 계속 유지됨 |
| **통신 방향** | **단방향 통신**<br>클라이언트가 요청해야만 서버가 응답 가능 | **양방향 통신 (Full-Duplex)**<br>서버가 원할 때 언제든 클라이언트에게 푸시(Push) 가능 |
| **오버헤드** | 매 요청마다 무거운 HTTP 헤더(인증, 쿠키 등) 동반 | 최초 연결 후에는 아주 가벼운 프레임 헤더(단 몇 바이트)만 사용 |

### 💬 왜 채팅에는 WebSocket을 사용할까?
HTTP 기반으로 실시간 채팅을 구현하려면 클라이언트가 1초마다 계속 서버에 새 메시지가 있는지 묻는 **폴링(Polling)** 방식이나 **롱 폴링(Long Polling)**을 사용해야 합니다. 이는 초당 수천 번의 불필요한 HTTP 요청 헤더 트래픽을 발생시키고 데이터베이스 커넥션을 고갈시킵니다.

반면 **WebSocket**은 최초 1회 HTTP 핸드셰이크(`Upgrade: websocket`)를 통해 소켓 연결을 수립하면, 이후에는 전화선이 연결된 것처럼 **서버가 새 메시지를 받는 즉시 해당 채팅방 접속자들에게 실시간으로 가볍게 밀어내기(Push)**가 가능하여, 대규모 실시간 채팅에 가장 이상적인 프로토콜입니다.

---

## 2. 순수 WebSocket만으로 구현할 때 불편한 점은 무엇이고, STOMP를 적용하면 어떤 점이 개선되는가?

### ⚠️ 순수 WebSocket(`WebSocketHandler`) 구현 시의 한계점
순수 WebSocket은 단순히 **"바이트 스트림이나 텍스트 문자열을 파이프라인으로 실어 나르는 표준"**일 뿐, 메시지의 **규격(포맷)**이나 **라우팅 메커니즘**이 전혀 없습니다. 따라서 직접 구현할 경우 다음과 같은 고충이 발생합니다:

1. **메시지 식별 및 파싱 로직의 직접 구현**: 들어온 문자열이 '입장 알림'인지, '텍스트 대화'인지, '몇 번 방으로 가는 메시지'인지 식별하기 위해 매번 JSON을 파싱하고 `switch-case`로 분기 처리해야 합니다.
2. **채팅방 세션 목록 직접 관리**: `Map<Long, Set<WebSocketSession>>` 같은 자료구조를 만들어 몇 번 채팅방에 어떤 웹소켓 세션들이 접속해 있는지 직접 메모리로 관리해야 하며, 동시성 이슈를 직접 해결해야 합니다.

### 🚀 STOMP (Simple Text Oriented Messaging Protocol) 적용 시 개선점
STOMP는 WebSocket 위에서 동작하는 **메시징 규약(프로토콜)**으로, **발행/구독(Pub/Sub)** 아키텍처를 제공합니다.

```mermaid
graph LR
    ClientA[클라이언트 A] -- "SEND (/pub/chat/message)" --> Controller[Spring Controller]
    Controller -- "DB 저장 & 발행" --> Broker[STOMP Message Broker]
    Broker -- "SUBSCRIBE (/sub/chat/1)" --> ClientA
    Broker -- "SUBSCRIBE (/sub/chat/1)" --> ClientB[클라이언트 B]
```

1. **표준화된 Pub/Sub 라우팅 (`Destination`)**: 
   - 메시지를 전송하는 경로(Publisher: `/pub/...`)와 메시지를 수신하는 경로(Subscriber: `/sub/...`)가 명확히 분리됩니다.
2. **Spring MVC Controller와 완벽한 연동 (`@MessageMapping`)**:
   - 일반 REST 컨트롤러를 작성하듯 `@MessageMapping("/chat/message")` 메서드를 통해 DTO로 깔끔하게 매핑받고 비즈니스 로직에 집중할 수 있습니다.
3. **세션 및 구독자 관리 자동화**:
   - 내장 브로커(`SimpleBroker`)나 Redis Pub/Sub이 특정 채팅방(`Destination`)에 구독 중인 클라이언트 목록을 스스로 관리하고 알아서 브로드캐스팅해 줍니다.
4. **헤더(`Header`)를 통한 JWT 인증 연동**:
   - STOMP 프레임 헤더에 `Authorization` 토큰을 담을 수 있어, Spring Security 및 `ChannelInterceptor`를 활용한 웹소켓 핸드셰이크/구독 시점의 보안 인증 처리가 매우 간편해집니다.

---

## 3. STOMP의 `SUBSCRIBE`, `SEND` 명령은 각각 어떤 역할을 하는가?

STOMP 프레임은 크게 명령(Command), 헤더(Header), 본문(Body)으로 구성됩니다. 그중 핵심인 두 명령의 역할은 다음과 같습니다.

### 📡 `SUBSCRIBE` (구독 명령)
- **역할**: 클라이언트가 **특정 채팅방(토픽/목적지)의 실시간 메시지를 수신하겠다고 서버(브로커)에 등록**하는 행위입니다.
- **비유**: 신문이나 라디오 채널의 **정기 구독 신청**
- **동작 흐름**:
  ```stomp
  SUBSCRIBE
  id:sub-0
  destination:/sub/chat/100
  ```
  클라이언트가 `/sub/chat/100` 경로를 `SUBSCRIBE`하면, 이후 서버 브로커가 100번 채팅방으로 발생하는 모든 메시지를 이 클라이언트의 소켓으로 푸시해 줍니다.

### ✉️ `SEND` (발행/전송 명령)
- **역할**: 클라이언트가 **특정 목적지로 메시지 데이터를 전송(발행)**하는 행위입니다.
- **비유**: 방송국에 **사연(편지) 보내기**
- **동작 흐름**:
  ```stomp
  SEND
  destination:/pub/chat/message
  content-type:application/json

  {"roomId": 100, "content": "안녕하세요!"}
  ```
  클라이언트가 `/pub/chat/message`로 메시지를 `SEND`하면, 서버의 `ChatMessageController`가 이를 수신하여 DB에 영속화한 뒤, `/sub/chat/100` 구독자들에게 브로드캐스트합니다.
