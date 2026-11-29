# Aide-mémoire des commandes Azure

Les commandes dont je me suis servi dans le lab, rangées par ce qu'elles permettent de faire. Pour chaque action : la commande en Azure CLI (Bash), la même en Azure PowerShell, puis ce que veut dire chaque morceau. Je complète ce fichier à la fin de chaque partie. Pour tous les paramètres : `az <commande> --help` ou `Get-Help <cmdlet> -Detailed`.

Dans les exemples, `$MG` et `$SUB` sont les portées du management group et de l'abonnement (voir la première section). Les commandes trop longues sont coupées sur plusieurs lignes : `\` en fin de ligne en Bash, `` ` `` (accent grave) en PowerShell.

## Sommaire

- [Se connecter et choisir l'abonnement](#se-connecter-et-choisir-labonnement)
- [Management groups](#management-groups)
- [Rôles (RBAC)](#rôles-rbac)
- [Azure Policy](#azure-policy)
- [Resource groups et locks](#resource-groups-et-locks)
- [Resource providers](#resource-providers)
- [Coûts et alertes](#coûts-et-alertes)
- [Defender for Cloud](#defender-for-cloud)
- [Tester un refus de policy](#tester-un-refus-de-policy)
- [Exporter et anonymiser](#exporter-et-anonymiser)

---

## Se connecter et choisir l'abonnement

### Me connecter

```bash
az login
```
```powershell
Connect-AzAccount
```
Ouvre une page de connexion et garde le jeton dans le profil. Dans Cloud Shell, on est déjà connecté.

### Voir l'abonnement actif

```bash
az account show -o table
```
```powershell
Get-AzContext
```
`account` = l'abonnement, `show` = afficher. `-o table` donne un tableau lisible au lieu du JSON. `Get-AzContext` montre le compte, le tenant et l'abonnement utilisés.

### Changer d'abonnement

```bash
az account set --subscription sub-orsane-lab-001
```
```powershell
Set-AzContext -Subscription sub-orsane-lab-001
```
Change l'abonnement sur lequel les commandes suivantes vont agir. On peut donner son nom ou son ID.

### Récupérer l'ID de l'abonnement

```bash
az account show --query id -o tsv
```
```powershell
(Get-AzContext).Subscription.Id
```
`--query id` ne garde que le champ `id`. `-o tsv` le sort en texte brut, sans guillemets, pour pouvoir le réutiliser. En PowerShell, on lit la propriété `Subscription.Id` de l'objet renvoyé.

### Préparer les portées

```bash
MG=/providers/Microsoft.Management/managementGroups/mg-orsane
SUB=/subscriptions/$(az account show --query id -o tsv)
```
```powershell
$MG  = "/providers/Microsoft.Management/managementGroups/mg-orsane"
$SUB = "/subscriptions/$((Get-AzContext).Subscription.Id)"
```
Azure désigne toujours une portée par un chemin. On le range dans une variable pour ne pas le retaper. `$( … )` lance la commande entre parenthèses et colle son résultat dans le texte. En Bash, pas d'espace autour du `=`.

---

## Management groups

### Voir un management group et tout ce qu'il contient

```bash
az account management-group show --name mg-orsane --expand --recurse
```
```powershell
Get-AzManagementGroup -GroupName mg-orsane -Expand -Recurse
```
`--name` = l'ID du management group, pas son nom affiché. `--expand` ajoute ses enfants (abonnements, sous-groupes), `--recurse` descend dans toute l'arborescence.

---

## Rôles (RBAC)

### Lister les rôles donnés sur le management group

```bash
az role assignment list --scope $MG -o table
```
```powershell
Get-AzRoleAssignment -Scope $MG
```
`role assignment` = une attribution de rôle (qui, quel rôle, où). `--scope` dit où regarder.

### Lister les rôles sur l'abonnement, hérités compris

```bash
az role assignment list --scope $SUB --include-inherited -o table
```
```powershell
Get-AzRoleAssignment -Scope $SUB
```
`--include-inherited` ajoute les rôles donnés plus haut (sur `mg-orsane`) qui descendent jusqu'à l'abonnement. PowerShell les montre déjà par défaut.

---

## Azure Policy

### Lister les assignations d'un management group

```bash
az policy assignment list --scope $MG -o table
```
```powershell
Get-AzPolicyAssignment -Scope $MG
```
Une *assignment*, c'est une règle posée à un endroit avec ses paramètres.

### Vérifier le mode d'application de chaque assignation

```bash
az policy assignment list --scope $MG \
  --query "[].{nom:displayName, mode:enforcementMode}" -o table
```
```powershell
Get-AzPolicyAssignment -Scope $MG |
  Select-Object @{n='nom';e={$_.DisplayName}}, @{n='mode';e={$_.EnforcementMode}}
```
`[]` parcourt chaque assignation, `{nom:…, mode:…}` choisit deux champs et leur donne un nom de colonne. `Default` veut dire que la règle bloque vraiment ; `Enroll` ou `DoNotEnforce`, non. En PowerShell, `Select-Object` fait le même tri et `$_` désigne l'objet en cours.

### Retrouver le nom technique de mes initiatives

```bash
az policy set-definition list --management-group mg-orsane \
  --query "[?policyType=='Custom'].{nom:name, affiche:displayName}" -o table
```
```powershell
Get-AzPolicySetDefinition -ManagementGroupName mg-orsane -Custom |
  Select-Object Name, DisplayName
```
`set-definition` = une initiative, un paquet de policies. `[?policyType=='Custom']` ne garde que les miennes, sans les centaines de définitions de Microsoft. Une initiative créée au portail a souvent un nom technique en chiffres et lettres, différent de son nom affiché.

### Voir une initiative

```bash
az policy set-definition show --name <nom> --management-group mg-orsane
```
```powershell
Get-AzPolicySetDefinition -Name <nom> -ManagementGroupName mg-orsane
```
`<nom>` = le nom technique trouvé juste avant. `--management-group` dit où la définition est enregistrée.

---

## Resource groups et locks

### Voir un resource group

```bash
az group show --name rg-platform-shared-frc-001
```
```powershell
Get-AzResourceGroup -Name rg-platform-shared-frc-001
```
`group` = resource group. La sortie montre sa région (`location`) et ses tags.

### Créer un resource group avec ses tags

```bash
az group create --name <nom> --location francecentral \
  --tags env=test workload=s0p01 owner=infra-cloud costCenter=dsi-infra-cloud \
         saison=S0 partie=S0P01 dataClass=interne ttl=2026-11-28
```
```powershell
New-AzResourceGroup -Name <nom> -Location francecentral -Tag @{
  env='test'; workload='s0p01'; owner='infra-cloud'; costCenter='dsi-infra-cloud'
  saison='S0'; partie='S0P01'; dataClass='interne'; ttl='2026-11-28'
}
```
`--location` = la région. `--tags` prend des paires `clé=valeur` séparées par des espaces. En PowerShell, les tags s'écrivent comme une table `@{clé='valeur'; …}`. Sans les 8 tags, ma policy refuse.

### Supprimer un resource group

```bash
az group delete --name <nom>
```
```powershell
Remove-AzResourceGroup -Name <nom>
```
Supprime le groupe et tout ce qu'il contient. La commande demande confirmation. Un lock CanNotDelete la bloque.

### Lister les locks d'un resource group

```bash
az lock list --resource-group rg-platform-shared-frc-001 -o table
```
```powershell
Get-AzResourceLock -ResourceGroupName rg-platform-shared-frc-001
```
`level` vaut `CanNotDelete` (affiché « Delete » au portail) ou `ReadOnly`.

---

## Resource providers

### Voir si un fournisseur est enregistré

```bash
az provider show --namespace Microsoft.Insights --query registrationState -o tsv
```
```powershell
Get-AzResourceProvider -ProviderNamespace Microsoft.Insights
```
Un *resource provider* est le service Azure derrière un type de ressource (`Microsoft.Insights` = Azure Monitor). `registrationState` vaut `Registered` ou `NotRegistered`.

### Enregistrer un fournisseur

```bash
az provider register --namespace Microsoft.Insights
```
```powershell
Register-AzResourceProvider -ProviderNamespace Microsoft.Insights
```
Autorise l'abonnement à utiliser ce service. C'est gratuit, ça ne crée rien et ça prend quelques minutes. Sans ça, la création échoue avec « not registered to use namespace ».

---

## Coûts et alertes

### Lister les budgets de l'abonnement

```bash
az consumption budget list
```
```powershell
Get-AzConsumptionBudget
```
Sans portée précisée, lit les budgets de l'abonnement actif : montant, période, seuils. La CLI peut afficher un avertissement « preview », sans gravité.

### Lister les action groups

```bash
az monitor action-group list --resource-group rg-platform-shared-frc-001
```
```powershell
Get-AzActionGroup -ResourceGroupName rg-platform-shared-frc-001
```
`monitor` = Azure Monitor. Un *action group* est la liste des destinataires d'une alerte (e-mail, notification sur l'appli…).

### Lister les alertes du journal d'activité et vérifier qu'elles sont actives

```bash
az monitor activity-log alert list --resource-group rg-platform-shared-frc-001 \
  --query "[].{nom:name, active:enabled}" -o table
```
```powershell
Get-AzActivityLogAlert -ResourceGroupName rg-platform-shared-frc-001 |
  Select-Object Name, Enabled
```
Les règles qui surveillent le journal d'activité (attribution de rôle, suppression de lock, création de VM), plus Service Health. `enabled` doit valoir `true`. Sans `--query`, on a le détail complet de chaque règle.

---

## Defender for Cloud

### Voir le niveau de chaque plan

```bash
az security pricing list --query "value[].{plan:name, niveau:pricingTier}" -o table
```
```powershell
Get-AzSecurityPricing | Select-Object Name, PricingTier
```
Chaque plan a un niveau : `Free` (désactivé) ou `Standard` (payant, sauf Foundational CSPM qui est gratuit). La liste est rangée sous `value` ; si la requête ne renvoie rien, enlever `value`.

### Voir les contacts de notification

```bash
az security contact list
```
```powershell
Get-AzSecurityContact
```
L'adresse qui reçoit les alertes de Defender et le niveau de sévérité choisi.

---

## Tester un refus de policy

### Créer un virtual network dans une région interdite (doit échouer)

```bash
az network vnet create --resource-group rg-s0p01-test-frc-001 \
  --name vnet-test-test-use-001 --location eastus
```
```powershell
New-AzVirtualNetwork -ResourceGroupName rg-s0p01-test-frc-001 `
  -Name vnet-test-test-use-001 -Location eastus -AddressPrefix 10.0.0.0/16
```
`eastus` est hors de la liste autorisée. Le refus affiche `RequestDisallowedByPolicy`, l'assignation en cause et le message de non-conformité, ce que le portail ne montre pas toujours. Rien n'est créé.

### Créer un resource group sans tags (doit échouer)

```bash
az group create --name rg-s0p01-sanstags-frc-001 --location francecentral
```
```powershell
New-AzResourceGroup -Name rg-s0p01-sanstags-frc-001 -Location francecentral
```
Pas de tags, donc l'initiative refuse. À lancer avec le compte admin : avec un compte sans droits, le refus viendrait du RBAC, pas de la policy.

---

## Exporter et anonymiser

### Enregistrer une sortie dans un fichier JSON

```bash
az policy assignment list --scope $MG > s0p01-assignations-brut.json
```
```powershell
Get-AzPolicyAssignment -Scope $MG |
  ConvertTo-Json -Depth 20 | Out-File s0p01-assignations-brut.json
```
`>` envoie le résultat dans un fichier au lieu de l'écran (sans `-o table`, la CLI sort du JSON). En PowerShell, `ConvertTo-Json` transforme l'objet en JSON, `-Depth 20` évite de couper les niveaux profonds, `Out-File` écrit le fichier.

### Remplacer les ID et les domaines avant de publier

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

### Vérifier qu'il ne reste pas de domaine

```bash
grep -i "onmicrosoft" propre.json
```
```powershell
Select-String -Path propre.json -Pattern "onmicrosoft"
```
Cherche le mot dans le fichier, sans tenir compte des majuscules (`-i`). Il ne doit rester que `@tenant.onmicrosoft.com`.

---

## Petits réflexes

- `-o table` en Azure CLI pour lire, la sortie par défaut (JSON) pour exporter.
- `--query` (Azure CLI) et `Select-Object` (PowerShell) pour ne garder que les colonnes utiles.
- Dans Cloud Shell sans stockage, les fichiers disparaissent à la fermeture : on les télécharge avant.
