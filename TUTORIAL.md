# How the code works

There are two sketches in this repo:

- `Motor_Test_Code/` — a quick standalone test to check motor wiring before anything else is added.
- `Fire_Fighter_WhatsApp_Alert/` — the full robot: flame-detecting firefighter with a water pump and a WhatsApp alert.

## Hardware pins (ESP32)
| Role | Pin |
|---|---|
| Motor A direction (IN1/IN2) | 27 / 26 |
| Motor B direction (IN3/IN4) | 25 / 33 |
| Motor A / B speed (PWM, ENA/ENB) | 14 / 32 |
| Water pump relay | 12 |
| Spray servo | 13 |
| Flame sensors (analog, Left/Middle/Right) | 34 / 39 / 35 |
| On-board LED (alarm indicator) | 2 |

## `Motor_Test_Code.ino`
Just drives both motors forward for 3 seconds, then stops for 2 seconds, in a loop — use this first to confirm the motor driver wiring (IN1–IN4, ENA/ENB) is correct before flashing the full robot code.

## `Fire_Fighter_WhatsApp_Alert.ino`

**Setup**
1. Configures all the motor, pump, LED and sensor pins, and centers the spray servo at 90°.
2. Connects to WiFi using the `ssid`/`password` constants.
3. Sends one WhatsApp message ("Firefighter Robot is now Online!") through the CallMeBot API as soon as it connects, so you know the robot booted successfully.

**Main loop — fire detection**
Each flame sensor returns a lower analog value the closer/stronger the flame it sees. Every loop, all three sensors (`FlameLeft`, `FlameMiddle`, `FlameRight`) are read, and if *any* one of them drops below `fireThreshold` (500), `fireDetected` is set `true` and `firefightMode()` runs. Otherwise the robot stops, turns the pump/LED off, and re-centers the servo.

**`firefightMode()` — how it decides which way to move**
It looks at *which combination* of the three sensors sees fire and steers toward it:
- Fire on **middle only** → drive straight forward.
- Fire on **middle + right** → back up slightly, then turn slightly right.
- Fire on **middle + left** → back up slightly, then turn slightly left.
- Fire on **left only** → back up, then make a full left turn.
- Fire on **right only** → back up, then make a full right turn.

After moving into position it turns the on-board LED on as a visual alarm, sends **one** WhatsApp alert (the `messageSent` flag stops it spamming every loop), turns the pump relay on, and sweeps the servo back and forth (45°→135°→90°) to spray water across the flame. `reset()` then backs the robot away and turns the pump/LED back off.

**Motor control functions**
`moveForward/moveBackward/turnLeft/turnRight` set the four `IN` pins to the right HIGH/LOW combination for that direction and write `motorSpeed` (0–255) to both PWM enable pins. `slightLeft/slightRight` do the same but slow one side down to about 60% speed for a gentler turn instead of a full spin. `stopMoving` sets all four `IN` pins LOW and both PWM pins to 0.

**`sendAlert(message)` — the WhatsApp part**
Builds a URL to the free [CallMeBot](https://www.callmebot.com/) WhatsApp API: `https://api.callmebot.com/whatsapp.php?phone=...&apikey=...&text=...` (the message text is URL-encoded so spaces/emoji survive), then does an HTTP POST to it. A `200` response means CallMeBot queued the WhatsApp message.

## Before you upload
At the top of `Fire_Fighter_WhatsApp_Alert.ino`, replace:
- `YOUR_WIFI_NAME` / `YOUR_WIFI_PASSWORD` — your WiFi credentials.
- `phoneNumber` — the WhatsApp number to alert (with country code).
- `YOUR_CALLMEBOT_API_KEY` — get this by messaging the CallMeBot bot on WhatsApp once, as instructed on callmebot.com.

You will also need the `ESP32Servo`, `WiFi`, `HTTPClient` and `UrlEncode` libraries installed in the Arduino IDE.
