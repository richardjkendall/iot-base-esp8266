# iot-base-esp8266

The original base sketch for ESP8266 (ESP-01) devices managed by
[iot-hub](https://github.com/richardjkendall/iot-hub). It gets its MQTT details
from the hub, keeps itself up to date over the air, and drives a momentary
relay (e.g. a gate opener).

> For new devices, start with [iot-base](https://github.com/richardjkendall/iot-base)
> instead: it sets Wi-Fi up through a portal rather than compiling credentials
> into the firmware. This sketch is kept for the devices still running it.

## Setup

Wi-Fi and the hub address are compiled in. They are **blank in this repo** –
fill them in locally before building, and never commit them:

```cpp
const char* wifiSsid     = "";   // your Wi-Fi network
const char* wifiPassword = "";   // its password
const char* apiEndpoint  = "";   // hub as host:port, e.g. "192.168.1.10:80"
```

To stop git picking the edited file up by accident:

```sh
git update-index --skip-worktree base.ino     # undo with --no-skip-worktree
```

Build with the Arduino IDE or `arduino-cli` for a Generic ESP8266 module, with
ArduinoJson and PubSubClient installed.

## Boot sequence

1. Connect to Wi-Fi (20 s timeout; retried from the main loop).
2. `GET http://<apiEndpoint>/update` – if the hub has a different image assigned
   to this MAC, download it, flash it and reboot.
3. `GET http://<apiEndpoint>/` with header `x-client-mac: <MAC>` (dash form) to
   fetch the device's config: `broker.host`, `broker.port`, `broker.clientname`,
   optional `broker.username`/`broker.password`, and `topicprefix`.
4. Connect to MQTT and subscribe to `<topicprefix>/reset` and
   `<topicprefix>/state`.

## MQTT

| Topic | Direction | Behaviour |
|---|---|---|
| `<prefix>/state` | → device | `closed` pulls GPIO2 low for ~3 s (relay closed), then releases it |
| `<prefix>/state` | device → | Publishes `open` (retained) when the relay releases |
| `<prefix>/reset` | → device | Any message restarts the device. Never publish it retained |
| `<prefix>/status` | device → | Every 5 s, retained JSON: `code` (running image MD5), `fh` (free heap), `uptime` (ms) |

## Pins

| Pin | Use |
|---|---|
| GPIO2 | Relay, active low (idles high) |
| GPIO0 | Status LED, active low: on while connected to MQTT |

Both pins must be high at boot, which suits active-low wiring.

## Serial

Logs at 115200 baud as `$INFO,module,message`, `$DEBUG,...` and `$ERROR,...`.

## License

MIT – see [LICENSE](LICENSE).
