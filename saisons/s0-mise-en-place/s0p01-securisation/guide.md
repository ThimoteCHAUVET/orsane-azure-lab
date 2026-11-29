# S0P01 – Le pas-à-pas : sécuriser le tenant et l'abonnement

Voilà comment j'ai sécurisé mon tenant et mon abonnement Azure avant d'y déployer quoi que ce soit, dans l'ordre où je l'ai fait, avec les endroits où je me suis planté.

Quelques remarques avant de commencer :
- J'ai fait tout ça en novembre 2026. Le portail Azure et le centre d'administration Entra changent souvent, donc certains noms de menus peuvent avoir bougé. J'ai mis un ⚠️ là où je ne suis pas sûr du libellé exact.
- Mes comptes s'appellent `thimote.chauvet` et `adm-thimote` : remplace par les tiens.
- `<tenant>`, c'est ton domaine `…onmicrosoft.com`. Masque-le sur tes captures. Chez moi, il était fabriqué à partir de mon adresse mail perso, et je ne l'ai compris qu'à la fin.

Il te faut un abonnement Azure Pay-As-You-Go avec son tenant Entra ID Free, Microsoft Authenticator sur ton téléphone, un PC Windows avec Windows Hello, et un compte Bitwarden gratuit. Compte une huitaine d'heures. Ça ne coûte rien.

Les documents qui vont avec : [comptes et rôles](../../../docs/securite/comptes-et-roles.md), [nommage](../../../docs/conventions/nommage.md), [tags](../../../docs/conventions/tags.md), [garde-fous de coût](../../../docs/couts/garde-fous.md).

## Les étapes

