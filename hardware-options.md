## Lighting Board Hardware Requirements

- Single connection for power and data to LEDs
- Provide 5v to LEDs
- Microcontroller capable of PWM
- Easy to Wire
- Easy to mount

## Hardware Options

### Lights

| Name        |              Pins               | Other info        |
| ----------- | :-----------------------------: | ----------------- |
| **WS2812B** |   3 pins <br> [5V, DIN, GND]    | Cheap             |
| SK6812      |   3 pins <br> [5V, DIN, GND]    | RGBW              |
| APA102      | 4 pins <br> [5V, GND, CKI, DIN] | Uses clock signal |

### Microcontroller

| Name             | Info                                                       | Cost    |
| ---------------- | ---------------------------------------------------------- | ------- |
| **RP2040**       | Programmable I/O (PIO) <br> Needs high-speed level shifter | ~$1.00  |
| Teensy 4.0 / 4.1 | Good for large numbers of LEDs                             | ~$20.00 |

### Connectors

- Power in
    - 12V from robot
- Conection to lights
    - deicde on lights first
- Connection to [Systemcore](https://downloads.limelightvision.io/documents/systemcore_specifications_june15_2025_alpha.pdf) (Systemcore side)
    - **I2C**
        - 2 ports
        - Easy to code
        - [Molex SL 171971-0004](https://www.molex.com/en-us/products/part-detail/1719710004)
            - Snap Fit
            - Includes 3.3V and GND
            - Electrical team recomendation
    - USB
        - USB 3.0
        - Connector: `USB Type A`
            - Friction Fit
        - 4 ports
        - harder to code
- Connection to Systemcore (board side)
    - **I2C**
        - Easy to code
        - Supports daisychaining
        - [**Molex SL 171971-0004**](https://www.molex.com/en-us/products/part-detail/1719710004)
            - Snap Fit
            - Includes 3.3V and GND
            - Electrical team recomendation
            - same connector as Systemcore
        - Qwiic
            - Friction Fit
            - Includes 3.3V and GND
            - Most likely require custom wire
            - Smaller than Molex SL
    - USB
        - USB Nano B
        - USB Micro B
        - USB C
- Programing connector
    - USB Nano B
    - USB Micro B
    - **USB C**

### Required Componets

- 12V to 5V converter (for lights)
- bunch of other power stuff

## Form factor

Where should this mount on the robot (near systemcore, near lights, etc.)