# Motion and Sensor Modules: How to Use Them

> Preliminary guide (version 0.1).
> Platform: **Raspberry Pi Pico W** running **MicroPython** (same board as the sensors workshop).
> This guide covers **what each module is for, how to control it from code, and what you can build with it**.
> The physical level (wiring, power supply, voltage regulation) is covered in the [power supply section](#power-supply-for-the-motor-driver-and-the-servo) and in the sections marked **Physical level**.

---

## Contents

| # | Module | What it does |
|---|---|---|
| 1 | [MG90S micro servo](#1-mg90s-micro-servo) | Moves to a specific **angle** (0°–180°) |
| 2 | [HG7881 (L9110) dual motor driver](#2-hg7881-l9110-dual-motor-driver) | Controls **direction and speed** of two DC motors |
| 3 | [DG01D gear motors + 70 mm wheels](#3-dg01d-gear-motors--70-mm-wheels) | Make the robot **move** |
| 4 | [TCRT5000 reflective IR sensor](#4-tcrt5000-reflective-infrared-sensor) | Detects **black vs. white** surfaces (lines) and very close objects |
| 5 | [Slotted IR sensor + encoder disk](#5-slotted-infrared-sensor--encoder-disk) | Measures **wheel speed** and **distance travelled** |
| 6 | [Putting it together](#6-putting-it-together-possible-implementations) | Line follower, exact distance, speed control, control from C# |

### Pins used in this guide

These are only example pins. Change them to match your wiring.

| Module | Signal | Pico W pin |
|---|---|---|
| L9110 motor A | A-IA / A-IB | GP2 / GP3 |
| L9110 motor B | B-IA / B-IB | GP4 / GP5 |
| MG90S servo | signal (orange) | GP15 |
| TCRT5000 | DO / AO | GP16 / GP26 (ADC0) |
| Slotted IR sensor | DO | GP17 |

> On the Pico **W**, pins GP23, GP24, GP25 and GP29 are used internally by the wireless chip. Don't use them.

---

## Power supply for the motor driver and the servo

9 V batteries are easy to find, but the modules in this guide need lower voltages, such as **4.5 V or 5 V**. To get them, we build an adjustable voltage regulator with:

- **LM317** adjustable voltage regulator
- **5 kΩ potentiometer** ($R_2$)
- **240 Ω resistor** ($R_1$)

Connected like this:

![LM317 regulator](figures/LM317regulator.png)

### Setting the output voltage

The LM317 keeps a constant $1.25\ \text{V}$ between its OUTPUT and ADJUST pins, so the output voltage only depends on $R_1$ and $R_2$:

$$
V_{out} = 1.25\ \text{V} \cdot \left(1 + \frac{R_2}{R_1}\right)
$$

Solving for $R_2$ gives the potentiometer value needed for a given output:

$$
R_2 = R_1 \cdot \left(\frac{V_{out}}{1.25\ \text{V}} - 1\right)
$$

| Desired $V_{out}$ | $R_2$ (with $R_1 = 240\ \Omega$) |
|---|---|
| 4.5 V | $\approx 624\ \Omega$ |
| 5 V | $\approx 720\ \Omega$ |

In practice, turn the potentiometer while measuring the output with a multimeter until you get the voltage you want. Remember that the input voltage must stay a few volts above the output voltage for the regulator to work.

### Output capacitor

Motors sometimes draw **current peaks** that momentarily overload the power supply and make the voltage drop. A large capacitor between the output ($V_{out}$) and ground (GND), usually between **470 µF and 1000 µF**, absorbs these peaks and keeps the voltage stable.

### Common ground

Since there is no isolation between the power side and the logic side, the **GND of the regulator must be the same GND used by the microcontroller**. Without a shared ground, the control signals from the Pico have no common reference and the modules won't respond correctly.

---

## Background: PWM in one minute

Several modules here are controlled with **PWM** (Pulse Width Modulation): a digital signal that switches between 0 and 1 very fast.

- **Frequency**: how many times per second the cycle repeats (Hz). The **period** is $T = \frac{1}{f}$.
- **Duty cycle**: the fraction of the period that the signal is high.

$$
\text{duty} = \frac{t_{\text{high}}}{T}
$$

The same idea is used in two **different** ways in this guide:

| Module | What matters | Typical frequency |
|---|---|---|
| DC motor (through the L9110) | the **duty cycle** → average power → speed | ~1 kHz |
| Servo | the **pulse width in µs** → angle | 50 Hz (fixed) |

In MicroPython (Pico):

```python
from machine import Pin, PWM

pwm = PWM(Pin(15))
pwm.freq(50)              # frequency in Hz
pwm.duty_u16(32768)       # duty cycle: 0 = always off, 65535 = always on (32768 ≈ 50%)
pwm.duty_ns(1_500_000)    # or: set the high time directly in nanoseconds (1.5 ms here)
```

---

# 1. MG90S micro servo

## What it is

A **servo** is a small motor with a gearbox, a position sensor and a control circuit inside. You don't control its speed: you tell it **which angle to go to**, and it moves there and **holds** that position. The MG90S has **metal gears**, so it's tougher than the common plastic SG90.

## How it's controlled

It has 3 wires: **brown** (GND), **red** (power) and **orange** (signal).

The signal is a PWM of **50 Hz** (period of 20 ms). The **width of the high pulse** sets the angle:

| Pulse width | Approximate angle |
|---|---|
| ~500 µs | 0° |
| 1500 µs | 90° (center) |
| ~2400–2500 µs | 180° |

The angle is a linear function of the pulse width:

$$
t_{\text{pulse}} = t_{\min} + \left(t_{\max} - t_{\min}\right)\cdot\frac{\theta}{180°}
$$

> **Calibrate your own servo.** Different datasheets give slightly different limits (500–2400 µs, 500–2500 µs, or 1000–2000 µs). If the servo buzzes or strains at 0° or 180°, it's pushing against its mechanical stop. Reduce the range a bit. Leaving it like that draws a lot of current and can damage it.

## Code

```python
from machine import Pin, PWM

class Servo:
    """MG90S (or any hobby servo) controlled with a 50 Hz PWM signal."""

    def __init__(self, pin, min_us=500, max_us=2400):
        self.min_us = min_us   # pulse width for 0 degrees
        self.max_us = max_us   # pulse width for 180 degrees

        self.pwm = PWM(Pin(pin))
        self.pwm.freq(50)      # servos always use 50 Hz (20 ms period)

    def write_angle(self, angle):
        # Keep the angle inside the valid range
        if angle < 0:
            angle = 0
        if angle > 180:
            angle = 180

        # Linear conversion: angle -> pulse width in microseconds
        pulse_us = self.min_us + (self.max_us - self.min_us) * angle / 180

        # duty_ns expects nanoseconds
        self.pwm.duty_ns(int(pulse_us * 1000))

    def release(self):
        # Stop sending pulses: the servo stops holding its position
        self.pwm.duty_u16(0)
```

Usage example: sweep from 0° to 180° and back.

```python
import time

servo = Servo(15)

for angle in range(0, 181, 10):
    servo.write_angle(angle)
    time.sleep_ms(100)   # give the servo time to get there

for angle in range(180, -1, -10):
    servo.write_angle(angle)
    time.sleep_ms(100)

servo.release()
```

## What to use it for

- **Steering** for a car-style robot (front wheels).
- A **gate or barrier** that opens and closes (for example, together with the RFID reader from the workshop).
- A **scanner**: mount a sensor on top and sweep it to look in several directions.
- A **gripper** or a simple robotic arm joint.

## Physical level

> See [Power supply for the motor driver and the servo](#power-supply-for-the-motor-driver-and-the-servo).

---

# 2. HG7881 (L9110) dual motor driver

## What it is

The Pico's pins **cannot** power a motor directly: they give very little current, and a motor also generates voltage spikes that can destroy the pin. A **motor driver** sits in between: the Pico sends weak logic signals, and the driver switches the motor's power.

The HG7881 has **two L9110 chips**, so it controls **two DC motors** independently (motor A and motor B). Each chip is an **H-bridge**: a circuit that can apply the voltage to the motor in either polarity, so the motor can spin **in both directions**.

## How it's controlled

Each motor has two inputs, **IA** and **IB**:

| IA | IB | Motor |
|---|---|---|
| 1 | 0 | spins in one direction |
| 0 | 1 | spins in the other direction |
| 0 | 0 | stopped |
| 1 | 1 | stopped |

Which direction is "forward" depends on how the motor wires are connected. If the robot goes backwards, swap the motor wires or swap IA/IB in the code.

**Speed:** instead of a constant `1`, send a **PWM** to the active input. The duty cycle sets the average voltage the motor sees, and therefore its speed. In this guide we put a PWM on **both** inputs and keep one of them at 0%. That keeps the logic simple: "forward" = PWM on IA, "backward" = PWM on IB.

## Code

```python
from machine import Pin, PWM

class Motor:
    """One channel (A or B) of the HG7881 / L9110 driver."""

    PWM_FREQ = 1000   # Hz, a good starting point for small DC motors

    def __init__(self, pin_ia, pin_ib):
        self.ia = PWM(Pin(pin_ia))
        self.ib = PWM(Pin(pin_ib))
        self.ia.freq(self.PWM_FREQ)
        self.ib.freq(self.PWM_FREQ)
        self.stop()

    def _percent_to_duty(self, percent):
        # Keep the value between 0 and 100
        if percent < 0:
            percent = 0
        if percent > 100:
            percent = 100
        # duty_u16 goes from 0 (always off) to 65535 (always on)
        return int(percent * 65535 / 100)

    def forward(self, speed_percent):
        self.ib.duty_u16(0)
        self.ia.duty_u16(self._percent_to_duty(speed_percent))

    def backward(self, speed_percent):
        self.ia.duty_u16(0)
        self.ib.duty_u16(self._percent_to_duty(speed_percent))

    def stop(self):
        self.ia.duty_u16(0)
        self.ib.duty_u16(0)

    def set_speed(self, speed):
        """speed from -100 (full backward) to 100 (full forward)."""
        if speed > 0:
            self.forward(speed)
        elif speed < 0:
            self.backward(-speed)
        else:
            self.stop()
```

A small class for a two-wheeled robot ("differential drive"):

```python
class Robot:
    def __init__(self, left_motor, right_motor):
        self.left = left_motor
        self.right = right_motor

    def drive(self, left_speed, right_speed):
        self.left.set_speed(left_speed)
        self.right.set_speed(right_speed)

    def forward(self, speed):
        self.drive(speed, speed)

    def backward(self, speed):
        self.drive(-speed, -speed)

    def turn_left(self, speed):
        # Spin in place: wheels in opposite directions
        self.drive(-speed, speed)

    def turn_right(self, speed):
        self.drive(speed, -speed)

    def stop(self):
        self.drive(0, 0)
```

Usage example:

```python
import time

robot = Robot(Motor(2, 3), Motor(4, 5))

robot.forward(70)
time.sleep(1)
robot.turn_left(60)
time.sleep_ms(400)
robot.stop()
```

> **Dead zone:** below a certain duty cycle the motor just hums and doesn't move, because there isn't enough torque to overcome friction. Find that minimum value for your motors (for example, increase the speed 5% at a time until the wheel starts turning) and don't go below it.

## What to use it for

- Moving any robot with two DC motors (the most common case).
- Conveyor belts, fans, small pumps or anything else driven by a small DC motor.
- It can also drive one small 4-wire stepper motor (not covered here).

## Physical level

> See [Power supply for the motor driver and the servo](#power-supply-for-the-motor-driver-and-the-servo).

---

# 3. DG01D gear motors + 70 mm wheels

## What they are

The DG01D is a small DC motor with a **48:1 gearbox** (yellow plastic case). The motor inside spins fast but with little force; the gearbox lowers the speed **48 times** and multiplies the torque. That's what lets it move a robot.

Approximate specs:

| Parameter | Value |
|---|---|
| Gear ratio | 48:1 |
| Suggested voltage | 4.5 V |
| No-load speed | ~90–140 RPM at 4.5 V (the original datasheet says 90; SparkFun measured ~140) |

The **70 mm wheels** fit directly on the output shaft.

## Useful formulas

With a wheel of diameter $d$, one full turn moves the robot a distance equal to the wheel's circumference:

$$
\text{distance per turn} = \pi \cdot d = \pi \cdot 70\ \text{mm} \approx 219.9\ \text{mm}
$$

So, if the wheel spins at $n$ RPM, the robot's linear speed is:

$$
v = \frac{n \cdot \pi \cdot d}{60} \quad \left[\frac{\text{mm}}{\text{s}}\right]
$$

For example, at 100 RPM: $v = \frac{100 \cdot \pi \cdot 70}{60} \approx 366.5\ \text{mm/s}$.

## How they're controlled

They don't connect to the Pico directly: they go to the **motor outputs of the L9110** (section 2). All the control is done with the `Motor` class.

> **Two "identical" motors are never identical.** With the same PWM, one wheel will usually spin a bit faster than the other and the robot will drift to one side. You can fix this with a manual correction factor, or properly with the encoder (section 6.3).

## Physical level

> Powered through the L9110. See [Power supply for the motor driver and the servo](#power-supply-for-the-motor-driver-and-the-servo).

---

# 4. TCRT5000 reflective infrared sensor

## What it is

The TCRT5000 has two parts pointing in the same direction: an **infrared LED** (emitter) and a **phototransistor** (receiver). The LED shines IR light at the surface below, and the phototransistor measures how much of it bounces back.

- **White / light surface** → reflects a lot of IR → the receiver gets a lot of light.
- **Black / dark surface** → absorbs the IR → the receiver gets very little light.
- **Nothing in front** (or too far) → also very little light.

It works at very short range, a few millimeters up to roughly 1–2 cm.

## How it's read

The module includes an **LM393 comparator** and a **potentiometer**:

- **DO (digital output):** the comparator checks the received light against a threshold set by the potentiometer and gives 0 or 1.
- **AO (analog output), if your module has it:** the raw voltage, so you can measure "how much" light comes back.

> **Check the polarity of your module.** On most of these modules, DO is **1 over black** and **0 over white**, and the on-board LED turns on when it sees white. But it depends on the model. Test it: put the sensor over white paper and then over black tape, and print the value. Then turn the potentiometer until the change happens exactly where you want it.

## Code

```python
from machine import Pin, ADC

class LineSensor:
    """TCRT5000 module. black_level = value that DO gives over black (check yours!)."""

    def __init__(self, do_pin, ao_pin=None, black_level=1):
        self.do = Pin(do_pin, Pin.IN)
        self.black_level = black_level

        # The analog output is optional
        if ao_pin is not None:
            self.ao = ADC(Pin(ao_pin))
        else:
            self.ao = None

    def is_black(self):
        return self.do.value() == self.black_level

    def raw(self):
        # 0..65535: how much light the phototransistor is getting (as a voltage)
        if self.ao is None:
            return None
        return self.ao.read_u16()
```

Test program to calibrate it:

```python
import time

sensor = LineSensor(16, ao_pin=26)

while True:
    print("DO:", sensor.do.value(), " black?", sensor.is_black(), " AO:", sensor.raw())
    time.sleep_ms(200)
```

## What to use it for

- **Line follower**: 2 or more sensors looking at a black line on the floor (section 6.1).
- **Edge detection**: stop the robot before it falls off a table (a sudden lack of reflection).
- **Counting objects** that pass in front of it (a very short range barrier).
- **Encoder**: looking at a disk painted with black and white stripes.

## Physical level

> *To be written.*

---

# 5. Slotted infrared sensor + encoder disk

## What it is

The slotted sensor (also called a **photo-interrupter**) has an IR LED on one side of a slot and a receiver on the other side. When something blocks the slot, the light is cut.

The **encoder disk** is a plastic disk with evenly spaced holes, mounted on the motor shaft so it spins **inside the slot**. Each time a hole passes, the light goes through; each time the plastic passes, the light is blocked. The result is a train of pulses:

```
light:   ▁▁██▁▁██▁▁██▁▁██▁▁
          ↑   ↑   ↑   ↑      one pulse per hole
```

## The math

If the disk has $N$ holes (count yours; 20 is very common) and it turns together with the wheel:

- **Wheel revolutions:**
$$
\text{revolutions} = \frac{\text{pulses}}{N}
$$

- **Speed** (counting the pulses during a time window $\Delta t$ in seconds):
$$
\text{RPM} = \frac{\text{pulses}}{N} \cdot \frac{60}{\Delta t}
$$

- **Distance travelled** with a wheel of diameter $d$:
$$
\text{distance} = \frac{\text{pulses}}{N} \cdot \pi \cdot d
$$

With $N = 20$ and $d = 70$ mm, each pulse is $\frac{\pi \cdot 70}{20} \approx 11\ \text{mm}$. That's the **resolution** of your measurement.

> **Limitation:** a single sensor gives the same pulses in both directions, so it can't tell if the wheel is going forward or backward. In practice you use the direction you commanded to the motor.

## How it's read: interrupts

The pulses can be very short, and if you read the pin in a loop with `sleep()` you will miss some. The right tool is an **interrupt**: the hardware calls a function **every time** the pin changes, no matter what the rest of the program is doing.

Rules for the interrupt function (the "handler"):

- **Keep it very short**: increment a counter and return. Don't print or sleep inside it.
- When the main program reads the counter, it's safer to briefly disable interrupts so the value doesn't change while it's being read.

> **Bouncing:** with these cheap modules, a single hole can sometimes produce several edges in a row. To ignore them, the code below discards edges that come too close to the previous one (`min_pulse_us`). Pick a value much smaller than the real time between holes at top speed.

## Code

```python
from machine import Pin
import machine
import math
import time

class SpeedSensor:
    """Slotted IR sensor + encoder disk with N holes."""

    def __init__(self, pin, slots=20, wheel_diameter_mm=70, min_pulse_us=1000):
        self.slots = slots
        self.mm_per_pulse = math.pi * wheel_diameter_mm / slots
        self.min_pulse_us = min_pulse_us

        self.total_pulses = 0     # since the start (for distance)
        self.window_pulses = 0    # since the last speed measurement
        self.last_pulse_us = time.ticks_us()
        self.last_measure_ms = time.ticks_ms()

        self.pin = Pin(pin, Pin.IN)
        # Call _on_pulse on every rising edge (light goes through a hole)
        self.pin.irq(trigger=Pin.IRQ_RISING, handler=self._on_pulse)

    def _on_pulse(self, pin):
        # Interrupt handler: keep it short!
        now = time.ticks_us()
        if time.ticks_diff(now, self.last_pulse_us) >= self.min_pulse_us:
            self.total_pulses += 1
            self.window_pulses += 1
            self.last_pulse_us = now

    def _take_window_pulses(self):
        # Read and reset the counter without being interrupted in the middle
        state = machine.disable_irq()
        pulses = self.window_pulses
        self.window_pulses = 0
        machine.enable_irq(state)
        return pulses

    def rpm(self):
        """Speed since the last call to rpm()."""
        now = time.ticks_ms()
        dt_s = time.ticks_diff(now, self.last_measure_ms) / 1000
        self.last_measure_ms = now

        pulses = self._take_window_pulses()
        if dt_s <= 0:
            return 0
        return (pulses / self.slots) * 60 / dt_s

    def distance_mm(self):
        return self.total_pulses * self.mm_per_pulse

    def reset_distance(self):
        self.total_pulses = 0
```

Test program: spin the motor and print the speed every half second.

```python
import time

motor = Motor(2, 3)
encoder = SpeedSensor(17, slots=20)

motor.forward(70)
encoder.rpm()   # first call just starts the time window

for i in range(10):
    time.sleep_ms(500)
    print("RPM:", round(encoder.rpm(), 1), " distance (mm):", round(encoder.distance_mm()))

motor.stop()
```

## What to use it for

- **Measuring speed** (RPM) of a wheel or a motor.
- **Odometry:** knowing how far the robot has travelled, and moving an exact distance (section 6.2).
- **Closed-loop control:** keeping a constant speed even if the battery gets weaker or the floor changes (section 6.3).
- **Counting pulses** in general (objects on a belt, turns of a crank, etc.).

## Physical level

> *To be written.*

---

# 6. Putting it together: possible implementations

## 6.1 Line follower

**Needed:** 2 TCRT5000 sensors (left and right), L9110, 2 motors.

The robot drives over a **black line** on a white floor, with the line **between** the two sensors:

| Left sensor | Right sensor | Meaning | Action |
|---|---|---|---|
| white | white | line is centered | go forward |
| black | white | line moved to the left | turn left |
| white | black | line moved to the right | turn right |
| black | black | crossing / end of line | stop (or your choice) |

```python
import time

robot = Robot(Motor(2, 3), Motor(4, 5))
left_sensor = LineSensor(16)
right_sensor = LineSensor(18)   # second sensor

BASE_SPEED = 60
TURN_SPEED = 50

while True:
    left_black = left_sensor.is_black()
    right_black = right_sensor.is_black()

    if not left_black and not right_black:
        robot.forward(BASE_SPEED)
    elif left_black and not right_black:
        robot.turn_left(TURN_SPEED)
    elif not left_black and right_black:
        robot.turn_right(TURN_SPEED)
    else:
        robot.stop()

    time.sleep_ms(5)
```

**Ideas to improve it:** use 3–5 sensors, turn more gently (slow down one wheel instead of reversing it), or use the analog outputs and a proportional controller.

## 6.2 Move an exact distance

**Needed:** motors + L9110 + encoder.

Instead of "go forward for 1 second" (which depends on the battery and the floor), go forward **until the encoder says you've covered X mm**.

```python
import time

def drive_distance(robot, encoder, distance_mm, speed=60):
    encoder.reset_distance()
    robot.forward(speed)

    while encoder.distance_mm() < distance_mm:
        time.sleep_ms(5)

    robot.stop()

robot = Robot(Motor(2, 3), Motor(4, 5))
encoder = SpeedSensor(17, slots=20)

drive_distance(robot, encoder, 500)   # half a meter
```

> The robot will go slightly past the target because it doesn't stop instantly. To improve it, slow down when you're close to the target.

## 6.3 Constant speed control (closed loop)

**Needed:** motor + L9110 + encoder.

Without feedback, the same PWM gives a different speed depending on the battery or the load. With the encoder you can **measure** the speed and **correct** the PWM. This is a **proportional + integral (PI)** controller:

$$
e = \text{RPM}_{\text{target}} - \text{RPM}_{\text{measured}}
$$

$$
\text{PWM} = K_p \cdot e + K_i \cdot \sum e \cdot \Delta t
$$

```python
import time

motor = Motor(2, 3)
encoder = SpeedSensor(17, slots=20)

TARGET_RPM = 80
KP = 0.5        # tune these two values experimentally
KI = 1.0
DT_MS = 100     # control period

integral = 0
encoder.rpm()   # start the first time window

while True:
    time.sleep_ms(DT_MS)

    measured = encoder.rpm()
    error = TARGET_RPM - measured
    integral += error * (DT_MS / 1000)

    pwm = KP * error + KI * integral

    # The motor class only accepts 0..100 when going forward
    if pwm > 100:
        pwm = 100
    if pwm < 0:
        pwm = 0

    motor.forward(pwm)
    print("target:", TARGET_RPM, " measured:", round(measured, 1), " pwm:", round(pwm, 1))
```

**Extension:** use one encoder per wheel and two controllers to make **both wheels spin at the same speed**, so the robot drives straight.

## 6.4 Control from C# over serial (like the workshop)

The same design as the sensors workshop: the Pico waits for **text commands** over USB serial and answers. The C# program on the PC decides what to do.

Example protocol (one command per line):

| Command | Response | Meaning |
|---|---|---|
| `DRIVE <left> <right>` | `OK` | motor speeds, -100..100 |
| `STOP` | `OK` | stop both motors |
| `SERVO <angle>` | `OK` | move the servo |
| `LINE` | `0` or `1` | 1 if the sensor is over black |
| `RPM` | number | measured speed |

**Pico side (MicroPython):**

```python
import sys

robot = Robot(Motor(2, 3), Motor(4, 5))
servo = Servo(15)
line_sensor = LineSensor(16)
encoder = SpeedSensor(17, slots=20)

while True:
    # Wait for one line from the PC (USB serial)
    line = sys.stdin.readline().strip()
    if line == "":
        continue

    parts = line.split()
    command = parts[0].upper()

    if command == "DRIVE" and len(parts) == 3:
        robot.drive(int(parts[1]), int(parts[2]))
        print("OK")
    elif command == "STOP":
        robot.stop()
        print("OK")
    elif command == "SERVO" and len(parts) == 2:
        servo.write_angle(int(parts[1]))
        print("OK")
    elif command == "LINE":
        print(1 if line_sensor.is_black() else 0)
    elif command == "RPM":
        print(round(encoder.rpm(), 1))
    else:
        print("ERROR")
```

**PC side (C#):**

```csharp
using System;
using System.IO.Ports;

class Program {
    static void Main() {
        // Change the port to the one your Pico uses (Device Manager on Windows)
        SerialPort port = new SerialPort("COM5", 115200);
        port.NewLine = "\n";
        port.ReadTimeout = 2000;
        port.Open();

        Console.WriteLine(SendCommand(port, "SERVO 90"));
        Console.WriteLine(SendCommand(port, "DRIVE 60 60"));
        Console.WriteLine("Over black? " + SendCommand(port, "LINE"));
        Console.WriteLine(SendCommand(port, "STOP"));

        port.Close();
    }

    // Sends one command and waits for the answer line
    static string SendCommand(SerialPort port, string command) {
        port.WriteLine(command);
        return port.ReadLine().Trim();
    }
}
```

> Just like in the workshop, this maps nicely to OOP in C#: an interface for sensors (`ISensor`), another one for actuators (`IActuator`), and classes like `LineSensor`, `SpeedSensor`, `Servo` and `DriveMotors` that each send their own commands.

---

## To do in future versions (ideas)

- Wireless communication: the Pico W's built-in Wi-Fi (and Bluetooth) instead of the USB cable.
- Other communication modules similar to RFID (for example NFC, or IR remote receivers).
- More sensors: ultrasonic distance (HC-SR04), IMU (accelerometer/gyroscope).
- Stepper motors with the same L9110 driver.

## References
- dual motor driver with L9110 implementation: <https://crcibernetica.com/hg7881-l9110-dual-motor-driver/>
- MG90S datasheet: <https://www.tinytronics.nl/product_files/000263_Data_Sheet_of_MG90S_Analog_Servo_Motor.pdf>
- L9110 pinout and truth table: <https://components101.com/ics/l9110-bi-directional-motor-driver>
- DG01D motor (SparkFun): <https://www.sparkfun.com/products/13302>
- TCRT5000 line tracking module: <https://docs.sunfounder.com/projects/sf-components/en/latest/component_track_module.html>
- Speed sensor + encoder disk: <https://docs.sunfounder.com/projects/pico-4wd-v2/en/latest/module/speed_intro.html>
- MicroPython for RP2 (PWM, ADC, interrupts): <https://docs.micropython.org/en/latest/rp2/quickref.html>
