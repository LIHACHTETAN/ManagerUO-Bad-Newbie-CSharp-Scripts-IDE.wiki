[Українська](API-UO-GumpObject) · [Русский](RU-API-UO-GumpObject) · [English](EN-API-UO-GumpObject) · [Deutsch](DE-API-UO-GumpObject) · [Français](FR-API-UO-GumpObject) · [Italiano](IT-API-UO-GumpObject) · [Español](ES-API-UO-GumpObject) · [繁體中文](ZH-TW-API-UO-GumpObject) · [日本語](JA-API-UO-GumpObject) · [한국어](KO-API-UO-GumpObject)

# UO.GumpObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.GumpObject(object? arg0);
```

Sélectionne un serveur Gump existant pour les appels ultérieurs.

## Paramètres

- `id` - int : correspond d'abord à LocalSerial ou ServerSerial, puis indexe zéro dans la liste de Gumps actuelle. Ce ne sont pas des boutons ID.
- `gumpId` - int : correspond d'abord à LocalSerial ou ServerSerial, puis indexe zéro dans la liste de Gumps actuelle. Ce ne sont pas des boutons ID.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.
- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Sélectionne un serveur Gump existant pour les appels ultérieurs.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
