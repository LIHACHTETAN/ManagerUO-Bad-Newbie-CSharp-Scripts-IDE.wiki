[Українська](API-UO-EUO2Type) · [Русский](RU-API-UO-EUO2Type) · [English](EN-API-UO-EUO2Type) · [Deutsch](DE-API-UO-EUO2Type) · [Français](FR-API-UO-EUO2Type) · [Italiano](IT-API-UO-EUO2Type) · [Español](ES-API-UO-EUO2Type) · [繁體中文](ZH-TW-API-UO-EUO2Type) · [日本語](JA-API-UO-EUO2Type) · [한국어](KO-API-UO-EUO2Type)

# UO.EUO2Type

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.EUO2Type(object? arg0);
```

Décode la notation littérale EasyUO en base 26 avec A=0.

## Paramètres

- `EUO` — Chaîne/valeur EasyUO. Les lettres sont converties en majuscules ; les caractères autres que des lettres sont ignorés.

## Valeur de retour

int — la valeur numérique 32-bit résultante ; ce n'est pas une chaîne hexadécimale.

## Comportement

- Calcule séquentiellement valeur=valeur*26+(lettre-A). L'accumulateur uint fonctionne sans contrôle, donc le débordement s'enroule autour des bits 32. La chaîne vide et la chaîne sans lettres donnent 0. Ne cherche aucun objet dans le monde.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Valeur d'une seule lettre - écriture directe

**Paramètres et déroulement de l’exécution :**

- B code le nombre 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

### 2. Caractères autres que des lettres - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le cas n’est pas important ; Le trait d'union et le point d'exclamation sont ignorés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Entrée nulle - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un code zéro ; le résultat n'indique pas l'objet trouvé.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
