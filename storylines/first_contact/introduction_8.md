---
trigger:
    condition: g.first_contact_step == 8
    weight: 101
actions:
    "Nous devons trouver l'ennemi":
        operations:
            - sl.looking_for_enemy = true
            - g.first_contact_step = 9
        condition: NOT g.rougeaud_discovered
    "Nous savons déjà où est leur campement...":
        operations:
            - g.first_contact_step = 9
        condition: g.rougeaud_discovered
    "Il est temps de fuir les lieux et de retourner à la capitale":
        operations:
            - sl.fleeing = true
---

La gorge nouée, sous le regard insistant de chacun, il s'agit maintenant de décider de la suite.
