[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Enregistre un hook de menu persistant : lorsqu'un menu du serveur avec une légende appropriée apparaît, le client sélectionne l'élément approprié. L'appel n'ouvre pas le menu et ne l'attend pas de manière synchrone.

## Paramètres

- `prompt` — sous-chaîne du titre du menu du serveur.
- `choice` — sous-chaîne de la signature de l'élément de menu.

## Valeur de retour

`void`. L'appel enregistre uniquement un hook et n'indique pas si le menu a été trouvé ou si l'élément a été sélectionné avec succès.

## Comportement

- A chaque mise à jour du client, le hook recherche un menu serveur qui n'a pas encore été fermé et dont le titre contient `prompt`. Si un élément est trouvé dont la signature contient `choice`, le client le sélectionne. Le hook reste enregistré après la sélection, il fonctionnera donc sur les menus correspondants suivants. Vous pouvez supprimer les hooks en utilisant `UO.CancelMenu()`.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Attendez un menu avec le titre "Choisir le matériau" et sélectionnez l'élément avec le texte "Cuivre". - scénario direct

**Paramètres et déroulement de l’exécution :**

- Attendez un menu avec le titre "Choisir le matériau" et sélectionnez l'élément avec le texte "Cuivre".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. Les sous-chaînes sont comparées sans tenir compte de la casse ; hook affecte également les menus correspondants suivants. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les sous-chaînes sont comparées sans tenir compte de la casse ; hook affecte également les menus correspondants suivants.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. Enregistrez un hook pour la durée de cette tâche, puis supprimez tous les hooks de ce client. - cours de script

**Paramètres et déroulement de l’exécution :**

- Enregistrez un hook pour la durée de cette tâche, puis supprimez tous les hooks de ce client.
- D'autres actions de script peuvent être effectuées avant que le menu n'apparaisse.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
