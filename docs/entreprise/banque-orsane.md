# La Banque Orsane (entreprise fictive)

> Toute ressemblance avec une banque existante serait fortuite. Les personnages sont désignés par leur prénom.

## Carte d'identité

| Élément | Valeur |
|---|---|
| Nom | Banque Orsane (entreprise fictive) |
| Activité | Banque de détail régionale : particuliers, professionnels, petites entreprises |
| Statut | Établissement de crédit agréé, supervisé par l'ACPR. Trop petite pour être supervisée directement par la BCE |
| Effectif | ≈ 2 000 salariés |
| Siège | Lyon, quartier de la Part-Dieu (≈ 600 personnes) |
| Réseau | 120 agences en Auvergne-Rhône-Alpes (≈ 1 100 personnes), agence pilote à Annecy |
| Centre de relation client | Saint-Étienne (≈ 150 personnes), horaires étendus |
| Canaux numériques | Banque en ligne « Orsane Direct », application « Orsane Mobile » |
| Clients | ≈ 450 000 |
| DSI | ≈ 140 personnes, dont l'équipe Infrastructure & Cloud (8 personnes) où je travaille |

## Organigramme simplifié

```
Direction générale
├─ DSI – Isabelle
│   ├─ Infrastructure & Cloud – Nicolas (mon manager)
│   │    ├─ moi, ingénieur cloud
│   │    └─ Paul, administrateur systèmes historique (AD, Windows Server)
│   ├─ Digital Factory – Laura (product owner), Lucas (lead développeur)
│   └─ Data & IA – Camille
├─ Sécurité des SI – Sophie (RSSI, rattachée à la direction des risques)
│   └─ SOC – Thomas (créé en S4)
├─ Direction des risques – Nathalie
├─ Conformité – Antoine
├─ DPO – Claire
├─ Inspection générale (audit interne) – Julien
└─ Réseau d'agences – Marc, directeur de l'agence d'Annecy
```

## Système d'information existant

| Élément | Description | Dans le lab |
|---|---|---|
| Datacenter de Lyon `DC-LYO` | Salle sur site, serveurs physiques et virtualisés | Proxmox, réseau 10.10.0.0/16 |
| Site de secours `DC-GRE` (Grenoble) | Reprise à froid, tests annuels incomplets | Non simulé pour l'instant |
| Active Directory | Forêt unique `ad.orsane.lab`, créée il y a plus de vingt ans, niveaux fonctionnels anciens, comptes de service jamais revus, comptes de prestataires partagés | `SRV-DC01`, peuplé par script (S2P01) |
| Serveurs Windows | Fichiers, impression, applications internes sous IIS | `SRV-FS01`, `SRV-APP01` |
| Serveurs Linux | Serveurs web, relais de journaux | `LNX-WEB01`, `LNX-LOG01` |
| Agences | Un petit serveur de fichiers et d'impression par agence, postes partagés par plusieurs conseillers | Agence d'Annecy 10.20.1.0/24, `PC-AG01` |
| Distributeurs de billets | 180 automates, réseau monétique isolé | Non simulés ; servent à expliquer le périmètre PCI DSS |
| Réseau | Liaisons opérateur vers les agences, pare-feu de périmètre | `FW-EDGE01` (OPNsense) |
| Prestataires | Nombreux accès distants par VPN avec comptes génériques | Sujet de S2 |

## Applications métier

