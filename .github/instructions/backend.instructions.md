---
applyTo: "document-core/**,contracts/**,platform/**,gateway-fastapi/**,worker-document/**,frontend/**,scripts/**"
---

# pdf-flow-server 애플리케이션 · 계약 · 스크립트 코드 리뷰 기준

- `document-core`가 `FastAPI`·`Celery`·`RabbitMQ`·`SQLAlchemy`·`PostgreSQL`에 의존하지 않는 순수 계층 경계를 지키는지 확인합니다.
- `contracts`의 `Pydantic v2`, `Protocol Buffers`, `OpenAPI` 간 하위 호환성 파괴 여부, `gateway-fastapi`의 용량 상한(`413`)·`Idempotency-Key`·보안 헤더, `worker-document`의 `acks_late`·`prefetch=1`·`Dead Letter Queue`·하위 프로세스 격리 회귀를 우선 지적합니다.
- 비밀 노출, `subprocess` 셸 주입, `TarSlip` 포함 경로 순회, 백엔드 `enforce_feature()` 우회를 `High` 이상으로 지적합니다.
- 포맷·취향 제안은 린터에 위임하고 실제 결함만 파일 경로·줄 번호·검증 근거와 함께 한국어 풀 네임으로 제시합니다.
