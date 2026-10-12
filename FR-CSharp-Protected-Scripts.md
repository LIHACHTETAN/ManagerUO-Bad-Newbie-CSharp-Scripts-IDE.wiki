[Українська](CSharp-Protected-Scripts) · [Русский](RU-CSharp-Protected-Scripts) · [English](EN-CSharp-Protected-Scripts) · [Deutsch](DE-CSharp-Protected-Scripts) · [Français](FR-CSharp-Protected-Scripts) · [Italiano](IT-CSharp-Protected-Scripts) · [Español](ES-CSharp-Protected-Scripts) · [繁體中文](ZH-TW-CSharp-Protected-Scripts) · [日本語](JA-CSharp-Protected-Scripts) · [한국어](KO-CSharp-Protected-Scripts)

# Scripts C# protégés et mot de passe

[Home](FR-Home) · [C# IDE](FR-CSharp-IDE) · [Compiler et décompiler C#](FR-CSharp-Compile-and-Decompile) · [Scripts C# protégés et mot de passe](FR-CSharp-Protected-Scripts)

Enregistrez `.csx`, `.cs` ou `.csproj`, choisissez Chiffrer, confirmez le mot de passe et sauvegardez `.cse`. Le fichier contient du code exécutable et des originaux chiffrés séparément. Conservez les sources à part.

L’exécution de `.cse` ne demande aucun mot de passe. Ajoutez-le à AutoLoad ou à un ensemble de scripts. L’IDE affiche les métadonnées ; pause, reprise, arrêt et routines nommées utilisent le même runtime C#.

Choisissez Déchiffrer et saisissez le bon mot de passe pour restaurer les sources. Chaque déchiffrement le demande. Un mot de passe incorrect ne révèle aucun code et ne modifie pas la sortie. Pour `.csproj`, choisissez un dossier vide pour le projet, le code, les ressources et la configuration. Déplacez les sources externes dans le projet ou corrigez les références avant chiffrement.

Le mot de passe sert uniquement au chiffrement et au déchiffrement. Les originaux exacts sont protégés ; le code exécutable peut être approximativement décompilé. Aucun mot de passe n’est enregistré dans les scripts, paramètres ou journaux.
