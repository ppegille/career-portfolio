# AI 음식 탐지 및 영양 균형 분석

## 문제

음식 사진에서 음식 객체를 찾고, 예측된 음식명을 영양 DB와 매칭해 탄수화물/단백질/지방 비율과 식사의 영양 균형을 계산하는 프로젝트입니다. 단순 분류가 아니라 `탐지 -> 음식명 매칭 -> 영양값 조회 -> 비율 계산 -> 결과 표시`까지 이어지는 end-to-end 파이프라인이 필요했습니다.

가장 큰 어려움은 571개 음식 클래스의 시각적 유사성과 긴 꼬리 분포였습니다. 전체 클래스 모델 하나로 바로 좋은 데모를 만들기보다, 전체 문제를 평가하고 top-N subset과 비교 모델로 현실적인 범위를 나눴습니다.

## 내가 한 일

- AI Hub 음식 이미지 라벨을 YOLO 형식으로 전처리하고 train/val split 기준을 정리했습니다.
- Apple Silicon 로컬 실행을 고려해 MLX YOLO 경로를 유지하고, `evaluate_yolo_mlx.py`로 precision, recall, F1, classwise mAP50, micro AP50을 분리해 평가했습니다.
- GT box와 prediction overlay를 만들어 좌표 decoding 문제인지, 클래스 혼동 문제인지 확인했습니다.
- 교수 피드백 대응용 비교 모델로 `fasterrcnn_mobilenet_v3_large_320_fpn` 기반 Faster R-CNN을 추가했습니다.
- top200 실험에서는 Faster R-CNN 탐지 결과를 crop으로 잘라 ResNet18 기반 CNN classifier에 연결하고, nutrition DB까지 end-to-end로 평가했습니다.
- 영양 균형 판정은 별도 DNN보다 규칙 기반 함수로 단순화해, 실제 병목을 음식 탐지와 DB 매칭으로 좁혔습니다.

## 기술 선택

- MLX YOLO: Apple Silicon에서 로컬 추론/데모를 자연스럽게 돌리기 위한 주 경로입니다.
- Faster R-CNN: one-stage detector인 YOLO와 다른 구조의 비교 기준선입니다.
- CNN crop classifier: 탐지와 분류를 분리해 top200 환경에서 분류 상한과 end-to-end 손실을 따로 볼 수 있게 했습니다.
- 영양 DB alias 매칭: 자동 fuzzy matching만으로는 오매칭 위험이 있어 alias와 수동 검수 관점을 함께 유지했습니다.
- Gradio: 모델 결과 이미지, 예측 표, 영양 균형 요약을 빠르게 시연하기 위한 UI입니다.

## 검증/테스트

전체 전처리 데이터는 train 95,628장, val 24,162장, 571 클래스 규모였습니다. 초기 전체 571 클래스 MLX YOLO는 val 100장 제한 평가에서 `precision@0.5=0.2836`, `recall@0.5=0.1696`, `F1=0.2123`, `classwise mAP50=0.1820`으로 낮았습니다.

이 결과를 그대로 실패로 끝내지 않고 overlay를 확인했습니다. IoU 0.6~0.8 수준의 예측이 존재했기 때문에 좌표계가 완전히 깨진 것은 아니며, 주요 병목은 클래스 혼동, 중복 예측, confidence calibration에 가깝다고 판단했습니다.

top100 YOLO는 `conf=0.20` 기준으로 `precision=0.7430`, `recall=0.6683`, `F1=0.7036`, `classwise mAP50=0.6210`을 기록했습니다. 발표 데모 주 모델은 이 경로가 가장 안정적이라고 정리했습니다.

top200 Faster R-CNN + CNN end-to-end 실험에서는 validation 512장 기준 localization recall 0.7825, localized crop 조건 CNN accuracy 0.7898, nutrition DB match rate 0.9960, nutrition label accuracy 0.8612를 확인했습니다.

테스트 측면에서는 pytest 수집 범위를 정리하고, 핵심 기능 테스트가 통과하는 상태를 유지했습니다. 모델 품질 검증은 단위 테스트와 별도로 threshold sweep, class-wise report, golden sample 선별로 관리했습니다.

## 한계

- 전체 571 클래스 모델은 현재 결과만으로 일반 이미지에 안정적으로 동작한다고 주장하기 어렵습니다.
- top-N subset은 데모 안정성에는 유리하지만 전체 문제를 축소한 결과이므로, 성능 수치를 설명할 때 범위를 명확히 해야 합니다.
- 영양 분석 결과는 탐지와 분류가 맞아야 의미가 있으므로, 최종 label accuracy가 높더라도 탐지 실패 사례를 별도로 보여줘야 합니다.
- AI Hub 데이터와 영양 DB 원본은 라이선스와 용량 문제로 공개 저장소에 포함하지 않습니다.

## 다음 개선

- 실제 촬영 이미지 기반 smoke set을 만들고, 공개 가능한 예시만 선별합니다.
- class-wise AP/recall 기준으로 좋은 클래스와 나쁜 클래스를 나눠 데모 범위를 명확히 합니다.
- confidence threshold, NMS, dedup 설정을 모델별로 분리해 false positive와 누락의 tradeoff를 정리합니다.
- 유사 음식군은 alias 보정보다 클래스 병합 또는 계층 분류가 더 적합한지 검토합니다.
