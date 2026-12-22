🇬🇧 [English version](Stove-addresses)

Toutes les adresses trouvées, avec ce qui les prouve. Les poêles diffèrent : **la même adresse peut signifier autre chose
sur une autre carte.**

- **Par défaut** : `board: generic`, les adresses du composant `micronova` d'ESPHome. Nous ne les avons pas vérifiées sur
  une carte qui les utilise.
- **X100 EVO** : `board: x100_evo`, mesurées du 13 au 15 novembre 2026 sur un X100 EVO (cod. ARIA, Siberia New 15 kW),
  port NAVEL INSIDE, 19200 bauds.

Preuve : **M** mesuré sur le poêle, **E** source externe seulement, **?** non identifié, **–** non utilisé.

## Par défaut et X100 EVO comparés

| Entité | Par défaut | X100 EVO | Différence | Preuve (X100 EVO) |
|---|---|---|---|---|
| Liaison série | port SERIAL, 1200 bauds 8N2 | port NAVEL INSIDE, 19200 bauds 8N1 ou 8N2 | ⚠️ **différent** (son port SERIAL ne répond pas) | M |
| Température ambiante | RAM 0x01, ÷ 2 °C | RAM 0x01, ÷ 2 °C | identique | M |
| Température des fumées | RAM 0x5A, °C | RAM **0x59**, °C | ⚠️ **différent** (0x5A lit 0) | M |
| État du poêle | RAM 0x21 | RAM 0x21 | identique | M |
| Puissance du poêle | RAM 0x34 | RAM 0x34, 1 à 5 | identique | M |
| Extracteur de fumées | RAM 0x37, × 10 + offset tr/min | RAM 0x37, valeur brute | ⚠️ **conversion inconnue** (98 en chauffe, environ 245 au maximum) | M (brut) |
| Température de l'eau | RAM 0x3B, ÷ 2 °C | – | ⚠️ poêle à air, non utilisé | – |
| Pression de l'eau | RAM 0x3C, ÷ 10 bar | – | ⚠️ **ici 0x3C est un compte à rebours** (une unité par minute) | M |
| Consigne | EEPROM 0x7D, °C | EEPROM 0x7D, °C | identique | M (lecture, écriture) |
| Niveau de puissance | EEPROM 0x7F | EEPROM 0x7F, 1 à 5 | identique | M (lecture ; écriture acceptée) |
| Commande d'allumage | RAM 0x21 = 0x01 | RAM 0x21 = 0x01 | identique | M (usage quotidien) |
| Commande d'arrêt | RAM 0x21 = 0x06 | RAM 0x21 = 0x06 | identique | M (usage quotidien) |
| Nettoyage du brasier dans | – | RAM 0x32, minutes | X100 EVO seulement | M |
| Texte de l'écran | – | RAM 0x88-0x97, 16 caractères ASCII | X100 EVO seulement | M |

## Codes d'état (RAM 0x21)

| Code | Libellé par défaut | Vu sur le X100 EVO |
|---|---|---|
| 0 | Off | oui |
| 1 | Start | oui, une fois |
| 2 | Pellets loading | oui (écran : CHARGE GRANULES, puis ATTENTE FLAMME) |
| 3 | Ignition | oui (FEU PRESENT) |
| 4 | Working | oui |
| 5 | Brazier cleaning | oui |
| 6 | Final cleaning | oui |
| 7 | Standby | non (E) |
| 8 | No pellets alarm | oui, comme **alarme générale** (SONDE FUMEE le 14/11/2026 ; plus de granulés, selon le propriétaire, le 24/11/2026) |
| 9 | No ignition alarm | oui : alarme en mémoire, à acquitter (« MEMOIRE ALARM »), **pas un échec d'allumage** (24/11/2026) |
| 10 | Undefined alarm | non (E) |
| autre | – | 223 est lu de temps en temps sur ce poêle : parasite de communication, à ignorer |

