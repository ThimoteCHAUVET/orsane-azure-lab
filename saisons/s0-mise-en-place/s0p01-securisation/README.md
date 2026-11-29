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
<!-- À écrire par moi : 5 à 10 lignes. -->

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
<!-- À écrire par moi. Aide-mémoire de ce qui s'est passé (à reformuler, à trier, à compléter) :
- passkeys enregistrées par Windows Hello ou Google Password Manager au lieu de Bitwarden ou d'Authenticator ;
- extension Bitwarden à régler sur le serveur bitwarden.eu ;
- service préféré des passkeys sur Android à mettre sur Authenticator ;
- boucle de connexion résolue par « Utiliser mon mot de passe » ;
- ancien management group mg-lab : élévation d'accès, reconnexion, Owner temporaire à la racine pour déplacer l'abonnement ;
- assignations de policies créées en mode Enroll : rien n'était bloqué ;
- resource providers Microsoft.Insights et Microsoft.AlertsManagement non enregistrés ;
- e-mail d'ajout à l'action group à accepter avant de recevoir les alertes ;
- types interdits voisins choisis par erreur, message de non-conformité perdu en modifiant l'assignation ;
- volet « Errors » vide après un refus de policy : détail retrouvé dans l'Activity log ou en Azure CLI ;
- domaine onmicrosoft.com qui trahit l'adresse personnelle : masqué partout ;
- un action group « RecommendedAlertRules-AG-1 » créé automatiquement, gardé. -->

## Ce que j'ai appris
<!-- À écrire par moi : 5 lignes maximum. -->

## Coût
0 €. Aucune ressource facturée à l'heure ; le groupe de test a été supprimé le jour même et les plans Defender payants sont restés désactivés.

## Dans une vraie banque
Ces choix seraient portés par une landing zone validée par la RSSI et la direction des risques, avec plusieurs abonnements, des licences Microsoft Entra ID P2 (Conditional Access, PIM), des postes d'administration dédiés et des comptes d'urgence sur des clés physiques rangées au coffre : un administrateur ne les déciderait jamais seul. Le compte personnel qui a créé l'abonnement n'y aurait aucun droit, et une région à accès restreint comme France South ne serait autorisée qu'avec un vrai plan de reprise.
