# Danish Mehboob

**Embedded Systems Engineer** · Rawalpindi / Islamabad, Pakistan

Five years of embedded systems and firmware development for industrial, medical and wireless products. My firmware runs in 41 hospital gas alarm panels and in LoRaWAN trackers deployed in the UAE. I work across the embedded side of a product: board bring-up and drivers, RTOS architecture, communication between boards, OTA updates and power optimisation.

Portfolio with project case studies: **[portfolio.quazertek.com](https://portfolio.quazertek.com)**

## Core skills

- **Languages:** Embedded C, Python
- **Microcontrollers:** STM32 (F4, H7, WL), nRF52840, ESP32, ARM Cortex-M
- **RTOS and execution:** FreeRTOS, bare-metal; Zephyr development experience using nRF Connect SDK
- **Wired interfaces:** UART, SPI, I2C, RS-485, Ethernet (W5500, LwIP)
- **Wireless:** LoRaWAN, BLE, MQTT / MQTTS
- **Firmware:** Custom bootloaders, OTA over HTTPS, DMA, state machines, low-power design
- **Core strength:** Low-power connected embedded devices
- **Hardware:** KiCad, Altium, board bring-up and debugging
- **Tools:** STM32CubeIDE, J-Link, Git, PyQt5

## Selected work

- **Area Gas Alarm System:** STM32 and FreeRTOS panels for hospital gas pipelines, with custom display and touch drivers, a bootloader with OTA over HTTPS, RS-485 and MQTTS. 41 units in service.
- **Multiphase Flow Meter:** AD9910 DDS sweep bring-up and 16-bit ADC capture on an STM32H723, streamed over TCP with LwIP.
- **Tissue Dispenser Usage Tracker:** Low-power redesign of a coin-cell BLE device, with projected battery life increasing from approximately 10 to 22 months.
- **DFT Pipe Inspection Robot:** Three STM32 boards communicating over RS-485, a Raspberry Pi controller and a PyQt5 operator station. [Case study](https://github.com/EngineerDanish/dft-pipe-inspection-robot-case-study)
- **Camel Tracking Device:** nRF52840 GNSS tracker using LoRaWAN, with packet design to fit the gateway's airtime limit.

Full project write-ups are available on my portfolio.

## Public code

- **[stm32f411-freertos-alarm](https://github.com/EngineerDanish/stm32f411-freertos-alarm):** Reference implementation of the FreeRTOS task structure I use for alarm-monitoring firmware.
- **[LCD_Driver_CS1621](https://github.com/EngineerDanish/LCD_Driver_CS1621):** Bare-metal segment LCD driver and touch settings menu for a hybrid inverter panel (TM4C123, three CS1621 controllers), v1.0 with a planned v2 refactor.

## Currently

MS Computer Engineering at NUST College of E&ME, focused on hardware accelerators and edge AI for embedded devices.

## Contact

- **Email:** DanishMehboobOfficial@gmail.com
