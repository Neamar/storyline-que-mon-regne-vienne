---
trigger:
    condition: g.first_contact_step == 2
    weight: 101
actions:
    "[Continuer]":
        operations:
            - g.first_contact_step = 3

---

> « Très bien messire, comme vous le désirez. »
