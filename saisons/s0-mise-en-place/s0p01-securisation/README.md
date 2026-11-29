# S0P01 – Sécuriser le tenant et l'abonnement avant tout déploiement

> Saison 0 – Mise en place · ✅ validée · Réalisée du 2026-11-19 au 2026-11-29

## La mission
> **De** : Nicolas, Responsable Infrastructure & Cloud · **Objet** : [Cap Cloud] Abonnement Azure : on verrouille avant de construire
>
> Tu as les clés de l'abonnement de la banque. Avant le moindre déploiement, je veux que personne ne puisse voler ce compte ni le faire exploser en coûts. Écris aussi nos règles de nommage et de tags : on ne les rediscutera plus.

Pour que ce soit réussi :
- [x] Aucun compte ne peut se connecter avec un mot de passe seul, et la méthode d'authentification de chaque type de compte (quotidien, administration, urgence) est choisie et justifiée
- [x] Un accès d'urgence existe, indépendant du compte du quotidien et du téléphone principal, il a été testé et sa procédure est écrite sans aucun secret
- [x] Personne ne travaille au quotidien avec Owner ni Global Administrator
- [x] Je suis prévenu avant que la dépense dépasse le plafond mensuel, et je sais expliquer pourquoi l'alerte n'arrête pas la dépense
- [x] Un déploiement hors des régions ou des tailles de VM autorisées, ou sans les tags obligatoires, est refusé
- [x] Les conventions de nommage et de tags sont écrites et justifiées
- [x] Un utilisateur ne peut ni inscrire d'application ni consentir seul, et toute nouvelle attribution de rôle déclenche une alerte

## Ce que j'ai construit
Au départ, l'abonnement tournait avec un seul compte, mon compte Microsoft perso, qui avait tous les droits. J'ai séparé les usages en quatre : un compte pour le quotidien qui ne peut que lire, un compte d'admin protégé par une passkey sur mon téléphone, et deux comptes d'urgence qui ne dépendent pas du tout du téléphone (une passkey Windows Hello sur le PC et une autre dans Bitwarden pour chacun).

