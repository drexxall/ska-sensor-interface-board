# Sensor Interface Board

A PCB designed for the **Sirius 2** rover that lets you quickly connect and test I²C sensors. A Raspberry Pi Pico reads the sensor data and sends it to the rest of the rover over the CAN bus.

## Key Features

- 4 × I²C sensor connectors
- CAN 2.0B (MCP2515 with 8 MHz crystal + MCP2542FD transceiver)
- Jumper-selectable 120 Ω CAN termination
- Power indicator LED
- Protection: 0.5A PTC fuse, reverse polarity protection, TVS on power and CAN lines

## How It Works

```
Sensors ──I²C──> Pi Pico ──SPI──> MCP2515 ──> MCP2542FD ──CANH/CANL──> CAN bus
```

The sensors send data to the Raspberry Pi Pico over I²C. The Pico communicates with the MCP2515 CAN controller over SPI. The controller passes the data to the MCP2542FD transceiver, which converts it into the differential CANH/CANL signals on the bus.

## Connectors

### J8 – Power and CAN (4-pin Molex)

| Pin | Signal |
|:---:|--------|
| 1   | 5V     |
| 2   | GND    |
| 3   | CANH   |
| 4   | CANL   |

### J3–J6 – I²C Sensors (4-pin)

| Pin | Signal |
|:---:|--------|
| 1   | GND    |
| 2   | 5V     |
| 3   | SDA    |
| 4   | SCL    |

> **Warning:** pin 2 supplies **5V**, while the Pico's I/O pins accept only 3.3V. Make sure your sensor module does not pull SDA/SCL above 3.3V.

### J7 – CAN Termination

Fit the jumper only if the board is at the end of the CAN bus.

## Pico Pinout

| GPIO | Signal   | Description |
|:----:|----------|-------------|
| GP16 | SDA      | I²C data |
| GP17 | SCL      | I²C clock |
| GP18 | SCK      | SPI clock |
| GP19 | MOSI     | SPI, Pico → MCP2515 |
| GP20 | MISO     | SPI, MCP2515 → Pico |
| GP21 | CS       | SPI chip select |
| GP22 | CAN_INT  | CAN interrupt, active low |
| GP26 | CAN_STBY | Transceiver standby: low = normal mode, high = standby |

## Getting Started

1. Insert the Pico into the female headers, with its USB port facing the same board edge as J8.
2. Connect your sensors to J3–J6.
3. If the board is at the end of the CAN bus, fit the J7 jumper.
4. Connect power to J8. The power LED should light up.

> **Note:** disconnect J8 power while programming the Pico over USB.

## Schematic

[View schematic (PDF)](docs/Schematic.PDF)

## PCB Layout

**Board dimensions:** 62.5 × 57.5 mm

**TOP:**
![](images/pcb_top.png)
**BOTTOM:**
![](images/pcb_bottom.png)
