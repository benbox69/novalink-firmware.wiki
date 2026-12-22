🇬🇧 [English version](Web-page)

La carte peut servir une page du poêle, avec le serveur web d'ESPHome. **Pas encore essayée sur une vraie carte** : elle
n'a été vérifiée que contre une fausse carte sur ordinateur.

## L'activer

Il faut un **ESP32** et `web_server:`. Ajoutez `auth:` pour demander un identifiant.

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

La page est à `http://<nom de la carte>.local/novalink`. ESPHome refuse la configuration sans `web_server:` ou sur une
autre puce qu'un ESP32.

> ⚠️ Sans `auth:`, n'importe qui sur votre réseau peut utiliser les boutons. Ne mettez pas la carte sur Internet.

## Vue simple

En français ou en anglais, selon le navigateur. Elle montre un dessin du poêle, une phrase sur son état, et :

- un bouton : allumer, éteindre ou acquitter l'alarme, avec une confirmation Oui/Non ;
- la consigne, avec − et + ;
- le niveau de puissance, P1 à P5.

Une commande n'apparaît que si son entité est dans votre configuration : l'interrupteur `stove`, le bouton
`acknowledge_alarm`, les nombres `thermostat_setpoint` et `power_level`. Les actions passent par les mêmes entités et
garde-fous que Home Assistant ([limites EEPROM](Réglages#écritures-eeprom), `read_only`, contrôles d'état).

## Vue Pro

Ajoutez `?pro` : `http://<nom de la carte>.local/novalink?pro`. Elle montre la liaison, l'état de la protection, les
écritures EEPROM, un graphique des 6 dernières heures (fumées et ambiance), le journal en direct, et un tableau des 256
valeurs de RAM et 256 d'EEPROM avec les adresses connues de la carte. Le bouton « Tout relire » fait une
[lecture de la mémoire](Entités#boutons).
