# Milestone 2 — Digital Input (`PC13`) & `USART2` Serial Telemetry

Bare-metal CMSIS implementation on the **STM32F446RE Nucleo-64** reading the on-board user button (`PC13` / `B1`, active-low with internal pull-up) and transmitting event messages over `USART2` (`PA2` TX / `PA3` RX via ST-LINK Virtual COM Port) at **9600 baud, 8N1**.

## Demo Video
- YouTube: [Milestone 2 Team Demo](PASTE_MS2_YOUTUBE_LINK_HERE)

## Live Hardware Demo
<img src="./ms2_demo.gif" width="480" />

## Pin Mapping
| Peripheral | Pin | Mode / AF | Function |
| :--- | :--- | :--- | :--- |
| User Button (`B1`) | `PC13` | Input, internal pull-up (`01`) | Active-low button press detection |
| `USART2_TX` | `PA2` | Alternate Function (`AF7`) | Serial transmit → ST-LINK VCP |
| `USART2_RX` | `PA3` | Alternate Function (`AF7`) | Serial receive ← ST-LINK VCP |

## Register Configuration & SFR Verification
| Register | Address | Value | Purpose |
| :--- | :--- | :--- | :--- |
| `RCC->AHB1ENR` | `0x40023830` | Bit 0, Bit 2 = `1` | Enable clocks for `GPIOA` and `GPIOC` |
| `RCC->APB1ENR` | `0x40023840` | Bit 17 = `1` | Enable clock for `USART2` |
| `GPIOA->MODER` | `0x40020000` | `0xA80000A0` | `PA2`, `PA3` set to AF (`10`); `PA13`–`PA15` SWD untouched |
| `GPIOA->AFRL` (`AFR[0]`) | `0x40020020` | `0x00007700` | `AF7` selected for `PA2` and `PA3` |
| `USART2->BRR` | `0x40004408` | `0x0683` | Mantissa `104` (`0x68`), Fraction `3` (`0x3`) → 9600 baud @ 16 MHz |
| `USART2->CR1` | `0x4000440C` | `0x200C` | `UE` (bit 13), `TE` (bit 3), and `RE` (bit 2) enabled |
| `USART2->SR` | `0x40004400` | `0x00C0` | `TXE` (bit 7) and `TC` (bit 6) set, ready to transmit |

| `GPIOA->AFRL` (`AF7` on `PA2`/`PA3`) | `USART2->BRR` (`0x0683` @ 9600 baud) |
| :---: | :---: |
| <img width="332" height="410" alt="Screenshot 2026-12-27 210731" src="https://github.com/user-attachments/assets/2070f8e3-a663-4ff4-9c17-8044a5cebd38" /> | <img width="335" height="419" alt="Screenshot 2026-12-27 210828" src="https://github.com/user-attachments/assets/66905ce9-47d6-481b-81cb-b118007783bf" /> |

## Baud Rate Calculation
Assuming default **16 MHz HSI** (`fPCLK1 = 16 MHz`, `OVER8 = 0`):

$$\text{USARTDIV} = \frac{16{,}000{,}000}{16 \times 9600} = 104.1667$$

- Mantissa: `104` = `0x68`
- Fraction: $\text{round}(0.1667 \times 16) = 3$ = `0x3`
- **`USART2->BRR` = `(104U << 4) | 3U` = `0x0683`**

*(For 115200 baud @ 16 MHz: $\text{USARTDIV} = 8.6806$ → Mantissa `8`, Fraction `11` (`0xB`) → **`0x008B`**.)*

## Serial Output Verification
Terminal settings: **STLink Virtual COM Port**, **9600 baud, 8N1, no flow control**.
- Reset (`B2`) prints: `[SYSTEM] Milestone 2 USART2 Telemetry Ready.`
- Each press of `B1` (`PC13`) prints one clean line: `EVENT: Button Pressed!`

## Key References ("Look It Up")
- **Alternate `USART2_TX` pin (DS10693):** `PD5` (`AF7`).
- **`OVER8` bit (`USART_CR1` bit 15):** When `OVER8 = 1`, oversampling switches from 16× to 8× ($\text{USARTDIV} = \frac{f_{\text{PCLK}}}{8 \times \text{baud}}$) and `DIV_Fraction` uses 3 bits instead of 4.
- **`TXE` vs `TC` (`USART_SR`):** `TXE` (bit 7) indicates the transmit data register (`DR`) is empty and ready for the next byte; `TC` (bit 6) indicates the entire frame (including shift register and stop bit) has finished transmitting.

## Build & Run
1. Import `ms2/` in **STM32CubeIDE** via **File → Open Projects from File System...**.
2. Build (`Ctrl+B`) — expected `0 errors, 0 warnings`.
3. Flash via **ST-LINK** (**Run → Debug**), verify SFRs, then press **Resume (`F8`)**.
4. Open the serial terminal at **9600 baud, 8N1**, press `B2` for the startup banner, and press `B1` to test event detection.
