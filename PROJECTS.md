# 프로젝트 정리

## 1. AI 음식 탐지 및 영양 균형 분석

- 원본 저장소: https://github.com/ppegille/deeplearning_Framework
- 상세 문서: [docs/food-detection-nutrition.md](docs/food-detection-nutrition.md)
- 문제: 음식 이미지에서 객체를 탐지하고, 음식명을 영양 DB와 연결해 탄수화물/단백질/지방 비율과 영양 균형을 계산해야 했습니다.
- 제가 한 일: AI Hub 음식 이미지 전처리, YOLO 형식 dataset 구성, MLX YOLO 평가, Faster R-CNN 비교 모델, CNN crop classifier, 영양 DB alias 매칭, Gradio 데모 흐름을 정리했습니다.
- 기술 선택: Apple Silicon 로컬 실행을 위해 MLX YOLO 경로를 유지하면서, 교수 피드백 대응과 비교 실험을 위해 torchvision Faster R-CNN을 추가했습니다.
- 검증/테스트: top100 YOLO는 `conf=0.20` 기준 F1 0.7036, classwise mAP50 0.6210을 기록했습니다. top200 Faster R-CNN + CNN end-to-end 실험에서는 nutrition DB match rate 0.9960, nutrition label accuracy 0.8612를 확인했습니다.
- 한계: 전체 571 클래스 모델은 val 100장 제한 평가에서 F1 0.2123으로 낮아 일반 성능을 주장하기 어렵습니다.
- 다음 개선: 실제 촬영 이미지 평가, class-wise 실패 분석, threshold/NMS 조정, 유사 음식 클래스 병합 또는 계층 분류를 검토합니다.

## 2. 팀 프로젝트 기여도 Attestation 포트폴리오

- 원본 저장소: 로컬 개발 / 공개 예정
- 상세 문서: [docs/contribution-attestation.md](docs/contribution-attestation.md)
- 문제: 팀 프로젝트에서 개인 기여를 신뢰 가능한 방식으로 정리하되, 모든 데이터를 온체인에 올리지 않고 검증된 핵심 기록만 남겨야 했습니다.
- 제가 한 일: MetaMask 서명 기반 세션, 프로젝트/팀원/기여/승인 흐름, GitHub PR URL 및 artifact hash 정규화, Sepolia attestation 기록, 관리자 조회와 배포 점검을 구현했습니다.
- 기술 선택: Next.js와 PostgreSQL로 업무 데이터를 관리하고, Sepolia 스마트 컨트랙트에는 승인된 기여의 핵심 attestation만 기록하는 구조를 택했습니다.
- 검증/테스트: `typecheck`, `lint`, `test`, `test:coverage`, `build`, `hardhat:test`, `phase13:check`, `cloudflare:check` 흐름을 문서화했습니다.
- 한계: GitHub OAuth, PR 작성자 자동 검증, IPFS 업로드, 메인넷/L2 전환은 MVP 범위에서 제외했습니다.
- 다음 개선: 공개 저장소 정리, 실제 팀 프로젝트 데이터 예시 추가, 관리자 기능 최소 UI 정돈, 운영 배포 smoke test 로그 축적을 진행합니다.

## 3. Sepolia Voting System

- 원본 저장소: https://github.com/ppegille/sepolia-voting-system
- 상세 문서: [docs/sepolia-voting-system.md](docs/sepolia-voting-system.md)
- 문제: 투표 결과와 중복 투표 방지는 온체인에서 보장하고, 후보명/초대 토큰 같은 표시 정보는 오프체인에서 관리하는 MVP가 필요했습니다.
- 제가 한 일: Cloudflare Workers KV 기반 metadata API, MetaMask 지갑 연결, 관리자 투표 생성, 초대 기반 투표 화면, 결과/검증 화면, Sepolia 배포 검증 스크립트를 구현했습니다.
- 기술 선택: Next.js 정적 프론트엔드는 Cloudflare Pages에 배포하고, API는 Cloudflare Workers, 투표 권위는 Sepolia 스마트 컨트랙트에 두었습니다.
- 검증/테스트: `npm run verify`로 typecheck, lint, contract build, Vitest, static build를 묶고, Phase 11에서 Worker/Pages/contract 외부 배포 검증을 추가했습니다.
- 한계: Sepolia 테스트넷 전용이며, 실서비스 투표 보안 요구사항인 신원 검증과 키 관리 정책은 별도 설계가 필요합니다.
- 다음 개선: 운영자 UX 개선, 배포 기록 자동 노출, vote transaction 실패 상태의 사용자 안내를 보강합니다.