| Code | Application | Rôle | Hébergement actuel | Cible dans le lab | Classe de données |
|---|---|---|---|---|---|
| `core` | Cœur bancaire « Orion » | Comptes, opérations, crédits | `DC-LYO`, infogéré par Nexalys | Reste sur site. Simulé par une base PostgreSQL sur `LNX-WEB01` | secret-bancaire |
| `bel` | Orsane Direct | Banque en ligne (web et API) | `DC-LYO`, application vieillissante | Refonte sur Azure : App Service, Container Apps ou AKS, Azure SQL, API Management (S3) | secret-bancaire |
| `mobile` | Orsane Mobile | Application mobile, consomme les API de `bel` | Éditeur externe | API exposées par API Management et Front Door (S3) | secret-bancaire |
| `crm` | Contact+ | Relation client du centre de Saint-Étienne | SaaS | Enterprise application avec SSO (S2P09) | confidentiel |
| `ged` | Gestion documentaire | Dossiers de crédit numérisés, pièces justificatives | Serveurs de fichiers | Blob Storage avec cycle de vie et immutabilité (S1P03, S3P04) | confidentiel |
| `monet` | Monétique | Cartes et distributeurs | Réseau isolé, prestataire certifié | Hors lab. Sert de référence pour PCI DSS | données de cartes |
| `intra` | Intranet et outils internes | Annuaire, réservation de salles, simulateur de prêt | `SRV-APP01` | VM puis conteneurs (S1P06, S1P10), publié par Application Proxy (S2P09) | interne |
| `www` | Site institutionnel et marketing | Vitrine, formulaires de contact | Hébergeur web d'Atelier Pixel | App Service (S1P09) | public |
| `fid` | Programme « Orsane Avantages » | Fidélité et offres partenaires | Nouveau projet | App Service, Functions, Azure SQL | confidentiel |
| `lcbft` | Outil de lutte contre le blanchiment | Filtrage et alertes | Progiciel sur site | Hors lab, cité comme contrainte | secret-bancaire |
| `chatbot` | Assistant « Solène » | Chatbot IA du service client | Projet | Microsoft Foundry, API Management comme AI Gateway (S3P11) | confidentiel |
| `score` | « CréditScope » | Modèle d'IA d'aide à l'octroi de crédit | Projet | Hors du lab pour l'instant ; exemple de système à haut risque au sens de l'AI Act | secret-bancaire |
| `openapi` | API partenaires | Agrégation de comptes pour la fintech Paylia | Projet | API Management, identités d'application (S2P09, S3P10) | secret-bancaire |

**Activités annexes inventées pour justifier certains services** : site marketing et jeux-concours (`www`), programme de fidélité (`fid`), outils internes (`intra`), partenariat fintech (`openapi`), portail des prestataires.

## Prestataires

