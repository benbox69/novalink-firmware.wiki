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

## Main view

French or English, from the browser. Light or dark theme follows the device; a computer shows two columns. The stove
stands in a room, the big number is the room temperature, and a sentence says what the stove is doing.

- **Main button:** switch on, switch off or acknowledge the alarm, with a Yes/No question.
- **Wanted temperature:** a slider with − and + at its ends, and a mark at the room temperature. Then **Save** (for
  example "Save 22°") or **Undo**. Nothing is sent before "Save": one EEPROM write per save.
- **Power:** five steps of growing height. Press one, then answer Yes/No.

In alarm, the page says what to do. On the X100 EVO it reads the cause from the alarm register (sensor `alarm_code`): out
of pellets or fumes probe.

A control appears only if its entity is in your configuration: the `stove` switch, the `acknowledge_alarm` button, the
`thermostat_setpoint` and `power_level` numbers. Actions go through the same entities and guards as Home Assistant
([EEPROM limits](Configuration#eeprom-writes), `read_only`, state checks).

## Advanced view

Open it with the icon at the top right (two sliders); a cross goes back to the stove. It shows the main values, then four
tabs:

| Tab | Content |
|---|---|
| Chart | Fumes and room temperature over the last 6 hours |
| Memory | The stove memory, see below |
| Log | The live log of the board |
| Board | Link with the stove, protection, last protection, alarm code, EEPROM writes, uptime, board and port |

### Memory

A grid of 16 × 16 cells, for the RAM or the EEPROM:

- **coloured:** the meaning is known;
- **amber outline:** changed since the page was opened;
- **red:** never write this address.

Press a cell to see its value, its earlier value and its meaning. **Read everything again** does a
[memory dump](Entities#button), after a Yes/No question.

### Download the memory (CSV)

In the Memory tab, **Download (CSV)** saves the RAM and EEPROM values to a file `novalink_<board>_<date>_<time>.csv`. The
file is made in your browser from the last values read: nothing is sent to the stove.

For the whole memory, press **Read everything again** first and wait about a minute. The page says how many of the 508
readable addresses were read.

Columns: `zone,address_hex,address_dec,value_dec,value_hex,meaning`. The file always has 512 rows. A value is empty when
the address has not been read since the board started, and always for `0x80` and `0xA0`, which are never read.
