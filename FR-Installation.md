# Installation

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Guide](Manual-FR)
- [Installation](FR-Installation)
- [Bad Newbie](FR-Bad-Newbie)
- [Runtime et IDE Yoko](FR-Yoko)
- [AutoLoad et macros](FR-AutoLoad)
- [Manuel API](FR-API-Manual)
- [API Runtime complète](Runtime-API-Manual)
- [Compilation et tests](FR-Build-and-Testing)
- [Dépannage](FR-Troubleshooting)
- [Langues](Languages)

**Age of Power:**
- [Présentation](FR-Age-of-Power)
- [Commandes du serveur](FR-Age-of-Power-Console-Commands)
- [Quêtes](FR-Age-of-Power-Quests)
- [Artisanat](FR-Age-of-Power-Crafting)
- [Ressources](FR-Age-of-Power-Resources)
- [Catalogue des objets](FR-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## Prérequis

- Windows x64;
- l’archive de distribution extraite;
- des données de jeu Ultima Online obtenues légalement;
- les informations d’accès au serveur de jeu choisi.

Le client prêt à l’emploi est compilé comme application Windows NativeAOT. Le SDK .NET n’est pas nécessaire pour son utilisation normale.

## Choisir une édition

La distribution contient deux éditions du client:

- `client` — Bad Newbie avec Yoko Injection Runtime, IDE et API Manual;
- `client-without-yoko` — Bad Newbie sans interface ni Runtime Yoko.

Les sources correspondantes sont `project` et `project-without-yoko`. Les polices facultatives, privées au client, sont dans `open-font-pack`; les rapports de compilation et de tests sont dans `verification`.

## Installer le client prêt à l’emploi

1. Extrayez l’archive complète dans un dossier distinct accessible en écriture. Ne lancez pas l’exécutable depuis le ZIP.
2. Ouvrez `client` ou `client-without-yoko`.
3. Lancez `ClassicUO.exe` sans le séparer de ses bibliothèques et dossiers payload voisins.
4. Si le client le demande, sélectionnez le dossier contenant vos données Ultima Online.
5. Configurez normalement l’adresse du serveur, le port, le compte et le profil.

Les données du jeu ne sont pas distribuées avec ce projet. Le jeu de données choisi doit être compatible avec le serveur.

## Vérifier une archive téléchargée

Comparez sa valeur SHA-256 avec le fichier `.sha256.txt` publié à côté:

```powershell
Get-FileHash .\ClassicUO-BadNewbie-YokoInjection.zip -Algorithm SHA256
```

La valeur affichée doit correspondre exactement. Le nom précis du ZIP peut être différent.

## Premier lancement de Yoko

Dans le client complet:

1. ouvrez **Options → Yoko Injection**;
2. choisissez un fichier AutoLoad pour le personnage actuel et cliquez sur **Apply**;
3. ouvrez Yoko IDE;
4. créez ou ouvrez un script contenant `SUB Main()`;
5. validez-le avec `F6`;
6. exécutez le script actuel avec `F5`, ou démarrez `SUB Main()` sans débogage avec `Ctrl+F5`.

Consultez [Yoko Runtime et IDE](FR-Yoko) et [AutoLoad et macros](FR-AutoLoad).

## Mettre à jour une installation

Sauvegardez vos profils, fichiers AutoLoad, `Autoload\Scripts` et polices personnalisées dans `Fonts`. Extrayez le nouveau paquet dans un dossier propre, puis recopiez uniquement vos données personnelles. Ne superposez pas d’anciens exécutables, extensions IDE ou dépendances générées: un mélange peut réintroduire d’anciens défauts.

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Guide](Manual-FR)
- [Installation](FR-Installation)
- [Bad Newbie](FR-Bad-Newbie)
- [Runtime et IDE Yoko](FR-Yoko)
- [AutoLoad et macros](FR-AutoLoad)
- [Manuel API](FR-API-Manual)
- [API Runtime complète](Runtime-API-Manual)
- [Compilation et tests](FR-Build-and-Testing)
- [Dépannage](FR-Troubleshooting)
- [Langues](Languages)

**Age of Power:**
- [Présentation](FR-Age-of-Power)
- [Commandes du serveur](FR-Age-of-Power-Console-Commands)
- [Quêtes](FR-Age-of-Power-Quests)
- [Artisanat](FR-Age-of-Power-Crafting)
- [Ressources](FR-Age-of-Power-Resources)
- [Catalogue des objets](FR-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
