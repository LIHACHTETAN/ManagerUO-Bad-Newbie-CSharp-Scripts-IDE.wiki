[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostic et introspection

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Inspection des objets, tuiles et gommes, vérification des noms, paramètres et signatures API. La présence d'une signature ne confirme pas la possibilité d'une action de jeu dans l'état actuel.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Help | [UO.Help](FR-UO-Topic-diagnostics-introspection#uo-help) |
| Dump | [UO.Dump](FR-UO-Topic-diagnostics-introspection#uo-dump) |
| Info | [UO.Info](FR-UO-Topic-diagnostics-introspection#uo-info) |
| InfoTile | [UO.InfoTile](FR-UO-Topic-diagnostics-introspection#uo-infotile) |
| InfoGump | [UO.InfoGump](FR-UO-Topic-diagnostics-introspection#uo-infogump) |
| API Name Exists | [UO.ApiNameExists](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) |
| API Signature Exists | [UO.ApiSignatureExists](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) |
| API Parameter Exists | [UO.ApiParameterExists](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) |
| Version | [UO.Version](FR-UO-Topic-diagnostics-introspection#uo-version) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Inspection

[UO.Help](FR-UO-Topic-diagnostics-introspection#uo-help) · [UO.Dump](FR-UO-Topic-diagnostics-introspection#uo-dump) · [UO.Info](FR-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](FR-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.GetInfo](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [UO.ExtendedInfo](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [UO.InfoTile](FR-UO-Topic-diagnostics-introspection#uo-infotile) · [UO.InfoGump](FR-UO-Topic-diagnostics-introspection#uo-infogump) · [UO.InfoGumps](FR-UO-Topic-diagnostics-introspection#uo-infogumps) · [UO.ApiNameExists](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) · [UO.ApiParameterExists](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [UO.ApiSignatureExists](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [UO.Version](FR-UO-Topic-diagnostics-introspection#uo-version) · [UO.ClientInfo](FR-UO-Topic-diagnostics-introspection#uo-clientinfo)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.InfoGump

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-diagnostics-introspection#uo-infogump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-diagnostics-introspection#uo-apinameexists)

```csharp
return UO.ApiNameExists("UO.GetType");
```

## Référence complète des commandes

---

<a name="uo-apinameexists"></a>
## UO.ApiNameExists

[Українська](UO-Topic-diagnostics-introspection#uo-apinameexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apinameexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apinameexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

<a name="uo-apinameexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.ApiNameExists(object? arg0);
```

Vérifie l'enregistrement du nom de la fonction native appelée.

<a name="uo-apinameexists-paramètres"></a>
### Paramètres

- `name` - Obligatoire string : Le nom exact enregistré, pas l'expression appelante. Les espaces de cas et de bord ne sont pas importants ; UO. n’est pas ajouté automatiquement. Un nom vide ou inconnu donne 0. Les procédures utilisateurs ne sont pas prises en compte.

<a name="uo-apinameexists-valeur-de-retour"></a>
### Valeur de retour

`int` : `1` signifie que le nom est enregistré, `0` qu’il ne l’est pas. En C#, utilisez `result != 0` ou `result == 0`. Comparer `int` à `true` ou `false` est invalide. L’enregistrement ne confirme aucune action du serveur.

<a name="uo-apinameexists-comportement"></a>
### Comportement

<a name="uo-apinameexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-apinameexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="uo-apinameexists-1-uoapinameexists---1---script-direct"></a>
#### 1. UO.ApiNameExists - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier exemple teste le nom du jeu avec un UO explicite. et renvoie 1. Le nom exact testé et le nombre d'arguments lorsqu'il est requis sont visibles dans l'appel.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="uo-apinameexists-2-uoapinameexists--2--fonction-de-script"></a>
#### 2. UO.ApiNameExists — 2 — fonction de script

Seul l’enregistrement des noms natifs est vérifié. `Convert.ToInt32` est une méthode .NET, pas une entrée de l’API UO ; `ApiNameExists` renvoie donc `0`. La méthode reste disponible en C# normal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="uo-apinameexists-3-uoapinameexists---3---classe-de-scénario"></a>
#### 3. UO.ApiNameExists - 3 - classe de scénario

Chaque résultat numérique est comparé à `0` ; `&&` combine ensuite deux valeurs `bool`. Pour ces noms, le résultat est `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.ApiParameterExists(object? arg0);
```

Vérifie si une valeur d'exécution ou un objet nommé est enregistré.

<a name="uo-apiparameterexists-paramètres"></a>
### Paramètres

- `name` - Obligatoire string : Le nom exact enregistré, pas l'expression appelante. Les espaces de cas et de bord ne sont pas importants ; UO. n’est pas ajouté automatiquement. Un nom vide ou inconnu donne 0. Les procédures utilisateurs ne sont pas prises en compte.

<a name="uo-apiparameterexists-valeur-de-retour"></a>
### Valeur de retour

`int` : `1` signifie que le nom est enregistré, `0` qu’il ne l’est pas. En C#, utilisez `result != 0` ou `result == 0`. Comparer `int` à `true` ou `false` est invalide. L’enregistrement ne confirme aucune action du serveur.

<a name="uo-apiparameterexists-comportement"></a>
### Comportement

<a name="uo-apiparameterexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-apiparameterexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="uo-apiparameterexists-1-uoapiparameterexists---1---script-direct"></a>
#### 1. UO.ApiParameterExists - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier exemple teste le nom du jeu avec un UO explicite. et renvoie 1. Le nom exact testé et le nombre d'arguments lorsqu'il est requis sont visibles dans l'appel.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="uo-apiparameterexists-2-uoapiparameterexists--2--fonction-de-script"></a>
#### 2. UO.ApiParameterExists — 2 — fonction de script

Le sélecteur enregistré `backpack` est vérifié et renvoie `1`. Cela ne vérifie ni les paramètres des méthodes C# ni l’existence d’un sac à dos dans le monde du jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="uo-apiparameterexists-3-uoapiparameterexists---3---classe-de-scénario"></a>
#### 3. UO.ApiParameterExists - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Le troisième exemple contient une fonction d'assistance complète. Il compare la forme courte supprimée ou l'arité non prise en charge avec la forme disponible. Les paramètres nom, premier, deuxième et nombre de passes/comptes restent inchangés. Le résultat est 0 pour les contrôles d'appel et 0:1 pour les contrôles de valeur.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.ApiSignatureExists(object? arg0, object? arg1);
```

Teste l'enregistrement d'un nom avec le nombre d'arguments donné.

<a name="uo-apisignatureexists-paramètres"></a>
### Paramètres

- `name` - Obligatoire string : Le nom exact enregistré, pas l'expression appelante. Les espaces de cas et de bord ne sont pas importants ; UO. n’est pas ajouté automatiquement. Un nom vide ou inconnu donne 0. Les procédures utilisateurs ne sont pas prises en compte.
- `argumentCount` — Obligatoire int : le nombre total d'arguments de position, y compris les arguments facultatifs explicitement transmis. Une quantité négative ou non prise en charge donne 0. Les types des arguments eux-mêmes ne sont pas vérifiés.

<a name="uo-apisignatureexists-valeur-de-retour"></a>
### Valeur de retour

`int` : `1` signifie que le nom est enregistré, `0` qu’il ne l’est pas. En C#, utilisez `result != 0` ou `result == 0`. Comparer `int` à `true` ou `false` est invalide. L’enregistrement ne confirme aucune action du serveur.

<a name="uo-apisignatureexists-comportement"></a>
### Comportement

<a name="uo-apisignatureexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-apisignatureexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="uo-apisignatureexists-1-uoapisignatureexists---1---script-direct"></a>
#### 1. UO.ApiSignatureExists - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier exemple teste le nom du jeu avec un UO explicite. et renvoie 1. Le nom exact testé et le nombre d'arguments lorsqu'il est requis sont visibles dans l'appel.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="uo-apisignatureexists-2-uoapisignatureexists--2--fonction-de-script"></a>
#### 2. UO.ApiSignatureExists — 2 — fonction de script

Les formes de `UO.FindType` avec un et zéro argument sont vérifiées. Le résultat est la chaîne `"1:0"` ; la forme sans argument n’est pas enregistrée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="uo-apisignatureexists-3-uoapisignatureexists---3---classe-de-scénario"></a>
#### 3. UO.ApiSignatureExists - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Le troisième exemple contient une fonction d'assistance complète. Il compare la forme courte supprimée ou l'arité non prise en charge avec la forme disponible. Les paramètres nom, premier, deuxième et nombre de passes/comptes restent inchangés. Le résultat est 0 pour les contrôles d'appel et 0:1 pour les contrôles de valeur.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

---

<a name="uo-clientinfo"></a>
## UO.ClientInfo

[Українська](UO-Topic-diagnostics-introspection#uo-clientinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-clientinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-clientinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-clientinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

<a name="uo-clientinfo-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ClientInfo();
```

Lit de brèves informations sur le client en cours d’exécution.

<a name="uo-clientinfo-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clientinfo-valeur-de-retour"></a>
### Valeur de retour

Tableau de trois string : [0] - nom du produit, [1] - version du client en cours d'exécution, [2] - répertoire client. Les indices commencent par 0. Ce n'est pas la chaîne JSON, ni un dictionnaire.

<a name="uo-clientinfo-comportement"></a>
### Comportement

- Les données sont lues à partir de RuntimeProductName, RuntimeProductVersion et ClientPath. La commande ne change rien et n'envoie rien au serveur.
- Utilisez ArrayLength avant l'indexation dans une fonction d'assistance générale. Ne confondez pas les informations du client avec les statistiques du personnage ou la version du serveur.
- Lit les informations sur le client ClassicUO actuel.

<a name="uo-clientinfo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientinfo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clientinfo-1-lire-les-trois-champs---script-direct"></a>
#### 1. Lire les trois champs - script direct

**Paramètres et déroulement de l’exécution :**

- 0 - produit, 1 - version, 2 - catalogue. La valeur de la version est prise au démarrage ; dans l'exemple, il n'est pas corrigé.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="uo-clientinfo-2-boucle-à-travers-le-tableau---fonction-de-script"></a>
#### 2. Boucle à travers le tableau - fonction de script

**Paramètres et déroulement de l’exécution :**

- ArrayLength renvoie le nombre de champs. Le dernier index valide est égal à la longueur moins 1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientinfo-3-fonction-complète-de-récupération-de-signature-client---classe-de-script"></a>
#### 3. Fonction complète de récupération de signature client - Classe de script

**Paramètres et déroulement de l’exécution :**

- ClientCaption renvoie une chaîne de titre et de version. Le tableau d'origine n'est pas modifié.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-signatures-c"></a>
### Signatures C#

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Imprime un instantané de diagnostic d'un objet connu du client.

<a name="uo-dump-paramètres"></a>
### Paramètres

- `object` - Facultatif serial/lien. Sans argument, bridge.LastTarget est utilisé.

<a name="uo-dump-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-dump-comportement"></a>
### Comportement

- Le message contient serial sous la forme 0xXXXXXXX, nom, graphic/type, hue et X/Y/Z. Les champs sont lus à partir du modèle local ; un objet manquant donne un nom vide et des champs nuls. La commande ne demande pas les dernières propriétés du serveur.

<a name="uo-dump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="uo-dump-1-instantané-de-la-dernière-cible---script-direct"></a>
#### 1. Instantané de la dernière cible - script direct

**Paramètres et déroulement de l’exécution :**

- Un argument manquant signifie LastTarget.

```csharp
UO.Dump();
```

<a name="uo-dump-2-self-shot---fonction-script"></a>
#### 2. Self-shot - fonction script

**Paramètres et déroulement de l’exécution :**

- Tous les champs sont spécifiques à votre propre personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

<a name="uo-dump-3-instantané-de-lobjet-inspecté---classe-de-script"></a>
#### 3. Instantané de l'objet inspecté - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le test Exists sépare un modèle manquant d'un objet avec zéro champ.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-extendedinfo"></a>
## UO.ExtendedInfo

[Українська](UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

<a name="uo-extendedinfo-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ExtendedInfo();
```

Renvoie quatre champs de la configuration actuelle de la connexion client.

<a name="uo-extendedinfo-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-extendedinfo-valeur-de-retour"></a>
### Valeur de retour

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="uo-extendedinfo-comportement"></a>
### Comportement

- L'ordre des champs est fixe. ClientPath et CurrentProfilePath sont des chemins clients. GameServerAddress et GameServerPort lisent les paramètres globaux.GlobalSettings.IP/Port : Il s'agit de l'adresse configurée, sans vérifier la session réelle du peer manager. La liste ne contient pas de mot de passe et ne demande aucune information au serveur. Des valeurs vides sont possibles avant de sélectionner un profil/une connexion.

<a name="uo-extendedinfo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-extendedinfo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extendedinfo-1-champs-de-sortie---script-direct"></a>
#### 1. Champs de sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Le tableau contient des types mixtes, donc Convert.ToString est utilisé.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-extendedinfo-2-imprimer-ladresse-et-le-port---fonction-script"></a>
#### 2. Imprimer l'adresse et le port - fonction script

**Paramètres et déroulement de l’exécution :**

- Les indices 2 et 3 sont l'adresse et le port.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="uo-extendedinfo-3-lire-le-chemin-du-profil---classe-de-script"></a>
#### 3. Lire le chemin du profil - Classe de script

**Paramètres et déroulement de l’exécution :**

- Index 1 — CurrentProfilePath, pas ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetInfo(object? arg0);
```

Renvoie le nom du caractère uniquement pour le sélecteur de caractère exact.

<a name="uo-getinfo-paramètres"></a>
### Paramètres

- `arg` - string. La valeur exacte sensible à la casse des appels de caractères GetName("self"); toute autre valeur n'est pas reconnue.

<a name="uo-getinfo-valeur-de-retour"></a>
### Valeur de retour

string — le nom de votre personnage pour le caractère ; chaîne littérale UNKNOWN pour tous les autres arguments. S'il n'y a aucun caractère, le nom peut être vide.

<a name="uo-getinfo-comportement"></a>
### Comportement

- La comparaison StringComparison.Ordinal est sensible à la casse. Seul le sélecteur de caractères est pris en charge. La commande n'effectue pas de requêtes réseau : elle lit le nom à partir du modèle de caractère local. La fenêtre FillInfoWindow est contrôlée séparément.

<a name="uo-getinfo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getinfo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="uo-getinfo-1-nom-du-personnage---script-direct"></a>
#### 1. Nom du personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Le caractère littéral exact se lit self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="uo-getinfo-2-autre-cas---fonction-de-script"></a>
#### 2. Autre cas - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le caractère ne correspond pas et renvoie UNKNOWN.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="uo-getinfo-3-sélecteur-inconnu---classe-de-script"></a>
#### 3. Sélecteur inconnu - classe de script

**Paramètres et déroulement de l’exécution :**

- Le profil n’est pas pris en charge par cette implémentation.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

---

<a name="uo-help"></a>
## UO.Help

[Українська](UO-Topic-diagnostics-introspection#uo-help) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-help) · [English](EN-UO-Topic-diagnostics-introspection#uo-help) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-help) · [Français](FR-UO-Topic-diagnostics-introspection#uo-help) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-help) · [Español](ES-UO-Topic-diagnostics-introspection#uo-help) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-help) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-help) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-help)

<a name="uo-help-signatures-c"></a>
### Signatures C#

```csharp
void UO.Help();
```

<a name="uo-help-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-help-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-help-comportement"></a>
### Comportement

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-help-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-help-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="uo-help-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Affiche un indice local sur C# IDE.

```csharp
UO.Help();
```

<a name="uo-help-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias affiche une ligne sur UO.*, le préfixe de discussion configuré et Options > C# IDE > Manuel via SystemMessage. Aucune demande d'aide n'est envoyée au serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="uo-help-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

---

<a name="uo-info"></a>
## UO.Info

[Українська](UO-Topic-diagnostics-introspection#uo-info) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-info) · [English](EN-UO-Topic-diagnostics-introspection#uo-info) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-info) · [Français](FR-UO-Topic-diagnostics-introspection#uo-info) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-info) · [Español](ES-UO-Topic-diagnostics-introspection#uo-info) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-info) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-info) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-info)

<a name="uo-info-signatures-c"></a>
### Signatures C#

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Affiche des informations sur l'élément ou le personnage chargé : serial, graphic/type, couleur, coordonnées et propriétés de l'objet.

<a name="uo-info-paramètres"></a>
### Paramètres

- `object` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir. Sous forme sans argument, la procédure normale utilise lasttarget ; La commande interactive vous invite à sélectionner un objet avec la souris.

<a name="uo-info-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

<a name="uo-info-comportement"></a>
### Comportement

- Le type d'objet détermine des champs supplémentaires : l'élément a Conteneur, Couche, Montant ; le personnage a HP/Mana/Stamina, une notoriété et d'autres états. Un objet inaccessible donne un message, pas des informations sur un autre objet.
- Info fait référence aux objets ; InfoGump/InfoGumps - vers les fenêtres du serveur, InfoTile - vers la terre/statique.

<a name="uo-info-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-info-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Info");
UO.Info();
```

<a name="uo-info-1-informations-vous-concernant-à-partir-du-script---script-direct"></a>
#### 1. Informations vous concernant à partir du script - script direct

**Paramètres et déroulement de l’exécution :**

- object=self - propre personnage.
- Le texte est publié dans le journal. Info n'a pas de chaîne de retour.

```csharp
UO.Info("self");
```

<a name="uo-info-2-vérifier-lobjet-nommé---fonction-de-script"></a>
#### 2. Vérifier l'objet nommé - Fonction de script

**Paramètres et déroulement de l’exécution :**

- le coffre doit être spécifié via AddObject ; C'est serial de la poitrine.
- Exists empêche de demander des informations sur un objet manquant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-info-3-la-dernière-cible-et-type-de-lecture-distinct-est-la-classe-de-script"></a>
#### 3. La dernière cible et type de lecture distinct est la classe de script

**Paramètres et déroulement de l’exécution :**

- Info() dans cette procédure sélectionne lasttarget.
- GetGraphic renvoie séparément le numérique graphic/type. Info lui-même ne renvoie rien.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infocolor"></a>
## UO.InfoColor

[Українська](UO-Topic-diagnostics-introspection#uo-infocolor) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infocolor) · [English](EN-UO-Topic-diagnostics-introspection#uo-infocolor) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infocolor) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infocolor) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infocolor) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infocolor) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infocolor) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infocolor) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infocolor)

<a name="uo-infocolor-signatures-c"></a>
### Signatures C#

```csharp
void UO.InfoColor();
void UO.InfoColor(object? arg0);
```

Imprime l'objet hue connu.

<a name="uo-infocolor-paramètres"></a>
### Paramètres

- `object` - Facultatif serial/alias. Sans argument - bridge.LastTarget, pas self.

<a name="uo-infocolor-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-infocolor-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur int utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.
- La couleur locale est lisible ; l'objet inconnu donne la valeur GetColor selon les règles du pont (généralement 0). Un hue nul en soi ne prouve pas l'absence d'objet.

<a name="uo-infocolor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-infocolor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.InfoColor");
UO.InfoColor();
```

<a name="uo-infocolor-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime l'objet hue connu.

```csharp
UO.InfoColor();
```

<a name="uo-infocolor-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur int utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoColor("self");
    return null;
}
```

<a name="uo-infocolor-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La couleur locale est lisible ; l'objet inconnu donne la valeur GetColor selon les règles du pont (généralement 0). Un hue nul en soi ne prouve pas l'absence d'objet.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.InfoColor("lasttarget");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogump"></a>
## UO.InfoGump

[Українська](UO-Topic-diagnostics-introspection#uo-infogump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogump) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogump)

<a name="uo-infogump-signatures-c"></a>
### Signatures C#

```csharp
void UO.InfoGump();
void UO.InfoGump(object? arg0);
```

Ouvre un inspecteur de texte détaillé du serveur Gump.

<a name="uo-infogump-paramètres"></a>
### Paramètres

- `gump` - Sélecteur de fenêtre en option. int ou chaîne numérique : recherche d'abord une correspondance exacte GumpID/serial, puis l'index avec 0. -1 est le gump sélectionné par ce script, et s'il n'y est pas, le dernier de la liste courante. Les autres int négatifs conservent le bit 32 ID. Il s'agit d'un sélecteur, par opposition au strict GumpIndex dans NumGump*.

<a name="uo-infogump-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien. Le résultat ne doit pas être interprété comme une confirmation du serveur ou de bool.

<a name="uo-infogump-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- L'inspecteur affiche serial/GumpID, la position, les dimensions, les pages, les boutons et leur ButtonID, les commutateurs, les champs de saisie et l'arborescence de contrôle. Le texte peut être sélectionné et copié.
- InfoGump sans arguments utilise la fenêtre sélectionnée/dernière. InfoGumps sans arguments affiche le tableau des indices et ID de toutes les fenêtres. L'argument des deux commandes ouvre un inspecteur détaillé d'une fenêtre.
- L'ouverture de l'inspecteur détaillé permet de sélectionner la gump examinée pour SendGumpSelect(buttonId). S'il n'y a pas de fenêtre, un message s'affiche ; cela ne renvoie pas bool.

<a name="uo-infogump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-infogump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.InfoGump");
UO.InfoGump();
```

<a name="uo-infogump-1-ouvrir-linspecteur---script-direct"></a>
#### 1. Ouvrir l'inspecteur - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments : InfoGump affiche la fenêtre sélectionnée/dernière, InfoGumps affiche la liste des fenêtres.

```csharp
UO.InfoGump();
```

<a name="uo-infogump-2-explorer-un-id-spécifique---fonction-de-script"></a>
#### 2. Explorer un ID spécifique - fonction de script

**Paramètres et déroulement de l’exécution :**

- 0x87654321 est un exemple de ID avec le bit le plus significatif. Elle est comparée exactement et n'est pas remplacée par la dernière fenêtre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGump(0x87654321);
    return null;
}
```

<a name="uo-infogump-3-afficher-la-liste-puis-une-fenêtre-spécifique---classe-de-script"></a>
#### 3. Afficher la liste, puis une fenêtre spécifique - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier appel affiche la liste. Ensuite, le GumpID de la première fenêtre est lu et l'inspecteur détaillé est ouvert ; si ID sont identiques, la première correspondance sera sélectionnée.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

[Українська](UO-Topic-diagnostics-introspection#uo-infogumps) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogumps) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogumps) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogumps) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogumps) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogumps) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogumps) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogumps) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogumps) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogumps)

<a name="uo-infogumps-signatures-c"></a>
### Signatures C#

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Sans argument, ouvre une liste de Gumps de serveur actifs ; avec un argument - un inspecteur détaillé du gump sélectionné.

<a name="uo-infogumps-paramètres"></a>
### Paramètres

- `gump` - Sélecteur de fenêtre en option. int ou chaîne numérique : recherche d'abord une correspondance exacte GumpID/serial, puis l'index avec 0. -1 est le gump sélectionné par ce script, et s'il n'y est pas, le dernier de la liste courante. Les autres int négatifs conservent le bit 32 ID. Il s'agit d'un sélecteur, par opposition au strict GumpIndex dans NumGump*.

<a name="uo-infogumps-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien. Le résultat ne doit pas être interprété comme une confirmation du serveur ou de bool.

<a name="uo-infogumps-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- L'inspecteur affiche serial/GumpID, la position, les dimensions, les pages, les boutons et leur ButtonID, les commutateurs, les champs de saisie et l'arborescence de contrôle. Le texte peut être sélectionné et copié.
- InfoGump sans arguments utilise la fenêtre sélectionnée/dernière. InfoGumps sans arguments affiche le tableau des indices et ID de toutes les fenêtres. L'argument des deux commandes ouvre un inspecteur détaillé d'une fenêtre.
- L'ouverture de l'inspecteur détaillé permet de sélectionner la gump examinée pour SendGumpSelect(buttonId). S'il n'y a pas de fenêtre, un message s'affiche ; cela ne renvoie pas bool.

<a name="uo-infogumps-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-infogumps-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.InfoGumps");
UO.InfoGumps();
```

<a name="uo-infogumps-1-ouvrir-linspecteur---script-direct"></a>
#### 1. Ouvrir l'inspecteur - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments : InfoGump affiche la fenêtre sélectionnée/dernière, InfoGumps affiche la liste des fenêtres.

```csharp
UO.InfoGumps();
```

<a name="uo-infogumps-2-explorer-un-id-spécifique---fonction-de-script"></a>
#### 2. Explorer un ID spécifique - fonction de script

**Paramètres et déroulement de l’exécution :**

- 0x87654321 est un exemple de ID avec le bit le plus significatif. Elle est comparée exactement et n'est pas remplacée par la dernière fenêtre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

<a name="uo-infogumps-3-afficher-la-liste-puis-une-fenêtre-spécifique---classe-de-script"></a>
#### 3. Afficher la liste, puis une fenêtre spécifique - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier appel affiche la liste. Ensuite, le GumpID de la première fenêtre est lu et l'inspecteur détaillé est ouvert ; si ID sont identiques, la première correspondance sera sélectionnée.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infotile"></a>
## UO.InfoTile

[Українська](UO-Topic-diagnostics-introspection#uo-infotile) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infotile) · [English](EN-UO-Topic-diagnostics-introspection#uo-infotile) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infotile) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infotile) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infotile) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infotile) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infotile) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infotile) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infotile)

<a name="uo-infotile-signatures-c"></a>
### Signatures C#

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Affiche des informations sur l'objet terrestre/statique de la carte actuelle.

<a name="uo-infotile-paramètres"></a>
### Paramètres

- `x` — Coordonnée mondiale X. Sous forme à un argument, Y est extrait du caractère.
- `y` — Coordonnée mondiale Y. Deux arguments spécifient X/Y ; Cette commande n'a pas de paramètres Z ou map.

<a name="uo-infotile-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

<a name="uo-infotile-comportement"></a>
### Comportement

- Une commande interactive sans arguments ouvre la portée de ground/static ; La sélection d'élément ou de personnage est rejetée. La vignette sélectionnée est affichée dans la fenêtre et le journal.
- Un script normal sans argument lit le X/Y du personnage sans portée. Les formes de coordonnées recherchent spécifiquement le Land de la cellule spécifiée : elles ne sélectionnent pas de calque Z statique.
- En mode commande, le terrain trouvé est également affiché dans la fenêtre. Dans un script normal, les informations sont consignées dans le journal. Pour lire des enregistrements statiques dans un tableau, utilisez GetStaticTileData/GetWorldCell.
- La carte doit être chargée. S'il n'y a pas de terrain, aucun objet n'est retourné - un message s'affiche.

<a name="uo-infotile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-infotile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.InfoTile");
UO.InfoTile();
```

<a name="uo-infotile-1-le-sol-sous-le-personnage---script-direct"></a>
#### 1. Le sol sous le personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; dans la procédure, X/Y est extrait du personnage.
- Il s'agit d'une sortie d'informations, pas d'un numéro de tableau ou de couche.

```csharp
UO.InfoTile();
```

<a name="uo-infotile-2-une-cellule-donnée-est-une-fonction-de-script"></a>
#### 2. Une cellule donnée est une fonction de script

**Paramètres et déroulement de l’exécution :**

- x=1445, y=1690 — cellule de la carte actuelle.
- La commande décrit le sol de cette cellule ; pour un objet statique, vous avez besoin d'une sélection interactive ou de API lire statique.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

<a name="uo-infotile-3-cellule-voisine-le-long-de-x---classe-de-scénario"></a>
#### 3. Cellule voisine le long de X - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Seul x est transmis ; Y reste la coordonnée du personnage.
- La hauteur et la carte ne sont pas spécifiées comme arguments.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```

---

<a name="uo-version"></a>
## UO.Version

[Українська](UO-Topic-diagnostics-introspection#uo-version) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-version) · [English](EN-UO-Topic-diagnostics-introspection#uo-version) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-version) · [Français](FR-UO-Topic-diagnostics-introspection#uo-version) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-version) · [Español](ES-UO-Topic-diagnostics-introspection#uo-version) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-version) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-version) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-version)

<a name="uo-version-signatures-c"></a>
### Signatures C#

```csharp
void UO.Version();
```

Imprime le nom et la version d'exécution du produit.

<a name="uo-version-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-version-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-version-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias sort bridge.RuntimeProductName et bridge.RuntimeProductVersion via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-version-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-version-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="uo-version-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime le nom et la version d'exécution du produit.

```csharp
UO.Version();
```

<a name="uo-version-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias sort bridge.RuntimeProductName et bridge.RuntimeProductVersion via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="uo-version-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```
