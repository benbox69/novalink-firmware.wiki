🇬🇧 [English version](Entities)

Les plateformes `novalink`. Voir aussi [Réglages](Réglages) et [Protection du poêle](Protection-du-poêle).

[Capteurs](#capteurs) · [Capteurs binaires](#capteurs-binaires) · [Capteurs texte](#capteurs-texte) ·
[Nombres](#nombres) · [Interrupteurs](#interrupteurs) · [Boutons](#boutons) ·
[Action `novalink.write`](#action-novalinkwrite)

## Capteurs

```yaml
sensor:
  - platform: novalink
    room_temperature:
      name: "Room temperature"
    fumes_temperature:
      name: "Fumes temperature"
```

Ajoutez au moins une clé. Chaque clé accepte les
[options habituelles des capteurs](https://esphome.io/components/sensor/). Sauf `eeprom_writes`, chacune accepte aussi
`memory_location`, `memory_address` et `update_interval` (`10s` par défaut).

| Clé | Unité | Valeur | `generic` | `x100_evo` |
|---|---|---|---|---|
| `room_temperature` | °C | brut ÷ 2 | oui | oui |
| `fumes_temperature` | °C | brut | oui | oui |
| `stove_power` | | brut | oui | oui |
| `state_code` | | numéro d'état du poêle | oui | oui |
| `fumes_fan_raw` | | brut | oui | oui |
| `fumes_fan_speed` | rpm | brut × 10 + `rpm_offset` ; 0 reste 0 | oui | non |
| `thermostat_setpoint` | °C | brut (lecture seule) | oui | oui |
| `power_level` | | brut (lecture seule) | oui | oui |
| `water_temperature` | °C | brut ÷ 2 | oui | non |
| `water_pressure` | bar | brut ÷ 10 | oui | non |
| `brazier_cleaning` | min | temps avant le prochain nettoyage du brasier | non | oui |
| `alarm_code` | | registre d'alarme brut | non | oui |
| `eeprom_writes` | | écritures EEPROM envoyées depuis le démarrage de la carte | oui | oui |

« non » signifie que la carte n'a pas d'adresse connue : vous devez en donner une. `l023` a des adresses pour `room_temperature`, `fumes_temperature` (RAM 0x3E), `stove_power`, `state_code`, `fumes_fan_raw`, `fumes_fan_speed` (avec `rpm_offset: 250`), `thermostat_setpoint`, `power_level`, `brazier_cleaning` et `alarm_code`, et pour le texte `stove_state`. Pas pour les autres clés.

- `rpm_offset` (seulement `fumes_fan_speed`) : de `0` à `255`, `0` par défaut.
- Un code d'état supérieur à 10 est en général un parasite de communication. Il n'est affiché que s'il est lu deux fois
  de suite.

### Capteurs libres

Lire n'importe quelle adresse. `memory_location` et `memory_address` sont obligatoires. La valeur est l'octet brut ;
utilisez les [filtres](https://esphome.io/components/sensor/#sensor-filters) d'ESPHome pour la convertir.

```yaml
sensor:
  - platform: novalink
    custom:
      - name: "Fumes fan target"
        memory_location: ram
        memory_address: 0x36
        update_interval: 30s
```

## Capteurs binaires

```yaml
binary_sensor:
  - platform: novalink
    link:
      name: "Stove link"
    alarm:
      name: "Stove alarm"
```

Ajoutez au moins une clé. Chaque clé accepte les
[options habituelles des capteurs binaires](https://esphome.io/components/binary_sensor/).

| Clé | « On » signifie | Autres options |
|---|---|---|
| `link` | Le poêle répond. | aucune |
| `novalink` | L'intégration Home Assistant envoie son signal de vie. | aucune |
| `alarm` | L'état du poêle est 8, 9 ou 10. | `memory_location`, `memory_address`, `update_interval` (`10s`) |

## Capteurs texte

```yaml
text_sensor:
  - platform: novalink
    stove_state:
      name: "Stove state"
    last_protection:
      name: "Last protection"
```

Ajoutez au moins une clé. Chaque clé accepte les
[options habituelles des capteurs texte](https://esphome.io/components/text_sensor/).

| Clé | Contenu | `generic` | `x100_evo` |
|---|---|---|---|
| `stove_state` | L'état en toutes lettres | oui | oui |
| `alarm` | `None`, `Fumes probe`, `Out of pellets`, ou `Code 0x..` pour un code inconnu | non | oui |
| `display_text` | Le texte affiché sur l'écran du poêle | non | oui |
| `last_protection` | La dernière action de la protection, `None` quand tout est normal | oui | oui |

`stove_state`, `alarm` et `display_text` acceptent `memory_location`, `memory_address` et `update_interval` (`10s`,
mais `30s` pour `display_text`).

**Textes d'état** (affichés en anglais) : `Off`, `Start`, `Pellets loading`, `Ignition`, `Working`, `Brazier cleaning`,
`Final cleaning`, `Standby`, `No pellets alarm` (8), `No ignition alarm` (9), `Undefined alarm`, `Unknown (N)`. Avec
`x100_evo`, les codes 8 et 9 affichent tous deux `Alarm` : sur ce poêle, ils n'indiquent pas la cause. Pour traduire les
textes, utilisez le [filtre](https://esphome.io/components/text_sensor/#text-sensor-filters) `map`.

**Texte de l'écran :** le poêle affiche plusieurs messages à tour de rôle. Le composant lit l'écran un moment, et réunit
les messages avec ` / `. L'option `window` (`5s` par défaut) fixe la durée de lecture. Avec le capteur texte
`stove_state`, l'écran est aussi lu à chaque changement d'état.

**Dernière protection :** `Stopped: maximum temperature`, `Stopped: NovaLink lost`,
`Stopped: NovaLink and probe lost` ou `Fallback setpoint: NovaLink lost`. Publié au moment où cela arrive.
Il affiche `None` au démarrage, et revient à `None` quand tout est de nouveau normal (contrôle toutes les 15 secondes) :
la sonde du poêle est connue et sous la température maximale, et, quand la carte surveille l'intégration (armée, et
`protection_without_novalink` allumé), l'intégration se manifeste de nouveau. L'événement reste dans le journal et dans
l'historique de Home Assistant.

Quand le poêle ne répond plus, `stove_state`, `alarm` et `display_text` affichent `unknown`. Les capteurs et les nombres
deviennent inconnus aussi.

## Nombres

```yaml
number:
  - platform: novalink
    thermostat_setpoint:
      name: "Thermostat setpoint"
    power_level:
      name: "Power level"
```

Ajoutez au moins une clé. Chaque clé accepte les
[options habituelles des nombres](https://esphome.io/components/number/).

### Réglages du poêle

Ils **écrivent dans l'EEPROM** du poêle, voir [Écritures EEPROM](Réglages#écritures-eeprom).

| Option | `thermostat_setpoint` | `power_level` |
|---|---|---|
| `min_value` | `6` | `1` |
| `max_value` | `40` | `5` |
| `offset` (valeur stockée = valeur affichée + offset) | `0` | `0` |
| `memory_location`, `memory_address` | selon la carte | selon la carte |
| `update_interval` | `10s` | `10s` |
| `mirror` | | aucun |

- `min_value`, `max_value` et `offset` sont des nombres entiers de `0` à `255`. `max_value` doit être supérieur à
  `min_value`. Le pas est de 1.
- Si la valeur lue sur le poêle est hors de `min_value` et `max_value`, la carte n'écrit pas. L'adresse signifie
  peut-être autre chose sur votre poêle.
- `mirror` (seulement `power_level`) : certaines cartes n'appliquent le niveau que si une deuxième adresse le reçoit
  aussi. Après une écriture réussie, la même valeur y est copiée. Options : `memory_address` (obligatoire),
  `memory_location` (`ram` par défaut, ou `eeprom`).

### Signal de vie

`novalink_heartbeat` sert à l'intégration Home Assistant : chaque valeur qu'on lui donne est un signal de vie. Plage de
-20 à 60, pas de 0,1. La protection n'utilise pas la valeur elle-même. Il n'écrit pas dans le poêle.
**Le premier signal arme la règle 2 pour de bon**, voir [Protection du poêle](Protection-du-poêle).

### Nombres de protection

Ils changent la protection depuis Home Assistant. La valeur de départ est celle de `protection:`. Une valeur changée est
gardée en mémoire flash.

| Clé | Plage | Pas | Seulement avec |
|---|---|---|---|
| `maximum_temperature` | 24 à 38 °C | 0,5 | |
| `fallback_setpoint` | 6 à 30 °C | 1 | `fallback: setpoint` |
| `stop_without_novalink` | 18 à 32 °C | 0,5 | `fallback: stop` |

Le signal de vie et les nombres de protection utilisent `mode: box` par défaut (`mode` accepte les valeurs habituelles
d'ESPHome).

### Nombres libres (écritures libres)

Ils demandent `allow_custom_writes: true`. **Lisez d'abord [Écritures libres](Écritures-libres).**

| Option | Par défaut | Description |
|---|---|---|
| `memory_location` | obligatoire | `ram` ou `eeprom` |
| `memory_address` | obligatoire | adresse |
| `min_value`, `max_value` | obligatoires | limites de la valeur affichée |
| `step` | `1` | |
| `offset` | `0` | de `0` à `255` |
| `multiply` | `1` | supérieur à 0 |
| `update_interval` | `10s` | |

Valeur affichée = (brut − `offset`) × `multiply`.

## Interrupteurs

```yaml
switch:
  - platform: novalink
    stove:
      name: "Stove on/off"
    protection_without_novalink:
      name: "Protection without NovaLink"
```

Ajoutez au moins une clé. Chaque clé accepte les
[options habituelles des interrupteurs](https://esphome.io/components/switch/), sauf `inverted`.

### `stove`

> ⚠️ Cet interrupteur allume un vrai feu. Ne le testez que si vous êtes à côté du poêle.

- L'interrupteur montre ce que le poêle annonce, pas ce que vous avez demandé. Il est allumé dans les états 1 à 5 et 7.
- Un allumage n'est envoyé que si le poêle est éteint (état 0). Un arrêt n'est envoyé que dans les états 1 à 5 et 7.
  Dans les autres états, rien n'est envoyé.
- La carte ne l'écrit jamais au démarrage, et ne le restaure pas.

| Option | Par défaut | Description |
|---|---|---|
| `value_on` | `0x01` | valeur écrite pour allumer. Avec `board: l023` et sans `value_on`, l'allumage écrit `0x55` en RAM `0xE8`, comme le module Wi-Fi officiel. La vérification de l'état du poêle (éteint seulement) reste. |
| `value_off` | `0x06` | valeur écrite pour arrêter, aussi utilisée par la protection |
| `memory_location`, `memory_address` | selon la carte | adresse de l'état du poêle |
| `update_interval` | `10s` | |

Sans cet interrupteur, la protection arrête le poêle avec `0x06`.

Quand le poêle ne répond pas, l'interrupteur du poêle garde son dernier état : regardez le capteur binaire `link`.

### `protection_without_novalink`

Active ou désactive la règle 2 de la [protection](Protection-du-poêle). Il ne touche pas à la température maximale.
Allumé par défaut ; la carte retient votre choix (`restore_mode: RESTORE_DEFAULT_ON`). Il n'écrit pas dans le poêle.

### Interrupteurs libres (écritures libres)

Ils demandent `allow_custom_writes: true`. Obligatoires : `name`, `memory_location` (`ram` ou `eeprom`),
`memory_address`, `value_on`, `value_off`. Facultatif : `update_interval` (`10s`). L'interrupteur est allumé quand
l'adresse contient `value_on`. Jamais restaurés au démarrage.

## Boutons

```yaml
button:
  - platform: novalink
    memory_dump:
      name: "Memory dump"
```

Ajoutez au moins une clé. Chaque clé accepte les
[options habituelles des boutons](https://esphome.io/components/button/).

- `memory_dump` : lit toute la RAM et l'EEPROM du poêle et les affiche dans le journal. Il n'écrit rien. `0x80` et
  `0xA0` sont affichés `--`.
- `acknowledge_alarm` : acquitte une alarme du poêle, voir [ci-dessous](#acknowledge_alarm).
- `custom` : une liste de boutons d'écriture libre. Demande `allow_custom_writes: true`. Obligatoires : `name`,
  `memory_location` (`ram` ou `eeprom`), `memory_address`, `value` (`0x00` à `0xFF`). La valeur est envoyée une fois et
  n'est pas relue.

### `acknowledge_alarm`

```yaml
button:
  - platform: novalink
    acknowledge_alarm:
      name: "Acknowledge alarm"
```

Il n'agit **que si le poêle est en alarme** (états 8, 9 et 10). La carte vérifie à nouveau l'état juste avant
d'écrire. Elle écrit alors la valeur d'arrêt (`value_off` de l'interrupteur `stove`, `0x06` par défaut) à l'adresse de
l'état du poêle. La valeur n'est pas relue. Hors alarme, rien n'est écrit et un avertissement va dans le journal.

Il n'a pas besoin de `allow_custom_writes`. ESPHome le refuse avec `read_only: true`.

> 🚧 Sur le X100 EVO, cette même écriture a acquitté une alarme (état 9, allumage raté) le 30/11/2026 : l'état est passé
> à 0. Elle a été envoyée avec un bouton libre : le bouton `acknowledge_alarm` lui-même n'a **pas** encore été essayé
> sur un vrai poêle. Non testé avec `board: generic`.

## Action `novalink.write`

Une écriture libre depuis une automatisation. Demande `allow_custom_writes: true`. La valeur n'est pas relue.

```yaml
on_...:
  then:
    - novalink.write:
        location: ram     # ram ou eeprom
        address: 0x41
        value: 7          # de 0 à 255, ou un lambda
```

N'ajoutez `id:` que si vous en avez donné un à `novalink:` et devez le nommer.
