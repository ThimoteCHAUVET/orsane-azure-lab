# S0P01 – Sécuriser le tenant et l'abonnement avant tout déploiement

> Saison 0 – Mise en place · 🟨 en cours · Réalisée du 2026-11-20 au AAAA-MM-JJ

## La mission
> **De** : Nicolas, Responsable Infrastructure & Cloud · **Objet** : [Cap Cloud] Abonnement Azure : on verrouille avant de construire
>
> Tu as les clés de l'abonnement de la banque. Avant le moindre déploiement, je veux que personne ne puisse voler ce compte ni le faire exploser en coûts. Écris aussi nos règles de nommage et de tags : on ne les rediscutera plus.

Pour que ce soit réussi :
- [ ] Aucun compte ne peut se connecter avec un mot de passe seul, et la méthode d'authentification de chaque type de compte (quotidien, administration, urgence) est choisie et justifiée
- [ ] Un accès d'urgence existe, indépendant du compte du quotidien et du téléphone principal, il a été testé et sa procédure est écrite sans aucun secret
- [ ] Personne ne travaille au quotidien avec Owner ni Global Administrator
- [ ] Je suis prévenu avant que la dépense dépasse le plafond mensuel, et je sais expliquer pourquoi l'alerte n'arrête pas la dépense
- [ ] Un déploiement hors des régions ou des tailles de VM autorisées, ou sans les tags obligatoires, est refusé
- [ ] Les conventions de nommage et de tags sont écrites et justifiées
- [ ] Un utilisateur ne peut ni inscrire d'application ni consentir seul, et toute nouvelle attribution de rôle déclenche une alerte

## Ce que j'ai construit
<!-- 5 à 10 lignes, écrites à la fin. -->

👉 Le pas-à-pas avec captures : [guide.md](guide.md)

## Les preuves
| Critère | Preuve | Résultat |
|---|---|---|

## Ce qui a coincé et comment je l'ai résolu
<!-- Au fil de l'eau. -->

## Ce que j'ai appris
<!-- 5 lignes maximum. -->

## Coût
<!-- Coût réel. -->

## Dans une vraie banque
Ces choix seraient portés par une landing zone validée par la RSSI et la direction des risques, avec plusieurs abonnements, des licences Microsoft Entra ID P2 (Conditional Access, PIM), des postes d'administration dédiés et des comptes d'urgence sur des clés physiques rangées au coffre : un administrateur ne les déciderait jamais seul.
