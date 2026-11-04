[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# État d’exécution et paramètres de jeu — 3

[Home](FR-Home) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

[1](FR-UO-Topic-gameplay-settings) · [2](FR-UO-Topic-gameplay-settings-Part-2) · [3](FR-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](#uoautoloadfile) — sélection du fichier de démarrage.
- [UO.KeepGumpOpen](#uokeepgumpopen) — maintien d’une fenêtre de jeu ouverte.
- [UO.YokoAutoloadFile](#uoyokoautoloadfile) — sélection du fichier de démarrage.
- [UO.YokoCommandPrefix](#uoyokocommandprefix) — préfixe des commandes du chat.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### Signatures C#

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — sélection du fichier de démarrage.

<a name="uo-autoloadfile-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `path` | `string` | Nom d’un fichier existant et pris en charge dans le dossier Autoload de cette session. Le sélecteur existant du gestionnaire valide et enregistre le choix, sans exécuter ni redémarrer le fichier. |

Aucun paramètre. → getter.

<a name="uo-autoloadfile-returns"></a>
### Valeur renvoyée

`string` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### Portée

Ce paramètre de l’hôte est partagé pour le personnage ou la session actuelle. Il constitue une exception explicite aux paramètres locaux d’exécution ; le script et le chat modifient la même configuration validée.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autoloadfile-behavior"></a>
### Comportement réel

Les fichiers existants `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` dans l’espace Autoload du gestionnaire sont acceptés. La sélection enregistre le choix de démarrage sans relancer les scripts actifs. Un fichier absent provoque une erreur.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.YokoAutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### Signatures C#

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### Rôle

maintien d’une fenêtre de jeu ouverte.

<a name="uo-keepgumpopen-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `selector` | `object` | `"last"` vise le dernier gump serveur ou, à défaut, le dernier conteneur logique. `"all"` couvre toutes les fenêtres concernées ; un nombre non nul indique un ID de gump ou un serial de conteneur. Une fenêtre inconnue provoque une erreur. |
| `enabled` | `bool` | `true` bloque uniquement la fermeture automatique locale liée à la distance ; `false` la rétablit. L’argument omis vaut `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### Valeur renvoyée

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### Portée

Cette politique appartient à la session et à des fenêtres serveur concrètes, pas au Profile graphique. Elle survit à la fin du script et au détachement de l’interface ; la commande correspondante, la fermeture de la fenêtre ou la réinitialisation du monde la supprime.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-keepgumpopen-behavior"></a>
### Comportement réel

La politique logique des fenêtres de session pilote les véritables vérifications locales de distance. `all` couvre aussi les futures fenêtres correspondantes ; false pour une fenêtre peut constituer une exception à all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Les fermetures du serveur, suppressions d’objets et fermetures explicites par l’utilisateur restent valables. Une fenêtre conservée ne donne pas accès à des actions ou à du contenu récent interdits par le serveur.

<a name="uo-keepgumpopen-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-yokoautoloadfile"></a>
## UO.YokoAutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

<a name="uo-yokoautoloadfile-signatures"></a>
### Signatures C#

```csharp
string UO.YokoAutoloadFile();
void UO.YokoAutoloadFile(string path);
```

<a name="uo-yokoautoloadfile-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — sélection du fichier de démarrage.

<a name="uo-yokoautoloadfile-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `path` | `string` | Nom d’un fichier existant et pris en charge dans le dossier Autoload de cette session. Le sélecteur existant du gestionnaire valide et enregistre le choix, sans exécuter ni redémarrer le fichier. |

Aucun paramètre. → getter.

<a name="uo-yokoautoloadfile-returns"></a>
### Valeur renvoyée

`string` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `"autoload.csx"`.

<a name="uo-yokoautoloadfile-ownership"></a>
### Portée

Ce paramètre de l’hôte est partagé pour le personnage ou la session actuelle. Il constitue une exception explicite aux paramètres locaux d’exécution ; le script et le chat modifient la même configuration validée.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-yokoautoloadfile-behavior"></a>
### Comportement réel

Les fichiers existants `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` dans l’espace Autoload du gestionnaire sont acceptés. La sélection enregistre le choix de démarrage sans relancer les scripts actifs. Un fichier absent provoque une erreur.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-yokoautoloadfile-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
string selected = UO.YokoAutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.YokoAutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.YokoAutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.YokoAutoloadFile());
}
```

<a name="uo-yokoautoloadfile-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,YokoAutoloadFile
,YokoAutoloadFile "Autoload.csx"
```

<a name="uo-yokoautoloadfile-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

---

<a name="uo-yokocommandprefix"></a>
## UO.YokoCommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix)

<a name="uo-yokocommandprefix-signatures"></a>
### Signatures C#

```csharp
string UO.YokoCommandPrefix();
void UO.YokoCommandPrefix(string value);
```

<a name="uo-yokocommandprefix-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — préfixe des commandes du chat.

<a name="uo-yokocommandprefix-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `string` | 1 à 8 caractères, pas seulement des espaces, sans CR/LF/TAB. Le nouveau préfixe concerne la prochaine saisie du chat. |

Aucun paramètre. → getter.

<a name="uo-yokocommandprefix-returns"></a>
### Valeur renvoyée

`string` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `","`.

<a name="uo-yokocommandprefix-ownership"></a>
### Portée

Ce paramètre de l’hôte est partagé pour le personnage ou la session actuelle. Il constitue une exception explicite aux paramètres locaux d’exécution ; le script et le chat modifient la même configuration validée.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-yokocommandprefix-behavior"></a>
### Comportement réel

Le préfixe choisit le parseur de commandes existant du chat. Le changer n’envoie aucune parole au serveur et ne transforme pas du texte ordinaire en code C#.

`Profile.YokoCommandPrefix → YokoInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-yokocommandprefix-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
string prefix = UO.YokoCommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.YokoCommandPrefix();
try
{
    UO.YokoCommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.YokoCommandPrefix());
}
finally
{
    UO.YokoCommandPrefix(previous);
}
```

<a name="uo-yokocommandprefix-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,YokoCommandPrefix
,YokoCommandPrefix "!"
```

<a name="uo-yokocommandprefix-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