J'ai fermé les réglages trop ouverts de l'annuaire (inscription d'applis, consentement, invités) et coupé le SMS. Côté Azure, j'ai créé le management group `mg-orsane`, rangé l'abonnement dedans et posé des policies qui refusent les mauvaises régions, les grosses VM, les services hors de prix et les resource groups sans tags. Il y a aussi un budget de 30 € par mois, une alerte d'anomalie, et des alertes quand quelqu'un se donne des droits, supprime un lock ou crée une VM.

👉 Le pas-à-pas avec captures : [guide.md](guide.md)

## Les preuves
| Critère | Preuve | Résultat |
|---|---|---|
| 1. Pas de mot de passe seul, une méthode par type de compte | [01a](captures/01a-tenant-proprietes.png), [03a](captures/03a-methodes-policies.png), [03c](captures/03c-security-defaults.png), [04](captures/04-adm-methodes.png), [05a](captures/05a-bg-01-methodes.png), [05b](captures/05b-bg-02-methodes.png), [17](captures/17-methodes-quotidien.png) | ✅ Security defaults actifs ; passkeys pour tous les comptes ; SMS et appel vocal désactivés |
| 2. Accès d'urgence indépendant et testé | [05a](captures/05a-bg-01-methodes.png), [05b](captures/05b-bg-02-methodes.png), [06a](captures/06a-bg-sign-in-logs.png), [06b](captures/06b-elevation-retiree.png), [comptes-et-roles.md](../../../docs/securite/comptes-et-roles.md) | ✅ Deux comptes d'urgence (Windows Hello + Bitwarden), connexions réussies, élévation retirée, procédure écrite |
| 3. Pas d'Owner ni de Global Administrator au quotidien | [09a](captures/09a-mg-role-assignments.png), [09b](captures/09b-check-access-quotidien.png), [09c](captures/09c-global-admins.png) | ✅ Compte du quotidien en Reader ; administration et urgence séparées |
| 4. Prévenu avant le plafond | [13a](captures/13a-budget-seuils.png), [13b](captures/13b-anomaly-alert.png), [13c](captures/13c-action-group.png), [garde-fous.md](../../../docs/couts/garde-fous.md) | ✅ Budget de 30 € (50, 80, 100 % réel et 100 % prévision), alerte d'anomalie |
| 5. Régions, tailles de VM et tags imposés | [10a](captures/10a-policy-assignments.png), [11a](captures/11a-initiative-tags.png), [16a](captures/16a-refus-region.png), [16b](captures/16b-refus-taille-vm.png), [16c](captures/16c-refus-tags.png), [export des assignations](../../../platform/policies/s0p01-assignations.json) | ✅ Trois déploiements refusés par Azure Policy |
| 6. Conventions écrites | [nommage.md](../../../docs/conventions/nommage.md), [tags.md](../../../docs/conventions/tags.md) | ✅ |
| 7. Tenant durci et alerte sur les attributions de rôles | [02a](captures/02a-user-settings.png), [02b](captures/02b-user-consent.png), [13d](captures/13d-alert-rules.png), [15](captures/15-alerte-attribution-recue.png) | ✅ Inscription d'applications et d'agent identity blueprints fermée, consentement interdit, alerte reçue |

## Ce qui a coincé et comment je l'ai résolu
Les passkeys m'ont pris beaucoup plus de temps que prévu. Pour les comptes d'urgence, je voulais les enregistrer dans Bitwarden, mais Windows les mettait à chaque fois dans Windows Hello sans me demander. En plus, l'extension Bitwarden refusait de se connecter : mon compte est sur le serveur européen et il fallait choisir `bitwarden.eu` dans l'extension. Au final, j'ai gardé les deux sur chaque compte, une Windows Hello et une Bitwarden, et c'est même mieux comme ça.

Même genre de souci sur le compte admin : mon téléphone Android a rangé la passkey dans Google Password Manager. Je ne voulais pas qu'un compte admin dépende de mon compte Google. J'ai mis Authenticator comme service de passkeys par défaut dans les réglages d'Android, supprimé l'ancienne et recommencé. À un moment, je tournais en rond sur un écran « Aucune connexion disponible ». La sortie, c'était « Utiliser mon mot de passe » puis valider la notif.

Mon tenant n'était pas vide. Il traînait un vieux management group `mg-lab` avec l'abonnement dedans, et je n'arrivais pas à déplacer l'abonnement. Il a fallu activer l'élévation d'accès, se déconnecter et se reconnecter (sinon le bouton reste grisé), se mettre Owner à la racine le temps du ménage, puis tout retirer.

Le plus vicieux : j'ai créé un resource group en East US sans aucun tag et ça a marché. Mes policies étaient en mode « Enroll », qui ne bloque rien tant qu'on n'a pas inscrit de périmètre. Je les ai passées en « Enabled » et là les refus sont arrivés.

Plus petit, mais ça bloque quand même :
- l'action group ne voulait pas se créer, l'abonnement n'avait jamais enregistré `Microsoft.Insights` ;
- les alertes arrivaient sur l'appli mobile mais pas par mail, je n'avais pas accepté le mail d'ajout à l'action group ;
- en relisant mes exports JSON, j'ai vu que j'avais coché deux mauvais types dans la liste des ressources interdites (des types qui ont presque le même nom), et que le message d'erreur d'une policy avait sauté quand je l'ai modifiée ;
- après un refus, le volet « Errors » du portail était vide. Le détail était dans l'Activity log.

Et j'ai remarqué tard que mon domaine `…onmicrosoft.com` contenait mon adresse mail perso. Depuis, je le masque partout, captures comme exports.

## Ce que j'ai appris
Global Admin et Owner, ce n'est pas la même chose : l'un gère l'annuaire, l'autre les ressources Azure, et passer de l'un à l'autre demande une élévation d'accès qu'on retire tout de suite après.

Un budget ne coupe rien. Il prévient, avec un jour de retard en plus.

Il faut deux policies pour les régions, parce que « Allowed locations » ne regarde pas les resource groups.

Toujours relire ce qu'on a configuré, en ligne de commande ou dans un export. C'est comme ça que j'ai trouvé mes erreurs.

Un compte d'urgence qu'on n'a jamais testé ne sert à rien.

## Coût
0 €. Aucune ressource facturée à l'heure ; le groupe de test a été supprimé le jour même et les plans Defender payants sont restés désactivés.

## Dans une vraie banque
Ces choix seraient portés par une landing zone validée par la RSSI et la direction des risques, avec plusieurs abonnements, des licences Microsoft Entra ID P2 (Conditional Access, PIM), des postes d'administration dédiés et des comptes d'urgence sur des clés physiques rangées au coffre : un administrateur ne les déciderait jamais seul. Le compte personnel qui a créé l'abonnement n'y aurait aucun droit, et une région à accès restreint comme France South ne serait autorisée qu'avec un vrai plan de reprise.
