# Mon poste et mes outils

Relevé du 5 décembre 2026. Si tu refais le lab avec des versions plus récentes, la plupart des commandes marcheront pareil, mais les écrans du portail et certaines options peuvent avoir bougé.

## Le poste

C'est un PC fixe que j'ai monté moi-même : carte mère Gigabyte Z390 AORUS MASTER, processeur Intel Core i9-9900K à 3,6 GHz, 32 Go de mémoire. Il tourne sous Windows 11 (build 26300).

Rien de spécial n'est nécessaire pour suivre le lab : n'importe quel PC sous Windows 11 qui accepte la virtualisation suffit pour WSL2. La puissance servira surtout plus tard, pour le homelab.

## Comment le poste est organisé

Je travaille sur deux systèmes en même temps. Windows garde l'interface : VS Code et PowerShell 7. Ubuntu, dans WSL2, garde le repo et tous les outils en ligne de commande. C'est le même système que les machines de GitHub Actions (`ubuntu-latest`), donc ce qui marche chez moi marche dans le pipeline. Le repo est cloné dans `~/lab/orsane-azure-lab`, côté Linux, et VS Code l'ouvre à travers l'extension WSL.

## Les outils

| Outil | Version | Où il tourne | À quoi il me sert |
|---|---|---|---|
| WSL | 3.0.5.0 (noyau 6.18.58.1) | Windows | Faire tourner Ubuntu dans une petite VM |
| Ubuntu | 24.04.5 LTS | WSL2 | Le système où vivent le repo et les outils |
| Git | 2.43.0 | Ubuntu | Versionner le repo, signer mes commits |
| Azure CLI | 2.94.0 | Ubuntu | Piloter Azure en Bash, comme dans les workflows |
| Bicep CLI | 0.49.2 | Ubuntu | Compiler mes fichiers Bicep (à partir de S1P05) |
| pre-commit | 4.7.0 | Ubuntu | Lancer les contrôles avant chaque commit |
| gitleaks | 8.30.1 | Ubuntu | Bloquer les secrets avant qu'ils entrent dans Git |
| VS Code | 1.114.0 | Windows | Éditer les fichiers du repo, ouvert sur Ubuntu |
| PowerShell | 7.7.0 | Windows | Les phases en Azure PowerShell |
| Module Az | 17.1.0 | Windows | Les cmdlets Azure (`Get-AzResourceGroup`…) |
| Module Microsoft.Graph | 2.42.0 | Windows | L'annuaire Entra ID en PowerShell |

Azure CLI est installé depuis le dépôt apt de Microsoft, donc il se met à jour avec le reste d'Ubuntu. pre-commit est installé avec pipx, et gitleaks en binaire depuis les releases GitHub, après vérification de la somme de contrôle.

Un piège que j'ai eu avec PowerShell 7.7 : `Install-PSResource` interroge par défaut un nouveau dépôt de Microsoft (MAR) qui renvoyait une erreur. J'ai installé les modules en forçant la PowerShell Gallery avec `-Repository PSGallery -TrustRepository`.

## Les extensions VS Code

| Extension | Version | À quoi elle me sert |
|---|---|---|
| WSL | 1.104.7 | Ouvrir le repo d'Ubuntu dans VS Code |
| Bicep | 0.46.1 | Autocomplétion et validation des fichiers Bicep |
| PowerShell | 2025.4.0 | Éditer et lancer les scripts PowerShell |
| GitHub Actions | 0.32.3 | Relire les workflows et suivre leurs exécutions |
| Azure Resources | 0.13.3 | Parcourir les ressources Azure depuis l'éditeur |
| Draw.io Integration | 1.22.0 | Dessiner les schémas d'architecture |

Leurs identifiants, pour les installer avec `code --install-extension` :

```
ms-vscode-remote.remote-wsl
ms-azuretools.vscode-bicep
ms-vscode.powershell
github.vscode-github-actions
ms-azuretools.vscode-azureresourcegroups
hediet.vscode-drawio
```

Bicep et GitHub Actions sont aussi installées côté Ubuntu, parce qu'elles lisent les fichiers du repo. L'extension .NET Install Tool est arrivée toute seule avec Bicep. J'ai quelques autres extensions (Python, Rainbow CSV) qui ne servent pas au lab.

## Le homelab

Le datacenter simulé de la banque arrive en saison 2, sur Proxmox. Son matériel sera décrit dans `homelab/`.

## Comment je tiens ce fichier à jour

Je refais le relevé quand je change d'outil ou de version majeure, et au début de chaque saison. Les commandes que j'utilise :

```
wsl --version
code --version
pwsh --version
Get-InstalledPSResource Az, Microsoft.Graph
code --list-extensions --show-versions
```

Et côté Ubuntu :

```
lsb_release -d
git --version
az version --query '"azure-cli"' -o tsv
az bicep version
pre-commit --version
gitleaks version
```