[Українська](API-UO-TextPrint) · [Русский](RU-API-UO-TextPrint) · [English](EN-API-UO-TextPrint) · [Deutsch](DE-API-UO-TextPrint) · [Français](FR-API-UO-TextPrint) · [Italiano](IT-API-UO-TextPrint) · [Español](ES-API-UO-TextPrint) · [繁體中文](ZH-TW-API-UO-TextPrint) · [日本語](JA-API-UO-TextPrint) · [한국어](KO-API-UO-TextPrint)

# UO.TextPrint

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.TextPrint(object? arg0);
```

Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

## Paramètres

- `text` — Envoyez du texte via ToString ; enregistré comme transmis.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- A la limite, MaxTextWindowLines=2000 supprime les anciennes lignes, puis ajoute du texte ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas UO.Print dans le log et ce n'est pas un discours au serveur.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

```csharp
UO.TextPrint("Example");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- A la limite, MaxTextWindowLines=2000 supprime les anciennes lignes, puis ajoute du texte ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas UO.Print dans le log et ce n'est pas un discours au serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```
