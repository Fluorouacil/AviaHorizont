# AviaHorizont

Dual-ATmega328P bare-metal artificial horizon (авиагоризонт) written in pure AVR C (`avr-gcc`, without Arduino runtime). One microcontroller acquires 6-axis IMU telemetry from an MPU6050 over hardware I2C, fuses roll and pitch angles, and streams binary attitude packets over UART to a second microcontroller so both ST7735S TFT displays render complementary instruments simultaneously.

## Architecture

```text
+-----------------------+       I2C 400 kHz        +-----------------------------+
|  MPU6050 IMU (0xD0)   | -----------------------> |  MCU1 (ATmega328P @ 16 MHz) |
+-----------------------+                          |  - Timer1 CTC loop          |
                                                   |  - Complementary filter     |
+-----------------------+   Interrupt + Debounce   |  - ST7735S TFT (160x128)    |
|  Mode Button (PD2)    | -----------------------> |  - UART TX (11-byte frame)  |
+-----------------------+                          +--------------+--------------+
                                                                  |
                                                                  | UART (0xFE ... 0xFF)
                                                                  v
                                                   +-----------------------------+
                                                   |  MCU2 (ATmega328P @ 16 MHz) |
                                                   |  - USART_RX_vect ring latch |
                                                   |  - ST7735S TFT (160x128)    |
                                                   +-----------------------------+
```

## Key Features

- **Bare-Metal AVR C (`-std=gnu11 -Os`)**: Custom low-level drivers for TWI/I2C (`400 kHz`), SPI/ST7735S, UART, and external pin interrupts with no Arduino core overhead.
- **Adaptive Complementary Filter (`mcu1.c`)**: Blends gyroscope integration and accelerometer vector (`atan2f`) for Roll using dynamic weighting (`alpha = 0.90 / 0.95 / 0.985` depending on acceleration magnitude deviation from `1g`), plus trigonometric Pitch calculation.
- **Hardware Timer1 Loop**: Deterministic update pacing driven by Timer1 CTC (`OCR1A = 7499`, prescaler `64`).
- **Dual-Screen Mode Synchronization**: Pressing the `PD2` button (with 30 ms debounce) swaps Roll/Pitch on MCU1 and automatically flips the mode flag in the UART frame so MCU2 renders the opposite axis.
- **Interrupt-Driven UART Receiver (`mcu2.c`)**: `USART_RX_vect` validates start/end framing bytes (`0xFE` / `0xFF`), protects shared state atomically (`cli`/`sei`), and guards against index overflow.

## UART Packet Format (11 Bytes)

| Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- |
| `0` | `1 byte` | `start` | Sync marker (`0xFE`) |
| `1..4` | `4 bytes` | `roll` | Little-endian IEEE-754 `float` (radians) |
| `5..8` | `4 bytes` | `pitch` | Little-endian IEEE-754 `float` (radians) |
| `9` | `1 byte` | `mode` | `0` = MCU2 renders Pitch, `1` = MCU2 renders Roll |
| `10` | `1 byte` | `end` | End marker (`0xFF`) |

## Hardware & Pinout (`ATmega328P @ 16 MHz`)

| Peripheral | Interface | Pin / Address | Notes |
| :--- | :--- | :--- | :--- |
| **ST7735S TFT (160×128)** | Hardware SPI | `DC = PB0 (D8)`, `RESET = PB1 (D9)`, `CS = PB2 (D10)` | Configurable `ST7735S_USE_CS` / `ST7735S_NO_CS` in `ST7735S.h` |
| **MPU6050 IMU** | Hardware TWI (I2C) | `0xD0` (`AD0 = GND`), `400 kHz` | `0xD2` if `AD0 = VCC` |
| **Mode Toggle Button** | External Interrupt | `PD2` (active-low) | 30 ms debounce in main loop |
| **MCU1 → MCU2 Link** | Hardware UART | `TX (MCU1)` → `RX (MCU2)` | Framed 11-byte binary packets |

## Project Structure

```text
src/
├── Makefile
├── mcu.h                        # Shared horizon & roll/pitch rendering UI
├── mcu1.c                       # IMU acquisition, fusion, button handling, UART TX
├── mcu2.c                       # Interrupt-driven UART RX & secondary display render
└── lib/
    ├── Button/                  # External interrupt button driver
    ├── I2C/                     # Hardware TWI master driver (400 kHz)
    ├── MPU6050/                 # Accel/gyro register reader & offset calibration
    ├── ST7735S/                 # Bare-metal SPI TFT driver & 7-segment font
    ├── Screen/                  # Abstract Screen vtable + ST7735S adapter
    └── UART/                    # Framed binary float packet TX/RX
```

## Build & Flash

Requires `avr-gcc`, `avr-libc`, `binutils-avr` (`avr-objcopy`, `avr-size`), and `avrdude`.

```bash
cd src

# Build both firmware images (.elf and .hex)
make all

# Or build individually
make mcu1
make mcu2

# Inspect flash & RAM usage
make size

# Flash to target boards (adjust serial ports as needed)
make flash-mcu1 PORT1=COM4
make flash-mcu2 PORT2=COM5

# Clean build artifacts
make clean
```