1. [Protéger le compte perso](#1-protéger-le-compte-perso)
2. [Renommer le tenant et l'abonnement](#2-renommer-le-tenant-et-labonnement)
3. [Fermer les réglages trop ouverts](#3-fermer-les-réglages-trop-ouverts)
4. [Choisir les méthodes de connexion](#4-choisir-les-méthodes-de-connexion)
5. [Créer le compte admin](#5-créer-le-compte-admin)
6. [Créer les deux comptes d'urgence](#6-créer-les-deux-comptes-durgence)
7. [Tester les comptes d'urgence](#7-tester-les-comptes-durgence)
8. [Créer le compte du quotidien](#8-créer-le-compte-du-quotidien)
9. [Créer le management group](#9-créer-le-management-group)
10. [Donner les rôles Azure](#10-donner-les-rôles-azure)
11. [Poser les policies](#11-poser-les-policies)
12. [Imposer les tags](#12-imposer-les-tags)
13. [Créer et verrouiller le resource group du socle](#13-créer-et-verrouiller-le-resource-group-du-socle)
14. [Budget et action group](#14-budget-et-action-group)
15. [Alertes de sécurité et Defender](#15-alertes-de-sécurité-et-defender)
16. [Relire et exporter en ligne de commande](#16-relire-et-exporter-en-ligne-de-commande)
17. [Vérifier que tout bloque bien](#17-vérifier-que-tout-bloque-bien)
18. [Faire le ménage](#18-faire-le-ménage)

---

## 1. Protéger le compte perso

1. Va sur account.microsoft.com > Sécurité > ⚠️ Options de connexion avancées.
2. Active le compte sans mot de passe et valide dans Authenticator.
3. Sur la même page, génère un code de récupération et note-le sur papier.

Pas de capture ici, c'est une page perso.

### Pourquoi ce réglage

Le compte qui a créé l'abonnement, c'est un compte Microsoft grand public, pas un compte du tenant. Les règles que tu vas poser dans Entra ne s'appliquent pas vraiment à lui, et pourtant il a tous les droits : facturation, Global Admin, Owner. Sans mot de passe, il n'y a plus rien à voler par phishing. Le code de récupération, c'est ta seule porte de secours si tu perds ton téléphone, Microsoft ne pourra pas t'aider.

J'ai choisi de lui laisser ses rôles comme dernier recours, mais je ne m'en sers jamais pour administrer. Dans une vraie banque, ce compte n'aurait aucun droit.

---

## 2. Renommer le tenant et l'abonnement

1. entra.microsoft.com > Entra ID > Overview > onglet Properties.
2. Name : `Banque Orsane - Lab`, puis Save.
3. Regarde en bas de la page si les security defaults sont actifs.
4. Dans le portail Azure : Subscriptions > ton abonnement > Overview > Rename : `sub-orsane-lab-001`.

Piège : le nom en haut à droite du portail peut mettre une heure à changer. Déconnecte-toi et reconnecte-toi.

![Propriétés du tenant](captures/01a-tenant-proprietes.png)
![Vue d'ensemble de l'abonnement](captures/01b-subscription-overview.png)

### Pourquoi ce réglage

Le tenant, c'est l'annuaire (comptes, groupes, applis). L'abonnement, c'est là où vivent les ressources et la facture, et il fait confiance à un seul tenant. Le nom affiché se change quand tu veux. Le domaine `…onmicrosoft.com`, lui, est définitif : pour le cacher au quotidien, il faudra un domaine perso plus tard.

Mon tenant n'était pas vide, il restait des choses d'un vieil usage du compte. J'ai fait le ménage plutôt que de créer un second tenant, ce qu'un tenant gratuit ne peut plus faire de toute façon.

---

## 3. Fermer les réglages trop ouverts

1. Entra ID > Users > User settings :
   - Users can register applications : No
   - Users can register agent identity blueprints : No
   - Restrict non-admin users from creating tenants : Yes
   - Guest user access restrictions : la dernière option (most restrictive)
   - Restrict access to Microsoft Entra admin center : Yes
2. Save.
3. Entra ID > Enterprise apps > Consent and permissions > User consent settings : Do not allow user consent, puis Save.
4. Entra ID > External Identities > External collaboration settings :
   - Guest user access : most restrictive
   - Guest invite restrictions : Only users assigned to specific admin roles can invite guest users
5. Save.

Piège : recharge la page après avoir sauvegardé. Chez moi, un réglage des invités n'avait pas été enregistré. Si Save et Discard sont encore cliquables, c'est que rien n'est parti.

![User settings](captures/02a-user-settings.png)
![Consentement des utilisateurs](captures/02b-user-consent.png)
![Collaboration externe](captures/02c-external-collaboration.png)

### Pourquoi ce réglage

Par défaut, n'importe quel utilisateur peut créer une app registration et lui ajouter un secret. Avec un compte volé, ça fait une porte dérobée qui survit même au changement de mot de passe. Les agent identity blueprints (un réglage récent, pour les agents IA) posent le même problème, donc même réponse.

Le consentement, c'est quand quelqu'un clique « Accepter » sur une appli qui veut lire ses mails ou son profil. Pas besoin de voler de mot de passe, l'appli garde l'accès. Il existe une option intermédiaire (éditeurs vérifiés, permissions faibles) qui va bien pour une entreprise classique. Pour une banque, j'ai pris la plus stricte.

Pour les invités, « most restrictive » veut dire qu'un prestataire ne voit que ses propres objets, pas tout l'annuaire. La restriction du centre d'administration, elle, c'est surtout du confort : l'annuaire reste lisible en PowerShell.

---

## 4. Choisir les méthodes de connexion

1. Entra ID > Authentication methods > Policies > Passkey (FIDO2).
2. Onglet Enable and target : Enable, All users.
3. Onglet Configure : je garde le profil par défaut (Enforce attestation : No, types Device-bound et Synced). Save.
4. Toujours dans la liste : SMS > Disable > Save, puis Voice call > Disable > Save.
5. Entra ID > Overview > Properties > Manage security defaults : vérifie que c'est sur Enabled.

![Politique des méthodes](captures/03a-methodes-policies.png)
![Passkey (FIDO2)](captures/03b-passkey-profil.png)
![Security defaults](captures/03c-security-defaults.png)

### Pourquoi ce réglage

Les security defaults, c'est la sécurité de base gratuite. Tout le monde doit avoir une MFA, les admins la font à chaque connexion, et toute action sur Azure (portail, CLI, PowerShell) la demande. Leur limite : un simple utilisateur ne la fait que « quand c'est nécessaire » sur les autres applis. Conditional Access fera mieux, mais il faut une licence P1.

Une passkey ne marche que sur le vrai site où elle a été créée, donc un faux site de connexion ne peut rien en faire. « Device-bound », elle reste sur l'appareil (Authenticator, Windows Hello). « Synced », elle est copiée dans un coffre comme Bitwarden. Les passkeys synchronisées ne savent pas prouver le modèle de l'appareil (l'attestation) : si on l'exige, Bitwarden est refusé. D'où le No.

Le SMS et l'appel vocal, je les coupe parce que c'est ce qui se pirate le plus facilement.

---

## 5. Créer le compte admin

1. Entra ID > Users > New user > Create new user : `adm-thimote`, mot de passe généré et rangé dans Bitwarden.
2. Entra ID > Roles & admins > Global Administrator > Add assignments > `adm-thimote`.
3. Sur le téléphone Android, avant tout : Paramètres > ⚠️ Mots de passe, clés d'accès et saisie automatique > Service préféré : Microsoft Authenticator.
4. En navigation privée, va sur mysignins.microsoft.com/security-info avec `adm-thimote`. Change le mot de passe et ajoute Authenticator (notification).
5. Ajouter une méthode de connexion > Clé d'accès dans Microsoft Authenticator, et suis les étapes sur le téléphone.

Piège : sans l'étape 3, mon téléphone a mis la passkey dans Google Password Manager. Je ne voulais pas que mon compte admin dépende de mon compte Google, donc je l'ai supprimée (dans les infos de sécurité et dans Google) et j'ai recommencé.

Autre piège : je suis resté bloqué sur une fenêtre « Aucune connexion disponible ». J'en suis sorti avec Annuler > Utiliser mon mot de passe, puis en validant la notif.

![Méthodes du compte admin](captures/04-adm-methodes.png)

À partir de là, je fais tout avec ce compte, en navigation privée.

### Pourquoi ce réglage

Il y a deux systèmes de rôles qui ne se parlent pas. Les rôles Entra (Global Admin…) gèrent l'annuaire. Les rôles Azure (Owner, Contributor, Reader) gèrent les ressources. Être Global Admin ne permet pas de toucher à une VM.

Avoir un compte admin séparé du compte de tous les jours, ça limite les dégâts si je clique sur un mauvais lien. Sa passkey reste sur le téléphone et ne partage aucun support avec les comptes d'urgence.

---

## 6. Créer les deux comptes d'urgence

1. Crée `bg-01` et `bg-02` comme le compte admin, avec Global Administrator. Aucun rôle Azure.
2. Prépare Bitwarden dans Edge, où il n'y a que l'extension Bitwarden :
   - si ton compte Bitwarden est en Europe, choisis le serveur ⚠️ bitwarden.eu dans l'extension, sinon la connexion échoue ;
   - coche le réglage qui propose d'enregistrer les passkeys ;
   - crée un identifiant par compte.
3. Première connexion de `bg-01` sur mysignins.microsoft.com/security-info. Mets un mot de passe de 64 caractères généré par Bitwarden et enregistre-le tout de suite. Si on te propose Authenticator, passe.
4. Ajoute une clé d'accès deux fois : une avec Windows Hello, une avec Bitwarden.
5. Si Authenticator apparaît dans les méthodes de ces comptes, supprime-le.
6. Pareil pour `bg-02`.

Piège : Windows enregistrait mes passkeys dans Windows Hello alors que je voulais Bitwarden, sans rien me demander. Et une passkey Windows Hello ne s'exporte pas. Vérifie dans l'extension Bitwarden que l'identifiant contient bien une passkey, sinon recommence en choisissant Bitwarden dans la fenêtre de Windows. Au final, avoir les deux sur chaque compte, c'est mieux.

![Méthodes de bg-01](captures/05a-bg-01-methodes.png)
![Méthodes de bg-02](captures/05b-bg-02-methodes.png)

Le mot de passe maître et le code de récupération de Bitwarden vont sur papier, avec la procédure d'urgence.

### Pourquoi ce réglage

Les comptes d'urgence servent le jour où plus rien ne marche : MFA en panne, compte admin bloqué ou piraté. Il en faut deux, au cas où l'un des deux lâche. Ils sont Global Admin en permanence parce qu'en pleine crise, on n'a pas le temps d'activer un rôle.

Chaque compte a deux passkeys. Si le PC meurt, il reste Bitwarden ; si Bitwarden pose problème, il reste le PC. Et aucun ne dépend du téléphone, qui sert déjà au compte admin. Dans une vraie banque, on aurait une clé physique par compte, rangée au coffre.

---

## 7. Tester les comptes d'urgence

1. Dans Edge en InPrivate, connecte-toi à entra.microsoft.com avec `bg-01`, une fois avec Windows Hello et une fois avec Bitwarden. Pareil pour `bg-02`.
2. Une seule fois, avec `bg-01` : Entra ID > Overview > Properties > Access management for Azure resources : Yes, Save.
3. Déconnecte-toi, reconnecte-toi, et vérifie dans le portail Azure (Management groups) que tu vois tout.
4. Remets No et sauvegarde.
5. Avec `adm-thimote` : Entra ID > Monitoring & health > Sign-in logs, filtre sur `bg-01` puis `bg-02`.

Piège : en tenant gratuit, les journaux de connexion ne restent que 7 jours. Prends ta capture tout de suite.

![Journaux de connexion des comptes d'urgence](captures/06a-bg-sign-in-logs.png)
![Élévation retirée](captures/06b-elevation-retiree.png)

### Pourquoi ce réglage

Un compte d'urgence qu'on n'a jamais testé ne marchera pas le jour où on en a besoin. L'élévation d'accès donne au Global Admin le rôle User Access Administrator tout en haut d'Azure, et avec ça il peut se donner n'importe quel droit. C'est le chemin de secours des comptes d'urgence, qui n'ont aucun rôle Azure. On l'enlève tout de suite parce que ce pouvoir reste actif tant qu'on ne l'a pas retiré. Et il faut se reconnecter pour qu'il s'applique.

---

## 8. Créer le compte du quotidien

1. Entra ID > Users > New user : `thimote.chauvet`, aucun rôle Entra.
2. Première connexion en navigation privée sur mysignins.microsoft.com/security-info : nouveau mot de passe, Authenticator, puis une clé d'accès dans Authenticator.
3. Pour ne plus confondre ce compte avec mon compte perso dans les listes, j'ai changé le nom affiché du compte perso dans le tenant : Users > le compte > Properties > ⚠️ crayon de la partie Identity > `Thimoté Chauvet (perso)`.

![Méthodes du compte du quotidien](captures/17-methodes-quotidien.png)

### Pourquoi ce réglage

C'est le compte que j'utilise tout le temps, donc celui qui a le plus de chances de se faire voler. Il peut tout voir mais rien casser, et il n'a aucun droit sur l'annuaire. Un compte par personne, ça permet aussi de savoir qui a fait quoi dans les journaux.

---

## 9. Créer le management group

1. Portail Azure > Management groups > Create : ID `mg-orsane`, nom `Banque Orsane`.
2. Pour régler la hiérarchie, il faut un droit tout en haut. Avec `adm-thimote` : Entra ID > Overview > Properties > Access management for Azure resources : Yes. Déconnexion, reconnexion.
3. Management groups > Tenant Root Group > Access control (IAM) > Add role assignment pour `adm-thimote` :
   - Hierarchy Settings Administrator si tu n'as que les réglages à faire ;
   - Owner, temporairement, s'il faut déplacer l'abonnement depuis un ancien management group (c'était mon cas).
   Reconnecte-toi encore.
4. Ouvre `mg-orsane` > ⚠️ Add subscription > `sub-orsane-lab-001`. Supprime l'ancien management group quand il est vide.
5. Sur la page Management groups (la liste, pas le Tenant Root Group), onglet Settings : management group par défaut `mg-orsane`, et la permission pour créer des management groups activée.
6. `mg-orsane` > Access control (IAM) > Add role assignment > Owner (onglet Privileged administrator roles) > `adm-thimote`.
7. Retire le rôle donné en haut, puis remets l'élévation sur No.

Piège : sans reconnexion après l'élévation, le bouton Add role assignment reste grisé. J'ai perdu du temps là-dessus.

Autre piège : pour déplacer un abonnement, il faut des droits sur le management group d'où il part, pas seulement sur celui où il arrive. Mon abonnement était dans un vieux `mg-lab` que mon compte admin ne voyait même pas.

![Hiérarchie](captures/08a-mg-orsane.png)
![Paramètres de hiérarchie](captures/08b-hierarchy-settings.png)

### Pourquoi ce réglage

Un management group, c'est un dossier d'abonnements. Ce que tu poses dessus (policies, rôles) descend sur tout ce qu'il contient. Avec `mg-orsane` comme groupe par défaut, un nouvel abonnement arrive directement sous les règles, au lieu d'atterrir tout en haut sans protection. Ces réglages appartiennent à la racine, d'où le droit temporaire là-haut.

---

## 10. Donner les rôles Azure

1. Management groups > `mg-orsane` > Access control (IAM) > Add > Add role assignment.
2. Onglet Job function roles : Reader (Lecteur si ton portail est en français), puis Next.
3. Members > Select members > `thimote.chauvet` > Select > Review + assign.
4. Vérifie avec l'onglet Check access.

![Attributions de rôles sur mg-orsane](captures/09a-mg-role-assignments.png)
![Accès effectif du compte du quotidien](captures/09b-check-access-quotidien.png)
![Global Administrators](captures/09c-global-admins.png)

### Pourquoi ce réglage

Un rôle Azure, c'est qui, quoi et où, et ça descend vers le bas. Reader voit tout mais ne peut rien créer, rien supprimer, ni donner de droits, ni lire les secrets d'un Key Vault. Les quatre rôles de base à connaître : Owner fait tout, Contributor fait tout sauf les droits et les locks, Reader regarde, et User Access Administrator ne gère que les droits.

J'ai quatre Global Admins (l'admin, les deux comptes d'urgence et mon compte perso), sous la limite de cinq que conseille Microsoft.

---

## 11. Poser les policies

Écris d'abord tes conventions ([nommage](../../../docs/conventions/nommage.md), [tags](../../../docs/conventions/tags.md)). Les policies ne font qu'appliquer ce qui est écrit.

1. Policy > Authoring > Assignments > Assign policy.
2. Scope : `mg-orsane`. Policy definition : Allowed locations.
3. Policy enforcement : Enabled.
4. Onglet Parameters : décoche « Only show parameters that need input », puis coche France Central, West Europe, Sweden Central (et France South, que j'ai ajoutée).
5. Onglet Non-compliance messages : écris ce qui est refusé et ce qui est autorisé.
6. Review + create.
7. Recommence pour :
   - Allowed locations for resource groups, avec les mêmes régions ;
   - Allowed virtual machine size SKUs : `Standard_B1s`, `B1ms`, `B2s`, `B2ms`, `B2ats_v2`, `B2als_v2`, `D2s_v5`, `D2as_v5` ;
   - Not allowed resource types : `Microsoft.Network/ddosProtectionPlans`, `Microsoft.Network/expressRouteCircuits`, `Microsoft.Sql/managedInstances`, `Microsoft.HardwareSecurityModules/dedicatedHSMs`, `Microsoft.KeyVault/managedHSMs`, `Microsoft.AVS/privateClouds`, `Microsoft.Databricks/workspaces`, `Microsoft.HDInsight/clusters`, `Microsoft.Fabric/capacities`, `Microsoft.Synapse/workspaces/sqlPools`, `Microsoft.Batch/batchAccounts/pools`.

Le piège qui m'a le plus eu : il y a maintenant un mode « Enroll » dans Policy enforcement. J'avais créé mes policies comme ça, et un resource group en East US sans tags est passé sans problème. En Enroll, rien n'est bloqué tant qu'on n'a pas inscrit de périmètre. Mets Enabled.

Dans la liste des types interdits, il y a des types aux noms presque identiques (`Microsoft.AzureArcData/SqlManagedInstances`, `Microsoft.Databricks/workspaces/dbWorkspaces`). J'ai pris les mauvais au début. Si le bon n'apparaît pas, enregistre son resource provider dans Subscriptions > Resource providers (`Microsoft.Sql`, `Microsoft.Databricks`) et rouvre la liste.

Et quand j'ai modifié une assignation, son message d'erreur a disparu. Revérifie-le après chaque modif.

Après une nouvelle assignation, attends un quart d'heure ou une demi-heure avant de tester.

![Assignations](captures/10a-policy-assignments.png)
![Paramètres d'une assignation](captures/10b-policy-parametres.png)

### Pourquoi ce réglage

Une définition, c'est la règle. Une assignation, c'est la règle posée à un endroit avec ses paramètres. En Deny, le déploiement est refusé avant d'exister : rien n'est créé, rien n'est facturé.

Il faut deux policies de régions parce qu'Allowed locations ne regarde pas les resource groups. Avec elle seule, on pourrait créer un resource group aux États-Unis.

Les petites tailles de VM et les types interdits, c'est pour bloquer ce qui coûte une fortune ou ce qu'un pirate lancerait pour miner. France South est la région jumelle de France Central, mais Microsoft n'y donne accès que sur demande, pour la reprise après sinistre.

---

## 12. Imposer les tags

1. Policy > Authoring > Definitions > Initiative definition.
2. Definition location : `mg-orsane`. Name : `ini-orsane-tags`.
3. Ajoute la policy Require a tag on resource groups huit fois (pas « Require a tag and its value »).
4. Pour chacune, Tag Name : `env`, `workload`, `owner`, `costCenter`, `saison`, `partie`, `dataClass`, `ttl`.
5. Review + create.
6. Sur l'initiative : Assign, scope `mg-orsane`, Policy enforcement : Enabled, un message d'erreur, Create.

![Initiative](captures/11a-initiative-tags.png)
![Création de l'initiative](captures/11b-initiative-creation.png)

### Pourquoi ce réglage

Une initiative, c'est plusieurs policies assignées d'un coup. « Require a tag » vérifie juste que le tag existe. « Require a tag and its value » imposerait la même valeur partout, ce qui ne marche pas ici (`env=test` d'un côté, `shared` de l'autre).

J'impose les tags sur les resource groups seulement. Azure crée plein de ressources tout seul (disques, cartes réseau), et un refus sur chaque ressource ferait planter la moitié des déploiements. Les ressources hériteront des tags plus tard, en S1P02. Seule limite : la valeur n'est pas vérifiée, une faute de frappe passe.

---

## 13. Créer et verrouiller le resource group du socle

1. Resource groups > Create : `rg-platform-shared-frc-001`, en France Central.
2. Onglet Tags :

   | Name | Value |
   |---|---|
   | `env` | `shared` |
   | `workload` | `platform` |
   | `owner` | `infra-cloud` |
   | `costCenter` | `dsi-infra-cloud` |
   | `saison` | `S0` |
   | `partie` | `S0P01` |
   | `dataClass` | `interne` |
   | `ttl` | `permanent` |

3. Review + create. Celui-là doit passer.
4. Ouvre-le > Settings > Locks > Add : `lock-socle`, type Delete.

![Tags du socle](captures/12a-rg-platform-tags.png)
![Lock du socle](captures/12b-rg-platform-lock.png)

### Pourquoi ce réglage

Ce resource group garde ce qui doit durer, comme l'action group et les alertes. Ses tags disent qu'il sert à tout le monde (`shared`) et qu'il ne faut jamais le détruire (`ttl=permanent`). Le lock Delete (CanNotDelete) empêche de le supprimer, même pour un Owner, mais on peut toujours modifier ce qu'il y a dedans. Seuls Owner et User Access Administrator peuvent retirer un lock. Le mode ReadOnly aurait été trop strict pour un socle qui évolue.

---

## 14. Budget et action group

1. Subscriptions > ton abonnement > Settings > Resource providers : vérifie que `Microsoft.Insights` et `Microsoft.AlertsManagement` sont Registered, sinon Register.
2. Monitor > Alerts > Action groups > Create :
   - resource group du socle, région Global ;
   - nom `ag-platform-shared-frc-001`, nom court (12 caractères max) `Orsane-Alert` ;
   - onglet Notifications : type Email/SMS message/Push/Voice, nom `notif-email-push`, Email (ton adresse) et Azure app Push Notifications (le compte du quotidien).
3. Accepte le mail « You've been added to an Azure Monitor action group ».
4. Cost Management, sur l'abonnement > Budgets > Add : `budget-orsane-lab-mensuel`, mensuel, 30. Alertes à 50, 80 et 100 % du réel et à 100 % de la prévision, vers l'action group et ton adresse.
5. Cost Management > Cost alerts > ⚠️ Add > type Anomaly > ton adresse.

Piège : l'action group refusait de se créer avec un message sur « microsoft.insights ». Mon vieil abonnement n'avait jamais utilisé Azure Monitor, il fallait faire l'étape 1.

Autre piège : je recevais les alertes sur l'appli mobile mais pas par mail. Je n'avais pas accepté le mail de l'étape 3.

Et n'utilise pas le type « Email Azure Resource Manager Role » : des comptes sans licence n'ont pas de boîte mail.

![Budget et seuils](captures/13a-budget-seuils.png)
![Alerte d'anomalie](captures/13b-anomaly-alert.png)
![Action group](captures/13c-action-group.png)

### Pourquoi ce réglage

Un budget ne coupe rien, il prévient. Et il prévient en retard, parce que les coûts remontent avec 8 à 24 heures de décalage. Un abonnement Pay-As-You-Go n'a aucun plafond. Le seuil sur la prévision aide à voir venir la dérive avant la fin du mois. L'alerte d'anomalie, elle, repère une journée bizarre sans qu'on ait à régler de seuil. Pour vraiment couper, il faudrait brancher une automatisation sur l'action group, je verrai ça dans un bonus.

---

## 15. Alertes de sécurité et Defender

1. Monitor > Alerts > Create > Alert rule, sur l'abonnement. Une règle par signal du journal d'activité :
   - Create role assignment, que j'ai appelée `alert-role-assignment` ;
   - Delete management locks : `alert-lock-delete` ;
   - Create or Update Virtual Machine : `alert-vm-create`.
   Pour chacune : l'action group, le resource group du socle, région Global, et « Enable upon creation » coché.
2. Monitor > Service Health > Health alerts > Create service health alert (France Central et West Europe) : `alert-service-health`.
3. Defender for Cloud > Environment settings > déplie jusqu'à ton abonnement et clique dessus.
4. Defender plans : Foundational CSPM est gratuit, tout le reste doit être sur Off. Ne clique pas sur « Enable all plans » et refuse les essais.
5. Email notifications : ton adresse, coche les alertes de sévérité High, laisse les attack paths décochés (ils viennent avec le plan payant), Save.

![Règles d'alerte](captures/13d-alert-rules.png)
![Plans Defender](captures/13e-defender-plans-off.png)
![Notifications Defender](captures/13f-defender-email.png)

Ensuite, j'ai écrit les [garde-fous de coût](../../../docs/couts/garde-fous.md).

### Pourquoi ce réglage

Le journal d'activité note chaque action d'administration, et les alertes dessus sont gratuites. Quelqu'un qui se donne des droits, quelqu'un qui retire le lock du socle, une VM qui apparaît sans qu'on sache pourquoi : je veux le savoir tout de suite. Service Health me dit si une panne vient de chez Microsoft. Les plans payants de Defender attendront.

---

## 16. Relire et exporter en ligne de commande

1. Ouvre Cloud Shell (l'icône `>_` du portail), en Bash, avec ⚠️ « No storage account required ».
2. Prépare deux variables :
   ```bash
   MG=/providers/Microsoft.Management/managementGroups/mg-orsane
   SUB=/subscriptions/$(az account show --query id -o tsv)
   ```
3. Relis ce que tu as fait :
   ```bash
   az role assignment list --scope $MG -o table
   az role assignment list --scope $SUB --include-inherited -o table
   az policy assignment list --scope $MG --query "[].{nom:displayName, mode:enforcementMode}" -o table
   ```
4. Exporte. Les fichiers bruts restent sur ton PC, dans `exports-bruts/`, que Git ignore :
   ```bash
   az policy assignment list --scope $MG > s0p01-assignations-brut.json
   az policy set-definition list --management-group mg-orsane --query "[?policyType=='Custom'].{nom:name, affiche:displayName}" -o table
   az policy set-definition show --name <nom technique> --management-group mg-orsane > s0p01-initiative-tags-brut.json
   ```
5. Fais une copie sans les ID ni le domaine pour le repo :
   ```bash
   sed -E -e 's/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/00000000-0000-0000-0000-000000000000/g' -e 's/@[A-Za-z0-9.-]+\.[A-Za-z]+/@tenant.onmicrosoft.com/g' s0p01-assignations-brut.json > s0p01-assignations.json
   grep -i "onmicrosoft" s0p01-assignations.json
   ```
6. Télécharge tes fichiers (Manage files > Download) avant de fermer : la session efface tout.

Piège : ma première version ne remplaçait que les ID. Les exports gardaient l'adresse de celui qui a créé chaque policy, avec mon domaine. D'où la deuxième règle du `sed`.

![Relecture en Azure CLI](captures/14-cloud-shell.png)

Dans le repo : [les assignations](../../../platform/policies/s0p01-assignations.json) et [l'initiative](../../../platform/policies/s0p01-initiative-tags.json).

### Pourquoi ce réglage

Tout a été fait au portail et doit rester en place. La ligne de commande sert juste à tout relire d'un coup d'œil et à garder une photo propre de la config. C'est en relisant mes exports que j'ai trouvé les deux mauvais types et le message disparu. Ces fichiers JSON resserviront quand j'écrirai tout ça en Bicep. Et Cloud Shell sans stockage évite qu'Azure crée un resource group sans tags, que ma policy refuserait.

---

## 17. Vérifier que tout bloque bien

1. Avec `adm-thimote`, crée `rg-s0p01-test-frc-001` en France Central, avec les 8 tags (`env=test`, `workload=s0p01`, `ttl` à la date du jour).
2. Dans ce groupe, donne Contributor à `thimote.chauvet`. L'alerte `alert-role-assignment` doit arriver dans les 10 minutes.
3. Essaie trois déploiements interdits :
   - un virtual network en East US ou West US (pas France South si tu l'autorises) ;
   - une VM en `Standard_D4s_v5` au portail, jusqu'à Review + create seulement, sans jamais cliquer sur Create ;
   - un resource group sans tags, avec `adm-thimote` : `az group create --name rg-s0p01-sanstags-frc-001 --location francecentral`.

Piège : après le refus du virtual network, le volet « Errors » du portail était vide. Le détail est dans l'Activity log (onglet JSON), ou en clair si tu refais l'essai en CLI. Tu y vois `RequestDisallowedByPolicy`, la policy en cause et ton message.

Le test des tags se fait avec le compte admin. Avec le compte du quotidien, tu serais bloqué parce qu'il n'a pas le droit de créer un resource group, pas à cause de la policy, et le test ne prouverait rien.

![Alerte reçue](captures/15-alerte-attribution-recue.png)
![Refus de région](captures/16a-refus-region.png)
![Refus de taille de VM](captures/16b-refus-taille-vm.png)
![Refus faute de tags](captures/16c-refus-tags.png)

### Pourquoi ce réglage

Les droits (RBAC) répondent à « est-ce que tu as le droit de faire ça ? », et un refus donne `AuthorizationFailed`. Les policies répondent à « est-ce que ce que tu fais respecte les règles ? », et un refus donne `RequestDisallowedByPolicy`. Il faut passer les deux, et une policy s'applique même à un Owner. Comme le refus arrive avant la création, rien n'est facturé.

---

## 18. Faire le ménage

1. Resource groups > `rg-s0p01-test-frc-001` > Delete resource group, tape le nom, Delete.
2. Vérifie qu'il ne reste que le socle.
3. Le lendemain, jette un œil à Cost Management pour être sûr qu'il n'y a aucun coût.

![Resource groups après le ménage](captures/18-rg-test-supprime.png)

### Pourquoi ce réglage

En supprimant le groupe de test, tout ce qu'il contient part avec, y compris le rôle Contributor donné au compte du quotidien. Le socle, lui, est protégé par son lock. On regarde les coûts le lendemain parce qu'ils arrivent avec du retard.

---

## Pour aller plus loin

- [Manage emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Security defaults in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Enable synced passkeys in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-synced-passkeys)
- [Protect your resource hierarchy](https://learn.microsoft.com/en-us/azure/governance/management-groups/how-to/protect-resource-hierarchy)
- [Identify anomalies and unexpected changes in cost](https://learn.microsoft.com/en-us/azure/cost-management-billing/understand/analyze-unexpected-charges)
