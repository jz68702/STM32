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
- [x] [**Milestone 1:** Bare-Metal Blinky (`PA5`)](./ms1/)
- [x] [**Milestone 2:** Digital Input (`PC13`) & `USART2` Telemetry](./ms2/)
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
```

## Build & Run
1. In **STM32CubeIDE**, open the desired milestone folder (e.g., `ms1/` or `ms2/`) via **File → Open Projects from File System...**.
2. Build (`Ctrl+B`) and flash via **ST-LINK** (**Run → Debug**).
3. Open a serial terminal (PuTTY / Tera Term / CubeIDE Terminal) on **STLink Virtual COM Port** at **9600 baud, 8N1, no flow control** (for Milestones 2–5).

## Milestone 1 Verification
- **SFRs verified:** `RCC->AHB1ENR` (`GPIOAEN = 1`), `GPIOA->MODER` (`MODER5 = 01`, `PA13`–`PA15` SWD untouched).
- **Hardware verified:** On-board green LED `LD2` (`PA5`) blinking steadily at ~1.0 Hz using atomic `GPIOA->BSRR` writes.
- Full details, screenshots, and demo video: [**`ms1/README.md`**](./ms1/).

## Milestone 2 Verification
- **SFRs verified:** `GPIOA->MODER = 0xA80000A0`, `GPIOA->AFRL = 0x00007700`, `USART2->BRR = 0x0683` (9600 baud @ 16 MHz), `USART2->CR1 = 0x200C`, `USART2->SR = 0x00C0`.
- **Serial output verified:** Startup banner `[SYSTEM] Milestone 2 USART2 Telemetry Ready.` and one clean `EVENT: Button Pressed!` line per press of `B1` (`PC13`).
- Full details, screenshots, and demo video: [**`ms2/README.md`**](./ms2/).
