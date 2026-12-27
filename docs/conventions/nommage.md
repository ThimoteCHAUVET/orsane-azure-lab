# Convention de nommage

## Principe

Un nom doit dire ce qu'est la ressource sans qu'on ait besoin de l'ouvrir. Je suis la convention du Cloud Adoption Framework de Microsoft, un peu simplifiée pour la Banque Orsane. Une fois une ressource créée, on ne change plus son nom : dans Azure, la plupart des ressources ne se renomment pas, il faut les recréer.

## Format

```
<type>-<workload>-<env>-<region>-<nnn>
```

| Élément | Ce que c'est | Valeurs |
|---|---|---|
| `type` | Abréviation du type de ressource | Voir le tableau plus bas |
| `workload` | À quoi sert la ressource, ou l'application qu'elle porte | Un mot court en minuscules : `platform`, `network`, `hub`, `app`, `web`, `soc`, `ai`… |
| `env` | Environnement | `prod`, `dev`, `test`, `shared` (commun à tous les environnements), `sbx` (bac à sable) |
| `region` | Région Azure | `frc` (France Central, principale), `weu` (West Europe, secours), `frs` (France South, région jumelle de France Central, à accès restreint : seulement pour une reprise en France, après accord de Microsoft), `swc` (Sweden Central, seulement pour les modèles d'IA absents de France Central) |
| `nnn` | Numéro d'ordre | `001`, `002`… Le `-002` sert aussi au second déploiement de test de l'IaC |

Tout est en minuscules, avec des tirets, sans accents ni espaces. Attention aux tirets bas : Azure les accepte sans rien dire sur beaucoup de ressources. J'ai dû recréer une identité à cause de ça.

Exemples : `rg-platform-shared-frc-001`, `vnet-hub-prod-frc-001`, `nsg-web-prod-frc-001`, `kv-orsane-prod-frc-001`, `log-platform-prod-frc-001`, `ag-platform-shared-frc-001`.

## Abréviations

| Ressource | Abréviation | Exemple |
|---|---|---|
| Management group | `mg` | `mg-orsane` |
| Subscription | `sub` | `sub-orsane-lab-001` |
| Resource group | `rg` | `rg-platform-shared-frc-001` |
| Virtual network | `vnet` | `vnet-hub-prod-frc-001` |
| Subnet | `snet` | `snet-web` |
| Network security group | `nsg` | `nsg-web-prod-frc-001` |
| Route table | `rt` | `rt-app-prod-frc-001` |
| Public IP address | `pip` | `pip-bastion-prod-frc-001` |
| Network interface | `nic` | `nic-web-prod-frc-001` |
| Private endpoint | `pe` | `pe-kv-prod-frc-001` |
| Azure Bastion | `bas` | `bas-hub-prod-frc-001` |
| Azure Firewall | `afw` | `afw-hub-prod-frc-001` |
| Application Gateway | `agw` | `agw-web-prod-frc-001` |
| Virtual machine | `vm` | `vm-web-prd-01` |
| Storage account | `st` | `storsaneged001` |
| Key Vault | `kv` | `kv-orsane-prod-frc-001` |
| User-assigned managed identity | `id` | `id-github-shared-frc-001` |
| Federated credential | `fc` | `fc-github-env-lab` |
| Log Analytics workspace | `log` | `log-platform-prod-frc-001` |
| Application Insights | `appi` | `appi-web-prod-frc-001` |
| App Service plan | `asp` | `asp-web-prod-frc-001` |
| App Service | `app` | `app-web-prod-frc-001` |
| Recovery Services vault | `rsv` | `rsv-platform-prod-frc-001` |
| Action group | `ag` | `ag-platform-shared-frc-001` |
| Alert rule | `alert` | `alert-role-assignment` |
| Policy initiative | `ini` | `ini-orsane-tags` |
| Lock | `lock` | `lock-socle` |
| Budget | `budget` | `budget-orsane-lab-mensuel` |

Si un type manque, je reprends l'abréviation donnée par Microsoft dans le Cloud Adoption Framework et je l'ajoute ici.

## Exceptions

- **Storage account** : 3 à 24 caractères, minuscules et chiffres seulement, sans tiret, et un nom unique dans le monde entier. Format : `st` + `orsane` + usage + numéro, par exemple `storsaneged001`.
- **Machine virtuelle** : le nom d'ordinateur Windows est limité à 15 caractères. Format court : `vm-<rôle>-<env court>-<nn>`, avec `prd`, `dev` ou `tst`, par exemple `vm-web-prd-01`. La région n'y figure pas : elle est dans le nom du resource group.
- **Noms uniques dans le monde** (Key Vault, storage account, App Service) : je garde `orsane` dans le nom pour éviter les collisions avec d'autres clients Azure.
- **Ressources enfants** (subnet, lock, règle de NSG, federated credential) : elles vivent à l'intérieur d'une autre ressource, donc pas besoin de répéter l'environnement et la région. `snet-web`, `lock-socle`, `fc-github-env-lab`.
- **Objets de portée** (management group, abonnement, budget, initiative) : ils ne sont pas dans une région. On garde le préfixe et un nom lisible.
- **Noms imposés par Azure** : `GatewaySubnet`, `AzureFirewallSubnet`, `AzureBastionSubnet`… s'écrivent exactement comme Azure l'exige.

## Comptes

| Type de compte | Format | Exemple |
|---|---|---|
| Compte du quotidien | `prenom.nom` | `thimote.chauvet` |
| Compte d'administration | `adm-prenom` | `adm-thimote` |
| Compte d'urgence | `bg-nn` | `bg-01`, `bg-02` |
| Personnage du lab | `prenom` | `nicolas`, `sophie` |

Les comptes d'urgence ne portent pas de nom de personne. Ils doivent rester utilisables même si je quitte l'équipe, et un nom neutre attire moins l'attention d'un attaquant qui parcourt l'annuaire.

## Pourquoi

- **Lisible** : à la lecture de `nsg-web-prod-frc-001`, on sait le type, le rôle, l'environnement et la région, sans ouvrir la ressource.
- **Triable et filtrable** : tous les `rg-…-prod-…` se retrouvent d'un coup dans le portail, en CLI ou dans une requête Resource Graph.
- **Moins d'erreurs** : on évite de supprimer une ressource de production en la prenant pour une ressource de test.
- **Prévisible pour le code** : Bicep et les scripts construisent les noms avec la même règle, donc ils retrouvent les ressources sans liste à maintenir.
