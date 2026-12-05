# S0P02 – Outillage du poste et repo GitHub

> Saison 0 – Mise en place · 🟨 en cours

## La mission
> **De** : Nicolas, Responsable Infrastructure & Cloud · **Objet** : [Cap Cloud] Ton poste, le repo et un bouton « tout détruire »
>
> Branche ton poste sur le repo de l'équipe. Je veux qu'aucun mot de passe ne parte jamais sur GitHub, que plus personne ne pousse directement sur la branche principale, et pouvoir détruire tout ce qui traîne d'un clic, et aussi chaque nuit, sans toucher au socle.

Pour que ce soit réussi :
- [ ] Les outils sont installés sur le poste et leurs versions sont notées dans le repo
- [ ] Le repo est cloné sur le poste, `main` n'accepte plus que des pull requests, et le passage en public est décidé et argumenté
- [ ] gitleaks bloque un faux secret avant le commit
- [ ] GitHub Actions se connecte à Azure par OIDC, sans aucun secret stocké
- [ ] Un workflow « destroy » supprime tous les resource groups dont le tag `ttl` n'est pas `permanent`, à la demande et chaque nuit
- [ ] Les commits que je pousse sont signés et vérifiés par GitHub, et un commit non signé est refusé

## Dans une vraie banque
Le code vivrait dans un repo privé d'entreprise, sur une organisation GitHub ou Azure DevOps avec authentification unique et revue obligatoire par une deuxième personne. Les déploiements passeraient par des environnements séparés avec validation, et l'identité du pipeline n'aurait qu'un rôle taillé sur mesure, jamais Contributor sur tout un abonnement.