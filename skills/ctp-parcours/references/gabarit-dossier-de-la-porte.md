# Gabarit du dossier de la porte — `ctp/porte-<slug>.md`

La porte du pilier 1 se ferme au bout de Mon projet. Son dossier a toujours la même forme. Le
coach doit pouvoir en lire quarante d'affilée sans chercher où est quoi, et le membre doit
voir d'un coup d'œil ce qui manque.

**Trois règles :**
- **Les livrables se listent par nom, jamais par nombre.** On recopie la liste du référentiel
  (`references/livrables.md`), et un livrable absent s'affiche ⬜. On ne renumérote jamais les
  étapes pour que le dossier paraisse complet.
- **Chaque glissement porte sa cause** : le membre, le coach, ou une cause extérieure. On ne
  mélange jamais un retard du coach avec un manque de rigueur du membre.
- **Chaque critère a sa preuve** : une date, un lien, un fichier. Rien ne repose sur du déclaratif.

```markdown
> Parcours Mon projet v<version du parcours> · produit le <JJ/MM/AAAA>

# La porte du pilier 1 — <nom du projet>

## Statut global
<✅ Porte franchie le JJ/MM/AAAA : la Vente s'ouvre> ou <⏳ En attente — critère bloquant : <lequel>, action datée : <quoi, pour quand>>

## Les critères

### Les livrables de Mon projet — <✅ | ⬜>
Le critère est ✅ quand chaque ligne « oui » est ✅. Les autres lignes ne bloquent pas la
porte, mais elles restent listées : aucun trou ne se cache.

| Étape | Livrable | Ferme la porte | Version du parcours | Présent |
|---|---|---|---|---|
| 1 — Persona | `personas/<slug>.md` | oui | <v> | <✅ / ⬜> |
| 2 — Offre | `offres/<slug>.md` | oui | <v> | <✅ / ⬜> |
| 2 — Offre : le passage au crible | `ctp/sujets-offre.md` | non | <v> | <✅ / ⬜> |
| 3 — Marque | `positionnement/<slug>.md` | oui | <v> | <✅ / ⬜> |
| 4 — Voix | `voix/<slug>.md` | oui | <v> | <✅ / ⬜> |
| 5 — Page de vente *(hors e-commerce)* | `landing/` + l'adresse en ligne | non | <v> | <✅ / ⬜ / sans objet> |
| ✓ — Compliance | `ctp/tariqa-compliance.md` | non | <v> | <✅ / ⬜> |

### Les appels exploratoires — <✅ | ⬜>
Du <JJ/MM> au <JJ/MM> (deux semaines au plus). Cinq au minimum, dix au plus.

| Date | Enregistré | Ce que j'en garde (un mot de la cible, tel quel) |
|---|---|---|

### Le pitch — <✅ | ⬜>
<Où il est (`ctp/REFERENCE-<slug>.md`), et sa date. Construit, mais pas encore pour vendre.>

### Le premier contenu — <✅ | ⬜>
<Quoi, où, et le lien ou le fichier.>

### Le call de validation — <✅ | ⬜>
Réservé le <JJ/MM> pour le <JJ/MM>. <Tenu le JJ/MM.> <Si déplacé : par qui (membre, coach, cause extérieure), et la nouvelle date.>

## Les glissements
| Quoi | De combien | Cause (membre / coach / extérieure) |
|---|---|---|

## La clôture
« <La phrase du membre, citée telle quelle.> »

## Le sas vers la Vente
<Ce que le membre emmène dans le pilier 2, et où ça sert.>

| Ce que tu as posé | Où ça sert dans la Vente |
|---|---|
| Ton persona et ton offre | À qui tu vends, et quoi |
| Les enregistrements de tes appels | Les mots exacts de ta cible et ses douleurs, repris pour ton offre et ton contenu |
| Ton pitch | Construit pour te présenter : la Vente le met à l'épreuve |
| Ta marque, ta voix, ton premier contenu | Comment on te reconnaît, et comment tu le dis |
```

*En statut `découverte` (`ctp/statut.md`), la section « Le call de validation » n'existe pas.*
