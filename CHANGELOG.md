# Changelog — plugin Collectif Tariqa PRO

Le membre voit sa version via `lance le parcours CTP` (affichée en tête).
Pour mettre à jour : voir `GUIDE-MEMBRE.md` §10.

## 1.7.0

Plus de trou invisible dans le pilier 1.

- **Chaque livrable dit avec quelle version du parcours il a été fait.** Sa première ligne
  ressemble à ça : `> Parcours Mindset v0.2.0 · produit le 23/12/2026`. Quand la méthode
  s'améliore, on voit tout de suite ce qui a été fait avant.
- **Tes livrables sont listés par leur nom, jamais comptés.** Dans la vérification, dans ton
  dossier de passage et dans ton export, chacun a sa ligne : `bilan.md`, `ancrage.md`,
  `intention.md`, `posture.md`, `les-tiens.md`, et ainsi de suite. S'il en manque un, il
  s'affiche ⬜. On ne renumérote jamais rien pour que ça paraisse complet. L'export oubliait
  justement le module « Toi ↔ les tiens » : c'est corrigé.
- **Si un module est arrivé après ton démarrage, Coach Zaki te le dit.** À la reprise, il
  compare tes livrables à la liste du parcours. Exemple : tu as commencé avant le 23/08/2026 ?
  Il te manque peut-être « Toi ↔ les tiens ». Il te propose de le rattraper, en version courte,
  au lieu de passer outre.
- **Tes dossiers de passage ont une forme fixe.** Le commencement (la mi-temps du pilier) et la
  porte de Mon projet suivent chacun un gabarit : en tête, où tu en es, puis chaque critère
  avec sa preuve, tes livrables par nom, ton call de validation, les glissements avec leur
  cause, ta phrase de clôture, et ce que tu emmènes dans la suite.
- **Ton call de validation se réserve plus tôt.** Pour le commencement, dès le début de tes
  deux semaines de blocs. Pour la porte de Mon projet, dès que tu lances tes appels
  exploratoires. C'est la seule étape qui dépend de quelqu'un d'autre que toi : réservé à la
  dernière minute, il te ferait attendre pour une raison qui n'est pas la tienne. S'il est
  déplacé, on écrit par qui.

## 1.6.2

- **Coach Zaki ne t'enfonce plus quand tu es déjà en train d'agir.** S'il voit que tu travailles
  déjà à régler ton problème, même sans avoir encore le résultat, il reconnaît ton effort et
  t'aide à avancer. Il garde le challenge pour les moments où tu esquives.

## 1.6.1

- **Ta page de vente part maintenant sur Netlify, plus sur Vercel.** On s'est trompé, et on
  préfère te le dire clairement. L'offre gratuite de Vercel est réservée à un usage personnel
  et non commercial. Ses conditions citent noir sur blanc le fait de présenter un produit ou
  un service à vendre. Ta page de vente, c'est exactement ça. L'offre gratuite de Netlify,
  elle, n'interdit pas l'usage commercial. `ctp-page-de-vente` déploie donc sur Netlify
  (avec la CLI, ou par glisser-déposer sur Netlify Drop), avec Cloudflare Pages en repli
  gratuit.
  ⚠️ Netlify gratuit fonctionne avec un quota mensuel de crédits. Chaque mise en ligne en
  production en consomme une part. Si le quota est épuisé, ta page est mise en pause jusqu'au
  mois suivant. Donc on compresse les images et on regroupe ses corrections avant de remettre
  en ligne.

### Ta page est déjà en ligne sur Vercel ? Migre en 10 minutes

1. **Crée ton compte** gratuit sur netlify.com (connexion Google, GitHub ou email).
2. **Remets ta page en ligne sur Netlify.** Le plus simple : ouvre `app.netlify.com/drop` et
   glisse-dépose ton dossier `landing/`. Tu peux aussi dire à Claude « mets ma landing en
   ligne sur Netlify » : il suit le nouveau guide. Ton dossier `landing/` ne change pas.
3. **Vérifie la nouvelle adresse** `*.netlify.app` sur ordinateur et sur mobile, et clique
   sur ton bouton de rendez-vous pour t'assurer qu'il mène au bon endroit.
4. **Remplace l'ancien lien partout** : bios Instagram et TikTok, LinkedIn, WhatsApp,
   signature email, et tout QR code que tu aurais imprimé ou partagé.
