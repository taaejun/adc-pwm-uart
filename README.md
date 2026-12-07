# STM32 ADC·PWM·UART

STM32F103에서 아날로그 입력을 읽어 PWM 듀티와 상태 LED를 제어하고, 측정값을 USART2로 전송한다. Nucleo-F103RB와 Analog Discovery 2로 실측하고, STM32F103C8로 Proteus 회로를 검증했다.

## 사양

| 기능 | 설정 |
| --- | --- |
| 시스템 클럭 | HSI 8 MHz ÷ 2 × PLL 16 = 64 MHz. APB1 타이머 클럭 64 MHz |
| ADC | ADC1 IN1 (PA1), 12비트 1채널. TIM3 Update TRGO, PSC 63, ARR 999, 1 kHz |
| PWM | TIM2 CH1 (PA0), PSC 0, ARR 3199, 20 kHz |
| UART | USART2 TX (PA2), 115200 bps, 8N1, 100 ms 간격 |
| 추가 주변장치 | DMA1 Channel 1 원형 전송, GPIO 두 핀(PA5 상태 LED, PB0 샘플 표시) |

## 동작

TIM3가 1 ms마다 ADC 변환을 시작한다. DMA가 ADC 결과를 저장하면 펌웨어가 TIM2의 CCR1을 갱신한다. ADC 코드가 2048 이상이면 PA5의 LED를 켜고, 샘플마다 PB0를 반전한다. UART는 ADC 코드와 전압, PWM 듀티, LED 상태를 출력한다.

| 검증 항목 | Proteus C8 | Nucleo 및 AD2 |
| --- | --- | --- |
| PWM 주파수 | 약 20 kHz | 20.004 / 20.008 kHz |
| 0.825 V 입력 설정 | 듀티 25.0%, LED 꺼짐 | 듀티 26.579%, LED 꺼짐 |
| 2.475 V 입력 설정 | 듀티 75.0%, LED 켜짐 | 듀티 76.232%, LED 켜짐 |
| PB0 인접 에지 간격 | 약 1 ms | 0.99967 / 0.99972 ms |

## 소스와 Proteus 실행

- `nucleo-f103rb/`에는 실보드용 CubeMX 설정과 C 소스가 있다.
- `proteus-f103c8/`에는 시뮬레이션용 CubeMX 설정과 C 소스가 있다.
- [Proteus 프로젝트](proteus/adc-pwm-uart-c8.pdsprj)와 [실행 펌웨어](proteus/proteus-f103c8.elf)를 같은 폴더에 두고 프로젝트를 연 뒤 실행한다. [회로 캡처](schematic/proteus-c8.png)에서 배선을 확인할 수 있다.
- PA1 DC 입력을 0.825 V에서 2.475 V로 바꾸고, 가상 터미널에서 값과 LED 상태가 바뀌는지 확인한다. Scope A는 PA0 PWM, Scope B는 PB0 샘플 표시다.

## 시연 동영상

[STM32 ADC·PWM·UART 실보드 및 Proteus 시연](https://youtu.be/GDbxnpvzwLQ) (공개, 2분 34초)
