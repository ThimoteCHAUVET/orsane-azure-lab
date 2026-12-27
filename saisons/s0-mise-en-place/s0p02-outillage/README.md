# S0P02 – Outillage du poste et repo GitHub

> Saison 0 – Mise en place · ✅ validée · Réalisée du 2026-11-29 au 2026-12-27

## La mission
> **De** : Nicolas, Responsable Infrastructure & Cloud · **Objet** : [Cap Cloud] Ton poste, le repo et un bouton « tout détruire »
>
> Branche ton poste sur le repo de l'équipe. Je veux qu'aucun mot de passe ne parte jamais sur GitHub, que plus personne ne pousse directement sur la branche principale, et pouvoir détruire tout ce qui traîne d'un clic, et aussi chaque nuit, sans toucher au socle.

Pour que ce soit réussi :
- [x] Les outils sont installés sur le poste et leurs versions sont notées dans le repo
- [x] Le repo est cloné sur le poste, `main` n'accepte plus que des pull requests, et le passage en public est décidé et argumenté
- [x] gitleaks bloque un faux secret avant le commit
- [x] GitHub Actions se connecte à Azure par OIDC, sans aucun secret stocké
- [x] Un workflow « destroy » supprime tous les resource groups dont le tag `ttl` n'est pas `permanent`, à la demande et chaque nuit
- [x] Les commits que je pousse sont signés et vérifiés par GitHub, et un commit non signé est refusé

## Ce que j'ai construit
Avant, je faisais tout dans le navigateur. Maintenant j'ai Ubuntu dans WSL2 sur mon PC Windows, avec le repo, Git, Azure CLI et Bicep dedans. VS Code et PowerShell 7 restent côté Windows.

Pour les secrets, il y a deux barrières. Sur mon poste, gitleaks relit chaque commit et le bloque s'il voit une clé. Côté GitHub, la push protection refuse le push si quelque chose est passé quand même. J'ai aussi verrouillé `main` : il faut une pull request, même pour moi, et tous mes commits sont signés avec ma clé SSH.

Ensuite j'ai relié GitHub à Azure sans mot de passe. Une managed identity, `id-github-shared-frc-001`, fait confiance à un seul endroit : l'environment `lab` de ce repo, réservé à `main`. Deux workflows s'en servent. `deploy` crée un resource group de test, et `destroy` supprime tout ce qui n'est pas marqué `permanent`, à la main ou tout seul une fois par jour. Je n'avais jamais écrit de workflow, donc je me suis fait aider sur ces deux-là.

J'ai fini par le [premier schéma d'architecture](../../../docs/architecture/01-s0-socle.drawio.svg) du lab et une page qui relie la saison à [ISO 27001](../../../docs/conformite/iso27001.md).

👉 Le pas-à-pas avec captures : [guide.md](guide.md)

