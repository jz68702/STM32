# SKEE3223 Microprocessors — STM32F446RE Bare-Metal System

Register-level CMSIS implementation on the **STM32F446RE Nucleo-64** (no HAL, no `malloc()`, no `printf()`).

## Team Members
| Name | Matric No. | GitHub |
| :--- | :--- | :--- |
| Wong Jian Zong | A25KE0422 | [@jz68702](https://github.com/jz68702) |
| Nathanael Chong Wei En | A26KE0282 | [@nat5ch](https://github.com/nat5ch) |
| Eric Yeoh Hong Jie | A25KE0074 | [@ericyeohhong](https://github.com/ericyeohhong) |
| Sik Zhi Xiang | A25KE0114 | [@zxsik612-cmyk](https://github.com/zxsik612-cmyk) |

## Hardware & Pin Mapping
| Peripheral | Pin | Function |
| :--- | :--- | :--- |
| User LED (`LD2`) | `PA5` | Blinky (MS1) / Pump Indicator (MS5) |
| User Button (`B1`) | `PC13` | Active-low digital input / `EXTI13` (MS2, MS4–MS5) |
| `USART2` | `PA2` (TX), `PA3` (RX) | ST-LINK Virtual COM Port @ 9600 baud 8N1 (MS2–MS5) |
| `ADC1` (Ch 0) | `PA0` | 10 kΩ potentiometer / moisture sensor (MS3, MS5) |
| LED Bar Graph | `PB0`–`PB3` | 4-LED moisture level display (MS4–MS5) |

## Milestones
- [x] [**Milestone 1:** Bare-Metal Blinky (`PA5`)](./ms1/) — [Demo Video](https://youtube.com/shorts/ND-gyltcGjM?feature=share)
- [x] [**Milestone 2:** Digital Input (`PC13`) & `USART2` Telemetry](./ms2/) — [Demo Video](PASTE_MS2_YOUTUBE_LINK_HERE)
- [ ] **Milestone 3:** Polled 12-bit `ADC1` & Millivolt Scaling
- [ ] **Milestone 4:** `SysTick`, `EXTI13`, `USART2` RX IRQ & LED Bar Graph
- [ ] **Milestone 5:** Full System Integration & Pump Hysteresis Control

## Repository Structure
```text
stm32/
├── ms1/          # Milestone 1: Bare-Metal Blinky (PA5)
├── ms2/          # Milestone 2: Digital Input (PC13) & USART2 Telemetry
├── blinky.gif    # Live hardware demo GIF for MS1
├── .gitignore    # Excludes Debug/ and Release/ build artifacts
└── README.md
