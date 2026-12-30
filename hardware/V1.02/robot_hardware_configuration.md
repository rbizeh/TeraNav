# Four-Wheel Robot — Hardware Configuration
**Revision:** 0.1 (working configuration)
**Date:** 2026-12-30
**Controller:** ESP32 DevKit V1 (ESP32-WROOM-32)
**Motor driver:** TB6612FNG
**Firmware environment:** PlatformIO + Arduino, ESP32 Arduino Core 2.0.17


---

## 1. Main power architecture

| Source / rail | Connected to | Notes |
|---|---|---|
| 2S Li-ion battery (+) | TB6612FNG `VM`; LM2596 `IN+` | Battery voltage: 7.4 V nominal, 8.4 V fully charged |
| Battery GND | TB6612FNG `GND`; LM2596 `IN-` | Common system reference |
| LM2596 output | Set to 5 V; ESP32 DevKit `5V/VIN` and HC-SR04 `VCC` |
| ESP32 3V3 | TB6612FNG `VCC`; MPU6050; encoder modules | Check total 3.3 V load against the DevKit regulator capability |
| Common GND | ESP32, sensors, regulator(OutPut-)

**Grounding/layout guidance**
- Use a continuous, low-impedance GND reference/plane where practical.
- Route battery-to-driver and motor-current paths short and wide.
- Do not route motor return current through the MPU6050/ESP32 sensor-ground path.
- Keep SDA/SCL and sensor wiring away from motor outputs and switching-current loops.

## 2. ESP32 GPIO assignment

### 2.1 TB6612FNG motor driver

| TB6612FNG signal | ESP32 GPIO | Function |
|---|---:|---|
| PWMA | GPIO4 | PWM speed control, motor channel A |
| AIN2 | GPIO16 | Direction control, channel A |
| AIN1 | GPIO17 | Direction control, channel A |
| STBY | GPIO18 | Driver standby control |
| BIN1 | GPIO19 | Direction control, channel B |
| BIN2 | GPIO21 | Direction control, channel B |
| PWMB | GPIO22 | PWM speed control, motor channel B |
| VCC | 3.3 V | Logic supply |
| VM | Battery + (2S) | Motor supply |
| GND | Battery - (2S) | Ground |

**Motor grouping**
- Channel A: the two motors on one side, connected in parallel.
- Channel B: the two motors on the other side, connected in parallel.
- Confirm motor polarity physically so that a forward command drives all four wheels in the same direction.
- `STBY` should have a 10 kΩ pull-down to GND if it is controlled by GPIO18, so the driver remains disabled during ESP32 reset/boot.

### 2.2 MPU6050 (I²C)

| MPU6050 signal | ESP32 GPIO |
|---|---:|
| SDA | GPIO14 |
| SCL | GPIO13 |
| VCC | 3.3 V (subject to module specification) |
| GND | Common GND |

Firmware initialization:
```cpp
Wire.begin(14, 13);  // SDA, SCL
```

Notes:
- GPIO13 and GPIO14 can be used as ordinary GPIO/I²C pins on ESP32-WROOM-32. They are also JTAG pins; avoid this assignment if JTAG is required.
- Check whether the MPU6050 module already contains I²C pull-up resistors before adding external pull-ups.
- Keep the I²C wires/traces short and away from motor wiring.

### 2.3 Wheel encoders

| Signal | ESP32 GPIO | Notes |
|---|---:|---|
| Left encoder analog output | GPIO36 (ADC) | Input-only pin |
| Right encoder analog output | GPIO39 (ADC) | Input-only pin |
| Encoder VCC | 3.3 V |
| Encoder GND | Common GND | — |

The encoder outputs are treated as analog signals and read by ADC polling. A software hysteresis threshold was discussed:
- ADC value below 200: LOW
- ADC value above 1500: HIGH
- Between 200 and 1500: retain the previous logical state

**Important:** GPIO36 and GPIO39 are input-only and do not provide the normal GPIO interrupt capability. ADC polling can miss pulses at high wheel speeds; validate the sampling rate and pulse count on the actual robot.

### 2.4 HC-SR04 ultrasonic sensor

| HC-SR04 signal | ESP32 connection |
|---|---:|
| TRIG | GPIO32 |
| ECHO | GPIO35 through a voltage divider |
| VCC | 5 V |
| GND | Common GND |

