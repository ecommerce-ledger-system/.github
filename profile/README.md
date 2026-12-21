# E-commerce Ledger System

중개형 이커머스의 **주문과 돈의 흐름을 복식부기 원장으로 기록하는** 시스템입니다.
회원이 예치금을 충전하고, 주문·결제·취소·구매확정이 일어날 때마다 원장에 분개가 남고, 월말에는 결산 정리 분개와 기간 마감까지 할 수 있습니다.

| 저장소 | 설명 | 기술 |
|---|---|---|
| [gateway](https://github.com/ecommerce-ledger-system/gateway) | 하나뿐인 입구(:8080). `/api/v1/ledger/**`는 ledger-api, 나머지 `/api/v1/**`는 backend 로 | Java 21, Spring Boot 4.2, Spring Cloud Gateway |
| [backend](https://github.com/ecommerce-ledger-system/backend) | 회원·주문 API (api.ledger.com, :8081). 원장은 ledger-api 를 동기 REST + 보상으로 부름 | Java 21, Spring Boot 3.5, JPA, H2, ArchUnit |
| [ledger-api](https://github.com/ecommerce-ledger-system/ledger-api) | 원장 API (:8082). 계정·분개 규칙·잔액·월 마감 | Java 21, Spring Boot 3.5, JPA, H2, ArchUnit |
| [infra](https://github.com/ecommerce-ledger-system/infra) | 여러 서비스에 걸친 설정. `make up` 한 번으로 세 서비스 실행, 계약 확인 스크립트 | Make, Bash |
| [board](https://github.com/ecommerce-ledger-system/board) | gateway 로 데이터를 칸반 보드처럼 보고 조작하는 로컬 개발용 대시보드 | Next.js 16, React 19, Tailwind CSS 4 |

## 무엇을 하나요

**주문** — 구매자가 판매자에게 주문하고, 상태 전이표에 따라 구매자·판매자가 각자 할 수 있는 전이만 허용합니다.

```
CREATED ─→ PAID ─→ PREPARING ─→ SHIPPING ─→ DELIVERED ─→ CONFIRMED
   │         │         │                        │
   └─────────┴─────────┴──→ CANCELLED           └─→ RETURN_REQUESTED ─→ RETURNED
```

**원장** — 주문 이벤트는 주문 트랜잭션이 커밋되기 전에 ledger-api 에 기록됩니다. 원장이 거절하면 주문도 롤백되고, 주문이 롤백되면 원장 기록은 보상 역분개로 되돌립니다. 주문은 바뀌었는데 원장에는 없는 상태가 남지 않습니다.

| 주문 이벤트 | 원장 분개 |
|---|---|
| 주문 생성 (예치금 사용) | 구매자 예치금 → 예치금 결제 예약금 |
| 결제완료 | 결제수단 미수금 → 주문결제보관금, 이어서 PG 정산 입금 (보통예금 + 지급수수료) |
| 결제 후 취소 | 결제 역분개와 PG 정산 회수, 또는 구매자 예치금으로 환불 |
| 구매확정 | 주문결제보관금 → 판매자 예치금 + 판매수수료 수익 |

**결산** — 한국 시간 기준 월 단위 회계 기간을 둡니다.

- 결산 정리 분개 5종(미수수익·미지급비용·선급비용·선수수익·대손충당금)과 다음 달 1일 자동 역분개
- 기간 시산표(기초, 기간 차변·대변, 수정 전·후, 마감 후 기말)와 손익계산서·재무상태표
- 기간 마감(수익·비용을 이익잉여금으로 넘기는 마감 분개)과 마감 취소. 마감된 달로는 기록할 수 없습니다

## 설계에서 신경 쓴 것

- **헥사고날 구조를 테스트로 강제** — 계층 의존 방향, 네이밍, 트랜잭션 경계 규칙을 ArchUnit으로 검사해 어기면 빌드가 실패합니다.
- **경계마다 전용 타입** — `WebRequest → AppRequest → 도메인 → AppResponse → WebResponse`. 도메인 모델은 순수 자바이고 JPA 엔티티와 분리돼 있습니다.
- **분개 규칙은 원장이 소유** — 이벤트 종류마다 차변·대변 계정이 정해져 있고, 부르는 쪽은 금액만 넘깁니다. 차변 합 = 대변 합을 매번 확인합니다.
- **멱등 기록** — 같은 (이벤트 종류, 이벤트 id)는 한 번만 기록됩니다. 서비스 사이 재시도·보상이 안전한 이유입니다.
- **동기 REST + 보상** — backend 는 원장 결과(예치금 부족, 마감된 기간)를 주문 응답으로 바로 돌려주고, 커밋하지 못하면 새로 기록된 원장 거래를 역분개합니다. 보상마저 실패하면 남겨 두고 다시 시도합니다.
- **동시성** — 주문은 낙관적 락, 잔액은 계정 id 순서로 쓰기 잠금해 교착 없이 줄을 세웁니다. 회원 예치금은 0원 아래로 내려가지 않습니다.
- **지우지 않는 원장** — 되돌릴 때는 역분개로 기록하므로 마감·취소 이력까지 원장에 남습니다.

## 실행해 보기

JDK 21과 Node.js가 필요합니다. 별도 데이터베이스는 필요 없습니다.

```bash
# ledger-api :8082, backend :8081, gateway :8080 (Swagger UI: http://localhost:8080/swagger-ui.html)
cd infra && make up        # 끄기: make down, 상태: make ps

# board — http://localhost:3000
cd board && npm install && npm run dev
```

보드 제목 옆 **데모 데이터** 버튼을 누르면 지난달 1일부터 지금까지의 회원·주문·원장 데이터가 만들어집니다.

> 학습·데모용 프로젝트입니다. 인증/인가가 없으므로 운영 환경에 그대로 쓰지 마세요.
