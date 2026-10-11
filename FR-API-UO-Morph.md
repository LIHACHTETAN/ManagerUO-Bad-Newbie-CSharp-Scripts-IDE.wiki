[Українська](API-UO-Morph) · [Русский](RU-API-UO-Morph) · [English](EN-API-UO-Morph) · [Deutsch](DE-API-UO-Morph) · [Français](FR-API-UO-Morph) · [Italiano](IT-API-UO-Morph) · [Español](ES-API-UO-Morph) · [繁體中文](ZH-TW-API-UO-Morph) · [日本語](JA-API-UO-Morph) · [한국어](KO-API-UO-Morph)

# UO.Morph

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Morph(object? arg0);
```

Modifie localement le graphic du personnage actuel.

## Paramètres

- `type` - int body graphic ou la chaîne type résolue par ResolveType. 0 restaure graphic enregistré avec le premier Morph ; un nombre non nul est réduit à ushort.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.Morph sans Player ne change rien. La première fois qu'il est appelé, il enregistre _originalGraphic, puis l'attribue à Player.Graphic. Mises à jour du runtime ticksAnim=Timer même si le lecteur est manquant.
- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction de pont et sont réduites à 16 bits.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie localement le graphic du personnage actuel.

```csharp
UO.Morph("0x0190");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.Morph sans Player ne change rien. La première fois qu'il est appelé, il enregistre _originalGraphic, puis l'attribue à Player.Graphic. Mises à jour du runtime ticksAnim=Timer même si le lecteur est manquant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction de pont et sont réduites à 16 bits.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```
