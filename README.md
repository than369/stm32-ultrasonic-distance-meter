# STM32 Ultrasonic Distance Meter

A distance meter built on an **STM32F103C6 "Blue Pill"**. An **HC-SR04** ultrasonic sensor measures distance and a **16x2 LCD (I2C backpack)** shows it in centimetres. Simulated in Proteus first, then built on real hardware.

![Demo](images/demo.jpg)


## Features
- Distance measured in cm with the HC-SR04, timed by a hardware timer (TIM1, 1 µs tick)
- 16x2 LCD driven over I2C (PCF8574 backpack), so only 2 data wires are needed
- Programmed over UART with a USB-TTL (FT232) converter, using the STM32 built-in bootloader (no ST-Link)
- Initial Proteus simulation (parallel LCD version)

## Hardware
| Part | Notes |
|---|---|
| STM32F103C6 Blue Pill | 72 MHz, 8 MHz crystal |
| HC-SR04 ultrasonic sensor | 5V |
| 16x2 LCD with PCF8574 I2C backpack | 5V |
| FT232 USB-TTL converter | Flashing only |
| Breadboard and jumper wires | |

## Wiring
| Part pin | Blue Pill |
|---|---|
| HC-SR04 TRIG | PA9 |
| HC-SR04 ECHO | PA8 |
| HC-SR04 VCC / GND | 5V / GND |
| LCD backpack SDA | PB7 |
| LCD backpack SCL | PB6 |
| LCD backpack VCC / GND | 5V / GND |

All grounds are shared. Power the board from its own USB cable.

### Initial Proteus simulation
This was my first simulation, with the LCD wired directly (4-bit parallel mode). The final hardware uses an I2C backpack (SDA on PB7, SCL on PB6), so the wiring table above is the one that matches the real circuit.

![Initial Proteus simulation](images/proteus.png)

## How it works
1. TIM1 is set to a 1 µs tick (prescaler 71 at 72 MHz).
2. The MCU sends a 10 µs pulse on TRIG.
3. It measures how long ECHO stays high.
4. Distance (cm) = pulse width (µs) x 0.034 / 2.
5. The result is printed on the LCD over I2C.

## Software
- STM32CubeMX: pin and peripheral setup (I2C1, TIM1, GPIO)
- STM32CubeIDE: build with the HAL library
- STM32CubeProgrammer: flashing over UART
- I2C LCD library: [alixahedi/I2C-LCD-STM32](https://github.com/alixahedi/I2C-LCD-STM32) (MIT license)

## Build and flash
1. Open the project in STM32CubeIDE and click **Build**.
2. Disconnect TRIG from PA9 (it is also the UART bootloader pin).
3. Wire the FT232: TX to PA10, RX to PA9, GND to GND. Set **BOOT0 to 1** and press RESET.
4. In CubeProgrammer, select **UART**, 115200 baud, parity **Even**, and click Connect.
5. Select the `.elf` file, tick Verify and Run, and click Start Programming.
6. Set **BOOT0 back to 0**, reconnect TRIG, and power the board over USB.

## Problems I ran into
- **Reading stuck at 0:** a poorly soldered ECHO pin on PA8. Re-soldering fixed it.
- **GETID not acknowledged:** the UART bootloader accepts only one session per reset, so press RESET before every new connection.
- **Automatic Mode in CubeProgrammer** erased the chip without downloading the file. The normal Download section is the right one.
- **LCD barely visible:** the contrast trimmer on the I2C backpack needed adjusting.
- **I2C address:** backpacks use 0x27 or 0x3F, which is 0x4E or 0x7E in the 8-bit form HAL expects.

## Future improvements
- Timer input capture or interrupts instead of polling
- Median filter to smooth noisy readings
- Send readings over UART and plot them on a PC
- Buzzer or LED alert at a set distance

## Author
Mohamad Thanish 
[LinkedIn](https://www.linkedin.com/in/mohamad-thanish-828544382/) | [GitHub](https://github.com/than369)
