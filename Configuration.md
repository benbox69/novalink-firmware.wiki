🇫🇷 [Version française](Réglages)

Every option of the `novalink:` block. It needs ESPHome 2026.10.0 or newer. The platforms (sensors, numbers, switches…) are in [Entities](Entities), the safety net in [Protection](Protection).

## Loading the component

```yaml
external_components:
  - source: github://benbox69/novalink-firmware
    components: [novalink]
```

This follows the `main` branch. To stay on one version, add `@` and a tag or a branch name after the repository name.
See the ESPHome page [External Components](https://esphome.io/components/external_components/).

## UART

`novalink` uses the ESPHome [UART bus](https://esphome.io/components/uart/). Both `tx_pin` and `rx_pin` are needed.
The settings must match the `port` option. If they do not, ESPHome refuses the configuration and says what it expects.

| `port` | Stove connector | Speed | Format |
|---|---|---|---|
| `navel_inside` | NAVEL INSIDE | 19200 | 8 data bits, no parity, 1 or 2 stop bits |
| `serial` | SERIAL | 1200 | 8 data bits, no parity, 2 stop bits |
| `custom` | any other | your choice | not checked |

```yaml
uart:
  tx_pin: GPIO5
  rx_pin: GPIO20
  baud_rate: 19200   # for the SERIAL port: 1200, with stop_bits: 2
```

## `novalink:`

```yaml
novalink:
  port: navel_inside
  board: x100_evo
```

| Option | Default | Description |
|---|---|---|
| `port` | **required** | `navel_inside`, `serial` or `custom`, see [UART](#uart). |
| `board` | `generic` | `generic`, `x100_evo` or `l023`, see [Addresses](#addresses). |
| `id` | automatic | Needed only if you refer to the component yourself. |
| `uart_id` | automatic | Needed only with several UART buses. |
| `read_only` | `false` | `true`: nothing is ever written to the stove. Good for a first test on an unknown stove. The protection cannot stop the stove then. The TERM contact still opens. |
| `allow_custom_writes` | `false` | Allows writes to any address. Read [Free writes](Free-writes) first. |
| `eeprom_write_interval` | `5s` | Minimum time between two EEPROM writes. A write asked too early waits. Only the last value asked is written. |
| `eeprom_daily_limit` | `50` | Maximum number of EEPROM writes in 24 hours, `0` to `65535`. `0` means no limit. |
| `reply_timeout` | `200ms` | How long to wait for an answer of the stove. |
| `echo` | `true` | The board reads back what it sends, and checks it. This is how a one-wire interface behaves. The default is `false` when `enable_rx_pin` is set. |
| `enable_rx_pin` | none | Output pin for interfaces that can switch reception off. The pin is high while the board sends, then low to listen. |
| `enable_rx_idle` | `true` | Only with `enable_rx_pin`. `true`: reception stays on between two exchanges. `false`: it is switched off between them. |
| `protection` | on | See [Protection](Protection). |
| `web_page` | `false` | `true`: the board serves a stove page, see [Web page](Web-page). |

### EEPROM writes

The stove keeps the setpoint and the power level in its **EEPROM**. An EEPROM only stands a limited number of writes.
So the component protects it:

- nothing is written when the stove already holds the value;
- two writes are at least `eeprom_write_interval` apart;
- there are at most `eeprom_daily_limit` writes in 24 hours, all addresses together, retries and free writes included.
  Above the limit, the write is refused and a warning goes to the log. The 24 hours start with the first write. The
  count starts again when the board restarts.

On and off commands go to the RAM of the stove. They are not limited.

**Do not write the setpoint or the power level in a loop**, for example from an automation that runs every few seconds.

### How a write works

1. The board reads the address first. If it cannot, nothing is written. A command is never kept to be sent later.
2. It checks that the value read makes sense: a setpoint or a power level inside the limits of the entity, a stove state
   that accepts the command. If not, nothing is written. (Free writes skip this check.)
3. It writes. For a number or a free switch, it reads the value back. For a setpoint or a power level it may try once
   more. An on or off command is never sent again by itself.

The entity then shows what the stove really holds. A refused or failed write is explained in the log.

Only the addresses of your `number` and `switch` entities can be written, plus the stove state address, used by the
protection to stop the stove and by the [`acknowledge_alarm`](Entities#acknowledge_alarm) button. Free writes are possible only with `allow_custom_writes: true`.
Nothing is written when the board starts.

## Addresses

A stove stores its values in numbered places of its memory. The `board` option picks the table of addresses:

- `x100_evo`: measured on a Micronova X100 EVO.
- `l023`: Micronova L023 family (PL023-G01, for example Ravelli Flat 900, SERIAL port). Only the addresses confirmed by another project, see [Stove addresses](Stove-addresses). **Not tested by us**, not on a NovaLink board.
- `generic`: the addresses of the ESPHome `micronova` component. They have not been tested by us on a real board.

The full table is in [Stove addresses](Stove-addresses). Two options change the address of an entity:

| Option | Values |
|---|---|
| `memory_location` | `ram` or `eeprom`. For an entity that only reads, a number from `0x00` to `0x7F` also works. For an entity that writes, only `ram` or `eeprom`. |
| `memory_address` | `0x00` to `0xFF`, except `0x80` and `0xA0` |

If your board has no known address for an entity, ESPHome refuses the configuration. Remove the entity, or give both
options.

The protection uses the same addresses as the entities `room_temperature` and `stove_state` when you change their
`memory_address`. It always reads the room temperature as the raw value divided by 2.

> 🔴 **X100 EVO: never write RAM 0x58.** On 14 November 2026, writing there raised the "fumes probe" alarm and a safety
> shutdown. With `board: x100_evo` the component blocks this address. With `board: generic` it does **not**: always set
> `board: x100_evo` on this stove.
