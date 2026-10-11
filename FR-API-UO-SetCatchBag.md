[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## Paramètres

- `container` — Numéro de série du conteneur, son nom enregistré, "backpack" ou "my". 0 annule l'attribution. Sans arguments, lastobject est utilisé - le dernier objet appliqué, non réinitialisé. Si le nom ne se résout pas en serial positif, l'affectation est supprimée. L'installation elle-même ne vérifie pas la disponibilité du serveur ni l'adéquation de l'objet à la migration.

## Valeur de retour

void : Aucune valeur de retour. Vous ne pouvez pas utiliser var résultat = UO.SetCatchBag(...), si UO.SetCatchBag(...), ou attendre le nombre 1 comme confirmation. Le mouvement réel est effectué par une commande distincte, par exemple Grab.

## Comportement

- UO.SetCatchBag() et UO.SetReceivingContainer() ont des valeurs de forme différentes sans arguments : le premier prend lastobject, le second réinitialise le conteneur.
- Réinitialisation explicite : UO.UnsetCatchBag(), UO.UnsetReceivingContainer() ou UO.SetCatchBag(0). Après la réinitialisation, Grab utilise son sac à dos sans mission distincte.
- Le réglage de serial ne signifie pas que le serveur autorisera l'élément à y être placé. La distance, l'existence et la disponibilité sont vérifiées lors du transfert effectif.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Attribuez explicitement votre sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- Le paramètre de conteneur unique reçoit la chaîne "backpack". Le runtime le permet dans serial de votre sac à dos.
- L'appel est écrit sur une ligne séparée sans résultat var car il renvoie Unit. Le message Print décrit le paramétrage et ne confirme pas le transfert de l'élément.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2. Sélectionner le dernier conteneur utilisé - fonction de script

**Paramètres et déroulement de l’exécution :**

- Cette surcharge n'a pas de paramètres : en interne le nom lastobject est utilisé.
- Les parenthèses vides ne signifient pas une réinitialisation. Présélectionnez le conteneur approprié par un simple double-clic. La disponibilité du sac de transport dépend de l'état actuel du jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3. Définissez un serial spécifique, puis renvoyez la destination par défaut - classe de script

**Paramètres et déroulement de l’exécution :**

- Lors du premier appel, containers=bag contient la chaîne hexadécimale serial. 0x40001234 est un exemple, vous devez le remplacer par votre propre valeur.
- Lors du deuxième appel, containers=0 le désattribue. Le Grab suivant sans conteneur explicite utilise un sac à dos.
- La réinitialisation est située après le bloc de report prévu. La définition et la réinitialisation ne renvoient pas de résultat et ne déplacent pas les éléments d'elles-mêmes.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```
