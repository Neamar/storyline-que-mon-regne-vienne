---
triggers:
    hard:
        condition: g.first_contact_step == 2
actions:
    "[Continuer]":
        operations:
            - g.first_contact_step = 3

---

> « Très bien messire, comme vous le désirez. »
