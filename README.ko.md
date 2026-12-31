# FPGA 기반 자율주행 차량 시스템 통합

[English](README.md) · 제4회 성균관대 AI 자율주행 경진대회 · 2026.07

PYNQ/Zynq 환경에서 DPU 기반 인식 결과를 조향 계산과 MMIO/PWM 구동에 연결했습니다. 주 담당은 조향·주행 제어 통합, ADC 피드백, 차선 미검출 복구 및 실차 검증입니다.

![PYNQ/Zynq 인식–조향–MMIO/PWM 구동 경로와 ADC 조향 피드백](docs/portfolio-overview.svg)

## 기여

- 인식 결과와 조향·구동 명령 연결, ADC feedback으로 명령과 실제 반응 보정
- `max_jump`, 조향 변화 제한, 지속적인 차선 미검출 시 fallback 및 제어 이력 초기화 조건 검토
- Driving/parking mode의 자원 수명주기, 카메라·DPU·overlay 초기화, event logging 점검
- 예선 직전 카메라 장착 편차로 인한 조향 불안정에서 기준 좌표 및 ADC/PWM 응답 재보정

팀 결과는 본선 주행 3위, 주차 단계 진출 후 미완료, 종합 5위, AI칩 부문 동상(5인 팀)입니다. 주차 당시 장시간 초음파 미검출의 근본 원인은 확정하지 못했습니다. 차선 fitting 및 Stanley 핵심 로직은 팀원 구현을 이식한 것이며 단독 개발로 주장하지 않습니다.

[대회 runtime 개인 파일](src/competition_runtime/) · [Lane loss guard](src/portfolio_2026/lane_loss_guard.py) · [Mode runtime](src/portfolio_2026/mode_runtime.py) · [Async recorder](src/portfolio_2026/async_frame_recorder.py) · [기여 범위](src/portfolio_2026/CONTRIBUTION_BOUNDARY.md)

```bash
cd src
python3 -m unittest discover -s portfolio_2026/tests -t .
```

Portable 모듈은 보드 의존성을 제거한 재구성 코드입니다. 대회 실행 환경을 그대로 복제하지 않으며, 팀원 소스·모델·FPGA 산출물·dataset·내부 로그는 공개하지 않습니다. PC 테스트는 실차 성능 및 주차 성공을 입증하지 않습니다.
