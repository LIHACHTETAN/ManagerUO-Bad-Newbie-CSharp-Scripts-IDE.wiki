[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Localisation

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Récupération du texte cliloc localisé et des informations de codage. Les noms de commandes API ne sont pas traduits lors du changement de langue.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Cliloc | [UO.GetCliloc](FR-UO-Topic-localization#uo-getcliloc) |
| Cliloc by ID | [UO.GetClilocByID](FR-UO-Topic-localization#uo-getclilocbyid) |
| Codepage | [UO.GetUserCodepage](FR-UO-Topic-localization#uo-getusercodepage) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Localisation

[UO.GetCliloc](FR-UO-Topic-localization#uo-getcliloc) · [UO.GetClilocByID](FR-UO-Topic-localization#uo-getclilocbyid) · [UO.GetUserCodepage](FR-UO-Topic-localization#uo-getusercodepage)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetCliloc

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-localization#uo-getcliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-localization#uo-getclilocbyid)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

## Référence complète des commandes

---

<a name="uo-getcliloc"></a>
## UO.GetCliloc

[Українська](UO-Topic-localization#uo-getcliloc) · [Русский](RU-UO-Topic-localization#uo-getcliloc) · [English](EN-UO-Topic-localization#uo-getcliloc) · [Deutsch](DE-UO-Topic-localization#uo-getcliloc) · [Français](FR-UO-Topic-localization#uo-getcliloc) · [Italiano](IT-UO-Topic-localization#uo-getcliloc) · [Español](ES-UO-Topic-localization#uo-getcliloc) · [繁體中文](ZH-TW-UO-Topic-localization#uo-getcliloc) · [日本語](JA-UO-Topic-localization#uo-getcliloc) · [한국어](KO-UO-Topic-localization#uo-getcliloc)

<a name="uo-getcliloc-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetCliloc(object? arg0);
```

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.

<a name="uo-getcliloc-paramètres"></a>
### Paramètres

- `ObjID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

---

<a name="uo-getclilocbyid"></a>
## UO.GetClilocByID

[Українська](UO-Topic-localization#uo-getclilocbyid) · [Русский](RU-UO-Topic-localization#uo-getclilocbyid) · [English](EN-UO-Topic-localization#uo-getclilocbyid) · [Deutsch](DE-UO-Topic-localization#uo-getclilocbyid) · [Français](FR-UO-Topic-localization#uo-getclilocbyid) · [Italiano](IT-UO-Topic-localization#uo-getclilocbyid) · [Español](ES-UO-Topic-localization#uo-getclilocbyid) · [繁體中文](ZH-TW-UO-Topic-localization#uo-getclilocbyid) · [日本語](JA-UO-Topic-localization#uo-getclilocbyid) · [한국어](KO-UO-Topic-localization#uo-getclilocbyid)

<a name="uo-getclilocbyid-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.

<a name="uo-getclilocbyid-paramètres"></a>
### Paramètres

- `ClilocID` - Obligatoire int - ID d'un message localisé, pas serial d'un objet et non graphic. Par exemple, le numéro de la ligne[0] du résultat GetTooltipRec.
- `Params` — Tableau obligatoire<string> de substitutions dans l'ordre ~1_...~, ~2_...~. Une valeur scalaire est autorisée : elle devient un tableau d'une chaîne. Pour un modèle sans paramètres, vous pouvez passer une chaîne vide. L'élément #number fait référence à un autre cliloc. Les éléments sont convertis en chaînes ; Il est préférable de passer des chaînes explicitement.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-getusercodepage"></a>
## UO.GetUserCodepage

[Українська](UO-Topic-localization#uo-getusercodepage) · [Русский](RU-UO-Topic-localization#uo-getusercodepage) · [English](EN-UO-Topic-localization#uo-getusercodepage) · [Deutsch](DE-UO-Topic-localization#uo-getusercodepage) · [Français](FR-UO-Topic-localization#uo-getusercodepage) · [Italiano](IT-UO-Topic-localization#uo-getusercodepage) · [Español](ES-UO-Topic-localization#uo-getusercodepage) · [繁體中文](ZH-TW-UO-Topic-localization#uo-getusercodepage) · [日本語](JA-UO-Topic-localization#uo-getusercodepage) · [한국어](KO-UO-Topic-localization#uo-getusercodepage)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
