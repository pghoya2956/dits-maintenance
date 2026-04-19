# DITS Maintenance Page

`dive.heeho.net` 에 Route53 failover 가 secondary 로 향할 정적 점검 페이지.

## 동작

- 평소: `dive.heeho.net` → home cluster (Route53 primary record)
- 클러스터/ISP 다운: Route53 health check fail → DNS 가 secondary (이 페이지) 로 전환
- 사용자에게 timeout/502 대신 점검 안내 표시

## 호스팅

- **GitHub Pages**: 본 repo 의 `main` 브랜치 root.
- **Custom domain**: `dive.heeho.net` (CNAME 파일).
- **TLS**: GitHub auto-provisioned (Let's Encrypt).

## 변경

`index.html` 수정 → push → GH Pages 자동 재배포 (1~2분).

## Route53 설정

`tasks/20260418-homeserver-production-readiness/execution/phase2-execution-notes.md` 의 P2-02 섹션 참고.
