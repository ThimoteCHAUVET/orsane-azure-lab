# Comptes et rôles

Dernière mise à jour : décembre 2026 (partie S0P02).

Ce document dit qui administre le tenant `Banque Orsane - Lab` et l'abonnement `sub-orsane-lab-001`, avec quels droits, et comment on reprend la main si quelque chose tourne mal. Il ne contient volontairement aucun secret : pas de mot de passe, pas de code de récupération, pas de lieu de rangement.

## Les comptes

| Compte | À quoi il sert | Rôle Microsoft Entra | Rôle Azure | Méthodes de connexion |
|---|---|---|---|---|
| Compte Microsoft personnel | Payer l'abonnement ; dernier recours, jamais utilisé pour administrer | Global Administrator | Owner sur l'abonnement | Sans mot de passe, géré sur account.microsoft.com |
| `thimote.chauvet` | Le travail de tous les jours | Aucun | Reader sur `mg-orsane`, Contributor seulement sur les resource groups de lab | Passkey dans Microsoft Authenticator, notification en secours |
| `adm-thimote` | Administrer : identité, droits, policies | Global Administrator | Owner sur `mg-orsane` | Passkey dans Microsoft Authenticator, notification en secours |
| `bg-01` | Accès d'urgence | Global Administrator | Aucun (élévation d'accès si besoin) | Passkey Windows Hello sur le PC + passkey dans Bitwarden |
| `bg-02` | Accès d'urgence | Global Administrator | Aucun (élévation d'accès si besoin) | Passkey Windows Hello sur le PC + passkey dans Bitwarden |

Tous les comptes sauf le compte personnel sont des comptes cloud, créés directement dans Entra ID.

## L'identité du pipeline

Depuis S0P02, il y a aussi une identité qui n'est pas une personne : `id-github-shared-frc-001`, une managed identity que GitHub Actions utilise pour créer et supprimer des ressources. Elle est Contributor sur l'abonnement. Elle ne peut donc ni donner des droits, ni retirer un lock.

Elle n'a aucun mot de passe. Azure accepte seulement les jetons envoyés par l'environment `lab` de ce repo, et cet environment est réservé à la branche `main`. Si je pense qu'elle a été détournée, je supprime sa federated credential `fc-github-env-lab` : plus personne ne peut se connecter avec.

Contributor sur tout l'abonnement, c'est large. Je le réduirai avec un rôle sur mesure plus tard dans le lab.

## Pourquoi c'est organisé comme ça

Je ne travaille jamais au quotidien avec un compte qui a des droits élevés. Le compte `thimote.chauvet` peut tout lire mais ne peut ni donner de droits, ni toucher aux policies. Si sa session est volée, les dégâts restent limités.

Le compte `adm-thimote` ne sert qu'à administrer, dans une fenêtre de navigation privée. Il n'a pas de rôle « éligible » parce que le tenant est en licence Free et n'a pas PIM : ses droits sont donc permanents, ce qui est une limite connue.

