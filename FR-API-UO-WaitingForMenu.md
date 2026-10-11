[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Le nombre requis d'apparitions du menu du serveur est limité.

## Paramètres

- `delay` — délai d'expiration int en millisecondes, le négatif devient 0. Même avec 0, une vérification est effectuée.
- `delayValue` — délai d'expiration int en millisecondes, le négatif devient 0. Même avec 0, une vérification est effectuée.
- `menuCount` — Nombre facultatif d'apparitions, minimum 1 ; la valeur par défaut est 1. Ce n'est pas le nombre d'éléments de menu.
- `menuCountValue` — Nombre facultatif d'apparitions, minimum 1 ; la valeur par défaut est 1. Ce n'est pas le nombre d'éléments de menu.
- `blockMenu` — Un nombre facultatif non nul ferme le menu lorsque la condition est remplie ; 0 le quitte.
- `blockMenuValue` — Un nombre facultatif non nul ferme le menu lorsque la condition est remplie ; 0 le quitte.
- `menuName` - Titre exact facultatif, sensible à la casse ; vide permet à n'importe qui.
- `menuNameValue` - Titre exact facultatif, sensible à la casse ; vide permet à n'importe qui.
- `skillOrSerial` - Dernier argument facultatif : TriggerWaitAction peut utiliser en premier la compétence nommée ou l'objet nommé serial. Par défaut, 0 n'est aucune action.

## Valeur de retour

Indicateur numérique int : 1 - au moins menuCount différentes occurrences sont remarquées et la dernière a le titre souhaité ; 0 - délai d'attente. Le menu existant peut être compté immédiatement.

## Comportement

- Après TriggerWaitAction se lit GetLastMenuIdentity ; la nouvelle identité augmente le compteur. Une identité vide réinitialise la mémoire de la précédente, ainsi le même menu peut être recompté après fermeture/réouverture.
- La limite de comptage est vérifiée uniquement avec une nouvelle identité. Si et correspond, blockMenu ferme le menu. Entre les contrôles UO.Wait à 25 ms ; l'en-tête est vérifié par ordinal, pas par sous-chaîne.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Le nombre requis d'apparitions du menu du serveur est limité.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Après TriggerWaitAction se lit GetLastMenuIdentity ; la nouvelle identité augmente le compteur. Une identité vide réinitialise la mémoire de la précédente, ainsi le même menu peut être recompté après fermeture/réouverture.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La limite de comptage est vérifiée uniquement avec une nouvelle identité. Si et correspond, blockMenu ferme le menu. Entre les contrôles UO.Wait à 25 ms ; l'en-tête est vérifié par ordinal, pas par sous-chaîne.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