Alarme du 24/11/2026 (plus de granulés selon le propriétaire, écran non lu) : les fumées baissent à partir de 16:20
(107 °C), état 4 jusqu'à 17:11:36 (46-49 °C), puis 8, puis 9 à 17:15:49, toujours 9 une heure plus tard. Le code seul ne
donne pas la cause. Lecture possible, non vérifiée : 8 = alarme et arrêt en cours, 9 = alarme à acquitter.

Le 30/11/2026, après un allumage raté (état 9), écrire 0x06 en RAM 0x21 a acquitté l'alarme : état 0, et l'écran
affichait ETEINT. Voir le bouton [`acknowledge_alarm`](Entités#acknowledge_alarm).

## Micronova L023 (`board: l023`)

Famille Micronova L023 (PL023-G01, par exemple Ravelli Flat 900), port SERIAL, 1200 bauds 8N2. **Non testé par nous.**
Seulement les adresses que le projet [GoempieK/micronova-pellet-stove-pi](https://github.com/GoempieK/micronova-pellet-stove-pi)
(licence MIT) a confirmées sur son poêle. Merci à eux.

| Entité | Adresse |
|---|---|
| Température ambiante | RAM 0x01, ÷ 2 °C (à comparer avec le panneau du poêle) |
| Température des fumées | RAM 0x3E, °C |
| État du poêle | RAM 0x21 |
| Puissance du poêle | RAM 0x34 |
| Extracteur de fumées | RAM 0x37, tr/min = valeur × 10 + 250 |
| Consigne | EEPROM 0x7D |
| Niveau de puissance | EEPROM 0x7F |
| Nettoyage du brasier | RAM 0x32 |
| Code d'alarme | RAM 0x33 (0x88 = plus de granulés ou allumage raté) |
| Allumage | RAM 0xE8 = 0x55 (l'interrupteur du poêle l'utilise, seulement si RAM 0x21 vaut 0) |

Les autres adresses connues là-bas sont dans la vue avancée de la [page web](Page-web).

## Adresses à ne jamais écrire

| Carte | Adresse | Ce qui s'est passé |
|---|---|---|
| X100 EVO | RAM 0x58 | Sert de code de télécommande infrarouge sur d'autres cartes. Ici, écrire 0x52 puis 0x58 a provoqué l'alarme « sonde fumée » et un arrêt de sécurité (14/11/2026) |

## Autres adresses du X100 EVO

| Zone | Adresse | Signification | Preuve | Accès |
|---|---|---|---|---|
| RAM | 0x02 | 67-74, baisse avec les fumées ; peut-être une sonde de sécurité du réservoir | ? | lecture |
| RAM | 0x0D | 8 à 15, change pendant le nettoyage du brasier | ? | lecture |
| RAM | 0x19 | copie de la consigne, °C | M | lecture |
| RAM | 0x27 | comme 0x02 | ? | lecture |
| RAM | 0x2F | 10 à 15, change pendant le nettoyage du brasier | ? | lecture |
| RAM | 0x36 | vitesse visée de l'extracteur, brut | M | lecture |
| RAM | 0x3C | compte à rebours, une unité par minute | ? | lecture |
| RAM | 0x63 à 0x69 | horloge : secondes, jour de la semaine, heure, minutes, jour, mois, année | M | lecture |
| RAM | 0xBA | suit la température des fumées, à confirmer | ? | lecture |
| EEPROM | 0x7E | 5 ; peut-être la puissance maximale ou un réglage de ventilateur | ? | lecture |
| EEPROM | 0x82, 0xA0 | « NORVEGIA », nom de modèle configuré | M | lecture (0xA0 est sauté par ce firmware) |
| EEPROM | 0xF8 à 0xFD | horloge en BCD : jour de la semaine, heure, minutes, jour, mois, année | M | lecture |

## Autres cartes

Témoignages et sources externes, non vérifiés par nous.

| Carte ou poêle | Différence | Source |
|---|---|---|
| Extraflame Comfort Idro | niveau de puissance en EEPROM 0x60 avec un décalage de 136, copie en RAM 0x37 | [esphome/esphome#22915](https://github.com/esphome/esphome/pull/22915) |
| Extraflame Preziosa | température des fumées en RAM 0x02 | [esphome/esphome#12470](https://github.com/esphome/esphome/pull/12470) |
| IDRO ITALIA, X100 EVO Acqua (Navel, adresses Agua IoT) | 33022 (0x80FE, supposée être l'EEPROM 0xFE) semble être un décalage de la température des fumées : 36 retenu sur ce poêle après mesures, 26 signalé sur un autre ; notre poêle à air contient 48. 33023 lit 38, comme chez nous | [novalink-hardware#1](https://github.com/benbox69/novalink-hardware/issues/1) |
| Idem, par le Navel 2.0 | **attention** : une écriture 16 bits (`BitData=16`) dans un registre 8 bits écrit aussi 0x00 à l'adresse suivante ; une mise à l'heure en 33021 (0x80FD) a effacé 33022 | [novalink-hardware#1](https://github.com/benbox69/novalink-hardware/issues/1) |

## Alarmes sur le X100 EVO (24/11/2026, poêle en état 9, plus de granulés)

Lectures de mémoire faites pendant l'alarme (deux fois), puis après son acquittement par le propriétaire (nettoyage
final), comparées à celle du 14/11/2026 en chauffe (0x80 et 0xA0 sautés).

- **Texte de l'écran** (RAM 0x88-0x97) : les deux lectures ont donné « MANQUE  GRANM » et « MEMOIRE GRANULES », un
  caractère à la fois pendant que les messages alternent. Déduction : **« MANQUE GRANULES »** et **« MEMOIRE ALARM »**
  (alarme en mémoire).
- **États** : 8 = alarme en cours, **9 = alarme en mémoire, à acquitter**.
- **Registre d'alarme : RAM 0x33** (M). 0 en chauffe le 14/11/2026, 0x10 dans les deux lectures en alarme, 0 une fois
  acquittée.
- **Alarme en cours gardée en EEPROM : 0xE5** (M), mêmes valeurs : 0, 0x10, 0x10, 0.
- **Historique des alarmes : EEPROM 0xE0 à 0xE4** (M), la plus récente d'abord. 14/11/2026 : FF 10 10 10 10. Maintenant :
  **10 01 FF 10 10**, soit l'alarme du 24/11/2026 (0x10), la « SONDE FUMEE » du 14/11/2026 (0x01), puis les plus
  anciennes décalées de deux places. Le sens de 0xFF est inconnu.
- RAM 0x1F (0x10 aussi) ne change pas à l'acquittement : ce n'est pas un registre d'alarme.
- **Bits** : 0x01 = sonde fumée, 0x10 = plus de granulés ici. Le firmware Extraflame d'origine a un registre avec un bit
  par cause ([OpenXtraflame](https://github.com/Shad107/OpenXtraflame), MIT, qui suppose RAM 0x40) : 0x01 sonde fumée,
  0x02 fumées chaudes, 0x04 sonde en court-circuit, 0x08 extracteur, 0x10 pas d'allumage, 0x20 flamme perdue, 0x40 pas de
  tirage, 0x80 vis. 0x01 correspond à ce que le poêle affichait ; 0x10 pas tout à fait (plus de granulés ici, pas
  d'allumage là-bas) ; les autres ne sont pas vérifiés.
- **Compteurs possibles** : EEPROM 0xEA/0xEB (poids faible, poids fort) 344 puis 439, et 0xEC/0xED pareil ; 0xEE/0xEF 45
  puis 74. Cela ressemble à des heures de fonctionnement et à un nombre d'allumages.
- EEPROM 0xF0 est une copie de l'état (4, puis 9).
- **Non expliqué** : EEPROM 0x85, le « V » du premier « NORVEGIA », lit 0 dans les trois lectures du 24/11/2026.

Votre carte n'est pas là ? Faites une lecture de la mémoire (bouton `memory_dump`, voir
[Premier démarrage sur un nouveau poêle](Câblage#premier-démarrage-sur-un-nouveau-poêle)) (ou téléchargez le CSV depuis la [page web](Page-web#télécharger-la-mémoire-csv)) et signalez-la dans une
*issue* GitHub, avec ce que l'écran du poêle affichait.
