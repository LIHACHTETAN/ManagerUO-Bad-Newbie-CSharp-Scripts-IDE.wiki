[Українська](API-UO-FillNewWindow) · [Русский](RU-API-UO-FillNewWindow) · [English](EN-API-UO-FillNewWindow) · [Deutsch](DE-API-UO-FillNewWindow) · [Français](FR-API-UO-FillNewWindow) · [Italiano](IT-API-UO-FillNewWindow) · [Español](ES-API-UO-FillNewWindow) · [繁體中文](ZH-TW-API-UO-FillNewWindow) · [日本語](JA-API-UO-FillNewWindow) · [한국어](KO-API-UO-FillNewWindow)

# UO.FillNewWindow

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.FillNewWindow(object? arg0);
```

Efface la fenêtre de texte, ajoute une ligne et l'affiche.

## Paramètres

- `S` — Texte de ligne ; la valeur est convertie en string.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Avant TextPrint, TextClear est exécuté ; les lignes précédemment accumulées sont supprimées.
- TextPrint ajoute une ligne et affiche YokoTextWindowGump lui-même ; TextOpen sécurise l'état ouvert. Lorsque le tampon déborde, les lignes les plus anciennes sont supprimées. Il s'agit d'une fenêtre de texte séparée, pas d'un serveur ni de UO.GetInfo.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Show line - direct script

**Paramètres et déroulement de l’exécution :**

- Le texte est envoyé à la fenêtre de texte du client.

```csharp
UO.FillNewWindow("Status ready");
```

### 2. Texte de la variable - fonction de script

**Paramètres et déroulement de l’exécution :**

- La chaîne est formée à partir du courant local HP.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

### 3. Deux lignes consécutives - classe de script

**Paramètres et déroulement de l’exécution :**

- La deuxième commande remplace le contenu : ce qui reste est le deuxième.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```
