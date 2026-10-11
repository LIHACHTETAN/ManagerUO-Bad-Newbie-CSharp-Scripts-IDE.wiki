[Українська](API-UO-WaitTargetObjectType) · [Русский](RU-API-UO-WaitTargetObjectType) · [English](EN-API-UO-WaitTargetObjectType) · [Deutsch](DE-API-UO-WaitTargetObjectType) · [Français](FR-API-UO-WaitTargetObjectType) · [Italiano](IT-API-UO-WaitTargetObjectType) · [Español](ES-API-UO-WaitTargetObjectType) · [繁體中文](ZH-TW-API-UO-WaitTargetObjectType) · [日本語](JA-API-UO-WaitTargetObjectType) · [한국어](KO-API-UO-WaitTargetObjectType)

# UO.WaitTargetObjectType

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitTargetObjectType(object? arg0, object? arg1);
void UO.WaitTargetObjectType(object? arg0, object? arg1, object? arg2);
```

Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

## Paramètres

- `id` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `type` — Graphique/type du deuxième élément, int/hex/type nommé.
- `color` - Optionnel hue du deuxième sujet ; -1 n'importe lequel par défaut.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Autorise d'abord serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(premier,second). L'ordre des cibles est maintenu.
- Si au moins un objectif est manquant/non positif - message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Autorise d'abord serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(premier,second). L'ordre des cibles est maintenu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Si au moins un objectif est manquant/non positif - message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
