# 팀 프로젝트 기여도 Attestation 포트폴리오

## 문제

팀 프로젝트에서 개인 기여를 포트폴리오로 보여주려면 단순 자기소개식 기록보다 검증 가능한 흐름이 필요했습니다. 다만 모든 업무 데이터를 온체인에 올리면 비용, 개인정보, 수정 가능성 문제가 커지므로, 오프체인에서 협업 데이터를 관리하고 팀원 승인으로 검증된 핵심 기록만 Sepolia 테스트넷에 남기는 MVP로 범위를 잡았습니다.

## 내가 한 일

- MetaMask 지갑 로그인과 서명 기반 세션 인증을 구현했습니다.
- 프로젝트 생성, 팀장 권한 검증, 팀원 등록/수정/비활성화 흐름을 만들었습니다.
- 기여 임시저장/제출, GitHub PR URL 정규화, artifact hash 정규화, 중복 제출 방지를 구현했습니다.
- 팀원 승인/반려, 본인 승인 차단, 최소 1명/과반수 승인 정책을 반영했습니다.
- 팀장이 MetaMask로 직접 Sepolia `finalizeAttestation` 트랜잭션을 서명하는 흐름을 구성했습니다.
- 공개 포트폴리오 URL, 프로젝트별 기여 목록, 역할별 통계, 관리자 전체 조회, AuditLog 조회, 온체인 실패 목록과 상태 새로고침을 정리했습니다.

## 기술 선택

- Next.js + TypeScript: 인증, 프로젝트, 승인, 공개 포트폴리오 UI와 API를 한 코드베이스에서 관리했습니다.
- PostgreSQL: 프로젝트/팀원/기여/승인/AuditLog 같은 업무 상태는 수정과 조회가 필요하므로 DB에 보관했습니다.
- Hardhat + viem + Sepolia: 승인된 기여의 핵심 hash와 상태만 온체인에 기록했습니다.
- Cloudflare Workers: 배포 대상 런타임으로 잡고 `@opennextjs/cloudflare` 기반 배포 절차를 문서화했습니다.
- 리스크 레지스트리: 신규 기능 확장보다 핵심 리스크가 다시 깨지지 않는지 자동 점검하는 방향을 선택했습니다.

## 검증/테스트

배포 전 검증 흐름은 `typecheck`, `lint`, `test`, `test:coverage`, `build`, `hardhat:test`, `cloudflare:build`를 기준으로 정리했습니다. 운영 환경에서는 `deploy:check`와 `/api/health` smoke test로 PostgreSQL 연결, Sepolia chain ID, RPC 설정, attestation contract 설정 여부를 확인하도록 했습니다.

Phase 13에서는 5개 핵심 리스크를 통제 항목으로 고정했습니다.

| 리스크 | 통제 방향 |
|---|---|
| contributionHash 불일치 | hash preimage, ABI 인코딩, 버전을 단일 유틸과 테스트로 고정 |
| pending transaction 상태 불일치 | transactionHash 선저장과 receipt 조회 기반 상태 동기화 |
| AuditLog 누락 | 핵심 도메인 변경 이벤트 기록과 테스트 연결 |
| URL 정규화 실패 | GitHub PR URL과 artifact hash 정규화를 hash 생성 전에 수행 |
| 1인 개발 범위 과다 | 관리자와 통계 기능을 최소 조회/필터링 중심으로 제한 |

## 한계

- MVP는 Sepolia 테스트넷 전용입니다.
- 팀장이 MetaMask로 직접 서명하고 gas fee를 부담합니다.
- GitHub OAuth 검증, PR 작성자 자동 검증, IPFS/Storage 업로드는 포함하지 않았습니다.
- 관리자 지정/해제 UI는 제공하지 않고 환경 변수 기반으로 제어합니다.
- 이 허브에서는 원본 코드 저장소를 아직 공개 링크로 연결하지 않고, 로컬 개발/공개 예정 상태로 표기합니다.

## 다음 개선

- 공개 가능한 형태로 원본 저장소를 정리하고, secret과 배포 산출물이 포함되지 않았는지 확인합니다.
- 실제 팀 프로젝트 예시 데이터를 익명화해 공개 포트폴리오 화면의 설득력을 높입니다.
- 운영 배포 smoke test 결과와 실패 대응 기록을 문서로 남깁니다.
- GitHub PR 작성자 검증과 외부 artifact 저장소 연동을 후속 범위로 검토합니다.
