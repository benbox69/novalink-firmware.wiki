🇬🇧 [English version](Home)

Composant externe [ESPHome](https://esphome.io/) pour les **poêles à granulés Micronova** : il lit et pilote le poêle,
avec une protection qui fonctionne dans la carte elle-même. Il est fait pour la
[carte NovaLink](https://github.com/benbox69/novalink), et peut servir avec d'autres cartes ESP et d'autres interfaces
vers le poêle. Une intégration Home Assistant (thermostat et plus) est à venir. Le composant fonctionne sans elle.

> 🚧 **Travail en cours.** Testé sur ordinateur et sur **un seul poêle** (Micronova X100 EVO, port NAVEL INSIDE),
> d'abord avec une interface faite maison, puis avec la carte NovaLink V1.1. Avec la carte, des écritures EEPROM, un
> acquittement d'alarme et la consigne de repli ont été observés, sans être tous vérifiés en détail. Plusieurs cas de la
> protection n'ont jamais été vus sur un vrai poêle. Voir [ce qui a été testé](Protection-du-poêle#ce-qui-a-été-testé).

## ⚠️ À lire d'abord

- **Un poêle à granulés, c'est un feu.** Utilisation à vos risques. Ouvrir le poêle peut annuler la garantie. Ce
  logiciel ne remplace ni les sécurités du poêle ni un détecteur de monoxyde de carbone.
- **La protection est active par défaut**, même sans Home Assistant. Si la sonde d'ambiance du poêle atteint 30 °C
  pendant que le poêle chauffe ou est en veille, la carte **arrête le poêle**. Voir
  [Protection du poêle](Protection-du-poêle).
- **Usure de l'EEPROM.** La consigne et le niveau de puissance sont écrits dans l'EEPROM du poêle, qui ne supporte qu'un
  nombre limité d'écritures. Le composant les limite (50 par 24 heures par défaut). Le compteur repart à zéro quand la
  carte redémarre. N'écrivez jamais ces valeurs en boucle.
- **X100 EVO : n'écrivez jamais en RAM 0x58.** Cela a provoqué une alarme et un arrêt de sécurité.
  `board: x100_evo` bloque cette adresse ; `board: generic` **ne la bloque pas**.
- **Connecteur SERIAL : ne branchez jamais sa ligne 20 V.** Voir [Câblage](Câblage).

## Poêles pris en charge

| `board:` | Signification |
|---|---|
| `x100_evo` | Micronova X100 EVO, port NAVEL INSIDE, 19200 bauds. Mesuré sur un vrai poêle. |
| `generic` (par défaut) | Part des adresses du composant `micronova` d'ESPHome. **Non testé par nous** sur une vraie carte. Toutes les adresses sont modifiables. |

## Les pages

| Page | Contenu |
|---|---|
| [Démarrage rapide](Démarrage-rapide) | Installer en quelques étapes |
| [Câblage](Câblage) | Carte NovaLink ou votre propre interface, premier démarrage |
| [Réglages](Réglages) | Le bloc `novalink:`, les écritures EEPROM, les adresses par carte |
| [Entités](Entités) | Capteurs, nombres, interrupteurs, boutons |
| [Protection du poêle](Protection-du-poêle) | Le filet de sécurité dans la carte |
| [Écritures libres](Écritures-libres) | Écrire à n'importe quelle adresse (avancé) |
| [Page web](Page-web) | La page du poêle servie par la carte |
| [Adresses du poêle](Adresses-du-poêle) | Table des adresses et ce qui les prouve |
