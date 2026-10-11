[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.Inj2EUO(object? arg0);
```

Encode le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

## Paramètres

- `serialValue` — Numéro jusqu'à NumberConversions.ToInt, puis uint non signé avec les bits conservés. Pour un alias, obtenez d'abord GetSerial/Hex2Int.

## Valeur de retour

string sont les chiffres de base habituels 26 avec A=0..Z=25. Zéro donne "A". Ce n'est pas un hexadécimal ou un nom d'objet.

## Comportement

- L'algorithme insère la lettre A + valeur % 26 à gauche et divise uint par 26 à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.
- EUO2Inj effectue la conversion inverse en chaîne hexadécimale. L'encodage ne crée pas d'objet et ne le demande pas au client.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Encode le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'algorithme insère la lettre A + valeur % 26 à gauche et divise uint par 26 à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- EUO2Inj effectue la conversion inverse en chaîne hexadécimale. L'encodage ne crée pas d'objet et ne le demande pas au client.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```
