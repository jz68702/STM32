# Milestone 1 — Bare-Metal Blinky (`PA5` / `LD2`)

Register-level CMSIS implementation on the **STM32F446RE Nucleo-64** toggling the on-board green LED `LD2` (`PA5`) at approximately **1.0 Hz** (500 ms ON / 500 ms OFF) using atomic `GPIOA->BSRR` writes.

## Demo Video
- YouTube: https://youtube.com/shorts/ND-gyltcGjM?feature=share
- YouTube: https://youtu.be/tH8-Xn9vv4A
- YouTube: https://youtu.be/DqfuJ4NreyQ

## Live Hardware Demo
<img src="../blinky.gif" width="280" />

## Register Verification (SFR View)
| `RCC->AHB1ENR` (`GPIOAEN = 1`) | `GPIOA->MODER` (`MODER5 = 01`) |
| :---: | :---: |
| <img width="673" height="1099" alt="Screenshot 2026-12-08 211324" src="https://github.com/user-attachments/assets/dbce4b48-6647-458a-9c60-40b3ffe9724e" /> | <img width="670" height="1090" alt="Screenshot 2026-12-08 211349" src="https://github.com/user-attachments/assets/beb03199-c6ba-4aa8-a0ae-3451bf46155c" /> |

## Key Register Summary
| Register | Setting | Purpose |
| :--- | :--- | :--- |
| `RCC->AHB1ENR` | Bit 0 (`GPIOAEN`) = `1` | Enable clock for GPIO Port A |
| `GPIOA->MODER` | Bits 11:10 (`MODER5`) = `01` | Configure `PA5` as general-purpose output (`PA13`–`PA15` SWD untouched) |
| `GPIOA->OTYPER` | Bit 5 = `0` | Push-pull output |
| `GPIOA->PUPDR` | Bits 11:10 = `00` | No pull-up / pull-down |
| `GPIOA->BSRR` | Bit 5 (Set) / Bit 21 (Reset) | Atomic write to turn `LD2` ON/OFF |

## Key References ("Look It Up")
- `GPIOx_IDR` offset: `0x10`; `GPIOx_ODR` offset: `0x14`
- `GPIOBEN`: `RCC->AHB1ENR` bit 1
- `GPIOA->MODER` reset value: `0xA8000000` (`PA13`–`PA15` reserved in AF mode for SWD/JTAG)

## Build & Run
1. Import `ms1/` in **STM32CubeIDE** via **File → Open Projects from File System...**.
2. Build (`Ctrl+B`) — expected `0 errors, 0 warnings`.
3. Flash via **ST-LINK** (**Run → Debug**) and press **Resume (`F8`)**.
