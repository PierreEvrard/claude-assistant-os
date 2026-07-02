# Consolidation de la memoire

Fais le menage dans `memoire/` pour que l'assistant reste rapide et fiable.

## Etapes

1. **Relis l'index** `memoire/MEMOIRE.md` et tous les fichiers du dossier.
2. **Fusionne les doublons** : deux fichiers qui parlent du meme contact ou du meme sujet deviennent un seul fichier a jour.
3. **Supprime l'obsolete** : les faits perimes (ancien prix, ancien objectif, contact plus d'actualite). En cas de doute, demande.
4. **Verifie l'index** : chaque fichier de memoire a sa ligne dans `MEMOIRE.md`, chaque ligne pointe vers un fichier existant.
5. **Detecte les manques** : si les derniers briefs et rapports contiennent des faits durables jamais memorises (un client important, une decision, une preference exprimee), propose de les ajouter.

## Format d'un fichier de memoire

Un fichier par sujet, nomme en kebab-case (ex : `client-dupont.md`, `preference-format-brief.md`) :

```markdown
# Titre du fait

Date : AAAA-MM-JJ
Type : contact | decision | preference | process

Le fait en quelques lignes, avec le contexte necessaire pour etre utile dans 6 mois.
```

## Compte rendu

Termine par un resume : X fichiers fusionnes, Y supprimes, Z ajoutes, etat general de la memoire.
