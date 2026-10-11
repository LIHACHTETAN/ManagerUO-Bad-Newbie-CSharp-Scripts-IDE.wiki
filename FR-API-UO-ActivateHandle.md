[Українська](API-UO-ActivateHandle) · [Русский](RU-API-UO-ActivateHandle) · [English](EN-API-UO-ActivateHandle) · [Deutsch](DE-API-UO-ActivateHandle) · [Français](FR-API-UO-ActivateHandle) · [Italiano](IT-API-UO-ActivateHandle) · [Español](ES-API-UO-ActivateHandle) · [繁體中文](ZH-TW-API-UO-ActivateHandle) · [日本語](JA-API-UO-ActivateHandle) · [한국어](KO-API-UO-ActivateHandle)

# UO.ActivateHandle

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ActivateHandle();
```

Demande à Windows/SDL d'amener la fenêtre client actuelle au premier plan. Il n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément, d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de fenêtres.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

`void`. L'appel demande uniquement l'activation de la fenêtre ; il ne reconnaît pas que le système de fenêtrage l'a mis au premier plan.

## Comportement

- Le client ouvre la fenêtre d'affichage du jeu via SDL. La commande n'envoie pas de paquet de jeu et n'effectue pas d'action dans le monde. Une fenêtre réduite ou des limitations du système de fenêtres peuvent empêcher la mise au point réelle.
- RequireGameView nécessite Client.Game. Si la fenêtre graphique de ClassicUO n'est pas ouverte, le pont lance InvalidOperationException. SDL_RaiseWindow demande qu'une fenêtre existante soit levée ; La décision concernant la mise au point est laissée au système de fenêtres.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Demander que la fenêtre client soit mise au premier plan. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Demander que la fenêtre client soit mise au premier plan.

```csharp
UO.ActivateHandle();
```

### 2. Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Enveloppez l’action de la fenêtre dans une procédure réutilisable. - cours de script

**Paramètres et déroulement de l’exécution :**

- Enveloppez l’action de la fenêtre dans une procédure réutilisable.
- Exécutez la demande via une procédure auxiliaire.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```
