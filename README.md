# 하동호 포트폴리오 허브

문제 해결 과정과 검증 기록을 중심으로 정리한 GitHub 포트폴리오 허브입니다. 코드 원본을 한 저장소에 모으기보다, 프로젝트별 저장소와 상세 회고 문서를 연결해 어떤 문제를 어떻게 쪼개고 검증했는지 빠르게 볼 수 있도록 구성했습니다.

## 요약

| 프로젝트 | 주제 | 핵심 역량 | 상태 |
|---|---|---|---|
| [AI 음식 탐지 및 영양 균형 분석](docs/food-detection-nutrition.md) | MLX YOLO, Faster R-CNN, CNN crop 분류, 영양 DB 매칭 | 모델 평가, 오류 진단, 데이터 파이프라인, 실험 설계 | [GitHub](https://github.com/ppegille/deeplearning_Framework) |
| [팀 프로젝트 기여도 Attestation 포트폴리오](docs/contribution-attestation.md) | 지갑 인증, 승인 워크플로, Sepolia 온체인 기록, Cloudflare 배포 | Next.js, PostgreSQL, Hardhat, viem, 리스크 관리 | 로컬 개발 / 공개 예정 |
| [Sepolia Voting System](docs/sepolia-voting-system.md) | 초대 기반 투표, Workers KV 메타데이터, Sepolia 스마트 컨트랙트 | Cloudflare Pages/Workers, Solidity, 배포 검증 | [GitHub](https://github.com/ppegille/sepolia-voting-system) |

## 기술 스택

- AI/ML: Python, PyTorch, torchvision, MLX, YOLO 계열 탐지, Faster R-CNN, CNN crop classifier, Gradio
- Web/App: Next.js App Router, TypeScript, React, Tailwind CSS, Zod
- Blockchain: Solidity, Hardhat, viem, MetaMask, Ethereum Sepolia
- Infra/Data: PostgreSQL, Cloudflare Workers, Cloudflare Pages, Workers KV, Wrangler
- Quality: pytest, Vitest, Playwright, ESLint, TypeScript typecheck, 배포 smoke test

## 제가 보여주고 싶은 점

- 성능이 낮게 나온 결과를 숨기지 않고, 좌표계 오류인지 클래스 혼동인지 confidence calibration 문제인지 검증했습니다.
- 전체 기능을 크게 만들기보다 발표/시연/검증 목적에 맞춰 top-N subset, threshold sweep, 비교 모델을 분리했습니다.
- 블록체인 프로젝트에서는 온체인/오프체인 경계를 명확히 두고, private key와 운영 secret을 저장소 밖에 두는 배포 흐름을 문서화했습니다.
- 기능 구현 이후에도 테스트, 배포 점검, 리스크 레지스트리로 유지 가능한 상태를 만들려고 했습니다.

## 문서 구성

- [PROJECTS.md](PROJECTS.md): 세 프로젝트의 역할, 구현, 검증, 한계 요약
- [음식 탐지/영양 분석 상세](docs/food-detection-nutrition.md)
- [기여도 Attestation 상세](docs/contribution-attestation.md)
- [Sepolia Voting 상세](docs/sepolia-voting-system.md)

## 공개 정책

이 허브에는 공개 가능한 문서와 링크만 둡니다. 데이터셋, 모델 가중치, `.env`, private key, 빌드 산출물, 압축 파일, 캐시는 커밋하지 않습니다. 대용량 산출물은 필요 시 별도 배포 위치나 재현 절차로 안내합니다.
