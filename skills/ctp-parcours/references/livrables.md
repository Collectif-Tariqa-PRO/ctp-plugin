# Les livrables de Mon projet — le référentiel

Tout se range à la racine du projet (`ctp/project.json`). `<slug>` identifie le projet du
membre.

| Étape | Livrable | Écrit par | Dans le parcours depuis le | Ferme la porte |
|---|---|---|---|---|
| 1 — Persona | `personas/<slug>.md` | `buyer-persona-architect` | 17/06/2026 | oui |
| 2 — Offre | `offres/<slug>.md` | `ctp-offre` | 17/06/2026 | oui |
| 2 — Offre : le passage au crible | `ctp/sujets-offre.md` | `ctp-offre` | **23/08/2026** | non : il ne bloque jamais |
| 3 — Marque | `positionnement/<slug>.md` | `ctp-branding-positionnement` | 17/06/2026 | oui |
| 4 — Voix | `voix/<slug>.md` | `ctp-voix` | 17/06/2026 | oui |
| 5 — Page de vente *(hors e-commerce)* | `landing/` + l'adresse en ligne | `ctp-page-de-vente` | 22/06/2026 | non |
| ✓ — Compliance | `ctp/tariqa-compliance.md` | `ctp-compliant` | 17/06/2026 | non : elle est transverse |
| Le pitch | dans `ctp/REFERENCE-<slug>.md` | `ctp-export` | 19/06/2026 | oui |
| La porte | `ctp/porte-<slug>.md` | `ctp-parcours` | 23/12/2026 | c'est son dossier |

Le volet marque (branding) est entré le 22/06/2026, dans le même fichier que le
positionnement. La porte elle-même est annoncée depuis le 20/07/2026 ; son dossier écrit
existe depuis le 23/12/2026.

**Ce tableau est le référentiel.** Quand une étape ou un livrable s'ajoute, il entre ici avec
sa date, et la version du parcours monte (`metadata.version` dans `SKILL.md`). C'est lui
qu'on recopie, par nom, dans `ctp/ETAT-<slug>.md` et dans le dossier de la porte.

## Chaque livrable porte la version qui l'a produit

La première ligne de chaque livrable écrit en markdown, toujours la même :

```markdown
> Parcours Mon projet v<metadata.version de ctp-parcours/SKILL.md> · produit le <JJ/MM/AAAA>
```

La page de vente, elle, est du code : sa version se note dans `ctp/ETAT-<slug>.md`.

Une mise à jour ordinaire ne change pas cette ligne : elle vit dans « Dernière mise à jour »
et dans le journal du document. Si le livrable est refait en entier, la ligne prend la
nouvelle version et la nouvelle date.

Sans elle, une amélioration de la méthode crée une génération de membres avec un trou que
personne ne voit. Un livrable sans cette ligne a été produit avant le 23/12/2026 : on le date
avec son journal ou avec `ctp/ETAT-<slug>.md`, et on vérifie s'il est antérieur à l'arrivée
d'une étape (colonne ci-dessus).
