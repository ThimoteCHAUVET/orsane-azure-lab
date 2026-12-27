# Aide-mémoire des commandes Azure

Les commandes dont je me suis servi dans le lab, rangées par ce qu'elles permettent de faire, en Azure CLI (Bash) et en Azure PowerShell, avec à côté ce que veut dire chaque morceau. Je complète ce fichier à la fin de chaque partie. Pour tous les paramètres : `az <commande> --help` ou `Get-Help <cmdlet> -Detailed`.

## Préparer les portées

Beaucoup de commandes visent une portée, c'est-à-dire un chemin qui désigne le management group ou l'abonnement. Je les range une fois pour toutes dans deux variables, `$MG` et `$SUB`, utilisées dans la suite.

```bash
MG=/providers/Microsoft.Management/managementGroups/mg-orsane
SUB=/subscriptions/$(az account show --query id -o tsv)
```

```powershell
$MG  = "/providers/Microsoft.Management/managementGroups/mg-orsane"
$SUB = "/subscriptions/$((Get-AzContext).Subscription.Id)"
```

`$( … )` lance la commande entre parenthèses et colle son résultat dans le texte : on obtient `/subscriptions/<id de l'abonnement>`. En Bash, pas d'espace autour du `=`.

## Se connecter et choisir l'abonnement

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Me connecter | `az login` | `Connect-AzAccount` | Ouvre une page de connexion et garde le jeton dans le profil. Dans Cloud Shell, on est déjà connecté. |
| Voir l'abonnement actif | `az account show -o table` | `Get-AzContext` | `account` = l'abonnement, `show` = afficher. `-o table` donne un tableau lisible au lieu du JSON. `Get-AzContext` montre le compte, le tenant et l'abonnement utilisés. |
| Changer d'abonnement | `az account set --subscription sub-orsane-lab-001` | `Set-AzContext -Subscription sub-orsane-lab-001` | `set` change l'abonnement sur lequel les commandes suivantes vont agir. On peut donner son nom ou son ID. |
| Me déconnecter | `az logout` | `Disconnect-AzAccount` | Efface le jeton gardé sur le poste. À faire dès que j'ai fini : tant qu'il est là, n'importe quel programme lancé sous mon compte peut s'en servir. |
| Récupérer l'ID de l'abonnement | `az account show --query id -o tsv` | `(Get-AzContext).Subscription.Id` | `--query id` ne garde que le champ `id`. `-o tsv` le sort en texte brut, sans guillemets, pour pouvoir le réutiliser. En PowerShell, on lit la propriété `Subscription.Id` de l'objet renvoyé. |

## Management groups

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Voir un management group et tout ce qu'il contient | `az account management-group show --name mg-orsane --expand --recurse` | `Get-AzManagementGroup -GroupName mg-orsane -Expand -Recurse` | `--name` = l'ID du management group (pas son nom affiché). `--expand` ajoute ses enfants (abonnements, sous-groupes), `--recurse` descend dans toute l'arborescence. |

## Rôles (RBAC)

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Lister les rôles donnés sur le management group | `az role assignment list --scope $MG -o table` | `Get-AzRoleAssignment -Scope $MG` | `role assignment` = une attribution de rôle (qui, quel rôle, où). `--scope` dit où regarder. Sans autre option, la CLI montre les attributions posées à cet endroit. |
| Lister les rôles sur l'abonnement, hérités compris | `az role assignment list --scope $SUB --include-inherited -o table` | `Get-AzRoleAssignment -Scope $SUB` | `--include-inherited` ajoute les rôles donnés plus haut (sur `mg-orsane`) qui descendent jusqu'à l'abonnement. PowerShell les montre déjà par défaut. |
| Voir les rôles d'une seule identité | `az role assignment list --assignee <principalId> --all -o table` | `Get-AzRoleAssignment -ObjectId $id.PrincipalId` | `--assignee` et `-ObjectId` filtrent sur qui a reçu le rôle. Le `principalId` est l'ID de l'objet qui porte les rôles, à ne pas confondre avec le `clientId`. `--all` cherche dans tout l'abonnement, pas seulement à sa racine. |