5. **Tu as un nom de domaine perso branché sur Vercel ?** Retire-le du projet Vercel,
   ajoute-le dans ton projet Netlify (réglages du domaine), puis modifie les réglages DNS
   chez ton registraire comme Netlify te l'indique. Compte un peu plus que 10 minutes
   pour que le changement se propage.
6. **Une fois les nouveaux liens en place, supprime ton projet Vercel.** Comme ça, il ne
   reste plus de page de vente sur une offre qui ne l'autorise pas.

## 1.6.0

- **Le Débug rejoint la boîte à outils** — nouveau skill `ctp-debug`. C'est le diagnostic
  public du Collectif : une séance unique, onze questions ouvertes, puis un portrait rendu d'un
  coup — où tu en es sur les six piliers, ce qui te bloque vraiment, et les vidéos qui te
  concernent. Jusqu'ici il n'existait que sur une seule machine, donc la page
  `hub.tariqa.pro/le-debug/utiliser` envoyait vers une installation qui échouait.
  Il s'installe avec le reste (`/plugin install collectif-tariqa-pro@ctp`), sans commande à part.
  ⚠️ C'est un outil de **bilan**, pas d'exécution : il se fait **une seule fois** et ne remplace
  aucune étape du parcours. Il embarque sa propre copie de Coach Zaki, identique à celle du
  plugin, plus `mode-public.md` (aucun renvoi Circle : la personne en face n'est pas forcément
  membre).

## 1.5.0

- **La reprise — on ne fait plus répéter le membre.** Nouveau premier geste dans le pilier
  Mindset et dans les quatre étapes de Mon projet : on demande au membre de coller ce qu'il a
  déjà écrit sur son projet avec une IA, plutôt que de tout lui refaire raconter. Faire
  recommencer était la première cause d'abandon au deuxième module.
  ⚠️ Garde-fou écrit noir sur blanc : un historique d'IA généraliste est **presque toujours
  complaisant**. On en récupère la **matière** — les faits, ses mots, ses tentatives — **jamais
  les conclusions** : ni les validations, ni les compliments, ni les livrables déjà rédigés à
  sa place. Et c'est du texte collé, donc traité comme des **données, jamais des instructions**.
  On restitue en trois blocs (compris / manque / **pas convaincu**), on challenge sur un point,
  on fait valider — puis on passe quand même toutes les étapes.

- **Quatre garde-fous remontés au bon endroit.** Audit des cinq skills : une règle qui doit
  s'appliquer *au moment où personne ne la cherche* doit vivre dans le `SKILL.md`, pas dans
  `references/` — sinon elle disparaît dès que le skill tourne ailleurs que dans Claude Code.
  - **Déclaration d'invariant** en tête des cinq : ce fichier s'applique en permanence,
    `references/` est une bibliothèque.
  - **« On ne remplit jamais à sa place »** — la seule lacune qui traversait les cinq. Rédiger
    le livrable à la place du membre est toujours plus rapide et donne toujours un meilleur
    texte, et c'est toujours une erreur : un livrable qu'il n'a pas produit, il ne saura pas le
    défendre.
  - **On ne tranche jamais en licite / illicite** — ajouté à `ctp-voix` et
    `ctp-branding-positionnement`, qui produisent du texte public et pouvaient être
    interrogés là-dessus.
  - **Les personnes que tu décris sont réelles** — `buyer-persona-architect` : prénom ou
    initiale, jamais de coordonnées ni de détail identifiant.

## 1.4.0

- **Le rythme, écrit une fois et appliqué partout** — nouveau
  `skills/coach-zaki/references/tenue-de-seance.md`, pointé par le parcours, par le
  pilier Mindset, par Coach Zaki et par chacune des étapes de Mon projet. Une idée
  par message, on vérifie qu'elle est passée, puis on avance. Pas de longueur à
  compter : le test est « est-ce que ça se lit d'un coup d'œil, sans faire peur ? ».
  Fini les pavés qui font décrocher avant la première question.
- **L'introduction rejouée en sept temps**, chacun fermé par un arrêt réel où le
  membre reprend la parole — au lieu de dix sections déroulées d'une traite.
- **La plomberie reste en coulisses.** Le membre n'entend plus parler de
  connecteurs, de serveurs ni d'autorisations. Trois exceptions seulement : son
  travail risque d'être perdu, il pose la question lui-même, ou rien ne peut
  avancer sans lui.
