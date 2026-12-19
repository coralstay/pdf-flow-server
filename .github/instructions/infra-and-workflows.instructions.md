---
applyTo: "deploy/**,.github/workflows/**"
---

# pdf-flow-server 인프라 · 지속적 통합 워크플로 리뷰 기준

- 모든 외부 GitHub Actions 참조가 40자리 불변 커밋 해시(`SHA`)로 고정되고 최상위 `permissions`가 `contents: read`인지 확인합니다.
- `deploy/gcp/` `Terraform` 변경이 월간 비용 상한(`$10 USD`) 및 `Cloud Run` 인스턴스 제한과 비루트 컨테이너 보안 설정을 깨뜨리지 않는지 점검합니다.
- 비밀 키 노출 및 셸 인젝션 가능성을 `High` 이상으로 지적합니다.
