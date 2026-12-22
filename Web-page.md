🇫🇷 [Version française](Page-web)

The board can serve a stove page, with the web server of ESPHome.

> 🚧 An earlier version of the page runs on a NovaLink V1.1 board and works, according to its user; which buttons were
> tried is not known. The present design has only been checked against a fake stove.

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

French or English, from the browser. Light or dark theme follows the device; a computer shows two columns. It shows a
drawing of the stove, a sentence about its state, and:

- one button: switch on, switch off or acknowledge the alarm;
- the wanted temperature: choose it with − and +, then press **Save**. There is one EEPROM write per save, not one per
  degree;
- the power level, P1 to P5.

Switching on or off, acknowledging and changing the power level ask Yes/No. Saving the temperature does not.

In alarm, the page says what to do. On the X100 EVO it reads the cause from the alarm register (sensor `alarm_code`): out
of pellets or fumes probe.

A control appears only if its entity is in your configuration: the `stove` switch, the `acknowledge_alarm` button, the
`thermostat_setpoint` and `power_level` numbers. Actions go through the same entities and guards as Home Assistant
([EEPROM limits](Configuration#eeprom-writes), `read_only`, state checks).

## Advanced view

Open it with the icon at the top right (two sliders); a cross goes back to the stove. It shows the link, the protection state, the EEPROM writes, a chart
of the last 6 hours (fumes and room) with a temperature scale, the live log, and a memory table with a RAM and an EEPROM
tab. "Known addresses only" is ticked at first: untick it to see all 256 values. The button "Read everything again" does a
[memory dump](Entities#button), after a Yes/No question.

### Download the memory (CSV)

In the "Stove memory" card, **Download (CSV)** saves the RAM and EEPROM values to a file
`novalink_<board>_<date>_<time>.csv`. The file is made in your browser from the last values read: nothing is sent to the
stove.

For the whole memory, press **Read everything again** first and wait about a minute. The card says how many of the 508
readable addresses were read.

Columns: `zone,address_hex,address_dec,value_dec,value_hex,meaning`. The file always has 512 rows. A value is empty when
the address has not been read since the board started, and always for `0x80` and `0xA0`, which are never read.
