🇫🇷 [Version française](Protection-du-poêle)

The board watches the stove by itself. It works without Home Assistant. It **never lights the stove**, and never stops
it during an ignition or a cleaning.

> ⚠️ This is a software safety net. It does **not** replace the safety devices of the stove or a carbon monoxide
> detector.

It is **on by default**. Every 15 seconds it reads the stove state and the temperature of the stove's own room probe.
It does this even if you did not add these entities. A value older than 60 seconds counts as unknown.

## Rule 1: maximum temperature (always active)

If the stove probe reaches the maximum temperature (30 °C by default) while the stove is **working** or in
**standby**, the board stops the stove. This rule works from the first day, even without Home Assistant.

Two stops are at least 3 minutes apart.

## Rule 2: the integration is lost

This rule is for people who use the NovaLink Home Assistant integration (coming). The integration sends a
**heartbeat**: it sets the number `novalink_heartbeat` regularly. Any value set on this number counts as a heartbeat.

- **Arming.** The rule does nothing until the board has received one heartbeat. From then on it stays armed, even after
  a power cut. Without a heartbeat, the board never applies this rule. Do not set this number by hand to "try it".
- **Lost.** After `heartbeat_timeout` without a heartbeat (10 minutes by default), the integration is lost. After a
  restart, the time is counted from the start of the board.

What happens then depends on `fallback`:

| `fallback` | What the board does |
|---|---|
| `setpoint` (default) | It lowers the stove setpoint to the fallback setpoint (22 °C). The stove keeps running and regulates on its own probe. The setpoint is **never raised**. This is an EEPROM write: at most 3 attempts, 3 minutes apart, for each loss. Once done, you can change the setpoint on the stove: the board leaves it alone until the next loss. |
| `stop` | It stops the stove when its probe reaches `fallback_stop` (24 °C), while working or in standby. |

`fallback: setpoint` needs the number `thermostat_setpoint`. Without it, ESPHome refuses the configuration.

In both modes:

- **Probe lost too.** If the integration is lost and the stove probe has been unknown for `probe_timeout` (10 minutes),
  the board stops the stove, while working or in standby.
- **TERM contact.** If you give `term_switch`, the board turns this switch off (contact open).
  It does not turn it back on: that is the job of the integration.
- **2 minutes of grace.** When the stove or its probe comes back after an outage, and the integration was lost in the
  meantime, the board waits 2 minutes before it applies rule 2. The maximum temperature never waits.

When the switch `protection_without_novalink` is off, rule 2 is off, TERM included. Rule 1 stays active.

A short loss of the Home Assistant connection does not stop the stove. By default, ESPHome restarts a board that has
lost its Home Assistant connection for a while. You can give it more time:

```yaml
api:
  reboot_timeout: 1h
```

## Options

```yaml
novalink:
  port: navel_inside
  board: x100_evo
  protection:
    fallback: setpoint
    fallback_setpoint: 22
    heartbeat_timeout: 10min
```

| Option | Default | Limits | Description |
|---|---|---|---|
| `enabled` | `true` | | `false` turns the whole protection off, rule 1 included. |
| `max_temperature` | `30` | 24 to 38 °C | Rule 1. |
| `fallback` | `setpoint` | `setpoint`, `stop` | What to do when the integration is lost. |
| `fallback_setpoint` | `22` | 6 to 30, whole degrees | Setpoint given to the stove with `fallback: setpoint`. |
| `fallback_stop` | `24` | 18 to 32 °C | Stop temperature with `fallback: stop`. |
| `heartbeat_timeout` | `10min` | 2 min to 24 h | Time without heartbeat before the integration is lost. |
| `probe_timeout` | `10min` | 2 min to 24 h | Time without probe value before the "probe lost" stop. |
| `term_switch` | none | the `id` of a switch | Switch that drives the TERM contact. |

The three temperatures can also be changed from Home Assistant with the [protection numbers](Entities#protection-numbers).
A value changed there is kept in flash, and **replaces the YAML value**.

## TERM switch

The TERM input is the external thermostat contact of the stove. The NovaLink board drives it with GPIO3:

```yaml
switch:
  - platform: gpio
    pin: GPIO3
    id: term_demand
    name: "Thermostat demand"
    restore_mode: ALWAYS_OFF

novalink:
  port: navel_inside
  board: x100_evo
  protection:
    term_switch: term_demand
```

> ⚠️ The effect of the TERM contact has not been checked on the X100 EVO.

## What was tested

The protection is tested on a computer with a fake stove. On the X100 EVO:

- **Stop by the board:** seen once, on purpose (integration lost, `fallback: stop`, 26 November 2026, hand-made
  interface).
- **Fallback setpoint:** with the NovaLink V1.1 board, `last_protection` showed `Fallback setpoint: NovaLink lost` on 29
  and 30 November 2026. The setpoint written and the reaction of the stove were not checked.
- **Never seen:** the stop at the maximum temperature, the stop for a lost probe, the arming kept after a power cut and
  the opening of the TERM contact.

Other observations with the V1.1 board:

- **Reads:** checked against the stove.
- **EEPROM writes:** the `eeprom_writes` counter went up every day since 26 November. Which entity sent each write is not
  known.
- **Alarm:** it was acknowledged on 30 November by writing `0x06` with a custom button. The
  [`acknowledge_alarm`](Entities#acknowledge_alarm) button itself has not been tried.
- **Heating cycles:** many were seen since 27 November. It is not known whether the board or the stove started and
  stopped them.