## Managed identities

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Voir une identité | `az identity show --resource-group rg-platform-shared-frc-001 --name id-github-shared-frc-001` | `$id = Get-AzUserAssignedIdentity -ResourceGroupName rg-platform-shared-frc-001 -Name id-github-shared-frc-001` | `identity` = une user-assigned managed identity. On y lit le `clientId` (pour se connecter), le `principalId` (pour les rôles) et les tags. En PowerShell, je la range dans `$id` pour réutiliser ses propriétés. |
| Voir à qui elle fait confiance | `az identity federated-credential list --resource-group rg-platform-shared-frc-001 --identity-name id-github-shared-frc-001` | `Get-AzFederatedIdentityCredential -ResourceGroupName rg-platform-shared-frc-001 -IdentityName id-github-shared-frc-001` | Une *federated credential* dit quel jeton extérieur est accepté : `issuer` (qui l'a émis), `subject` (pour quel repo et quel environment), `audiences` (à qui il est destiné). |

## Azure Policy

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Lister les assignations d'un management group | `az policy assignment list --scope $MG -o table` | `Get-AzPolicyAssignment -Scope $MG` | `policy assignment` = une règle posée à un endroit avec ses paramètres. On liste celles du management group. |
| Vérifier le mode d'application de chaque assignation | `az policy assignment list --scope $MG --query "[].{nom:displayName, mode:enforcementMode}" -o table` | `Get-AzPolicyAssignment -Scope $MG \| Select-Object @{n='nom';e={$_.DisplayName}}, @{n='mode';e={$_.EnforcementMode}}` | `[]` parcourt chaque assignation, `{nom:…, mode:…}` choisit deux champs et leur donne un nom de colonne. `Default` veut dire que la règle bloque vraiment ; `Enroll` ou `DoNotEnforce`, non. En PowerShell, `Select-Object` fait le même tri, `$_` désigne l'objet en cours. |
| Retrouver le nom technique de mes initiatives | `az policy set-definition list --management-group mg-orsane --query "[?policyType=='Custom'].{nom:name, affiche:displayName}" -o table` | `Get-AzPolicySetDefinition -ManagementGroupName mg-orsane -Custom \| Select-Object Name, DisplayName` | `set-definition` = une initiative (un paquet de policies). `[?policyType=='Custom']` filtre pour ne garder que les miennes, sans les centaines de définitions de Microsoft. Une initiative créée au portail a souvent un nom technique en chiffres et lettres, différent de son nom affiché. |
| Voir une initiative | `az policy set-definition show --name <nom> --management-group mg-orsane` | `Get-AzPolicySetDefinition -Name <nom> -ManagementGroupName mg-orsane` | `<nom>` = le nom technique trouvé juste avant. `--management-group` dit où la définition est enregistrée. |

## Resource groups et locks

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Voir un resource group (région, tags) | `az group show --name rg-platform-shared-frc-001` | `Get-AzResourceGroup -Name rg-platform-shared-frc-001` | `group` = resource group. La sortie montre sa région (`location`) et ses tags. |
| Créer un resource group avec ses tags | `az group create --name <nom> --location francecentral --tags env=test workload=s0p01 ...` | `New-AzResourceGroup -Name <nom> -Location francecentral -Tag @{env='test'; workload='s0p01'}` | `--location` = la région. `--tags` prend des paires `clé=valeur` séparées par des espaces. En PowerShell, les tags s'écrivent comme une table `@{clé='valeur'; …}`. Sans les 8 tags, ma policy refuse. |
| Supprimer un resource group | `az group delete --name <nom>` | `Remove-AzResourceGroup -Name <nom>` | Supprime le groupe et tout ce qu'il contient. La commande demande confirmation. Un lock CanNotDelete la bloque. |
| Le supprimer sans confirmation, dans un script | `az group delete --name <nom> --yes` | `Remove-AzResourceGroup -Name <nom> -Force` | `--yes` et `-Force` sautent la question. Indispensable dans un workflow, où personne ne peut répondre. À éviter à la main. |
| Trouver les groupes à détruire | `az group list --query "[?tags.ttl && tags.ttl != 'permanent'].name" -o tsv` | `Get-AzResourceGroup \| Where-Object { $_.Tags.ttl -and $_.Tags.ttl -ne 'permanent' }` | `[? … ]` garde seulement ce qui répond à la condition. `tags.ttl` tout seul veut dire « le tag existe », `&&` veut dire « et », `!=` « différent de ». Sans la première partie, un groupe sans tag serait pris aussi. |
| Trouver les groupes sans tag `ttl` | `az group list --query "[?!tags.ttl].name" -o tsv` | `Get-AzResourceGroup \| Where-Object { -not $_.Tags.ttl }` | `!` inverse la condition : on garde ceux où le tag manque. |
| Lister les locks d'un resource group | `az lock list --resource-group rg-platform-shared-frc-001 -o table` | `Get-AzResourceLock -ResourceGroupName rg-platform-shared-frc-001` | `level` vaut `CanNotDelete` (affiché « Delete » au portail) ou `ReadOnly`. |

## Resource providers

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Voir si un fournisseur est enregistré | `az provider show --namespace Microsoft.Insights --query registrationState -o tsv` | `Get-AzResourceProvider -ProviderNamespace Microsoft.Insights` | Un *resource provider* est le service Azure derrière un type de ressource (`Microsoft.Insights` = Azure Monitor). `registrationState` vaut `Registered` ou `NotRegistered`. |
| Enregistrer un fournisseur | `az provider register --namespace Microsoft.Insights` | `Register-AzResourceProvider -ProviderNamespace Microsoft.Insights` | Autorise l'abonnement à utiliser ce service. Gratuit, ne crée rien, prend quelques minutes. Sans ça, la création échoue avec « not registered to use namespace ». |

## Coûts et alertes

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Lister les budgets de l'abonnement | `az consumption budget list` | `Get-AzConsumptionBudget` | Sans portée précisée, lit les budgets de l'abonnement actif : montant, période, seuils. La CLI peut afficher un avertissement « preview », sans gravité. |
| Lister les action groups | `az monitor action-group list --resource-group rg-platform-shared-frc-001` | `Get-AzActionGroup -ResourceGroupName rg-platform-shared-frc-001` | `monitor` = Azure Monitor. Un *action group* est la liste des destinataires d'une alerte (e-mail, notification sur l'appli…). |
| Lister les alertes du journal d'activité | `az monitor activity-log alert list --resource-group rg-platform-shared-frc-001` | `Get-AzActivityLogAlert -ResourceGroupName rg-platform-shared-frc-001` | Les règles qui surveillent le journal d'activité (attribution de rôle, suppression de lock, création de VM). Service Health en fait partie aussi. |
| Vérifier qu'elles sont actives | `az monitor activity-log alert list --resource-group rg-platform-shared-frc-001 --query "[].{nom:name, active:enabled}" -o table` | `Get-AzActivityLogAlert -ResourceGroupName rg-platform-shared-frc-001 \| Select-Object Name, Enabled` | Ne garde que le nom et l'état de chaque règle. `enabled` doit valoir `true`. |

