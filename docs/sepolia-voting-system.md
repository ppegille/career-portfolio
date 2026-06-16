# Sepolia Voting System

## 문제

투표 시스템에서는 후보명, 초대 토큰, 운영 로그 같은 표시/운영 데이터와 실제 투표 권위가 섞이기 쉽습니다. 이 프로젝트는 Cloudflare Workers KV를 오프체인 메타데이터 저장소로 제한하고, 투표 수와 중복 투표 방지는 Sepolia 스마트 컨트랙트가 담당하도록 경계를 나눴습니다.

## 내가 한 일

- Next.js App Router 기반 프론트엔드와 Cloudflare Workers API 구조를 잡았습니다.
- Workers KV의 `VOTING_METADATA` binding으로 선거 메타데이터, 후보 표시 정보, 초대 토큰을 관리했습니다.
- MetaMask 연결, Sepolia 네트워크 확인, 잔액 안내, 지갑 기반 관리자 흐름을 구현했습니다.
- 관리자 화면에서 선거 metadata 생성, 후보 등록, invite link 생성을 지원했습니다.
- `/vote?invite=<token>` 흐름에서 초대 토큰을 검증하고 `vote(electionId, candidateId)` 트랜잭션을 MetaMask로 전송했습니다.
- `/results`와 `/verify` 화면에서 KV 표시 정보와 Sepolia contract read 결과를 결합해 결과를 보여줬습니다.
- Worker, Cloudflare Pages, Sepolia contract 배포와 외부 검증 절차를 Phase 문서로 정리했습니다.

## 기술 선택

- Next.js static export + Cloudflare Pages: 프론트엔드를 정적으로 배포해 운영을 단순화했습니다.
- Cloudflare Workers + KV: 후보명, 초대 토큰, 감사 로그 등 오프체인 메타데이터를 가볍게 관리했습니다.
- Solidity + Hardhat + viem: 선거 생성, 후보 등록, 투표 기간, 중복 투표 방지, 결과 조회를 컨트랙트로 고정했습니다.
- MetaMask: 관리와 투표 모두 사용자가 직접 서명하는 흐름으로 설계했습니다.

## 검증/테스트

`npm run verify`는 typecheck, lint, contract build, Vitest, static build를 묶어 프로젝트 기본 검증을 수행합니다. Phase 10에서는 Workers KV가 metadata에 머물고, vote count와 duplicate vote prevention은 스마트 컨트랙트가 권위 source가 되도록 회귀 테스트를 추가했습니다.

Phase 11에서는 외부 배포 검증을 정리했습니다.

- Worker API 배포 후 `/health` 성공 여부 확인
- Cloudflare Pages에서 정적 frontend 제공 확인
- Sepolia chain ID `11155111`에서 contract bytecode 존재 확인
- `getElectionStatus` read probe로 배포된 contract가 기대한 인터페이스로 응답하는지 확인
- frontend build에 사용한 contract address와 onchain read/write address 일치 확인

## 한계

- Sepolia 테스트넷 MVP이며, 실제 선거 서비스 수준의 신원 검증은 포함하지 않습니다.
- Workers KV는 메타데이터용이므로 vote count나 중복 투표 방지의 source of truth로 사용하지 않습니다.
- `SEPOLIA_PRIVATE_KEY`는 배포 시에만 필요하고 저장소, 로그, KV에 남기면 안 됩니다.
- 초대 토큰과 운영 권한 모델은 MVP 수준이므로 실서비스 전에는 threat model을 더 세밀하게 잡아야 합니다.

## 다음 개선

- 배포 기록을 사용자와 운영자가 확인하기 쉬운 형태로 노출합니다.
- vote transaction 실패/대기 상태를 프론트엔드에서 더 명확히 안내합니다.
- 관리자 UX를 줄이고 검증 화면의 신뢰 근거를 더 잘 보여주는 방향으로 정리합니다.
- 실제 운영 시나리오를 가정한 보안 검토와 key management 문서를 추가합니다.
