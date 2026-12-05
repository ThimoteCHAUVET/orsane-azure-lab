# Commits, branches et pull requests

Depuis la partie S0P02, je ne touche plus jamais directement à `main`. Tout passe par une branche, des commits signés et une pull request. Ce fichier explique les règles que je suis.

## Le format des messages

Chaque message de commit suit la forme `type(portée): résumé`. Le type dit ce que change le commit, la portée dit où, et le résumé dit quoi, en français, en minuscules, sans point final et en moins de 70 caractères.

| Type | Quand je l'utilise |
|---|---|
| `feat` | J'ajoute quelque chose qui marche : un contrôle, un workflow, une ressource |
| `fix` | Je corrige une erreur |
| `docs` | Je ne change que de la documentation |
| `refactor` | Je réorganise sans changer le comportement |
| `test` | J'ajoute ou je modifie un test |
| `ci` | Je touche aux workflows GitHub Actions ou à Dependabot |
| `chore` | Entretien sans effet visible (mise à jour d'outil, ménage) |
| `revert` | J'annule un commit précédent |

La portée, c'est le code de la partie quand le changement lui appartient (`s0p02`), sinon la zone du repo concernée (`conventions`, `outils`, `architecture`, `conformite`).

Quelques exemples tirés de ce repo :

```
docs(s0p02): base de la partie
feat(s0p02): gitleaks et contrôles pre-commit avant chaque commit
ci(s0p02): workflows deploy et destroy connectés par OIDC
docs(conventions): commits, branches et pull requests
```

## Les branches

Une branche par lot de travail, nommée d'après la partie, en minuscules avec des tirets : `s0p02-outillage` pour l'installation et la protection du repo, `s0p02-pipeline` pour les workflows, `s0p02-cloture` pour la documentation finale. Une fois fusionnée, la branche est supprimée, sur GitHub comme sur mon poste.

## Les pull requests

`main` n'accepte que des pull requests, et la règle vaut aussi pour moi. Comme je travaille seul, aucune approbation n'est exigée, mais je relis toujours l'onglet *Files changed* avant de fusionner. Le titre suit le même format que les commits et je remplis le modèle.

Je fusionne uniquement en *Squash and merge* : tous les commits de la branche deviennent un seul commit sur `main`, avec le titre de la pull request comme message. L'historique de `main` reste court, et le détail reste visible dans la pull request.

## La signature des commits

Chaque commit que je crée est signé avec la clé SSH de mon poste, déposée sur GitHub comme *Signing key*. Git signe tout seul grâce à `commit.gpgsign`. Sur GitHub, mes commits portent le badge *Verified*, ce qui prouve qu'ils viennent bien de moi et pas de quelqu'un qui aurait écrit mon nom dans un commit.

Un ruleset refuse tout commit non signé, sur toutes les branches. Les commits que GitHub crée lui-même, comme le commit d'un squash merge ou une pull request de Dependabot, sont signés par la clé de GitHub et passent aussi.

## Ce qui ne doit jamais être commité

Aucun mot de passe, aucune clé, aucun jeton, aucun fichier `.env`. Pas d'export brut ni de capture non masquée : les originaux restent sur mon PC, dans `exports-bruts/` et `captures-brutes/`, que Git ignore. Pas de fichier d'état Terraform non plus.

Deux barrières me protègent si j'oublie : gitleaks relit chaque commit avant qu'il soit enregistré sur mon poste, et la push protection de GitHub refuse un push qui contient un secret reconnu. Si un secret partait quand même, je le révoquerais d'abord, avant même de nettoyer l'historique.