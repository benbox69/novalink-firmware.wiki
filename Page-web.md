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

## Vue principale

En français ou en anglais, selon le navigateur. Le thème clair ou sombre suit l'appareil ; un ordinateur affiche deux
colonnes. Le poêle est posé dans une pièce, le grand chiffre est la température de la pièce, et une phrase dit ce que
fait le poêle.

- **Bouton principal :** allumer, éteindre ou acquitter l'alarme, avec une question Oui/Non.
- **Température souhaitée :** un curseur avec − et + aux extrémités, et un repère à la température de la pièce. Puis
  **Enregistrer** (par exemple « Enregistrer 22° ») ou **Annuler**. Rien n'est envoyé avant « Enregistrer » : une
  écriture EEPROM par enregistrement.
- **Puissance :** cinq marches de hauteur croissante. Appuyez sur une, puis répondez Oui/Non.

En alarme, la page dit quoi faire. Sur le X100 EVO, elle lit la cause dans le registre d'alarme (capteur `alarm_code`) :
plus de granulés ou sonde des fumées.

Une commande n'apparaît que si son entité est dans votre configuration : l'interrupteur `stove`, le bouton
`acknowledge_alarm`, les nombres `thermostat_setpoint` et `power_level`. Les actions passent par les mêmes entités et
garde-fous que Home Assistant ([limites EEPROM](Réglages#écritures-eeprom), `read_only`, contrôles d'état).

## Vue avancée

Ouvrez-la avec l'icône en haut à droite (deux curseurs) ; une croix ramène au poêle. Elle montre les valeurs
principales, puis quatre onglets :

| Onglet | Contenu |
|---|---|
| Courbe | Températures des fumées et de la pièce sur les 6 dernières heures |
| Mémoire | La mémoire du poêle, voir ci-dessous |
| Journal | Le journal de la carte en direct |
| Carte | Liaison avec le poêle, protection, dernière protection, code d'alarme, écritures EEPROM, durée depuis le démarrage, carte et port |

### Mémoire

Une grille de 16 × 16 cases, pour la RAM ou l'EEPROM :

- **case colorée :** la signification est connue ;
- **contour ambre :** la valeur a changé depuis l'ouverture de la page ;
- **rouge :** ne jamais écrire à cette adresse.

Appuyez sur une case pour voir sa valeur, sa valeur précédente et sa signification. **Tout relire** fait une
[lecture de la mémoire](Entités#boutons), après une question Oui/Non.

### Télécharger la mémoire (CSV)

Dans l'onglet Mémoire, **Télécharger (CSV)** enregistre les valeurs de la RAM et de l'EEPROM dans un fichier
`novalink_<carte>_<date>_<heure>.csv`. Le fichier est fabriqué par votre navigateur à partir des dernières valeurs lues :
rien n'est envoyé au poêle.

Pour la mémoire complète, appuyez d'abord sur **Tout relire** et attendez environ une minute. La page indique combien
des 508 adresses lisibles ont été lues.

Colonnes : `zone,address_hex,address_dec,value_dec,value_hex,meaning`. Le fichier a toujours 512 lignes. Une valeur est
vide quand l'adresse n'a pas été lue depuis le démarrage de la carte, et toujours pour `0x80` et `0xA0`, qui ne sont
jamais lues.
