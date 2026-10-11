[Українська](API-UO-Dye) · [Русский](RU-API-UO-Dye) · [English](EN-API-UO-Dye) · [Deutsch](DE-API-UO-Dye) · [Français](FR-API-UO-Dye) · [Italiano](IT-API-UO-Dye) · [Español](ES-API-UO-Dye) · [繁體中文](ZH-TW-API-UO-Dye) · [日本語](JA-API-UO-Dye) · [한국어](KO-API-UO-Dye)

# UO.Dye

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Dye(object? arg0);
void UO.Dye(object? arg0, object? arg1);
```

Utilise l'élément de coloration transféré ; le deuxième argument prédéfinit l'objet UO.Wait-target.

## Paramètres

- `dyeObject` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.
- `target` - Objet facultatif/serial prochaine cible. Sans le deuxième argument, aucun nouvel objectif n’est fixé.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- La forme à deux arguments appelle d'abord WaitTargetObject(target), puis UseObject(dyeObject). La forme à un argument utilise uniquement le sujet. Il s'agit d'envoyer des actions ; la couleur, le droit de coloration et le total sont déterminés par le serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Utiliser un objet de teinture – Script direct

**Paramètres et déroulement de l’exécution :**

- Un appel à un argument ne spécifie pas de cible.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Cible sélectionnée de couleur - fonction de script

**Paramètres et déroulement de l’exécution :**

- Target est placé avant de double-cliquer sur le colorant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Noms enregistrés - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'exemple utilise les noms de teinture et de tissu précédemment enregistrés.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
