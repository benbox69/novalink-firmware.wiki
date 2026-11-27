🇬🇧 [English version](Wiring)

> 🔴 Débranchez le poêle avant de l'ouvrir. Vous vous raccordez à la carte du poêle à vos risques, et cela peut annuler
> la garantie.

## Quel connecteur ?

| Connecteur sur la carte du poêle | Réglage | Vitesse |
|---|---|---|
| **NAVEL INSIDE** (3 broches : +5 V, SER, GND) | `port: navel_inside` | 19200 |
| **SERIAL** | `port: serial` | 1200, 8N2 |

Sur le X100 EVO que nous avons testé, seul NAVEL INSIDE répond. Le port SERIAL reste muet. Le composant n'a encore été
essayé sur le port SERIAL d'aucun vrai poêle.

> 🔴 **Ne branchez jamais la ligne 20 V du connecteur SERIAL.** Ce connecteur a une alimentation en plus (environ 15 à
> 20 V) à côté de +5 V, SER et GND. Elle peut détruire votre interface et abîmer la carte du poêle. L'ordre des broches
> change d'une carte à l'autre : **identifiez chaque broche au multimètre** avant de brancher quoi que ce soit.

## Carte NovaLink

La [carte NovaLink](https://github.com/benbox69/novalink) est un ESP32-C3 SuperMini avec un isolateur entre l'ESP et le
poêle. Son schéma, son brochage et ses connecteurs sont décrits dans son dépôt.

> 🚧 Une carte V1.1 fonctionne sur un X100 EVO depuis le 26/11/2026 : lectures vérifiées, écritures pas encore essayées.
> Les essais précédents sur le poêle ont été faits avec une interface faite maison.

| Fonction | Broche |
|---|---|
| TX vers le poêle | GPIO5 |
| RX depuis le poêle | GPIO20 |
| Contact TERM (J4) | GPIO3, niveau haut = contact fermé |
| LED d'état | GPIO10 |
| Capteur de distance (I²C SDA, SCL, XSHUT) | GPIO6, GPIO7, GPIO4 |

Connecteur J1 vers le poêle : broche 1 = +5 V, broche 2 = SER, broche 3 = GND. Le côté poêle est alimenté par le poêle,
l'ESP par l'USB-C.

**Aucune inversion de broche** n'est nécessaire.

```yaml
uart:
  tx_pin: GPIO5
  rx_pin: GPIO20
  baud_rate: 19200

novalink:
  port: navel_inside
  board: x100_evo   # sur un autre poêle : generic
```

Pour le port SERIAL, il faut un câble adaptateur vers J1, et `port: serial` avec `baud_rate: 1200` et `stop_bits: 2`.
Cela n'a pas été testé.

## Votre propre interface ESP32

Le poêle utilise **un seul fil (SER)** dans les deux sens. Votre interface doit relier les broches TX et RX de l'ESP à ce
fil, et adapter la tension : le connecteur est en 5 V, un ESP32 fonctionne en 3,3 V. **Ne reliez pas SER directement à
une broche de l'ESP.**

Ce qui découle du fil unique :

- **Écho.** L'ESP entend ce qu'il envoie. Gardez `echo: true` (valeur par défaut).
- **Inversion.** Si votre circuit inverse le signal, indiquez-le dans les réglages des broches. Par exemple, un
  transistor NPN sur TX l'inverse :

  ```yaml
  uart:
    tx_pin: {number: GPIO17, inverted: true}   # transistor NPN
    rx_pin: GPIO16                             # pont diviseur
    baud_rate: 19200
  ```

  Les essais sur le X100 EVO ont été faits avec un circuit de ce genre, fait maison, avec un pont diviseur sur RX. Ce
  dépôt ne donne pas de schéma testé : pour un montage tout prêt, voir la carte NovaLink.
- **Interfaces qui coupent la réception** (souvent avec des optocoupleurs, comme avec le composant `micronova`
  d'ESPHome) : indiquez `enable_rx_pin`. La broche est au niveau haut quand la carte envoie, et au niveau bas pour
  écouter. `echo` vaut alors `false` par défaut. Si votre optocoupleur charge la ligne du poêle, ajoutez
  `enable_rx_idle: false`. Voir [Réglages](Réglages#novalink).

## Logger

Si votre UART utilise les broches du premier port série de l'ESP (par exemple GPIO1 et GPIO3 sur un ESP8266), coupez les
journaux sur le port série :

```yaml
logger:
  baud_rate: 0
```

## Premier démarrage sur un nouveau poêle

1. Ajoutez `read_only: true` sous `novalink:`. Rien ne peut être écrit.
2. Vérifiez que le capteur binaire `link` s'allume.
3. Appuyez sur le bouton `memory_dump` et gardez le journal.
4. Comparez chaque valeur avec l'écran du poêle.
5. Ensuite seulement, retirez `read_only`. Testez d'abord la consigne et le niveau de puissance. Testez l'allumage et
   l'arrêt en dernier, à côté du poêle.