Suggested ECHO divider:
```text
HC-SR04 ECHO ---- 10 kΩ ----+---- ESP32 GPIO35
                            |
                           20 kΩ
                            |
                           GND
```
This scales a nominal 5 V ECHO signal to approximately 3.3 V. Confirm the divider is present on the PCB and connected in the correct order.

---

## 3. Motor driver operating notes

- TB6612FNG channel A drives one pair of parallel motors; channel B drives the other pair.
- The current measured in the previous paired-motor test was reported as approximately 0.35 A no-load, 0.8 A under heavy load, and about 1 A momentarily when one motor in the pair was manually stopped. These are reported test values, not guaranteed worst-case/stall-current specifications.
- Do not deliberately stall a motor by hand for further testing.
- Verify startup current, actual operating current, driver temperature and VM voltage drop with the complete robot.
- Use local decoupling near the driver: ceramic bypassing for logic supply and suitable bulk capacitance on VM. Electrolytic capacitor polarity must be observed.
- A 100 nF ceramic capacitor directly across each brushed motor's terminals can help suppress brush noise.

## 4. PCB decoupling / protection items discussed

| Ref. | Suggested value | Connection / placement | Status |
|---|---:|---|---|
| C1 | 100 nF ceramic | TB6612FNG VCC to GND, close to pins | Suggested |
| C2 | 10 µF | TB6612FNG VM to GND, close to driver | Suggested |
| C3 | 470 µF / 16 V or higher | VM to GND near motor-power input/driver | Suggested; observe polarity |
| R1 | 10 kΩ | STBY to GND | Suggested pull-down |
| C4 | 10 µF | 3.3 V sensor rail to GND | Suggested |
| C5 | 100 nF ceramic | Close to MPU6050 supply pins | Suggested |
| C6, C7 | 100 nF ceramic | Near encoder supply connections, if needed | Optional |
| R2 | 10 kΩ | HC-SR04 ECHO to GPIO35 node | Divider upper resistor |
| R3 | 20 kΩ | GPIO35 node to GND | Divider lower resistor |

Check which capacitors/resistors are already fitted on the sensor modules before duplicating them.

---

## 5. Firmware pin definitions

```cpp
// TB6612FNG
#define PWMA  4
#define AIN2  16
#define AIN1  17
#define STBY  18
#define BIN1  19
#define BIN2  21
#define PWMB  22

// MPU6050 I2C
#define I2C_SDA 14
#define I2C_SCL 13

// Encoders (analog ADC inputs)
#define ENCODER_LEFT  36
#define ENCODER_RIGHT 39

// HC-SR04
#define US_TRIG 32
#define US_ECHO 35
```

For the current Arduino Core 2.0.17 environment, use the legacy LEDC API (`ledcSetup`, `ledcAttachPin`, `ledcWrite`) rather than the Arduino-ESP32 Core 3.x LEDC API.

---

## 6. Items to verify against the final PCB

1. **ESP32 DevKit footprint and orientation:** confirm every GPIO label matches the physical header position on the exact board.
2. **TB6612FNG form factor:** confirm whether the PCB carries the bare IC or a breakout module, and verify its pin order/footprint.
3. **Motor outputs:** confirm channel A/B output terminals and motor polarity.
4. **I²C assignment:** confirm MPU6050 SDA=GPIO13 and SCL=GPIO14 are the final routed nets.
5. **Encoder assignment:** confirm left=GPIO36 and right=GPIO39 match the actual connector labels.
6. **Ultrasonic divider:** confirm 10 kΩ/20 kΩ divider is physically included and ECHO cannot reach the ESP32 directly at 5 V.
7. **Power input:** verify LM2596 output is adjusted and measured at 5.0 V before connecting the ESP32.
8. **3.3 V capacity:** verify the DevKit 3.3 V regulator can supply all connected modules.
9. **Capacitor polarity and voltage rating:** check all polarized capacitors, especially the VM bulk capacitor.
10. **CNC constraints:** run KiCad ERC/DRC and verify track width, clearance, isolation spacing and copper connectivity against the CNC machine's actual limits.

---

## 7. Configuration status

This document reflects the latest discussed assignment:
- TB6612FNG: GPIO4, 16, 17, 18, 19, 21, 22
- MPU6050 I²C: GPIO13/14
- Encoders: GPIO36/39
- HC-SR04: TRIG GPIO32, ECHO GPIO35 via divider

The pin map should be treated as **working/final-candidate configuration** until checked against the actual KiCad schematic and the physical module pinouts.
