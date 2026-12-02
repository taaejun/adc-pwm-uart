# ADC PWM UART

STM32F103으로 입력 전압을 읽어 PWM 듀티를 조절하고,
측정값을 UART로 전송하는 프로젝트입니다.

## 목표 사양

- ADC 1채널, 1 kHz 샘플링
- PWM 20 kHz
- USART2 115200 bps, 8N1
- 후보 주변장치 DMA 및 GPIO