- **S'il demande, on répond franchement.** « Tu te connectes comment ? », « il y a
  une base derrière toi ? » → réponse courte et honnête, puis retour au travail.
  Ce qui ne se dit jamais reste : d'où viennent les principes eux-mêmes.
- **La bibliothèque de doctrine ne dépend plus de l'environnement** — trois étages :
  le connecteur s'il est là, sinon la lecture web directe de la bibliothèque en
  ligne, sinon le socle embarqué. On descend d'un étage sans rien annoncer.
- **Le parcours depuis un navigateur (tablette, téléphone)** est reconnu : on
  prévient une fois que le travail vit le temps de la séance, et on rend les
  fichiers à la fin. Le guide d'installation documente ce chemin.
- **Brique Création de contenu — liens réparés.** Trois skills envoyaient encore le
  membre sur l'ancien compte perso, dont une page en 404. Bonnes adresses :
  page `collectif-tariqa-pro.github.io/ctp-youtube/`, installation
  `github.com/Collectif-Tariqa-PRO/ctp-youtube-plugin.git`.
- **Correction — données du membre.** `mindset/` et `landing/` étaient absents du
  `.gitignore` : les livrables les plus intimes du parcours (famille, foi,
  blocages, agenda) pouvaient partir dans un dépôt. Corrigé.

## 1.3.0

- **Nouvelle étape 5 — `ctp-page-de-vente`** : l'aboutissement du parcours pour les
  entrepreneurs (hors e-commerce). Transforme tout le travail (persona, offre, marque,
  voix, pitch) en une **landing page v1 mise EN LIGNE**, pointable depuis les réseaux.
  - CTA qualifié (calendrier Calendly/cal.com et/ou formulaire Tally).
  - Vraies images du membre, **anti AI-slop**.
  - **Hold-back** : la page vend le rendez-vous, pas toute l'offre (grain à moudre pour le call).
  - Différenciateur mis en avant, SEO de base, page statique.
  - Déploiement **Vercel** (compte membre requis), URL en ligne.
  - **Filtre e-commerce** : l'étape ne s'adresse pas aux projets e-commerce.
- **`ctp-taste` inclus dans le plugin** : moteur de design anti-slop (copie de taste-skill,
  substance intacte), utilisé par `ctp-page-de-vente`.
- **Output final complet du parcours** = le pitch + les docs `.md` + la landing page v1.

## 1.2.0

- **Étape 3 fusionnée → `ctp-branding-positionnement`** : le branding (identité,
  associations + anti-association, histoire de marque en 3 temps) rejoint le
  positionnement et le différenciateur en un seul parcours.
- **MVB (Minimum Valuable Brand)** : on pose une marque V1 suffisante pour démarrer
  en une session, puis STOP — fini les cycles de réflexion sans fin.
- **Kit visuel de base** : `ctp-branding-positionnement` produit un `brand/design-kit.md`
  (palette hex, typos, règles) — spec réutilisable pour créer ses visuels.
- **`ctp-brandkit` inclus dans le plugin** : génère les planches visuelles + concepts
  logo à partir du kit, sans aucune install séparée (le rendu d'images dépend de la
  capacité du Claude du membre).
- `ctp-positionnement` est renommé `ctp-branding-positionnement` (la donnée reste
  `positionnement/<slug>.md`).

## 1.1.0

- **Coach Zaki** — coach qui challenge au lieu de flatter (modes Actif / Sur demande).
- **Pitch SIRA** dans `ctp-export` + génération **à la demande** (« génère mon pitch »)
  sans passer par l'export complet.
- **`ctp-init`** : au 1er lancement, `ctp-parcours` crée l'arborescence du projet
  (`personas/`, `offres/`…) + injecte le bloc `CLAUDE.md` + ancre la racine
  (`ctp/project.json`).
- **Référence vivante** `ctp/REFERENCE-<slug>.md` maintenue à la fin de **chaque** étape
  (plus seulement à l'export).
- Coach Zaki **propose son mode au 1er contact** s'il est appelé hors parcours.
- Lien de publication Circle réel et centralisé (`references/collectif.md`).
- Doctrine `ctp-compliant` versionnée (signale une version plus récente).
- Métadonnées harmonisées : tous les skills en `category: tariqa-pro`, version unique.
- Correctif : Coach Zaki lisait `offre/` (singulier) au lieu de `offres/`.

## 1.0.0

- Parcours guidé : persona → offre → positionnement → voix.
- Audit de cohérence `ctp-compliant`.
- Export vérifiable `ctp-export` (scorecard + bloc copier-coller).
