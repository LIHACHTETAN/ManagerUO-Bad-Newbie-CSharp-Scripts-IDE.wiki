[Українська](API-UO-WaitTargetGround) · [Русский](RU-API-UO-WaitTargetGround) · [English](EN-API-UO-WaitTargetGround) · [Deutsch](DE-API-UO-WaitTargetGround) · [Français](FR-API-UO-WaitTargetGround) · [Italiano](IT-API-UO-WaitTargetGround) · [Español](ES-API-UO-WaitTargetGround) · [繁體中文](ZH-TW-API-UO-WaitTargetGround) · [日本語](JA-API-UO-WaitTargetGround) · [한국어](KO-API-UO-WaitTargetGround)

# UO.WaitTargetGround

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.

## Paramètres

- `type` - Graphique/type int, chaîne hexadécimale ou ensemble nommé type. Ce n'est pas un article serial.
- `color` - Facultatif int hue ; par défaut -1 - n'importe quelle couleur.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Portée : ground/sélecteur de conteneur 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 bridge.WaitTargetObject est appelé. Ces méthodes ne mettent pas directement à jour le runtime TicksTarget.
- Aucun élément - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; La commande n'utilise pas l'élément trouvé et n'attend pas le curseur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.

```csharp
UO.WaitTargetGround("0x0E21");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Portée : ground/sélecteur de conteneur 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 bridge.WaitTargetObject est appelé. Ces méthodes ne mettent pas directement à jour le runtime TicksTarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Aucun élément - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; La commande n'utilise pas l'élément trouvé et n'attend pas le curseur.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
