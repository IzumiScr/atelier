# État du projet Atelier

Mis à jour le 30/11/2026, vérifié en entier le 27/11/2026.
Règles d'entretien : `CLAUDE.md`, partie « Mémoire du projet ».

## Où on en est

- **Étape 0 (préparation) en cours** : 0.1 à 0.4 et le système de mémoire réglés. Dépôt privé
  `atelier-prive` créé (vide, privé) le 26/11/2026.
- **Le portail actuel** (page noire, code d'accès vérifié dans le navigateur, cartes de projets dans
  `projets.js`) est en ligne sur GitHub Pages, publié depuis `main`. Il y reste jusqu'à son
  déménagement chez Cloudflare : préparé et fusionné le 27/11/2026 (voir `docs/memoire/hebergement-cloudflare.md`),
  pas encore connecté à Cloudflare.
- **Fenêtres flottantes (27/11/2026, en ligne)** : `fenetres.js` (lanceur « Applications », barre des fenêtres,
  plein écran sur téléphone, bouton retour = réduire). Une appli avec `site` en `https://` et
  `ouverture: "fenetre"` s'y ouvre ; Claude / Copilot et la sauvegarde de l'espace viendront ensuite.
- **Rien n'est encore sur le domaine** : il n'est pas acheté, aucune appli n'y est publiée.
- **Script de démarrage** (environnement cloud du propriétaire) : version revue le 29/11/2026, sans le réglage Git trop large ; lancée ici sans erreur. Remplacement sur l'autre environnement signalé par la session dédiée, à confirmer par le propriétaire.

## Décisions en vigueur

- **Hébergement (27/11/2026)** : Cloudflare pour le portail et pour toute appli qui a besoin d'un
  site. Le propriétaire a un compte avec l'offre Workers payante. GitHub Pages n'est plus la cible :
  le portail déménage (préparé et fusionné le 27/11/2026, reste à connecter) ; le changement des réglages GitHub
  attend son « validé ».
- **Domaine** : `aportatelier.fr` (un seul P, confirmé le 27/11/2026), `aportatelier.com` en secours.
  Cloudflare ne vend pas les `.fr` : acheter le `.fr` ailleurs, puis y pointer les serveurs de noms
  Cloudflare (ou prendre le `.com` chez Cloudflare). Tant qu'il n'est pas acheté : adresse provisoire.
- **Adresses** : le portail à la racine, chaque appli sur `<id>.aportatelier.fr`.
- **Demande de domaine (27/11/2026)** : à toute demande de création, d'achat ou d'adresse de domaine,
  proposer d'abord `aportatelier.fr` (un seul P ; dictée parfois déformée), `.com` en secours.
  L'achat attend le « validé » du propriétaire.
- **Deux listes** : une publique et neutre (GitHub), une privée (Cloudflare) affichée seulement après
  un code vérifié côté serveur. À ce moment-là (étape 2), le code d'accès est changé et l'empreinte
  retirée de `config.js`.
- **Verrous** : chaque appli privée a son propre verrou (Cloudflare Access, code reçu par e-mail).
- **Niveaux d'accès (0.3, décidé le 26/11/2026)** : ouvrir une appli privée demande le code du portail,
  puis un code reçu par e-mail. Le propriétaire est le seul utilisateur pour l'instant, mais il doit
  pouvoir ajouter des utilisateurs plus tard, par une invitation envoyée par e-mail (l'adresse invitée
  est ajoutée au verrou de chaque appli choisie).
- **Contrat d'une appli (0.1)** : un bloc par appli, même format dans les deux listes, fichier
  commençant par `"version": 1`.
  - Obligatoires : `id` (minuscules, sans accent, ne change jamais ; il donne le sous-domaine),
    `nom`, `etat` (`en-ligne`, `en-cours`, `a-venir`).
  - Facultatifs : `description`, `icone` (un emoji suffit), `ouverture` (`onglet` par défaut, ou
    `fenetre`), `note`, `groupe` (sans effet sur l'affichage tant qu'il n'est pas utilisé),
    `adresse` (vide en temps normal, en `https://` pour une appli hébergée ailleurs).
- **Frontière public / privé (0.2)** : règles dans `CLAUDE.md` ; un dépôt privé séparé tient la
  correspondance « appli A = … ».
- **Mémoire** : fichiers dans le dépôt et outils de Claude Code (règles dans `CLAUDE.md`), avec une
  recherche hybride et une veille des outils d'Anthropic (voir la carte ci-dessous). Routine de fin de
  session (mise à jour, note, envoi dans `main`) faite par Claude seul : accord reconfirmé le 30/11/2026.
- **Entretien automatique** : tâche planifiée « Atelier : entretien de la mémoire » (dimanche 20 h 13,
  heure de Paris, jusqu'au 26/11/2027 : ménage si le dépôt a changé, puis veille rapide ; premier mois en
  test Sonnet contre Opus, voir la carte). **En pause depuis le 26/11/2026** : ses sessions n'ont pas
  l'accès en écriture à ce dépôt ; à recréer depuis claude.ai avec ce dépôt attaché.
- **Réglages (0.4, faite le 26/11/2026)** : tous dans `config.js`, liste expliquée en tête du fichier ;
  `manifest.webmanifest` et `style.css` restent à part.
- **Plan** : étape 0 (0.5 procédures de secours, 0.6 contrôles automatiques), puis étape 1
  (portail public, Sonnet), puis étape 2 (liste privée et
  vérification du code, Opus effort élevé, avec relecture de sécurité). L'étape 2 comprend un bouton
  « Inviter quelqu'un » : adresse + applis choisies, l'e-mail d'invitation part tout seul (le verrou
  Cloudflare Access accepte une adresse mais n'envoie pas d'invitation lui-même).
