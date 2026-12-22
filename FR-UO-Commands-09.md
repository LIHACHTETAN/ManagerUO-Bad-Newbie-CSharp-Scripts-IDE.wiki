# Commandes UO 9

<a name="entry-api-uo-funrunning"></a>

[Українська](UO-Commands-10#entry-api-uo-funrunning) · [Русский](RU-UO-Commands-10#entry-api-uo-funrunning) · [English](EN-UO-Commands-08#entry-api-uo-funrunning) · [Deutsch](DE-UO-Commands-08#entry-api-uo-funrunning) · [Français](FR-UO-Commands-09#entry-api-uo-funrunning) · [Italiano](IT-UO-Commands-08#entry-api-uo-funrunning) · [Español](ES-UO-Commands-08#entry-api-uo-funrunning) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-funrunning) · [日本語](JA-UO-Commands-09#entry-api-uo-funrunning) · [한국어](KO-UO-Commands-09#entry-api-uo-funrunning)

<a name="entry-api-uo-funrunning-uofunrunning"></a>
## UO.FunRunning

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-funrunning-signatures-c"></a>
### Signatures C

```csharp
int UO.FunRunning(object? subrutineName);
```

Vérifie si le rappel C# enregistré avec le nom spécifié est exécuté. Le résultat 1 active la pause manuelle ; une tâche terminée ou annulée donne 0.

<a name="entry-api-uo-funrunning-paramètres"></a>
### Paramètres

- `subrutineName` est le nom de chaîne donné par RegisterRoutine. Les espaces autour des bords sont supprimés ; Les recherches de noms enregistrés ne sont pas sensibles à la casse.

<a name="entry-api-uo-funrunning-valeur-de-retour"></a>
### Valeur de retour

int : 1 - la condition est remplie, 0 - non remplie. Enregistrez le résultat d'un appel si plusieurs vérifications en ont besoin.

<a name="entry-api-uo-funrunning-comportement"></a>
### Comportement

`UO.FunRunning(name) == 0` peut aussi apparaître immédiatement après une demande d’annulation. Cela ne signifie pas que le callback précédent a terminé son bloc `finally`. Un autre `CallSub` ou `Exec` portant le même nom local est ignoré jusqu’à la fin réelle du worker précédent.

- L'inscription et les tâches appartiennent à la même exécution. Un autre personnage, profil ou exécution ultérieure possède son propre registre.
- RegisterRoutine accepte `Action`, `Func<Task>` ou un délégué avec un tableau d'arguments de chaîne pour Exec. La suppression de l'enregistrement n'exécute pas le code et empêche toute recherche ultérieure du nom.
- Le script principal doit rester actif tant que ses assistants sont nécessaires : une fois terminé, les tâches sont annulées et les inscriptions et abonnements sont libérés.
- FunRunning n'est pas un index de gestionnaire. GetScriptsList et GetScriptState décrivent des lancements de fichiers indépendants ; le rappel local ne reçoit pas d'index séparé.
- L'erreur de rappel est transmise au script principal lors de la prochaine vérification. Les boucles WaitAsync, UO.Wait et instrumentées C# prennent en charge la pause, l'annulation et le traitement de la file d'attente d'événements.

<a name="entry-api-uo-funrunning-fichiers-c-téléchargés"></a>
### Fichiers C# téléchargés

En plus des délégués locaux, le gestionnaire actuel prend en charge les entrées C# explicitement chargées avec une clé comme Child.csx::Main. SubExists et FunRunning acceptent une telle clé ; CallSub exécute le fichier sans Args, et Exec("exec Child.csx::Main 'north gate' 42") passe Args. La clé avec des espaces est entourée de guillemets à l'intérieur de Exec. Un nom court unique est acceptable, un nom ambigu ne sélectionne pas un fichier au hasard. L'inscription locale est prioritaire. Un lancement de fichier a son propre contexte et sa propre durée de vie dans le monde/gestionnaire actuel ; les délégués locaux appartiennent à l'exécution qui les a inscrits.

<a name="entry-api-uo-funrunning-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-funrunning-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

```csharp
RegisterRoutine("Hello", async () => await WaitAsync(100));
UO.CallSub("Hello");
UO.Print("Running flag: " + UO.FunRunning("Hello"));
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-funrunning-1-exécuter-un-observateur-enregistré-sans-superposition---script-direct"></a>
#### 1. Exécuter un observateur enregistré sans superposition - script direct

**Paramètres et déroulement de l’exécution :**

- Premièrement, RegisterRoutine associe le nom à la fonction C#. FunRunning vérifie la tâche de cette exécution, y compris la pause. Le script principal reste actif jusqu'à ce que l'assistant termine.

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

<a name="entry-api-uo-funrunning-2-attendez-la-fin-et-lisez-le-résultat-du-travail-en-arrière-plan---fonction-de-script"></a>
#### 2. Attendez la fin et lisez le résultat du travail en arrière-plan - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le délégué asynchrone modifie le compteur partagé via `Interlocked`. Après FunRunning=0 le résultat est lu via `Volatile`. Il s'agit d'un rappel local ; il n'a pas d'index séparé GetScriptsList.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

<a name="entry-api-uo-funrunning-3-annuler-lassistant-asynchrone-enregistré---classe-de-script"></a>
#### 3. Annuler l'assistant asynchrone enregistré - classe de script

**Paramètres et déroulement de l’exécution :**

- Terminate sélectionne la tâche enregistrée de l'exécution en cours. En attente que WaitAsync utilise son jeton d'annulation. `finally` effectue le nettoyage ; d'autres actions de jeu de la tâche annulée ne sont pas autorisées.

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-funrunning-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-funrunning-uofunrunningsubrutinename--uofunrunningstring"></a>
#### `UO.FunRunning(subrutineName)` — `UO.FunRunning(String)`

**Paramètres:** `subrutineName` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](FR-Runtime-Helpers-7#helper-70d5a8bfb8058b88).
- [`InjectionScript.Runtime.InjectionApiUO.FunRunning`](FR-Runtime-Helpers-E#helper-e59ef452343e10c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`](FR-Runtime-Helpers-5#helper-5e623a5fe213fe14): `bridge.FunRunning(subrutineName)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistclear"></a>

[Українська](UO-Commands-10#entry-api-uo-glistclear) · [Русский](RU-UO-Commands-10#entry-api-uo-glistclear) · [English](EN-UO-Commands-08#entry-api-uo-glistclear) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistclear) · [Français](FR-UO-Commands-09#entry-api-uo-glistclear) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistclear) · [Español](ES-UO-Commands-08#entry-api-uo-glistclear) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistclear) · [日本語](JA-UO-Commands-09#entry-api-uo-glistclear) · [한국어](KO-UO-Commands-09#entry-api-uo-glistclear)

<a name="entry-api-uo-glistclear-uoglistclear"></a>
## UO.GListClear

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-glistclear-signatures-c"></a>
### Signatures C

```csharp
void UO.GListClear();
```

Efface toute la liste temporaire avant une nouvelle série d'actions.

<a name="entry-api-uo-glistclear-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-glistclear-valeur-de-retour"></a>
### Valeur de retour

void - aucun résultat. Après effacement, GListSize() renvoie 0.

<a name="entry-api-uo-glistclear-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="entry-api-uo-glistclear-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-glistclear-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="entry-api-uo-glistclear-1-glistclear---1---script-direct"></a>
#### 1. GListClear - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Clear supprime les deux règles, Size confirme le vide. Les objets du personnage restent en place.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistclear-2-glistclear--2--fonction-de-script"></a>
#### 2. GListClear — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Les anciennes règles sont supprimées avant l'ajout du minerai ; la recherche affiche uniquement la nouvelle règle avec graphic 0x19B9.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistclear-3-glistclear---3---classe-de-scénario"></a>
#### 3. GListClear - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Un numéro précédemment lu et retenu reste disponible une fois la liste effacée. La liste contient déjà des entrées 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistclear-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](FR-Runtime-Helpers-0#helper-0185522eca3ac0ef).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistget"></a>

[Українська](UO-Commands-10#entry-api-uo-glistget) · [Русский](RU-UO-Commands-10#entry-api-uo-glistget) · [English](EN-UO-Commands-08#entry-api-uo-glistget) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistget) · [Français](FR-UO-Commands-09#entry-api-uo-glistget) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistget) · [Español](ES-UO-Commands-08#entry-api-uo-glistget) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistget) · [日本語](JA-UO-Commands-09#entry-api-uo-glistget) · [한국어](KO-UO-Commands-09#entry-api-uo-glistget)

<a name="entry-api-uo-glistget-uoglistget"></a>
## UO.GListGet

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-glistget-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GListGet(object? nameValue);
```

Lit une valeur dans une liste temporaire par nom de règle ou de compteur.

<a name="entry-api-uo-glistget-paramètres"></a>
### Paramètres

- `nameValue` — object ? est converti en chaîne. Les noms sont comparés sans tenir compte de la casse : "bandage" et "BANDAGE" sont une clé. Un nom de chaîne non vide est recommandé ; un nom vide est également acceptable.

<a name="entry-api-uo-glistget-valeur-de-retour"></a>
### Valeur de retour

object ? — valeur enregistrée avec le même type. S'il n'y a pas de clé, int 0. Le 0 préservé est impossible à distinguer du GListGet absent ; vérifiez les noms.

<a name="entry-api-uo-glistget-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="entry-api-uo-glistget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-glistget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-glistget-1-glistget---1---script-direct"></a>
#### 1. GListGet - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- BANDAGE trouve la clé du bandage. 0x0E21 - Bandage graphic, pas son unique serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistget-2-glistget--2--fonction-de-script"></a>
#### 2. GListGet — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- La fonction complète HasEntry parcourt les noms ; donc 0 en traitement est différent de manquant. Pour les clés propres, les noms ASCII sont utilisés ici.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistget-3-glistget---3---classe-de-scénario"></a>
#### 3. GListGet - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- délai — nombre de millisecondes ; UO.Wait est appelé uniquement pour une valeur comprise dans la plage 50–5000. L'exemple attend 350 ms.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**Paramètres:** `nameValue` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](FR-Runtime-Helpers-0#helper-07e0ea2a2ee1cbee).
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistposname"></a>

[Українська](UO-Commands-10#entry-api-uo-glistposname) · [Русский](RU-UO-Commands-10#entry-api-uo-glistposname) · [English](EN-UO-Commands-08#entry-api-uo-glistposname) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistposname) · [Français](FR-UO-Commands-09#entry-api-uo-glistposname) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistposname) · [Español](ES-UO-Commands-08#entry-api-uo-glistposname) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistposname) · [日本語](JA-UO-Commands-09#entry-api-uo-glistposname) · [한국어](KO-UO-Commands-09#entry-api-uo-glistposname)

<a name="entry-api-uo-glistposname-uoglistposname"></a>
## UO.GListPosName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-glistposname-signatures-c"></a>
### Signatures C

```csharp
string UO.GListPosName(object? index);
```

Lit le nom de l'enregistrement par sa position pour énumérer les règles.

<a name="entry-api-uo-glistposname-paramètres"></a>
### Paramètres

- `index` - int : indice de 0 à GListSize()-1 inclus. Ce n'est pas serial, graphic ou le nombre d'unités dans la pile.

<a name="entry-api-uo-glistposname-valeur-de-retour"></a>
### Valeur de retour

string est le nom dans le dernier formulaire enregistré du registre. L'index invalide renvoie "" ; une clé vide renvoie également "".

<a name="entry-api-uo-glistposname-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="entry-api-uo-glistposname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-glistposname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="entry-api-uo-glistposname-1-glistposname---1---script-direct"></a>
#### 1. GListPosName - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- L'index 0 signifie la première règle. Avant la lecture, on vérifie que la liste n'est pas vide.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposname-2-glistposname--2--fonction-de-script"></a>
#### 2. GListPosName — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- HasEntry renvoie true pour un compteur nul écrit et false pour un nom manquant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposname-3-glistposname---3---classe-de-scénario"></a>
#### 3. GListPosName - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La répétition de BANDAGE modifie l'orthographe du nom en première position ; l’or reste deuxième.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistposname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**Paramètres:** `index` (Integer)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](FR-Runtime-Helpers-1#helper-149313f30e67ae7e).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistposvalue"></a>

[Українська](UO-Commands-10#entry-api-uo-glistposvalue) · [Русский](RU-UO-Commands-10#entry-api-uo-glistposvalue) · [English](EN-UO-Commands-08#entry-api-uo-glistposvalue) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistposvalue) · [Français](FR-UO-Commands-09#entry-api-uo-glistposvalue) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistposvalue) · [Español](ES-UO-Commands-08#entry-api-uo-glistposvalue) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistposvalue) · [日本語](JA-UO-Commands-09#entry-api-uo-glistposvalue) · [한국어](KO-UO-Commands-09#entry-api-uo-glistposvalue)

<a name="entry-api-uo-glistposvalue-uoglistposvalue"></a>
## UO.GListPosValue

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-glistposvalue-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GListPosValue(object? index);
```

Lit la valeur d'une entrée par position, telle que graphic, à partir d'une liste pré-remplie.

<a name="entry-api-uo-glistposvalue-paramètres"></a>
### Paramètres

- `index` - int : indice de 0 à GListSize()-1 inclus. Ce n'est pas serial, graphic ou le nombre d'unités dans la pile.

<a name="entry-api-uo-glistposvalue-valeur-de-retour"></a>
### Valeur de retour

object ? — valeur avec type conservé ; l'index invalide renvoie int 0. Vérifiez les limites, car le vrai 0 est acceptable.

<a name="entry-api-uo-glistposvalue-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="entry-api-uo-glistposvalue-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-glistposvalue-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-glistposvalue-1-glistposvalue---1---script-direct"></a>
#### 1. GListPosValue - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- L'index 1 sélectionne la deuxième règle or. La vérification des limites précède la lecture de la valeur.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposvalue-2-glistposvalue--2--fonction-de-script"></a>
#### 2. GListPosValue — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- La force brute recherche le bandage graphic dans les règles, pas l'objet dans le monde ; aucune demande de jeu n'est envoyée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposvalue-3-glistposvalue---3---classe-de-scénario"></a>
#### 3. GListPosValue - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- L'index 0 existe, donc la valeur 0 est un compteur valide ; vérifier la valeur non nulle serait une erreur ici.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistposvalue-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**Paramètres:** `index` (Integer)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](FR-Runtime-Helpers-A#helper-ae7ded435b32a801).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistset"></a>

[Українська](UO-Commands-10#entry-api-uo-glistset) · [Русский](RU-UO-Commands-10#entry-api-uo-glistset) · [English](EN-UO-Commands-08#entry-api-uo-glistset) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistset) · [Français](FR-UO-Commands-09#entry-api-uo-glistset) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistset) · [Español](ES-UO-Commands-08#entry-api-uo-glistset) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistset) · [日本語](JA-UO-Commands-09#entry-api-uo-glistset) · [한국어](KO-UO-Commands-09#entry-api-uo-glistset)

<a name="entry-api-uo-glistset-uoglistset"></a>
## UO.GListSet

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-glistset-signatures-c"></a>
### Signatures C

```csharp
void UO.GListSet(object? nameValue, object? value);
```

Écrit une valeur nommée dans une liste temporaire : par exemple, graphic règles de butin ou compteur d'objets traités.

<a name="entry-api-uo-glistset-paramètres"></a>
### Paramètres

- `nameValue` — object ? est converti en chaîne. Les noms sont comparés sans tenir compte de la casse : "bandage" et "BANDAGE" sont une clé. Un nom de chaîne non vide est recommandé ; un nom vide est également acceptable.

<a name="entry-api-uo-glistset-valeur-de-retour"></a>
### Valeur de retour

void - aucun résultat ; une commande distincte, sans affectation.

<a name="entry-api-uo-glistset-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="entry-api-uo-glistset-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-glistset-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="entry-api-uo-glistset-1-glistset---1---script-direct"></a>
#### 1. GListSet - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- le bandage et l'or sont les noms des règles, les chiffres sont graphic. BANDAGE remplace la première entrée, n'en crée pas une troisième ; la sortie montre la commande.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistset-2-glistset--2--fonction-de-script"></a>
#### 2. GListSet — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- traité commence par 0. Trois étapes incrémentent le compteur stocké jusqu'à 3 ; les objets du jeu ne bougent pas ici.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="entry-api-uo-glistset-3-glistset---3---classe-de-scénario"></a>
#### 3. GListSet - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- mode — chaîne, limite — nombre 2. Le mode sélectionne la branche, le numéro limite le traitement à deux étapes.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistset-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**Paramètres:** `nameValue` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](FR-Runtime-Helpers-C#helper-c6196ee8d35de5e7).
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistsize"></a>

[Українська](UO-Commands-10#entry-api-uo-glistsize) · [Русский](RU-UO-Commands-10#entry-api-uo-glistsize) · [English](EN-UO-Commands-08#entry-api-uo-glistsize) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistsize) · [Français](FR-UO-Commands-09#entry-api-uo-glistsize) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistsize) · [Español](ES-UO-Commands-08#entry-api-uo-glistsize) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistsize) · [日本語](JA-UO-Commands-09#entry-api-uo-glistsize) · [한국어](KO-UO-Commands-09#entry-api-uo-glistsize)

<a name="entry-api-uo-glistsize-uoglistsize"></a>
## UO.GListSize

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-glistsize-signatures-c"></a>
### Signatures C

```csharp
int UO.GListSize();
```

Compte les entrées nommées dans une liste temporaire pour vérifier le vide ou limiter la force brute.

<a name="entry-api-uo-glistsize-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-glistsize-valeur-de-retour"></a>
### Valeur de retour

int >= 0 — le nombre de noms uniques, pas le nombre d'éléments ou d'unités dans les piles.

<a name="entry-api-uo-glistsize-comportement"></a>
### Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

<a name="entry-api-uo-glistsize-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-glistsize-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="entry-api-uo-glistsize-1-glistsize---1---script-direct"></a>
#### 1. GListSize - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Un ensemble vide arrête la procédure avant que les règles ne soient traitées.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistsize-2-glistsize--2--fonction-de-script"></a>
#### 2. GListSize — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Les deux règles sont itérées sur les indices 0 et 1 ; la condition i < Taille ne permet pas d'accéder à l'index 2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistsize-3-glistsize---3---classe-de-scénario"></a>
#### 3. GListSize - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La substitution BANDAGE n'augmente pas le nombre de noms ; avant et après La taille est 2.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistsize-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](FR-Runtime-Helpers-D#helper-d377d3de4a07781d).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gameserveripstring"></a>

[Українська](UO-Commands-10#entry-api-uo-gameserveripstring) · [Русский](RU-UO-Commands-10#entry-api-uo-gameserveripstring) · [English](EN-UO-Commands-08#entry-api-uo-gameserveripstring) · [Deutsch](DE-UO-Commands-08#entry-api-uo-gameserveripstring) · [Français](FR-UO-Commands-09#entry-api-uo-gameserveripstring) · [Italiano](IT-UO-Commands-08#entry-api-uo-gameserveripstring) · [Español](ES-UO-Commands-08#entry-api-uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-gameserveripstring) · [日本語](JA-UO-Commands-09#entry-api-uo-gameserveripstring) · [한국어](KO-UO-Commands-09#entry-api-uo-gameserveripstring)

<a name="entry-api-uo-gameserveripstring-uogameserveripstring"></a>
## UO.GameServerIPString

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-gameserveripstring-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GameServerIPString();
```

Lit l'adresse du serveur configurée à partir des paramètres globaux du client.

<a name="entry-api-uo-gameserveripstring-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-gameserveripstring-valeur-de-retour"></a>
### Valeur de retour

string — Settings.GlobalSettings.IP ou une chaîne vide s'il n'y a pas de valeur.

<a name="entry-api-uo-gameserveripstring-comportement"></a>
### Comportement

- GameServerAddress dans le pont actuel lit le paramètre global IP. Il ne s'agit pas d'une requête DNS/réseau, ni d'une vérification de l'adresse réelle du homologue ; une session gestionnaire peut avoir ses propres paramètres de connexion.

<a name="entry-api-uo-gameserveripstring-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-gameserveripstring-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gameserveripstring-1-lire-ladresse---script-direct"></a>
#### 1. Lire l'adresse - script direct

**Paramètres et déroulement de l’exécution :**

- Le paramètre global actuel IP est renvoyé.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="entry-api-uo-gameserveripstring-2-rechercher-une-adresse-vide---fonction-de-script"></a>
#### 2. Rechercher une adresse vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Une valeur vide indique aucune configuration et non une défaillance réseau mesurée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gameserveripstring-3-enregistrer-un-instantané---classe-de-script"></a>
#### 3. Enregistrer un instantané - Classe de script

**Paramètres et déroulement de l’exécution :**

- La variable stocke la chaîne obtenue par le premier appel.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gameserveripstring-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](FR-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarstatus"></a>

[Українська](UO-Commands-10#entry-api-uo-getarstatus) · [Русский](RU-UO-Commands-10#entry-api-uo-getarstatus) · [English](EN-UO-Commands-08#entry-api-uo-getarstatus) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getarstatus) · [Français](FR-UO-Commands-09#entry-api-uo-getarstatus) · [Italiano](IT-UO-Commands-08#entry-api-uo-getarstatus) · [Español](ES-UO-Commands-08#entry-api-uo-getarstatus) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarstatus) · [日本語](JA-UO-Commands-09#entry-api-uo-getarstatus) · [한국어](KO-UO-Commands-09#entry-api-uo-getarstatus)

<a name="entry-api-uo-getarstatus-uogetarstatus"></a>
## UO.GetARStatus

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getarstatus-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetARStatus();
```

Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du client global.

<a name="entry-api-uo-getarstatus-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getarstatus-valeur-de-retour"></a>
### Valeur de retour

int 1 — la reconnexion automatique est activée ; 0 — désactivé.

<a name="entry-api-uo-getarstatus-comportement"></a>
### Comportement

- SessionControl.AutoReconnect est prioritaire. Si SessionControl est manquant, Settings.GlobalSettings.Reconnect est utilisé. Il s'agit d'un paramètre et non de l'état de la connexion actuelle ou du nombre de tentatives.

<a name="entry-api-uo-getarstatus-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getarstatus-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetARStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getarstatus-1-paramètres-de-lecture---script-direct"></a>
#### 1. Paramètres de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- La lecture ne se connecte pas.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-getarstatus-2-mapper-à-la-connexion---fonction-de-script"></a>
#### 2. Mapper à la connexion - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le paramètre AR et la connexion réelle sont deux valeurs distinctes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

<a name="entry-api-uo-getarstatus-3-connexion-manuelle-lorsque-ar-est-désactivé---classe-de-scénario"></a>
#### 3. Connexion manuelle lorsque AR est désactivé - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Connect autorisé manuellement lorsque la reconnexion automatique est désactivée.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarstatus-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getarstatus-uogetarstatus--uogetarstatus"></a>
#### `UO.GetARStatus()` — `UO.GetARStatus()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-75e69258751b6f16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](FR-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getabilityid"></a>

[Українська](UO-Commands-10#entry-api-uo-getabilityid) · [Русский](RU-UO-Commands-10#entry-api-uo-getabilityid) · [English](EN-UO-Commands-08#entry-api-uo-getabilityid) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getabilityid) · [Français](FR-UO-Commands-09#entry-api-uo-getabilityid) · [Italiano](IT-UO-Commands-08#entry-api-uo-getabilityid) · [Español](ES-UO-Commands-08#entry-api-uo-getabilityid) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getabilityid) · [日本語](JA-UO-Commands-09#entry-api-uo-getabilityid) · [한국어](KO-UO-Commands-09#entry-api-uo-getabilityid)

<a name="entry-api-uo-getabilityid-uogetabilityid"></a>
## UO.GetAbilityID

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getabilityid-signatures-c"></a>
### Signatures C

```csharp
int UO.GetAbilityID(object? abilityName);
```

Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.

<a name="entry-api-uo-getabilityid-paramètres"></a>
### Paramètres

- `abilityName` - string : nom AbilityData, enum Nom de la capacité ou décimal ID. Les espaces/ponctuations sont supprimés lors de la comparaison des noms et ne sont pas sensibles à la casse.

<a name="entry-api-uo-getabilityid-valeur-de-retour"></a>
### Valeur de retour

int 1..AbilityData.Abilities.Length - capacité connue ; 0 est un nom inconnu, une chaîne normalisée vide ou un ID numérique en dehors du répertoire.

<a name="entry-api-uo-getabilityid-comportement"></a>
### Comportement

- ResolveClassicUOAbilityId analyse d'abord la décimale int, puis compare le répertoire normalisé et les noms d'énumération. La commande n'active pas la capacité et ne vérifie pas la compatibilité avec l'arme actuelle.

<a name="entry-api-uo-getabilityid-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getabilityid-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetAbilityID("Armor Ignore");
UO.Print("GetAbilityID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getabilityid-1-résoudre-le-nom---script-direct"></a>
#### 1. Résoudre le nom - script direct

**Paramètres et déroulement de l’exécution :**

- Le nombre représente le ID du catalogue, pas l'utilisation de la capacité.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

<a name="entry-api-uo-getabilityid-2-chaîne-numérique---fonction-de-script"></a>
#### 2. Chaîne numérique - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La ligne 1 parcourt le chemin numérique du résolveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

<a name="entry-api-uo-getabilityid-3-nom-inconnu---classe-de-script"></a>
#### 3. Nom inconnu - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un nom manquant renvoie 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getabilityid-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getabilityid-uogetabilityidabilityname--uogetabilityidstring"></a>
#### `UO.GetAbilityID(abilityName)` — `UO.GetAbilityID(String)`

**Paramètres:** `abilityName` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityID`](FR-Runtime-Helpers-0#helper-0e5061fdd3cabbf7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](FR-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getabilityname"></a>

[Українська](UO-Commands-10#entry-api-uo-getabilityname) · [Русский](RU-UO-Commands-10#entry-api-uo-getabilityname) · [English](EN-UO-Commands-08#entry-api-uo-getabilityname) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getabilityname) · [Français](FR-UO-Commands-09#entry-api-uo-getabilityname) · [Italiano](IT-UO-Commands-08#entry-api-uo-getabilityname) · [Español](ES-UO-Commands-08#entry-api-uo-getabilityname) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getabilityname) · [日本語](JA-UO-Commands-09#entry-api-uo-getabilityname) · [한국어](KO-UO-Commands-09#entry-api-uo-getabilityname)

<a name="entry-api-uo-getabilityname-uogetabilityname"></a>
## UO.GetAbilityName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getabilityname-signatures-c"></a>
### Signatures C

```csharp
string UO.GetAbilityName(object? abilityId);
```

Renvoie le nom de la capacité d'une arme depuis son répertoire ID.

<a name="entry-api-uo-getabilityname-paramètres"></a>
### Paramètres

- `abilityId` - int : l'indexation ID commence par 1 ; le pont indique AbilityData.Abilities[abilityId-1].

<a name="entry-api-uo-getabilityname-valeur-de-retour"></a>
### Valeur de retour

string nom du répertoire. Pour ID inférieur à 1 ou supérieur à la longueur du répertoire, une chaîne vide est renvoyée.

<a name="entry-api-uo-getabilityname-comportement"></a>
### Comportement

- La lecture est locale et n'active pas la capacité. ID du catalogue ne signifie pas que la capacité est présente dans l'arme actuelle.

<a name="entry-api-uo-getabilityname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getabilityname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetAbilityName(1);
UO.Print("GetAbilityName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getabilityname-1-prénom---écriture-directe"></a>
#### 1. Prénom - écriture directe

**Paramètres et déroulement de l’exécution :**

- ID 1 correspond au premier élément du répertoire.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

<a name="entry-api-uo-getabilityname-2-résolution-inversée---fonction-script"></a>
#### 2. Résolution inversée - fonction script

**Paramètres et déroulement de l’exécution :**

- Le nom est renvoyé en fonction de ID trouvé par le résolveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getabilityname-3-id-invalide---classe-de-script"></a>
#### 3. ID invalide - classe de script

**Paramètres et déroulement de l’exécution :**

- ID 0 renvoie une chaîne de longueur 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getabilityname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getabilityname-uogetabilitynameabilityid--uogetabilitynameinteger"></a>
#### `UO.GetAbilityName(abilityId)` — `UO.GetAbilityName(Integer)`

**Paramètres:** `abilityId` (Integer)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityName`](FR-Runtime-Helpers-9#helper-9002e05dbd940310).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`](FR-Runtime-Helpers-B#helper-b4d930f8bd468b22): `bridge.GetAbilityName(abilityId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getactiveability"></a>

[Українська](UO-Commands-10#entry-api-uo-getactiveability) · [Русский](RU-UO-Commands-10#entry-api-uo-getactiveability) · [English](EN-UO-Commands-08#entry-api-uo-getactiveability) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getactiveability) · [Français](FR-UO-Commands-09#entry-api-uo-getactiveability) · [Italiano](IT-UO-Commands-08#entry-api-uo-getactiveability) · [Español](ES-UO-Commands-08#entry-api-uo-getactiveability) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getactiveability) · [日本語](JA-UO-Commands-09#entry-api-uo-getactiveability) · [한국어](KO-UO-Commands-09#entry-api-uo-getactiveability)

<a name="entry-api-uo-getactiveability-uogetactiveability"></a>
## UO.GetActiveAbility

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getactiveability-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetActiveAbility();
```

Lit le nom de la capacité de combat activée de votre personnage.

<a name="entry-api-uo-getactiveability-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getactiveability-valeur-de-retour"></a>
### Valeur de retour

string est le nom anglais de la capacité activée, par exemple Armor Ignore. Chaîne "0" si aucune capacité n'est activée ou si un personnage est manquant. Ce n'est pas un int 0, ni une capacité ID, ni une confirmation d'un coup réussi.

<a name="entry-api-uo-getactiveability-comportement"></a>
### Comportement

- Les drapeaux PrimaryAbility/SecondaryAbility du caractère courant sont lus. Si les deux sont actifs, la capacité principale est choisie. L'indicateur d'activité est supprimé du numéro avant la recherche du nom.
- Les données sont lues localement ; le getter lui-même n'active pas la capacité et ne consomme pas de mana. Après l'attaque, le serveur peut supprimer l'activation.

<a name="entry-api-uo-getactiveability-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getactiveability-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetActiveAbility();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getactiveability-1-montrer-la-capacité-active---script-direct"></a>
#### 1. Montrer la capacité active - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; le caractère du client actuel est lu.
- S'il n'y a pas d'activation, la chaîne 0 est imprimée.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

<a name="entry-api-uo-getactiveability-2-activez-une-capacité-principale-uniquement-sil-ny-en-a-pas---fonction-de-script"></a>
#### 2. Activez une capacité principale uniquement s'il n'y en a pas - fonction de script

**Paramètres et déroulement de l’exécution :**

- La comparaison se fait avec la chaîne 0. UsePrimaryAbility est appelé séparément.
- Il s'agit d'une demande d'activation et non d'une preuve d'une frappe réussie. La disponibilité dépend des armes et des règles du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getactiveability-3-convertir-le-nom-en-capacités-id---classe-de-script"></a>
#### 3. Convertir le nom en capacités ID - Classe de script

**Paramètres et déroulement de l’exécution :**

- GetAbilityID reçoit le nom renvoyé par le getter.
- La capacité ID n'est pas l'arme ou le personnage serial. Premièrement, l’absence de capacité active est exclue.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getactiveability-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getactiveability-uogetactiveability--uogetactiveability"></a>
#### `UO.GetActiveAbility()` — `UO.GetActiveAbility()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-6813cf6c5db7e5e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](FR-Runtime-Helpers-5#helper-5f723db2a74adbab): `bridge.GetActiveAbility()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getalive"></a>

[Українська](UO-Commands-10#entry-api-uo-getalive) · [Русский](RU-UO-Commands-10#entry-api-uo-getalive) · [English](EN-UO-Commands-08#entry-api-uo-getalive) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getalive) · [Français](FR-UO-Commands-09#entry-api-uo-getalive) · [Italiano](IT-UO-Commands-08#entry-api-uo-getalive) · [Español](ES-UO-Commands-09#entry-api-uo-getalive) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getalive) · [日本語](JA-UO-Commands-09#entry-api-uo-getalive) · [한국어](KO-UO-Commands-09#entry-api-uo-getalive)

<a name="entry-api-uo-getalive-uogetalive"></a>
## UO.GetAlive

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getalive-signatures-c"></a>
### Signatures C

```csharp
int UO.GetAlive();
int UO.GetAlive(object? value);
```

Vérifie la présence d'un objet sans signe de mort.

<a name="entry-api-uo-getalive-paramètres"></a>
### Paramètres

- `value` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-getalive-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - le serial positif existe et n'est pas marqué comme mort. Le fameux item donne aussi 1 : ce n'est pas le filtre mobile. Un objet mort/manquant donne 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-getalive-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-getalive-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getalive-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetAlive();
UO.Print("GetAlive: " + Convert.ToString(result));
```

<a name="entry-api-uo-getalive-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.GetAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getalive-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getalive-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.GetAlive();
        await Delay(500);
        var after = UO.GetAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getalive-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getalive-uogetalive--uogetalive"></a>
#### `UO.GetAlive()` — `UO.GetAlive()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](FR-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-8#helper-8da1f65e2c8e3fd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](FR-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](FR-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getalive-uogetalivevalue--uogetaliveany"></a>
#### `UO.GetAlive(value)` — `UO.GetAlive(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](FR-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-5#helper-5c52139ed5d02e16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](FR-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](FR-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getaltname"></a>

[Українська](UO-Commands-10#entry-api-uo-getaltname) · [Русский](RU-UO-Commands-10#entry-api-uo-getaltname) · [English](EN-UO-Commands-08#entry-api-uo-getaltname) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getaltname) · [Français](FR-UO-Commands-09#entry-api-uo-getaltname) · [Italiano](IT-UO-Commands-09#entry-api-uo-getaltname) · [Español](ES-UO-Commands-09#entry-api-uo-getaltname) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getaltname) · [日本語](JA-UO-Commands-09#entry-api-uo-getaltname) · [한국어](KO-UO-Commands-09#entry-api-uo-getaltname)

<a name="entry-api-uo-getaltname-uogetaltname"></a>
## UO.GetAltName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getaltname-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetAltName(object? objID);
```

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.

<a name="entry-api-uo-getaltname-paramètres"></a>
### Paramètres

- `objID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

<a name="entry-api-uo-getaltname-valeur-de-retour"></a>
### Valeur de retour

string — texte du champ Titre pour Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Il ne s'agit pas de serial, d'un nom complet ou d'un tableau de propriétés. GetAltName utilise le même champ que GetTitle.

<a name="entry-api-uo-getaltname-comportement"></a>
### Comportement

- L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject seul ; la réponse arrive de manière asynchrone.
- Une chaîne vide est également acceptable pour un caractère existant. La vérification Exists répond à une autre question : si l'objet est chargé.
- Dans cette implémentation, le nom alternatif est mappé au champ Titre du personnage.

<a name="entry-api-uo-getaltname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getaltname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getaltname-1-titre-de-votre-personnage---script-direct"></a>
#### 1. Titre de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=self — caractère du client actuel.
- title contient uniquement le titre ; un champ vide ne signifie pas une erreur de script.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="entry-api-uo-getaltname-2-vérifier-le-caractère-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le caractère sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
- La cible de l'élément n'a pas de champ Titre et donnera une chaîne vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getaltname-3-demander-le-nom-avant-de-lire---classe-de-script"></a>
#### 3. Demander le nom avant de lire - classe de script

**Paramètres et déroulement de l’exécution :**

- 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas un paramètre getter.
- Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des chaînes vides.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getaltname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getaltname-uogetaltnameobjid--uogetaltnameany"></a>
#### `UO.GetAltName(objID)` — `UO.GetAltName(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-05c7e88d15fedf6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](FR-Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarmor"></a>

[Українська](UO-Commands-10#entry-api-uo-getarmor) · [Русский](RU-UO-Commands-10#entry-api-uo-getarmor) · [English](EN-UO-Commands-08#entry-api-uo-getarmor) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getarmor) · [Français](FR-UO-Commands-09#entry-api-uo-getarmor) · [Italiano](IT-UO-Commands-09#entry-api-uo-getarmor) · [Español](ES-UO-Commands-09#entry-api-uo-getarmor) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarmor) · [日本語](JA-UO-Commands-09#entry-api-uo-getarmor) · [한국어](KO-UO-Commands-09#entry-api-uo-getarmor)

<a name="entry-api-uo-getarmor-uogetarmor"></a>
## UO.GetArmor

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getarmor-signatures-c"></a>
### Signatures C

```csharp
int UO.GetArmor();
```

Lit le champ de résistance du personnage actuel : armure physique/résistance.

<a name="entry-api-uo-getarmor-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getarmor-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getarmor-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PhysicalResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- PhysicalResistance - champ armure/statut du serveur : le serveur classique peut transmettre l'indice d'armure, et les règles avec résistances peuvent transmettre une résistance physique. API ne convertit pas de l'un à l'autre et ne calcule pas le pourcentage de réduction des dégâts. Armor et les alias physiques lisent le même champ.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getarmor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getarmor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetArmor();
UO.Print("GetArmor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getarmor-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetArmor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getarmor-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetArmor();
    await Delay(500);
    var after = UO.GetArmor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getarmor-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetArmor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarmor-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getarmor-uogetarmor--uogetarmor"></a>
#### `UO.GetArmor()` — `UO.GetArmor()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`](FR-Runtime-Helpers-C#helper-c5e273cf908a5395).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](FR-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarraylength"></a>

[Українська](UO-Commands-10#entry-api-uo-getarraylength) · [Русский](RU-UO-Commands-10#entry-api-uo-getarraylength) · [English](EN-UO-Commands-08#entry-api-uo-getarraylength) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getarraylength) · [Français](FR-UO-Commands-09#entry-api-uo-getarraylength) · [Italiano](IT-UO-Commands-09#entry-api-uo-getarraylength) · [Español](ES-UO-Commands-09#entry-api-uo-getarraylength) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarraylength) · [日本語](JA-UO-Commands-09#entry-api-uo-getarraylength) · [한국어](KO-UO-Commands-09#entry-api-uo-getarraylength)

<a name="entry-api-uo-getarraylength-uogetarraylength"></a>
## UO.GetArrayLength

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getarraylength-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetArrayLength(object? arg);
```

Compte les cellules du tableau immédiat pour une itération limitée et une lecture d'index sécurisée.

<a name="entry-api-uo-getarraylength-paramètres"></a>
### Paramètres

<a name="entry-api-uo-getarraylength-valeur-de-retour"></a>
### Valeur de retour

int >= 0. Un Array vide et une valeur d'un autre type donnent 0 : le résultat seul ne peut pas vérifier le type. Il s'agit d'une quantité, pas de bool ni du dernier indice.

<a name="entry-api-uo-getarraylength-comportement"></a>
### Comportement

- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.
- Vérifie le type de valeur et lit Array.Length sans parcourir ni additionner. déclarer les valeurs des variables (2) crée trois cellules, index 0..2, y compris les vides.
- Les éléments imbriqués ne sont pas comptés de manière récursive. Pour une chaîne, il y a Len, pour List/Dictionary, il y a leur Count. UO.GetArrayLength est un nom compatible pour le même chèque local.

<a name="entry-api-uo-getarraylength-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getarraylength-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetArrayLength(new[] { 10, 20, 30 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getarraylength-1-ajouter-des-quantités-à-partir-dune-liste-limitée---script-direct"></a>
#### 1. Ajouter des quantités à partir d'une liste limitée - script direct

**Paramètres et déroulement de l’exécution :**

- déclarer les montants variables (2) crée trois entrées. La boucle parcourt les indices 0..2 et renvoie 150. Les quantités sont ajoutées par cycle et non par ArrayLength.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

<a name="entry-api-uo-getarraylength-2-compter-séparément-les-points-et-les-champs-de-coordonnées---fonction-de-script"></a>
#### 2. Compter séparément les points et les champs de coordonnées - fonction de script

**Paramètres et déroulement de l’exécution :**

- Il y a deux points du tableau sur l'itinéraire, chacun avec trois cellules de coordonnées. Le résultat est 2|3, pas six. Le personnage ne bouge pas.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

<a name="entry-api-uo-getarraylength-3-vérifier-le-premier-index---classe-de-script"></a>
#### 3. Vérifier le premier index - Classe de script

**Paramètres et déroulement de l’exécution :**

- La ligne donne 0 ; Main ne renvoie aucune route avant d'accéder à l'index. La vérification convient également à un tableau vide, mais ne fait pas de distinction entre ces cas.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarraylength-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getarraylength-uogetarraylengtharg--uogetarraylengthany"></a>
#### `UO.GetArrayLength(arg)` — `UO.GetArrayLength(Any)`

**Paramètres:** `arg` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InternalSubrutines.GetArrayLength`](FR-Runtime-Helpers-E#helper-ee0f76bf3ef1645f).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getautobuydelay"></a>

<a name="entry-api-uo-getautobuydelay-uo-getautobuydelay"></a>
<a name="entry-api-uo-getautobuydelay-uogetautobuydelay"></a>
## UO.GetAutoBuyDelay

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-getautobuydelay)

[Українська](UO-Topic-shops-vendors#uo-getautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-getautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

<a name="entry-api-uo-getautobuydelay-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetAutoBuyDelay();
```

<a name="entry-api-uo-getautobuydelay-rôle"></a>
### Rôle

délai des achats automatiques.

<a name="entry-api-uo-getautobuydelay-paramètres"></a>
### Paramètres

Aucun paramètre.

<a name="entry-api-uo-getautobuydelay-valeur-renvoyée"></a>
### Valeur renvoyée

`dynamic` → CLR `int`.

Valeur initiale: `3`.

<a name="entry-api-uo-getautobuydelay-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-getautobuydelay-comportement-réel"></a>
### Comportement réel

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-getautobuydelay-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-getautobuydelay-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,GetAutoBuyDelay
```


<a name="entry-api-uo-getautoselldelay"></a>

<a name="entry-api-uo-getautoselldelay-uo-getautoselldelay"></a>
<a name="entry-api-uo-getautoselldelay-uogetautoselldelay"></a>
## UO.GetAutoSellDelay

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-getautoselldelay)

[Українська](UO-Topic-shops-vendors#uo-getautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-getautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

<a name="entry-api-uo-getautoselldelay-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetAutoSellDelay();
```

<a name="entry-api-uo-getautoselldelay-rôle"></a>
### Rôle

délai des ventes automatiques.

<a name="entry-api-uo-getautoselldelay-paramètres"></a>
### Paramètres

Aucun paramètre.

<a name="entry-api-uo-getautoselldelay-valeur-renvoyée"></a>
### Valeur renvoyée

`dynamic` → CLR `int`.

Valeur initiale: `3`.

<a name="entry-api-uo-getautoselldelay-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-getautoselldelay-comportement-réel"></a>
### Comportement réel

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-getautoselldelay-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-getautoselldelay-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,GetAutoSellDelay
```


<a name="entry-api-uo-getbuffbarinfo"></a>

[Українська](UO-Commands-10#entry-api-uo-getbuffbarinfo) · [Русский](RU-UO-Commands-10#entry-api-uo-getbuffbarinfo) · [English](EN-UO-Commands-08#entry-api-uo-getbuffbarinfo) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Français](FR-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Italiano](IT-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Español](ES-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getbuffbarinfo) · [日本語](JA-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [한국어](KO-UO-Commands-09#entry-api-uo-getbuffbarinfo)

<a name="entry-api-uo-getbuffbarinfo-uogetbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getbuffbarinfo-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetBuffBarInfo();
```

Renvoie un instantané des icônes de buff du personnage actuel.

<a name="entry-api-uo-getbuffbarinfo-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getbuffbarinfo-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes de format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 pour Timer=uint.MaxValue ; sinon max(0,Timer-Time.Ticks). Aucun caractère/icône – tableau vide.

<a name="entry-api-uo-getbuffbarinfo-comportement"></a>
### Comportement

- Les données sont extraites de Player.BuffIcons.Values, sans requête au serveur. La valeur remainingMilliseconds fait référence au temporisateur client et peut être obsolète ; -1 désigne une minuterie indéfinie, pas une erreur. Le texte peut contenir | caractères, il ne devrait donc pas contenir exactement quatre mots simples.

<a name="entry-api-uo-getbuffbarinfo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getbuffbarinfo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getbuffbarinfo-1-afficher-un-instantané-de-la-barre-de-buffs---script-direct"></a>
#### 1. Afficher un instantané de la barre de buffs - script direct

**Paramètres et déroulement de l’exécution :**

- Chaque ligne contient type, graphic, le reste de la minuterie et le texte.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getbuffbarinfo-2-nombre-de-buffs-connus---fonction-script"></a>
#### 2. Nombre de buffs connus - fonction script

**Paramètres et déroulement de l’exécution :**

- La taille reflète les icônes client actuelles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getbuffbarinfo-3-nouvelle-photo-après-une-pause---cours-de-script"></a>
#### 3. Nouvelle photo après une pause - cours de script

**Paramètres et déroulement de l’exécution :**

- Le nouvel appel relit l'ensemble en cours ; l'ancien tableau reste un instantané.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getbuffbarinfo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](FR-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcharslistforshard"></a>

[Українська](UO-Commands-10#entry-api-uo-getcharslistforshard) · [Русский](RU-UO-Commands-10#entry-api-uo-getcharslistforshard) · [English](EN-UO-Commands-08#entry-api-uo-getcharslistforshard) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Français](FR-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Español](ES-UO-Commands-09#entry-api-uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcharslistforshard) · [日本語](JA-UO-Commands-09#entry-api-uo-getcharslistforshard) · [한국어](KO-UO-Commands-09#entry-api-uo-getcharslistforshard)

<a name="entry-api-uo-getcharslistforshard-uogetcharslistforshard"></a>
## UO.GetCharsListForShard

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getcharslistforshard-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetCharsListForShard();
```

Renvoie les noms de caractères de la partition actuelle connus du client.

<a name="entry-api-uo-getcharslistforshard-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getcharslistforshard-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes. Il n'y a aucun nom connu et le caractère actuel est un tableau vide.

<a name="entry-api-uo-getcharslistforshard-comportement"></a>
### Comportement

- La session du gestionnaire lit SessionControl.Characters. En mode autonome, LastCharacterManager est utilisé en premier pour le compte/serveur ; si la liste est vide, lisez LoginScene. Caractères sans noms vides ; alors le Player.Name actuel est utilisé comme seul élément.
- Ce sont des noms localement connus ; la commande ne demande pas une liste complète au serveur et ne garantit pas la fraîcheur du cache.

<a name="entry-api-uo-getcharslistforshard-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getcharslistforshard-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcharslistforshard-1-imprimer-les-noms---script-direct"></a>
#### 1. Imprimer les noms - script direct

**Paramètres et déroulement de l’exécution :**

- La boucle fonctionne sur un véritable tableau de noms connus.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getcharslistforshard-2-prénom-connu--fonction-de-script"></a>
#### 2. Prénom connu – Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'index 0 n'est utilisé que pour un tableau non vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcharslistforshard-3-nombre-de-noms---classe-de-script"></a>
#### 3. Nombre de noms - classe de script

**Paramètres et déroulement de l’exécution :**

- La taille de la liste n'indique pas le nombre d'emplacements de compte sur le serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcharslistforshard-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](FR-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcliloc"></a>

[Українська](UO-Commands-10#entry-api-uo-getcliloc) · [Русский](RU-UO-Commands-11#entry-api-uo-getcliloc) · [English](EN-UO-Commands-08#entry-api-uo-getcliloc) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcliloc) · [Français](FR-UO-Commands-09#entry-api-uo-getcliloc) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcliloc) · [Español](ES-UO-Commands-09#entry-api-uo-getcliloc) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcliloc) · [日本語](JA-UO-Commands-09#entry-api-uo-getcliloc) · [한국어](KO-UO-Commands-09#entry-api-uo-getcliloc)

<a name="entry-api-uo-getcliloc-uogetcliloc"></a>
## UO.GetCliloc

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getcliloc-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetCliloc(object? objID);
```

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.

<a name="entry-api-uo-getcliloc-paramètres"></a>
### Paramètres

- `objID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

<a name="entry-api-uo-getcliloc-valeur-de-retour"></a>
### Valeur de retour

string — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Chaîne vide si ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; le cliloc numérique ID et les paramètres sont renvoyés par GetTooltipRec.

<a name="entry-api-uo-getcliloc-comportement"></a>
### Comportement

- Si l'entrée existe déjà dans OPL, son texte est renvoyé immédiatement. S'il n'y a pas d'entrée, une demande de propriété est envoyée et une réponse est attendue jusqu'à 200 ms avec une vérification toutes les 10 ms. Une pause ne garantit pas une réponse.
- Nous avons besoin d'un objet accessible et d'une prise en charge des propriétés par le serveur. Un résultat vide n'est pas une preuve de l'absence de l'objet : utilisez Exists seul.
- Le texte peut contenir du balisage du serveur. N'analysez pas les propriétés numériques par position de ligne ; utilisez GetTooltipRec pour cela.

<a name="entry-api-uo-getcliloc-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getcliloc-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetCliloc("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcliloc-1-propriétés-dun-objet-dans-un-sac-à-dos---script-direct"></a>
#### 1. Propriétés d'un objet dans un sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- FindType : or 0x0EED, n'importe quel hue=-1, contenu direct backpack. ObjID=élément - trouvé serial.
- Le résultat du getter est le texte, pas la quantité d'or. Pour la quantité, utilisez FindCount(article).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcliloc-2-gérer-aucune-réponse---fonction-de-script"></a>
#### 2. Gérer aucune réponse - Fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=lasttarget doit pointer vers l'objet souhaité.
- Une chaîne vide est traitée séparément ; Il n’est pas nécessaire de répéter automatiquement la demande dans une boucle sans fin.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetCliloc("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcliloc-3-enregistrer-le-texte-jusquà-la-prochaine-action---classe-de-script"></a>
#### 3. Enregistrer le texte jusqu'à la prochaine action - classe de script

**Paramètres et déroulement de l’exécution :**

- id et save sont des variables distinctes : le ID unique de l'objet et un instantané de son texte.
- enregistré ne changera pas automatiquement si les propriétés sur le serveur changent ultérieurement.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcliloc-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getcliloc-uogetclilocobjid--uogetclilocany"></a>
#### `UO.GetCliloc(objID)` — `UO.GetCliloc(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-c73e33b424a5fa35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](FR-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getclilocbyid"></a>

[Українська](UO-Commands-10#entry-api-uo-getclilocbyid) · [Русский](RU-UO-Commands-11#entry-api-uo-getclilocbyid) · [English](EN-UO-Commands-08#entry-api-uo-getclilocbyid) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getclilocbyid) · [Français](FR-UO-Commands-09#entry-api-uo-getclilocbyid) · [Italiano](IT-UO-Commands-09#entry-api-uo-getclilocbyid) · [Español](ES-UO-Commands-09#entry-api-uo-getclilocbyid) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getclilocbyid) · [日本語](JA-UO-Commands-09#entry-api-uo-getclilocbyid) · [한국어](KO-UO-Commands-09#entry-api-uo-getclilocbyid)

<a name="entry-api-uo-getclilocbyid-uogetclilocbyid"></a>
## UO.GetClilocByID

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getclilocbyid-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetClilocByID(object? clilocID, object? @params);
```

Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.

<a name="entry-api-uo-getclilocbyid-paramètres"></a>
### Paramètres

- `clilocID` - Obligatoire int - ID d'un message localisé, pas serial d'un objet et non graphic. Par exemple, le numéro de la ligne[0] du résultat GetTooltipRec.
- `params` — Tableau obligatoire<string> de substitutions dans l'ordre ~1_...~, ~2_...~. Une valeur scalaire est autorisée : elle devient un tableau d'une chaîne. Pour un modèle sans paramètres, vous pouvez passer une chaîne vide. L'élément #number fait référence à un autre cliloc. Les éléments sont convertis en chaînes ; Il est préférable de passer des chaînes explicitement.

<a name="entry-api-uo-getclilocbyid-valeur-de-retour"></a>
### Valeur de retour

string — modèle traduit avec des substitutions de Params. S'il n'y a pas de chargeur cliloc, une chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de diagnostic MegaCliloc : manquant avec ce numéro et les paramètres substitués. Ne renvoie pas le cliloc ID ni un signe de réussite.

<a name="entry-api-uo-getclilocbyid-comportement"></a>
### Comportement

- Pour les propriétés de l'objet, d'abord GetTooltipRec(ObjID) : le numéro de message et l'objet sont différents ID. Pour le texte prêt à l'emploi de toutes les propriétés, utilisez GetTooltip(ObjID).

<a name="entry-api-uo-getclilocbyid-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getclilocbyid-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetClilocByID(1042971, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getclilocbyid-1-modèle-sans-caractères-génériques---script-direct"></a>
#### 1. Modèle sans caractères génériques - script direct

**Paramètres et déroulement de l’exécution :**

- ClilocID=1042971 — numéro d'exemple ; remplacez par ce dont vous avez besoin. Params est une chaîne vide transmise sous forme d'une seule valeur vide.
- Pour un modèle sans marqueurs génériques, un paramètre vide ne modifie pas le texte. Si le modèle attend des données, transmettez un tableau comme dans l'exemple suivant.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

<a name="entry-api-uo-getclilocbyid-2-passer-deux-valeurs---fonction-de-script"></a>
#### 2. Passer deux valeurs - fonction de script

**Paramètres et déroulement de l’exécution :**

- ClilocID=1042971 est un exemple de modèle. args[0] et args[1] occupent les positions des premier et deuxième paramètres.
- La déclaration de variable d'index[1] crée deux éléments : 0 à 1. Utilisez le modèle ID, qui attend des paramètres correspondants.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

<a name="entry-api-uo-getclilocbyid-3-traduire-le-premier-bien-immobilier---classe-de-script"></a>
#### 3. Traduire le premier bien immobilier - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier argument est les propriétés clilocID ; le second est son tableau prêt à l'emploi de Params.
- La présence d'au moins un enregistrement est vérifiée. Tous les paramètres sont reçus du serveur et transmis avec leur ID.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getclilocbyid-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getclilocbyid-uogetclilocbyidclilocid-params--uogetclilocbyidanyany"></a>
#### `UO.GetClilocByID(clilocID, params)` — `UO.GetClilocByID(Any,Any)`

**Paramètres:** `clilocID` (Any), `params` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-95f80075846420fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](FR-Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](FR-Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcoldresist"></a>

[Українська](UO-Commands-11#entry-api-uo-getcoldresist) · [Русский](RU-UO-Commands-11#entry-api-uo-getcoldresist) · [English](EN-UO-Commands-08#entry-api-uo-getcoldresist) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcoldresist) · [Français](FR-UO-Commands-09#entry-api-uo-getcoldresist) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcoldresist) · [Español](ES-UO-Commands-09#entry-api-uo-getcoldresist) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcoldresist) · [日本語](JA-UO-Commands-10#entry-api-uo-getcoldresist) · [한국어](KO-UO-Commands-09#entry-api-uo-getcoldresist)

<a name="entry-api-uo-getcoldresist-uogetcoldresist"></a>
## UO.GetColdResist

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getcoldresist-signatures-c"></a>
### Signatures C

```csharp
int UO.GetColdResist();
```

Lit le champ de résistance du personnage actuel : froid.

<a name="entry-api-uo-getcoldresist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getcoldresist-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getcoldresist-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.ColdResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getcoldresist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getcoldresist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetColdResist();
UO.Print("GetColdResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getcoldresist-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getcoldresist-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetColdResist();
    await Delay(500);
    var after = UO.GetColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getcoldresist-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcoldresist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getcoldresist-uogetcoldresist--uogetcoldresist"></a>
#### `UO.GetColdResist()` — `UO.GetColdResist()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`](FR-Runtime-Helpers-3#helper-382e3a79cf31bede).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](FR-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcolor"></a>

[Українська](UO-Commands-11#entry-api-uo-getcolor) · [Русский](RU-UO-Commands-11#entry-api-uo-getcolor) · [English](EN-UO-Commands-08#entry-api-uo-getcolor) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcolor) · [Français](FR-UO-Commands-09#entry-api-uo-getcolor) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcolor) · [Español](ES-UO-Commands-09#entry-api-uo-getcolor) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcolor) · [日本語](JA-UO-Commands-10#entry-api-uo-getcolor) · [한국어](KO-UO-Commands-09#entry-api-uo-getcolor)

<a name="entry-api-uo-getcolor-uogetcolor"></a>
## UO.GetColor

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getcolor-signatures-c"></a>
### Signatures C

```csharp
string UO.GetColor();
string UO.GetColor(object? id);
```

Lit l'objet hue et le formate sous forme de chaîne hexadécimale.

<a name="entry-api-uo-getcolor-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

<a name="entry-api-uo-getcolor-valeur-de-retour"></a>
### Valeur de retour

string de la forme "0x0481" - code hue/couleur, quatre chiffres hexadécimaux après 0x. Pour un objet manquant, "0x0000" est renvoyé ; le même code se produit pour un élément non peint. La couleur n'est pas graphic/type ou unique serial.

<a name="entry-api-uo-getcolor-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.

<a name="entry-api-uo-getcolor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getcolor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetColor("lastobject");
UO.Print("GetColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getcolor-1-découvrez-la-couleur-du-dernier-élément---script-direct"></a>
#### 1. Découvrez la couleur du dernier élément - script direct

**Paramètres et déroulement de l’exécution :**

- id=lastobject - dernier objet utilisé.
- Le résultat est déjà une chaîne hexadécimale et ne nécessite pas Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

<a name="entry-api-uo-getcolor-2-rechercher-un-objet-de-la-même-couleur---fonction-script"></a>
#### 2. Rechercher un objet de la même couleur - fonction script

**Paramètres et déroulement de l’exécution :**

- type et hue sont des caractéristiques différentes de l'échantillon ; FindType accepte les deux représentations hexadécimales.
- match - trouvé serial ou une chaîne vide. La couleur ne remplace pas type.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcolor-3-convertir-hue-en-entier-pour-comparaison--classe-de-script"></a>
#### 3. Convertir hue en entier pour comparaison – classe de script

**Paramètres et déroulement de l’exécution :**

- GetColor lit self ; Hex2Int convertit le texte hexadécimal en int.
- Le nul hue n'indique pas à lui seul si un personnage est présent dans le monde.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcolor-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getcolor-uogetcolor--uogetcolor"></a>
#### `UO.GetColor()` — `UO.GetColor()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](FR-Runtime-Helpers-A#helper-a117d7a67f05eab0).
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](FR-Runtime-Helpers-4#helper-49b7f200a40f5edb): `GetColor(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

<a name="entry-api-uo-getcolor-uogetcolorid--uogetcolorany"></a>
#### `UO.GetColor(id)` — `UO.GetColor(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](FR-Runtime-Helpers-4#helper-49b7f200a40f5edb).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcontent"></a>

[Українська](UO-Commands-11#entry-api-uo-getcontent) · [Русский](RU-UO-Commands-11#entry-api-uo-getcontent) · [English](EN-UO-Commands-08#entry-api-uo-getcontent) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcontent) · [Français](FR-UO-Commands-09#entry-api-uo-getcontent) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcontent) · [Español](ES-UO-Commands-09#entry-api-uo-getcontent) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcontent) · [日本語](JA-UO-Commands-10#entry-api-uo-getcontent) · [한국어](KO-UO-Commands-09#entry-api-uo-getcontent)

<a name="entry-api-uo-getcontent-uogetcontent"></a>
## UO.GetContent

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getcontent-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetContent(object? id);
```

Lit le contenu direct d'un conteneur ou d'objets chargés au sol.

<a name="entry-api-uo-getcontent-paramètres"></a>
### Paramètres

- `id` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type. Les lignes my/backpack sélectionnent le sac à dos. Seuls les terrains sélectionnés explicites 0, "0" ou "ground". Un alias inconnu, un sac à dos manquant, un ID négatif ou un type de valeur inapproprié génèrent un tableau vide.

<a name="entry-api-uo-getcontent-valeur-de-retour"></a>
### Valeur de retour

Tableau<int> - serial de chaque enfant direct. Pour ground/0 - articles hors conteneurs ; Les deux marques au sol normales 0 et 0xFFFFFFFF sont prises en compte. Sans entrées, un tableau vide est renvoyé. La liste contient ID, pas type et aucun calque.

<a name="entry-api-uo-getcontent-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Il n'y a pas de parcours récursif de sacs imbriqués, de tri à distance, de filtre Ignore ou FindDistance/FindVertical. L'instantané FindType habituel reste inchangé.
- Un coffre non ouvert peut paraître vide : l'absence de données reçues ne prouve pas que le serveur est vide. Utilisez d’abord le conteneur ouvert et attendez son contenu.

<a name="entry-api-uo-getcontent-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getcontent-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetContent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcontent-1-obtenir-la-taille-de-la-liste---script-direct"></a>
#### 1. Obtenir la taille de la liste - script direct

**Paramètres et déroulement de l’exécution :**

- ID="backpack" - le sac à dos du personnage actuel, éléments directement imbriqués uniquement.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas le montant du montant en piles. La liste vide donne 0.

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getcontent-2-parcourez-tous-les-éléments-trouvés-id---fonction-de-script"></a>
#### 2. Parcourez tous les éléments trouvés ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- ID="backpack" - le sac à dos du personnage actuel, éléments directement imbriqués uniquement.
- items[i] — numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetContent("backpack");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcontent-3-vérifier-le-premier-enregistrement-avant-de-lire---classe-de-script"></a>
#### 3. Vérifier le premier enregistrement avant de lire - Classe de script

**Paramètres et déroulement de l’exécution :**

- ID="backpack" - le sac à dos du personnage actuel, éléments directement imbriqués uniquement.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var items = UO.GetContent("backpack");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getcontent-4-obtenez-tous-les-éléments-de-terrain-téléchargés---script-direct"></a>
#### 4. Obtenez tous les éléments de terrain téléchargés - script direct

**Paramètres et déroulement de l’exécution :**

- ID="ground" sélectionne explicitement le sol. NPC/joueurs ne sont pas inclus dans cette liste.
- Le rayon de recherche ici n'est pas limité à FindDistance. Pour le filtre de type et de distance, il y a GetWorldItems(type, couleur, distance).

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcontent-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getcontent-uogetcontentid--uogetcontentany"></a>
#### `UO.GetContent(id)` — `UO.GetContent(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b1d6f5673537865d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](FR-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](FR-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcontextmenu"></a>

[Українська](UO-Commands-11#entry-api-uo-getcontextmenu) · [Русский](RU-UO-Commands-11#entry-api-uo-getcontextmenu) · [English](EN-UO-Commands-08#entry-api-uo-getcontextmenu) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcontextmenu) · [Français](FR-UO-Commands-09#entry-api-uo-getcontextmenu) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcontextmenu) · [Español](ES-UO-Commands-09#entry-api-uo-getcontextmenu) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcontextmenu) · [日本語](JA-UO-Commands-10#entry-api-uo-getcontextmenu) · [한국어](KO-UO-Commands-09#entry-api-uo-getcontextmenu)

<a name="entry-api-uo-getcontextmenu-uogetcontextmenu"></a>
## UO.GetContextMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getcontextmenu-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetContextMenu();
```

Lit les chaînes d'éléments du modèle de menu contextuel actuel.

<a name="entry-api-uo-getcontextmenu-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getcontextmenu-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes de ServerMenus.Context.GetBadNewbieItems(); s'il n'y a pas de modèle, un tableau vide.

<a name="entry-api-uo-getcontextmenu-comportement"></a>
### Comportement

- N'envoie pas RequestContextMenu et n'attend pas de réponse du serveur. Pour obtenir un nouveau menu, demandez-le d'abord séparément et attendez que le modèle apparaisse. ClearContextMenu supprime le modèle après lecture.

<a name="entry-api-uo-getcontextmenu-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getcontextmenu-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcontextmenu-1-lire-le-menu-actuel---script-direct"></a>
#### 1. Lire le menu actuel - script direct

**Paramètres et déroulement de l’exécution :**

- Le modèle existant est lu.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getcontextmenu-2-demander-et-lire-plus-tard---fonction-de-script"></a>
#### 2. Demander et lire plus tard - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 500 ms - exemple de pause, pas une garantie de réponse du serveur ; un tableau vide est acceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getcontextmenu-3-instantané-avant-nettoyage---classe-de-script"></a>
#### 3. Instantané avant nettoyage - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le tableau enregistré ne disparaît pas après avoir effacé le modèle de menu.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcontextmenu-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getcontextmenu-uogetcontextmenu--uogetcontextmenu"></a>
#### `UO.GetContextMenu()` — `UO.GetContextMenu()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-5b1e5fe065df28d0).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](FR-Runtime-Helpers-5#helper-5aa8284336e1c877): `bridge.GetContextMenu()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdead"></a>

[Українська](UO-Commands-11#entry-api-uo-getdead) · [Русский](RU-UO-Commands-11#entry-api-uo-getdead) · [English](EN-UO-Commands-08#entry-api-uo-getdead) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getdead) · [Français](FR-UO-Commands-09#entry-api-uo-getdead) · [Italiano](IT-UO-Commands-09#entry-api-uo-getdead) · [Español](ES-UO-Commands-09#entry-api-uo-getdead) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getdead) · [日本語](JA-UO-Commands-10#entry-api-uo-getdead) · [한국어](KO-UO-Commands-09#entry-api-uo-getdead)

<a name="entry-api-uo-getdead-uogetdead"></a>
## UO.GetDead

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getdead-signatures-c"></a>
### Signatures C

```csharp
int UO.GetDead();
int UO.GetDead(object? value);
```

Vérifie la mort du personnage.

<a name="entry-api-uo-getdead-paramètres"></a>
### Paramètres

- `value` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-getdead-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsDead, 0 n'a aucun signe ou mobile est absent. HP=0 en soi ne signifie pas la mort.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-getdead-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-getdead-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getdead-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetDead();
UO.Print("GetDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdead-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.GetDead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdead-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdead-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.GetDead();
        await Delay(500);
        var after = UO.GetDead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdead-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getdead-uogetdead--uogetdead"></a>
#### `UO.GetDead()` — `UO.GetDead()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](FR-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-2#helper-25b0ad81b2febc54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getdead-uogetdeadvalue--uogetdeadany"></a>
#### `UO.GetDead(value)` — `UO.GetDead(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](FR-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-8#helper-8711857b1baa1674).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdex"></a>

[Українська](UO-Commands-11#entry-api-uo-getdex) · [Русский](RU-UO-Commands-11#entry-api-uo-getdex) · [English](EN-UO-Commands-08#entry-api-uo-getdex) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getdex) · [Français](FR-UO-Commands-09#entry-api-uo-getdex) · [Italiano](IT-UO-Commands-09#entry-api-uo-getdex) · [Español](ES-UO-Commands-09#entry-api-uo-getdex) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getdex) · [日本語](JA-UO-Commands-10#entry-api-uo-getdex) · [한국어](KO-UO-Commands-09#entry-api-uo-getdex)

<a name="entry-api-uo-getdex-uogetdex"></a>
## UO.GetDex

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getdex-signatures-c"></a>
### Signatures C

```csharp
int UO.GetDex();
int UO.GetDex(object? objID);
```

Lit l'agilité actuelle (Dexterity, DEX) du personnage.

<a name="entry-api-uo-getdex-paramètres"></a>
### Paramètres

- `objID` — ObjID sous la forme affichée uniquement, avec un argument : serial numéro de caractère, chaîne hexadécimale/0x, "self", "lasttarget" ou nom AddObject. Sélectionne un objet autre que graphic/type. Sans argument, le caractère actuel est lu.

<a name="entry-api-uo-getdex-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="entry-api-uo-getdex-comportement"></a>
### Comportement

- Sont pris en charge () pour self et (ObjID) pour un objet explicite. Il n'y a pas d'autres arguments facultatifs.
- Lit Player.Dexterity si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.
- ExecuteClientApiCompatibility.Arg résout d'abord le nom de l'objet, puis convertit le numéro. Une chaîne non numérique inconnue provoque une erreur de conversion, pas une cible. double est réduit à int, Array/void est réduit à 0. Pour sélectionner un caractère, utilisez le bon serial, pas de telles transformations.

<a name="entry-api-uo-getdex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getdex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetDex();
UO.Print("GetDex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdex-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.GetDex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-getdex-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetDex();
    await Delay(1000);
    var after = UO.GetDex();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getdex-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetDex();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getdex-4-sélectionnez-le-caractère-par-serial-et-le-nom-de-lobjet---script-direct"></a>
#### 4. Sélectionnez le caractère par serial et le nom de l'objet - script direct

**Paramètres et déroulement de l’exécution :**

- id est le résultat de UO.Self(), pas le type. AddObject stocke ID sous la forme statSubject sans portée car le deuxième argument est spécifié. Les deux appels sélectionnent le même caractère, mais les lectures ne sont pas atomiques.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetDex(id);
    var byName = UO.GetDex("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getdex-uogetdex--uogetdex"></a>
#### `UO.GetDex()` — `UO.GetDex()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDex]`](FR-Runtime-Helpers-A#helper-ab10d4cba05146e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](FR-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getdex-uogetdexobjid--uogetdexany"></a>
#### `UO.GetDex(objID)` — `UO.GetDex(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8f87827c430449b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`](FR-Runtime-Helpers-1#helper-12bac4ff36dd5626): `bridge.GetDexterity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](FR-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getdex": return new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdexterity"></a>

[Українська](UO-Commands-11#entry-api-uo-getdexterity) · [Русский](RU-UO-Commands-11#entry-api-uo-getdexterity) · [English](EN-UO-Commands-08#entry-api-uo-getdexterity) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getdexterity) · [Français](FR-UO-Commands-09#entry-api-uo-getdexterity) · [Italiano](IT-UO-Commands-09#entry-api-uo-getdexterity) · [Español](ES-UO-Commands-09#entry-api-uo-getdexterity) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getdexterity) · [日本語](JA-UO-Commands-10#entry-api-uo-getdexterity) · [한국어](KO-UO-Commands-09#entry-api-uo-getdexterity)

<a name="entry-api-uo-getdexterity-uogetdexterity"></a>
## UO.GetDexterity

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getdexterity-signatures-c"></a>
### Signatures C

```csharp
int UO.GetDexterity();
```

Lit l'agilité actuelle (Dexterity, DEX) du personnage.

<a name="entry-api-uo-getdexterity-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getdexterity-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="entry-api-uo-getdexterity-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Dexterity si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-getdexterity-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getdexterity-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetDexterity();
UO.Print("GetDexterity: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdexterity-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.GetDexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-getdexterity-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetDexterity();
    await Delay(1000);
    var after = UO.GetDexterity();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getdexterity-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetDexterity();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdexterity-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getdexterity-uogetdexterity--uogetdexterity"></a>
#### `UO.GetDexterity()` — `UO.GetDexterity()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDexterity]`](FR-Runtime-Helpers-8#helper-8cb3f404e4bef89a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](FR-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdir"></a>

<a name="entry-api-uo-getdir-uogetdir"></a>
## UO.GetDir

[Українська](UO-Topic-movement#uo-getdir) · [Русский](RU-UO-Topic-movement#uo-getdir) · [English](EN-UO-Topic-movement#uo-getdir) · [Deutsch](DE-UO-Topic-movement#uo-getdir) · [Français](FR-UO-Topic-movement#uo-getdir) · [Italiano](IT-UO-Topic-movement#uo-getdir) · [Español](ES-UO-Topic-movement#uo-getdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdir) · [日本語](JA-UO-Topic-movement#uo-getdir) · [한국어](KO-UO-Topic-movement#uo-getdir)

<a name="entry-api-uo-getdir-uo-getdir-signatures-c"></a>
<a name="entry-api-uo-getdir-signatures-c"></a>
### Signatures C

```csharp
int UO.GetDir();
int UO.GetDir(object? id);
```

Lit la direction du caractère à partir du modèle client.

<a name="entry-api-uo-getdir-uo-getdir-paramètres"></a>
<a name="entry-api-uo-getdir-paramètres"></a>
### Paramètres

- `id` — Objet facultatif uniquement dans les formes à paramètre unique spécifiées : serial nombre/chaîne hexadécimale, "self", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type. Sans argument, son propre caractère est lu. Avant de lire un autre objet, vérifiez UO.Exists ; un nom inconnu n'ouvre pas la portée.

<a name="entry-api-uo-getdir-uo-getdir-valeur-de-retour"></a>
<a name="entry-api-uo-getdir-valeur-de-retour"></a>
### Valeur de retour

int — direction mobile sans bit d'exécution : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour un mobile inconnu, 0 est renvoyé, ce qui signifie également le nord.

<a name="entry-api-uo-getdir-uo-getdir-comportement"></a>
<a name="entry-api-uo-getdir-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getdir-uo-getdir-scripts-c-autonomes"></a>
<a name="entry-api-uo-getdir-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getdir-uo-getdir-exemple-simple"></a>
<a name="entry-api-uo-getdir-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdir-uo-getdir-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
<a name="entry-api-uo-getdir-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La direction du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="entry-api-uo-getdir-uo-getdir-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
<a name="entry-api-uo-getdir-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetDir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdir-uo-getdir-3-lire-la-propriété-de-lobjet-sélectionné---classe-de-script"></a>
<a name="entry-api-uo-getdir-3-lire-la-propriété-de-lobjet-sélectionné---classe-de-script"></a>
#### 3. Lire la propriété de l'objet sélectionné - classe de script

**Paramètres et déroulement de l’exécution :**

- L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client. Graphic/type n'est pas transféré ici.
- Les données d'un autre objet peuvent être inconnues même si Exists est positif. Pour les coordonnées d'un article dans un sac, la position du conteneur est obtenue et non le point mondial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDir("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdir-uo-getdir-implémentation-de-la-commande"></a>
<a name="entry-api-uo-getdir-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getdir-uo-getdir-uogetdir--uogetdir"></a>
<a name="entry-api-uo-getdir-uogetdir--uogetdir"></a>
#### `UO.GetDir()` — `UO.GetDir()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](FR-Runtime-Helpers-F#helper-f980607d06f5862f).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](FR-Runtime-Helpers-F#helper-fd1142a34d004147): `GetDir("self")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDir() => GetDir("self");
```

<a name="entry-api-uo-getdir-uo-getdir-uogetdirid--uogetdirinteger"></a>
<a name="entry-api-uo-getdir-uogetdirid--uogetdirinteger"></a>
#### `UO.GetDir(id)` — `UO.GetDir(Integer)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](FR-Runtime-Helpers-5#helper-524e6476c4489f1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](FR-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => bridge.GetDir(id);
```

<a name="entry-api-uo-getdir-uo-getdir-uogetdirid--uogetdirstring"></a>
<a name="entry-api-uo-getdir-uogetdirid--uogetdirstring"></a>
#### `UO.GetDir(id)` — `UO.GetDir(String)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](FR-Runtime-Helpers-F#helper-fd1142a34d004147).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](FR-Runtime-Helpers-5#helper-524e6476c4489f1e): `GetDir(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDir(string id) => GetDir(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getdir-uo-getdirection"></a>


