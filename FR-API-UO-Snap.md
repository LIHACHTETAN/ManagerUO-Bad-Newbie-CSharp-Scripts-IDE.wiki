[Українська](API-UO-Snap) · [Русский](RU-API-UO-Snap) · [English](EN-API-UO-Snap) · [Deutsch](DE-API-UO-Snap) · [Français](FR-API-UO-Snap) · [Italiano](IT-API-UO-Snap) · [Español](ES-API-UO-Snap) · [繁體中文](ZH-TW-API-UO-Snap) · [日本語](JA-API-UO-Snap) · [한국어](KO-API-UO-Snap)

# UO.Snap

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

Enregistre un instantané de la fenêtre graphique du client.

## Paramètres

- `name` — Nom de fichier facultatif. .jpg/.jpeg sélectionne JPEG, autre/aucun sélectionne PNG. Les répertoires du nom sont supprimés ; Seul le nom de base est utilisé.
- `file` — Nom de fichier facultatif. .jpg/.jpeg sélectionne JPEG, autre/aucun sélectionne PNG. Les répertoires du nom sont supprimés ; Seul le nom de base est utilisé.
- `quality` - Facultatif int, par défaut 100, limité à 1..100. Affecte JPEG ; PNG n'utilise pas de qualité avec perte.
- `includeUI` - Facultatif bool, par défaut true. false dessine le monde/éclairage sans UI.

## Valeur de retour

Indicateur numérique int : 1 - fichier image enregistré, 0 - erreur de capture/écriture. Sans fenêtre graphique, RequireGameView renvoie une erreur avant TakeScreenshot.

## Comportement

- TakeScreenshot écrit dans ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement le nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.
- Avec UI lit le backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG active temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec restauration ; PNG SaveAsPng. Les erreurs à l'intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre un instantané de la fenêtre graphique du client.

```csharp
UO.Print(UO.Snap());
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- TakeScreenshot écrit dans ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement le nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Avec UI lit le backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG active temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec restauration ; PNG SaveAsPng. Les erreurs à l'intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```
