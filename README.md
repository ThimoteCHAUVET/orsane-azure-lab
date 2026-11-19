# Banque Orsane – Lab Azure sécurité cloud

> **La Banque Orsane est une entreprise fictive.** Lab personnel, aucune donnée réelle. Les prix et les écrans du portail Azure évoluent : vérifiez-les avant de reproduire quoi que ce soit.

Ce lab simule le système d'information de la Banque Orsane, une banque régionale fictive basée à Lyon. Mission après mission, j'y construis son infrastructure Azure et hybride, sécurisée et conforme (DORA, PCI DSS, RGPD), tout en préparant quatre certifications Microsoft : AZ-104, SC-300, SC-500 et SC-200.

Chaque **partie** est une mission que j'ai réalisée moi-même : j'y documente mes choix, mes preuves et ce que j'ai appris.

📺 YouTube : *(lien à ajouter)* · 🏦 [La banque et son histoire](docs/entreprise/banque-orsane.md)

## Les saisons

| Saison | Certification | Thème | Avancement |
|---|---|---|---|
| S0 – Mise en place | – | Sécuriser le compte et le budget, outiller le poste | à venir |
| S1 | AZ-104 Azure Administrator | Premières charges de travail sur Azure | à venir |
| S2 | SC-300 Identity and Access Administrator | Identité hybride, authentification forte, rachat d'une néobanque | à venir |
| S3 | SC-500 Cloud and AI Security Engineer | Sécuriser la nouvelle banque en ligne et son chatbot IA | à venir |
| S4 | SC-200 Security Operations Analyst | Créer le SOC et gérer un incident majeur | à venir |

La suite sera décidée après la saison 4.

<!-- Quand une saison démarre : mettre un lien vers saisons/sX-.../README.md et remplacer « à venir » par « en cours », puis par « terminée ». -->

## Avancement des parties

| Code | Partie | Épisode | État |
|---|---|---|---|
<!-- Ajouter une ligne quand une partie démarre. État : 🟨 en cours · ✅ validée -->

## Comment chaque partie est documentée

Chaque partie a son dossier `saisons/<saison>/<partie>/` :

| Fichier ou dossier | Contenu |
|---|---|
| `README.md` | La mission, **mes choix et pourquoi**, les preuves, ce qui a coincé, ce que j'ai appris |
| `guide.md` | Le pas-à-pas pour refaire la partie, écrit après sa validation |
| `main.bicep`, `scripts/` | Mon code (Bicep, Azure CLI, PowerShell), sans aucun secret |
| `schemas/`, `captures/` | Schémas et captures masquées |
| `panne/` | Une panne diagnostiquée : symptôme, démarche, cause, correction |
| `revision/` | Fiche de révision, questions d'examen et d'entretien, cartes Anki |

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

## Environnement du lab

Matériel, outils et versions utilisés : `docs/outillage.md` (à venir). Le matériel du datacenter simulé est décrit dans `homelab/` (à venir). Chaque partie indique ses dates de réalisation et les versions qui comptent pour elle.

## Sécurité de ce repo

Aucun secret n'est versionné. Les identifiants de tenant et d'abonnement, les adresses e-mail et les adresses IP publiques sont masqués dans les captures.

## Licence

Code et documentation sous licence MIT (voir `LICENSE`).
