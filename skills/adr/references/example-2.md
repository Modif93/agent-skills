# ADR 002: OAuth 2.1 기반 인증 도입

- Status: Accepted
- Date: 2025-06-29

## Context
서비스는 외부 사용자와 내부 운영자를 대상으로 하는 다양한 API를 제공함.
보안성, 확장성, ID 연동 유연성이 요구됨.

## Decision
OAuth 2.1을 기반으로 한 인증 및 인가 방식을 표준으로 도입함.
내부 서비스 간 통신은 JWT 기반 토큰 인증 구조 사용.

## Reason
– 표준화된 인증 방식으로 보안 이슈 대응 용이
– 인증 서버 분리 가능 → SSO 및 외부 ID 연동에 유리
– JWT 토큰을 활용한 마이크로서비스 간 인증 구조 설계 가능

## Consequences
인증 서버는 Keycloak을 기반으로 구축하며, 내부 API Gateway는 JWT 유효성 검증 기능 포함

## Alternatives Considered
– Basic Auth: 확장성과 보안 측면에서 부적합
– Custom Token 기반 인증: 유지보수 부담과 타 시스템 연동 어려움