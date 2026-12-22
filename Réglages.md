🇬🇧 [English version](Configuration)

Toutes les options du bloc `novalink:`. Il faut ESPHome 2026.10.0 ou plus récent. Les plateformes (capteurs, nombres,
interrupteurs…) sont dans [Entités](Entités), le filet de sécurité dans [Protection du poêle](Protection-du-poêle).

## Charger le composant

```yaml
external_components:
  - source: github://benbox69/novalink-firmware
    components: [novalink]
```

Cela suit la branche `main`. Pour rester sur une version, ajoutez `@` et un tag ou un nom de branche après le nom du
dépôt. Voir la page ESPHome [External Components](https://esphome.io/components/external_components/).

## UART

`novalink` utilise le [bus UART](https://esphome.io/components/uart/) d'ESPHome. `tx_pin` et `rx_pin` sont tous deux
obligatoires. Les réglages doivent correspondre à l'option `port`. Sinon, ESPHome refuse la configuration et indique ce
qu'il attend.

| `port` | Connecteur du poêle | Vitesse | Format |
|---|---|---|---|
| `navel_inside` | NAVEL INSIDE | 19200 | 8 bits de données, sans parité, 1 ou 2 bits de stop |
| `serial` | SERIAL | 1200 | 8 bits de données, sans parité, 2 bits de stop |
| `custom` | autre | au choix | non vérifié |

```yaml
uart:
  tx_pin: GPIO5
  rx_pin: GPIO20
  baud_rate: 19200   # pour le port SERIAL : 1200, avec stop_bits: 2
```

## `novalink:`

```yaml
novalink:
  port: navel_inside
  board: x100_evo
```

| Option | Par défaut | Description |
|---|---|---|
| `port` | **obligatoire** | `navel_inside`, `serial` ou `custom`, voir [UART](#uart). |
| `board` | `generic` | `generic`, `x100_evo` ou `l023`, voir [Adresses](#adresses). |
| `id` | automatique | Utile seulement si vous faites référence au composant. |
| `uart_id` | automatique | Utile seulement avec plusieurs bus UART. |
| `read_only` | `false` | `true` : rien n'est jamais écrit dans le poêle. Utile pour un premier essai sur un poêle inconnu. La protection ne peut alors pas arrêter le poêle. Le contact TERM s'ouvre quand même. |
| `allow_custom_writes` | `false` | Autorise les écritures à n'importe quelle adresse. Lisez d'abord [Écritures libres](Écritures-libres). |
| `eeprom_write_interval` | `5s` | Délai minimal entre deux écritures EEPROM. Une écriture demandée trop tôt attend. Seule la dernière valeur demandée est écrite. |
| `eeprom_daily_limit` | `50` | Nombre maximal d'écritures EEPROM par 24 heures, de `0` à `65535`. `0` = pas de limite. |
| `reply_timeout` | `200ms` | Temps d'attente d'une réponse du poêle. |
| `echo` | `true` | La carte relit ce qu'elle envoie et le vérifie. C'est le comportement d'une interface à un fil. La valeur par défaut est `false` quand `enable_rx_pin` est défini. |
| `enable_rx_pin` | aucune | Broche de sortie pour les interfaces qui peuvent couper la réception. Elle est au niveau haut quand la carte envoie, puis au niveau bas pour écouter. |
| `enable_rx_idle` | `true` | Seulement avec `enable_rx_pin`. `true` : la réception reste active entre deux échanges. `false` : elle est coupée entre les deux. |
| `protection` | active | Voir [Protection du poêle](Protection-du-poêle). |
| `web_page` | `false` | `true` : la carte sert une page du poêle, voir [Page web](Page-web). |

## Écritures EEPROM

Le poêle garde la consigne et le niveau de puissance dans son **EEPROM**. Une EEPROM ne supporte qu'un nombre limité
d'écritures. Le composant la protège donc :

- rien n'est écrit si le poêle a déjà la valeur ;
- deux écritures sont espacées d'au moins `eeprom_write_interval` ;
- il y a au plus `eeprom_daily_limit` écritures en 24 heures, toutes adresses confondues, reprises et écritures libres
  comprises. Au-delà, l'écriture est refusée et un avertissement va dans le journal. Les 24 heures commencent à la
  première écriture. Le compteur repart à zéro quand la carte redémarre.

Les commandes marche et arrêt vont dans la RAM du poêle. Elles ne sont pas limitées.

**N'écrivez pas la consigne ou le niveau de puissance en boucle**, par exemple depuis une automatisation lancée toutes
les quelques secondes.

## Déroulement d'une écriture

1. La carte lit d'abord l'adresse. Si elle ne peut pas, rien n'est écrit. Une commande n'est jamais gardée pour être
   envoyée plus tard.
2. Elle vérifie que la valeur lue a du sens : une consigne ou un niveau de puissance dans les limites de l'entité, un
   état du poêle qui accepte la commande. Sinon, rien n'est écrit. (Les écritures libres sautent cette vérification.)
3. Elle écrit. Pour un nombre ou un interrupteur libre, elle relit la valeur. Pour une consigne ou un niveau de
   puissance, elle peut essayer une fois de plus. Une commande marche ou arrêt n'est jamais renvoyée automatiquement.

L'entité affiche ensuite ce que le poêle contient vraiment. Une écriture refusée ou ratée est expliquée dans le journal.

Seules les adresses de vos entités `number` et `switch` peuvent être écrites, plus l'adresse de l'état du poêle, que la
protection utilise pour l'arrêter, et le bouton [`acknowledge_alarm`](Entités#acknowledge_alarm) pour acquitter. Les écritures libres ne sont possibles qu'avec `allow_custom_writes: true`.
Rien n'est écrit au démarrage de la carte.

## Adresses

Un poêle range ses valeurs à des emplacements numérotés de sa mémoire. L'option `board` choisit la table d'adresses :

- `x100_evo` : mesurées sur un Micronova X100 EVO.
- `l023` : famille Micronova L023 (PL023-G01, par exemple Ravelli Flat 900, port SERIAL). Seulement les adresses confirmées par un autre projet, voir [Adresses du poêle](Adresses-du-poêle). **Non testé par nous**, pas sur une carte NovaLink.
- `generic` : les adresses du composant `micronova` d'ESPHome. Nous ne les avons pas testées sur une vraie carte.

La table complète est dans [Adresses du poêle](Adresses-du-poêle). Deux options changent l'adresse d'une entité :

| Option | Valeurs |
|---|---|
| `memory_location` | `ram` ou `eeprom`. Pour une entité en lecture seule, un nombre de `0x00` à `0x7F` fonctionne aussi. Pour une entité qui écrit, seulement `ram` ou `eeprom`. |
| `memory_address` | `0x00` à `0xFF`, sauf `0x80` et `0xA0` |

Si votre carte n'a pas d'adresse connue pour une entité, ESPHome refuse la configuration. Retirez l'entité, ou donnez les
deux options.

La protection utilise les mêmes adresses que les entités `room_temperature` et `stove_state` quand vous changez leur
`memory_address`. Elle lit toujours la température ambiante comme la valeur brute divisée par 2.

> 🔴 **X100 EVO : n'écrivez jamais en RAM 0x58.** Le 14 novembre 2026, une écriture à cette adresse a provoqué l'alarme
> « sonde fumée » et un arrêt de sécurité. Avec `board: x100_evo`, le composant bloque cette adresse. Avec
> `board: generic`, il **ne la bloque pas** : réglez toujours `board: x100_evo` sur ce poêle.
