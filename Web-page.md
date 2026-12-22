🇫🇷 [Version française](Page-web)

The board can serve a stove page, with the web server of ESPHome. **Not tried on a real board yet**: it was checked
against a fake board on a computer only.

## Turn it on

It needs an **ESP32**, and `web_server:`. Add `auth:` to ask for a login.

```yaml
web_server:
  version: 3
  auth:
    username: admin
    password: !secret novalink_web_password

novalink:
  port: navel_inside
  board: x100_evo
  web_page: true
```

The page is at `http://<board name>.local/novalink`. ESPHome refuses the configuration without `web_server:` or on
another chip than an ESP32.

> ⚠️ Without `auth:`, anyone on your network can use the buttons. Keep the board off the internet.

## Simple view

French or English, from the browser. It shows a drawing of the stove, a sentence about its state, and:

- one button: switch on, switch off or acknowledge the alarm, with a Yes/No confirmation;
- the setpoint, with − and +;
- the power level, P1 to P5.

A control appears only if its entity is in your configuration: the `stove` switch, the `acknowledge_alarm` button, the
`thermostat_setpoint` and `power_level` numbers. Actions go through the same entities and guards as Home Assistant
([EEPROM limits](Configuration#eeprom-writes), `read_only`, state checks).

## Pro view

Add `?pro`: `http://<board name>.local/novalink?pro`. It shows the link, the protection state, the EEPROM writes, a chart
of the last 6 hours (fumes and room), the live log, and a table of the 256 RAM and 256 EEPROM values with the known
addresses of the board. The button "Read everything again" does a [memory dump](Entities#button).
