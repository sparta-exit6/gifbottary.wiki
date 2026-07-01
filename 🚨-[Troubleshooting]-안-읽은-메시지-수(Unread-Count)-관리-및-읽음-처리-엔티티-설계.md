# 🚨 [Troubleshooting] 안 읽은 메시지 수(Unread Count) 관리 및 읽음 처리 엔티티 설계

채팅 서비스를 개발하면서 유저별 '안 읽은 메시지 개수'와 '읽음 처리'를 구현하기 위해 엔티티 모델링을 진행하는 과정에서 겪은 문제점과, 이를 극복하고 최종 아키텍처를 도출한 트러블슈팅 과정을 정리합니다.

---

## 1. 배경 및 초기 설계 시도

채팅방 목록을 조회할 때 각 방별로 "안 읽은 메시지가 몇 개 있는지(Unread Count)" 뱃지로 띄워주고, 방에 입장하면 "읽음 처리"를 진행해야 했습니다. 이를 해결하기 위해 직관적으로 메시지 엔티티(`ChatMessage`)나 채팅방 엔티티(`ChatRoom`)에 상태 필드를 두는 방식을 시도했습니다.

---

## 2. ❌ 첫 번째 시도: `ChatMessage` 엔티티에 `MessageStatus` 컬럼 추가

### 💡 아이디어
메시지 테이블(`chat_message`)에 `MessageStatus status (UNREAD / READ)` (또는 `boolean isRead`) 컬럼을 두고, 상대방이 채팅방에 들어오면 해당 방의 안 읽은 메시지들을 모두 `READ`로 변경하자!

```mermaid
erDiagram
    CHAT_MESSAGE {
        Long id PK
        String content
        ENUM status "UNREAD -> READ (문제 발생!)"
    }
```

### 💥 발생한 문제점 (Why it failed)
1. **2인을 초과하는 다자간(N인) 채팅 확장 불가능**:
   - 1:1 채팅방에서는 발신자와 수신자가 단 1명씩이므로 단일 상태 컬럼(`UNREAD -> READ`)으로 표현이 가능합니다.
   - 하지만 단체방(예: 5명 참여)이 되거나 향후 다자간 채팅으로 확장될 경우, **"5명 중 3명은 읽고 2명은 아직 안 읽었다"**는 개별 사용자의 읽음 여부를 단 하나의 `status` 컬럼으로는 절대 표현할 수 없습니다.
2. **치명적인 DB UPDATE 부하 및 락 경합**:
   - 안 읽은 메시지가 500개 쌓인 방에 유저가 입장할 경우, 500건의 `ChatMessage` 행에 대해 일괄 `UPDATE chat_message SET status = 'READ' ...` 쿼리가 발생합니다. 이는 DB에 극심한 I/O 부하와 행 잠금(Row Lock) 경합을 유발합니다.

---

## 3. ❌ 두 번째 시도: `ChatRoom` 엔티티에 `unreadCount` 컬럼 추가

### 💡 아이디어
그렇다면 방 목록에서 보여줄 카운트 숫자이니, 채팅방 테이블(`chat_room`)에 `int unreadCount` 컬럼을 두고 새 메시지가 올 때마다 +1, 누군가 입장하면 0으로 리셋하자!

```mermaid
erDiagram
    CHAT_ROOM {
        Long id PK
        String room_name
        int unreadCount "누구 기준의 숫자이지? (치명적 오류!)"
    }
```

### 💥 발생한 문제점 (Why it failed)
1. **사용자 기준 식별 불가 (도메인 논리 오류)**:
   - `ChatRoom`은 방 자체를 나타내는 단일 엔티티입니다. 방에 참여한 **'유저 A'는 방금 메시지를 다 읽어서 안 읽은 개수가 `0`**이어야 하고, 접속하지 않고 있던 **'유저 B'는 안 읽은 개수가 `5`**여야 합니다.
   - 단일 `ChatRoom` 엔티티에 `unreadCount` 필드를 하나만 두면 **"어떤 사용자 기준의 안 읽은 메시지 수인지"** 전혀 구별할 수 없어, 모든 사람에게 똑같은 카운트가 표시되거나 한 명이 읽으면 다른 사람의 안 읽은 숫자까지 0으로 사라지는 치명적인 버그가 발생합니다.

---

## 4. 🎯 최종 해결책: `ChatMember` 엔티티에서 `lastReadMessageId` 관리

### 💡 도출된 도메인 인사이트
"안 읽은 메시지 수"와 "읽음 여부"는 메시지 단독의 속성도 아니고, 채팅방 단독의 속성도 아닙니다.  
**[특정 채팅방(`ChatRoom`)]과 [특정 참여자(`User`)] 사이의 다대다 연결 매핑 정보를 담는 `ChatMember` 엔티티에 속하는 데이터**라는 핵심을 파악했습니다.

```mermaid
erDiagram
    CHAT_ROOM ||--|{ CHAT_MEMBER : "1:N"
    USER ||--|{ CHAT_MEMBER : "1:N"
    
    CHAT_MEMBER {
        Long id PK
        Long chat_room_id FK
        Long user_id FK
        Long lastReadMessageId "사용자별 마지막으로 읽은 메시지 ID (핵심!)"
    }
```

### 🛠️ 구현 메커니즘
1. **엔티티 필드 설계**:
   - `ChatMember` 엔티티에 유저가 해당 채팅방에서 마지막으로 읽은 메시지의 고유 번호인 **`Long lastReadMessageId`**를 정의합니다.
2. **읽음 처리 동작**:
   - 유저가 방에 입장하거나 실시간 소켓으로 메시지를 읽으면, 메시지 1,000건을 UPDATE하는 것이 아니라 **오직 본인의 `ChatMember` 단 1행만 UPDATE**하여 `lastReadMessageId`를 가장 최신 메시지 ID로 갱신합니다.
3. **안 읽은 개수 산출 쿼리**:
   ```sql
   SELECT COUNT(*) FROM chat_message 
   WHERE chat_room_id = :roomId AND id > :lastReadMessageId;
   ```

### 🏆 최종 성과 및 이점
- **N인 다자간 채팅 완벽 대응**: 참여자가 10명이든 100명이든 각자의 `ChatMember.lastReadMessageId`만 독립적으로 비교하므로 완벽하게 개별 유저별 읽음 상태 추적이 가능해졌습니다.
- **DB 쓰기 부하 99% 절감**: 수백 개의 메시지 레코드를 변경하지 않고, 사용자당 단 1번의 커서 갱신(`UPDATE chat_member`)만 수행하여 대규모 트래픽에서도 극도의 DB 성능 안정성을 확보했습니다.
