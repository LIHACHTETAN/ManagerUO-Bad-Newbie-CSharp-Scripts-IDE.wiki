# Commandes UO 3

<a name="entry-api-uo-calcdir"></a>

<a name="entry-api-uo-calcdir-uocalcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="entry-api-uo-calcdir-uo-calcdir-signatures-c"></a>
<a name="entry-api-uo-calcdir-signatures-c"></a>
### Signatures C

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calcule la direction d'un point du monde à un autre. Le personnage ne bouge pas.

<a name="entry-api-uo-calcdir-uo-calcdir-paramètres"></a>
<a name="entry-api-uo-calcdir-paramètres"></a>
### Paramètres

- `xfrom` — Coordonnée X du point de départ.
- `yfrom` — Coordonnée Y du point de départ.
- `xto` — La coordonnée d'affectation X.
- `yto` — La coordonnée d'affectation Y.

<a name="entry-api-uo-calcdir-uo-calcdir-valeur-de-retour"></a>
<a name="entry-api-uo-calcdir-valeur-de-retour"></a>
### Valeur de retour

int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.

<a name="entry-api-uo-calcdir-uo-calcdir-comportement"></a>
<a name="entry-api-uo-calcdir-comportement"></a>
### Comportement

- Calculez uniquement les coordonnées : pas de lots, pas d'attente, pas de chargement de carte, pas de vérification d'obstacles, pas de Z, pas de carte du monde. L'équipe ne recherche pas de parcours praticable et ne garantit pas la réalisation de l'objectif. Les points doivent appartenir au même système de coordonnées ; éviter les obstacles peut allonger le chemin.
- Les quatre paramètres sont nécessaires. Envoyez les coordonnées mondiales int dans la plage documentée 0..65535. object ? dans la signature indique un adaptateur universel, pas le ID de l'article. Ces commandes n'ont pas de valeurs par défaut, de coordonnées à l'intérieur du coffre, de cinquième Z et de surcharge avec un seul objet.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

<a name="entry-api-uo-calcdir-uo-calcdir-scripts-c-autonomes"></a>
<a name="entry-api-uo-calcdir-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-calcdir-uo-calcdir-exemple-simple"></a>
<a name="entry-api-uo-calcdir-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-calcdir-uo-calcdir-1-calcul-direct---script-direct"></a>
<a name="entry-api-uo-calcdir-1-calcul-direct---script-direct"></a>
#### 1. Calcul direct - script direct

**Paramètres et déroulement de l’exécution :**

- Origine (100,100), destination (101,100) : X augmente, Y ne change pas. Retours principaux int 2 - est. La commande move n'est pas appelée.
- int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="entry-api-uo-calcdir-uo-calcdir-2-vérifier-correctement-le-résultat-est-une-fonction-du-script"></a>
<a name="entry-api-uo-calcdir-2-vérifier-correctement-le-résultat-est-une-fonction-du-script"></a>
#### 2. Vérifier correctement le résultat est une fonction du script

**Paramètres et déroulement de l’exécution :**

- Les deux points sont égaux (100,100). direction=100 signifie une correspondance, donc Main renvoie string "déjà là". À différents moments, une autre branche fonctionnera. C'est 100 qui est coché, pas true.
- int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-calcdir-uo-calcdir-3-analyse-complète-du-script---classe-de-script"></a>
<a name="entry-api-uo-calcdir-3-analyse-complète-du-script---classe-de-script"></a>
#### 3. Analyse complète du script - classe de script

**Paramètres et déroulement de l’exécution :**

- En passant de (20,20) à (19,21), X diminue, Y augmente : UO.CalcDir renvoie 5. RebuildDirection montre toutes les branches de cet algorithme et donne également 5. Principal renvoie "5:5". Les quatre paramètres assistants ont la même signification de coordonnées.
- int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-calcdir-uo-calcdir-implémentation-de-la-commande"></a>
<a name="entry-api-uo-calcdir-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-calcdir-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
<a name="entry-api-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**Paramètres:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](FR-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-calcdir-uo-cancelmove"></a>


<a name="entry-api-uo-callsub"></a>

[Українська](UO-Commands-03#entry-api-uo-callsub) · [Русский](RU-UO-Commands-03#entry-api-uo-callsub) · [English](EN-UO-Commands-02#entry-api-uo-callsub) · [Deutsch](DE-UO-Commands-03#entry-api-uo-callsub) · [Français](FR-UO-Commands-03#entry-api-uo-callsub) · [Italiano](IT-UO-Commands-03#entry-api-uo-callsub) · [Español](ES-UO-Commands-03#entry-api-uo-callsub) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-callsub) · [日本語](JA-UO-Commands-03#entry-api-uo-callsub) · [한국어](KO-UO-Commands-03#entry-api-uo-callsub)

<a name="entry-api-uo-callsub-uocallsub"></a>
## UO.CallSub

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-callsub-signatures-c"></a>
### Signatures C

```csharp
void UO.CallSub(object? subrutineName);
```

Lance le délégué C# précédemment enregistré dans l'exécution en cours via RegisterRoutine(nom, gestionnaire). L'appel rend le contrôle avant que l'assistant ne termine ; Une tâche enregistrée ne peut s'imposer à elle-même.

<a name="entry-api-uo-callsub-paramètres"></a>
### Paramètres

- `subrutineName` est le nom de chaîne donné par RegisterRoutine. Les espaces autour des bords sont supprimés ; Les recherches de noms enregistrés ne sont pas sensibles à la casse.

<a name="entry-api-uo-callsub-valeur-de-retour"></a>
### Valeur de retour

void - aucun résultat ; un nom inconnu CallSub provoque une erreur et la réexécution d'un nom déjà actif est ignorée.

<a name="entry-api-uo-callsub-comportement"></a>
### Comportement

`UO.FunRunning(name) == 0` peut aussi apparaître immédiatement après une demande d’annulation. Cela ne signifie pas que le callback précédent a terminé son bloc `finally`. Un autre `CallSub` ou `Exec` portant le même nom local est ignoré jusqu’à la fin réelle du worker précédent.

- L'inscription et les tâches appartiennent à la même exécution. Un autre personnage, profil ou exécution ultérieure possède son propre registre.
- RegisterRoutine accepte `Action`, `Func<Task>` ou un délégué avec un tableau d'arguments de chaîne pour Exec. La suppression de l'enregistrement n'exécute pas le code et empêche toute recherche ultérieure du nom.
- Le script principal doit rester actif tant que ses assistants sont nécessaires : une fois terminé, les tâches sont annulées et les inscriptions et abonnements sont libérés.
- FunRunning n'est pas un index de gestionnaire. GetScriptsList et GetScriptState décrivent des lancements de fichiers indépendants ; le rappel local ne reçoit pas d'index séparé.
- L'erreur de rappel est transmise au script principal lors de la prochaine vérification. Les boucles WaitAsync, UO.Wait et instrumentées C# prennent en charge la pause, l'annulation et le traitement de la file d'attente d'événements.

<a name="entry-api-uo-callsub-fichiers-c-téléchargés"></a>
### Fichiers C# téléchargés

En plus des délégués locaux, le gestionnaire actuel prend en charge les entrées C# explicitement chargées avec une clé comme Child.csx::Main. SubExists et FunRunning acceptent une telle clé ; CallSub exécute le fichier sans Args, et Exec("exec Child.csx::Main 'north gate' 42") passe Args. La clé avec des espaces est entourée de guillemets à l'intérieur de Exec. Un nom court unique est acceptable, un nom ambigu ne sélectionne pas un fichier au hasard. L'inscription locale est prioritaire. Un lancement de fichier a son propre contexte et sa propre durée de vie dans le monde/gestionnaire actuel ; les délégués locaux appartiennent à l'exécution qui les a inscrits.

<a name="entry-api-uo-callsub-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-callsub-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.CallSub("Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-callsub-1-démarrez-lobservateur-et-continuez-main---script-direct"></a>
#### 1. Démarrez l'observateur et continuez Main - script direct

**Paramètres et déroulement de l’exécution :**

- WeightWatch est le nom de la procédure ci-dessous. Main renvoie 77 sans attendre trois échantillons ; 77 est le résultat de Main, pas CallSub.
- Enregistrez l'exemple dans un fichier séparé, chargez-le dans IDE/manager et exécutez Main pour que le reste des procédures se retrouve dans le répertoire. WeightWatch/ManaWatch - procédures d'entraînement entièrement définies ici : trois mesures poids/mana avec un intervalle de UO.Wait(1000), c'est-à-dire 1000 ms, sorties uniquement à l'entrée dans le monde. Il ne s’agit pas d’une surveillance continue ; une pause peut prolonger le temps. Pour l'exemple avec deux tâches, le lancement simultané de procédures doit être autorisé.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-callsub-2-ne-pas-redémarrer-une-tâche-active-ou-suspendue---fonction-script"></a>
#### 2. Ne pas redémarrer une tâche active ou suspendue - fonction script

**Paramètres et déroulement de l’exécution :**

- StartIfIdle vérifie d'abord la définition, puis l'activité. false signifie que la demande n'a pas été envoyée. true signifie que seule la demande CallSub a été envoyée, et non la confirmation du début ou de l'achèvement.
- Enregistrez l'exemple dans un fichier séparé, chargez-le dans IDE/manager et exécutez Main pour que le reste des procédures se retrouve dans le répertoire. WeightWatch/ManaWatch - procédures d'entraînement entièrement définies ici : trois mesures poids/mana avec un intervalle de UO.Wait(1000), c'est-à-dire 1000 ms, sorties uniquement à l'entrée dans le monde. Il ne s’agit pas d’une surveillance continue ; une pause peut prolonger le temps. Pour l'exemple avec deux tâches, le lancement simultané de procédures doit être autorisé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
}

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-callsub-3-deux-observateurs-indépendants---classe-de-scénario"></a>
#### 3. Deux observateurs indépendants - Classe de scénario

**Paramètres et déroulement de l’exécution :**

- Le premier CallSub commence par WeightWatch, le second - ManaWatch. Les exécutions sont indépendantes et n'échangent pas de variables locales ; l'ordre de leur sortie n'est pas garanti.
- Enregistrez l'exemple dans un fichier séparé, chargez-le dans IDE/manager et exécutez Main pour que le reste des procédures se retrouve dans le répertoire. WeightWatch/ManaWatch - procédures d'entraînement entièrement définies ici : trois mesures poids/mana avec un intervalle de UO.Wait(1000), c'est-à-dire 1000 ms, sorties uniquement à l'entrée dans le monde. Il ne s’agit pas d’une surveillance continue ; une pause peut prolonger le temps. Pour l'exemple avec deux tâches, le lancement simultané de procédures doit être autorisé.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-callsub-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-callsub-uocallsubsubrutinename--uocallsubstring"></a>
#### `UO.CallSub(subrutineName)` — `UO.CallSub(String)`

