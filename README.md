# STM32 4-Bit Character LCD

A C driver and STM32CubeIDE demo for a 16×2 HD44780-compatible character LCD. The demo uses an STM32F103C8T6 and shows `HELLO STM32!` on the first row of the LM016L model in Proteus.

![Proteus schematic showing HELLO STM32! on the LM016L model](proteus-schematic.png)

## Wiring used in Proteus

| LCD signal | STM32F103C8T6 |
| --- | --- |
| RS | PA0 |
| E | PA1 |
| D4 | PA2 |
| D5 | PA3 |
| D6 | PA4 |
| D7 | PA5 |
| R/W | GND |
| D0–D3 | Unconnected |

The demo configures PA0–PA5 as push-pull outputs. The driver transfers the high nibble first and uses blocking HAL delays for write-only communication.

[Browse the demo source](Core/Src/main.c) · [View the CubeIDE configuration](stm32-4bit-character-lcd.ioc)

## Build and run

1. Download and extract the [STM32CubeIDE source package](stm32-4bit-character-lcd-source.zip). Import the extracted project and select the **Debug** build configuration.
2. Build the project to generate `Debug/stm32-4bit-character-lcd.hex`.
3. In Proteus, use the **STM32F103C8** and **LM016L** models and wire them as shown above. Set the MCU's **Program File** to the generated HEX.
4. Run the simulation. The first row should display `HELLO STM32!`.

The project owner verified this revision in Proteus. The source package does not include the locally configured Proteus project file.

## Use the driver

After initializing HAL, the system clock and GPIO, call:

```c
lcd_init(16, 2);
lcd_puts(0, 0, "HELLO STM32!");
```

Position arguments are zero-based. The driver provides display and cursor controls, scrolling, and custom characters. See the declarations in [lcd.h](lcd.h) and the implementation in [lcd.c](lcd.c).

## Layout inside the source package

- `lcd/` — character LCD driver
- `Core/` — STM32 demo application and startup
- `Drivers/` — bundled STM32 HAL and CMSIS with their original notices

Project and Proteus validation by **Hamed Rahimi**.
