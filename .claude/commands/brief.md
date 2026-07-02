# Brief du matin

Prepare le brief quotidien. Lis d'abord `CLAUDE.md` et `memoire/MEMOIRE.md` si ce n'est pas deja fait.

## Donnees a collecter

1. **Emails** (Gmail) : les emails non lus des dernieres 24h. Identifie ceux qui demandent une action, en priorisant selon les contacts et sujets prioritaires du profil.
2. **Agenda** (Google Calendar) : les rendez-vous du jour, avec l'heure et le contexte utile (qui, pourquoi, historique en memoire si le contact est connu).
3. **Chiffres** (Stripe, si connecte) : paiements recus depuis hier, nouveaux abonnements, annulations.
4. **Inbox interne** : s'il y a des notes non traitees dans `inbox/`, mentionne-les.

## Format du brief

Court et scannable. Structure :

- **3 priorites du jour** : deduites des emails, de l'agenda et de l'objectif prioritaire du profil. Une ligne chacune.
- **Emails a traiter** : liste courte (expediteur, sujet, action attendue). Propose de lancer `/inbox` pour preparer les reponses.
- **Agenda** : les rendez-vous avec le contexte en une ligne.
- **Chiffres** : uniquement s'il y a du nouveau (encaissement, churn). Pas de tableau si rien n'a bouge.

## Sauvegarde

Enregistre le brief dans `rapports/brief-AAAA-MM-JJ.md`. Si un brief existe deja pour aujourd'hui, mets-le a jour au lieu d'en creer un deuxieme.
