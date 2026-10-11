[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

Recherche le premier nombre double/hex signé dans la chaîne, en commençant à la position.

## Paramètres

- `textValue` — Texte via ToString. Recherche la première correspondance de l'expression régulière [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, position zéro UTF-16. Limité à 0..text.Length ; pas d'index de 1.

## Valeur de retour

int est le premier nombre de bits 32 reconnu. Il n'y a pas de correspondance ou le numéro ne correspond pas - 0 ; un vrai zéro donne aussi 0.

## Comportement

- Regex.Match est appliqué à Substring (start). Si la première correspondance ne parvient pas à convertir TryStr2Int, les nombres suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.
- Un début négatif devient 0, un début au-delà de la fin de la ligne devient text.Length et le résultat est 0. La ligne originale ne change pas.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche le premier nombre double/hex signé dans la chaîne, en commençant à la position.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Regex.Match est appliqué à Substring (start). Si la première correspondance ne parvient pas à convertir TryStr2Int, les nombres suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un début négatif devient 0, un début au-delà de la fin de la ligne devient text.Length et le résultat est 0. La ligne originale ne change pas.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
