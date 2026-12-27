# Saison 0 – Mise en place

> J'arrive dans l'équipe Infrastructure & Cloud de la Banque Orsane au lancement du programme « Cap Cloud ». Avant le moindre déploiement, je sécurise le compte, je plafonne les coûts et j'outille mon poste.

**Certification** : aucune (prépare le domaine « Manage Azure identities and governance » de l'AZ-104)

## Les parties
| Partie | La mission en une ligne | État |
|---|---|---|
| [S0P01 – Sécuriser le tenant et l'abonnement](s0p01-securisation/) | Personne ne vole le compte, personne ne fait exploser la facture | ✅ validée |
| [S0P02 – Outillage du poste et repo GitHub](s0p02-outillage/) | Aucun secret sur GitHub, main protégée, tout ce qui traîne détruit chaque nuit | ✅ validée |

## Où en est la banque à la fin de la saison

![Schéma du socle de la saison 0](../../docs/architecture/01-s0-socle.drawio.svg)

Il n'y a encore aucune application, seulement les fondations : qui a le droit de faire quoi, ce qu'Azure refuse, qui est prévenu, et comment le code arrive jusqu'à Azure. Le management group `mg-orsane` servira de racine quand je construirai la vraie hiérarchie, en saison 1.

### Lire le schéma

Les cadres pleins sont les grandes zones : mon poste, GitHub et le tenant. Les tirets bleus montrent les niveaux d'Azure emboîtés, du Tenant Root Group jusqu'à l'abonnement. Les tirets gris sont un resource group, ou l'environment `lab` côté GitHub. Le cadre en points, c'est ce qui est temporaire.

Une flèche noire est une action. Une flèche grise en tirets est une alerte ou une notification. Les numéros suivent le trajet d'un changement :

1. Je pousse un commit signé vers GitHub, en SSH. gitleaks l'a relu avant.
2. Je passe par une pull request, fusionnée en squash dans `main`.
3. Le workflow, lancé depuis `main`, entre dans l'environment `lab` et présente son jeton OIDC à Microsoft Entra ID. `destroy` suit le même chemin que `deploy`.
4. Entra ID compare ce jeton avec la federated credential et rend un jeton Azure à l'identité du pipeline.
5. L'identité crée le resource group de test, ou le supprime.
6. Le journal d'activité déclenche une alerte quand quelqu'un reçoit un rôle, supprime un lock ou crée une VM. L'action group me prévient sur le téléphone et par e-mail.
7. Le budget et l'alerte d'anomalie me préviennent si la dépense dérape.

Je me suis inspiré de deux schémas de Microsoft : [Azure landing zone](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/) pour les niveaux emboîtés et [DevSecOps for infrastructure as code](https://learn.microsoft.com/azure/architecture/solution-ideas/articles/devsecops-infrastructure-as-code) pour le pipeline.

| Version | Date | Ce qui change |
|---|---|---|
| v1 | 2026-12-27 | Premier schéma, le socle à la fin de la saison 0 |

## La conformité

Ce que j'ai mis en place est relié aux mesures de la norme dans [la page ISO 27001](../../docs/conformite/iso27001.md).
