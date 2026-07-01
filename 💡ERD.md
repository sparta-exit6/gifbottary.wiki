# 🎁 기프보따리 (Gifbottary) 데이터베이스 ERD 설계 문서

> **C2B2C 기프티콘 안전 거래 & 이커머스 통합 플랫폼**을 위한 데이터베이스 개체-관계 도식화(ERD) 및 아키텍처 명세서입니다.

---

## Mermaid 개체-관계 도식 (ER Diagram - 12 Tables)

```mermaid
erDiagram
    users ||--o{ gifticon_sale : "판매 등록 (seller_id)"
    gifticon_product ||--o{ gifticon_sale : "상품 마스터 참조 (product_id)"
    gifticon_sale ||--o{ gifticon_pin : "PIN 자산 소속 (sale_id)"
    users ||--o{ purchase : "상품 구매 (buyer_id)"
    gifticon_sale ||--o{ purchase : "구매 대상 판매글 (sale_id)"
    purchase ||--o{ payments : "PG 결제 연동 (purchase_id)"
    users ||--o{ chat_room : "채팅 개설 구매자 (buyer_id)"
    gifticon_sale ||--o{ chat_room : "거래 대상 판매글 (sale_id)"
    chat_room ||--o{ chat_member : "채팅방 참여 (chat_room_id)"
    users ||--o{ chat_member : "참여자 계정 (user_id)"
    chat_room ||--o{ chat_message : "메시지 소속 (chat_room_id)"
    users ||--o{ chat_message : "메시지 발송자 (sender_id)"
    coupon ||--o{ user_coupon : "선착순 발급 참조 (coupon_id)"
    users ||--o{ user_coupon : "쿠폰 소유자 (user_id)"
    users ||--o{ search_keyword : "검색 기록 저장 (user_id)"

    users {
        bigint id PK "회원 고유 ID"
        varchar email "이메일 계정"
        varchar password "비밀번호"
        varchar name "이름/닉네임"
        int point_balance "잔여 예치금 포인트"
        enum role "권한 (user/admin)"
    }

    gifticon_product {
        bigint id PK "원본 상품 마스터 ID"
        varchar product_name "표준 상품명"
        varchar brand "브랜드명"
        int face_value "정가 (권면가액)"
        varchar image_url "대표 이미지 URL"
    }

    gifticon_sale {
        bigint id PK "판매글 고유 식별자"
        bigint seller_id FK "판매 등록 회원 ID"
        bigint product_id FK "원본 상품 마스터 ID"
        int sale_price "실제 판매 희망가"
        date expire_at "기프티콘 유효기간"
        int stock "재고 수량"
        enum sale_status "판매 상태"
        enum sale_type "개인/플랫폼"
    }

    gifticon_pin {
        bigint id PK "PIN 관리 식별자"
        bigint sale_id FK "소속 판매글 ID"
        varchar encrypted_pin "암호화 바코드"
        varchar pin_hash "단방향 중복 검증"
        enum pin_validation_status "검증 상태"
        enum pin_sale_status "판매 상태"
    }

    purchase {
        bigint id PK "구매 내역 식별자"
        bigint buyer_id FK "결제 구매자 ID"
        bigint sale_id FK "거래된 판매글 ID"
        int unit_price "개별 상품 단가"
        int quantity "주문 수량"
        int total_price "총 주문 결제 금액"
        enum purchase_status "주문/확정 상태"
        enum pin_status "마스킹 열람 여부"
        bit refund_locked "환불 잠금 플래그"
    }

    payments {
        bigint id PK "결제 트랜잭션 ID"
        bigint purchase_id FK "연동 구매 내역 ID"
        varchar portone_payment_id "포트원 결제 고유키"
        int amount "PG 승인 결제 금액"
        enum status "PG 결제 상태"
        datetime paid_at "PG 승인 완료 일시"
    }

    coupon {
        bigint id PK "쿠폰 마스터 식별자"
        varchar name "프로모션 명칭"
        int discount_price "할인 금액"
        int total_quantity "총 선착순 정원 수량"
        int issued_quantity "현재 발급 완료 수량"
    }

    user_coupon {
        bigint id PK "발급 내역 식별자"
        bigint user_id FK "발급받은 회원 ID"
        bigint coupon_id FK "참조 쿠폰 마스터 ID"
        bit is_used "쿠폰 사용 여부 플래그"
    }

    chat_room {
        bigint id PK "채팅방 고유 ID"
        bigint sale_id FK "거래 대상 상품 ID"
        bigint buyer_id FK "문의 구매자 ID"
        enum chat_room_status "채팅방 상태"
        datetime last_message_at "최신 수발신 일시"
    }

    chat_member {
        bigint id PK "참여자 관리 식별자"
        bigint chat_room_id FK "소속 채팅방 ID"
        bigint user_id FK "참여 회원 ID"
        bigint last_read_message_id "마지막 읽은 메시지 ID"
    }

    chat_message {
        bigint id PK "메시지 고유 ID"
        bigint chat_room_id FK "소속 채팅방 ID"
        bigint sender_id FK "발송자 회원 ID"
        varchar content "대화 본문 텍스트"
        enum message_type "일반/시스템 메시지 구분"
    }

    search_keyword {
        bigint id PK "검색 통계 ID"
        bigint user_id FK "검색 수행 회원 ID"
        varchar keyword "검색어 문자열"
        int search_count "누적 검색 횟수"
    }
```