## Defender for Cloud

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Voir le niveau de chaque plan | `az security pricing list --query "value[].{plan:name, niveau:pricingTier}" -o table` | `Get-AzSecurityPricing \| Select-Object Name, PricingTier` | Chaque plan Defender a un niveau : `Free` (désactivé) ou `Standard` (payant, sauf Foundational CSPM). La liste est rangée sous `value` ; si la requête ne renvoie rien, enlever `value`. |
| Voir les contacts de notification | `az security contact list` | `Get-AzSecurityContact` | L'adresse qui reçoit les alertes de Defender et le niveau de sévérité choisi. |

## Tester un refus de policy

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Créer un virtual network dans une région interdite (doit échouer) | `az network vnet create --resource-group rg-s0p01-test-frc-001 --name vnet-test-test-use-001 --location eastus` | `New-AzVirtualNetwork -ResourceGroupName rg-s0p01-test-frc-001 -Name vnet-test-test-use-001 -Location eastus -AddressPrefix 10.0.0.0/16` | `--location eastus` = une région hors de la liste autorisée. Le refus affiche `RequestDisallowedByPolicy`, l'assignation en cause et le message de non-conformité, ce que le portail ne montre pas toujours. Rien n'est créé. |
| Créer un resource group sans tags (doit échouer) | `az group create --name rg-s0p01-sanstags-frc-001 --location francecentral` | `New-AzResourceGroup -Name rg-s0p01-sanstags-frc-001 -Location francecentral` | Pas de `--tags`, donc l'initiative de tags refuse. À lancer avec le compte admin : avec un compte sans droits, le refus viendrait du RBAC, pas de la policy. |

