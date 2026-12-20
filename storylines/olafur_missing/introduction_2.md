---
trigger:
    condition: sl.kill_him OR sl.bring_him_alive
    weight: 101
on_display:
    - r.population -= 1
actions:
    "Qu'est ce que vous regardez tous ? Retournez au boulot !":
        operations: []
---

Les hommes disparaissent à l'horizon.

Vous espérez les revoir bientôt...
