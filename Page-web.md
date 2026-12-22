🇬🇧 [English version](Web-page)

La carte peut servir une page du poêle, avec le serveur web d'ESPHome.

> 🚧 Une version précédente de la page tourne sur une carte NovaLink V1.1 et fonctionne, selon son utilisateur ; on ne
> sait pas quels boutons ont été essayés. La présentation actuelle n'a été vérifiée que contre un faux poêle.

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

En français ou en anglais, selon le navigateur. Le thème clair ou sombre suit l'appareil ; un ordinateur affiche deux
colonnes. Elle montre un dessin du poêle, une phrase sur son état, et :

- un bouton : allumer, éteindre ou acquitter l'alarme ;
- la température voulue : choisissez-la avec − et +, puis appuyez sur **Enregistrer**. Il y a une écriture EEPROM par
  enregistrement, et non une par degré ;
- le niveau de puissance, P1 à P5.

Allumer, éteindre, acquitter et changer la puissance demandent Oui/Non. Enregistrer la température ne le demande pas.

En alarme, la page dit quoi faire. Sur le X100 EVO, elle lit la cause dans le registre d'alarme (capteur `alarm_code`) :
plus de granulés ou sonde des fumées.

Une commande n'apparaît que si son entité est dans votre configuration : l'interrupteur `stove`, le bouton
`acknowledge_alarm`, les nombres `thermostat_setpoint` et `power_level`. Les actions passent par les mêmes entités et
garde-fous que Home Assistant ([limites EEPROM](Réglages#écritures-eeprom), `read_only`, contrôles d'état).

## Vue avancée

Ouvrez-la avec l'icône en haut à droite (deux curseurs) ; une croix ramène au poêle. Elle montre la liaison, l'état de la protection, les
écritures EEPROM, un graphique des 6 dernières heures (fumées et ambiance) avec une échelle de température, le journal en
direct, et un tableau de la mémoire avec un onglet RAM et un onglet EEPROM. « Adresses connues seulement » est coché au
départ : décochez-le pour voir les 256 valeurs. Le bouton « Tout relire » fait une
[lecture de la mémoire](Entités#boutons), après une question Oui/Non.

### Télécharger la mémoire (CSV)

Dans la carte « Mémoire du poêle », **Télécharger (CSV)** enregistre les valeurs de la RAM et de l'EEPROM dans un fichier
`novalink_<carte>_<date>_<heure>.csv`. Le fichier est fabriqué par votre navigateur à partir des dernières valeurs lues :
rien n'est envoyé au poêle.

Pour la mémoire complète, appuyez d'abord sur **Tout relire** et attendez environ une minute. La carte indique combien
des 508 adresses lisibles ont été lues.

Colonnes : `zone,address_hex,address_dec,value_dec,value_hex,meaning`. Le fichier a toujours 512 lignes. Une valeur est
vide quand l'adresse n'a pas été lue depuis le démarrage de la carte, et toujours pour `0x80` et `0xA0`, qui ne sont
jamais lues.
