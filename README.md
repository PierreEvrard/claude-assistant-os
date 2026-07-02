# Claude Assistant OS

Transforme Claude Code en assistant personnel pour ton business : gestion des emails, brief du matin, reporting Stripe, creation de contenu et memoire qui s'ameliore avec le temps.

Ce n'est pas une application : c'est un espace de travail pret a l'emploi pour Claude Code. Le dossier est le bureau de ton assistant, le fichier `CLAUDE.md` est son cerveau, le dossier `memoire/` est son experience.

## Installation

1. Clone ce depot dans un nouveau dossier sur ton ordinateur.
2. Ouvre le dossier avec Claude Code (app desktop recommandee).
3. Connecte tes comptes dans Parametres > Connecteurs : Gmail, Google Calendar, Google Drive, Stripe.
4. Lance `/onboarding` : Claude t'interviewe sur ton business et personnalise tout le systeme.

## Commandes

| Commande | Ce qu'elle fait |
| --- | --- |
| `/onboarding` | Interview initiale : ton business, ton style d'email, tes priorites |
| `/brief` | Brief du matin : emails importants, agenda, chiffres, priorites du jour |
| `/inbox` | Trie les emails non lus et prepare les brouillons de reponse dans ton style |
| `/report` | Rapport business hebdo : Stripe, activite, contenu publie |
| `/contenu` | Transforme une note ou une dictee vocale en post, newsletter ou script |
| `/memoire` | Consolide la memoire de l'assistant |

## Les 3 reflexes qui changent tout

1. **Parle au lieu de taper** : avec SuperWhisper (ou toute dictee vocale), tu donnes 5x plus de contexte a ton assistant en 5x moins de temps.
2. **Automatise avec les routines** : dans l'app desktop, planifie `/brief` chaque matin a 8h. Ton assistant travaille avant que tu sois reveille.
3. **Alimente la memoire** : corrige ton assistant quand il se trompe, il le note dans `memoire/` et ne refait pas l'erreur.

## Structure

```
CLAUDE.md    Le cerveau de l'assistant (role, regles, style, securite)
business/    Profil du business et guide de style emails
memoire/     Memoire longue duree de l'assistant
rapports/    Briefs et rapports generes
contenu/     Posts, newsletters et scripts produits
inbox/       Notes brutes et dictees a traiter
```

## Securite

L'assistant ne fait jamais d'envoi ni de suppression : il prepare des brouillons et des rapports, tu valides et executes. Les regles completes sont dans `CLAUDE.md`.
