[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Set(object? arg0, object? arg1);
```

Modifie l'un des trois paramètres hérités.

## Paramètres

- `name` — Chaîne insensible à la casse : "finddistance", "grabdelay" ou "equipfordress". Le nom inconnu est ignoré en silence.
- `value` - int ou double/0x-text. Pour la forme chaîne TryStr2Int ; un texte incorrect devient 0, pas une erreur.
- `valueStr` - int ou double/0x-text. Pour la forme chaîne TryStr2Int ; un texte incorrect devient 0, pas une erreur.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue l'état.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de paramètre universel pour les propriétés arbitraires.
- La valeur de chaîne est d'abord convertie TryStr2Int avec fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie l'un des trois paramètres hérités.

```csharp
UO.Set("finddistance", 10);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue l'état.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de paramètre universel pour les propriétés arbitraires.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La valeur de chaîne est d'abord convertie TryStr2Int avec fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
