# Nostalgic

Plugin pour **Unreal Engine 5.8** qui redonne à l'éditeur l'apparence d'Unreal Engine 4, et qui permet d'alléger en quelques clics les réglages de rendu des petits projets.

![L'éditeur Unreal Engine 5.8 avec le style Unreal Engine 4](Docs/editeur.jpg)

## Fonctionnalités

### Style Unreal Engine 4

- Les gris et l'orange d'origine
- Les onglets d'UE4 et des angles droits
- De grandes icônes en couleur, avec leur texte en dessous, dans la barre d'outils principale

Le style s'active et se désactive immédiatement, sans redémarrage. Le thème choisi dans les préférences d'Unreal n'est pas modifié, et aucun fichier du moteur n'est touché.

### Optimisations rapides

Un panneau regroupe des réglages normalement dispersés dans les *Project Settings* :

| Case à cocher | Réglage habituel d'UE5 | Avec l'optimisation | Redémarrage |
| --- | --- | --- | --- |
| Global Illumination | Lumen | None | Non |
| Reflections | Lumen | None ou Screen Space | Non |
| Ray tracing | Selon le projet | Toutes les options désactivées | Oui |
| Ombres | Virtual Shadow Maps | Shadow Maps | Non |
| API graphique | DirectX 12 | DirectX 11 | Oui |
| Shaders | SM6 | SM5 | Oui |

Décocher une case remet les valeurs que le projet avait avant.

![Le panneau Nostalgic](Docs/panneau.png)

## Prérequis

- Windows 64 bits
- Unreal Engine 5.8 (développé et testé avec la 5.8.4)
- Visual Studio 2022 avec les outils C++ pour Unreal Engine, pour compiler le plugin

## Installation

1. Fermer l'éditeur Unreal.
2. Copier ce dépôt dans le dossier `Plugins` du projet, pour obtenir `MonProjet/Plugins/Nostalgic/Nostalgic.uplugin`.
3. Ouvrir le projet et accepter la compilation quand Unreal la propose.

Le style UE4 s'applique dès l'ouverture. Les réglages de rendu, eux, ne changent pas tant qu'ils n'ont pas été appliqués depuis le panneau.

<details>
<summary>Compiler en ligne de commande</summary>

Pour un projet Blueprint, sans code C++ :

```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\Build.bat" UnrealEditor Win64 Development "-Project=C:\Chemin\MonProjet.uproject"
```

Pour un projet C++, remplacer `UnrealEditor` par `MonProjetEditor`. Adapter les chemins du moteur et du projet.

</details>

## Utilisation

1. Cliquer sur **Nostalgic** dans la barre d'outils, ou lancer la commande console `Nostalgic.Panel`.
2. Cocher les optimisations voulues, ou **Tout cocher**.
3. Cliquer sur **Appliquer**. Rien n'est modifié avant cette étape.
4. Redémarrer l'éditeur si le panneau le demande. Les shaders sont alors recompilés, ce qui peut prendre un moment.

Pour retrouver aussi la disposition des fenêtres d'UE4, Unreal en fournit une : **Window > Load Layout > UE4 Classic Layout**.

## Bon à savoir

- **Jeu final :** le plugin ne fonctionne que dans l'éditeur et n'est pas inclus dans le jeu packagé. Les réglages appliqués, eux, concernent aussi le jeu.
- **Travail en équipe :** les réglages sont enregistrés dans `Config/DefaultEngine.ini`, donc partagés avec toute l'équipe. Les anciennes valeurs sont gardées uniquement sur l'ordinateur qui a appliqué l'optimisation. Sans elles, décocher une case remet les valeurs d'UE5.
- **Nanite :** il a besoin de SM6. En SM5, les meshes Nanite s'affichent avec leur version simplifiée.
- **Post Process Volume :** un volume placé dans un niveau peut réactiver Lumen pour ce niveau.

## Limites connues

- Certaines icônes restent celles d'UE5.
- Les autres éditeurs (Blueprint, matériaux, etc.) prennent les couleurs d'UE4, mais gardent leur barre d'outils compacte.
- L'interface du panneau est uniquement en français.

## Développement

| Fichier | Contenu |
| --- | --- |
| [`NostalgicEditorTheme.cpp`](Source/Nostalgic/Private/NostalgicEditorTheme.cpp) | Style UE4. La palette de couleurs est au début du fichier. |
| [`NostalgicOptimizations.cpp`](Source/Nostalgic/Private/NostalgicOptimizations.cpp) | Lecture et modification des réglages du projet |
| [`SNostalgicPanel.cpp`](Source/Nostalgic/Private/SNostalgicPanel.cpp) | Interface du panneau |
| [`Tests/`](Source/Nostalgic/Private/Tests) | Tests automatiques |

Pour lancer les tests :

```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "C:\Chemin\MonProjet.uproject" '-ExecCmds="Automation RunTests Nostalgic;Quit"' -unattended -nullrhi
```

Le test des optimisations modifie temporairement le `DefaultEngine.ini` du projet, puis remet son contenu. Mieux vaut le lancer dans un projet de test.

---

Projet indépendant, non affilié à Epic Games. Unreal Engine est une marque d'Epic Games, Inc.
