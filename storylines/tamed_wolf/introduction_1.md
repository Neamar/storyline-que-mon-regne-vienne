---
triggers:
    soft:
        # Wait for the main plot (first_contact) to move on, then come before its next soft event
        condition: g.first_contact_step >= 6
        weight: 2
actions:
    "Pas maintenant, je n'ai pas le temps":
        operations:
            - sl.tamed_wolf_in_the_woods = true
            - sl.hasnt_spoken_to_steinar = true
    "Bien sûr":
        operations:
            - sl.intro_event = 1
---

Steinar, un de vos chasseurs, demande si il peut vous parler en seul à seul.
