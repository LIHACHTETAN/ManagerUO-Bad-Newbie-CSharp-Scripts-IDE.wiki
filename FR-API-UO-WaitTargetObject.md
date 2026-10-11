[Українська](API-UO-WaitTargetObject) · [Русский](RU-API-UO-WaitTargetObject) · [English](EN-API-UO-WaitTargetObject) · [Deutsch](DE-API-UO-WaitTargetObject) · [Français](FR-API-UO-WaitTargetObject) · [Italiano](IT-API-UO-WaitTargetObject) · [Español](ES-API-UO-WaitTargetObject) · [繁體中文](ZH-TW-API-UO-WaitTargetObject) · [日本語](JA-API-UO-WaitTargetObject) · [한국어](KO-API-UO-WaitTargetObject)

# UO.WaitTargetObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitTargetObject(object? arg0);
void UO.WaitTargetObject(object? arg0, object? arg1);
```

Prépare une ou deux réponses serial consécutives aux vues du serveur.

## Paramètres

- `id` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, cochez Exists ; un alias non résolu donne serial 0. Un seul argument spécifie un objectif. Les formes numériques et chaîne mettent à jour TicksTarget de la même manière.
- `ObjID` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, cochez Exists ; un alias non résolu donne serial 0. Un seul argument spécifie un objectif. Les formes numériques et chaîne mettent à jour TicksTarget de la même manière.
- `id1` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, vérifiez Exists ; un alias non résolu donne serial 0. Le premier objectif du formulaire est constitué de deux lignes.
- `id2` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, vérifiez Exists ; un alias non résolu donne serial 0. Le deuxième objectif du formulaire est composé de deux lignes ; s’applique au périmètre individuel suivant.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

## Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Pré-sélectionnez-vous pour une compétence - script direct

**Paramètres et déroulement de l’exécution :**

- id="self" - serial de votre personnage. CancelWaitTarget supprime les réponses précédemment préparées.
- UseSkill demande une compétence ; son viseur de serveur reçoit une cible préparée.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### 2. Sélectionnez un objet connu par numérique serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- objectId - exemple serial : remplacez par le vôtre. Ce n'est pas graphic/type.
- Ici, la cible vient d'être préparée. L'étape suivante du script doit appeler une action qui attend réellement la cible.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Deux vues : le premier objet et le deuxième objet - la classe de script

**Paramètres et déroulement de l’exécution :**

- la source et la destination sont des noms prédéfinis AddObject. GetSerial renvoie les lignes correspondant au formulaire id1/id2.
- Le premier serveur utilise le premier, le second - le second. Convient uniquement pour l'action avec deux viseurs séquentiels ; Éliminez une deuxième cible inutile avant d’entreprendre une autre action.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