- **Agents permanents** : aucun pour l'instant ; ils viendront plus tard, au moment du codage.
- **Modèles** : choix automatique du modèle et de l'effort désactivé le 27/11/2026 (règle dans
  `CLAUDE.md`) ; le propriétaire choisit lui-même. La « Prochaine action » ci-dessous date d'avant :
  ses réglages de modèle sont à revoir avec lui.

## Prochaine action

Dans une nouvelle session (dépôt Atelier seul ; `/model haiku`, `/effort xhigh`, `/advisor sonnet`) :
créer `.claude/settings.json` et le fusionner dans `main` (accord donné le 26/11/2026), puis le grand
ménage, puis la 0.5 et la 0.6. Détail : `docs/memoire/sessions/2026-11-26-echelle-et-conseiller.md`.
Note du 29/11/2026 (script de démarrage, session dédiée) : `docs/memoire/sessions/2026-11-29-script-et-session.md`.

## Questions ouvertes

- **Recommandations sans réponse** : accepter que l'historique public garde d'anciens noms ;
  procédure « code perdu » ; bulle Claude reportée.

## Propositions refusées

- 27/11/2026 : une liste de 10 idées liées aux projets en cours (il veut des idées nouvelles, sans lien).

## À faire par le propriétaire

- Acheter le domaine, le moment venu.
- Confirmer que le script de démarrage de son autre environnement cloud a bien été remplacé
  (signalé le 29/11/2026 ; détail : `docs/memoire/sessions/2026-11-30-script-et-copie-ancienne.md`).
- Recréer la tâche planifiée avec ce dépôt attaché. Accepté, à faire plus tard : Claude lira d'abord la
  documentation officielle pour donner les étapes exactes.
- Vérifier que le script de démarrage de l'autre environnement a bien été remplacé (signalé le 29/11/2026).

## À traiter plus tard

- `projets.js` contient encore des noms et des liens à retirer de la liste publique (étape 1).
- La bulle Claude prévue dans d'anciens plans n'a pas de dépôt ; deux demandes de fusion ouvertes
  dans d'autres dépôts en dépendent.
- Appli C (essai, hors portail public, ajout possible plus tard) : estimation coût / temps à
  l'étape 2. Détail dans `atelier-prive`.

## Carte des fichiers de sujet (niveau 3)

- `docs/memoire/hebergement-cloudflare.md` : déménagement du portail vers Cloudflare, construction de
  `public/`, étapes à suivre sur téléphone. Mots-clés : Cloudflare, Workers, hébergement, GitHub Pages.
- `docs/memoire/recherche.md` : comment retrouver une information dans la mémoire (carte, mots exacts,
  moteur par le sens plus tard) et comparaison des outils de mémoire. Mots-clés : recherche, sens,
  hybride, index, vecteurs, Basic Memory, Vectorize, claude-mem, Mem0, Graphiti.
- `docs/memoire/veille-anthropic.md` : veille mensuelle des outils de mémoire d'Anthropic, état connu,
  critères et marche à suivre avant installation. Mots-clés : Anthropic, veille, outil mémoire, API,
  Auto Dream, Dreaming, mise à jour.
- `docs/memoire/proprietaire.md` : habitudes du propriétaire (dictée, « validé », réponses par numéros)
  et apprentissages techniques (coût des sessions, tâche planifiée, limites). Mots-clés : propriétaire,
  habitudes, préférences, dictée, validé, coût, jetons, session, limite hebdomadaire.
- `docs/memoire/sessions/` (temporaire) : archives courtes des prochaines sessions, à condenser
  au grand ménage suivant.
- `docs/memoire/test-modeles.md` (temporaire) : test d'un mois de la tâche planifiée, Sonnet contre
  Opus, calendrier et résultats. Mots-clés : test, modèle, Sonnet, Opus, comparaison, tâche planifiée.

