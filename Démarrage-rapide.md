🇬🇧 [English version](Getting-started)

Il vous faut ESPHome **2026.10.0** ou plus récent.

1. [Câblez votre carte](Câblage).
2. Copiez un exemple :

   | Exemple | Pour |
   |---|---|
   | [examples/esp32-read-only.yaml](https://github.com/benbox69/novalink-firmware/blob/main/examples/esp32-read-only.yaml) | N'importe quel ESP32 avec votre propre interface. Il ne fait que lire : **commencez par lui** sur un nouveau poêle. Adaptez les broches à votre interface. |
   | [examples/novalink-board.yaml](https://github.com/benbox69/novalink-firmware/blob/main/examples/novalink-board.yaml) | La carte NovaLink sur un X100 EVO, avec tout : commandes, protection, relais TERM, capteur de niveau de granulés. |

3. À côté, créez un fichier `secrets.yaml` avec vos propres valeurs pour chaque nom `!secret` utilisé dans l'exemple.
   Les clés d'API doivent être des [clés de chiffrement ESPHome](https://esphome.io/components/api/).
4. Installez, par exemple avec la carte NovaLink :

   ```bash
   esphome run novalink-board.yaml
   ```

À propos de l'exemple NovaLink :

- Pas de capteur de niveau de granulés ? Retirez le capteur `vl53l0x` et le bloc `i2c:`.
- Pas un X100 EVO ? Ne l'utilisez pas tel quel. Commencez par l'exemple en lecture seule. Avec `board: generic`,
  `brazier_cleaning`, `alarm_code`, `alarm` (texte) et `display_text` n'ont pas d'adresse connue : retirez-les.

## Vous avez déjà une configuration ESPHome ?

Ajoutez ces blocs. Cette version ne fait que lire.

```yaml
external_components:
  - source: github://benbox69/novalink-firmware
    components: [novalink]

uart:
  tx_pin: GPIO5        # broches de la carte NovaLink
  rx_pin: GPIO20
  baud_rate: 19200

novalink:
  port: navel_inside
  board: x100_evo      # autre poêle : generic
  read_only: true
  protection:
    enabled: false     # la protection a besoin d'écrire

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

Pour autoriser les écritures, retirez `read_only` et `protection:`, et ajoutez le nombre de consigne (la protection en a
besoin) :

```yaml
number:
  - platform: novalink
    thermostat_setpoint:
      name: "Thermostat setpoint"
```

## Ensuite

Voir [Réglages](Réglages), [Entités](Entités) et [Protection du poêle](Protection-du-poêle).
