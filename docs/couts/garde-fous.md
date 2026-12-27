# Garde-fous de coût

L'abonnement est un Pay-As-You-Go : il n'a aucun plafond de dépense. Si quelqu'un lance une grosse VM et l'oublie, ou si un compte est volé pour miner de la cryptomonnaie, la facture monte sans limite. Ces garde-fous servent à empêcher les erreurs coûteuses, à les repérer vite, et à limiter les dégâts.

## Les garde-fous en place

| Garde-fou | Réglage | Ce qu'il fait | Ce qu'il ne fait pas |
|---|---|---|---|
| Budget | `budget-orsane-lab-mensuel` : 30 €/mois sur `sub-orsane-lab-001`, alertes à 50, 80 et 100 % du réel et à 100 % de la prévision | M'envoie un e-mail et une notification sur le téléphone quand la dépense approche ou dépasse 30 €, ou quand Azure prévoit qu'elle les dépassera d'ici la fin du mois | Arrêter quoi que ce soit. Prévenir en temps réel : les coûts arrivent avec 8 à 24 h de retard |
| Alerte d'anomalie | Cost Management, sur l'abonnement | Me prévient quand la dépense d'un jour sort de l'habitude, à la hausse comme à la baisse | Fixer un seuil : c'est le modèle de Microsoft qui décide de ce qui est anormal |
| Régions autorisées | Policies « Allowed locations » et « Allowed locations for resource groups » sur `mg-orsane`, en Deny : France Central, West Europe, France South, Sweden Central | Refuse toute ressource ou tout resource group créé ailleurs. France South est la région jumelle de France Central ; son accès est restreint par Microsoft (reprise après sinistre en France, sur demande) | Contrôler le prix d'une ressource dans une région autorisée |
| Tailles de VM autorisées | Policy « Allowed virtual machine size SKUs » sur `mg-orsane`, en Deny (liste plus bas) | Refuse les grosses VM et les GPU, les cibles préférées des voleurs de comptes | Limiter le nombre de VM, ni leur durée de vie |
| Types interdits | Policy « Not allowed resource types » sur `mg-orsane`, en Deny (liste plus bas) | Refuse les services qui coûtent des centaines d'euros par mois | Bloquer un service cher qui n'est pas dans la liste |
| Tags obligatoires | Initiative `ini-orsane-tags` sur `mg-orsane` : les 8 tags exigés sur chaque resource group, dont `ttl` | Chaque resource group dit qui le paie (`costCenter`) et quand il doit disparaître (`ttl`) | Vérifier les valeurs. Une faute de frappe dans `ttl` passe |
| Destruction automatique | Workflow `destroy` de GitHub Actions, une fois par jour et à la demande | Supprime les resource groups dont le tag `ttl` existe et n'est pas `permanent` | Passer à heure fixe : prévu à 02:17 UTC, GitHub le lance souvent plusieurs heures après. Supprimer un groupe sans `ttl` : il est seulement signalé |
| Lock du socle | `lock-socle`, type CanNotDelete, sur `rg-platform-shared-frc-001` | Empêche la suppression du socle par erreur, même par un Owner | Empêcher une modification, ni protéger les autres resource groups |
| Quotas | Quotas de vCPU par défaut, aucune augmentation demandée | Limite le nombre de cœurs qu'on peut allumer par région : même avec un compte volé, impossible de lancer cinquante VM | Empêcher une dépense dans les limites du quota |
| Defender for Cloud | Foundational CSPM seulement, tous les plans payants sur Off | Garde les recommandations gratuites sans rien facturer | Protéger les charges de travail (les plans payants arrivent en S3) |
| Alerte « création de VM » | Règle `alert-vm-create` du journal d'activité | Me prévient de toute VM créée, voulue ou non | Empêcher la création |

### Tailles de VM autorisées

`Standard_B1s`, `Standard_B1ms`, `Standard_B2s`, `Standard_B2ms`, `Standard_B2ats_v2`, `Standard_B2als_v2`, `Standard_D2s_v5`, `Standard_D2as_v5`.

Ce sont de petites VM, largement suffisantes pour le lab. La série B est la moins chère ; les deux D2 servent quand une partie a besoin d'une performance stable.

### Types de ressources interdits

| Service | Type |
|---|---|
| DDoS Protection plans | `Microsoft.Network/ddosProtectionPlans` |
| ExpressRoute circuits | `Microsoft.Network/expressRouteCircuits` |
| SQL Managed Instance | `Microsoft.Sql/managedInstances` |
| Dedicated HSM | `Microsoft.HardwareSecurityModules/dedicatedHSMs` |
| Managed HSM | `Microsoft.KeyVault/managedHSMs` |
| Azure VMware Solution | `Microsoft.AVS/privateClouds` |
| Databricks | `Microsoft.Databricks/workspaces` |
| HDInsight | `Microsoft.HDInsight/clusters` |
| Capacités Fabric | `Microsoft.Fabric/capacities` |
| Pools SQL dédiés de Synapse | `Microsoft.Synapse/workspaces/sqlPools` |
| Pools Azure Batch | `Microsoft.Batch/batchAccounts/pools` |

Si une partie du lab a vraiment besoin de l'un de ces services, je crée une exemption temporaire sur le seul resource group concerné, avec une date de fin, et je la note ici. Pas d'exemption permanente, pas d'exemption sur tout le management group.

## Pourquoi le budget n'arrête rien

Un budget Azure n'est qu'une alerte. Il compare la dépense à un montant et envoie un message, rien de plus. Trois raisons :

- **Les coûts arrivent en retard.** Azure calcule la consommation avec 8 à 24 heures de décalage. Quand l'alerte part, la dépense a déjà eu lieu.
- **Un Pay-As-You-Go n'a pas de plafond.** Le *spending limit*, qui bloque l'abonnement une fois le crédit épuisé, n'existe que sur les offres à crédit, comme l'essai gratuit. Sur mon abonnement, Azure continue de facturer.
- **Personne ne coupe à ma place.** Pour qu'une alerte arrête quelque chose, il faut brancher une automatisation sur l'action group, par exemple un runbook qui arrête les VM (bonus S1B02). Ce n'est pas en place.

Le vrai filet, c'est donc la prévention (policies, quotas) plus la réaction rapide quand une alerte arrive.

## Que faire si une alerte arrive

1. **Ne pas paniquer, regarder.** Cost Management > Cost analysis, vue par ressource et par jour, sur les derniers jours. Repérer la ou les ressources qui coûtent.
2. **Identifier.** Lire les tags de son resource group : `partie` (quelle mission), `ttl` (aurait-elle dû être détruite ?), `owner`.
3. **Arrêter la dépense.** Si c'est un oubli de session : supprimer le resource group de la session. Si c'est une VM à garder : la **désallouer** (un simple arrêt depuis le système garde le calcul facturé).
4. **Se demander si c'est un piratage.** Une ressource que je n'ai pas créée, une région inhabituelle, une VM de minage : lire le journal d'activité (qui l'a créée, depuis où), puis suivre la procédure « En cas de doute sur une compromission » de `docs/securite/comptes-et-roles.md`.
5. **Vérifier le lendemain.** Les coûts arrivent en retard : recontrôler Cost Management 24 heures plus tard, pour être sûr que la dépense s'est bien arrêtée.
6. **Noter.** Ce qui s'est passé et ce que j'ai changé, dans le journal de progression du lab.
