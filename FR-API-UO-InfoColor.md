[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.InfoColor();
void UO.InfoColor(object? arg0);
```

Imprime l'objet hue connu.

## Paramètres

- `object` - Facultatif serial/alias. Sans argument - bridge.LastTarget, pas self.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur int utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.
- La couleur locale est lisible ; l'objet inconnu donne la valeur GetColor selon les règles du pont (généralement 0). Un hue nul en soi ne prouve pas l'absence d'objet.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime l'objet hue connu.

```csharp
UO.InfoColor();
```

### 2. Option explicite - fonction de script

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

### 3. Fonction d'assistance complète - Classe de script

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
