[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

## Paramètres

- `id` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `item` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `ObjID` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `amount` - Dans les formulaires 2..4 - quantité comme premier argument, puis article. 0 désigne la pile entière selon les règles MoveItem ; ne modifiez pas l'ordre avec le formulaire Grab(item).
- `Count` - Dans les formulaires 2..4 - quantité comme premier argument, puis article. 0 désigne la pile entière selon les règles MoveItem ; ne modifiez pas l'ordre avec le formulaire Grab(item).
- `container` - Formulaires 3/4 uniquement : Affectation explicite. Sans cela - état.ReceivingContainer, si >0, sinon backpack. Les lignes self/my/backpack dans la destination signifient sac à dos ; ground - masse.
- `timeout` - 4 formulaire uniquement, millisecondes. Envoyé à CompactMoveItem en attente de confirmation ; les coordonnées ground sont tirées de self, conteneur - 0xFFFF/0xFFFF/0.

## Valeur de retour

Indicateur numérique int : 1 — sélection interactive acceptée, ou transfert accepté/confirmé selon la forme sélectionnée ; 0 - échec/aucun élément approprié. Un résultat sans argument ne signifie pas que l'élément a déjà été transféré.

## Comportement

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans délai d'attente utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise UO.Wait=true.
- La série 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, la quantité de pile et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées de dépôt.
- montant<=0 demande la pile entière. Dans un formulaire avec timeout, une pause négative devient 0, mais au moins une vérification locale est effectuée ; entre les chèques UO.Wait(10). Le transfert partiel est confirmé par une diminution de la quantité initiale, le transfert complet est confirmé par l'affectation et pour ground X/Y/Z. Il s'agit d'une observation de l'état du monde, pas d'une nouvelle réponse protocolaire à la demande ID ; un état déjà adapté peut donner 1 immédiatement. Le délai d'attente donne 0 même si la demande a déjà été envoyée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans délai d'attente utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise UO.Wait=true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La série 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, la quantité de pile et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées de dépôt.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