Le compte personnel a créé l'abonnement. C'est un compte Microsoft grand public : le tenant ne contrôle ni ses méthodes de connexion, ni ses journaux. Je lui ai laissé ses rôles (Global Administrator et Owner sur l'abonnement) comme filet de sécurité de plus, mais je ne m'en sers jamais pour administrer. C'est un risque que j'accepte dans un lab : il est protégé par une connexion sans mot de passe, et toute attribution de rôle déclenche une alerte. Dans une banque, ce compte n'aurait aucun droit.

Les deux comptes d'urgence n'ont aucun rôle Azure. Global Administrator ne donne aucun droit sur les ressources tant qu'on ne passe pas par l'élévation d'accès, et c'est voulu : on ne s'en sert que pour réparer.

Pour l'authentification, toutes les méthodes sont des passkeys, qui résistent au phishing. Le SMS et l'appel vocal sont désactivés dans le tenant. Les security defaults sont actifs, faute de Conditional Access en licence Free.

## La règle des supports

Chaque groupe de comptes repose sur des supports différents, pour qu'une seule perte ne bloque pas tout :

- administration (`adm-thimote`) : le téléphone ;
- urgence (`bg-01`, `bg-02`) : le PC (Windows Hello) et Bitwarden ;
- aucun compte d'urgence n'a de méthode sur le téléphone, et le compte d'administration n'a pas de passkey dans Bitwarden.

Le mot de passe maître de Bitwarden et son code de récupération, ainsi que le code de récupération du compte personnel, sont notés sur une feuille papier rangée à part.

## Procédure d'accès d'urgence

Quand l'utiliser : `adm-thimote` est inutilisable (téléphone perdu, compte bloqué, compte compromis), ou une mauvaise configuration empêche les administrateurs de se connecter.

1. Prendre un poste sain : le PC habituel s'il n'est pas en cause, sinon n'importe quel ordinateur avec Bitwarden.
2. Se connecter avec `bg-01` ou `bg-02`, par la passkey Windows Hello sur le PC ou par la passkey Bitwarden ailleurs.
3. Réparer ce qui doit l'être dans Entra ID : réinitialiser les méthodes d'un compte, révoquer ses sessions, corriger un réglage.
4. Si l'accès aux ressources Azure est nécessaire : activer l'élévation d'accès, faire le strict nécessaire, puis la désactiver immédiatement.
5. Se déconnecter, puis noter dans le journal du lab ce qui s'est passé, quand, et pourquoi le compte d'urgence a été utilisé.

## Tests et surveillance

- Test de connexion des deux comptes d'urgence tous les trois mois, avec chacune de leurs passkeys. Prochain test : février 2027.
- Relecture des journaux de connexion chaque semaine. En licence Free, Entra ne garde que 7 jours de journaux : un contrôle mensuel ne verrait pas tout.
- Toute création d'attribution de rôle déclenche une alerte par e-mail.
- Toute connexion d'un compte d'urgence en dehors d'un test doit pouvoir être expliquée.

Dernier test : 24 novembre 2026, réussi pour `bg-01` et `bg-02`.

## Changement ou perte d'appareil

**Téléphone perdu ou changé.** Se connecter avec un compte d'urgence. Sur `adm-thimote`, utiliser « Require re-register multifactor authentication » et « Revoke sessions ». À la connexion suivante, `adm-thimote` enregistre une nouvelle passkey sur le nouveau téléphone.

**PC perdu ou changé.** Les passkeys Windows Hello sont perdues. Les comptes d'urgence restent utilisables avec la passkey Bitwarden. Sur le nouveau PC, ajouter une nouvelle passkey Windows Hello à `bg-01` et `bg-02`, puis supprimer les anciennes.

**PC et téléphone perdus en même temps.** Sur un nouvel ordinateur, ouvrir Bitwarden avec le mot de passe maître et le code de récupération notés sur papier, se connecter avec un compte d'urgence par sa passkey Bitwarden, puis réparer le reste dans l'ordre : `adm-thimote`, puis les passkeys Windows Hello.

Avant de se débarrasser d'un appareil, on ajoute d'abord la nouvelle méthode, on la teste, et seulement ensuite on supprime l'ancienne.

## En cas de doute sur une compromission

1. Se connecter avec un compte d'urgence depuis un poste sain.
2. Révoquer les sessions de tous les comptes et réinitialiser les méthodes de connexion de `thimote.chauvet` et `adm-thimote`.
3. Lire le journal d'activité de l'abonnement (créations de ressources, attributions de rôles) et les journaux de connexion.
4. Supprimer toute ressource inconnue, en commençant par les machines virtuelles, et vérifier toutes les régions.
5. Supprimer les accès suspects : identités d'application, secrets, clés, jetons GitHub.
6. Vérifier le repo GitHub : commits inconnus, workflows modifiés, secrets dans l'historique.
7. Ouvrir une demande au support Azure pour signaler la fraude et contester les frais.
8. Noter l'incident dans le journal du lab.