## Exporter et anonymiser

| Ce que je veux faire | Azure CLI (Bash) | Azure PowerShell | Explication |
|---|---|---|---|
| Enregistrer une sortie dans un fichier JSON | `az policy assignment list --scope $MG > s0p01-assignations-brut.json` | `Get-AzPolicyAssignment -Scope $MG \| ConvertTo-Json -Depth 20 \| Out-File s0p01-assignations-brut.json` | `>` envoie le résultat dans un fichier au lieu de l'écran (sans `-o table`, la CLI sort du JSON). En PowerShell, `ConvertTo-Json` transforme l'objet en JSON ; `-Depth 20` évite de couper les niveaux profonds ; `Out-File` écrit le fichier. |
| Vérifier qu'il ne reste pas de domaine | `grep -i "onmicrosoft" propre.json` | `Select-String -Path propre.json -Pattern "onmicrosoft"` | Cherche le mot dans le fichier, sans tenir compte des majuscules (`-i`). Il ne doit rester que `@tenant.onmicrosoft.com`. |

Pour remplacer les ID et les domaines avant de publier, les expressions sont trop longues pour tenir dans le tableau :

```bash
sed -E \
  -e 's/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/00000000-0000-0000-0000-000000000000/g' \
  -e 's/@[A-Za-z0-9.-]+\.[A-Za-z]+/@tenant.onmicrosoft.com/g' \
  brut.json > propre.json
```

```powershell
(Get-Content brut.json -Raw) `
  -replace '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}','00000000-0000-0000-0000-000000000000' `
  -replace '@[A-Za-z0-9.-]+\.[A-Za-z]+','@tenant.onmicrosoft.com' |
  Set-Content propre.json
```

Deux remplacements. Le premier cherche tout ce qui a la forme d'un GUID (8-4-4-4-12 caractères) et le remplace par des zéros. Le second remplace tout ce qui suit un `@` par un domaine fictif. En sed, `s/…/…/g` veut dire « remplacer partout », `-E` active les expressions régulières étendues et `-e` enchaîne plusieurs règles. Le fichier brut n'est pas modifié.

Un piège en PowerShell avec les tags d'une managed identity : la propriété s'appelle `Tag`, au singulier, et `ConvertTo-Json` la sort vide. Il faut passer par sa propre conversion :

```powershell
$tags = $id.Tag.ToJsonString() | ConvertFrom-Json
```

`ToJsonString()` transforme l'objet en texte JSON, et `ConvertFrom-Json` en refait un objet normal, qu'on peut ranger dans l'export.

## Petits réflexes

- `-o table` en Azure CLI pour lire, la sortie par défaut (JSON) pour exporter.
- `--query` (Azure CLI) et `Select-Object` (PowerShell) pour ne garder que les colonnes utiles.
- `-o none` dans un workflow : la commande n'affiche rien, donc aucun ID ne finit dans un journal public.
- Dans Cloud Shell sans stockage, les fichiers disparaissent à la fermeture : on les télécharge avant.
