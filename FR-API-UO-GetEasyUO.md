[Українська](API-UO-GetEasyUO) · [Русский](RU-API-UO-GetEasyUO) · [English](EN-API-UO-GetEasyUO) · [Deutsch](DE-API-UO-GetEasyUO) · [Français](FR-API-UO-GetEasyUO) · [Italiano](IT-API-UO-GetEasyUO) · [Español](ES-API-UO-GetEasyUO) · [繁體中文](ZH-TW-API-UO-GetEasyUO) · [日本語](JA-API-UO-GetEasyUO) · [한국어](KO-API-UO-GetEasyUO)

# UO.GetEasyUO

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetEasyUO(object? arg0);
```

Lit une chaîne du registre Windows de l'utilisateur EasyUO.

## Paramètres

- `number` - int/valeur convertie par NumberConversions.ToInt. Forme la valeur de registre du nom décimal.

## Valeur de retour

string — valeur HKCU\Software\EasyUO\<numéro> ; s'il n'est pas présent, le nom *<numéro> est coché. Si la clé/valeur est manquante ou en dehors de Windows, une chaîne vide est renvoyée.

## Comportement

- La lecture ne crée pas de clé et n'accède pas au monde du jeu. L'interface de registre héritée est différente de GetGlobal. Une erreur d'accès au registre système peut se propager ; il n'y a pas de prise séparée dans le pont.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire l'entrée 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Le nom est lu d'abord 1, puis *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

### 2. Rechercher un résultat vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Une chaîne vide ne peut contenir aucune valeur ou un texte vide stocké.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Numéro enregistré - classe de script

**Paramètres et déroulement de l’exécution :**

- Le numéro définit la valeur de registre, pas le serial de l'objet.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```
