[Українська](API-UO-SubExists) · [Русский](RU-API-UO-SubExists) · [English](EN-API-UO-SubExists) · [Deutsch](DE-API-UO-SubExists) · [Français](FR-API-UO-SubExists) · [Italiano](IT-API-UO-SubExists) · [Español](ES-API-UO-SubExists) · [繁體中文](ZH-TW-API-UO-SubExists) · [日本語](JA-API-UO-SubExists) · [한국어](KO-API-UO-SubExists)

# UO.SubExists

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.SubExists(object? arg0);
```

Vérifie si le délégué C# avec le nom spécifié est enregistré avec l'exécution en cours. Il s'agit d'un registre de fonctions de rappel pour une session donnée, sans recherche automatique de méthodes arbitraires par réflexion ; les entrées de fichiers explicitement chargées sont également accessibles par clé.

## Paramètres

- `arg0` est le nom de chaîne donné par RegisterRoutine. Les espaces autour des bords sont supprimés ; Les recherches de noms enregistrés ne sont pas sensibles à la casse.

## Valeur de retour

int : 1 - la condition est remplie, 0 - non remplie. Enregistrez le résultat d'un appel si plusieurs vérifications en ont besoin.

## Comportement

- L'inscription et les tâches appartiennent à la même exécution. Un autre personnage, profil ou exécution ultérieure possède son propre registre.
- RegisterRoutine accepte `Action`, `Func<Task>` ou un délégué avec un tableau d'arguments de chaîne pour Exec. La suppression de l'enregistrement n'exécute pas le code et empêche toute recherche ultérieure du nom.
- Le script principal doit rester actif tant que ses assistants sont nécessaires : une fois terminé, les tâches sont annulées et les inscriptions et abonnements sont libérés.
- FunRunning n'est pas un index de gestionnaire. GetScriptsList et GetScriptState décrivent des lancements de fichiers indépendants ; le rappel local ne reçoit pas d'index séparé.
- L'erreur de rappel est transmise au script principal lors de la prochaine vérification. Les boucles WaitAsync, UO.Wait et instrumentées C# prennent en charge la pause, l'annulation et le traitement de la file d'attente d'événements.

## Fichiers C# téléchargés

En plus des délégués locaux, le gestionnaire actuel prend en charge les entrées C# explicitement chargées avec une clé comme Child.csx::Main. SubExists et FunRunning acceptent une telle clé ; CallSub exécute le fichier sans Args, et Exec("exec Child.csx::Main 'north gate' 42") passe Args. La clé avec des espaces est entourée de guillemets à l'intérieur de Exec. Un nom court unique est acceptable, un nom ambigu ne sélectionne pas un fichier au hasard. L'inscription locale est prioritaire. Un lancement de fichier a son propre contexte et sa propre durée de vie dans le monde/gestionnaire actuel ; les délégués locaux appartiennent à l'exécution qui les a inscrits.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Exécuter la procédure facultative disponible - script direct

**Paramètres et déroulement de l’exécution :**

- La commande renvoie int : dans C# vérifiez le résultat != 0 ou le résultat == 1 ; une comparaison directe avec true n'est pas acceptable. La définition de WeightWatch est donnée ci-dessous et est enregistrée via RegisterRoutine avant l'appel de la commande.
- Enregistrez l'exemple dans un fichier séparé, chargez-le dans IDE/manager et exécutez Main pour que le reste des procédures se retrouve dans le répertoire. WeightWatch/ManaWatch - procédures d'entraînement entièrement définies ici : trois mesures poids/mana avec un intervalle de UO.Wait(1000), c'est-à-dire 1000 ms, sorties uniquement à l'entrée dans le monde. Il ne s’agit pas d’une surveillance continue ; une pause peut prolonger le temps. Pour l'exemple avec deux tâches, le lancement simultané de procédures doit être autorisé.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
if (Truth(Truth(UO.SubExists("WeightWatch")) == true))
{
    UO.CallSub("WeightWatch");
}

while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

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

### 2. Sélectionnez le gestionnaire de secours - fonction de script

**Paramètres et déroulement de l’exécution :**

- WeightWatch peut être chargé à partir d'un autre fichier. S'il n'est pas présent, le ManaWatch déclaré ici est sélectionné. Si le primaire est trouvé mais ne peut pas démarrer, il n'y aura pas de transition automatique vers le secondaire.
- Enregistrez l'exemple dans un fichier séparé, chargez-le dans IDE/manager et exécutez Main pour que le reste des procédures se retrouve dans le répertoire. WeightWatch/ManaWatch - procédures d'entraînement entièrement définies ici : trois mesures poids/mana avec un intervalle de UO.Wait(1000), c'est-à-dire 1000 ms, sorties uniquement à l'entrée dans le monde. Il ne s’agit pas d’une surveillance continue ; une pause peut prolonger le temps. Pour l'exemple avec deux tâches, le lancement simultané de procédures doit être autorisé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
    if (Truth(UO.SubExists("WeightWatch") == 1))
    {
        UO.CallSub("WeightWatch");
    }
    else if (Truth(UO.SubExists("ManaWatch")))
    {
        UO.CallSub("ManaWatch");
    }

    while (UO.FunRunning("ManaWatch") != 0)
        await WaitAsync(25);
    return null;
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
```

### 3. Vérifiez les deux définitions avant d'exécuter - classe de script

**Paramètres et déroulement de l’exécution :**

- HaveMonitors teste deux noms en utilisant &&. S’il en manque au moins un, Main n’appelle aucune tâche. Un ensemble de définitions est testé, ce qui ne garantit pas une exécution simultanée réussie.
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
        if (Truth(HaveMonitors()))
        {
            UO.CallSub("WeightWatch");
            UO.CallSub("ManaWatch");
        }

        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    dynamic HaveMonitors()
    {
        return UO.SubExists("WeightWatch") != 0 && UO.SubExists("ManaWatch") != 0;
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
