🇬🇧 [English version](Protection)

La carte surveille le poêle elle-même. Elle fonctionne sans Home Assistant. Elle **n'allume jamais le poêle**, et ne
l'arrête jamais pendant un allumage ou un nettoyage.

> ⚠️ C'est un filet de sécurité logiciel. Il ne remplace **ni** les sécurités du poêle ni un détecteur de monoxyde de
> carbone.

Elle est **active par défaut**. Toutes les 15 secondes, elle lit l'état du poêle et la température de la sonde
d'ambiance du poêle. Elle le fait même si vous n'avez pas ajouté ces entités. Une valeur de plus de 60 secondes est
considérée comme inconnue.

## Règle 1 : température maximale (toujours active)

Si la sonde du poêle atteint la température maximale (30 °C par défaut) pendant que le poêle **chauffe** ou est en
**veille**, la carte arrête le poêle. Cette règle fonctionne dès le premier jour, même sans Home Assistant.

Deux arrêts sont espacés d'au moins 3 minutes.

## Règle 2 : l'intégration est perdue

Cette règle concerne ceux qui utilisent l'intégration Home Assistant NovaLink (à venir). L'intégration envoie un
**signal de vie** (*heartbeat*) : elle règle régulièrement le nombre `novalink_heartbeat`. Toute valeur donnée à ce
nombre compte comme un signal de vie.

- **Armement.** La règle ne fait rien tant que la carte n'a pas reçu un premier signal. Ensuite elle reste armée, même
  après une coupure de courant. Sans signal, la carte n'applique jamais cette règle. Ne réglez pas ce nombre à la main
  « pour essayer ».
- **Perte.** Après `heartbeat_timeout` sans signal (10 minutes par défaut), l'intégration est perdue. Après un
  redémarrage, le temps est compté depuis le démarrage de la carte.

La suite dépend de `fallback` :

| `fallback` | Ce que fait la carte |
|---|---|
| `setpoint` (par défaut) | Elle baisse la consigne du poêle à la consigne de repli (22 °C). Le poêle continue de tourner et régule avec sa propre sonde. La consigne n'est **jamais augmentée**. C'est une écriture EEPROM : au plus 3 essais, espacés de 3 minutes, à chaque perte. Une fois que c'est fait, vous pouvez changer la consigne sur le poêle : la carte n'y touche plus jusqu'à la perte suivante. |
| `stop` | Elle arrête le poêle quand sa sonde atteint `fallback_stop` (24 °C), pendant qu'il chauffe ou est en veille. |

`fallback: setpoint` a besoin du nombre `thermostat_setpoint`. Sans lui, ESPHome refuse la configuration.

Dans les deux modes :

- **Sonde perdue aussi.** Si l'intégration est perdue et que la sonde du poêle est inconnue depuis `probe_timeout`
  (10 minutes), la carte arrête le poêle, pendant qu'il chauffe ou est en veille.
- **Contact TERM.** Si vous donnez `term_switch`, la carte éteint cet interrupteur (contact ouvert). Elle ne le rallume
  pas : c'est le travail de l'intégration.
- **2 minutes de grâce.** Quand le poêle ou sa sonde revient après une panne, et que l'intégration a été perdue entre
  temps, la carte attend 2 minutes avant d'appliquer la règle 2. La température maximale n'attend jamais.

Quand l'interrupteur `protection_without_novalink` est éteint, la règle 2 est désactivée, TERM compris. La règle 1 reste
active.

Une courte perte de la connexion à Home Assistant n'arrête pas le poêle. Par défaut, ESPHome redémarre une carte qui a
perdu sa connexion à Home Assistant pendant un moment. Vous pouvez lui laisser plus de temps :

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

| Option | Par défaut | Limites | Description |
|---|---|---|---|
| `enabled` | `true` | | `false` désactive toute la protection, règle 1 comprise. |
| `max_temperature` | `30` | 24 à 38 °C | Règle 1. |
| `fallback` | `setpoint` | `setpoint`, `stop` | Quoi faire quand l'intégration est perdue. |
| `fallback_setpoint` | `22` | 6 à 30, degrés entiers | Consigne donnée au poêle avec `fallback: setpoint`. |
| `fallback_stop` | `24` | 18 à 32 °C | Température d'arrêt avec `fallback: stop`. |
| `heartbeat_timeout` | `10min` | 2 min à 24 h | Temps sans signal de vie avant de considérer l'intégration perdue. |
| `probe_timeout` | `10min` | 2 min à 24 h | Temps sans valeur de la sonde avant l'arrêt « sonde perdue ». |
| `term_switch` | aucun | l'`id` d'un interrupteur | Interrupteur qui commande le contact TERM. |

Les trois températures peuvent aussi être changées depuis Home Assistant avec les
[nombres de protection](Entités#nombres-de-protection). Une valeur changée là est gardée en mémoire flash, et
**remplace la valeur du YAML**.

## Interrupteur TERM

L'entrée TERM est le contact de thermostat externe du poêle. La carte NovaLink le commande avec GPIO3 :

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

> ⚠️ L'effet du contact TERM n'a pas été vérifié sur le X100 EVO.

## Ce qui a été testé

Tout ce qui précède est testé sur ordinateur avec un faux poêle. Sur un vrai poêle, la carte a arrêté le poêle une fois,
exprès (intégration perdue) ; l'armement conservé après une coupure de courant et le contact TERM n'ont **pas** encore
été essayés.
