🇫🇷 [Version française](Démarrage-rapide)

You need ESPHome **2026.10.0** or newer.

1. [Wire your board](Wiring).
2. Copy one example:

   | Example | For |
   |---|---|
   | [examples/esp32-read-only.yaml](https://github.com/benbox69/novalink-firmware/blob/main/examples/esp32-read-only.yaml) | Any ESP32 with your own interface. It only reads: **start here** with a new stove. Set the pins to match your interface. |
   | [examples/novalink-board.yaml](https://github.com/benbox69/novalink-firmware/blob/main/examples/novalink-board.yaml) | The NovaLink board on an X100 EVO, with everything: controls, protection, TERM relay, pellet level sensor. |

3. Next to it, create a file `secrets.yaml` with your own values for each `!secret` name used in the example. API keys
   must be [ESPHome encryption keys](https://esphome.io/components/api/).
4. Install, for example with the NovaLink board:

   ```bash
   esphome run novalink-board.yaml
   ```

About the NovaLink example:

- No pellet level sensor? Remove the `vl53l0x` sensor and the `i2c:` block.
- Not an X100 EVO? Do not use it as it is. Start with the read-only example. With `board: generic`, `brazier_cleaning`,
  `alarm_code`, `alarm` (text) and `display_text` have no known address: remove them.

## Already have an ESPHome configuration?

Add these blocks. This version only reads.

```yaml
external_components:
  - source: github://benbox69/novalink-firmware
    components: [novalink]

uart:
  tx_pin: GPIO5        # NovaLink board pins
  rx_pin: GPIO20
  baud_rate: 19200

novalink:
  port: navel_inside
  board: x100_evo      # another stove: generic
  read_only: true
  protection:
    enabled: false     # the protection needs writes

sensor:
  - platform: novalink
    room_temperature:
      name: "Room temperature"

text_sensor:
  - platform: novalink
    stove_state:
      name: "Stove state"

binary_sensor:
  - platform: novalink
    link:
      name: "Stove link"
```

To allow writes, remove `read_only` and `protection:`, and add the setpoint number (the protection needs it):

```yaml
number:
  - platform: novalink
    thermostat_setpoint:
      name: "Thermostat setpoint"
```


## Next

See [Configuration](Configuration), [Entities](Entities) and [Protection](Protection).
