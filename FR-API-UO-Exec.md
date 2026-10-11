[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Exec(object? arg0);
```

Exécute une commande de jeu de texte ou exécute un délégué C# enregistré ou un fichier C# chargé.

## Paramètres

- `arg0` - chaîne de commande : par exemple, "useskill Hiding", "exec Worker 42" ou "exec Child.csx::Main 'north gate' 42". Une expression C# comme 2+3 à l'intérieur d'une chaîne n'est pas automatiquement évaluée.

## Valeur de retour

void : aucun résultat. La restitution du contrôle ne signifie pas la fin du lancement ni la confirmation de l'action du jeu par le serveur.

## Comportement

- Le registre local RegisterRoutine est vérifié en premier. "Name args", "exec Name args" et "_exec Name args" sont pris en charge. Le délégué reçoit string[] : l'argument 42 reste la chaîne "42", et '00123' conserve les zéros non significatifs. Les guillemets simples ou doubles concatènent un argument avec des espaces ; '' spécifie une chaîne vide. Un devis non fermé provoque une erreur. Dans cet itinéraire, la barre oblique inverse est conservée littéralement ; N'utilisez pas la syntaxe d'échappement C# dans le texte de commande pré-écrit.
- Le délégué local s'exécute de manière asynchrone. Pour attendre la fin, utilisez FunRunning et WaitAsync. Le redémarrage du nom actif ne crée pas de copie et ne supprime pas la pause. L'erreur d'assistance est transmise au script principal au point de contrôle.
- Les entrées de fichier explicitement chargées sont démarrées par le gestionnaire actuel avec son propre Args et sa propre durée de vie. Le simple fait d'accepter la demande de lancement ne signifie pas que le fichier a fini de fonctionner.
- Les commandes de jeu régulières sont transmises au répartiteur natif. Les contrats de paramètres de la commande UO correspondante y sont stockés ; Print/Msg/Say/ConsolePrint/TextPrint combinent le reste de la ligne en texte. Pour les types et expressions C# précis, utilisez un appel direct comme UO.UseSkill("Hiding"). Une commande inconnue, des arguments non valides ou des guillemets peuvent provoquer l'interception d'une exception par try/catch.
- Alias ​​de console : sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, Canceltarget → CancelTarget, Cancelmove → MoveOff.

## Fichiers C# téléchargés

En plus des délégués locaux, le gestionnaire actuel prend en charge les entrées C# explicitement chargées avec une clé comme Child.csx::Main. SubExists et FunRunning acceptent une telle clé ; CallSub exécute le fichier sans Args, et Exec("exec Child.csx::Main 'north gate' 42") passe Args. La clé avec des espaces est entourée de guillemets à l'intérieur de Exec. Un nom court unique est acceptable, un nom ambigu ne sélectionne pas un fichier au hasard. L'inscription locale est prioritaire. Un lancement de fichier a son propre contexte et sa propre durée de vie dans le monde/gestionnaire actuel ; les délégués locaux appartiennent à l'exécution qui les a inscrits.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Utiliser la compétence sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- Se cacher est le seul argument de UseSkill. En entrant dans le monde, le client envoie une demande pour utiliser la compétence ; le succès de la dissimulation est déterminé par le serveur. Même opération par appel direct : UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. Passer l'étiquette de chaîne à la procédure locale - fonction de script

**Paramètres et déroulement de l’exécution :**

- SelectSavedRoute est défini ci-dessous et enregistre le nom de l'itinéraire sélectionné. Les guillemets autour de 00123 conservent les zéros non significatifs. Exec exécute le délégué enregistré de manière asynchrone. La boucle avec FunRunning et WaitAsync attend explicitement qu'elle se termine, puis le script renvoie la chaîne 00123. Il s'agit d'une sauvegarde du nom d'entraînement, pas d'une commande de mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3. Exécuter un observateur séparé - Classe de script

**Paramètres et déroulement de l’exécution :**

- Exécutez ce script C# : RegisterRoutine associe le nom WeightWatch à la fonction déclarée de l'exécution en cours. exec WeightWatch démarre trois mesures de poids à intervalles 1000 ms et n'attend pas qu'elles se terminent. Le script principal reste actif pendant l'exécution de l'assistant local ; L'assistant ne dispose pas d'un index de gestionnaire distinct. Si la tâche est déjà en pause, Exec ne la reprend pas.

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
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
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

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4. Charger le script à partir du dossier avec des espaces - script direct

**Paramètres et déroulement de l’exécution :**

- Remplacez le chemin par le fichier C# existant par votre procédure principale. startscript charge le fichier et demande à Main de s'exécuter. Les guillemets appartiennent à la commande text ; les barres obliques inverses du chemin sont conservées. Voir IDE pour les erreurs de démarrage, car Exec ne renvoie pas d'accusé de réception.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
