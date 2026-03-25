# Adaptive Traffic Light System

An Arduino + Python prototype that adjusts traffic light timing based on live vehicle counts, detects speeding, and logs traffic data to SQLite.

## Features

- 4-road intersection control (`A`, `B`, `C`, `D`)
- Dynamic green-light allocation based on vehicle share per road
- Fallback fixed green duration when traffic is low
- Ultrasonic-based speed estimation per road
- Overspeed buzzer alert
- Serial log streaming from Arduino
- Python logger that stores speed and count events in SQLite

## Project Structure

- `Code/Code.ino`: Main adaptive traffic light controller
- `traffic_logger.py`: Serial-to-SQLite logger script
- `traffic_data.db`: SQLite database created/used by logger
- `Archive/speedGunTester/speedGunTester.ino`: Earlier speed sensor test sketch

## How It Works

### 1. Vehicle Counting

Each road has one ultrasonic pair for count detection. When an object crosses the detection threshold, the counter for that road increments.

### 2. Adaptive Signal Timing

The controller cycles through roads with states:

- `PRE_GREEN_YELLOW`
- `GREEN`
- `PRE_RED_YELLOW`

Green time logic:

- If total vehicles across all roads is below threshold (`TRAFFIC_THRESHOLD = 6`), use fixed green time (`FIXED_GREEN_TIME = 10s`).
- Otherwise, allocate green by road share of total vehicles:
  - `greenDuration = (roadCount / totalCount) * MAX_CYCLE_TIME`
  - bounded by `MIN_GREEN_TIME = 10s`

### 3. Speed Detection

Each road has two ultrasonic checkpoints. Time difference between detections is used to estimate speed and classify status:

- `OK` if speed <= `SPEED_LIMIT` (100 km/h)
- `OVER` if speed > `SPEED_LIMIT`

When `OVER` is detected, buzzer on pin `52` is activated briefly.

### 4. Logging Pipeline

Arduino emits serial log lines like:

- `LOG,<timestamp_ms>,<road>,SPEED,<speed>,<OK|OVER>`
- `LOG,<timestamp_ms>,<road>,COUNT,<count>`

`traffic_logger.py` listens on serial, parses these lines, and writes to SQLite.

## Hardware/Pin Mapping (from `Code.ino`)

Road A:

- Count sensor: `TRIG 6`, `ECHO 7`
- Speed sensor 1: `TRIG 40`, `ECHO 41`
- Speed sensor 2: `TRIG 42`, `ECHO 43`
- LEDs: `R 28`, `Y 29`, `G 30`

Road B:

- Count sensor: `TRIG 8`, `ECHO 9`
- Speed sensor 1: `TRIG 44`, `ECHO 45`
- Speed sensor 2: `TRIG 46`, `ECHO 47`
- LEDs: `R 31`, `Y 32`, `G 33`

Road C:

- Count sensor: `TRIG 10`, `ECHO 11`
- Speed sensor 1: `TRIG 48`, `ECHO 49`
- Speed sensor 2: `TRIG 50`, `ECHO 51`
- LEDs: `R 34`, `Y 35`, `G 36`

Road D:

- Count sensor: `TRIG 26`, `ECHO 27`
- Speed sensor 1: `TRIG 22`, `ECHO 23`
- Speed sensor 2: `TRIG 24`, `ECHO 25`
- LEDs: `R 37`, `Y 38`, `G 39`

Other:

- Buzzer: pin `52`

## Software Requirements

- Arduino IDE (or PlatformIO) for uploading `Code/Code.ino`
- Python 3.8+
- Python package:
  - `pyserial`

Install dependency:

```bash
pip install pyserial
```

## Setup and Run

### 1. Upload Firmware

1. Open `Code/Code.ino` in Arduino IDE.
2. Select board and COM port.
3. Upload sketch.

### 2. Configure Logger

In `traffic_logger.py`, set:

- `SERIAL_PORT` (default is `COM3`)
- `BAUD_RATE` (default is `9600`)

### 3. Start Logging

Run:

```bash
python traffic_logger.py
```

You should see messages such as:

- `SPEED Logged: B | 42.31 km/h | OK`
- `COUNT Logged: Road A | Vehicles: 7`

## Database Schema

### `vehicle_log`

- `id` (INTEGER, PK)
- `timestamp_ms` (INTEGER)
- `road` (TEXT)
- `speed` (REAL)
- `status` (TEXT)
- `log_time` (TEXT)

### `junction_log`

- `id` (INTEGER, PK)
- `road` (TEXT)
- `count` (INTEGER)
- `log_time` (TEXT)

## Notes

- The logger commits each insert immediately for simplicity and resilience.
- If serial connection fails, verify COM port and board connection.
- `Archive/speedGunTester/` is a standalone test sketch for calibrating speed sensors.

## Future Improvements

- Add config file for serial/database settings
- Add visualization dashboard from `traffic_data.db`
- Add unit tests for parser logic in `traffic_logger.py`
- Improve speed calibration and sensor noise filtering
