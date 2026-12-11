# Phantom-Horizon-Board

A dual-mcu devboard that splits real time IO and wireless connectivity across 2 MCUs.

Powered by **STM32G431** & **XIAO ESP32 S3**

By separating the workloads, the STM32G431 handles GPIO and high-speed analog while the ESP32 handles connectivity and peripheral expansion.

## ⚡ Features

**STM32G431**: 
 - 7 dedicated ADC pins
 - 7 GPIO pins
 - UART expansion pins

**Xiao ESP32-S3**: 
 - Handles 2.4 GHz Wi-Fi/BLE networking
 - SPI & I2C expansion pins
 - Flashing the STM32G431 via UART

## Schematic

![Horizon Board](<Pics/Horizon Board.svg>)

## PCB Layout

4 layers PCB - Signal-3.3V-GND-Signal

![Horizon Board Schematic Combined](<Pics/Horizon Board Schematic Combined.svg>)

| Top layer | Bottom layer |
| --------- | ------------ |
|![Horizon Board Schematic Top](<Pics/Horizon Board Schematic Top.svg>) | ![Horizon Board Schematic Bottom](<Pics/Horizon Board Schematic Bottom.svg>) |
| ![Horizon Board Top](<Pics/Horizon Board Top.png>) | ![Horizon Board Bottom](<Pics/Horizon Board Bottom.png>) |

## PCB 

![Horizon Board](<Pics/Horizon Board.png>)

<table>
  <tr>
    <td><img src="Pics/Horizon%20Board%20Ortho1.png" alt="Horizon Board Ortho 1"></td>
    <td><img src="Pics/Horizon%20Board%20Ortho2.png" alt="Horizon Board Ortho 2"></td>
  </tr>
</table>
