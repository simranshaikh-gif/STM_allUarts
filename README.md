# STM32F401RE UART Communication Project

This project demonstrates how to transmit data simultaneously over three UART channels (USART1, USART2, USART6) on the STM32F401RE Nucleo board.

## Hardware Setup

### Required Components
1.  **STM32F401RE Nucleo Board**
2.  **USB-to-TTL Adapter** (or in this case, a detached ST-LINK V2 aligned as a USB-UART bridge)

### **Critical Wiring Instructions**
To avoid short circuits (overheating) and garbage data, you must **CROSS** the TX/RX lines and connect a common Ground.

| ST-LINK Pin (Upper Part) | STM32 Pin (Main Board) | Function |
| :--- | :--- | :--- |
| **TX** (Top pin on CN3) | **RX** (e.g., PA10) | Data from PC -> STM32 |
| **RX** (Bottom pin on CN3)| **TX** (e.g., PA9) | Data from STM32 -> PC |
| **GND** (Pin 3 of SWD) | **GND** | **CRITICAL: Common Ground** |

*Note: Connecting TX-to-TX or RX-to-RX will cause the chip to heat up and fail.*

## Pinout Configuration

| UART Instance | STM32 TX Pin | STM32 RX Pin |
| :--- | :--- | :--- |
| **USART1** | PA9 (D8) | PA10 (D2) |
| **USART2** | PA2 (Already connected to USB) | PA3 |
| **USART6** | PC6 | PC7 |

## Software Configuration

*   **Baud Rate:** 9600 bps
*   **Word Length:** 8 Bits
*   **Stop Bits:** 1
*   **Parity:** None

## How to Run

1.  Connect your ST-LINK / USB-TTL adapter ensuring the wiring matches above.
2.  Open **PuTTY** or another serial terminal.
3.  Select the **COM Port** of your adapter.
4.  Set the speed to **9600**.
5.  Press the **Black Reset Button** on the Nucleo.
6.  You should see messages like:
    ```
    Hi. I'm UART1
    Hi. I'm UART2
    Hi. I'm UART6
    ```
