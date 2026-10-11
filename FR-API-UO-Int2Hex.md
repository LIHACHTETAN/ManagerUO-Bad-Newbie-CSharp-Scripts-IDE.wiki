[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.Int2Hex(object? arg0);
```

Formate int sous forme de chaîne hexadécimale serial.

## Paramètres

- `value` - int ou texte numérique/hexadécimal ; double est tronqué à zéro avec un contrôle de débordement. L'alias de l'objet est introuvable.

## Valeur de retour

string "0xXXXXXXX" : huit chiffres hexadécimaux, tous 32 bits int. Une valeur négative est représentée en complément à deux.

## Comportement

- NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.
- Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée par UO.Exists séparément.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Formate int sous forme de chaîne hexadécimale serial.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée par UO.Exists séparément.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
