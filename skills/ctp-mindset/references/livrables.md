# Les livrables et les 3 briques

## Où vivent les livrables

Tout dans `mindset/<slug>/`, où `<slug>` identifie le projet du membre.

| Module | Fichier | Dans le parcours depuis le |
|---|---|---|
| 0 — Le bilan | `bilan.md` | 20/07/2026 |
| 1 — L'ancrage | `ancrage.md` | 20/07/2026 |
| 2 — Toi ↔ Dieu | `intention.md` | 20/07/2026 |
| 3 — Toi ↔ toi-même | `posture.md` | 20/07/2026 |
| 4 — Toi ↔ les tiens | `les-tiens.md` | **23/08/2026** |
| 5 — Toi ↔ ton environnement | `environnement.md` | 20/07/2026 |
| 6 — Le rituel & l'agenda | `agenda.md` | 20/07/2026 |
| 7 — Le commencement | `commencement.md` | 20/07/2026 |

**Ce tableau est le référentiel.** Quand un module s'ajoute, il entre ici avec sa date, et la
version du parcours monte (`metadata.version` dans `SKILL.md`). C'est lui qu'on recopie, par
nom, dans `ETAT.md` et dans le dossier de passage.

## Chaque livrable porte la version qui l'a produit

La première ligne de chaque livrable, toujours la même :

```markdown
> Parcours Mindset v<metadata.version de SKILL.md> · produit le <JJ/MM/AAAA>
```

Sans elle, une amélioration de la méthode crée une génération de membres avec un trou que
personne ne voit. Un livrable sans cette ligne a été produit avant le 23/12/2026 : on le date
avec `ETAT.md`, et on vérifie s'il est antérieur à l'arrivée d'un module (colonne ci-dessus).

---

## La règle des 3 briques

> Le problème de ce genre de travail : ça finit en documents oubliés.

Un livrable n'est jamais juste un document. Chacun se pose sur trois briques :

**1. Un outil vivant.** Éditable, consultable, pas figé. Pour le module de
l'agenda, ce n'est même pas un fichier — c'est l'agenda du membre lui-même.

**2. Un rituel.** Le moment où on le revoit. Sans rituel, un document meurt en
trois semaines. Le rituel doit être **dans l'agenda**, comme le reste.

**3. Un lieu.** Où il vit et où on le retrouve. Un seul endroit, pas trois.

Un module n'est pas terminé tant que les trois briques ne sont pas posées.

---

## Ce qui reste chargé après

Les livrables du bloc Mindset ne sont pas des étapes franchies. Ils sont lus au
démarrage de chaque bloc suivant :

- `intention.md` — au démarrage de chaque nouveau bloc.
- `posture.md` — dès qu'un blocage dure.
- `agenda.md` — chaque fois qu'on ajoute une charge de travail au membre. On ne
  lui demande jamais de faire quelque chose sans regarder d'abord où ça rentre.
