[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Localisation

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Récupération du texte cliloc localisé et des informations de codage. Les noms de commandes API ne sont pas traduits lors du changement de langue.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Cliloc | [UO.GetCliloc](FR-UO-Topic-localization#uogetcliloc-1) |
| Cliloc by ID | [UO.GetClilocByID](FR-UO-Topic-localization#uogetclilocbyid-1) |
| Codepage | [UO.GetUserCodepage](FR-UO-Topic-localization#uogetusercodepage) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Localisation

[UO.GetCliloc](FR-UO-Topic-localization#uogetcliloc-1) · [UO.GetClilocByID](FR-UO-Topic-localization#uogetclilocbyid-1) · [UO.GetUserCodepage](FR-UO-Topic-localization#uogetusercodepage)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetCliloc

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-localization#uogetcliloc-1)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-localization#uogetclilocbyid-1)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

## Référence complète des commandes

---

<a name="uo-getcliloc"></a>
## UO.GetCliloc

[Українська](UO-Topic-localization#uogetcliloc-1) · [Русский](RU-UO-Topic-localization#uogetcliloc-1) · [English](EN-UO-Topic-localization#uogetcliloc-1) · [Deutsch](DE-UO-Topic-localization#uogetcliloc-1) · [Français](FR-UO-Topic-localization#uogetcliloc-1) · [Italiano](IT-UO-Topic-localization#uogetcliloc-1) · [Español](ES-UO-Topic-localization#uogetcliloc-1) · [繁體中文](ZH-TW-UO-Topic-localization#uogetcliloc-1) · [日本語](JA-UO-Topic-localization#uogetcliloc-1) · [한국어](KO-UO-Topic-localization#uogetcliloc-1)

<a name="uo-getcliloc-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetCliloc(object? objID);
```

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.

<a name="uo-getcliloc-paramètres"></a>
### Paramètres

- `objID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

<a name="uo-getcliloc-valeur-de-retour"></a>
### Valeur de retour

string — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Chaîne vide si ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; le cliloc numérique ID et les paramètres sont renvoyés par GetTooltipRec.

<a name="uo-getcliloc-comportement"></a>
### Comportement

- Si l'entrée existe déjà dans OPL, son texte est renvoyé immédiatement. S'il n'y a pas d'entrée, une demande de propriété est envoyée et une réponse est attendue jusqu'à 200 ms avec une vérification toutes les 10 ms. Une pause ne garantit pas une réponse.
- Nous avons besoin d'un objet accessible et d'une prise en charge des propriétés par le serveur. Un résultat vide n'est pas une preuve de l'absence de l'objet : utilisez Exists seul.
- Le texte peut contenir du balisage du serveur. N'analysez pas les propriétés numériques par position de ligne ; utilisez GetTooltipRec pour cela.

<a name="uo-getcliloc-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getcliloc-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetCliloc("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcliloc-1-propriétés-dun-objet-dans-un-sac-à-dos---script-direct"></a>
#### 1. Propriétés d'un objet dans un sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- FindType : or 0x0EED, n'importe quel hue=-1, contenu direct backpack. ObjID=élément - trouvé serial.
- Le résultat du getter est le texte, pas la quantité d'or. Pour la quantité, utilisez FindCount(article).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-2-gérer-aucune-réponse---fonction-de-script"></a>
#### 2. Gérer aucune réponse - Fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=lasttarget doit pointer vers l'objet souhaité.
- Une chaîne vide est traitée séparément ; Il n’est pas nécessaire de répéter automatiquement la demande dans une boucle sans fin.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetCliloc("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-3-enregistrer-le-texte-jusquà-la-prochaine-action---classe-de-script"></a>
#### 3. Enregistrer le texte jusqu'à la prochaine action - classe de script

**Paramètres et déroulement de l’exécution :**

- id et save sont des variables distinctes : le ID unique de l'objet et un instantané de son texte.
- enregistré ne changera pas automatiquement si les propriétés sur le serveur changent ultérieurement.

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
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcliloc-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getcliloc-uogetclilocobjid--uogetclilocany"></a>
#### `UO.GetCliloc(objID)` — `UO.GetCliloc(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-c73e33b424a5fa35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](FR-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getclilocbyid"></a>
## UO.GetClilocByID

[Українська](UO-Topic-localization#uogetclilocbyid-1) · [Русский](RU-UO-Topic-localization#uogetclilocbyid-1) · [English](EN-UO-Topic-localization#uogetclilocbyid-1) · [Deutsch](DE-UO-Topic-localization#uogetclilocbyid-1) · [Français](FR-UO-Topic-localization#uogetclilocbyid-1) · [Italiano](IT-UO-Topic-localization#uogetclilocbyid-1) · [Español](ES-UO-Topic-localization#uogetclilocbyid-1) · [繁體中文](ZH-TW-UO-Topic-localization#uogetclilocbyid-1) · [日本語](JA-UO-Topic-localization#uogetclilocbyid-1) · [한국어](KO-UO-Topic-localization#uogetclilocbyid-1)

<a name="uo-getclilocbyid-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetClilocByID(object? clilocID, object? @params);
```

Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.

<a name="uo-getclilocbyid-paramètres"></a>
### Paramètres

- `clilocID` - Obligatoire int - ID d'un message localisé, pas serial d'un objet et non graphic. Par exemple, le numéro de la ligne[0] du résultat GetTooltipRec.
- `params` — Tableau obligatoire<string> de substitutions dans l'ordre ~1_...~, ~2_...~. Une valeur scalaire est autorisée : elle devient un tableau d'une chaîne. Pour un modèle sans paramètres, vous pouvez passer une chaîne vide. L'élément #number fait référence à un autre cliloc. Les éléments sont convertis en chaînes ; Il est préférable de passer des chaînes explicitement.

<a name="uo-getclilocbyid-valeur-de-retour"></a>
### Valeur de retour

string — modèle traduit avec des substitutions de Params. S'il n'y a pas de chargeur cliloc, une chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de diagnostic MegaCliloc : manquant avec ce numéro et les paramètres substitués. Ne renvoie pas le cliloc ID ni un signe de réussite.

<a name="uo-getclilocbyid-comportement"></a>
### Comportement

- Pour les propriétés de l'objet, d'abord GetTooltipRec(ObjID) : le numéro de message et l'objet sont différents ID. Pour le texte prêt à l'emploi de toutes les propriétés, utilisez GetTooltip(ObjID).

<a name="uo-getclilocbyid-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getclilocbyid-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetClilocByID(1042971, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getclilocbyid-1-modèle-sans-caractères-génériques---script-direct"></a>
#### 1. Modèle sans caractères génériques - script direct

**Paramètres et déroulement de l’exécution :**

- ClilocID=1042971 — numéro d'exemple ; remplacez par ce dont vous avez besoin. Params est une chaîne vide transmise sous forme d'une seule valeur vide.
- Pour un modèle sans marqueurs génériques, un paramètre vide ne modifie pas le texte. Si le modèle attend des données, transmettez un tableau comme dans l'exemple suivant.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

<a name="uo-getclilocbyid-2-passer-deux-valeurs---fonction-de-script"></a>
#### 2. Passer deux valeurs - fonction de script

**Paramètres et déroulement de l’exécution :**

- ClilocID=1042971 est un exemple de modèle. args[0] et args[1] occupent les positions des premier et deuxième paramètres.
- La déclaration de variable d'index[1] crée deux éléments : 0 à 1. Utilisez le modèle ID, qui attend des paramètres correspondants.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

<a name="uo-getclilocbyid-3-traduire-le-premier-bien-immobilier---classe-de-script"></a>
#### 3. Traduire le premier bien immobilier - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier argument est les propriétés clilocID ; le second est son tableau prêt à l'emploi de Params.
- La présence d'au moins un enregistrement est vérifiée. Tous les paramètres sont reçus du serveur et transmis avec leur ID.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getclilocbyid-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getclilocbyid-uogetclilocbyidclilocid-params--uogetclilocbyidanyany"></a>
#### `UO.GetClilocByID(clilocID, params)` — `UO.GetClilocByID(Any,Any)`

**Paramètres:** `clilocID` (Any), `params` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-95f80075846420fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](FR-Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](FR-Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getusercodepage"></a>
## UO.GetUserCodepage

[Українська](UO-Topic-localization#uogetusercodepage) · [Русский](RU-UO-Topic-localization#uogetusercodepage) · [English](EN-UO-Topic-localization#uogetusercodepage) · [Deutsch](DE-UO-Topic-localization#uogetusercodepage) · [Français](FR-UO-Topic-localization#uogetusercodepage) · [Italiano](IT-UO-Topic-localization#uogetusercodepage) · [Español](ES-UO-Topic-localization#uogetusercodepage) · [繁體中文](ZH-TW-UO-Topic-localization#uogetusercodepage) · [日本語](JA-UO-Topic-localization#uogetusercodepage) · [한국어](KO-UO-Topic-localization#uogetusercodepage)

<a name="uo-getusercodepage-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetUserCodepage();
```

Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.

<a name="uo-getusercodepage-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getusercodepage-valeur-de-retour"></a>
### Valeur de retour

int — Encoding.Default.CodePage du processus actuel. Il s'agit du codage .NET, et non du codage vocal sélectionné UO.

<a name="uo-getusercodepage-comportement"></a>
### Comportement

- Renvoie Encoding.Default.CodePage sans lire les paramètres de profil. La valeur dépend de l'environnement .NET ; il ne peut pas être considéré comme garanti Windows ANSI.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-getusercodepage-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getusercodepage-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="uo-getusercodepage-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="uo-getusercodepage-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Renvoie Encoding.Default.CodePage sans lire les paramètres de profil. La valeur dépend de l'environnement .NET ; il ne peut pas être considéré comme garanti Windows ANSI.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getusercodepage-3-fonction-dassistance-complète---classe-de-script"></a>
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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getusercodepage-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
#### `UO.GetUserCodepage()` — `UO.GetUserCodepage()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`](FR-Runtime-Helpers-5#helper-5ad8f0934b2d1581).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
