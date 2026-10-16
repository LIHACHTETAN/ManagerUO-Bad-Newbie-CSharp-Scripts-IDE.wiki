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
int UO.ApiNameExists(object? name);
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
return  RunScenario();
 object? RunScenario()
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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apinameexists-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**Paramètres:** `name` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](FR-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](FR-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.ApiParameterExists(object? name);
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
return  RunScenario();
 object? RunScenario()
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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apiparameterexists-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**Paramètres:** `name` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](FR-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](FR-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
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
return  RunScenario();
 object? RunScenario()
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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apisignatureexists-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**Paramètres:** `name` (String), `argumentCount` (Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](FR-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](FR-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](FR-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientinfo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](FR-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](FR-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](FR-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-signatures-c"></a>
### Signatures C#

```csharp
void UO.Dump();
void UO.Dump(object? @object);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**Paramètres:** `object` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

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
return  RunScenario();
 object? RunScenario()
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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extendedinfo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](FR-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](FR-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](FR-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](FR-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetInfo(object? arg);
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
return  RunScenario();
 object? RunScenario()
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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getinfo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getinfo-uogetinfoarg--uogetinfostring"></a>
#### `UO.GetInfo(arg)` — `UO.GetInfo(String)`

**Paramètres:** `arg` (String)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetInfo`](FR-Runtime-Helpers-F#helper-f4bc12154782bfdc).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](FR-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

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
return  RunScenario();
 object? RunScenario()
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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-help-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-help-uohelp--uohelp"></a>
#### `UO.Help()` — `UO.Help()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-F#helper-f515f9c3254e6c2f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-info"></a>
## UO.Info

## Signatures C#

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x, object? y);
string UO.Info(object? type, object? x, object? y, object? z);
```

### Comportement et résultat

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

Info inspecte un objet ou personnage ; InfoTile le terrain et les statiques ; InfoGump une fenêtre serveur ; InfoGumps toutes les fenêtres serveur actives. Sans argument, Info et InfoTile proposent une cible graphique. Sans fenêtre, indiquez serial ou coordonnées ; le texte sans argument est une invitation à cibler.

### Paramètres

- `serial` — Numéro de série ou alias enregistré.
- `type` — ID graphique ; -1 accepte tout type à cette position.
- `x` — Coordonnée X du monde.
- `y` — Coordonnée Y du monde.
- `z` — Altitude Z ; la forme courte utilise 0.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

### Commandes de discussion

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

### Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

### Appels internes

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-info-signatures-c"></a>
<a name="uo-info-paramètres"></a>
<a name="uo-info-valeur-de-retour"></a>
<a name="uo-info-comportement"></a>
<a name="uo-info-scripts-c-autonomes"></a>
<a name="uo-info-exemple-simple"></a>
<a name="uo-info-1-informations-vous-concernant-à-partir-du-script---script-direct"></a>
<a name="uo-info-2-vérifier-lobjet-nommé---fonction-de-script"></a>
<a name="uo-info-3-la-dernière-cible-et-type-de-lecture-distinct-est-la-classe-de-script"></a>
<a name="uo-info-implémentation-de-la-commande"></a>
<a name="uo-info-uoinfo--uoinfo"></a>
<a name="uo-info-uoinfoobject--uoinfoany"></a>

---

<a name="uo-infocolor"></a>
## UO.InfoColor

## Signatures C#

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

### Comportement et résultat

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

Info inspecte un objet ou personnage ; InfoTile le terrain et les statiques ; InfoGump une fenêtre serveur ; InfoGumps toutes les fenêtres serveur actives. Sans argument, Info et InfoTile proposent une cible graphique. Sans fenêtre, indiquez serial ou coordonnées ; le texte sans argument est une invitation à cibler.

### Paramètres

- `serial` — Numéro de série ou alias enregistré.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

### Commandes de discussion

```text
#infocolor 0x40001234
```

### Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

### Appels internes

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infocolor-signatures-c"></a>
<a name="uo-infocolor-paramètres"></a>
<a name="uo-infocolor-valeur-de-retour"></a>
<a name="uo-infocolor-comportement"></a>
<a name="uo-infocolor-scripts-c-autonomes"></a>
<a name="uo-infocolor-exemple-simple"></a>
<a name="uo-infocolor-1-appel-direct---script-direct"></a>
<a name="uo-infocolor-2-option-explicite---fonction-de-script"></a>
<a name="uo-infocolor-3-fonction-dassistance-complète---classe-de-script"></a>
<a name="uo-infocolor-implémentation-de-la-commande"></a>
<a name="uo-infocolor-uoinfocolor--uoinfocolor"></a>
<a name="uo-infocolor-uoinfocolorobject--uoinfocolorany"></a>

---

<a name="uo-infogump"></a>
## UO.InfoGump

## Signatures C#

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

### Comportement et résultat

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

InfoGump() et InfoGump last / Info Gump Last Gump lisent la dernière fenêtre serveur active. Un ID sélectionne une fenêtre précise. L’inspecteur ne remplace pas le dernier gump serveur. InfoGumps retourne la liste et l’affiche si le rendu est attaché.

### Paramètres

- `gump` — ID ou index de fenêtre serveur ; -1 choisit la dernière active.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

### Commandes de discussion

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

### Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

### Appels internes

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogump-signatures-c"></a>
<a name="uo-infogump-paramètres"></a>
<a name="uo-infogump-valeur-de-retour"></a>
<a name="uo-infogump-comportement"></a>
<a name="uo-infogump-scripts-c-autonomes"></a>
<a name="uo-infogump-exemple-simple"></a>
<a name="uo-infogump-1-ouvrir-linspecteur---script-direct"></a>
<a name="uo-infogump-2-explorer-un-id-spécifique---fonction-de-script"></a>
<a name="uo-infogump-3-afficher-la-liste-puis-une-fenêtre-spécifique---classe-de-script"></a>
<a name="uo-infogump-implémentation-de-la-commande"></a>
<a name="uo-infogump-uoinfogump--uoinfogump"></a>
<a name="uo-infogump-uoinfogumpgump--uoinfogumpany"></a>

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

## Signatures C#

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

### Comportement et résultat

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

InfoGump() et InfoGump last / Info Gump Last Gump lisent la dernière fenêtre serveur active. Un ID sélectionne une fenêtre précise. L’inspecteur ne remplace pas le dernier gump serveur. InfoGumps retourne la liste et l’affiche si le rendu est attaché.

### Paramètres

- `gump` — ID ou index de fenêtre serveur ; -1 choisit la dernière active.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

### Commandes de discussion

```text
#infogumps
```

### Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

### Appels internes

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogumps-signatures-c"></a>
<a name="uo-infogumps-paramètres"></a>
<a name="uo-infogumps-valeur-de-retour"></a>
<a name="uo-infogumps-comportement"></a>
<a name="uo-infogumps-scripts-c-autonomes"></a>
<a name="uo-infogumps-exemple-simple"></a>
<a name="uo-infogumps-1-ouvrir-linspecteur---script-direct"></a>
<a name="uo-infogumps-2-explorer-un-id-spécifique---fonction-de-script"></a>
<a name="uo-infogumps-3-afficher-la-liste-puis-une-fenêtre-spécifique---classe-de-script"></a>
<a name="uo-infogumps-implémentation-de-la-commande"></a>
<a name="uo-infogumps-uoinfogumps--uoinfogumps"></a>
<a name="uo-infogumps-uoinfogumpsgump--uoinfogumpsany"></a>

---

<a name="uo-infotile"></a>
## UO.InfoTile

## Signatures C#

```csharp
string UO.InfoTile();
string UO.InfoTile(object? x);
string UO.InfoTile(object? x, object? y);
string UO.InfoTile(object? x, object? y, object? map);
string UO.InfoTile(object? type, object? x, object? y, object? z);
string UO.InfoTile(object? type, object? x, object? y, object? z, object? map);
```

### Comportement et résultat

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

Info inspecte un objet ou personnage ; InfoTile le terrain et les statiques ; InfoGump une fenêtre serveur ; InfoGumps toutes les fenêtres serveur actives. Sans argument, Info et InfoTile proposent une cible graphique. Sans fenêtre, indiquez serial ou coordonnées ; le texte sans argument est une invitation à cibler.

### Paramètres

- `map` — Numéro de carte ; sinon carte actuelle.
- `type` — ID graphique ; -1 accepte tout type à cette position.
- `x` — Coordonnée X du monde.
- `y` — Coordonnée Y du monde.
- `z` — Altitude Z ; la forme courte utilise 0.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

### Commandes de discussion

```text
#infotile
#info tile xy 1450 1690
#infotile 1450 1690 0
#infotile type 0x0EED 1450 1690 0 0
```

### Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
UO.Print(UO.InfoTile(1450, 1690));
```

### 2

```csharp
string report = UO.InfoTile(1450, 1690, 0);
UO.Print(report);
```

### 3

```csharp
UO.Print(UO.InfoTile(0x0EED, 1450, 1690, 0, 0));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoTile(1450, 1690));
    }
}
```

### Appels internes

```text
CSharpGameApi.InfoTile
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoTile
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infotile-signatures-c"></a>
<a name="uo-infotile-paramètres"></a>
<a name="uo-infotile-valeur-de-retour"></a>
<a name="uo-infotile-comportement"></a>
<a name="uo-infotile-scripts-c-autonomes"></a>
<a name="uo-infotile-exemple-simple"></a>
<a name="uo-infotile-1-le-sol-sous-le-personnage---script-direct"></a>
<a name="uo-infotile-2-une-cellule-donnée-est-une-fonction-de-script"></a>
<a name="uo-infotile-3-cellule-voisine-le-long-de-x---classe-de-scénario"></a>
<a name="uo-infotile-implémentation-de-la-commande"></a>
<a name="uo-infotile-uoinfotile--uoinfotile"></a>
<a name="uo-infotile-uoinfotilex--uoinfotileany"></a>
<a name="uo-infotile-uoinfotilex-y--uoinfotileanyany"></a>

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
return  RunScenario();
 object? RunScenario()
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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-version-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](FR-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](FR-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