**Paramètres:** `subrutineName` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](FR-Runtime-Helpers-C#helper-caa7d4eeab0ee40d).
- [`InjectionScript.Runtime.InjectionApiUO.CallSub`](FR-Runtime-Helpers-B#helper-b956df90f4c1f5ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](FR-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(subrutineName)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "CallSub":
                string called = Convert.ToString(arguments[0]) ?? "";
                if (Exists(called)) Start(called);
                else if (events is ICSharpScriptHost host && host.HasCSharpScript(called)) host.ExecuteCSharpScript("exec \"" + called + "\"");
                else throw new ArgumentException($"Register the C# routine or load a C# script entry named '{called}' before calling it.");
                return true;
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-canchangename"></a>

[Українська](UO-Commands-03#entry-api-uo-canchangename) · [Русский](RU-UO-Commands-03#entry-api-uo-canchangename) · [English](EN-UO-Commands-02#entry-api-uo-canchangename) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canchangename) · [Français](FR-UO-Commands-03#entry-api-uo-canchangename) · [Italiano](IT-UO-Commands-03#entry-api-uo-canchangename) · [Español](ES-UO-Commands-03#entry-api-uo-canchangename) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canchangename) · [日本語](JA-UO-Commands-03#entry-api-uo-canchangename) · [한국어](KO-UO-Commands-03#entry-api-uo-canchangename)

<a name="entry-api-uo-canchangename-uocanchangename"></a>
## UO.CanChangeName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-canchangename-signatures-c"></a>
### Signatures C

```csharp
int UO.CanChangeName(object? id);
```

Vérifie le signe connu du client concernant la capacité de renommer le mobile.

<a name="entry-api-uo-canchangename-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="entry-api-uo-canchangename-valeur-de-retour"></a>
### Valeur de retour

int 1 — le mobile chargé a l'attribut IsRenamable. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-canchangename-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

<a name="entry-api-uo-canchangename-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-canchangename-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-canchangename-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ IsRenamable. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canchangename-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
#### `UO.CanChangeName(id)` — `UO.CanChangeName(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CanChangeName`](FR-Runtime-Helpers-E#helper-ef0b888b7853bffc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](FR-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelallmenuhooks"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [English](EN-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Français](FR-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Español](ES-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelallmenuhooks)

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-cancelallmenuhooks-signatures-c"></a>
### Signatures C

```csharp
void UO.CancelAllMenuHooks();
```

Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.

<a name="entry-api-uo-cancelallmenuhooks-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-cancelallmenuhooks-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-cancelallmenuhooks-comportement"></a>
### Comportement

- Appelle le responsable ClearMenuHooks. Les règles de sélection uniques et persistantes sont supprimées, notamment AutoMenu et WaitMenu. Cette commande ne ferme pas les menus déjà ouverts ; CloseMenu est utilisé pour cela.

<a name="entry-api-uo-cancelallmenuhooks-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-cancelallmenuhooks-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-1-supprimer-tous-les-hooks---script-direct"></a>
#### 1. Supprimer tous les hooks - script direct

**Paramètres et déroulement de l’exécution :**

- La suppression s’applique à l’ensemble des hooks de menu client.

```csharp
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-2-restreindre-laction-automenu---fonction-de-script"></a>
#### 2. Restreindre l'action AutoMenu - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le crochet est immédiatement retiré ; les futurs menus correspondants ne sont plus automatiquement sélectionnés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="entry-api-uo-cancelallmenuhooks-3-arrêter-la-sélection-automatique-et-fermer-le-menu---classe-de-script"></a>
#### 3. Arrêter la sélection automatique et fermer le menu - classe de script

**Paramètres et déroulement de l’exécution :**

- La première commande supprime les hooks ; le second annule séparément les anciens menus ouverts.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelallmenuhooks-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-5d0fb477b04eb64e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](FR-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelmove"></a>

<a name="entry-api-uo-cancelmove-uocancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="entry-api-uo-cancelmove-uo-cancelmove-signatures-c"></a>
<a name="entry-api-uo-cancelmove-signatures-c"></a>
### Signatures C

```csharp
void UO.CancelMove();
```

Appelle `UO.MoveOff()` pour définir l’ancien indicateur `MoveEnabled` sur `false` dans l’exécution en cours.

<a name="entry-api-uo-cancelmove-uo-cancelmove-paramètres"></a>
<a name="entry-api-uo-cancelmove-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-cancelmove-uo-cancelmove-valeur-de-retour"></a>
<a name="entry-api-uo-cancelmove-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-cancelmove-uo-cancelmove-comportement"></a>
<a name="entry-api-uo-cancelmove-comportement"></a>
### Comportement

- Appelle `UO.MoveOff()` pour définir l’ancien indicateur `MoveEnabled` sur `false` dans l’exécution en cours. `UO.MoveOn()` rétablit l’indicateur à `true`. Pour arrêter un `Follow` ou un itinéraire actif, utilisez `UO.MoverStop()`.

<a name="entry-api-uo-cancelmove-uo-cancelmove-scripts-c-autonomes"></a>
<a name="entry-api-uo-cancelmove-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-cancelmove-uo-cancelmove-exemple-simple"></a>
<a name="entry-api-uo-cancelmove-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-1-refuser-le-mouvement---script-direct"></a>
<a name="entry-api-uo-cancelmove-1-définir-moveenabled-sur-false--script-direct"></a>
#### 1. Définir MoveEnabled sur false — script direct

**Paramètres et déroulement de l’exécution :**

- `UO.CancelMove()` → `MoveEnabled=false`.

```csharp
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-2-autoriser-à-nouveau-le-mouvement---fonction-de-script"></a>
<a name="entry-api-uo-cancelmove-2-rétablir-moveenabled--fonction-de-script"></a>
#### 2. Rétablir MoveEnabled — fonction de script

**Paramètres et déroulement de l’exécution :**

- `UO.MoveOn()` rétablit l’indicateur à `true`.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-3-arrêt-de-protection-en-cas-dabsence-de-connexion---classe-de-script"></a>
<a name="entry-api-uo-cancelmove-3-arrêt-de-protection-en-cas-dabsence-de-connexion---classe-de-script"></a>
#### 3. Arrêt de protection en cas d'absence de connexion - Classe de script

**Paramètres et déroulement de l’exécution :**

- Pour arrêter un `Follow` ou un itinéraire actif, utilisez `UO.MoverStop()`.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelmove-uo-cancelmove-implémentation-de-la-commande"></a>
<a name="entry-api-uo-cancelmove-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-cancelmove-uo-cancelmove-uocancelmove--uocancelmove"></a>
<a name="entry-api-uo-cancelmove-uocancelmove--uocancelmove"></a>
#### `UO.CancelMove()` — `UO.CancelMove()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0b81f3e8d845601e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](FR-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-cancelmove-uo-dir"></a>


<a name="entry-api-uo-canceltrade"></a>

[Українська](UO-Commands-03#entry-api-uo-canceltrade) · [Русский](RU-UO-Commands-03#entry-api-uo-canceltrade) · [English](EN-UO-Commands-02#entry-api-uo-canceltrade) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canceltrade) · [Français](FR-UO-Commands-03#entry-api-uo-canceltrade) · [Italiano](IT-UO-Commands-03#entry-api-uo-canceltrade) · [Español](ES-UO-Commands-03#entry-api-uo-canceltrade) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canceltrade) · [日本語](JA-UO-Commands-03#entry-api-uo-canceltrade) · [한국어](KO-UO-Commands-03#entry-api-uo-canceltrade)

<a name="entry-api-uo-canceltrade-uocanceltrade"></a>
## UO.CancelTrade

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-canceltrade-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.CancelTrade(object? tradeNum);
```

Annule l'échange sélectionné et ferme sa fenêtre.

<a name="entry-api-uo-canceltrade-paramètres"></a>
### Paramètres

- `tradeNum` — Entier : numéro de fenêtre actuel de 1 à TradeCount(). 0 et les valeurs négatives ne sont pas autorisées. Ce n'est pas serial.

<a name="entry-api-uo-canceltrade-valeur-de-retour"></a>
### Valeur de retour

int : 1 (condition remplie) - la fenêtre est trouvée, fermée et une demande d'annulation est envoyée via la fermeture ; 0 (condition non remplie) - pas de fenêtre. Cela n'attend pas une réponse du serveur. Annuler à nouveau la fenêtre fermée n’envoie pas le deuxième paquet.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-canceltrade-comportement"></a>
### Comportement

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade nombre de fenêtres avec 1 ; TradeContainer/TradeOpponent/TradeName et toutes les formes de TradeCheck - à partir de 0. Il s'agit d'une compatibilité évidente de ce client : les ouvrages de référence externes pour différents moteurs utilisent des points de référence différents.
- La lecture s'effectue sur le fil du jeu en utilisant les fenêtres live du monde actuel. Les fenêtres fermées ne comptent pas. Les appels de lecture n'envoient pas de paquets et n'attendent pas de réponse. L'ordre de UI peut changer lors de l'ouverture, de la fermeture et du déplacement de la fenêtre vers le haut ; le numéro n'est pas un identifiant permanent.
- ConfirmTrade et son enregistrement TradeCheck envoient le paquet uniquement lorsque le consentement change. Le consentement de quelqu'un d'autre est déterminé par le serveur. CancelTrade envoie l'annulation une fois. 1/true est un état/traitement local et ne constitue pas une garantie de finalisation de l'échange. Les noms et les deux accords ne prouvent pas que la composition des éléments n'a pas changé.

<a name="entry-api-uo-canceltrade-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-canceltrade-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.CancelTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-canceltrade-1-lecture-ou-action-directe---script-direct"></a>
#### 1. Lecture ou action directe - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel est effectué une seule fois, le résultat est stocké dans valeur/résultat. 0 est le premier index, 1 est le premier nombre (voir la syntaxe de cette commande). HEX affiche le serial numérique ; Convert.ToString — nombre ou chaîne.

```csharp
var result = UO.CancelTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-2-autres-scripts-et-options---fonction-de-script"></a>
#### 2. Autres scripts et options - Fonction de script

**Paramètres et déroulement de l’exécution :**

- ConfirmTrade et son enregistrement TradeCheck envoient le paquet uniquement lorsque le consentement change. Le consentement de quelqu'un d'autre est déterminé par le serveur. CancelTrade envoie l'annulation une fois. 1/true est un état/traitement local et ne constitue pas une garantie de finalisation de l'échange. Les noms et les deux accords ne prouvent pas que la composition des éléments n'a pas changé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.CancelTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-3-assistant-complet-avec-toutes-les-fonctionnalités---classe-de-script"></a>
#### 3. Assistant complet avec toutes les fonctionnalités - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant est donné dans son intégralité et est en fait appelé depuis Main. Les vérifications Range/ID réduisent le risque d'erreur, mais plusieurs appels ne sont pas atomiques : la fenêtre peut changer entre eux. Pour l'action expectedPartner — caractère serial enregistré ; il ne s’agit pas d’une révision du prix ou du contenu de l’échange.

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.CancelTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canceltrade-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-canceltrade-uocanceltradetradenum--uocanceltradeany"></a>
#### `UO.CancelTrade(tradeNum)` — `UO.CancelTrade(Any)`

**Paramètres:** `tradeNum` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-6adf0f3d34b02c99).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](FR-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelwaittarget"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelwaittarget) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelwaittarget) · [English](EN-UO-Commands-02#entry-api-uo-cancelwaittarget) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Français](FR-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Español](ES-UO-Commands-03#entry-api-uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelwaittarget) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelwaittarget) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelwaittarget)

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget"></a>
## UO.CancelWaitTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-cancelwaittarget-signatures-c"></a>
### Signatures C

```csharp
void UO.CancelWaitTarget();
```

Efface les réponses préparées en forme de croix.

<a name="entry-api-uo-cancelwaittarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-cancelwaittarget-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="entry-api-uo-cancelwaittarget-comportement"></a>
### Comportement

- Les réponses déjà envoyées au serveur ne sont pas rappelées.
- Le curseur ouvert reste actif ; il peut être traité manuellement ultérieurement.
- La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

<a name="entry-api-uo-cancelwaittarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-cancelwaittarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-1-annuler-la-préparation---script-direct"></a>
#### 1. Annuler la préparation - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- La réponse en attente à self est supprimée.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-2-remplacer-un-point---fonction-de-script-préalablement-préparé"></a>
#### 2. Remplacer un point - fonction de script préalablement préparé

**Paramètres et déroulement de l’exécution :**

- 1445/1690/0 est un exemple d'un nouveau point dans le monde.
- Les anciennes réponses sont supprimées avant de fixer un nouvel objectif.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="entry-api-uo-cancelwaittarget-3-refuser-après-expiration-du-délai---classe-de-script"></a>
#### 3. Refuser après expiration du délai - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=1000 ms est une limitation de cet exemple.
- La file d'attente restante est vérifiée, pas la réussite de la compétence. S'il n'y a pas de réticule du serveur, la prochaine commande étrangère ne recevra pas l'ancienne réponse.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelwaittarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](FR-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cast"></a>

[Українська](UO-Commands-03#entry-api-uo-cast) · [Русский](RU-UO-Commands-03#entry-api-uo-cast) · [English](EN-UO-Commands-03#entry-api-uo-cast) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cast) · [Français](FR-UO-Commands-03#entry-api-uo-cast) · [Italiano](IT-UO-Commands-03#entry-api-uo-cast) · [Español](ES-UO-Commands-03#entry-api-uo-cast) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cast) · [日本語](JA-UO-Commands-03#entry-api-uo-cast) · [한국어](KO-UO-Commands-03#entry-api-uo-cast)

<a name="entry-api-uo-cast-uocast"></a>
## UO.Cast

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-cast-signatures-c"></a>
### Signatures C

```csharp
int UO.Cast(object? spellName);
```

Demande l'utilisation d'un sort par nom. Exactement un paramètre : spellName, par exemple UO.Cast("Heal"). La cible est sélectionnée séparément : avec la souris en utilisant le réticule apparu ou via WaitTargetObject avant Cast. Accepter une demande ne confirme pas un effet réussi.

<a name="entry-api-uo-cast-paramètres"></a>
### Paramètres

- `spellName` - Ligne obligatoire - le nom anglais du sort entre guillemets : "Heal", "Cure", "Greater Heal". Les noms ne sont pas traduits avec l'interface. Le dictionnaire reconnaît également les alias intégrés et les mots orthographiés. Le numérique ID, y compris la chaîne "29", la cible, la distance, la notoriété, maxZ et l'attente ne sont pas des paramètres Cast. [Tous les noms et écoles](FR-Spell-Catalog).

<a name="entry-api-uo-cast-valeur-de-retour"></a>
### Valeur de retour

int : 1/true—le client a accepté la demande ; 0/false - le nom n'est pas reconnu ou la demande est localement rejetée. Vous pouvez écrire if UO.Cast("Heal") { ... } ou comparer avec 1/true. Ce ne sont pas des sorts ID ou des preuves de guérison/dégâts. Un argument manquant ou supplémentaire provoque une erreur. Le commandement ne s'attend pas à viser et à terminer le sort.

<a name="entry-api-uo-cast-comportement"></a>
### Comportement

- Forme unique : UO.Cast(spellName). Il n’y a pas de deuxième argument ou d’argument ultérieur. La recherche d'une cible, la préparation d'une réponse, l'attente et l'effacement sont effectués par des commandes distinctes.
- Pour sélectionner manuellement, effacez votre file d'attente précédente CancelWaitTarget, appelez Cast et cliquez sur l'objet souhaité avec votre réticule. Le Cast lui-même ne vide pas la file d'attente : le script aurait pu le préparer à l'avance.
- Pour une cible automatique, appelez d'abord WaitTargetObject(serial/alias), puis Cast(name). Cet ordre vous permet de répondre à la visée rapide du serveur. Pour les sorts sans portée, ne préparez pas de réponse.
- Le serveur détermine la disponibilité du sort, les ressources, la cible valide, la portée et l'effet. Un résultat positif ne fait que confirmer l'acceptation locale de la demande.
- La file d'attente préparée peut rester sans surveillance en cas de panne du serveur. Supprimez-le CancelWaitTarget après une attente limitée ou un échec local. N'exécutez pas d'autres scripts en parallèle avec la cible.
- Une demande acceptée met à jour TicksSpell. Cast n'attend pas que HP soit animé, soigné ou modifié. Le catalogue ID explique le protocole interne, mais ne remplace pas le nom dans l'argument.

<a name="entry-api-uo-cast-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-cast-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Cast("Cure");
UO.Print("Cast: " + Convert.ToString(result));
```

<a name="entry-api-uo-cast-1-cure-sélectionnez-la-cible-avec-la-souris---script-direct"></a>
#### 1. Cure : sélectionnez la cible avec la souris - script direct

**Paramètres et déroulement de l’exécution :**

- Cure est le seul argument de Cast. Après le lancement, sélectionnez le personnage à l'aide du viseur du jeu. Vérifiez la panne du serveur et le résultat dans le jeu.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-cast-2-guérir-cible-séparée-pour-vous-même---fonction-de-script"></a>
#### 2. Guérir : cible séparée pour vous-même - fonction de script

**Paramètres et déroulement de l’exécution :**

- self — argument WaitTargetObject ; Guérir est le seul argument de Cast. 3000 - trois secondes pour viser dans cet exemple, ce n'est pas une garantie d'achèvement de la guérison. Supprime enfin la réponse restante et en cas d'échec.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-cast-3-fonction-complète-pour-lallié-sélectionné---classe-de-scénario"></a>
#### 3. Fonction complète pour l'allié sélectionné - classe de scénario

**Paramètres et déroulement de l’exécution :**

- spellName, target, cleanupDelayMs - paramètres de votre fonction CastAtObject, pas de surcharge UO.Cast. En interne, Cast n'accepte que spellName. ASC convertit la chaîne ID en nombre ; 4000 — délai de suppression de la file d'attente. true signifie acceptation de la demande et non réussite du traitement.

<a name="entry-api-uo-cast-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cast-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-cast-uocastspellname--uocaststring"></a>
#### `UO.Cast(spellName)` — `UO.Cast(String)`

**Paramètres:** `spellName` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Cast`](FR-Runtime-Helpers-F#helper-fc74e9e407031700).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").")`.
- [`InjectionScript.Runtime.InjectionApiUO.CastCore`](FR-Runtime-Helpers-0#helper-03658929093ca8af): `CastCore(spellName)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-castability"></a>

[Українська](UO-Commands-03#entry-api-uo-castability) · [Русский](RU-UO-Commands-03#entry-api-uo-castability) · [English](EN-UO-Commands-03#entry-api-uo-castability) · [Deutsch](DE-UO-Commands-03#entry-api-uo-castability) · [Français](FR-UO-Commands-03#entry-api-uo-castability) · [Italiano](IT-UO-Commands-03#entry-api-uo-castability) · [Español](ES-UO-Commands-03#entry-api-uo-castability) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-castability) · [日本語](JA-UO-Commands-03#entry-api-uo-castability) · [한국어](KO-UO-Commands-03#entry-api-uo-castability)

<a name="entry-api-uo-castability-uocastability"></a>
## UO.CastAbility

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-castability-signatures-c"></a>
### Signatures C

```csharp
int UO.CastAbility(object? abilityId);
```

Bascule la capacité actuellement sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une capacité déjà sélectionnée la désélectionne.

<a name="entry-api-uo-castability-paramètres"></a>
### Paramètres

- `abilityId` — Nom de la capacité ou chaîne numérique résolue par ResolveClassicUOAbilityId ; la valeur inconnue donne 0.

<a name="entry-api-uo-castability-valeur-de-retour"></a>
### Valeur de retour

int 1 — le client a appelé la capacité primaire/secondaire actuelle ; 0 - aucun personnage, ID inconnu ou la capacité ne correspond pas à l'arme actuelle.

<a name="entry-api-uo-castability-comportement"></a>
### Comportement

- 1 décrit l'acceptation d'une demande client, plutôt qu'un succès ou une radiation de ressources par le serveur. ID, qui n'est pas la capacité primaire/secondaire actuelle, renvoie 0 même si elle se trouve dans le répertoire.
- GameActions.UsePrimaryAbility/UseSecondaryAbility vérifiez le bit 0x80. Lorsque le bit est désactivé, désélectionnez l'autre option et envoyez la capacité sélectionnée ; lorsqu'il est déjà activé, envoyez ID 0 pour le désactiver. Ensuite, le bit est commuté. Le retour de 1 confirme l'appel à cette branche client, y compris l'arrêt.

<a name="entry-api-uo-castability-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-castability-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CastAbility(UO.GetAbilityID("Armor Ignore"));
UO.Print("CastAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-castability-1-résoudre-le-nom-de-la-capacité--script-direct"></a>
#### 1. Résoudre le nom de la capacité – Script direct

**Paramètres et déroulement de l’exécution :**

- La disponibilité dans le catalogue est distincte de la correspondance des armes.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-castability-2-appel-par-nom---fonction-de-script"></a>
#### 2. Appel par nom - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le nom se résout en ID et est comparé à l'arme actuelle.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-castability-3-id-invalide---classe-de-script"></a>
#### 3. ID invalide - classe de script

**Paramètres et déroulement de l’exécution :**

- Zero est en dehors du répertoire et renvoie 0 sans activation.

<a name="entry-api-uo-castability-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-castability-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilityinteger"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(Integer)`

**Paramètres:** `abilityId` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](FR-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](FR-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilitystring"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(String)`

**Paramètres:** `abilityId` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](FR-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](FR-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](FR-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-casttoobject"></a>

[Українська](UO-Commands-03#entry-api-uo-casttoobject) · [Русский](RU-UO-Commands-03#entry-api-uo-casttoobject) · [English](EN-UO-Commands-03#entry-api-uo-casttoobject) · [Deutsch](DE-UO-Commands-03#entry-api-uo-casttoobject) · [Français](FR-UO-Commands-03#entry-api-uo-casttoobject) · [Italiano](IT-UO-Commands-03#entry-api-uo-casttoobject) · [Español](ES-UO-Commands-03#entry-api-uo-casttoobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-casttoobject) · [日本語](JA-UO-Commands-03#entry-api-uo-casttoobject) · [한국어](KO-UO-Commands-03#entry-api-uo-casttoobject)

<a name="entry-api-uo-casttoobject-uocasttoobject"></a>
## UO.CastToObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-casttoobject-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.CastToObject(object? spellName, object? objID);
```

Place une cible d'objet en attente et envoie un sort par nom ou numérique ID.

<a name="entry-api-uo-casttoobject-paramètres"></a>
### Paramètres

- `spellName` - string avec le nom du sort, y compris un trait de soulignement au lieu d'un espace, ou un numérique ID pour bridge.Cast.
- `objID` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="entry-api-uo-casttoobject-valeur-de-retour"></a>
### Valeur de retour

int/boolean result 1 — le client a accepté la demande Cast ; 0 — demande rejetée. La réussite du sort n'est pas confirmée par le serveur.

<a name="entry-api-uo-casttoobject-comportement"></a>
### Comportement

- La forme chaîne passe par CastAtTarget ; la forme numérique met WaitTargetObject, puis bridge.Cast. Si Cast échoue, la cible en attente est annulée. Après acceptation, ticksSpell est mis à jour.
- Bridge rejette spellId non positif, aucune connexion et caractère mort. Le minuteur marque l'envoi, pas la fin du casting ; le résultat de l'impact sur l'objet dépend du serveur.

<a name="entry-api-uo-casttoobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-casttoobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-casttoobject-1-offrez-vous---script-direct"></a>
#### 1. Offrez-vous - script direct

**Paramètres et déroulement de l’exécution :**

- Heal fait de self la cible du prochain curseur du serveur.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="entry-api-uo-casttoobject-2-numérique-id---fonction-de-script"></a>
#### 2. Numérique ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- La forme numérique transmet ID 4 au client ; 1 signifie envoyer une demande.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-casttoobject-3-vérifier-lobjet-sélectionné---classe-de-script"></a>
#### 3. Vérifier l'objet sélectionné - Classe de script

**Paramètres et déroulement de l’exécution :**

- Une vérification d'existence locale permet d'éviter d'utiliser le lasttarget manquant.

<a name="entry-api-uo-casttoobject-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-casttoobject-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-casttoobject-uocasttoobjectspellname-objid--uocasttoobjectanyany"></a>
#### `UO.CastToObject(spellName, objID)` — `UO.CastToObject(Any,Any)`

**Paramètres:** `spellName` (Any), `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-dead15661a0b61b8).
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](FR-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](FR-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](FR-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changejournallength"></a>

[Українська](UO-Commands-03#entry-api-uo-changejournallength) · [Русский](RU-UO-Commands-03#entry-api-uo-changejournallength) · [English](EN-UO-Commands-03#entry-api-uo-changejournallength) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changejournallength) · [Français](FR-UO-Commands-03#entry-api-uo-changejournallength) · [Italiano](IT-UO-Commands-03#entry-api-uo-changejournallength) · [Español](ES-UO-Commands-03#entry-api-uo-changejournallength) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changejournallength) · [日本語](JA-UO-Commands-03#entry-api-uo-changejournallength) · [한국어](KO-UO-Commands-03#entry-api-uo-changejournallength)

<a name="entry-api-uo-changejournallength-uochangejournallength"></a>
## UO.ChangeJournalLength

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-changejournallength-signatures-c"></a>
### Signatures C

```csharp
void UO.ChangeJournalLength(object? newLength);
```

Modifie la limite de l'historique des journaux client conservée.

<a name="entry-api-uo-changejournallength-paramètres"></a>
### Paramètres

- `newLength` — Nombre d'enregistrements à convertir en int. Limites d'exécution ci-dessous à 1 ; JournalManager limites des constantes supérieures.MAX_JOURNAL_HISTORY_COUNT.

<a name="entry-api-uo-changejournallength-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-changejournallength-comportement"></a>
### Comportement

- Enregistre l'état.JournalLength, puis appelle SetJournalLength. JournalManager réduit l'historique existant en supprimant les entrées les plus anciennes vers une nouvelle limite. Les entrées filtrées et l'affichage du journal sont des mécanismes distincts.

<a name="entry-api-uo-changejournallength-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-changejournallength-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ChangeJournalLength");
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-1-historique-sur-les-enregistrements-100---script-direct"></a>
#### 1. Historique sur les enregistrements 100 - script direct

**Paramètres et déroulement de l’exécution :**

- La nouvelle limite limite le nombre d'enregistrements enregistrés.

```csharp
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-2-historique-minimal---fonction-de-script"></a>
#### 2. Historique minimal - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Lorsque la limite est réduite, les anciennes entrées sont supprimées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

<a name="entry-api-uo-changejournallength-3-entrée-nulle---classe-de-script"></a>
#### 3. Entrée nulle - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le zéro est normalisé à 1 plutôt que d'effacer le journal.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changejournallength-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-changejournallength-uochangejournallengthnewlength--uochangejournallengthany"></a>
#### `UO.ChangeJournalLength(newLength)` — `UO.ChangeJournalLength(Any)`

**Paramètres:** `newLength` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-F#helper-fe4fd1249a6c11f9).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](FR-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changeprofile"></a>

[Українська](UO-Commands-03#entry-api-uo-changeprofile) · [Русский](RU-UO-Commands-03#entry-api-uo-changeprofile) · [English](EN-UO-Commands-03#entry-api-uo-changeprofile) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changeprofile) · [Français](FR-UO-Commands-03#entry-api-uo-changeprofile) · [Italiano](IT-UO-Commands-03#entry-api-uo-changeprofile) · [Español](ES-UO-Commands-03#entry-api-uo-changeprofile) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changeprofile) · [日本語](JA-UO-Commands-03#entry-api-uo-changeprofile) · [한국어](KO-UO-Commands-03#entry-api-uo-changeprofile)

<a name="entry-api-uo-changeprofile-uochangeprofile"></a>
## UO.ChangeProfile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-changeprofile-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.ChangeProfile(object? name);
```

Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.

<a name="entry-api-uo-changeprofile-paramètres"></a>
### Paramètres

- `name` — Profil/nom de personnage enregistré résolu par TryResolveProfileCharacter pour le fragment sélectionné. Un nom vide/inconnu donne -4.

<a name="entry-api-uo-changeprofile-valeur-de-retour"></a>
### Valeur de retour

int : 0 — la sélection est préparée ; -2 — la session de gestionnaire ou le monde de connexion/de jeu est actif ; -3 — plus d'un script est exécuté ; -4 - le nom/le fragment de profil n'est pas autorisé.

<a name="entry-api-uo-changeprofile-comportement"></a>
### Comportement

- ChangeProfile transmet un fragment/caractère vide ; ExtChangeProfile autorise un fragment et un caractère explicites. Dans la session du gestionnaire, vous devez sélectionner une autre session dans ClassicUO Manager - la session en cours enregistre son profil.
- En cas de succès, enregistre et décharge le profil actuel, modifie LastServerName, enregistre les paramètres et attribue le caractère suivant. La connexion elle-même ne démarre pas ; Connect est appelé séparément.

<a name="entry-api-uo-changeprofile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-changeprofile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-changeprofile-1-vérifier-le-code-déchec---script-direct"></a>
#### 1. Vérifier le code d'échec - script direct

**Paramètres et déroulement de l’exécution :**

- Utilisez le nom du profil réellement enregistré ; un code négatif décrit un échec.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-changeprofile-2-nom-vide---fonction-de-script"></a>
#### 2. Nom vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un client autonome désactivé sans autre violation renvoie -4 pour un nom vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-changeprofile-3-connexion-après-sélection-réussie---classe-de-script"></a>
#### 3. Connexion après sélection réussie - classe de script

**Paramètres et déroulement de l’exécution :**

- Connect n'est appelé qu'après le code 0 ; La réponse du serveur n'a pas encore été confirmée.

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changeprofile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**Paramètres:** `name` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](FR-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charname"></a>

[Українська](UO-Commands-03#entry-api-uo-charname) · [Русский](RU-UO-Commands-03#entry-api-uo-charname) · [English](EN-UO-Commands-03#entry-api-uo-charname) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charname) · [Français](FR-UO-Commands-03#entry-api-uo-charname) · [Italiano](IT-UO-Commands-03#entry-api-uo-charname) · [Español](ES-UO-Commands-03#entry-api-uo-charname) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charname) · [日本語](JA-UO-Commands-03#entry-api-uo-charname) · [한국어](KO-UO-Commands-03#entry-api-uo-charname)

<a name="entry-api-uo-charname-uocharname"></a>
## UO.CharName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-charname-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.CharName();
```

Lit le nom du personnage.

<a name="entry-api-uo-charname-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-charname-valeur-de-retour"></a>
### Valeur de retour

string est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Ce n'est pas serial ou un chemin de profil. Le nom/titre du jeu n'est pas traduit par la langue IDE.

<a name="entry-api-uo-charname-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-charname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-charname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-charname-1-afficher-le-texte-après-la-connexion---script-direct"></a>
#### 1. Afficher le texte après la connexion - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres : self est lu.
- La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

```csharp
var text = UO.CharName();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charname-2-ajouter-du-texte-au-message-du-journal---fonction-de-script"></a>
#### 2. Ajouter du texte au message du journal - fonction de script

**Paramètres et déroulement de l’exécution :**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; Convert.ToString n'est pas nécessaire pour ce résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-charname-3-comparer-deux-instantanés---classe-de-scénario"></a>
#### 3. Comparer deux instantanés - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Les deux appels font référence à self ; UO.Wait définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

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
        var previous = UO.CharName();
        await Delay(1000);
        var current = UO.CharName();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-charname-uocharname--uocharname"></a>
#### `UO.CharName()` — `UO.CharName()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b325dfd5b1521cd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charprint"></a>

[Українська](UO-Commands-03#entry-api-uo-charprint) · [Русский](RU-UO-Commands-03#entry-api-uo-charprint) · [English](EN-UO-Commands-03#entry-api-uo-charprint) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charprint) · [Français](FR-UO-Commands-03#entry-api-uo-charprint) · [Italiano](IT-UO-Commands-03#entry-api-uo-charprint) · [Español](ES-UO-Commands-03#entry-api-uo-charprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [日本語](JA-UO-Commands-03#entry-api-uo-charprint) · [한국어](KO-UO-Commands-03#entry-api-uo-charprint)

<a name="entry-api-uo-charprint-uocharprint"></a>
## UO.CharPrint

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-charprint-signatures-c"></a>
### Signatures C

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage. Il ne s'agit pas du discours du personnage ni du message en bas de la fenêtre de jeu.

<a name="entry-api-uo-charprint-paramètres"></a>
### Paramètres

- `id` est la série de l'objet, pas graphic/type ou une coordonnée. UO.CharPrint sous forme de trois arguments comprend également self, lasttarget et les noms d'objets stockés. Pour SenderID dans UO.ClientPrintEx, utilisez un numéro, tel que UO.Hex2Int(UO.GetSerial("self")); les alias de chaîne n'y sont pas résolus en tant qu'objets.
- `color` est UO hue, pas RGB. Les bits 16 de poids faible du nombre sont pris ; 0x0044 en est un exemple. -1 devient 0xFFFF plutôt que de signifier "n'importe quelle couleur". La couleur ConColor n'est pas utilisée ici.

<a name="entry-api-uo-charprint-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="entry-api-uo-charprint-comportement"></a>
### Comportement

- L'objet doit exister dans le monde chargé et ne pas être supprimé ; le texte vide ou la cible manquante ne sont pas dessinés. La commande ne télécharge pas l'objet depuis le serveur. Le serveur et les autres joueurs ne reçoivent pas ce message. Sans la fenêtre de jeu, l’inscription ne peut être vue dans le monde ; ce n'est pas un remplacement pour le syslog du gestionnaire.
- UO.CharPrint(color, msg) sélectionne son personnage. UO.CharPrint(id, color, msg) sélectionne l'objet spécifié. Les deux formulaires utilisent la police 3. UO.ClientPrintEx nécessite les quatre arguments dans l'ordre SenderID, Color, Font, Text.
- Le numéro de police est UO, et non la taille en points ou le nom de la police Windows. Le nombre est limité à la plage 0..255 ; La disponibilité d'une police spécifique dépend des fichiers du jeu. Dans l'exemple, 3 est le numéro de police normal.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.
- [UO.Print](FR-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](FR-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](FR-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](FR-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-charprint-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-charprint-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-1-uocharprint---1---script-direct"></a>
#### 1. UO.CharPrint - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- La première forme CharPrint place Ready au-dessus de son caractère. ClientPrintEx le reçoit serial via UO.Hex2Int(UO.GetSerial("self")) et transmet explicitement la police à 3. L'inscription n'inclut aucun mode de jeu.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-2-uocharprint--2--fonction-de-script"></a>
#### 2. UO.CharPrint — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- target — serial de la dernière cible. Zéro signifie qu’il n’y a personne à taguer dans cet exemple. Cible sélectionnée - signature locale uniquement : la cible n'est pas attaquée et la cible du serveur actif n'est pas remplie.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charprint-3-uocharprint---3---classe-de-scénario"></a>
#### 3. UO.CharPrint - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ShowWeightWarning est déclaré intégralement ci-dessous. Elle compare le poids à une limite positive connue et n'écrit sur son personnage qu'en cas de surcharge ; ne jette rien. Convert.ToString transforme le poids en texte.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charprint-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**Paramètres:** `color` (Integer/String), `msg` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Paramètres:** `color` (Integer/String), `msg` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Paramètres:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**Paramètres:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](FR-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-chartitle"></a>

[Українська](UO-Commands-03#entry-api-uo-chartitle) · [Русский](RU-UO-Commands-03#entry-api-uo-chartitle) · [English](EN-UO-Commands-03#entry-api-uo-chartitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-chartitle) · [Français](FR-UO-Commands-03#entry-api-uo-chartitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-chartitle) · [Español](ES-UO-Commands-03#entry-api-uo-chartitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-chartitle) · [日本語](JA-UO-Commands-03#entry-api-uo-chartitle) · [한국어](KO-UO-Commands-03#entry-api-uo-chartitle)

<a name="entry-api-uo-chartitle-uochartitle"></a>
## UO.CharTitle

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-chartitle-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.CharTitle();
```

Lit le titre du personnage.

<a name="entry-api-uo-chartitle-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-chartitle-valeur-de-retour"></a>
### Valeur de retour

string est un titre connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Ce n'est pas serial ou un chemin de profil. Le nom/titre du jeu n'est pas traduit par la langue IDE.

<a name="entry-api-uo-chartitle-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-chartitle-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-chartitle-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-chartitle-1-afficher-le-texte-après-la-connexion---script-direct"></a>
#### 1. Afficher le texte après la connexion - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres : self est lu.
- La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

```csharp
var text = UO.CharTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-chartitle-2-ajouter-du-texte-au-message-du-journal---fonction-de-script"></a>
#### 2. Ajouter du texte au message du journal - fonction de script

**Paramètres et déroulement de l’exécution :**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; Convert.ToString n'est pas nécessaire pour ce résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-chartitle-3-comparer-deux-instantanés---classe-de-scénario"></a>
#### 3. Comparer deux instantanés - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Les deux appels font référence à self ; UO.Wait définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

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
        var previous = UO.CharTitle();
        await Delay(1000);
        var current = UO.CharTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-chartitle-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-chartitle-uochartitle--uochartitle"></a>
#### `UO.CharTitle()` — `UO.CharTitle()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-abdb35ebecf059ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](FR-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charactertitle"></a>

[Українська](UO-Commands-03#entry-api-uo-charactertitle) · [Русский](RU-UO-Commands-04#entry-api-uo-charactertitle) · [English](EN-UO-Commands-03#entry-api-uo-charactertitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charactertitle) · [Français](FR-UO-Commands-03#entry-api-uo-charactertitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-charactertitle) · [Español](ES-UO-Commands-03#entry-api-uo-charactertitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charactertitle) · [日本語](JA-UO-Commands-03#entry-api-uo-charactertitle) · [한국어](KO-UO-Commands-03#entry-api-uo-charactertitle)

<a name="entry-api-uo-charactertitle-uocharactertitle"></a>
## UO.CharacterTitle

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-charactertitle-signatures-c"></a>
### Signatures C

```csharp
string UO.CharacterTitle();
```

Lit le titre du personnage.

<a name="entry-api-uo-charactertitle-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-charactertitle-valeur-de-retour"></a>
### Valeur de retour

string est un titre connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Ce n'est pas serial ou un chemin de profil. Le nom/titre du jeu n'est pas traduit par la langue IDE.

<a name="entry-api-uo-charactertitle-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-charactertitle-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-charactertitle-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="entry-api-uo-charactertitle-1-afficher-le-texte-après-la-connexion---script-direct"></a>
#### 1. Afficher le texte après la connexion - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres : self est lu.
- La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charactertitle-2-ajouter-du-texte-au-message-du-journal---fonction-de-script"></a>
#### 2. Ajouter du texte au message du journal - fonction de script

**Paramètres et déroulement de l’exécution :**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; Convert.ToString n'est pas nécessaire pour ce résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-charactertitle-3-comparer-deux-instantanés---classe-de-scénario"></a>
#### 3. Comparer deux instantanés - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Les deux appels font référence à self ; UO.Wait définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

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
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charactertitle-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](FR-Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](FR-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](FR-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklos"></a>

[Українська](UO-Commands-04#entry-api-uo-checklos) · [Русский](RU-UO-Commands-04#entry-api-uo-checklos) · [English](EN-UO-Commands-03#entry-api-uo-checklos) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklos) · [Français](FR-UO-Commands-03#entry-api-uo-checklos) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklos) · [Español](ES-UO-Commands-03#entry-api-uo-checklos) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklos) · [日本語](JA-UO-Commands-03#entry-api-uo-checklos) · [한국어](KO-UO-Commands-03#entry-api-uo-checklos)

<a name="entry-api-uo-checklos-uochecklos"></a>
## UO.CheckLOS

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-checklos-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.CheckLOS(object? xfrom, object? yfrom, object? zfrom, object? xto, object? yto, object? zto, object? worldNum);
```

Vérifie la praticabilité locale d'une ligne entre deux points de la carte via CheckPortableLineOfSight.

<a name="entry-api-uo-checklos-paramètres"></a>
### Paramètres

- `xfrom` — Source X : 0..65535.
- `yfrom` — Source Y : 0..65535.
- `zfrom` — Z initial, int.
- `xto` - Fin X : 0..65535.
- `yto` - Fin Y : 0..65535.
- `zto` — Z final, int.
- `worldNum` - 0..255. Un faisceau de longueur non nulle lit uniquement le _world.Map/World.Map actuellement chargé : via CheckWorldStep vous avez besoin de WorldNum == _world.MapIndex et d'un Player.Pathfinder en direct. Une autre facette n'est pas chargée ou demandée ; il n'y a pas de carte/personnage/éclaireur ou l'étape n'est pas disponible - 0. L'exclusion de X/Y identiques ignore tout le cycle de cellules : avec X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 renvoie 1 même sans carte chargée ou avec un numéro de carte différent. Ceci n’est pas une preuve de géométrie ou d’accessibilité. Le résultat est local, pas une solution serveur LOS.

<a name="entry-api-uo-checklos-valeur-de-retour"></a>
### Valeur de retour

int 1 — le rayon local a atteint X/Y et la hauteur finale ne diffère de Zto que de 20 ; 0—coordonnées, obstacle ou limite de contrôle invalides.

<a name="entry-api-uo-checklos-comportement"></a>
### Comportement

- Le faisceau se déplace selon l'algorithme de Bresenham, avec un maximum de pas 4096. Sur chaque cellule, BadLocations, CheckWorldStep et la hauteur renvoyée sont pris en compte.
- Lorsque LosOptions != 0 en plus CheckLosCell est utilisé ; le bit 0x100 vérifie les deux carrés latéraux de la diagonale. La vérification de la géométrie locale ne valide pas les règles LOS spécifiques au serveur et ne déplace rien.
- Le mineur byte (valeur & 0xFF) sélectionne l'algorithme 1..4 ; les autres valeurs du mineur byte dans CheckLosCell utilisent l'algorithme 3. Les algorithmes 1/2 bloquent les murs et les impraticables, 3 en plus NoShoot et 4 activent NoShoot uniquement avec 0x200 et autorisent les obstacles de fenêtre uniquement avec 0x400. Le bit 0x100 vérifie en outre les deux cellules latérales de chaque pas de faisceau diagonal pour tout algorithme sélectionné. value=0 désactive les vérifications supplémentaires CheckLosCell/diagonale, mais BadLocations et CheckWorldStep restent. Par exemple 4+0x100+0x200+0x400 sélectionne personnalisé avec trois indicateurs ; setter préserve l'algorithme int original et non normalisé.
- Un faisceau de longueur non nulle lit uniquement le _world.Map/World.Map actuellement chargé : via CheckWorldStep vous avez besoin de WorldNum == _world.MapIndex et d'un Player.Pathfinder en direct. Une autre facette n'est pas chargée ou demandée ; il n'y a pas de carte/personnage/pathfinder ou l'étape n'est pas disponible - 0. L'exclusion de X/Y identiques ignore tout le cycle de cellules : avec X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 renvoie 1 même sans carte chargée ou avec un numéro de carte différent. Ceci n’est pas une preuve de géométrie ou d’accessibilité. Le résultat est local, pas une solution serveur LOS.
- CheckLosCell contourne le Land/Static/Multi/Item chargé d'une cellule. Blocs de terrain infranchissables avec abs(rayZ-land.Z)<=20. Les drapeaux Statique/Multi/Item ne sont valables que dans la plage tuile.Z-2 .. tuile.Z+max(1,Hauteur)+2; La fenêtre personnalisée autorisée est ignorée jusqu'à ce que Wall/Impassable/NoShoot soit coché. Le faisceau X/Y utilise Bresenham, pas maximum de 4096 ; Z est pris à partir des surfaces CheckWorldStep, non interpolé à Zto, la tolérance de hauteur finale est 20.

<a name="entry-api-uo-checklos-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-checklos-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-checklos-1-ligne-sur-la-cellule-actuelle---script-direct"></a>
#### 1. Ligne sur la cellule actuelle - script direct

**Paramètres et déroulement de l’exécution :**

- Des points identiques passent dans des limites X/Y/carte acceptables.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="entry-api-uo-checklos-2-vérification-de-la-cellule-adjacente---fonction-de-script"></a>
#### 2. Vérification de la cellule adjacente - fonction de script

**Paramètres et déroulement de l’exécution :**

- La hauteur et la perméabilité de la cellule voisine sont lues sur la carte locale.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="entry-api-uo-checklos-3-coordonnée-invalideclasse-de-script"></a>
#### 3. Coordonnée invalide – classe de script

**Paramètres et déroulement de l’exécution :**

- Un X négatif est rejeté avec un résultat de 0 sans passer par la carte.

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklos-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-checklos-uochecklosxfrom-yfrom-zfrom-xto-yto-zto-worldnum--uochecklosanyanyanyanyanyanyany"></a>
#### `UO.CheckLOS(xfrom, yfrom, zfrom, xto, yto, zto, worldNum)` — `UO.CheckLOS(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `xfrom` (Any), `yfrom` (Any), `zfrom` (Any), `xto` (Any), `yto` (Any), `zto` (Any), `worldNum` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3cd9c5950d82e4d6).
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](FR-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklag"></a>

[Українська](UO-Commands-04#entry-api-uo-checklag) · [Русский](RU-UO-Commands-04#entry-api-uo-checklag) · [English](EN-UO-Commands-03#entry-api-uo-checklag) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklag) · [Français](FR-UO-Commands-03#entry-api-uo-checklag) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklag) · [Español](ES-UO-Commands-03#entry-api-uo-checklag) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklag) · [日本語](JA-UO-Commands-03#entry-api-uo-checklag) · [한국어](KO-UO-Commands-03#entry-api-uo-checklag)

<a name="entry-api-uo-checklag-uochecklag"></a>
## UO.CheckLag

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-checklag-signatures-c"></a>
### Signatures C

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Vérifie si une nouvelle réponse du serveur de jeu a été reçue dans le délai imparti. Pratique avant de poursuivre le script après un délai réseau.

<a name="entry-api-uo-checklag-paramètres"></a>
### Paramètres

- `timeout` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.
- `timeoutMS` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.
- `retries` - tentatives - nombre TOTAL de tentatives, pas le nombre de répétitions supplémentaires. Se convertit en int et est limité de bas en haut à un. Par exemple, (250, 3) - jusqu'à trois tentatives à 250 ms ; une réponse réussie termine la vérification plus tôt.

<a name="entry-api-uo-checklag-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - nouvelle réponse reçue ; 0 (condition non remplie) - la demande est impossible ou le délai est expiré. Single parameter registration object? actually returns this int. Il ne s'agit pas de la valeur du ping ni du nombre de tentatives.

<a name="entry-api-uo-checklag-comportement"></a>
### Comportement

- CheckLag() fait une tentative, en attendant jusqu'à 10000 ms. CheckLag(timeoutMS) - une tentative avec l'attente spécifiée. CheckLag(timeout, retries) répète la vérification jusqu'à ce que le succès ou le nombre total de tentatives soit épuisé.
- L'attente retarde le script d'appel plutôt que de confirmer l'action du jeu. La commande ne se reconnecte pas et ne modifie pas les paramètres réseau. Le serveur peut ne pas répondre à l'écho : un échec en soi ne prouve pas que la connexion est rompue. Le timing dépend également de la programmation des flux ; N'appelez pas une vérification active sur chaque image. L'arrêt du script interrompt l'attente.
- [UO.GetPing](FR-UO-Commands-13#entry-api-uo-getping) · [UO.CheckLag](FR-UO-Commands-03#entry-api-uo-checklag) · [UO.IsOnline](FR-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-checklag-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-checklag-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="entry-api-uo-checklag-1-checklag---1---script-direct"></a>
#### 1. CheckLag - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Un formulaire sans paramètres peut attendre jusqu'à 10 secondes. true signifie une nouvelle réponse d'écho. Le masquage est appelé par une commande distincte et peut être remplacé par les mécanismes du jeu.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-2-checklag--2--fonction-de-script"></a>
#### 2. CheckLag — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- 250 — attente d'une tentative, 3 — nombre total de tentatives. En cas de succès, aucune autre tentative n'est effectuée ; avec 0 le script ne continue pas. Il ne s'agit pas d'une mesure de ping 250 ms ou de trois répétitions supplémentaires.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-3-checklag---3---classe-de-scénario"></a>
#### 3. CheckLag - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- CanContinue(timeoutMs, tentatives) vérifie d'abord UO.IsOnline, puis la dernière réponse. false et 0 sont équivalents pour ce prédicat. Les tentatives 500 ms et 2 sont spécifiées séparément ; La fonction ne déclenche pas de reconnexion automatique.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklag-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](FR-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](FR-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="entry-api-uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**Paramètres:** `timeoutMS` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](FR-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="entry-api-uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**Paramètres:** `timeout` (Any), `retries` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](FR-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](FR-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-circletrans"></a>

[Українська](UO-Commands-04#entry-api-uo-circletrans) · [Русский](RU-UO-Commands-04#entry-api-uo-circletrans) · [English](EN-UO-Commands-03#entry-api-uo-circletrans) · [Deutsch](DE-UO-Commands-03#entry-api-uo-circletrans) · [Français](FR-UO-Commands-03#entry-api-uo-circletrans) · [Italiano](IT-UO-Commands-03#entry-api-uo-circletrans) · [Español](ES-UO-Commands-03#entry-api-uo-circletrans) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-circletrans) · [日本語](JA-UO-Commands-03#entry-api-uo-circletrans) · [한국어](KO-UO-Commands-03#entry-api-uo-circletrans)

<a name="entry-api-uo-circletrans-uocircletrans"></a>
## UO.CircleTrans

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-circletrans-signatures-c"></a>
### Signatures C

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

Lit ou modifie le paramètre de cercle de transparence du profil actif.

<a name="entry-api-uo-circletrans-paramètres"></a>
### Paramètres

- `enabled` - int : 0 est désactivé, toute valeur non nulle est activée. Sans argument, le paramètre est en lecture seule.

<a name="entry-api-uo-circletrans-valeur-de-retour"></a>
### Valeur de retour

Sans argument int 1/0; le formulaire avec un argument renvoie null.

<a name="entry-api-uo-circletrans-comportement"></a>
### Comportement

- La lecture en l'absence de profil donne 0. Une entrée sans profil imprime une erreur ; s'il existe un profil, modifie UseCircleOfTransparency et enregistre le profil. Il s'agit d'une personnalisation visuelle du client.

<a name="entry-api-uo-circletrans-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-circletrans-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="entry-api-uo-circletrans-1-paramètres-de-lecture---script-direct"></a>
#### 1. Paramètres de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- La lecture ne change pas le profil.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-circletrans-2-activer-la-transparence---fonction-de-script"></a>
#### 2. Activer la transparence - Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'enregistrement maintient le cercle de transparence activé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="entry-api-uo-circletrans-3-restaurer-la-valeur-précédente---classe-de-script"></a>
#### 3. Restaurer la valeur précédente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le drapeau enregistré est restauré après un changement temporaire de réglage.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-circletrans-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](FR-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](FR-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="entry-api-uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Paramètres:** `enabled` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](FR-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](FR-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadlocationlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadlocationlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadlocationlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadlocationlist)

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist"></a>
## UO.ClearBadLocationList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearbadlocationlist-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearBadLocationList();
```

Supprime toutes les paires enregistrées par SetBadLocation.

<a name="entry-api-uo-clearbadlocationlist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearbadlocationlist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="entry-api-uo-clearbadlocationlist-comportement"></a>
### Comportement

- Ne change pas la carte, les personnages ou les obstacles sur le serveur. Seule la liste d'exécution de l'application est effacée.
- Le tableau de chemins déjà reçu et l'instantané des interdictions de l'itinéraire en cours ne sont pas modifiés. Pour un nouveau résultat, répétez la demande de chemin ou recommencez le mouvement. La liste SetBadObject est effacée séparément.

<a name="entry-api-uo-clearbadlocationlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearbadlocationlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-1-clear-list---direct-script"></a>
#### 1. Clear list - direct script

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres.
- Il n'y a pas de valeur de retour.

```csharp
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-2-démarrer-un-nouvel-ensemble-dinterdictions---fonction-de-script"></a>
#### 2. Démarrer un nouvel ensemble d'interdictions - fonction de script

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, les paires précédentes sont supprimées, puis une nouvelle est ajoutée.
- Il ne s’agit pas d’un obstacle physique ni d’un changement de carte client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="entry-api-uo-clearbadlocationlist-3-répéter-le-calcul-après-le-nettoyage---classe-de-scénario"></a>
#### 3. Répéter le calcul après le nettoyage - classe de scénario

**Paramètres et déroulement de l’exécution :**

- L'objectif est de quatre cellules à l'est, Optimized=true, Accuracy=0.
- Un tableau vide après l'effacement peut être dû à une obstruction courante ou à une limite de recherche.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadlocationlist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist--uoclearbadlocationlist"></a>
#### `UO.ClearBadLocationList()` — `UO.ClearBadLocationList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-14ef9787c740ea3e).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadobjectlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadobjectlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadobjectlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadobjectlist)

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist"></a>
## UO.ClearBadObjectList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearbadobjectlist-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearBadObjectList();
```

Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.

<a name="entry-api-uo-clearbadobjectlist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearbadobjectlist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="entry-api-uo-clearbadobjectlist-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Rappeler lorsque la liste est vide est sûr.
- Ne nettoie pas SetBadLocation et n’élimine pas les obstructions naturelles. Une nouvelle demande de mouvement ou de chemin utilise la liste effacée ; l'itinéraire précédemment démarré enregistre son propre instantané.

<a name="entry-api-uo-clearbadobjectlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearbadobjectlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-1-réinitialiser-les-règles-darticle---script-direct"></a>
#### 1. Réinitialiser les règles d'article - Script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; l'appel est enregistré sur une ligne distincte.
- Il n'y a aucun résultat true/false et il n'y a pas de nombre de règles supprimées.

```csharp
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-2-remplacer-lensemble-de-règles---fonction-de-script"></a>
#### 2. Remplacer l'ensemble de règles - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Après l'effacement, seul type=0x398C de n'importe quelle couleur est ajouté.
- Radius=2 exclut un carré 5×5 autour des éléments appropriés dans l'itinéraire suivant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="entry-api-uo-clearbadobjectlist-3-recalculer-le-chemin-après-réinitialisation-complète-des-interdictions-dapplication---classe-de-script"></a>
#### 3. Recalculer le chemin après réinitialisation complète des interdictions d'application - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux listes sont indépendantes : les deux commandes sont appelées pour réinitialiser les deux.
- Les trois carrés à l’est sont un exemple de cible. La praticabilité de la carte, l'altitude et la limite de recherche sont préservées ; un tableau vide est toujours un résultat valide.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadobjectlist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist--uoclearbadobjectlist"></a>
#### `UO.ClearBadObjectList()` — `UO.ClearBadObjectList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8c66bd14721298cc).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearchatuserignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearchatuserignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearchatuserignore) · [English](EN-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearchatuserignore) · [日本語](JA-UO-Commands-03#entry-api-uo-clearchatuserignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearchatuserignore)

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearchatuserignore-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearChatUserIgnore();
```

Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.

<a name="entry-api-uo-clearchatuserignore-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearchatuserignore-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-clearchatuserignore-comportement"></a>
### Comportement

- La suppression des filtres ne supprime pas les entrées de l'historique ni n'annule les filtres de texte AddJournalIgnore.

<a name="entry-api-uo-clearchatuserignore-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearchatuserignore-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Réactivez l'affichage des messages au nom du fournisseur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="entry-api-uo-clearchatuserignore-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearchatuserignore-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](FR-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearclassmask"></a>

[Українська](UO-Commands-04#entry-api-uo-clearclassmask) · [Русский](RU-UO-Commands-04#entry-api-uo-clearclassmask) · [English](EN-UO-Commands-03#entry-api-uo-clearclassmask) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearclassmask) · [Français](FR-UO-Commands-03#entry-api-uo-clearclassmask) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearclassmask) · [Español](ES-UO-Commands-03#entry-api-uo-clearclassmask) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearclassmask) · [日本語](JA-UO-Commands-03#entry-api-uo-clearclassmask) · [한국어](KO-UO-Commands-03#entry-api-uo-clearclassmask)

<a name="entry-api-uo-clearclassmask-uoclearclassmask"></a>
## UO.ClearClassMask

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearclassmask-signatures-c"></a>
### Signatures C

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? name);
```

Supprime une règle d'équipement personnalisée ou toutes les règles du runtime de script actuel. Utile avant de reconfigurer des ensembles ou de désactiver la priorité temporaire.

<a name="entry-api-uo-clearclassmask-paramètres"></a>
### Paramètres

- `name` — Nom facultatif transmis à SetClassMask. Le cas n'est pas important. Sans arguments, toutes les règles de ce runtime sont supprimées. Ce n'est pas une chaîne de priorité : "mage|tank" n'est pas autorisé ici ; supprimez-en un à la fois ou appelez sans arguments.

<a name="entry-api-uo-clearclassmask-valeur-de-retour"></a>
### Valeur de retour

int — nombre de règles supprimées. Avec le nom 1 signifie supprimé, 0 - une telle règle n'existait pas. Sans arguments, 0..N, et non un indicateur booléen, est renvoyé. Par conséquent, comparez le résultat global avec > 0, et non avec true.

<a name="entry-api-uo-clearclassmask-comportement"></a>
### Comportement

- N'annule pas une attaque déjà envoyée et n'arrête pas le script. Ne change pas l'équipement du personnage.
- Une fois supprimé, le nom reste inconnu du prochain AttackNearest. Supprimez-le également de classMask ou enregistrez-le à nouveau ; un nom inconnu bloque toute sélection.
- Les temps d'exécution des autres personnes et leurs règles ne sont pas affectés. Pour une recherche régulière sans cours, utilisez classMask=-1 plutôt que l'ensemble de vêtements obligatoire vide.

<a name="entry-api-uo-clearclassmask-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearclassmask-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ClearClassMask();
UO.Print("ClearClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-clearclassmask-1-supprimez-la-classe-temporaire-et-utilisez-la-classe-restante---script-direct"></a>
#### 1. Supprimez la classe temporaire et utilisez la classe restante - script direct

**Paramètres et déroulement de l’exécution :**

- La suppression ne change pas d’arme et ne met pas fin au combat. Cela ne fait que modifier la classification ultérieure.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-2-recréer-toutes-les-règles-pour-une-autre-tâche---fonction-de-script"></a>
#### 2. Recréer toutes les règles pour une autre tâche - fonction de script

**Paramètres et déroulement de l’exécution :**

- supprimé — nombre de règles supprimées. Un nouvel ensemble est créé dans le même runtime, sans redémarrer le client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-3-réinitialiser-les-règles-et-accéder-à-la-cible-immédiate-normale---classe-de-scénario"></a>
#### 3. Réinitialiser les règles et accéder à la cible immédiate normale - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Ne transmettez pas le nom distant : le résultat serait 0. -1 désactive uniquement les vêtements ; d'autres filtres continuent de fonctionner.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearclassmask-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearclassmask-uoclearclassmask--uoclearclassmask"></a>
#### `UO.ClearClassMask()` — `UO.ClearClassMask()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](FR-Runtime-Helpers-B#helper-b0630efda832f0ad).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](FR-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(null)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a name="entry-api-uo-clearclassmask-uoclearclassmaskname--uoclearclassmaskany"></a>
#### `UO.ClearClassMask(name)` — `UO.ClearClassMask(Any)`

**Paramètres:** `name` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](FR-Runtime-Helpers-4#helper-40c20bfd791b7655).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](FR-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](FR-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearcontextmenu"></a>

[Українська](UO-Commands-04#entry-api-uo-clearcontextmenu) · [Русский](RU-UO-Commands-04#entry-api-uo-clearcontextmenu) · [English](EN-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Français](FR-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Español](ES-UO-Commands-03#entry-api-uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearcontextmenu) · [日本語](JA-UO-Commands-03#entry-api-uo-clearcontextmenu) · [한국어](KO-UO-Commands-03#entry-api-uo-clearcontextmenu)

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu"></a>
## UO.ClearContextMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearcontextmenu-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearContextMenu();
```

Supprime le modèle de menu contextuel local actuel.

<a name="entry-api-uo-clearcontextmenu-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearcontextmenu-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-clearcontextmenu-comportement"></a>
### Comportement

- Appelle Dispose sur ServerMenus.Context s'il existe un modèle ; un nouveau menu de serveur peut apparaître après la prochaine requête. Ce n'est pas CloseMenu.

<a name="entry-api-uo-clearcontextmenu-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearcontextmenu-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime le modèle de menu contextuel local actuel.

```csharp
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Supprimez le menu contextuel local après avoir lu l'instantané.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="entry-api-uo-clearcontextmenu-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearcontextmenu-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-fcfa5ca733504de5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](FR-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfigures"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfigures) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfigures) · [English](EN-UO-Commands-03#entry-api-uo-clearfigures) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfigures) · [Français](FR-UO-Commands-03#entry-api-uo-clearfigures) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfigures) · [Español](ES-UO-Commands-03#entry-api-uo-clearfigures) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfigures) · [日本語](JA-UO-Commands-03#entry-api-uo-clearfigures) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfigures)

<a name="entry-api-uo-clearfigures-uoclearfigures"></a>
## UO.ClearFigures

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearfigures-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearFigures();
```

Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.

<a name="entry-api-uo-clearfigures-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearfigures-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-clearfigures-comportement"></a>
### Comportement

- Efface WorldMapGump.ClearBadNewbieMapFigures et state.MapFigures. La carte de base et UserStatics ne sont pas modifiés.
- ClearBadNewbieMapFigures efface la collection statique de WorldMapGump en cours, puis la commande efface MapFigures de son état d'exécution. Cette étendue de nettoyage est déterminée par la collection globale de clients, et pas seulement par le nom du script appelant.
- Les étiquettes de carte personnalisées habituelles (userMarkers.usr) sont conservées.

<a name="entry-api-uo-clearfigures-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearfigures-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.

```csharp
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Créez une forme locale pour la carte actuelle, puis supprimez toutes les formes personnalisées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="entry-api-uo-clearfigures-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfigures-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](FR-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfindlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfindlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfindlist) · [English](EN-UO-Commands-03#entry-api-uo-clearfindlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfindlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearfindlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfindlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearfindlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfindlist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearfindlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfindlist)

<a name="entry-api-uo-clearfindlist-uoclearfindlist"></a>
## UO.ClearFindList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearfindlist-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? list);
```

Supprime les définitions d'un ensemble de recherche nommé ou de tous les ensembles AddFindList du runtime actuel. Utilisé avant de reconfigurer les filtres pour empêcher l’accumulation de règles.

<a name="entry-api-uo-clearfindlist-paramètres"></a>
### Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "butin". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés. Si l'argument est manquant, TOUTES les définitions de AddFindList dans ce runtime sont supprimées.

<a name="entry-api-uo-clearfindlist-valeur-de-retour"></a>
### Valeur de retour

void : Aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas sur true/1. L'état des définitions peut être déduit UO.InfoFindList() ; la recherche elle-même est lancée séparément via UO.FindList().

<a name="entry-api-uo-clearfindlist-comportement"></a>
### Comportement

- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- Un nom inexistant est en sécurité : rien n'est supprimé. La commande ne supprime pas les éléments du jeu, n'efface pas Ignore et n'annule pas le mouvement.

<a name="entry-api-uo-clearfindlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearfindlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="entry-api-uo-clearfindlist-1-reconfiguration-dun-ensemble---script-direct"></a>
#### 1. Reconfiguration d'un ensemble - script direct

**Paramètres et déroulement de l’exécution :**

- À l’intérieur de BuildLoot, seul le butin est effacé. Les autres ensembles nommés de ce script sont conservés.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="entry-api-uo-clearfindlist-2-remplacer-lensemble-saisonnier-conserver-la-fonction-de-script-de-rechange"></a>
#### 2. Remplacer l'ensemble saisonnier, conserver la fonction de script de rechange

**Paramètres et déroulement de l’exécution :**

- Le registre SEASON n'est pas important. il reste des réserves ; en saison, il n'y a désormais que les nouveaux type/hue. Après le nettoyage, l'enregistrement est d'abord ajouté, puis la recherche par nom est autorisée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-clearfindlist-3-réinitialisation-complète-avant-le-nouveau-mode-script---classe-de-script"></a>
#### 3. Réinitialisation complète avant le nouveau mode script - classe de script

**Paramètres et déroulement de l’exécution :**

- ClearFindList() affecte toutes les définitions du runtime actuel, donc un formulaire auto-nommé est généralement préférable pour une procédure de bibliothèque.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfindlist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearfindlist-uoclearfindlist--uoclearfindlist"></a>
#### `UO.ClearFindList()` — `UO.ClearFindList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a name="entry-api-uo-clearfindlist-uoclearfindlistlist--uoclearfindlistany"></a>
#### `UO.ClearFindList(list)` — `UO.ClearFindList(Any)`

**Paramètres:** `list` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cleargumpsignore"></a>

[Українська](UO-Commands-04#entry-api-uo-cleargumpsignore) · [Русский](RU-UO-Commands-04#entry-api-uo-cleargumpsignore) · [English](EN-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Français](FR-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Español](ES-UO-Commands-03#entry-api-uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-cleargumpsignore) · [日本語](JA-UO-Commands-04#entry-api-uo-cleargumpsignore) · [한국어](KO-UO-Commands-03#entry-api-uo-cleargumpsignore)

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-cleargumpsignore-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearGumpsIgnore();
```

Efface les deux ensembles de runtime gump ID et gump serial ignorés.

<a name="entry-api-uo-cleargumpsignore-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-cleargumpsignore-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-cleargumpsignore-comportement"></a>
### Comportement

- Ne ferme pas les fenêtres. Une fois effacé, GetGumpInfo peut à nouveau renvoyer un instantané du gump précédemment ignoré.

<a name="entry-api-uo-cleargumpsignore-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-cleargumpsignore-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Efface les deux ensembles de runtime gump ID et gump serial ignorés.

```csharp
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Supprimez la règle d'ignorance ajoutée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="entry-api-uo-cleargumpsignore-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cleargumpsignore-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore--uocleargumpsignore"></a>
#### `UO.ClearGumpsIgnore()` — `UO.ClearGumpsIgnore()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-cf53488cc8e74306).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearignorelist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearignorelist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearignorelist) · [English](EN-UO-Commands-03#entry-api-uo-clearignorelist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearignorelist) · [Français](FR-UO-Commands-03#entry-api-uo-clearignorelist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearignorelist) · [Español](ES-UO-Commands-03#entry-api-uo-clearignorelist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearignorelist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearignorelist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearignorelist)

<a name="entry-api-uo-clearignorelist-uoclearignorelist"></a>
## UO.ClearIgnoreList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearignorelist-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? list);
```

Réinitialise les exceptions de recherche. Avec un nom - un seul ensemble type/hue. Aucun argument - tous les ensembles nommés et tous les serial ajoutés via Ignore. Il est utile de démarrer un nouveau tri avec des règles claires.

<a name="entry-api-uo-clearignorelist-paramètres"></a>
### Paramètres

- `list` — Nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'élément, ni le conteneur serial, ni le nom de FindList. Facultatif. Son absence signifie une réinitialisation générale, et pas seulement de la liste active.

<a name="entry-api-uo-clearignorelist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Utiliser sur une ligne séparée sans var result = et sans vérifier =true. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

<a name="entry-api-uo-clearignorelist-comportement"></a>
### Comportement

- ClearIgnoreList("name") est équivalent en résultat à DeleteIgnoreList("name"). Une chaîne vide n'est pas autorisée ici ; pour désactiver sans supprimer, utilisez SelectIgnoreList("").
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient la serial spécifique. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles pour diriger UseObject/MoveItem ; ce n'est pas Hide ou interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement par défaut. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, le cas échéant, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments, et l'énumération verbale FindMobile(humain, proche,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) supprime une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.

<a name="entry-api-uo-clearignorelist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearignorelist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="entry-api-uo-clearignorelist-1-effacer-lensemble-temporaire-conserver-le-reste---script-direct"></a>
#### 1. Effacer l'ensemble temporaire, conserver le reste - script direct

**Paramètres et déroulement de l’exécution :**

- Supprimé temporairement, Keep continue d'exclure les robes. La liste régulière serial n'est pas effacée.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="entry-api-uo-clearignorelist-2-démarrer-la-recherche-sans-exceptions-précédentes---fonction-de-script"></a>
#### 2. Démarrer la recherche sans exceptions précédentes - fonction de script

**Paramètres et déroulement de l’exécution :**

- Sans arguments, les deux types d'exceptions sont levées. Les anciennes variables/tableaux ne sont pas effacés. Le nouveau FindType régénère le résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearignorelist-3-remplacer-le-contenu-de-lensemble---classe-de-script"></a>
#### 3. Remplacer le contenu de l'ensemble - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les anciennes règles de tri ont été supprimées avant que de nouvelles soient ajoutées : tout l'or et uniquement la coloration 0x0044 sur la robe. Entre des commandes distinctes, un autre script peut voir un état intermédiaire.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearignorelist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearignorelist-uoclearignorelist--uoclearignorelist"></a>
#### `UO.ClearIgnoreList()` — `UO.ClearIgnoreList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](FR-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](FR-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](FR-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a name="entry-api-uo-clearignorelist-uoclearignorelistlist--uoclearignorelistany"></a>
#### `UO.ClearIgnoreList(list)` — `UO.ClearIgnoreList(Any)`

**Paramètres:** `list` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](FR-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](FR-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](FR-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearinfowindow"></a>

[Українська](UO-Commands-04#entry-api-uo-clearinfowindow) · [Русский](RU-UO-Commands-04#entry-api-uo-clearinfowindow) · [English](EN-UO-Commands-03#entry-api-uo-clearinfowindow) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearinfowindow) · [Français](FR-UO-Commands-03#entry-api-uo-clearinfowindow) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearinfowindow) · [Español](ES-UO-Commands-03#entry-api-uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearinfowindow) · [日本語](JA-UO-Commands-04#entry-api-uo-clearinfowindow) · [한국어](KO-UO-Commands-03#entry-api-uo-clearinfowindow)

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow"></a>
## UO.ClearInfoWindow

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearinfowindow-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearInfoWindow();
```

Efface les lignes de la fenêtre de texte du client.

<a name="entry-api-uo-clearinfowindow-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearinfowindow-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-clearinfowindow-comportement"></a>
### Comportement

- TextClear efface le tampon ; si la fenêtre était ouverte, la met à jour avec un contenu vide. La fenêtre ne se ferme pas nécessairement.

<a name="entry-api-uo-clearinfowindow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearinfowindow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Efface les lignes de la fenêtre de texte du client.

```csharp
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Effacez une ligne de fenêtre de texte précédemment ajoutée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="entry-api-uo-clearinfowindow-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearinfowindow-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](FR-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournal) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournal) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournal)

<a name="entry-api-uo-clearjournal-uoclearjournal"></a>
## UO.ClearJournal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearjournal-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearJournal();
```

Supprime les lignes du journal local partagé.

<a name="entry-api-uo-clearjournal-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearjournal-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur d'accès et la sélection de script actuelle sont réinitialisés.

<a name="entry-api-uo-clearjournal-comportement"></a>
### Comportement

- Le buffer partagé est disponible pour tous les scripts : les lignes supprimées ne sont plus présentes. Les instantanés précédemment enregistrés par d'autres scripts peuvent rester, mais leur index deviendra -1.
- Sans filtre de texte, l'intégralité du tampon Classic UO est effacée, y compris le système. Le fichier journal local et les messages du serveur ne sont pas supprimés.

<a name="entry-api-uo-clearjournal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearjournal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearJournal");
UO.ClearJournal();
```

<a name="entry-api-uo-clearjournal-1-effacer-la-zone-de-journal-sélectionnée---script-direct"></a>
#### 1. Effacer la zone de journal sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. Toutes les lignes du buffer partagé sont supprimées.
- Le dernier compteur de recherche devient 0 ; Print peut ajouter une nouvelle ligne après l'effacement.

```csharp
UO.ClearJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearjournal-2-effacer-avant-dattendre---fonction-de-script"></a>
#### 2. Effacer avant d'attendre - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La suppression a lieu avant que l'horodatage ne soit enregistré. 1000 - attente limitée en millisecondes.
- Un horodatage suffit généralement pour exclure les anciens messages ; Le nettoyage affecte également d'autres scripts.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearjournal-3-cocher-réinitialiser-lentrée-sélectionnée---classe-de-script"></a>
#### 3. Cocher Réinitialiser l'entrée sélectionnée - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après avoir nettoyé le script actuel index=-1, même si seule une partie du tampon a été supprimée.
- La variable texte stocke la copie précédemment lue et GetFoundedText a déjà été effacé.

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
        var text = UO.Journal(0);
        UO.ClearJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearjournal-uoclearjournal--uoclearjournal"></a>
#### `UO.ClearJournal()` — `UO.ClearJournal()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-062ccd5908b91ff8).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](FR-Runtime-Helpers-9#helper-9e196c36580c027b): `DeleteJournal()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournalignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournalignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournalignore) · [English](EN-UO-Commands-03#entry-api-uo-clearjournalignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournalignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournalignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournalignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournalignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournalignore) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournalignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournalignore)

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore"></a>
## UO.ClearJournalIgnore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-clearjournalignore-signatures-c"></a>
### Signatures C

```csharp
void UO.ClearJournalIgnore();
```

Supprime tous les filtres de texte JournalManager.

<a name="entry-api-uo-clearjournalignore-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-clearjournalignore-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-clearjournalignore-comportement"></a>
### Comportement

- La suppression des filtres ne supprime pas l'historique ni n'annule les filtres de nom AddChatUserIgnore.

<a name="entry-api-uo-clearjournalignore-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-clearjournalignore-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearJournalIgnore");
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime tous les filtres de texte JournalManager.

```csharp
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Autorisez le texte Vous voyez à s’afficher à nouveau.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

<a name="entry-api-uo-clearjournalignore-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournalignore-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore--uoclearjournalignore"></a>
#### `UO.ClearJournalIgnore()` — `UO.ClearJournalIgnore()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-10fd624dfcfa2ea5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](FR-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


