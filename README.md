# Banque Orsane – Lab Azure sécurité cloud

> **La Banque Orsane est une entreprise fictive.** Lab personnel, aucune donnée réelle. Les prix et les écrans du portail Azure évoluent : vérifiez-les avant de reproduire quoi que ce soit.

Ce lab simule le système d'information de la Banque Orsane, une banque régionale fictive basée à Lyon. Mission après mission, j'y construis son infrastructure Azure et hybride, sécurisée et conforme (DORA, PCI DSS, RGPD), tout en préparant quatre certifications Microsoft : AZ-104, SC-300, SC-500 et SC-200.

Chaque **partie** est une mission que j'ai réalisée moi-même : j'y documente mes choix, mes preuves et ce que j'ai appris.

📺 YouTube : à venir · 🏦 [La banque et son histoire](docs/entreprise/banque-orsane.md)

## Les saisons

| Saison | Certification | Thème | Avancement |
|---|---|---|---|
| [S0 – Mise en place](saisons/s0-mise-en-place/README.md) | – | Sécuriser le compte et le budget, outiller le poste | ✅ terminée |
| S1 | AZ-104 Azure Administrator | Premières charges de travail sur Azure | à venir |
| S2 | SC-300 Identity and Access Administrator | Identité hybride, authentification forte, rachat d'une néobanque | à venir |
| S3 | SC-500 Cloud and AI Security Engineer | Sécuriser la nouvelle banque en ligne et son chatbot IA | à venir |
| S4 | SC-200 Security Operations Analyst | Créer le SOC et gérer un incident majeur | à venir |

La suite sera décidée après la saison 4.

## Avancement des parties

| Code | Partie | Épisode | État |
|---|---|---|---|
| S0P01 | [Sécuriser le tenant et l'abonnement avant tout déploiement](saisons/s0-mise-en-place/s0p01-securisation/) | – | ✅ validée |
| S0P02 | [Outillage du poste et repo GitHub](saisons/s0-mise-en-place/s0p02-outillage/) | – | ✅ validée |

## Comment chaque partie est documentée

Chaque partie a son dossier `saisons/<saison>/<partie>/` :

| Fichier ou dossier | Contenu |
|---|---|
| `README.md` | La mission, ce que j'ai construit, les preuves, ce qui a coincé, ce que j'ai appris |
| `guide.md` | Le pas-à-pas avec captures pour refaire la partie |
| `captures/` | Les captures d'écran, masquées |
| `scripts/` | Mon code (Azure CLI, PowerShell, Bicep, Terraform), sans aucun secret |

## Organisation du repo

Les dossiers apparaissent au fil des parties.

| Dossier | Rôle |
|---|---|
| `docs/` | La banque, les conventions, la sécurité du lab, les coûts, le réseau, l'architecture, la conformité |
| `platform/` | Le socle permanent : management groups, Azure Policy, RBAC, Conditional Access, budgets |
| `iac/` | Modules Bicep réutilisables, socle permanent, états de départ |
| `saisons/` | La documentation de chaque partie |
| `homelab/` | Le datacenter simulé sur Proxmox |
| `config/`, `soc/`, `apim/`, `apps/`, `scripts/` | Configuration des serveurs, SOC, politiques d'API, code d'exemple, scripts |
| `episodes/` | Scripts et descriptions des vidéos |
| `.github/` | Workflows GitHub Actions, modèles de pull request et d'issue |

## Environnement du lab

Le poste, les outils et leurs versions sont décrits dans [docs/outillage.md](docs/outillage.md). Le matériel du datacenter simulé sera décrit dans `homelab/`. Chaque partie indique ses dates de réalisation et les versions qui comptent pour elle.

## Sécurité de ce repo

Aucun secret n'est versionné. Sur mon poste, gitleaks relit chaque commit avant qu'il parte, et côté GitHub la push protection refuse un push qui contient un jeton connu. La branche `main` n'accepte que des pull requests, et GitHub refuse tout commit qui n'est pas signé par ma clé. Les identifiants de tenant et d'abonnement, les adresses e-mail et les adresses IP publiques sont masqués dans les captures et remplacés par des zéros dans les exports.

J'ai passé le repo en public à la fin de la saison 0. Sur un compte gratuit, c'est la seule façon d'avoir la protection de `main`, la push protection et les règles d'environnement de GitHub Actions. Avant, j'ai scanné tout l'historique avec gitleaks et relu les captures. La connexion de GitHub Actions à Azure se fait par OIDC, donc il n'existe tout simplement aucun mot de passe Azure qui pourrait fuiter d'ici.

## Licence

Code et documentation sous licence MIT (voir `LICENSE`).
