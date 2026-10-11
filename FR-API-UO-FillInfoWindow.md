[Українська](API-UO-FillInfoWindow) · [Русский](RU-API-UO-FillInfoWindow) · [English](EN-API-UO-FillInfoWindow) · [Deutsch](DE-API-UO-FillInfoWindow) · [Français](FR-API-UO-FillInfoWindow) · [Italiano](IT-API-UO-FillInfoWindow) · [Español](ES-API-UO-FillInfoWindow) · [繁體中文](ZH-TW-API-UO-FillInfoWindow) · [日本語](JA-API-UO-FillInfoWindow) · [한국어](KO-API-UO-FillInfoWindow)

# UO.FillInfoWindow

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.FillInfoWindow(object? arg0);
```

Ajoute une ligne à une fenêtre de texte et l'affiche.

## Paramètres

- `S` — Texte de ligne ; la valeur est convertie en string.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Les lignes précédemment accumulées sont conservées jusqu'à la limite MaxTextWindowLines.
- TextPrint ajoute une ligne et affiche YokoTextWindowGump lui-même ; TextOpen sécurise l'état ouvert. Lorsque le tampon déborde, les lignes les plus anciennes sont supprimées. Il s'agit d'une fenêtre de texte séparée, pas d'un serveur ni de UO.GetInfo.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Show line - direct script

**Paramètres et déroulement de l’exécution :**

- Le texte est envoyé à la fenêtre de texte du client.

```csharp
UO.FillInfoWindow("Status ready");
```

### 2. Texte de la variable - fonction de script

**Paramètres et déroulement de l’exécution :**

- La chaîne est formée à partir du courant local HP.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

### 3. Deux lignes consécutives - classe de script

**Paramètres et déroulement de l’exécution :**

- La deuxième commande ajoute la seconde après la première.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```
