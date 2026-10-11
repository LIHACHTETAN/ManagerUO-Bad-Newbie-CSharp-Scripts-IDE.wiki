[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

Recherche un élément à graphic, prépare une cible donnée et utilise l'élément trouvé.

## Paramètres

- `ObjID` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `Resource` — Graphique/type d'élément à rechercher, ResolveType autorisé ; ce n'est pas le numéro du champ ressource de Pascal API.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si trouvé != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).
- Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n’envoie pas de paquet de ressource-cible distinct ; scope=0 sélectionne les éléments avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est passé à bridge, mais cette branche scope0 elle-même utilise RootContainer.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche un élément à graphic, prépare une cible donnée et utilise l'élément trouvé.

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si trouvé != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n’envoie pas de paquet de ressource-cible distinct ; scope=0 sélectionne les éléments avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est passé à bridge, mais cette branche scope0 elle-même utilise RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
