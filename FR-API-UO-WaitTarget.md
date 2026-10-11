[Українська](API-UO-WaitTarget) · [Русский](RU-API-UO-WaitTarget) · [English](EN-API-UO-WaitTarget) · [Deutsch](DE-API-UO-WaitTarget) · [Français](FR-API-UO-WaitTarget) · [Italiano](IT-API-UO-WaitTarget) · [Español](ES-API-UO-WaitTarget) · [繁體中文](ZH-TW-API-UO-WaitTarget) · [日本語](JA-API-UO-WaitTarget) · [한국어](KO-API-UO-WaitTarget)

# UO.WaitTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Place serial dans la file d'attente de la prochaine demande de cible, ou sélectionne une cible à l'aide de filtres.

## Paramètres

- `target` — Positif autorisé serial/alias est défini directement, les autres paramètres sont ignorés. 0 ou -1 active la recherche ; une autre sentinelle numérique annule la cible suivante.
- `type` - Facultatif graphic/type ou masque de type ; -1 sans limitation. Les types nommés sont résolus par ResolveType/ParseTypeMask.
- `color` - Optionnel hue : -1 ou 0xFFFF sans limitation.
- `distance` — Distance maximale facultative dans les cellules ; la valeur par défaut est GetFindDistance. L'analyse ResolveCompactDistance autorise des valeurs spéciales en fonction du paramètre de recherche.
- `notoriety` - Notoriété numéro/masque optionnelle. Un masque non vide restreint les candidats mobiles ; sans cela, les mobiles et les articles world sont pris en compte.
- `nearest` - Optionnel bool, par défaut true : trie par distance, puis serial.
- `maxZ` — Abs maximum facultatif (Z-selfZ), par défaut GetFindVertical.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Lors de la recherche, exclut self, serial=0, la liste d'ignorés standard et les filtres sélectionnés nommés type ; les doublons sont supprimés. Le positif direct serial ne passe pas ces filtres.
- La recherche lit uniquement les objets chargés. Aucune correspondance/sentinelle invalide - message et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas la cible et n'attend pas que le serveur le traite.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Place serial dans la file d'attente de la prochaine demande de cible, ou sélectionne une cible à l'aide de filtres.

```csharp
UO.WaitTarget("self");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lors de la recherche, exclut self, serial=0, la liste d'ignorés standard et les filtres sélectionnés nommés type ; les doublons sont supprimés. Le positif direct serial ne passe pas ces filtres.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La recherche lit uniquement les objets chargés. Aucune correspondance/sentinelle invalide - message et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas la cible et n'attend pas que le serveur le traite.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
