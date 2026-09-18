## Lighting Board Hardware Requirements

- Single connection for power and data to LEDs
- Provide 5v to LEDs
- Microcontroller capable of PWM
- Easy to Wire
- Easy to mount

## Hardware Options

### Lights

| Name    |              Pins               | Other info        |
| ------- | :-----------------------------: | ----------------- |
| WS2812B |   3 pins <br> [5V, DIN, GND]    | Cheap             |
| SK6812  |   3 pins <br> [5V, DIN, GND]    | RGBW              |
| APA102  | 4 pins <br> [5V, GND, CKI, DIN] | Uses clock signal |

### Microcontroller

| Name             | Info                                                       | Cost    |
| ---------------- | ---------------------------------------------------------- | ------- |
| RP2040           | Programmable I/O (PIO) <br> Needs high-speed level shifter | ~$1.00  |
| Teensy 4.0 / 4.1 | Good for large numbers of LEDs                             | ~$20.00 |
