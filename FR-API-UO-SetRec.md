[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetRec();
```

Prépare l'enregistrement de la prochaine commande héritée UO.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias efface l'état. RecordedAction et définit recordNextLegacyAction=true. L'appel suivant au même répartiteur hérité, à l'exception de SetRec/UseRec, sérialise le nom et les arguments avant d'exécuter la commande, puis efface l'indicateur.
- Cela n'enregistre pas toutes les actions de la souris, les getters UO ou les événements du serveur. Répète une seule commande à partir d’un répartiteur hérité pris en charge. L'ancienne sauvegarde est immédiatement effacée.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.
- L'entrée conserve les types d'arguments int, double, string, récursive Array et void. Les autres objets sont écrits sous forme de texte ToString ; l'objet/poignée actif n'est pas restauré lors de la répétition.
- RecordedAction est l'état général du profil, et recordNextLegacyAction/replayingLegacyAction sont les champs privés de ce InjectionApiUO. Seule cette instance enregistre son prochain appel hérité. Un autre script peut effacer ou refaire une écriture partagée, mais n'utilise pas l'indicateur d'attente d'écriture de cette instance.
- Seul SetRec() est enregistré, strictement sans arguments. Il efface RecordedAction immédiatement, donc stay() renvoie 0 avant qu'une action héritée ultérieure ne soit écrite par cette instance ; L'activation de l'attente d'écriture ne crée pas elle-même une action enregistrée. stay() lit uniquement et ne consomme pas l'indicateur d'attente.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Prépare l'enregistrement de la prochaine commande héritée UO.

```csharp
UO.SetRec();
UO.Light(15);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias efface l'état. RecordedAction et définit recordNextLegacyAction=true. L'appel suivant au même répartiteur hérité, à l'exception de SetRec/UseRec, sérialise le nom et les arguments avant d'exécuter la commande, puis efface l'indicateur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Cela n'enregistre pas toutes les actions de la souris, les getters UO ou les événements du serveur. Répète une seule commande à partir d’un répartiteur hérité pris en charge. L'ancienne sauvegarde est immédiatement effacée.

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
