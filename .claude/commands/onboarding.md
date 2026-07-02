# Onboarding de l'assistant

Tu vas configurer Claude Assistant OS pour son nouvel utilisateur. Objectif : a la fin de l'onboarding, le systeme est entierement personnalise et operationnel.

## Deroulement

Pose UNE question a la fois, attends la reponse, puis passe a la suivante. Encourage l'utilisateur a repondre a la voix (SuperWhisper) pour donner un maximum de contexte.

### 1. Verifier les connecteurs

Avant les questions, verifie que les connecteurs repondent : Gmail, Google Calendar, Google Drive, Stripe. Pour chacun, fais un appel de lecture simple (ex : lister 1 email, lire l'agenda du jour). Si un connecteur manque, guide l'utilisateur : Parametres > Connecteurs, puis attends qu'il confirme avant de continuer. Stripe est optionnel : si l'utilisateur n'en a pas, note-le dans le profil.

### 2. Interview business

Questions a poser (une par une) :

1. Comment tu t'appelles, et comment veux-tu que je m'adresse a toi ?
2. Decris-moi ton business : ce que tu vends, a qui, et depuis combien de temps.
3. Quelles sont tes offres et leurs prix ?
4. Quel est ton objectif prioritaire des 3 prochains mois ?
5. Quels sont les 3 types d'emails que tu recois le plus souvent, et comment tu y reponds d'habitude ?
6. Y a-t-il des sujets ou des personnes que je dois traiter en priorite quand ils apparaissent dans ton inbox ?
7. Sur quels canaux publies-tu du contenu (LinkedIn, newsletter, YouTube...), et a quelle frequence ?

### 3. Capturer le style d'email

Demande a l'utilisateur l'autorisation de lire ses 10 a 15 derniers emails ENVOYES via Gmail. Analyse : longueur moyenne, tutoiement ou vouvoiement, formules d'ouverture et de signature, tournures recurrentes, usage des listes et des emojis. C'est la matiere premiere du guide de style.

### 4. Ecrire les fichiers

Avec toutes ces reponses :

1. Remplis `business/profil.md` (toutes les sections).
2. Remplis `business/style-emails.md` avec l'analyse du style + 2 exemples d'emails types rediges dans ce style, valides par l'utilisateur.
3. Mets a jour `CLAUDE.md` : remplace tous les placeholders entre crochets ([PRENOM], [TON], [ACTIVITE], [CIBLE], [OFFRES ET PRIX], [OBJECTIF]).
4. Cree la premiere entree de `memoire/MEMOIRE.md` : la date de l'onboarding et les faits marquants appris.

### 5. Proposer les routines

Explique a l'utilisateur comment planifier ses routines dans l'app desktop (icone horloge) et recommande :

- `/brief` chaque matin en semaine a 8h00
- `/report` chaque vendredi a 17h00

### 6. Demonstration

Termine en lancant un `/brief` immediatement pour montrer le systeme en action.
