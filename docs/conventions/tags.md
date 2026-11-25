# Convention de tags

## Les tags obligatoires

Chaque resource group porte ces huit tags. Les noms des tags s'écrivent exactement comme ci-dessous, et les valeurs en minuscules, sauf `saison` et `partie`.

| Tag | Sens | Valeurs autorisées | Exemple | Qui le pose | Pourquoi |
|---|---|---|---|---|---|
| `env` | Environnement | `prod`, `dev`, `test`, `shared`, `sbx` (les mêmes que dans les noms) | `shared` | Celui qui crée le resource group | Filtrer, et repérer d'un coup d'œil ce qui est en production |
| `workload` | Application ou fonction portée | Le même mot que dans le nom du resource group | `platform` | Celui qui crée le resource group | Regrouper les ressources d'une même application, même quand elles sont dans plusieurs resource groups |
| `owner` | Équipe responsable | Un nom d'équipe : `infra-cloud`, `soc`, `dev-banque-en-ligne`… | `infra-cloud` | Celui qui crée le resource group | Savoir qui appeler. Une équipe et pas une personne : les gens changent de poste, et un export de configuration ne contient ainsi aucune donnée personnelle |
| `costCenter` | Centre de coût | `<direction>-<service>` | `dsi-infra-cloud` | Celui qui crée, d'après le budget de l'équipe | Répartir la facture dans Cost Management |
| `saison` | Saison du lab | `S0` à `S4` | `S0` | Celui qui crée | Retrouver ce qui a été créé dans une saison |
| `partie` | Partie du lab | Code `SxPyy` ou `SxByy` | `S0P01` | Celui qui crée | Faire le lien avec la mission et sa documentation dans le repo |
| `dataClass` | Sensibilité des données | `public`, `interne`, `confidentiel`, `secret-bancaire` | `interne` | Le propriétaire de l'application | Appliquer le bon niveau de protection, et le prouver en audit |
| `ttl` | Date de destruction prévue | `AAAA-MM-JJ`, ou `permanent` pour le socle | `permanent` | Celui qui crée | Savoir ce qui peut être détruit, et quand. Le workflow de destruction de S0P02 s'en servira |

Exemple complet, celui du socle `rg-platform-shared-frc-001` :

```
env=shared  workload=platform  owner=infra-cloud  costCenter=dsi-infra-cloud
saison=S0   partie=S0P01       dataClass=interne  ttl=permanent
```

## Comment c'est appliqué

- **Sur les resource groups : refus.** L'initiative `ini-orsane-tags` est assignée au management group `mg-orsane`. Elle contient huit fois la policy « Require a tag on resource groups », une par tag, avec l'effet Deny. Un resource group auquel il manque un seul tag est refusé, même pour un Owner.
- **Sur les ressources : pas encore.** Les tags d'un resource group ne passent pas tout seuls à ses ressources. L'héritage sera ajouté en S1P02, avec la policy « Inherit a tag from the resource group if missing » (effet Modify). D'ici là, je ne bloque pas les ressources sans tags, sinon presque chaque déploiement échouerait.
- **Ce que la policy ne vérifie pas** : elle contrôle que le tag existe, pas que sa valeur est dans la liste. Une faute de frappe (`env=prd`) passe. C'est à moi de relire, puis au code (Bicep) de fixer les valeurs.
- **Les resource groups créés par Azure** (`NetworkWatcherRG`, celui du stockage de Cloud Shell…) arrivent sans tags et sont refusés. D'où Cloud Shell sans stockage, et `NetworkWatcherRG` créé à la main avec ses tags en S1P07.

## À savoir

- Les noms de tags ne tiennent pas compte de la casse, mais les valeurs si : `Prod` et `prod` sont deux valeurs différentes dans les filtres et dans Cost Management. D'où la règle des minuscules.
- Jusqu'à 50 tags par ressource. Les tags apparaissent dans Cost Management à partir du moment où ils sont posés, sans effet rétroactif sur les coûts déjà facturés.
- Aucun secret ni aucune donnée personnelle dans un tag : les tags se lisent avec le simple rôle Reader et partent dans les exports.
