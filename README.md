<div align="center">

# 파릇

*일반상품과 한정 수량 타임딜을 함께 운영하는 신선식품 마켓플레이스 백엔드*

[서비스 열기](https://parut.vercel.app/) &nbsp;|&nbsp; [시연 영상](docs/presentation/parut-demo.mp4) &nbsp;|&nbsp; [설계 문서](docs/DETAILS.md) &nbsp;|&nbsp; [화면 데모](https://github.com/ssongcookie/parut_frontend)

<sub><a href="#개요">개요</a> &nbsp;&nbsp; <a href="#핵심-판단">핵심 판단</a> &nbsp;&nbsp; <a href="#기술-선택">기술 선택</a> &nbsp;&nbsp; <a href="#결과">결과</a></sub>

<br>

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

<br>

<img src="docs/images/parut-banner.png" alt="파릇 — 산지의 신선함이, 당신의 식탁까지" width="720">

</div>

## 개요

- 기간: 2026.08 – 2026.10
- 인원과 역할: 6인 팀 (고도화 단계 4인), 백엔드, 환불과 정산 정책 설계
- 스택: Java, Spring Boot, Spring Data JPA, Spring Cloud Gateway, OpenFeign, WebClient, PostgreSQL, Redis, Kafka, Docker, Prometheus, Grafana, JUnit 5, Postman, JMeter

## 담당 범위

- 주문 이후 도메인(배송, 환불, 구매확정, 정산, 알림) 정책 설계와 구현, 정산 일괄 완료 배치 개선, Postman과 Newman 통합 테스트 자동화
- 회원, 인증, 게이트웨이, 상품과 타임딜 재고 선점(Redis Lua 포함)은 다른 팀원 담당

## 문제

- 농산물은 오래 보관할 수 없어서, 남은 재고나 모양이 못난 B급 상품은 팔 곳이 없으면 그대로 버려짐
- 초기에 환불, 정산 정책 기준이 불명확해 일정과 정합성 리스크 존재
- 정산 완료 API는 1만 건 기준 건별 UPDATE와 커밋 10,000회로 약 2초 소요(트랜잭션 구간 97%)

## 핵심 판단

- **신선식품 환불, 정산 정책 설계**: 정산 단위를 배송 그룹에서 주문상품 단위로 재정의. 배송 완료된 신선식품은 환불 시 재고 복구 대상에서 제외. 환불 재요청을 제한해 정산 계산 시점에 환불 상태가 바뀌지 않도록 고정. 배송완료 7일 후 자동 구매확정으로 정산 지연 방지
- **정산 대안 3개 비교 및 롤백 제어**: 부분 인덱스(효과 불규칙)와 비동기 병렬(락 경합) 기각 후 100건 청크 벌크 UPDATE 결정. 500건(180ms)이 95ms 빨랐으나 실패 시 롤백 범위가 5배라 100건 유지(250건 강제 오류 주입 실험으로 첫 100건 커밋 유지 검증)
- **동시성과 예외 분리**: 최대 50건을 한 트랜잭션으로 묶어 1건 실패에 전체가 되돌려지던 다건 정산을 항목별 독립 트랜잭션(REQUIRES_NEW)으로 분리해 부분 성공 보장, PG 취소와 환불 DB 트랜잭션 분리

## 기술 선택

- **Redis Lua Script**: 낙관적 락 일괄 적용(부하 테스트에서 선점 요청 65.4% 락 충돌 실패), 비관적 락, 원자적 UPDATE와 비교해 오픈 시각에 몰리는 타임딜 선점만 Lua로 원자 처리, 일반 상품은 DB 비관적 락. 재고 상태가 두 곳에 생겨 보상 처리와 동기화가 필요한 제약 감수 (팀 결정)
- **Kafka**: 주문, 배송, 환불, 정산 상태 변화를 이벤트로 남겨 여러 컨슈머가 독립 소비하고, 장애 후 오프셋으로 재처리하며, 컨슈머를 늘려도 발행 쪽을 바꾸지 않으려고 RabbitMQ 대신 선택. 단순 알림 전달만이면 RabbitMQ가 더 단순하다는 점은 인정 (팀 결정)
- **Postman과 Newman CLI**: 첫 통합 테스트에서 연동 오류가 연쇄 발생해 수동 검증에 몇 시간씩 걸려, 74요청 174단언을 Newman CLI로 일괄 실행하고 HTML 리포트로 공유

**그 밖의 스택**

- **Spring Data JPA**: 정산 엔티티는 @Version 낙관적 락으로 수동 요청 충돌을 막고 일괄 완료만 @Modifying 벌크 UPDATE로 처리. 벌크 쿼리는 감사 필드와 version 증가를 직접 적어야 하는 점 감수 (팀 결정)
- **Spring Cloud Gateway, WebClient**: 단일 진입점 JwtAuthFilter에서 JWT를 검증하고 user-service 내부 API로 사용자 상태를 조회. 게이트웨이만 리액티브라 논블로킹 방식으로 써야 하는 점 감수 (팀 결정)
- **OpenFeign**: order-service가 결제 단계의 상품, 타임딜 재고 확정을 ProductStockConfirmFeignClient 같은 선언형 클라이언트로 호출. 동기 호출이라 상품 서비스가 느리면 주문 응답도 늦어지는 점 감수 (팀 결정)
- **PostgreSQL**: 인스턴스 하나에 서비스별 독립 스키마(notification_schema 등)를 두고 Flyway로 관리하며 ddl-auto는 validate. DB를 물리적으로 나누지 않아 인스턴스 장애가 전 서비스에 번지는 점 감수 (팀 결정)
- **Docker Compose**: 인프라(Postgres, Redis, Kafka, 모니터링)와 서비스 5개를 compose 파일 3개로 나눠 띄우고 JMeter 측정도 이 환경에서 함. 로컬 단일 인스턴스 수치라 운영 성능으로 일반화할 수 없는 점 감수 (팀 결정)
- **Prometheus, Grafana**: 정산 완료, Kafka fan-out 등 대시보드를 infra/grafana JSON으로 공유. Loki, Tempo, Alloy까지 컨테이너가 늘어 로컬 자원 부담이 큰 점 감수 (팀 결정)

## 결과

- 직접 제안한 신선식품 도메인 기획이 팀 프로젝트 주제로 채택
- 1만 건 정산 실행 시간 1,953.9ms → 284.0ms (85.5% 단축, 5회 중앙값), 처리량 6.9배
- JMeter 동시 요청 71회와 성공 920건 대조에서 중복 성공 0건, 오류 0%, DB deadlocks 0건 검증

## 주요 기능

- 일반상품과 타임딜 상품 등록, 재고 선점과 구매 예약
- 장바구니, 주문 생성, 결제와 주문 취소, 배송 상태 관리와 자동 배송완료
- 환불 요청, 승인과 거절, 수동 및 자동 구매확정
- 정산 생성, 조회와 일괄 완료, 타임딜 오픈 임박 알림

## 더 보기

- [설계 문서 전체](docs/DETAILS.md)
- 6인 팀 프로젝트
