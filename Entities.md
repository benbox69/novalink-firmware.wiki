🇫🇷 [Version française](Entités)

The `novalink` platforms. See also [Configuration](Configuration) and [Protection](Protection).

[Sensor](#sensor) · [Binary sensor](#binary-sensor) · [Text sensor](#text-sensor) · [Number](#number) · [Switch](#switch) · [Button](#button) · [`novalink.write` action](#novalinkwrite-action)

## Sensor

```yaml
sensor:
  - platform: novalink
    room_temperature:
      name: "Room temperature"
    fumes_temperature:
      name: "Fumes temperature"
```

Add at least one key. Each key takes the usual [sensor options](https://esphome.io/components/sensor/). Except
`eeprom_writes`, each one also takes `memory_location`, `memory_address` and `update_interval` (default `10s`).

| Key | Unit | Value | `generic` | `x100_evo` |
|---|---|---|---|---|
| `room_temperature` | °C | raw ÷ 2 | yes | yes |
| `fumes_temperature` | °C | raw | yes | yes |
| `stove_power` | | raw | yes | yes |
| `state_code` | | stove state number | yes | yes |
| `fumes_fan_raw` | | raw | yes | yes |
| `fumes_fan_speed` | rpm | raw × 10 + `rpm_offset`; 0 stays 0 | yes | no |
| `thermostat_setpoint` | °C | raw (read only) | yes | yes |
| `power_level` | | raw (read only) | yes | yes |
| `water_temperature` | °C | raw ÷ 2 | yes | no |
| `water_pressure` | bar | raw ÷ 10 | yes | no |
| `brazier_cleaning` | min | time before the next brazier cleaning | no | yes |
| `alarm_code` | | raw alarm register | no | yes |
| `eeprom_writes` | | EEPROM writes sent since the board started | yes | yes |

"no" means that the board has no known address: you must give one. `l023` has addresses for `room_temperature`, `fumes_temperature` (RAM 0x3E), `stove_power`, `state_code`, `fumes_fan_raw`, `fumes_fan_speed` (use `rpm_offset: 250`), `thermostat_setpoint`, `power_level`, `brazier_cleaning` and `alarm_code`, and for the `stove_state` text. Not the other keys.

- `rpm_offset` (only `fumes_fan_speed`): `0` to `255`, default `0`.
- A state code above 10 is usually a communication glitch. It is shown only when read twice in a row.

### Custom sensors

Read any address. `memory_location` and `memory_address` are required. The value is the raw byte; use ESPHome
[filters](https://esphome.io/components/sensor/#sensor-filters) to convert it.

```yaml
sensor:
  - platform: novalink
    custom:
      - name: "Fumes fan target"
        memory_location: ram
        memory_address: 0x36
        update_interval: 30s
```

## Binary sensor

```yaml
binary_sensor:
  - platform: novalink
    link:
      name: "Stove link"
    alarm:
      name: "Stove alarm"
```

Add at least one key. Each key takes the usual [binary sensor options](https://esphome.io/components/binary_sensor/).

| Key | On means | Other options |
|---|---|---|
| `link` | The stove answers. | none |
| `novalink` | The Home Assistant integration sends its heartbeat. | none |
| `alarm` | The stove state is 8, 9 or 10. | `memory_location`, `memory_address`, `update_interval` (`10s`) |

## Text sensor

```yaml
text_sensor:
  - platform: novalink
    stove_state:
      name: "Stove state"
    last_protection:
      name: "Last protection"
```

Add at least one key. Each key takes the usual [text sensor options](https://esphome.io/components/text_sensor/).

| Key | Content | `generic` | `x100_evo` |
|---|---|---|---|
| `stove_state` | The state in words | yes | yes |
| `alarm` | `None`, `Fumes probe`, `Out of pellets`, or `Code 0x..` for an unknown code | no | yes |
| `display_text` | The text on the stove screen | no | yes |
| `last_protection` | What the protection did last, `None` when all is normal | yes | yes |

`stove_state`, `alarm` and `display_text` take `memory_location`, `memory_address` and `update_interval` (`10s`,
but `30s` for `display_text`).

**State texts:** `Off`, `Start`, `Pellets loading`, `Ignition`, `Working`, `Brazier cleaning`, `Final cleaning`,
`Standby`, `No pellets alarm` (8), `No ignition alarm` (9), `Undefined alarm`, `Unknown (N)`. With `x100_evo`, codes 8
and 9 both show `Alarm`: on this stove they do not tell the cause. To translate the texts, use the `map`
[filter](https://esphome.io/components/text_sensor/#text-sensor-filters).

**Display text:** the stove shows several messages in turn. The component reads the screen for a while, and joins the
messages with ` / `. The option `window` (default `5s`) is how long it reads. With the `stove_state` text sensor, the
display is also read each time the state changes.

**Last protection:** `Stopped: maximum temperature`, `Stopped: NovaLink lost`, `Stopped: NovaLink and probe lost` or
`Fallback setpoint: NovaLink lost`. It is published when it happens.
It shows `None` at boot, and goes back to `None` once everything is normal again (checked every 15 seconds): the stove
probe is known and under the maximum temperature, and, when the board watches the integration (armed, and
`protection_without_novalink` on), the integration reports again. The event stays in the log and in the Home Assistant
history.

When the stove no longer answers, `stove_state`, `alarm` and `display_text` show `unknown`. Sensors and numbers become
unknown too.

## Number

```yaml
number:
  - platform: novalink
    thermostat_setpoint:
      name: "Thermostat setpoint"
    power_level:
      name: "Power level"
```

Add at least one key. Each key takes the usual [number options](https://esphome.io/components/number/).

### Stove settings

These **write to the EEPROM** of the stove, see [EEPROM writes](Configuration#eeprom-writes).

| Option | `thermostat_setpoint` | `power_level` |
|---|---|---|
| `min_value` | `6` | `1` |
| `max_value` | `40` | `5` |
| `offset` (stored value = shown value + offset) | `0` | `0` |
| `memory_location`, `memory_address` | from the board | from the board |
| `update_interval` | `10s` | `10s` |
| `mirror` | | none |

- `min_value`, `max_value` and `offset` are whole numbers from `0` to `255`. `max_value` must be greater than
  `min_value`. The step is 1.
- If the value read on the stove is outside `min_value` and `max_value`, the board does not write. The address may mean
  something else on your stove.
- `mirror` (only `power_level`): some boards apply the level only when a second address gets it too. After a successful
  write, the same value is copied there. Options: `memory_address` (required), `memory_location` (`ram` by default,
  or `eeprom`).

### Heartbeat

`novalink_heartbeat` is for the Home Assistant integration: each value set on it is a heartbeat. Range -20 to 60,
step 0.1. The value itself is not used by the protection. It does not write to the stove.
**The first heartbeat arms rule 2 for good**, see [Protection](Protection).

### Protection numbers

They change the protection from Home Assistant. The start value is the one of `protection:`. A changed value is kept in
flash.

| Key | Range | Step | Only with |
|---|---|---|---|
| `maximum_temperature` | 24 to 38 °C | 0.5 | |
| `fallback_setpoint` | 6 to 30 °C | 1 | `fallback: setpoint` |
| `stop_without_novalink` | 18 to 32 °C | 0.5 | `fallback: stop` |

The heartbeat and the protection numbers use `mode: box` by default (`mode` accepts the usual ESPHome values).

### Custom numbers (free writes)

They need `allow_custom_writes: true`. **Read [Free writes](Free-writes) first.**

| Option | Default | Description |
|---|---|---|
| `memory_location` | required | `ram` or `eeprom` |
| `memory_address` | required | address |
| `min_value`, `max_value` | required | limits of the shown value |
| `step` | `1` | |
| `offset` | `0` | `0` to `255` |
| `multiply` | `1` | greater than 0 |
| `update_interval` | `10s` | |

Shown value = (raw − `offset`) × `multiply`.

## Switch

```yaml
switch:
  - platform: novalink
    stove:
      name: "Stove on/off"
    protection_without_novalink:
      name: "Protection without NovaLink"
```

Add at least one key. Each key takes the usual [switch options](https://esphome.io/components/switch/), except
`inverted`.

### `stove`

> ⚠️ This switch lights a real fire. Test it only while you are next to the stove.

- The switch shows what the stove reports, not what you asked. It is on in states 1 to 5 and 7.
- A start is sent only when the stove is off (state 0). A stop is sent only in states 1 to 5 and 7. In other states,
  nothing is sent.
- The board never writes it at startup, and does not restore it.

| Option | Default | Description |
|---|---|---|
| `value_on` | `0x01` | value written to start. With `board: l023` and no `value_on`, the start is `0x55` written to RAM `0xE8`, as the official Wi-Fi module does. The check on the stove state (off only) stays. |
| `value_off` | `0x06` | value written to stop, also used by the protection |
| `memory_location`, `memory_address` | from the board | address of the stove state |
| `update_interval` | `10s` | |

Without this switch, the protection stops the stove with `0x06`.

### `protection_without_novalink`

Turns rule 2 of the [protection](Protection) on or off. It does not touch the maximum temperature. On by default; the
board remembers your choice (`restore_mode: RESTORE_DEFAULT_ON`). It does not write to the stove.

When the stove does not answer, the stove switch keeps its last state: check the `link` binary sensor.

### Custom switches (free writes)

They need `allow_custom_writes: true`. Required: `name`, `memory_location` (`ram` or `eeprom`), `memory_address`,
`value_on`, `value_off`. Optional: `update_interval` (`10s`). The switch is on when the address holds `value_on`.
Never restored at startup.

## Button

```yaml
button:
  - platform: novalink
    memory_dump:
      name: "Memory dump"
```

Add at least one key. Each key takes the usual [button options](https://esphome.io/components/button/).

- `memory_dump`: reads the whole RAM and EEPROM of the stove and prints them in the log. It writes nothing.
  `0x80` and `0xA0` are shown as `--`.
- `acknowledge_alarm`: acknowledges an alarm of the stove, see [below](#acknowledge_alarm).
- `custom`: a list of free write buttons. Needs `allow_custom_writes: true`. Required: `name`, `memory_location`
  (`ram` or `eeprom`), `memory_address`, `value` (`0x00` to `0xFF`). The value is sent once and not read back.

### `acknowledge_alarm`

```yaml
button:
  - platform: novalink
    acknowledge_alarm:
      name: "Acknowledge alarm"
```

It acts **only while the stove is in alarm** (states 8, 9 and 10). The board checks the state again just before the
write. It then writes the off value (`value_off` of the `stove` switch, `0x06` by default) to the stove state address.
The value is not read back. Outside an alarm, nothing is written and a warning goes to the log.

It does not need `allow_custom_writes`. ESPHome refuses it with `read_only: true`.

> 🚧 On the X100 EVO, this same write acknowledged an alarm (state 9, failed ignition) on 30 November 2026: the state
> went to 0. It was sent with a custom button: the `acknowledge_alarm` button itself has **not** been tried on a real
> stove yet. Not tested with `board: generic`.

## `novalink.write` action

One free write from an automation. Needs `allow_custom_writes: true`. The value is not read back.

```yaml
on_...:
  then:
    - novalink.write:
        location: ram     # ram or eeprom
        address: 0x41
        value: 7          # 0 to 255, or a lambda
```

Add `id:` only if you have given one to `novalink:` and need to name it.
