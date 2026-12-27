# S0P02 – Le pas-à-pas : outiller le poste et relier GitHub à Azure

Voilà comment j'ai préparé mon PC, protégé le repo et branché GitHub Actions sur Azure sans aucun mot de passe. C'est dans l'ordre où je l'ai fait, avec les endroits où je me suis planté.

Quelques remarques avant de commencer :
- J'ai fait tout ça en décembre 2026. GitHub et le portail Azure bougent souvent, certains menus ont pu changer.
- Remplace `<pseudo>` par ton pseudo GitHub, et `orsane-azure-lab` par le nom de ton repo.
- Il faut avoir fini [S0P01](../s0p01-securisation/) : les policies, les tags et le resource group du socle servent ici.

Il te faut un PC sous Windows 11, un compte GitHub gratuit et l'abonnement Azure de S0P01. Compte une journée. Ça ne coûte rien.

Les documents qui vont avec : [mes outils et leurs versions](../../../docs/outillage.md), [mes règles pour les commits](../../../docs/conventions/commits.md), [le schéma du socle](../../../docs/architecture/01-s0-socle.drawio.svg).

## Les étapes

1. [Installer Ubuntu dans Windows](#1-installer-ubuntu-dans-windows)
2. [Installer les outils côté Windows](#2-installer-les-outils-côté-windows)
3. [Installer les outils côté Ubuntu](#3-installer-les-outils-côté-ubuntu)
4. [Créer une clé SSH pour se connecter et signer](#4-créer-une-clé-ssh-pour-se-connecter-et-signer)
5. [Cloner le repo et créer une branche](#5-cloner-le-repo-et-créer-une-branche)
6. [Brancher gitleaks sur chaque commit](#6-brancher-gitleaks-sur-chaque-commit)
7. [Tester avec un faux secret](#7-tester-avec-un-faux-secret)
8. [Rendre le repo public](#8-rendre-le-repo-public)
9. [Activer les protections de GitHub](#9-activer-les-protections-de-github)
10. [Protéger main et exiger des commits signés](#10-protéger-main-et-exiger-des-commits-signés)
11. [Faire une pull request](#11-faire-une-pull-request)
12. [Créer l'identité du pipeline](#12-créer-lidentité-du-pipeline)
13. [Créer l'environment GitHub](#13-créer-lenvironment-github)
14. [Dire à Azure de faire confiance à GitHub](#14-dire-à-azure-de-faire-confiance-à-github)
15. [Écrire le workflow deploy](#15-écrire-le-workflow-deploy)
16. [Écrire le workflow destroy](#16-écrire-le-workflow-destroy)
17. [Tester la connexion et la destruction](#17-tester-la-connexion-et-la-destruction)
18. [Relire et exporter en PowerShell](#18-relire-et-exporter-en-powershell)
19. [Dessiner le schéma et faire le point ISO 27001](#19-dessiner-le-schéma-et-faire-le-point-iso-27001)

---

## 1. Installer Ubuntu dans Windows

1. Ouvre PowerShell en administrateur et lance :
   ```powershell
   wsl --install -d Ubuntu-24.04
   ```
2. Redémarre si Windows le demande.
3. Au premier lancement, Ubuntu demande un nom d'utilisateur et un mot de passe. Rien ne s'affiche quand tu tapes le mot de passe, c'est normal. Range-le dans ton gestionnaire de mots de passe.
4. Vérifie, dans PowerShell :
   ```powershell
   wsl --list --verbose
   ```
5. Dans Ubuntu, mets le système à jour :
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   ```
6. Donne ton identité à Git. L'adresse `noreply` se trouve dans GitHub > Settings > Emails :
   ```bash
   git config --global user.name "<pseudo>"
   git config --global user.email "<id>+<pseudo>@users.noreply.github.com"
   git config --global init.defaultBranch main
   ```

Piège : après le redémarrage, je n'avais aucun Ubuntu, juste l'erreur `WSL_E_DISTRO_NOT_FOUND`. La première commande n'avait installé que WSL lui-même. J'ai lancé `wsl --update`, puis refait la commande de l'étape 1, et Ubuntu est arrivé.

![Ubuntu installé dans WSL](captures/00-wsl-installe.png)
![Configuration de Git](captures/00a-ubuntu-git-config.png)

### Pourquoi ce réglage

Les machines de GitHub Actions tournent sous Ubuntu. En travaillant sur le même système, ce qui marche chez moi marche dans le pipeline. Et je n'ai pas à me battre avec les fins de ligne de Windows.

L'adresse `noreply`, c'est parce que chaque commit garde ton adresse pour toujours, visible par tout le monde sur un repo public. Celle-là relie le commit à ton compte sans donner ta vraie boîte mail.

---

## 2. Installer les outils côté Windows

1. Dans PowerShell :
   ```powershell
   winget install Microsoft.VisualStudioCode
   winget install Microsoft.PowerShell
   ```
2. Ouvre PowerShell 7 : tape `pwsh`, ou choisis le profil « PowerShell » dans Windows Terminal. Pas « Windows PowerShell », qui est l'ancien 5.1.
3. Installe les modules Azure et Microsoft Graph :
   ```powershell
   Install-PSResource -Name Az -Scope CurrentUser -Repository PSGallery -TrustRepository
   Install-PSResource -Name Microsoft.Graph -Scope CurrentUser -Repository PSGallery -TrustRepository
   ```
4. Vérifie :
   ```powershell
   $PSVersionTable.PSVersion
   Get-InstalledPSResource Az, Microsoft.Graph
   ```
5. Dans VS Code, installe les extensions WSL, Bicep, PowerShell, GitHub Actions, Azure Resources et Draw.io Integration.

Piège : sans `-Repository PSGallery`, l'installation plantait avec une `NullReferenceException`. PowerShell 7.7 interroge aussi un nouveau dépôt de Microsoft, et c'est lui qui répondait de travers.

![PowerShell 7 et ses modules](captures/00b-pwsh-modules.png)

### Pourquoi ce réglage

Windows PowerShell 5.1 fait partie de Windows et on ne l'enlève pas. PowerShell 7 s'installe à côté, c'est un autre programme. Tout ce que je fais en PowerShell dans le lab, je le fais dans le 7.

`-Scope CurrentUser` installe pour ton compte seulement, donc pas besoin d'être administrateur. `-TrustRepository` fait confiance à la galerie pour cette commande, sans changer le réglage pour toujours.

---

## 3. Installer les outils côté Ubuntu

1. Azure CLI : suis la page de Microsoft [Install the Azure CLI on Linux](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?view=azure-cli-latest), partie Ubuntu, version pas à pas.
2. Bicep :
   ```bash
   az bicep install
   ```
3. pre-commit :
   ```bash
   sudo apt install -y pipx
   pipx ensurepath
   pipx install pre-commit
   ```
4. Ferme et rouvre le terminal.
5. gitleaks, en vérifiant le fichier téléchargé :
   ```bash
   VER=8.30.1
   cd /tmp
   curl -sSLO https://github.com/gitleaks/gitleaks/releases/download/v${VER}/gitleaks_${VER}_linux_x64.tar.gz
   curl -sSLO https://github.com/gitleaks/gitleaks/releases/download/v${VER}/gitleaks_${VER}_checksums.txt
   sha256sum --ignore-missing -c gitleaks_${VER}_checksums.txt
   tar -xzf gitleaks_${VER}_linux_x64.tar.gz gitleaks
   sudo install -m 0755 gitleaks /usr/local/bin/gitleaks
   ```
6. Vérifie que tout répond :
   ```bash
   az version
   az bicep version
   pre-commit --version
   gitleaks version
   ```

![Les outils côté Ubuntu](captures/00c-outils-ubuntu.png)

Mes versions sont notées dans [outillage.md](../../../docs/outillage.md).

### Pourquoi ce réglage

Microsoft propose aussi un script d'installation en une ligne. Je préfère la version pas à pas : on voit ce qui est ajouté, et Azure CLI se met à jour avec le reste d'Ubuntu.

pipx installe pre-commit dans son coin, parce qu'Ubuntu 24.04 refuse qu'on touche à son Python. Et `sha256sum` compare le fichier avec l'empreinte publiée par le projet. S'il n'affiche pas `OK`, on ne l'installe pas.

---

## 4. Créer une clé SSH pour se connecter et signer

1. Dans Ubuntu, crée la clé. Accepte l'emplacement proposé et mets une phrase de passe :
   ```bash
   ssh-keygen -t ed25519 -C "orsane-lab-poste"
   ```
2. Affiche la partie publique et copie-la :
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
3. GitHub > ton avatar > Settings > SSH and GPG keys > New SSH key. Titre `poste-lab-wsl`, type Authentication Key, colle la clé.
4. Recommence avec la même clé, type Signing Key.
5. Teste la connexion. GitHub doit répondre « Hi » suivi de ton pseudo :
   ```bash
   ssh -T git@github.com
   ```
6. Pour ne pas retaper la phrase de passe à chaque fois :
   ```bash
   sudo apt install -y keychain
   echo 'eval "$(keychain --quiet --eval id_ed25519)"' >> ~/.bashrc
   ```
7. Dis à Git de signer tous tes commits avec cette clé :
   ```bash
   git config --global gpg.format ssh
   git config --global user.signingkey ~/.ssh/id_ed25519.pub
   git config --global commit.gpgsign true
   ```
8. Pour que Git sache aussi vérifier tes signatures sur ton poste :
   ```bash
   echo "$(git config user.email) $(cat ~/.ssh/id_ed25519.pub)" > ~/.ssh/allowed_signers
   git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
   ```

Au tout premier `ssh -T`, on te demande si tu fais confiance à GitHub. Compare l'empreinte affichée avec celle que GitHub publie dans sa documentation avant de répondre `yes`.

![La même clé, déposée deux fois](captures/00d-cles-ssh-github.png)

### Pourquoi ce réglage

La clé a deux moitiés. La privée reste sur ton PC, la publique va sur GitHub, et aucun mot de passe ne circule. La phrase de passe chiffre la moitié privée : sans elle, il suffirait de copier le fichier pour pousser du code à ta place.

Signer, c'est une autre histoire. Dans un commit, le nom et l'adresse sont du simple texte, n'importe qui peut écrire les tiens. La signature prouve que le commit a été fait avec ta clé, et GitHub affiche alors *Verified*.

---

## 5. Cloner le repo et créer une branche

1. Clone le repo dans le dossier Linux, avec l'adresse SSH :
   ```bash
   mkdir -p ~/lab && cd ~/lab
   git clone git@github.com:<pseudo>/orsane-azure-lab.git
   cd orsane-azure-lab
   code .
   ```
2. Vérifie en bas à gauche de VS Code : tu dois lire « WSL: Ubuntu-24.04 ».
3. Crée une branche pour ton travail :
   ```bash
   git switch -c s0p02-outillage
   ```
4. Ajoute un fichier `.gitattributes`, pour garder les mêmes fins de ligne partout :
   ```gitattributes
   * text=auto eol=lf

   *.png binary
   *.jpg binary
   *.pdf binary
   *.zip binary
   ```
5. Commite :
   ```bash
   git add .gitattributes
   git commit -m "docs(s0p02): base de la partie"
   ```

J'en ai profité pour écrire [outillage.md](../../../docs/outillage.md) et [mes règles de commits](../../../docs/conventions/commits.md), avec un commit par sujet.

![VS Code ouvert sur Ubuntu](captures/00e-vscode-wsl.png)
![La branche et le premier commit](captures/00f-branche-et-commit.png)
![Les commits de la branche](captures/00g-git-log.png)

### Pourquoi ce réglage

Le repo est dans `~/lab` et pas dans `C:\`. Les fichiers Windows vus depuis Ubuntu sont lents et leurs droits sont bizarres, ce qui gêne les contrôles de l'étape suivante.

Une branche par lot de travail, comme ça `main` reste propre pendant que je bricole. Les messages suivent la forme `type(portée): résumé`, on comprend l'historique sans ouvrir les fichiers.

---

## 6. Brancher gitleaks sur chaque commit

1. Crée `.pre-commit-config.yaml` à la racine du repo :
   ```yaml
   repos:
     - repo: https://github.com/gitleaks/gitleaks
       rev: v8.30.0
       hooks:
         - id: gitleaks

     - repo: https://github.com/pre-commit/pre-commit-hooks
       rev: v6.0.0
       hooks:
         - id: detect-private-key
         - id: check-added-large-files
           args: ["--maxkb=2048"]
         - id: check-merge-conflict
         - id: check-yaml
         - id: check-json
   ```
2. Installe le contrôle dans ton clone et lance-le une fois sur tout le repo :
   ```bash
   pre-commit install
   git add .pre-commit-config.yaml
   pre-commit run --all-files
   ```
3. Vérifie que ton [.gitignore](../../../.gitignore) écarte les fichiers sensibles : `.env`, clés, exports bruts, captures non masquées.
4. Commite :
   ```bash
   git commit -m "feat(s0p02): gitleaks et contrôles pre-commit avant chaque commit"
   ```
5. Scanne tout ce qui est déjà dans l'historique :
   ```bash
   gitleaks git -v
   ```

`pre-commit install` est à refaire sur chaque nouveau clone. Le contrôle vit dans le dossier `.git`, qui n'est jamais envoyé sur GitHub.

![Tous les contrôles passent](captures/00h-pre-commit-passed.png)
![Aucune fuite dans l'historique](captures/01-gitleaks-historique.png)

### Pourquoi ce réglage

gitleaks cherche ce qui ressemble à une clé ou à un jeton. S'il en trouve, le commit n'a pas lieu, donc le secret n'entre jamais dans l'historique. C'est important, parce que supprimer un fichier plus tard ne l'enlève pas des anciens commits.

Le scan complet de la fin, je l'ai fait avant de rendre le repo public. Le contrôle automatique ne regarde que les nouveaux commits, pas ce qui date d'avant.

---

## 7. Tester avec un faux secret

1. Fabrique un faux jeton GitHub. Jamais un vrai, même expiré :
   ```bash
   echo "token = \"ghp_$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 36)\"" > test-faux-secret.txt
   ```
2. Essaie de le commiter :
   ```bash
   git add test-faux-secret.txt
   git commit -m "test"
   ```
3. Le commit doit être refusé, avec la règle `github-pat`.
4. Nettoie, dans cet ordre :
   ```bash
   git restore --staged test-faux-secret.txt
   rm test-faux-secret.txt
   git status
   ```

Piège : la première fois, j'ai fait seulement le `rm`. Le fichier avait disparu du disque, mais Git l'avait encore en préparation. Mon commit suivant, sur un tout autre sujet, s'est fait bloquer par gitleaks et j'ai mis un moment à comprendre pourquoi.

![Le faux secret bloqué](captures/02-faux-secret-bloque.png)

### Pourquoi ce réglage

Un contrôle que je n'ai jamais vu refuser quelque chose, je ne peux pas compter dessus. Le jeton GitHub est pratique pour tester, sa forme est toujours la même. Un mot de passe quelconque, lui, pourrait passer : il ne ressemble à rien de particulier.

Et on peut toujours sauter ce contrôle avec `--no-verify`. Il protège des erreurs, pas de quelqu'un qui force. C'est pour ça qu'il y a une deuxième barrière côté GitHub.

---

## 8. Rendre le repo public

1. Pousse ta branche :
   ```bash
   git push -u origin s0p02-outillage
   ```
2. GitHub > ton avatar > Settings > Emails : coche « Keep my email addresses private » et « Block command line pushes that expose my email ».
3. Dans le repo : Settings > General, tout en bas, Danger Zone > Change repository visibility > Change to public.

![Le repo est public](captures/03-repo-public.png)

### Pourquoi ce réglage

Avec un compte GitHub gratuit, les protections de `main`, la push protection et les règles d'environment n'existent que sur un repo public. En privé, il faudrait payer.

Ce qu'on risque, c'est surtout de publier un secret par erreur, et il y a maintenant plusieurs barrières contre ça. Le reste, comme le nom de mes ressources ou mes règles, tout le monde peut le lire. Pour un lab ça me va. Une vraie banque ne le ferait pas.

---

## 9. Activer les protections de GitHub

1. Repo > Settings > Advanced Security. Active :
   - Private vulnerability reporting
   - Dependabot alerts et Dependabot security updates
   - Secret Protection, puis Push protection
2. Settings > Actions > General :
   - Allow `<pseudo>`, and select non-`<pseudo>`, actions and reusable workflows
   - Allow actions created by GitHub
   - dans la liste des actions autorisées : `azure/*`
   - Require approval for all external contributors
   - Workflow permissions : Read repository contents and packages permissions
   - laisse décoché Allow GitHub Actions to create and approve pull requests
3. Clique sur Save sous chaque bloc.
4. Settings > General > Pull Requests : garde seulement Allow squash merging, et coche Automatically delete head branches.
5. Ajoute `.github/dependabot.yml` :
   ```yaml
   version: 2
   updates:
     - package-ecosystem: "github-actions"
       directory: "/"
       schedule:
         interval: "weekly"
       commit-message:
         prefix: "ci"
   ```
6. Commite et pousse :
   ```bash
   git add .github/dependabot.yml
   git commit -m "ci(s0p02): mises à jour des actions par Dependabot"
   git push
   ```

Dependabot a échoué chez moi les deux premières semaines. Il n'y avait encore aucun workflow à surveiller, c'est sûrement pour ça. Une fois `deploy` et `destroy` en place, il est passé au vert.

![Dependabot](captures/04-protections-repo.png)
![Secret Protection et push protection](captures/04-protections-repo-2.png)
![Les actions autorisées](captures/04b-actions-permissions.png)
![Droits des workflows](captures/04b-actions-permissions-2.png)

### Pourquoi ce réglage

La push protection refait le travail de gitleaks, mais chez GitHub. Même si le contrôle du poste a été sauté, un jeton connu est refusé au moment du push.

Une action, c'est du code écrit par quelqu'un d'autre qui tourne avec les droits de mon pipeline. Je n'autorise donc que celles de GitHub et d'Azure. Et comme le repo est public, n'importe qui peut proposer une pull request qui modifie un workflow : je veux dire oui avant qu'il se lance.

---

## 10. Protéger main et exiger des commits signés

1. Repo > Settings > Rules > Rulesets > New ruleset > New branch ruleset :
   - Ruleset Name : `protection-main`
   - Enforcement status : Active
   - Bypass list : vide
   - Target branches : Include default branch
   - Restrict deletions
   - Require a pull request before merging, avec 0 dans Required approvals
   - Block force pushes
2. Create.
3. Crée un deuxième ruleset :
   - Ruleset Name : `commits-signes`
   - Enforcement status : Active
   - Bypass list : vide
   - Target branches : Include all branches
   - Require signed commits seulement
4. Create.
5. Teste un push direct sur `main` :
   ```bash
   git switch main
   PRE_COMMIT_ALLOW_NO_CONFIG=1 git commit --allow-empty -m "test"
   git push origin main
   ```
6. GitHub doit refuser avec `GH013`. Annule :
   ```bash
   git reset --hard origin/main
   git switch s0p02-outillage
   ```
7. Teste un commit non signé :
   ```bash
   git switch -c test-signature
   git commit --allow-empty --no-gpg-sign -m "test"
   git push -u origin test-signature
   ```
8. Refusé aussi. Supprime la branche de test :
   ```bash
   git switch s0p02-outillage
   git branch -D test-signature
   ```

Piège : au premier essai, `git push` me répondait « Everything up-to-date ». J'avais modifié un fichier sans le commiter, donc il n'y avait rien à envoyer. Avec `--allow-empty`, on fait un commit vide et le test est propre. Le `PRE_COMMIT_ALLOW_NO_CONFIG=1` sert parce que le fichier de config des contrôles n'était pas encore sur `main`.

![Les deux rulesets](captures/06-rulesets.png)
![Le détail de protection-main](captures/06b-ruleset-protection-main.png)
![Push direct refusé](captures/05-push-main-refuse.png)
![Commit non signé refusé](captures/05b-commit-non-signe-refuse.png)

### Pourquoi ce réglage

La liste de bypass est vide, donc la règle vaut aussi pour moi. Si je m'y ajoutais, elle ne protégerait plus personne, je suis seul sur ce repo. Zéro approbation pour la même raison : GitHub interdit d'approuver sa propre pull request, je serais coincé.

Les commits signés, je les exige partout et pas seulement sur `main`. Quand on fusionne en squash, c'est GitHub qui crée le commit final et qui le signe. Une règle limitée à `main` passerait donc toujours, sans rien prouver sur mes commits à moi.

---

## 11. Faire une pull request

1. Sur GitHub, clique sur Compare & pull request. Base `main`, compare `s0p02-outillage`.
2. Donne un titre au format des commits, remplis le modèle, puis Create pull request.
3. Relis l'onglet Files changed.
4. Squash and merge, puis Confirm squash and merge.
5. Remets ton poste à jour :
   ```bash
   git switch main
   git pull
   git branch -D s0p02-outillage
   git fetch --prune
   ```
6. Crée la branche suivante :
   ```bash
   git switch -c s0p02-pipeline
   ```

Piège : `git branch -d` refuse de supprimer la branche, soi-disant qu'elle n'est pas fusionnée. Le squash a fabriqué un nouveau commit, Git ne reconnaît pas les anciens. Vérifie sur GitHub que la pull request est bien *Merged*, puis utilise le `-D` majuscule.

![La pull request ouverte](captures/07a-pr-ouverture.png)
![La pull request fusionnée](captures/07-pr-fusionnee.png)
![Des commits tous vérifiés](captures/07b-commits-verifies.png)

### Pourquoi ce réglage

Tout seul, une pull request peut sembler inutile. Mais elle garde la trace de ce qui a changé et pourquoi, et elle m'oblige à relire avant de fusionner. Le squash laisse un seul commit par lot sur `main`, et le détail reste visible dans la pull request.

---

## 12. Créer l'identité du pipeline

Avec `adm-thimote`, dans une fenêtre privée.

1. Portail Azure > Managed Identities > Create :
   - Subscription : `sub-orsane-lab-001`
   - Resource group : `rg-platform-shared-frc-001`
   - Region : France Central
   - Name : `id-github-shared-frc-001`
   - Isolation scope : None
2. Onglet Tags, mets les 8 tags :

   | Name | Value |
   |---|---|
   | `env` | `shared` |
   | `workload` | `platform` |
   | `owner` | `infra-cloud` |
   | `costCenter` | `dsi-infra-cloud` |
   | `saison` | `S0` |
   | `partie` | `S0P02` |
   | `dataClass` | `interne` |
   | `ttl` | `permanent` |

3. Review + create. Relis le nom lettre par lettre, puis Create.
4. Subscriptions > `sub-orsane-lab-001` > Access control (IAM) > Add > Add role assignment.
5. Onglet Privileged administrator roles > Contributor > Next.
6. Managed identity > Select members > `id-github-shared-frc-001`, puis Review + assign.
7. Attends l'alerte `alert-role-assignment` : elle doit arriver dans les 10 minutes.
8. Sur la page Overview de l'identité, note le Client ID dans ton gestionnaire de mots de passe.

Piège : j'avais tapé `id_github_…` avec des tirets bas. Azure l'a accepté sans rien dire, et ce nom ne se modifie pas. Comme l'identité est dans le resource group verrouillé, j'ai dû retirer le lock, la supprimer, remettre le lock et recommencer. Prends vraiment dix secondes pour relire le nom.

![L'identité est Contributor](captures/08-identite-contributor.png)

### Pourquoi ce réglage

Une managed identity, c'est un compte pour un programme. Elle n'a pas de mot de passe, donc je ne risque pas de le perdre ou de le publier. Il en existe deux sortes : celle qui est liée à une seule ressource et disparaît avec elle, et celle qui vit toute seule. Pour GitHub, il faut la seconde.

Contributor peut créer et supprimer des ressources, mais pas donner des droits ni enlever un lock. Le socle est donc à l'abri, même si le pipeline fait n'importe quoi.

---

## 13. Créer l'environment GitHub

1. Repo > Settings > Environments > New environment : `lab`, puis Configure environment.
2. Deployment branches and tags : Selected branches and tags > Add deployment branch or tag rule > `main`.
3. Ne coche pas Required reviewers.
4. Environment secrets > Add environment secret, trois fois :

   | Nom | Où trouver la valeur |
   |---|---|
   | `AZURE_CLIENT_ID` | Portail > l'identité > Overview > Client ID |
   | `AZURE_TENANT_ID` | Centre d'administration Entra > Overview > Tenant ID |
   | `AZURE_SUBSCRIPTION_ID` | Portail > Subscriptions > Overview |

![L'environment lab](captures/09-environment-lab.png)

### Pourquoi ce réglage

L'environment, c'est la porte d'entrée vers Azure. Seul un workflow lancé depuis `main` peut y entrer, et seul celui-là lit les trois valeurs.

Ces valeurs ne sont pas des mots de passe, on ne peut rien faire avec toutes seules. Mais les journaux d'un repo public sont publics aussi. Rangées en secrets, GitHub les remplace par des étoiles. En variables, elles s'afficheraient en clair.

Je n'ai pas mis d'approbateur, sinon la destruction de la nuit attendrait un clic que personne ne ferait.

---

## 14. Dire à Azure de faire confiance à GitHub

1. Ouvre `https://api.github.com/repos/<pseudo>/orsane-azure-lab` dans ton navigateur. Note deux nombres : `id` (le repo) et `owner` > `id` (ton compte).
2. Portail > `id-github-shared-frc-001` > Settings > Federated credentials > Add Credential.
3. Federated credential scenario : Other, celui du fournisseur OpenID Connect externe. Pas celui de GitHub.
4. Issuer URL : `https://token.actions.githubusercontent.com`
5. Type : Subject Identifier.
6. Value, avec les majuscules exactes de ton pseudo :
   ```
   repo:<pseudo>@<id du compte>/orsane-azure-lab@<id du repo>:environment:lab
   ```
7. Name : `fc-github-env-lab`
8. Audience : laisse `api://AzureADTokenExchange`.
9. Add.

![Le formulaire rempli](captures/10a-federated-credential-formulaire.png)
![La federated credential](captures/10-federated-credential.png)

### Pourquoi ce réglage

C'est ici que tout se joue. Quand le workflow se lance, GitHub lui donne un jeton signé qui dit de quel repo et de quel environment il vient. Azure regarde qui a émis ce jeton, pour qui il est fait, et si le sujet est exactement celui que j'ai écrit. Si oui, il rend un vrai jeton Azure, valable peu de temps. Aucun mot de passe n'est stocké nulle part.

Les nombres dans le sujet, c'est nouveau. Les repos créés après le 15 juillet 2026 les ont d'office. Avant, il n'y avait que des noms, et quelqu'un qui récupérait un nom abandonné pouvait se faire passer pour l'ancien repo. Ces nombres sont publics, pas besoin de les cacher. Je n'ai pas pris le scénario GitHub du portail parce que j'avais peur qu'il écrive l'ancien format.

Et je n'ai créé aucune confiance pour les pull requests. Sur un repo public, tout le monde peut en ouvrir une.

---

## 15. Écrire le workflow deploy

Crée `.github/workflows/deploy.yml` :

```yaml
name: deploy

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    name: Créer le resource group de test
    runs-on: ubuntu-latest
    environment: lab
    steps:
      - name: Connexion à Azure par OIDC
        uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Création de rg-s0p02-test-frc-001
        run: |
          az group create \
            --name rg-s0p02-test-frc-001 \
            --location francecentral \
            --tags env=test workload=pipeline owner=infra-cloud costCenter=dsi-infra-cloud \
                   saison=S0 partie=S0P02 dataClass=interne ttl=$(date +%F) \
            -o none
          echo "Resource group rg-s0p02-test-frc-001 créé, ttl=$(date +%F)" >> "$GITHUB_STEP_SUMMARY"
```

### Pourquoi ce réglage

`workflow_dispatch` veut dire qu'on le lance à la main. `id-token: write` autorise le workflow à demander son jeton à GitHub : sans cette ligne, la connexion échoue. `environment: lab` le fait passer par la porte de l'étape 13.

Les 8 tags sont là parce que ma policy refuse un resource group qui ne les a pas, même quand c'est un robot qui le crée. Et `-o none` évite d'afficher l'ID de l'abonnement dans un journal que tout le monde peut lire.

---

## 16. Écrire le workflow destroy

1. Crée `.github/workflows/destroy.yml` :

   ```yaml
   name: destroy

   on:
     workflow_dispatch:
       inputs:
         simulation:
           description: "Simulation : afficher ce qui serait supprimé, sans rien supprimer"
           type: boolean
           default: true
     schedule:
       - cron: "17 2 * * *"

   permissions:
     id-token: write
     contents: read

   concurrency:
     group: destroy
     cancel-in-progress: false

   jobs:
     destroy:
       name: Détruire les resource groups non permanents
       runs-on: ubuntu-latest
       environment: lab
       steps:
         - name: Connexion à Azure par OIDC
           uses: azure/login@v3
           with:
             client-id: ${{ secrets.AZURE_CLIENT_ID }}
             tenant-id: ${{ secrets.AZURE_TENANT_ID }}
             subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

         - name: Suppression des resource groups dont le ttl n'est pas permanent
           env:
             EVENEMENT: ${{ github.event_name }}
             SIMULATION: ${{ inputs.simulation }}
           run: |
             set -euo pipefail

             if [ "$EVENEMENT" = "schedule" ] || [ "$SIMULATION" = "false" ]; then
               MODE="réel"
             else
               MODE="simulation"
             fi

             A_SUPPRIMER=$(az group list --query "[?tags.ttl && tags.ttl != 'permanent'].name" -o tsv)
             SANS_TTL=$(az group list --query "[?!tags.ttl].name" -o tsv)

             {
               echo "## Destruction : mode $MODE"
               echo ""
               echo "Déclencheur : $EVENEMENT"
               echo ""
               echo "### Resource groups à supprimer"
               if [ -z "$A_SUPPRIMER" ]; then echo "Aucun."; else for rg in $A_SUPPRIMER; do echo "- $rg"; done; fi
               echo ""
               echo "### Ignorés car sans tag ttl"
               if [ -z "$SANS_TTL" ]; then echo "Aucun."; else for rg in $SANS_TTL; do echo "- $rg"; done; fi
               echo ""
             } >> "$GITHUB_STEP_SUMMARY"

             if [ "$MODE" = "simulation" ]; then
               echo "Simulation : rien n'a été supprimé." >> "$GITHUB_STEP_SUMMARY"
               exit 0
             fi

             ECHECS=0
             echo "### Résultat" >> "$GITHUB_STEP_SUMMARY"
             for rg in $A_SUPPRIMER; do
               if az group delete --name "$rg" --yes; then
                 echo "- $rg supprimé" >> "$GITHUB_STEP_SUMMARY"
               else
                 echo "- $rg : échec de la suppression" >> "$GITHUB_STEP_SUMMARY"
                 ECHECS=1
               fi
             done
             exit $ECHECS
   ```
2. Commite les deux workflows et pousse :
   ```bash
   git add .github/workflows
   git commit -m "ci(s0p02): workflows deploy et destroy connectés par OIDC"
   git push -u origin s0p02-pipeline
   ```
3. Ouvre une pull request et fusionne-la, comme à l'étape 11. Le bouton pour lancer un workflow n'apparaît que quand le fichier est sur `main`.

### Pourquoi ce réglage

Deux choses peuvent mal tourner dans ce script. Un resource group sans tag `ttl` est lui aussi « différent de permanent » : avec une requête trop simple, il partirait à la poubelle. C'est pour ça que la requête vérifie d'abord que le tag existe. L'autre, c'est la nuit. Quand GitHub lance le workflow tout seul, la case `simulation` n'a aucune valeur, donc le script regarde d'abord comment il a été lancé.

À la main, il simule par défaut. Il faut décocher la case pour vraiment supprimer. `17 2 * * *`, c'est tous les jours à 02:17 UTC, et j'ai évité l'heure pile parce que c'est là que GitHub est le plus chargé. `concurrency` empêche deux destructions en même temps.

Le socle est protégé deux fois : par son tag `ttl=permanent`, et par son lock que le pipeline n'a pas le droit d'enlever.

---

## 17. Tester la connexion et la destruction

1. Repo > Actions > deploy > Run workflow, branche `main`.
2. Ouvre l'exécution et déplie la connexion. Tu dois lire « Azure CLI login succeeds by using OIDC ».
3. Dans le portail, ouvre `rg-s0p02-test-frc-001` > Activity log : c'est l'identité du pipeline qui l'a créé, pas toi.
4. Actions > destroy > Run workflow, en laissant la simulation cochée. Le résumé doit citer le groupe de test, et pas le socle.
5. Relance destroy avec la simulation décochée. Le groupe disparaît.
6. Le soir, relance deploy.
7. Le lendemain, regarde la liste des exécutions de destroy. Celle qui est marquée *schedule* doit avoir supprimé le groupe.
8. Dans le portail, il ne doit rester que `rg-platform-shared-frc-001`.

Premier piège : mon tout premier `deploy` a échoué avec `AADSTS700016`. J'avais recréé l'identité à l'étape 12, mais le secret `AZURE_CLIENT_ID` contenait encore l'ancien Client ID. Une fois corrigé, Re-run failed jobs suffit, il relit les secrets. Si tu as plutôt `AADSTS700213`, c'est le sujet qui ne correspond pas : le message cite celui que GitHub a envoyé, compare-le avec ta federated credential.

Deuxième piège : la nuit suivante, rien. J'ai cru que ça ne marchait pas. GitHub a fini par lancer `destroy` à 13:25 UTC au lieu de 02:17. Ton PC peut rester éteint, ça tourne chez eux, mais ne compte pas sur l'heure.

![Connexion par OIDC réussie](captures/11-deploy-oidc.png)
![Le groupe créé par le pipeline](captures/11b-rg-cree-par-pipeline.png)
![Lancer destroy en simulation](captures/12a-run-workflow.png)
![Le résumé de la simulation](captures/12-destroy-simulation.png)
![La destruction planifiée](captures/13-destroy-nuit.png)
![Il ne reste que le socle](captures/14-socle-intact.png)

### Pourquoi ce réglage

Une suppression ne s'annule pas, donc je regarde d'abord ce que le script ferait. Et j'ai attendu une vraie exécution planifiée au lieu de la remplacer par un lancement à la main : la nuit, le workflow ne démarre pas de la même façon, c'est justement ça qu'il fallait tester.

GitHub prévient dans sa documentation que les tâches planifiées peuvent prendre du retard. Sur un repo public, il les coupe aussi quand il ne se passe plus rien pendant 60 jours.

---

## 18. Relire et exporter en PowerShell

Avec `thimote.chauvet`, qui ne peut que lire. Ça suffit.

1. Crée une branche :
   ```bash
   git switch -c s0p02-documentation
   ```
2. Dans PowerShell 7, connecte-toi et vérifie le compte :
   ```powershell
   Connect-AzAccount
   Get-AzContext
   ```
3. Relis l'identité, sa federated credential et ses rôles :
   ```powershell
   $id    = Get-AzUserAssignedIdentity -ResourceGroupName rg-platform-shared-frc-001 -Name id-github-shared-frc-001
   $fic   = Get-AzFederatedIdentityCredential -ResourceGroupName rg-platform-shared-frc-001 -IdentityName id-github-shared-frc-001
   $roles = Get-AzRoleAssignment -ObjectId $id.PrincipalId
   $fic | Format-List Name, Issuer, Subject, Audience
   ```
4. Rassemble tout dans un seul objet :
   ```powershell
   $tags = $id.Tag.ToJsonString() | ConvertFrom-Json
   $export = [ordered]@{
     date                 = Get-Date -Format 'yyyy-MM-dd'
     identite             = $id | Select-Object Name, Location, ResourceGroupName, ClientId, PrincipalId, TenantId, @{ Name = 'Tags'; Expression = { $tags } }
     federatedCredentials = $fic | Select-Object Name, Issuer, Subject, Audience
     roleAssignments      = $roles | Select-Object RoleDefinitionName, Scope, ObjectType
   }
   $json = $export | ConvertTo-Json -Depth 5
   ```
5. Enregistre la version brute hors du repo, et une copie sans les ID dans le repo :
   ```powershell
   $json | Out-File "$HOME\exports-bruts\s0p02-id-github-brut.json"
   $propre = $json `
     -replace '[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}', '00000000-0000-0000-0000-000000000000' `
     -replace '@[A-Za-z0-9.-]+\.onmicrosoft\.com', '@tenant.onmicrosoft.com'
   $propre | Out-File "\\wsl.localhost\Ubuntu-24.04\home\<utilisateur>\lab\orsane-azure-lab\platform\rbac\s0p02-id-github.json"
   ```
6. Déconnecte-toi :
   ```powershell
   Disconnect-AzAccount
   ```
7. Relis le fichier dans VS Code, puis commite-le.

Les dossiers `exports-bruts` et `platform\rbac` doivent exister avant, `Out-File` ne les crée pas.

Piège : mes tags sortaient à `null`, puis vides. La propriété s'appelle `Tag` au singulier, et PowerShell ne sait pas convertir cet objet directement. C'est à ça que sert la ligne avec `ToJsonString()`.

![La federated credential relue en PowerShell](captures/15-powershell-identite.png)

Dans le repo : [l'export de l'identité](../../../platform/rbac/s0p02-id-github.json).

### Pourquoi ce réglage

Cette identité reste en place, donc je ne supprime rien, je relis et je garde une photo de la config. Ça me servira quand je l'écrirai en Bicep.

Je me déconnecte à la fin parce que PowerShell garde le jeton sur le PC. Tant qu'il est là, un programme lancé sous mon compte peut s'en servir.

---

## 19. Dessiner le schéma et faire le point ISO 27001

1. Dans VS Code, crée `docs/architecture/01-s0-socle.drawio.svg`. L'extension Draw.io l'ouvre toute seule.
2. Clique dans le vide, puis choisis une page A3 en paysage et un fond blanc.
3. Dessine les niveaux emboîtés, puis pose les icônes Azure dedans.
4. Numérote les flèches dans l'ordre du trajet.
5. Relis tout : aucun ID, aucun domaine, aucune adresse.
6. Dans `docs/conformite/iso27001.md`, relie chaque chose mise en place à une mesure de la norme.
7. Commite, pousse et ouvre une dernière pull request.

Deux pièges. Dans la case « New File » de VS Code, un `/` crée un dossier : je me suis retrouvé avec un dossier `01`. Et sans fond blanc, le schéma est transparent. Sur GitHub en mode sombre, tous les textes noirs disparaissent.

Le résultat : [le schéma, avec l'explication des flèches](../README.md#où-en-est-la-banque-à-la-fin-de-la-saison), et [la page ISO 27001](../../../docs/conformite/iso27001.md).

### Pourquoi ce réglage

Un fichier `.drawio.svg` est une image que GitHub affiche, et en même temps un schéma qu'on peut rouvrir pour le modifier. Pas besoin de garder deux versions.

Les cadres emboîtés montrent où s'applique chaque règle. Une policy posée sur `mg-orsane` vaut pour tout ce qui est dedans, et ça se voit d'un coup d'œil.

---

## Pour aller plus loin

- [Use the Azure Login action with OpenID Connect](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)
- [Configure a user-assigned managed identity to trust an external identity provider](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust-user-assigned-managed-identity)
- [Workload identity federation concepts](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [OpenID Connect reference](https://docs.github.com/en/actions/reference/security/oidc) (GitHub), pour le format du sujet
- [Telling Git about your signing key](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key) (GitHub)
- [Events that trigger workflows](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows) (GitHub), la partie `schedule`