## Les preuves
| Critère | Preuve | Résultat |
|---|---|---|
| 1. Outils et versions | [outillage.md](../../../docs/outillage.md), [00b](captures/00b-pwsh-modules.png), [00c](captures/00c-outils-ubuntu.png) | ✅ Relevé du 5 décembre 2026 |
| 2. `main` protégée, repo public argumenté | [05](captures/05-push-main-refuse.png), [06](captures/06-rulesets.png), [07](captures/07-pr-fusionnee.png), [README du repo](../../../README.md#sécurité-de-ce-repo) | ✅ Push direct refusé, tout passe par une pull request |
| 3. Faux secret bloqué | [01](captures/01-gitleaks-historique.png), [02](captures/02-faux-secret-bloque.png), [04](captures/04-protections-repo-2.png) | ✅ Commit refusé, aucune fuite dans l'historique |
| 4. Connexion par OIDC | [08](captures/08-identite-contributor.png), [09](captures/09-environment-lab.png), [10](captures/10-federated-credential.png), [11](captures/11-deploy-oidc.png), [export de l'identité](../../../platform/rbac/s0p02-id-github.json) | ✅ Connexion réussie, aucun mot de passe Azure |
| 5. Destruction à la demande et planifiée | [12](captures/12-destroy-simulation.png), [13](captures/13-destroy-nuit.png), [14](captures/14-socle-intact.png), [destroy.yml](../../../.github/workflows/destroy.yml) | ✅ Le groupe de test disparaît, le socle reste |
| 6. Commits signés | [05b](captures/05b-commit-non-signe-refuse.png), [06](captures/06-rulesets.png), [07b](captures/07b-commits-verifies.png), [commits.md](../../../docs/conventions/commits.md) | ✅ Badge *Verified*, commit non signé refusé |

## Ce qui a coincé et comment je l'ai résolu
La plus belle bêtise : j'ai créé l'identité du pipeline avec des tirets bas, `id_github_…` au lieu de `id-github-…`. Azure ne dit rien, et le nom d'une managed identity ne se change pas. J'ai dû enlever le lock du socle, la supprimer, remettre le lock et tout refaire. L'alerte de suppression de lock m'est bien arrivée, c'est toujours ça.

Et ça m'est retombé dessus un peu plus tard. Mon premier `deploy` a planté avec `AADSTS700016`, « application not found ». Le secret `AZURE_CLIENT_ID` contenait encore l'identifiant de l'identité supprimée. J'ai mis le nouveau, relancé, et c'est passé.

Le `destroy` de la nuit, je l'ai attendu pour rien. Prévu à 02:17 UTC, il est arrivé à 13:25. Les jours suivants, il est passé vers 8 h ou 9 h. GitHub lance les tâches planifiées quand il a de la place, et on ne peut rien y faire.

Après mon test de faux secret, j'ai supprimé le fichier mais il était encore dans l'index de Git. Le commit d'après, qui n'avait rien à voir, s'est fait bloquer par gitleaks. Sur le moment j'ai pas compris, mais au moins le contrôle marche.

J'ai aussi perdu du temps sur des détails :
- le premier `wsl --install` n'avait pas installé Ubuntu, il a fallu le relancer après le redémarrage ;
- `Install-PSResource` plantait à cause d'un nouveau dépôt de Microsoft, j'ai forcé la PowerShell Gallery ;
- dans mon export JSON, les tags sortaient vides, parce que PowerShell ne sait pas convertir cet objet tel quel ;
- mon schéma avait un fond transparent, donc illisible sur GitHub en mode sombre.

## Ce que j'ai appris
Avec OIDC, il n'y a rien à voler. GitHub prouve qui il est avec un jeton qui ne sert que quelques minutes, et Azure vérifie que ça vient du bon repo et du bon environment.

Un contrôle, il faut le voir refuser quelque chose au moins une fois. Sinon on ne sait pas s'il marche.

Une suppression automatique, ça se lance d'abord en simulation. Et il faut penser à ce qui n'a pas de tag du tout, parce que « pas permanent » et « pas de tag », ce n'est pas pareil.

Après un squash merge, Git croit que la branche n'a pas été fusionnée. `git branch -D` règle ça, une fois qu'on a vérifié sur GitHub.

## Coût
0 €. La managed identity est gratuite, le groupe de test était vide et les minutes de GitHub Actions ne sont pas facturées sur un repo public.

## Dans une vraie banque
Le code vivrait dans un repo privé d'entreprise, sur une organisation GitHub ou Azure DevOps avec authentification unique et revue obligatoire par une deuxième personne. Les déploiements passeraient par des environnements séparés avec validation, et l'identité du pipeline n'aurait qu'un rôle taillé sur mesure, jamais Contributor sur tout un abonnement. La destruction automatique ne dépendrait pas non plus d'une planification GitHub qui arrive quand elle veut : elle tournerait dans Azure, avec une alerte si rien ne s'est lancé.
