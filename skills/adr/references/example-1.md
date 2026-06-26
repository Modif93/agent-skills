# ADR 001: PostgreSQL을 주요 관계형 데이터베이스로 채택

- Status: Accepted
- Date: 2025-06-29

## Context
시스템은 다수의 마이크로서비스가 데이터를 공유하며, 트랜잭션 정합성, JSON 지원, 성능 최적화가 요구됨.
비용 및 클라우드 네이티브 환경과의 호환성도 중요한 고려 요소.

## Decision
PostgreSQL을 기본 RDBMS로 채택한다.

## Reason
– ACID 보장과 트랜잭션 신뢰성 우수
– JSON, GIN 인덱스, 확장성 기능 풍부
– 오픈소스이면서 클라우드 호환성 높음 (AWS RDS, GCP Cloud SQL 등)

## Consequences
모든 신규 마이크로서비스는 PostgreSQL을 표준 RDB로 사용하며, 마이그레이션 정책은 별도 문서로 관리.

## Alternatives Considered
– MySQL: JSON 처리 기능이 부족하고, 레플리케이션 안정성에서 제한이 있음
– CockroachDB: 분산 기능은 강력하지만 운영 복잡도와 비용 증가 요인
