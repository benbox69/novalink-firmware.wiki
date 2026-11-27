🇬🇧 [English version](Free-writes)

NovaLink peut écrire n'importe quelle valeur à n'importe quelle adresse du poêle. La plupart des gens n'en ont jamais
besoin : pour adapter une autre carte, il suffit de changer l'adresse d'une entité connue.

## Risques

- **Alarme ou arrêt de sécurité.** Cas réel : deux écritures en RAM 0x58, reprises d'une autre carte, ont mis un X100 EVO
  en alarme « sonde fumée », avec l'extracteur de fumées à pleine vitesse.
- **Fonctionnement incontrôlé.** Certaines adresses peuvent commander la vis à granulés, les ventilateurs ou la bougie
  d'allumage : trop de combustible, pas assez d'air, ou un allumage sans surveillance. C'est un risque d'incendie et
  d'intoxication au monoxyde de carbone.
- **Changement définitif.** Une écriture EEPROM survit à une coupure de courant et peut changer un paramètre d'usine
  (combustion, sonde, modèle du poêle). Sans lecture complète faite avant, la valeur d'origine est perdue.
- **Usure.** Les cellules EEPROM ne supportent qu'un nombre limité d'écritures : n'écrivez jamais en boucle.
- **Garantie.**

## Méthode

1. Faites une lecture complète de la mémoire (bouton `memory_dump`) et gardez-la.
2. Lisez l'adresse avec un capteur `custom` pendant un cycle de chauffe complet, et comparez avec l'écran du poêle.
3. Essayez la RAM avant l'EEPROM. Une seule valeur à la fois, proche de la valeur actuelle.
4. Restez devant le poêle, et sachez l'arrêter sans NovaLink.
5. Remettez la valeur d'origine, puis racontez ce que vous avez trouvé.

## Configuration

Parties à ajouter à votre configuration (toutes les options sont dans [Entités](Entités)) :

```yaml
novalink:
  port: serial
  allow_custom_writes: true   # sans cela, les configurations ci-dessous sont refusées

number:
  - platform: novalink
    custom:
      - name: "My setting"
        memory_location: ram      # ram ou eeprom : une écriture EEPROM est définitive
        memory_address: 0x40
        min_value: 0
        max_value: 10
        # valeur = (brut - offset) x multiply
        offset: 0
        multiply: 1

button:
  - platform: novalink
    custom:
      - name: "My command"
        memory_location: ram
        memory_address: 0x41
        value: 0x07
```

Il existe aussi les interrupteurs `custom` (`value_on`, `value_off`), et l'action
`novalink.write: {location: ram, address: 0x41, value: 7}`.

> 🔴 **X100 EVO : n'écrivez jamais en RAM 0x58.** `board: x100_evo` la bloque. `board: generic` ne bloque aucune adresse.

Ce qui s'applique toujours : `read_only`, les adresses bloquées pour la carte (X100 EVO : RAM 0x58), le délai et la
limite journalière des écritures EEPROM, une lecture avant chaque écriture, et rien d'écrit au démarrage. Chaque écriture
libre est notée dans le journal, au niveau avertissement. La vérification de vraisemblance ne s'applique pas : vous seul
savez ce que contient l'adresse.
