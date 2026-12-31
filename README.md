# FPGA-assisted autonomous vehicle integration

[한국어](README.ko.md) · [Technical record](README.en.md) · 4th SKKU AI Autonomous Driving Competition · July 2026

Integrated the vehicle's perception, control and actuator layers using a PYNQ/Zynq platform. My work focused on steering/driving integration, ADC feedback calibration, lane-loss recovery and vehicle debugging, rather than sole development of the perception algorithm.

![PYNQ/Zynq perception and control chain, MMIO/PWM motor output and ADC feedback](docs/portfolio-overview.svg)

## Contribution and result

- Connected lane-geometry outputs to steering and MMIO/PWM control; observed actual steering response using ADC feedback.
- Tuned frame-to-frame lane jump limits, movement bounds and recovery behavior after temporary/extended lane loss.
- Investigated mode-dependent resource loading (camera, overlay and DPU), initialization failures and runtime event logs.
- After the camera mounting position changed before qualifying, recalibrated the reference coordinates and verified steering feedback and motor response.

Team result: third in the final driving run, parking stage reached but not completed, fifth overall, **bronze in the AI-chip division** (five-person team). The prolonged ultrasonic dropout during parking was not root-caused. Individual perception and Stanley algorithm authorship belongs to the relevant teammates; I worked on the integration and tuning.

## Public code

| Artifact | Scope |
|---|---|
| [competition_runtime/](src/competition_runtime/) | Personal runtime integration, motor and calibration files; target hardware required |
| [lane_loss_guard.py](src/portfolio_2026/lane_loss_guard.py) | Time-based fallback and history-reset logic |
| [mode_runtime.py](src/portfolio_2026/mode_runtime.py) | Resource lifecycle across driving and parking modes |
| [async_frame_recorder.py](src/portfolio_2026/async_frame_recorder.py) | Bounded asynchronous frame logging |
| [Contribution boundary](src/portfolio_2026/CONTRIBUTION_BOUNDARY.md) | What is included, excluded and attributable |

```bash
cd src
python3 -m unittest discover -s portfolio_2026/tests -t .
```

The portable modules isolate selected behavior for host testing; they are not the race-day runtime. Teammates' code, FPGA bitstreams, DPU models, datasets and private logs are excluded. The unit tests do not validate real-time hardware behavior or the parking outcome.
