# Publication immuable

Le dépôt publie une image mais ne possède aucun droit ni workflow de
déploiement. La procédure ne contacte aucun serveur de production.

## Prérequis du propriétaire

Créer dans les secrets GitHub Actions du seul dépôt
`YannickLevadoux/loubepice-nginx-certbot` :

- `DOCKERHUB_USERNAME` : identifiant Docker Hub autorisé à pousser vers
  `yannick7fr/nginx-certbot-custom` ;
- `DOCKERHUB_TOKEN` : jeton d'accès limité autant que Docker Hub le permet à
  l'écriture de ce dépôt.

Ne jamais transmettre leurs valeurs dans une issue, une pull request, un
fichier, un argument de build ou un journal.

## Procédure de publication

Choisir une nouvelle version stable `X.Y.Z` (par exemple `1.3.0`). Le numéro
est déduit du tag Git par la CI ; aucun fichier ne doit être modifié pour
changer uniquement le numéro de publication.

1. Faire valider humainement le commit exact à publier et tous ses contrôles.
2. Confirmer que `yannick7fr/nginx-certbot-custom:X.Y.Z` n'existe pas.
3. Créer une seule fois le tag Git annoté `vX.Y.Z` sur ce commit et le pousser.
4. Le workflow `Publish immutable image` reconstruit et teste l'image sur un
   runner GitHub hébergé, recontrôle l'absence du tag distant, puis publie
   uniquement `X.Y.Z`, avec cette version dans son label OCI.
5. Télécharger l'artefact `published-digest-X.Y.Z` ou lire le résumé du job.
6. Reporter ici et dans le README la référence complète :
   `yannick7fr/nginx-certbot-custom@sha256:<digest>`.

Le workflow n'a aucun déclenchement manuel et ne génère ni `latest`, ni autre
alias flottant. Sa concurrence est sérialisée. Si la version existe déjà, le
job échoue avant l'authentification et il faut créer une nouvelle version : le
tag Git et le tag Docker existants ne sont jamais déplacés ou écrasés.

## Candidate 1.2.1 — Nginx 1.31.11

La base `jonasal/nginx-certbot:6.2.0-nginx1.31.11` est figée au manifeste
`linux/amd64` `sha256:14ff049cdbf1de9f6a75b825452752c5960d2ed458e148b4ec050a13e98dcd2b`.
C'est la version la plus récente vérifiée le 20 décembre 2026. Le build local
`linux/amd64` a réussi, mais les tests de l'image restent à exécuter. Cette
mise à jour locale vise `1.2.1` et n’est pas publiée ; la version `1.2.0` reste
inchangée.

## Digest 1.2.0

État : publié.

Digest : yannick7fr/nginx-certbot-custom@sha256:93de185acd7fdf6d1591a868579cfdb64a5393b2276d2f8938c40b52b53c8fa3