| Prestataire | Rôle | Accès nécessaires | Enjeu |
|---|---|---|---|
| Nexalys | Infogérance du cœur bancaire, maintenance applicative | Administration de serveurs sur site | Prestataire de services TIC critique au sens de DORA |
| Cybéa Conseil | Audits et tests d'intrusion | Accès temporaires, en lecture surtout | Accès limités dans le temps |
| Atelier Pixel | Agence web : site et campagnes | Déploiement sur `www` | Invités B2B, moindre privilège |
| Paylia | Fintech partenaire | API `openapi` | Identités d'application, consentement |
| Microsoft | Fournisseur cloud | – | Prestataire de services TIC : registre d'informations, clauses contractuelles, stratégie de sortie |
| Brivéa (jusqu'à son absorption) | Néobanque lyonnaise, 40 salariés, 100 % cloud | Son propre tenant Microsoft Entra | Fusion des identités puis des annuaires |

## Contraintes réglementaires de la banque

Chaque partie indique, dans son README, l'article ou le contrôle concerné.

| Texte | Pourquoi il s'applique à Orsane |
|---|---|
| DORA, règlement (UE) 2022/2554, et ses normes techniques | Entité financière. Gestion du risque TIC, incidents, tests de résilience, prestataires TIC |
| NIS2, directive (UE) 2022/2555 | Le secteur bancaire est dans son champ, mais DORA s'applique à sa place pour la gestion du risque et la notification des incidents (acte sectoriel). La loi française de transposition n'était pas promulguée en novembre 2026 |
| PCI DSS v4.0.1 | La banque émet des cartes et exploite des distributeurs |
| RGPD | Données personnelles de 450 000 clients et de 2 000 salariés |
| ISO/IEC 27001:2022 | Référentiel volontaire choisi par la RSSI pour structurer le système de management |
| AI Act, règlement (UE) 2024/1689 | « CréditScope » évalue la solvabilité de personnes : système à haut risque (annexe III). Le chatbot relève des obligations de transparence |
| Orientations de l'EBA | Externalisation et risque lié aux tiers, gestion des risques informatiques et de sécurité |
| Arrêté du 3 novembre 2014 | Contrôle interne des banques : risque informatique, continuité, externalisation |
| Recommandations de l'ANSSI | Bonnes pratiques de référence en France |

## Fil rouge : l'histoire saison par saison

| Saison | Ce qui arrive à la banque | Déclencheur | Ce que je construis |
|---|---|---|---|
| S0 | J'arrive dans l'équipe. La DSI lance le programme « Cap Cloud ». | Nicolas : « Avant de déployer quoi que ce soit, on sécurise le compte. » | Tenant et abonnement sécurisés, outillage |
| S1 | Premières charges de travail sur Azure : site marketing, outils internes, partage de fichiers de l'agence d'Annecy, sauvegardes. | L'hébergeur du site augmente ses prix. Le serveur de l'agence d'Annecy tombe en panne. | Socle d'administration : stockage, VM, réseau, App Service, conteneurs, supervision, sauvegarde |
| S2 | L'audit interne dénonce l'AD vieillissant et les comptes partagés des prestataires. Orsane rachète la néobanque Brivéa, qui a son propre tenant. | Rapport de Julien. Annonce du rachat. | Identité hybride, authentification forte, Conditional Access, accès des prestataires gouvernés, liaison avec Brivéa |
| S3 | La nouvelle banque en ligne arrive sur Azure. Le chatbot « Solène » entre en pilote. Un pré-audit de conformité est annoncé. | Laura veut ouvrir Orsane Direct. Sophie exige une sécurisation de bout en bout. | Coffres de secrets, gouvernance, sécurité des données, du réseau, du compute et de l'IA, posture, première collecte dans Sentinel |
| S4 | Vague de phishing contre les clients et les salariés. Un compte de prestataire est volé. Incident majeur. | Appels au centre de relation client. Connexions anormales. | Le SOC : collecte, détections, automatisation, enquêtes, rapport d'incident |

La suite de l'histoire sera écrite après la saison 4.

## Ce que le lab simplifie par rapport à une vraie banque

Chaque partie est réalisée en entier ; la rubrique « Écart avec une vraie banque » de son README dit ce qu'une vraie banque ferait autrement. Les écarts les plus fréquents :

| Sujet | Dans le lab | Dans une vraie banque |
|---|---|---|
| Données du cœur bancaire | Copies fictives dans Azure | Elles restent sur site ou chez un infogérant, et toute externalisation d'une fonction critique passe par une analyse de risque et une information de l'ACPR |
| Choix d'un service cloud | Je déploie tout de suite | Validation par la conformité, les risques et la sécurité, inscription au registre des prestataires TIC |
| Régions | France Central, parfois West Europe ou Sweden Central | Localisation imposée par contrat, souvent dans l'Union européenne, avec une analyse des transferts |
| Clés de chiffrement | Clés gérées par Microsoft ou clés client dans Key Vault | Souvent des clés client dans un HSM dédié, avec séparation des rôles |
| Administration | Un seul administrateur : moi | Séparation des tâches, validation à quatre yeux, comptes et postes d'administration dédiés |
| Mise en production | Directement | Gestion des changements, recette, comité |
| Tests d'intrusion et simulations d'attaque | Sur mon propre lab | Prestataire qualifié, périmètre et dates validés |
| Données personnelles | Données inventées | Analyse d'impact relative à la protection des données quand le traitement est risqué |
