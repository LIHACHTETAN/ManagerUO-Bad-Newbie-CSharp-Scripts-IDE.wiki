[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Profils et configuration

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Profils, paramètres d'enregistrement, valeurs globales et raccourcis clavier. La valeur d'exécution globale et la variable de procédure locale ont des durées de vie différentes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| GetProfile | [UO.GetProfile](FR-UO-Topic-profiles-configuration#uo-getprofile) |
| ProfileName | [UO.ProfileName](FR-UO-Topic-profiles-configuration#uo-profilename) |
| ProfileShardName | [UO.ProfileShardName](FR-UO-Topic-profiles-configuration#uo-profileshardname) |
| ChangeProfile | [UO.ChangeProfile](FR-UO-Topic-profiles-configuration#uo-changeprofile) |
| ExtChangeProfile | [UO.ExtChangeProfile](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) |
| ResetProfile | [UO.ResetProfile](FR-UO-Topic-profiles-configuration#uo-resetprofile) |
| SaveConfig | [UO.SaveConfig](FR-UO-Topic-profiles-configuration#uo-saveconfig) |
| Global Variables | [UO.GetGlobal](FR-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](FR-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](FR-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListSet](FR-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](FR-UO-Topic-profiles-configuration#uo-glistsize) |
| EasyUO Variables | [UO.GetEasyUO](FR-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](FR-UO-Topic-profiles-configuration#uo-seteasyuo) |
| MUL Path | [UO.SetMulPath](FR-UO-Topic-profiles-configuration#uo-setmulpath) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Profils

[UO.GetProfile](FR-UO-Topic-profiles-configuration#uo-getprofile) · [UO.ProfileName](FR-UO-Topic-profiles-configuration#uo-profilename) · [UO.ProfileShardName](FR-UO-Topic-profiles-configuration#uo-profileshardname) · [UO.ChangeProfile](FR-UO-Topic-profiles-configuration#uo-changeprofile) · [UO.ExtChangeProfile](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) · [UO.ResetProfile](FR-UO-Topic-profiles-configuration#uo-resetprofile) · [UO.SaveConfig](FR-UO-Topic-profiles-configuration#uo-saveconfig) · [UO.ReqProfile](FR-UO-Topic-profiles-configuration#uo-reqprofile) · [UO.ClientProfilePath](FR-UO-Topic-profiles-configuration#uo-clientprofilepath) · [UO.ClientPath](FR-UO-Topic-profiles-configuration#uo-clientpath) · [UO.SetMulPath](FR-UO-Topic-profiles-configuration#uo-setmulpath)

### Variables globales

[UO.GetGlobal](FR-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](FR-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GetEasyUO](FR-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](FR-UO-Topic-profiles-configuration#uo-seteasyuo) · [UO.GListClear](FR-UO-Topic-profiles-configuration#uo-glistclear) · [UO.GListGet](FR-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListPosName](FR-UO-Topic-profiles-configuration#uo-glistposname) · [UO.GListPosValue](FR-UO-Topic-profiles-configuration#uo-glistposvalue) · [UO.GListSet](FR-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](FR-UO-Topic-profiles-configuration#uo-glistsize)

### Raccourcis clavier / Paramètres

[UO.LoadHotkeys](FR-UO-Topic-profiles-configuration#uo-loadhotkeys) · [UO.SaveHotkeys](FR-UO-Topic-profiles-configuration#uo-savehotkeys) · [UO.Set](FR-UO-Topic-profiles-configuration#uo-set) · [UO.SetDefault](FR-UO-Topic-profiles-configuration#uo-setdefault)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetGlobal

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-profiles-configuration#uo-getglobal)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-profiles-configuration#uo-setglobal)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

## Référence complète des commandes

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-changeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-changeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-changeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-changeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-changeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-changeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-changeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-changeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-changeprofile)

<a name="uo-changeprofile-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ChangeProfile(object? name);
```

Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.

<a name="uo-changeprofile-paramètres"></a>
### Paramètres

- `name` — Profil/nom de personnage enregistré résolu par TryResolveProfileCharacter pour le fragment sélectionné. Un nom vide/inconnu donne -4.

<a name="uo-changeprofile-valeur-de-retour"></a>
### Valeur de retour

int : 0 — la sélection est préparée ; -2 — la session de gestionnaire ou le monde de connexion/de jeu est actif ; -3 — plus d'un script est exécuté ; -4 - le nom/le fragment de profil n'est pas autorisé.

<a name="uo-changeprofile-comportement"></a>
### Comportement

- ChangeProfile transmet un fragment/caractère vide ; ExtChangeProfile autorise un fragment et un caractère explicites. Dans la session du gestionnaire, vous devez sélectionner une autre session dans ClassicUO Manager - la session en cours enregistre son profil.
- En cas de succès, enregistre et décharge le profil actuel, modifie LastServerName, enregistre les paramètres et attribue le caractère suivant. La connexion elle-même ne démarre pas ; Connect est appelé séparément.

<a name="uo-changeprofile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-changeprofile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1-vérifier-le-code-déchec---script-direct"></a>
#### 1. Vérifier le code d'échec - script direct

**Paramètres et déroulement de l’exécution :**

- Utilisez le nom du profil réellement enregistré ; un code négatif décrit un échec.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2-nom-vide---fonction-de-script"></a>
#### 2. Nom vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un client autonome désactivé sans autre violation renvoie -4 pour un nom vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-changeprofile-3-connexion-après-sélection-réussie---classe-de-script"></a>
#### 3. Connexion après sélection réussie - classe de script

**Paramètres et déroulement de l’exécution :**

- Connect n'est appelé qu'après le code 0 ; La réponse du serveur n'a pas encore été confirmée.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-changeprofile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**Paramètres:** `name` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](FR-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uo-clientpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientpath) · [English](EN-UO-Topic-profiles-configuration#uo-clientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientpath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientpath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientpath)

<a name="uo-clientpath-signatures-c"></a>
### Signatures C#

```csharp
string UO.ClientPath();
```

Renvoie le répertoire d'installation/exécutable du client.

<a name="uo-clientpath-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clientpath-valeur-de-retour"></a>
### Valeur de retour

string — chemin d'accès au répertoire. Ce n'est pas bool, ni un tableau, ni ID. Un chemin vide signifie que la valeur n'est pas disponible ; ne l'utilisez pas comme dossier de travail actuel par défaut.

<a name="uo-clientpath-comportement"></a>
### Comportement

- Lisez CUOEnviroment.ExecutablePath. Il ne s'agit pas d'un itinéraire routier, d'une liste de waypoints, d'un dossier de script ou d'un chemin d'accès aux données de jeu.
- La commande lit uniquement le chemin, n'ouvre, ne crée ni n'enregistre rien. Le délimiteur de fin ne doit pas être supposé ; l'exemple d'assistance l'ajoute si nécessaire.
- Le nom est le nom du jeu/client API et s'écrit avec UO. ClientPath renvoie le répertoire client, ClientProfilePath renvoie le répertoire du profil actif.

<a name="uo-clientpath-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientpath-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1-chemin-de-lecture---script-direct"></a>
#### 1. Chemin de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. dossier - chaîne ; une valeur vide est traitée séparément.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-2-comparer-le-dossier-client-au-dossier-de-profil---fonction-de-script"></a>
#### 2. Comparer le dossier client au dossier de profil - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Ces dossiers ont des objectifs différents. Le script affiche les deux lignes sans modifier la configuration ou le profil.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-3-fonction-complète-pour-construire-le-chemin-daccès-à-votre-fichier---classe-de-script"></a>
#### 3. Fonction complète pour construire le chemin d'accès à votre fichier - classe de script

**Paramètres et déroulement de l’exécution :**

- ChildPath est affiché dans son intégralité : dossier est le répertoire résultant, feuille est le nom du fichier. Il s'agit d'une concaténation de chaînes pour un nom donné, et non d'un normalisateur de chemin universel.
- Le fichier n'est ni créé ni lu ; Vous pouvez d’abord vérifier la chaîne résultante.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientpath-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](FR-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uo-clientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientprofilepath)

<a name="uo-clientprofilepath-signatures-c"></a>
### Signatures C#

```csharp
string UO.ClientProfilePath();
```

Renvoie le répertoire du profil client actuel.

<a name="uo-clientprofilepath-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clientprofilepath-valeur-de-retour"></a>
### Valeur de retour

string — chemin d'accès au répertoire. Ce n'est pas bool, ni un tableau, ni ID. Un chemin vide signifie que la valeur n'est pas disponible ; ne l'utilisez pas comme dossier de travail actuel par défaut.

<a name="uo-clientprofilepath-comportement"></a>
### Comportement

- Lisez ProfileManager.ProfilePath ; si le profil n'a pas encore été sélectionné, une chaîne vide est renvoyée. L'appel lui-même ne crée pas de profil et ne transfère pas les paramètres.
- La commande lit uniquement le chemin, n'ouvre, ne crée ni n'enregistre rien. Le délimiteur de fin ne doit pas être supposé ; l'exemple d'assistance l'ajoute si nécessaire.
- Le nom est le nom du jeu/client API et s'écrit avec UO. ClientPath renvoie le répertoire client, ClientProfilePath renvoie le répertoire du profil actif.

<a name="uo-clientprofilepath-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientprofilepath-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1-chemin-de-lecture---script-direct"></a>
#### 1. Chemin de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. dossier - chaîne ; une valeur vide est traitée séparément.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-2-comparer-le-dossier-client-au-dossier-de-profil---fonction-de-script"></a>
#### 2. Comparer le dossier client au dossier de profil - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Ces dossiers ont des objectifs différents. Le script affiche les deux lignes sans modifier la configuration ou le profil.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-3-fonction-complète-pour-construire-le-chemin-daccès-à-votre-fichier---classe-de-script"></a>
#### 3. Fonction complète pour construire le chemin d'accès à votre fichier - classe de script

**Paramètres et déroulement de l’exécution :**

- ChildPath est affiché dans son intégralité : dossier est le répertoire résultant, feuille est le nom du fichier. Il s'agit d'une concaténation de chaînes pour un nom donné, et non d'un normalisateur de chemin universel.
- Le fichier n'est ni créé ni lu ; Vous pouvez d’abord vérifier la chaîne résultante.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprofilepath-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](FR-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-extchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-extchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-extchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-extchangeprofile)

<a name="uo-extchangeprofile-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.

<a name="uo-extchangeprofile-paramètres"></a>
### Paramètres

- `profileName` — Profil/nom de personnage enregistré résolu par TryResolveProfileCharacter pour le fragment sélectionné. Un nom vide/inconnu donne -4.
- `shardName` — Nom de partition facultatif. Une valeur vide utilise CurrentProfile.ServerName, World.ServerName ou LastServerName.
- `charName` - Nom du personnage facultatif. Une valeur vide utilise le nom du profil enregistré.

<a name="uo-extchangeprofile-valeur-de-retour"></a>
### Valeur de retour

int : 0 — la sélection est préparée ; -2 — la session de gestionnaire ou le monde de connexion/de jeu est actif ; -3 — plus d'un script est exécuté ; -4 - le nom/le fragment de profil n'est pas autorisé.

<a name="uo-extchangeprofile-comportement"></a>
### Comportement

- ChangeProfile transmet un fragment/caractère vide ; ExtChangeProfile autorise un fragment et un caractère explicites. Dans la session du gestionnaire, vous devez sélectionner une autre session dans ClassicUO Manager - la session en cours enregistre son profil.
- En cas de succès, enregistre et décharge le profil actuel, modifie LastServerName, enregistre les paramètres et attribue le caractère suivant. La connexion elle-même ne démarre pas ; Connect est appelé séparément.

<a name="uo-extchangeprofile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-extchangeprofile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1-vérifier-le-code-déchec---script-direct"></a>
#### 1. Vérifier le code d'échec - script direct

**Paramètres et déroulement de l’exécution :**

- Utilisez le nom du profil réellement enregistré ; un code négatif décrit un échec.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2-nom-vide---fonction-de-script"></a>
#### 2. Nom vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un client autonome désactivé sans autre violation renvoie -4 pour un nom vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-extchangeprofile-3-connexion-après-sélection-réussie---classe-de-script"></a>
#### 3. Connexion après sélection réussie - classe de script

**Paramètres et déroulement de l’exécution :**

- Connect n'est appelé qu'après le code 0 ; La réponse du serveur n'a pas encore été confirmée.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extchangeprofile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Paramètres:** `profileName` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](FR-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Paramètres:** `profileName` (Any), `shardName` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](FR-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Paramètres:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](FR-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uo-glistclear) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistclear) · [English](EN-UO-Topic-profiles-configuration#uo-glistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistclear) · [Français](FR-UO-Topic-profiles-configuration#uo-glistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistclear) · [Español](ES-UO-Topic-profiles-configuration#uo-glistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistclear) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistclear)

<a name="uo-glistclear-signatures-c"></a>
### Signatures C#

```csharp
void UO.GListClear();
```

Efface toute la liste temporaire avant une nouvelle série d'actions.

<a name="uo-glistclear-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-glistclear-valeur-de-retour"></a>
### Valeur de retour

void - aucun résultat. Après effacement, GListSize() renvoie 0.

<a name="uo-glistclear-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="uo-glistclear-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-glistclear-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear---1---script-direct"></a>
#### 1. GListClear - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Clear supprime les deux règles, Size confirme le vide. Les objets du personnage restent en place.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-2-glistclear--2--fonction-de-script"></a>
#### 2. GListClear — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Les anciennes règles sont supprimées avant l'ajout du minerai ; la recherche affiche uniquement la nouvelle règle avec graphic 0x19B9.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-3-glistclear---3---classe-de-scénario"></a>
#### 3. GListClear - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Un numéro précédemment lu et retenu reste disponible une fois la liste effacée. La liste contient déjà des entrées 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistclear-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](FR-Runtime-Helpers-0#helper-0185522eca3ac0ef).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uo-glistget) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistget) · [English](EN-UO-Topic-profiles-configuration#uo-glistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistget) · [Français](FR-UO-Topic-profiles-configuration#uo-glistget) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistget) · [Español](ES-UO-Topic-profiles-configuration#uo-glistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistget) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistget) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-glistget-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GListGet(object? nameValue);
```

Lit une valeur dans une liste temporaire par nom de règle ou de compteur.

<a name="uo-glistget-paramètres"></a>
### Paramètres

- `nameValue` — object ? est converti en chaîne. Les noms sont comparés sans tenir compte de la casse : "bandage" et "BANDAGE" sont une clé. Un nom de chaîne non vide est recommandé ; un nom vide est également acceptable.

<a name="uo-glistget-valeur-de-retour"></a>
### Valeur de retour

object ? — valeur enregistrée avec le même type. S'il n'y a pas de clé, int 0. Le 0 préservé est impossible à distinguer du GListGet absent ; vérifiez les noms.

<a name="uo-glistget-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="uo-glistget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-glistget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget---1---script-direct"></a>
#### 1. GListGet - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- BANDAGE trouve la clé du bandage. 0x0E21 - Bandage graphic, pas son unique serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-2-glistget--2--fonction-de-script"></a>
#### 2. GListGet — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- La fonction complète HasEntry parcourt les noms ; donc 0 en traitement est différent de manquant. Pour les clés propres, les noms ASCII sont utilisés ici.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-3-glistget---3---classe-de-scénario"></a>
#### 3. GListGet - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- délai — nombre de millisecondes ; UO.Wait est appelé uniquement pour une valeur comprise dans la plage 50–5000. L'exemple attend 350 ms.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**Paramètres:** `nameValue` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](FR-Runtime-Helpers-0#helper-07e0ea2a2ee1cbee).
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uo-glistposname) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposname) · [English](EN-UO-Topic-profiles-configuration#uo-glistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposname) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposname) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposname) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposname)

<a name="uo-glistposname-signatures-c"></a>
### Signatures C#

```csharp
string UO.GListPosName(object? index);
```

Lit le nom de l'enregistrement par sa position pour énumérer les règles.

<a name="uo-glistposname-paramètres"></a>
### Paramètres

- `index` - int : indice de 0 à GListSize()-1 inclus. Ce n'est pas serial, graphic ou le nombre d'unités dans la pile.

<a name="uo-glistposname-valeur-de-retour"></a>
### Valeur de retour

string est le nom dans le dernier formulaire enregistré du registre. L'index invalide renvoie "" ; une clé vide renvoie également "".

<a name="uo-glistposname-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="uo-glistposname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-glistposname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname---1---script-direct"></a>
#### 1. GListPosName - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- L'index 0 signifie la première règle. Avant la lecture, on vérifie que la liste n'est pas vide.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-2-glistposname--2--fonction-de-script"></a>
#### 2. GListPosName — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- HasEntry renvoie true pour un compteur nul écrit et false pour un nom manquant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-3-glistposname---3---classe-de-scénario"></a>
#### 3. GListPosName - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La répétition de BANDAGE modifie l'orthographe du nom en première position ; l’or reste deuxième.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**Paramètres:** `index` (Integer)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](FR-Runtime-Helpers-1#helper-149313f30e67ae7e).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uo-glistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposvalue) · [English](EN-UO-Topic-profiles-configuration#uo-glistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposvalue)

<a name="uo-glistposvalue-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GListPosValue(object? index);
```

Lit la valeur d'une entrée par position, telle que graphic, à partir d'une liste pré-remplie.

<a name="uo-glistposvalue-paramètres"></a>
### Paramètres

- `index` - int : indice de 0 à GListSize()-1 inclus. Ce n'est pas serial, graphic ou le nombre d'unités dans la pile.

<a name="uo-glistposvalue-valeur-de-retour"></a>
### Valeur de retour

object ? — valeur avec type conservé ; l'index invalide renvoie int 0. Vérifiez les limites, car le vrai 0 est acceptable.

<a name="uo-glistposvalue-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="uo-glistposvalue-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-glistposvalue-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue---1---script-direct"></a>
#### 1. GListPosValue - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- L'index 1 sélectionne la deuxième règle or. La vérification des limites précède la lecture de la valeur.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-2-glistposvalue--2--fonction-de-script"></a>
#### 2. GListPosValue — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- La force brute recherche le bandage graphic dans les règles, pas l'objet dans le monde ; aucune demande de jeu n'est envoyée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-3-glistposvalue---3---classe-de-scénario"></a>
#### 3. GListPosValue - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- L'index 0 existe, donc la valeur 0 est un compteur valide ; vérifier la valeur non nulle serait une erreur ici.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposvalue-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**Paramètres:** `index` (Integer)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](FR-Runtime-Helpers-A#helper-ae7ded435b32a801).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uo-glistset) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistset) · [English](EN-UO-Topic-profiles-configuration#uo-glistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistset) · [Français](FR-UO-Topic-profiles-configuration#uo-glistset) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistset) · [Español](ES-UO-Topic-profiles-configuration#uo-glistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistset) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistset) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistset)

<a name="uo-glistset-signatures-c"></a>
### Signatures C#

```csharp
void UO.GListSet(object? nameValue, object? value);
```

Écrit une valeur nommée dans une liste temporaire : par exemple, graphic règles de butin ou compteur d'objets traités.

<a name="uo-glistset-paramètres"></a>
### Paramètres

- `nameValue` — object ? est converti en chaîne. Les noms sont comparés sans tenir compte de la casse : "bandage" et "BANDAGE" sont une clé. Un nom de chaîne non vide est recommandé ; un nom vide est également acceptable.

<a name="uo-glistset-valeur-de-retour"></a>
### Valeur de retour

void - aucun résultat ; une commande distincte, sans affectation.

<a name="uo-glistset-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="uo-glistset-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-glistset-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset---1---script-direct"></a>
#### 1. GListSet - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- le bandage et l'or sont les noms des règles, les chiffres sont graphic. BANDAGE remplace la première entrée, n'en crée pas une troisième ; la sortie montre la commande.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistset-2-glistset--2--fonction-de-script"></a>
#### 2. GListSet — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- traité commence par 0. Trois étapes incrémentent le compteur stocké jusqu'à 3 ; les objets du jeu ne bougent pas ici.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="uo-glistset-3-glistset---3---classe-de-scénario"></a>
#### 3. GListSet - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- mode — chaîne, limite — nombre 2. Le mode sélectionne la branche, le numéro limite le traitement à deux étapes.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistset-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**Paramètres:** `nameValue` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](FR-Runtime-Helpers-C#helper-c6196ee8d35de5e7).
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uo-glistsize) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistsize) · [English](EN-UO-Topic-profiles-configuration#uo-glistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistsize) · [Français](FR-UO-Topic-profiles-configuration#uo-glistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistsize) · [Español](ES-UO-Topic-profiles-configuration#uo-glistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistsize) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistsize)

<a name="uo-glistsize-signatures-c"></a>
### Signatures C#

```csharp
int UO.GListSize();
```

Compte les entrées nommées dans une liste temporaire pour vérifier le vide ou limiter la force brute.

<a name="uo-glistsize-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-glistsize-valeur-de-retour"></a>
### Valeur de retour

int >= 0 — le nombre de noms uniques, pas le nombre d'éléments ou d'unités dans les piles.

<a name="uo-glistsize-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="uo-glistsize-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-glistsize-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize---1---script-direct"></a>
#### 1. GListSize - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Un ensemble vide arrête la procédure avant que les règles ne soient traitées.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--fonction-de-script"></a>
#### 2. GListSize — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Les deux règles sont itérées sur les indices 0 et 1 ; la condition i < Taille ne permet pas d'accéder à l'index 2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-3-glistsize---3---classe-de-scénario"></a>
#### 3. GListSize - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La substitution BANDAGE n'augmente pas le nombre de noms ; avant et après La taille est 2.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistsize-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](FR-Runtime-Helpers-D#helper-d377d3de4a07781d).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-geteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-geteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-geteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-geteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-geteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-geteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-geteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-geteasyuo)

<a name="uo-geteasyuo-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetEasyUO(object? number);
```

Lit une chaîne du registre Windows de l'utilisateur EasyUO.

<a name="uo-geteasyuo-paramètres"></a>
### Paramètres

- `number` - int/valeur convertie par NumberConversions.ToInt. Forme la valeur de registre du nom décimal.

<a name="uo-geteasyuo-valeur-de-retour"></a>
### Valeur de retour

string — valeur HKCU\Software\EasyUO\<numéro> ; s'il n'est pas présent, le nom *<numéro> est coché. Si la clé/valeur est manquante ou en dehors de Windows, une chaîne vide est renvoyée.

<a name="uo-geteasyuo-comportement"></a>
### Comportement

- La lecture ne crée pas de clé et n'accède pas au monde du jeu. L'interface de registre héritée est différente de GetGlobal. Une erreur d'accès au registre système peut se propager ; il n'y a pas de prise séparée dans le pont.

<a name="uo-geteasyuo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-geteasyuo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1-lire-lentrée-1---script-direct"></a>
#### 1. Lire l'entrée 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Le nom est lu d'abord 1, puis *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2-rechercher-un-résultat-vide---fonction-de-script"></a>
#### 2. Rechercher un résultat vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Une chaîne vide ne peut contenir aucune valeur ou un texte vide stocké.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-geteasyuo-3-numéro-enregistré---classe-de-script"></a>
#### 3. Numéro enregistré - classe de script

**Paramètres et déroulement de l’exécution :**

- Le numéro définit la valeur de registre, pas le serial de l'objet.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-geteasyuo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**Paramètres:** `number` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](FR-Runtime-Helpers-2#helper-205e7a43f3e4400d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](FR-Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

[Українська](UO-Topic-profiles-configuration#uo-getglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-getglobal) · [English](EN-UO-Topic-profiles-configuration#uo-getglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-getglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-getglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-getglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-getglobal)

<a name="uo-getglobal-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

<a name="uo-getglobal-paramètres"></a>
### Paramètres

- `name` — Nom sous forme courte. La casse est importante : "Loot" et "loot" sont des clés différentes. Ce n'est pas un chemin de fichier.
- `globalRegion` - GlobalRegion - étiquette de zone personnalisée, VarName - nom à l'intérieur ; les deux sont convertis en chaînes. Sous cette forme, le cas des deux parties n’a pas d’importance. Les étiquettes 0 et 1 sont valides, mais n'activent PAS le partage entre profils et ne sélectionnent PAS le stockage sur le serveur. N'utilisez pas le délimiteur de contrôle U+001F dans ces noms.
- `varName` - GlobalRegion - étiquette de zone personnalisée, VarName - nom à l'intérieur ; les deux sont convertis en chaînes. Sous cette forme, le cas des deux parties n’a pas d’importance. Les étiquettes 0 et 1 sont valides, mais n'activent PAS le partage entre profils et ne sélectionnent PAS le stockage sur le serveur. N'utilisez pas le délimiteur de contrôle U+001F dans ces noms.

<a name="uo-getglobal-valeur-de-retour"></a>
### Valeur de retour

Toujours string : GetGlobal(name) renvoie la chaîne stockée ou "N/A" si la clé est manquante. GetGlobal(GlobalRegion, VarName) renvoie en fait une chaîne ou "" si elle est absente, bien qu'enregistrée sous le nom object?. Ce n'est pas bool ou un numéro récupéré automatiquement.

<a name="uo-getglobal-comportement"></a>
### Comportement

- Le formulaire court et le formulaire de région sont deux magasins indépendants dans l’état d’exécution actuel. SetGlobal("x", value) n'écrit pas dans GetGlobal(0, "x"). L'instantané inclut les deux magasins, mais l'appel lui-même ne sauvegarde pas le fichier : l'écriture sur le disque est effectuée par le mécanisme de sauvegarde du profil. L'autre profil ne reçoit pas automatiquement ces valeurs. La déclaration globale var/variable et GList sont des mécanismes distincts.
- Les « N/A » (forme courte) et « » (forme régionale) retenus ne se distinguent pas de l'absence d'un GetGlobal. Pour les paramètres, sélectionnez des valeurs valides autres que le marqueur d'absence, ou créez une clé de présence distincte. Vérifiez d'abord la chaîne, puis convertissez le nombre.
- [UO.GetGlobal](FR-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](FR-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](FR-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-getglobal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getglobal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetGlobal("manual.delay");
UO.Print("GetGlobal: " + Convert.ToString(result));
```

<a name="uo-getglobal-1-getglobal---1---script-direct"></a>
#### 1. GetGlobal - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Délai : manuel.delay - nom ; 350/600 - millisecondes. GetGlobal lit la ligne, IsNumeric la vérifie avant Val. UO.Wait met uniquement ce script en pause. L'exemple ne modifie pas la vitesse du réseau.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-getglobal-2-getglobal--2--fonction-de-script"></a>
#### 2. GetGlobal — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Mode : manuel et collecte - différentes étiquettes de zone ; mode - clé. La lecture de MANUAL/MODE trouve le manuel/le mode. Seul le mode masquage déclenche la compétence Dissimulation ; SetGlobal lui-même ne fait rien dans le jeu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getglobal-3-getglobal---3---classe-de-scénario"></a>
#### 3. GetGlobal - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ReadDelay(nom, repli) est affiché dans son intégralité : renvoie 350 ms de rechange pour les paramètres manquants, non numériques ou en dehors de la plage 50–5000. Le cycle est limité à trois tentatives d'attente, non infinies.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getglobal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getglobal-uogetglobalname--uogetglobalstring"></a>
#### `UO.GetGlobal(name)` — `UO.GetGlobal(String)`

**Paramètres:** `name` (String)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.State.Globals.GetGlobal`](FR-Runtime-Helpers-6#helper-61d113cb989c02d8).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetGlobal(string name)
        {
            lock (globalsLock)
                return globals.TryGetValue(name, out var value) ? value : "N/A";
        }
```

<a name="uo-getglobal-uogetglobalglobalregion-varname--uogetglobalanyany"></a>
#### `UO.GetGlobal(globalRegion, varName)` — `UO.GetGlobal(Any,Any)`

**Paramètres:** `globalRegion` (Any), `varName` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a666d9f923c5829a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getglobal":

                    return new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue)

                        ? globalValue : string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uo-getprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-getprofile) · [English](EN-UO-Topic-profiles-configuration#uo-getprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-getprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-getprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-getprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-getprofile)

<a name="uo-getprofile-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetProfile(object? serial);
```

Lit la description du caractère public que le serveur envoie pour la fenêtre Profil. Utile pour lire des notes ou rechercher du texte dans la description du personnage sélectionné. Ce ne sont pas des paramètres de profil de gestionnaire.

<a name="uo-getprofile-paramètres"></a>
### Paramètres

- `serial` — Character Serial : un nombre, une chaîne avec ID 0x... ou un sélecteur d'objet tel que "self" ou "lasttarget". Il ne s'agit pas d'un type de corps, d'un nom de fichier ou d'un profil de gestionnaire.

<a name="uo-getprofile-valeur-de-retour"></a>
### Valeur de retour

string — texte de la description principale, sans titre ni signature. Une description vide est légale ; un résultat vierge est également possible s'il n'y a pas de réponse dans les 3 secondes. Ce n'est pas true/false. Une demande est envoyée à chaque appel ; si la description est déjà enregistrée dans la session, elle est renvoyée immédiatement, incluant un brouillon de la fenêtre ouverte. Cela ne garantit pas une nouvelle réponse du serveur.

<a name="uo-getprofile-comportement"></a>
### Comportement

- La description et son brouillon appartiennent à la séance. La fermeture de la fenêtre de jeu les enregistre sans les publier, leur ouverture restaure la fenêtre Profil. La fermeture explicite de votre propre profil envoie le texte modifié une fois ; le texte de quelqu'un d'autre n'est pas envoyé. La nouvelle réponse du serveur remplace les anciennes données, la déconnexion de la connexion les efface. GetProfile ne modifie rien lui-même.

<a name="uo-getprofile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getprofile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- "self" - description de votre personnage ; pas la configuration du compte. Le texte reçu du serveur ou déjà enregistré dans la session est affiché.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2-condition-de-jeu---fonction-scénario"></a>
#### 2. Condition de jeu - fonction scénario

**Paramètres et déroulement de l’exécution :**

- Nécessite un lasttarget existant. FindText recherche le mot « Guérisseur » sensible à la casse dans le texte libre. S'il y a une correspondance, AddObject enregistre le serial sélectionné sous le nom healerNote. Il s'agit d'une note d'utilisateur et non d'un justificatif de profession NPC.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="uo-getprofile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La fonction entière HasPublicNote est donnée ci-dessous. Teste l'existence d'un objet et d'une sous-chaîne, renvoyant true/false. "Guilde" - texte de démonstration ; une réponse vide ne confirme pas l'absence d'un tel enregistrement sur le serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprofile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**Paramètres:** `serial` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](FR-Runtime-Helpers-B#helper-b2188aa159bbcf8f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](FR-Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uo-loadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-loadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-loadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-loadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-loadhotkeys)

<a name="uo-loadhotkeys-signatures-c"></a>
### Signatures C#

```csharp
void UO.LoadHotkeys();
```

Charge les macros et les raccourcis clavier enregistrés.

<a name="uo-loadhotkeys-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-loadhotkeys-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-loadhotkeys-comportement"></a>
### Comportement

- LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-loadhotkeys-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-loadhotkeys-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Charge les macros et les raccourcis clavier enregistrés.

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="uo-loadhotkeys-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-loadhotkeys-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](FR-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uo-profilename) · [Русский](RU-UO-Topic-profiles-configuration#uo-profilename) · [English](EN-UO-Topic-profiles-configuration#uo-profilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profilename) · [Français](FR-UO-Topic-profiles-configuration#uo-profilename) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profilename) · [Español](ES-UO-Topic-profiles-configuration#uo-profilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profilename) · [日本語](JA-UO-Topic-profiles-configuration#uo-profilename) · [한국어](KO-UO-Topic-profiles-configuration#uo-profilename)

<a name="uo-profilename-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ProfileName();
```

Lit le nom du profil actuel.

<a name="uo-profilename-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-profilename-valeur-de-retour"></a>
### Valeur de retour

string — texte du champ du pont.ProfileName; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion et ce n'est pas un ID numérique.

<a name="uo-profilename-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility renvoie bridge.ProfileName sans modifier le profil ou la sélection du serveur.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-profilename-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-profilename-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le nom du profil actuel.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility renvoie bridge.ProfileName sans modifier le profil ou la sélection du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profilename-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profilename-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-profilename-uoprofilename--uoprofilename"></a>
#### `UO.ProfileName()` — `UO.ProfileName()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f388616b2852ce1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](FR-Runtime-Helpers-A#helper-afe83dff6caaf76f): `bridge.ProfileName`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uo-profileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uo-profileshardname) · [English](EN-UO-Topic-profiles-configuration#uo-profileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profileshardname) · [Français](FR-UO-Topic-profiles-configuration#uo-profileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profileshardname) · [Español](ES-UO-Topic-profiles-configuration#uo-profileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uo-profileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uo-profileshardname)

<a name="uo-profileshardname-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ProfileShardName();
```

Lit le nom du fragment.

<a name="uo-profileshardname-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-profileshardname-valeur-de-retour"></a>
### Valeur de retour

string — texte du champ du pont.ShardName; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion et ce n'est pas un ID numérique.

<a name="uo-profileshardname-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier le profil ou la sélection du serveur.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-profileshardname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-profileshardname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le nom du fragment.

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier le profil ou la sélection du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profileshardname-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profileshardname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-profileshardname-uoprofileshardname--uoprofileshardname"></a>
#### `UO.ProfileShardName()` — `UO.ProfileShardName()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-af6cc269e52fb6a8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](FR-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uo-reqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-reqprofile) · [English](EN-UO-Topic-profiles-configuration#uo-reqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-reqprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-reqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-reqprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-reqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-reqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-reqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-reqprofile)

<a name="uo-reqprofile-signatures-c"></a>
### Signatures C#

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

Imprime le texte du profil connu du personnage.

<a name="uo-reqprofile-paramètres"></a>
### Paramètres

- `mobile` - Facultatif serial/alias. Sans argument - "lasttarget". Il ne s'agit pas d'un profil de paramètres locaux ClassicUO.

<a name="uo-reqprofile-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-reqprofile-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis jusqu'à 3 secondes vérifie CharacterPanels.Profile.CurrentText avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout, il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.
- Pour la valeur de string, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

<a name="uo-reqprofile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-reqprofile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime le texte du profil connu du personnage.

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis jusqu'à 3 secondes vérifie CharacterPanels.Profile.CurrentText avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout, il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Pour la valeur de string, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqprofile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](FR-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**Paramètres:** `mobile` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](FR-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uo-resetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-resetprofile) · [English](EN-UO-Topic-profiles-configuration#uo-resetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-resetprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-resetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-resetprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-resetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-resetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-resetprofile)

<a name="uo-resetprofile-signatures-c"></a>
### Signatures C#

```csharp
void UO.ResetProfile();
```

Réinitialise le profil actif aux valeurs par défaut.

<a name="uo-resetprofile-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-resetprofile-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-resetprofile-comportement"></a>
### Comportement

- ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif, une erreur s'affiche. Modifie les paramètres locaux, de sorte que les valeurs utilisateur enregistrées peuvent être perdues.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-resetprofile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-resetprofile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Réinitialise le profil actif aux valeurs par défaut.

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif, une erreur s'affiche. Modifie les paramètres locaux, de sorte que les valeurs utilisateur enregistrées peuvent être perdues.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resetprofile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-C#helper-c9cec2dc5efa45f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](FR-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uo-saveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uo-saveconfig) · [English](EN-UO-Topic-profiles-configuration#uo-saveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-saveconfig) · [Français](FR-UO-Topic-profiles-configuration#uo-saveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uo-saveconfig) · [Español](ES-UO-Topic-profiles-configuration#uo-saveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uo-saveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uo-saveconfig)

<a name="uo-saveconfig-signatures-c"></a>
### Signatures C#

```csharp
void UO.SaveConfig();
```

Enregistre le profil ClassicUO actuel.

<a name="uo-saveconfig-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-saveconfig-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-saveconfig-comportement"></a>
### Comportement

- SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-saveconfig-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-saveconfig-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre le profil ClassicUO actuel.

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-saveconfig-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](FR-Runtime-Helpers-D#helper-d550dc34614cab80).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](FR-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uo-savehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-savehotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-savehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-savehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-savehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-savehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-savehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-savehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-savehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-savehotkeys)

<a name="uo-savehotkeys-signatures-c"></a>
### Signatures C#

```csharp
void UO.SaveHotkeys();
```

Enregistre les macros et les raccourcis clavier.

<a name="uo-savehotkeys-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-savehotkeys-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-savehotkeys-comportement"></a>
### Comportement

- SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-savehotkeys-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-savehotkeys-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre les macros et les raccourcis clavier.

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-savehotkeys-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-3#helper-3a60414d2527c7fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](FR-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uo-set) · [Русский](RU-UO-Topic-profiles-configuration#uo-set) · [English](EN-UO-Topic-profiles-configuration#uo-set) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-set) · [Français](FR-UO-Topic-profiles-configuration#uo-set) · [Italiano](IT-UO-Topic-profiles-configuration#uo-set) · [Español](ES-UO-Topic-profiles-configuration#uo-set) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-set) · [日本語](JA-UO-Topic-profiles-configuration#uo-set) · [한국어](KO-UO-Topic-profiles-configuration#uo-set)

<a name="uo-set-signatures-c"></a>
### Signatures C#

```csharp
void UO.Set(object? name, object? value);
```

Modifie l'un des trois paramètres hérités.

<a name="uo-set-paramètres"></a>
### Paramètres

- `name` — Chaîne insensible à la casse : "finddistance", "grabdelay" ou "equipfordress". Le nom inconnu est ignoré en silence.
- `value` - int ou double/0x-text. Pour la forme chaîne TryStr2Int ; un texte incorrect devient 0, pas une erreur.

<a name="uo-set-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-set-comportement"></a>
### Comportement

- finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue l'état.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de paramètre universel pour les propriétés arbitraires.
- La valeur de chaîne est d'abord convertie TryStr2Int avec fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

<a name="uo-set-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-set-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie l'un des trois paramètres hérités.

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue l'état.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de paramètre universel pour les propriétés arbitraires.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="uo-set-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La valeur de chaîne est d'abord convertie TryStr2Int avec fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-set-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**Paramètres:** `name` (String), `value` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](FR-Runtime-Helpers-4#helper-4024f7cce074d2cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](FR-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](FR-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**Paramètres:** `name` (String), `value` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](FR-Runtime-Helpers-A#helper-ae035b8db8f18f06).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](FR-Runtime-Helpers-4#helper-4024f7cce074d2cc): `Set(name, valueInt)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uo-setdefault) · [Русский](RU-UO-Topic-profiles-configuration#uo-setdefault) · [English](EN-UO-Topic-profiles-configuration#uo-setdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setdefault) · [Français](FR-UO-Topic-profiles-configuration#uo-setdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setdefault) · [Español](ES-UO-Topic-profiles-configuration#uo-setdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault) · [日本語](JA-UO-Topic-profiles-configuration#uo-setdefault) · [한국어](KO-UO-Topic-profiles-configuration#uo-setdefault)

<a name="uo-setdefault-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetDefault(object? name, object? @object);
```

Enregistre l'alias nommé serial dans l'état d'exécution.

<a name="uo-setdefault-paramètres"></a>
### Paramètres

- `name` — Nommez l'alias sous forme de texte, la casse gère le dictionnaire d'objets.
- `object` — Série/alias via Arg/GetObject. Le nom et serial vont dans cet ordre.

<a name="uo-setdefault-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-setdefault-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Il n'y a pas de choix interactif ; l'existence de serial n'est pas vérifiée.
- Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres par défaut. Lors des appels suivants, l'alias est à nouveau résolu.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-setdefault-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setdefault-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre l'alias nommé serial dans l'état d'exécution.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Il n'y a pas de choix interactif ; l'existence de serial n'est pas vérifiée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="uo-setdefault-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres par défaut. Lors des appels suivants, l'alias est à nouveau résolu.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setdefault-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**Paramètres:** `name` (Any), `object` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-1d212f3bf5c64e7c).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](FR-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-seteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-seteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-seteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-seteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-seteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-seteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-seteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-seteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-seteasyuo)

<a name="uo-seteasyuo-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Écrit une valeur de chaîne dans le registre Windows EasyUO.

<a name="uo-seteasyuo-paramètres"></a>
### Paramètres

- `number` — Numéro de valeur int, formaté double sans préfixe *.
- `value` — Envoyez du texte via ToString ; enregistré comme transmis.

<a name="uo-seteasyuo-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-seteasyuo-comportement"></a>
### Comportement

- Sous Windows, ouvre/crée HKCU\Software\EasyUO avec autorisation d'écriture, SetValue(decimalNumber,value,RegistryValueKind.string). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.
- Il s'agit d'une entrée permanente externe dans le registre de l'utilisateur actuel, sans portée globale du runtime ni du jeu serial. Les erreurs d'accès au registre ne sont pas masquées par cette fonction.

<a name="uo-seteasyuo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-seteasyuo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Écrit une valeur de chaîne dans le registre Windows EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Sous Windows, ouvre/crée HKCU\Software\EasyUO avec autorisation d'écriture, SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="uo-seteasyuo-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'une entrée permanente externe dans le registre de l'utilisateur actuel, sans portée globale du runtime ni du jeu serial. Les erreurs d'accès au registre ne sont pas masquées par cette fonction.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-seteasyuo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**Paramètres:** `number` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](FR-Runtime-Helpers-A#helper-a3c6ad4e4efe6b33).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](FR-Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

[Українська](UO-Topic-profiles-configuration#uo-setglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-setglobal) · [English](EN-UO-Topic-profiles-configuration#uo-setglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-setglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-setglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-setglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-setglobal)

<a name="uo-setglobal-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

Écrit un paramètre de script nommé pour une lecture ultérieure via UO.GetGlobal. Une entrée répétée remplace la valeur de la même clé.

<a name="uo-setglobal-paramètres"></a>
### Paramètres

- `name` — Nom sous forme courte. La casse est importante : "Loot" et "loot" sont des clés différentes. Ce n'est pas un chemin de fichier.
- `globalRegion` - GlobalRegion - étiquette de zone personnalisée, VarName - nom à l'intérieur ; les deux sont convertis en chaînes. Sous cette forme, le cas des deux parties n’a pas d’importance. Les étiquettes 0 et 1 sont valides, mais n'activent PAS le partage entre profils et ne sélectionnent PAS le stockage sur le serveur. N'utilisez pas le délimiteur de contrôle U+001F dans ces noms.
- `varName` - GlobalRegion - étiquette de zone personnalisée, VarName - nom à l'intérieur ; les deux sont convertis en chaînes. Sous cette forme, le cas des deux parties n’a pas d’importance. Les étiquettes 0 et 1 sont valides, mais n'activent PAS le partage entre profils et ne sélectionnent PAS le stockage sur le serveur. N'utilisez pas le délimiteur de contrôle U+001F dans ces noms.

<a name="uo-setglobal-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne distincte, sans attribuer le résultat et sans comparer avec true.

<a name="uo-setglobal-comportement"></a>
### Comportement

- Le formulaire court et le formulaire de région sont deux magasins indépendants dans l’état d’exécution actuel. SetGlobal("x", value) n'écrit pas dans GetGlobal(0, "x"). L'instantané inclut les deux magasins, mais l'appel lui-même ne sauvegarde pas le fichier : l'écriture sur le disque est effectuée par le mécanisme de sauvegarde du profil. L'autre profil ne reçoit pas automatiquement ces valeurs. La déclaration globale var/variable et GList sont des mécanismes distincts.
- Les « N/A » (forme courte) et « » (forme régionale) retenus ne se distinguent pas de l'absence d'un GetGlobal. Pour les paramètres, sélectionnez des valeurs valides autres que le marqueur d'absence, ou créez une clé de présence distincte. Vérifiez d'abord la chaîne, puis convertissez le nombre.
- [UO.GetGlobal](FR-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](FR-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](FR-UO-Topic-profiles-configuration#uo-glistget)
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-setglobal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setglobal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetGlobal");
UO.SetGlobal("manual.delay", 350);
```

<a name="uo-setglobal-1-setglobal---1---script-direct"></a>
#### 1. SetGlobal - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Délai : manuel.delay - nom ; 350/600 - millisecondes. GetGlobal lit la ligne, IsNumeric la vérifie avant Val. UO.Wait met uniquement ce script en pause. L'exemple ne modifie pas la vitesse du réseau.

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-setglobal-2-setglobal--2--fonction-de-script"></a>
#### 2. SetGlobal — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Mode : manuel et collecte - différentes étiquettes de zone ; mode - clé. La lecture de MANUAL/MODE trouve le manuel/le mode. Seul le mode masquage déclenche la compétence Dissimulation ; SetGlobal lui-même ne fait rien dans le jeu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setglobal-3-setglobal---3---classe-de-scénario"></a>
#### 3. SetGlobal - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ReadDelay(nom, repli) est affiché dans son intégralité : renvoie 350 ms de rechange pour les paramètres manquants, non numériques ou en dehors de la plage 50–5000. Le cycle est limité à trois tentatives d'attente, non infinies.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setglobal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringdecimal"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Decimal)`

**Paramètres:** `name` (String), `value` (Decimal/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](FR-Runtime-Helpers-9#helper-98cdec48a161e9fc).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](FR-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, double value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringinteger"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Integer)`

**Paramètres:** `name` (String), `value` (Decimal/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](FR-Runtime-Helpers-8#helper-8e4e8203568b126e).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](FR-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, int value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringstring"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,String)`

**Paramètres:** `name` (String), `value` (Decimal/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](FR-Runtime-Helpers-E#helper-e96b85587a5d39f9).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)
        {
            lock (globalsLock)
                globals[name] = value;
        }
```

<a name="uo-setglobal-uosetglobalglobalregion-varname-varvalue--uosetglobalanyanyany"></a>
#### `UO.SetGlobal(globalRegion, varName, varValue)` — `UO.SetGlobal(Any,Any,Any)`

**Paramètres:** `globalRegion` (Any), `varName` (Any), `varValue` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-fdb48d3c8e2796ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setglobal":

                    state.GlobalVariables[Text(0) + "\u001F" + Text(1)] = Text(2);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uo-setmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-setmulpath) · [English](EN-UO-Topic-profiles-configuration#uo-setmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setmulpath) · [Français](FR-UO-Topic-profiles-configuration#uo-setmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setmulpath) · [Español](ES-UO-Topic-profiles-configuration#uo-setmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-setmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-setmulpath)

<a name="uo-setmulpath-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetMulPath(object? pathValue);
```

Enregistre la chaîne de chemin mulPath au moment de l'exécution.

<a name="uo-setmulpath-paramètres"></a>
### Paramètres

- `pathValue` — Envoyez du texte via ToString ; enregistré comme transmis.

<a name="uo-setmulpath-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-setmulpath-comportement"></a>
### Comportement

- Attribue mulPath = ToString ou la chaîne vide. Le fichier ne s'ouvre pas, les données cartographiques ne sont pas rechargées et la disponibilité du chemin n'est pas vérifiée par cette fonction.
- Il s'agit du stockage de compatibilité du runtime actuel. Il n'y a aucun consommateur dans le projet privé mulPath/showZ ; le changement ne recharge pas les ressources et ne modifie pas l'affichage de la hauteur.

<a name="uo-setmulpath-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setmulpath-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre la chaîne de chemin mulPath au moment de l'exécution.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Attribue mulPath = ToString ou la chaîne vide. Le fichier ne s'ouvre pas, les données cartographiques ne sont pas rechargées et la disponibilité du chemin n'est pas vérifiée par cette fonction.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="uo-setmulpath-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit du stockage de compatibilité du runtime actuel. Il n'y a aucun consommateur dans le projet privé mulPath/showZ ; le changement ne recharge pas les ressources et ne modifie pas l'affichage de la hauteur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setmulpath-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**Paramètres:** `pathValue` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](FR-Runtime-Helpers-4#helper-4dc7a96757270342).
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
