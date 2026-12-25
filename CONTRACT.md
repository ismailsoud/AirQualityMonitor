# Message contract

Change this file only if both students agree.

Topics, with `<id>` a random string such as `aq-7f3k`:

| Topic | Direction | Content |
|---|---|---|
| `<id>/telemetry` | ESP32 → PC, every 5 s | measurements |
| `<id>/status` | ESP32 → PC, retained | `online` / `offline` (MQTT last will) |
| `<id>/cmd` | PC → ESP32 | commands |

Telemetry:

```json
{"v":1,"seq":12,"uptime_s":360,"temp_c":23.4,"hum_pct":48.2,
 "co2_ppm":850,"raw_adc":1432,"level":"orange","window_deg":45,
 "mode":"auto","warming":false,"valid":true}
```

Commands:

```json
{"mode":"auto"}
{"mode":"manual","window_deg":90}
{"preopen":true,"duration_s":300}
```

| Level | CO2 (ppm) | LED | Window |
|---|---|---|---|
| good | below 800 | green | 0° |
| orange | 800 to 1200 | orange | 45° |
| bad | above 1200 | red, plus alert | 90° |

Use a 50 ppm margin before going back down a level, so the window does not oscillate. The PC adds the date and time when it receives a message.

