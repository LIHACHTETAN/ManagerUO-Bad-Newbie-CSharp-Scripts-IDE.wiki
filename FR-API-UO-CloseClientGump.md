[Українська](API-UO-CloseClientGump) · [Русский](RU-API-UO-CloseClientGump) · [English](EN-API-UO-CloseClientGump) · [Deutsch](DE-API-UO-CloseClientGump) · [Français](FR-API-UO-CloseClientGump) · [Italiano](IT-API-UO-CloseClientGump) · [Español](ES-API-UO-CloseClientGump) · [繁體中文](ZH-TW-API-UO-CloseClientGump) · [日本語](JA-API-UO-CloseClientGump) · [한국어](KO-API-UO-CloseClientGump)

# UO.CloseClientGump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.CloseClientGump(object? arg0);
```

Supprime les gumps du serveur local dont le ServerSerial correspond au ID transmis.

## Paramètres

- `ID` - int/numérique ID gump par rapport à ServerSerial. Ce n'est pas un index de liste, ni un serial local.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Parcourt ServerGumpsUnsafe, crée un instantané de toutes les correspondances et appelle Dispose. N'envoie pas le bouton 0 ou le résultat du formulaire au serveur. S'il n'y a pas de correspondance, rien ne change.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Fermez le premier Gump par ID - script direct

**Paramètres et déroulement de l’exécution :**

- GetGumpID fournit le serveur ID ; CloseClientGump supprime les fenêtres locales correspondantes.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. ID de variable - fonction de script

**Paramètres et déroulement de l’exécution :**

- Spécifiez ID du serveur Gump souhaité ; aucune correspondance n’est acceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

### 3. Reclose - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après le premier Dispose, la deuxième fermeture ne trouve généralement plus la fenêtre.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
