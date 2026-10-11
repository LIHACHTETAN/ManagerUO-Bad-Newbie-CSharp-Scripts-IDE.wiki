[Українська](API-UO-SetEvent) · [Русский](RU-API-UO-SetEvent) · [English](EN-API-UO-SetEvent) · [Deutsch](DE-API-UO-SetEvent) · [Français](FR-API-UO-SetEvent) · [Italiano](IT-API-UO-SetEvent) · [Español](ES-API-UO-SetEvent) · [繁體中文](ZH-TW-API-UO-SetEvent) · [日本語](JA-API-UO-SetEvent) · [한국어](KO-API-UO-SetEvent)

# UO.SetEvent

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetEvent(object? arg0, object? arg1);
void UO.SetEvent(object? arg0, object? arg1, object? arg2);
void UO.SetEvent(object? arg0, object? arg1, object? arg2, object? arg3);
```

Active ou désactive la surveillance des changements dans l'état du personnage et vous permet de sélectionner une réaction unique ou répétitive. Par exemple, vous pouvez annuler la cible restante une fois après la mort ou recevoir des avertissements concernant une faible endurance. Le gestionnaire est spécifié séparément de la condition ; le script principal doit continuer à exécuter UO.Wait.

## Paramètres

- `name` — Une chaîne avec l'un des cinq noms suivants : ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Le cas n’est pas important ; le préfixe ev est acceptable, par exemple evChangeMana. Les espaces autour des bords sont supprimés. Il n'existe pas de catalogue numérique des événements ; un nom arbitraire ne crée pas de nouvel événement.
- `nameValue` — Même nom d'événement que name ; il s'agit du nom du premier paramètre sous une forme à quatre arguments, et non d'une valeur facultative.
- `stateValue` - true/1 active la surveillance, false/0 se désabonne. Transmettez les valeurs booléennes sans guillemets. Dans une conversion numérique, tout entier non nul inclut une observation. La désactivation n'attend ni n'arrête un gestionnaire déjà en cours d'exécution.
- `repeatOrHandler` — Le troisième argument a deux objectifs. Une chaîne non numérique non vide, telle que "OnManaChanged", spécifie un gestionnaire de répétition automatique. Nombre/bool définit la répétition uniquement : false/0 — une opération, true/1 — répétition ; aucun gestionnaire n'est affecté dans ce formulaire. La chaîne "1" est également numérique et n'est pas un nom de procédure. Pour un gestionnaire unique, utilisez quatre arguments.
- `repeatValue` - Sous la forme à quatre arguments : false/0 - supprimer l'abonnement après la première transition détectée, true/1 - le laisser pour les prochaines modifications. Un abonnement unique est également annulé lorsque le gestionnaire n'est pas trouvé ou que le gestionnaire refuse son lancement ; Ne confondez pas la détection d’un événement avec la réussite d’une procédure.

## Valeur de retour

void - aucune valeur. Appel sur une ligne séparée, sans résultat var = et sans comparaison avec true/1. La finalisation de l'enregistrement ne confirme pas que le gestionnaire a été trouvé, démarré ou que le serveur a effectué une action. Si le nom de la procédure n'est pas trouvé sur l'événement, l'appel n'a pas lieu.

## Comportement

- Deux arguments : false désactive l'événement ; true implique une observation répétée sans gestionnaire. Toute procédure portant un nom correspondant n'est pas automatiquement remplacée. Ce formulaire ne renvoie pas de résultat et ne remplace pas le test HP/Mana/Dead.
- Les quatre arguments spécifient explicitement le nom de l'événement, l'activation, la répétition et le gestionnaire. Les deux paramètres booléens sont écrits sans guillemets. false/0 = one-shot : la souscription est désabonnée après la première transition détectée, et non après la fin du gestionnaire.
- Le réenregistrement d'un événement remplace ses paramètres précédents et mémorise l'état actuel comme nouveau point de référence. Les abonnements SetEvent et SetEventProc à un nom normalisé dans un script utilisent un seul enregistrement et ne s'accumulent pas.
- ChangeHitPoints compare le HP self actuel avec l'instantané précédent ; se déclenche à la fois lors de la perte et du rétablissement de la santé. ChangeMana et ChangeStamina réagissent de la même manière dans les deux sens. Il ne s'agit pas seulement de dégâts, de consommation de mana ou de fatigue.
- La mort est déclenchée lors de la transition vivant → mort. L'enregistrement d'un personnage déjà mort n'appelle pas immédiatement le gestionnaire ; mourir à nouveau après la résurrection peut le déclencher à nouveau.
- SeeNewPlayer compare l'ensemble des mobiles téléchargés hors 0 et self. Le nom ne signifie pas tester le joueur réel : cela inclut NPC et les créatures. Un ou plusieurs nouveaux serial par vérification provoquent une tentative de démarrage. Le retour du mobile disparu de l'ensemble chargé peut également être considéré comme une nouvelle apparition. ID n'est pas transmis au gestionnaire - les objets nécessaires doivent être trouvés séparément.
- UO.Wait et WaitAsync divisent l'attente en intervalles allant jusqu'à 25 ms et vérifient les événements après chacun ; UO.Wait(0) effectue également le contrôle. Il s'agit d'interroger l'état disponible plutôt que d'intercepter chaque paquet réseau : des changements et des retours rapides entre les vérifications peuvent être manqués. Il n'y a pas de surveillance constante dans un cycle de calcul sans UO.Wait ou après la fin du script principal.
- Le nom du gestionnaire est pré-associé au délégué C# via RegisterRoutine. Le rappel est exécuté de manière asynchrone dans cette session ; une tâche ne se superpose pas à elle-même. Après la fin du scénario principal, ses autres actions sont interdites.
- Un abonnement fait référence à une instance d'un script en cours d'exécution. Supprimez-le dans Main, qui l'a créé : la commande du même nom dans un gestionnaire lancé séparément modifiera ses propres abonnements. La désinscription n’arrête pas un gestionnaire déjà en cours d’exécution. Utilisez try/`finally` pour une sortie normale ou une erreur gérable ; forcer l'arrêt arrête également l'interrogation ultérieure de ce script.
- Un nom d'événement inconnu et non vide est rejeté avec un message système lors de l'enregistrement. Un nom vide ne fait rien. La présence d'un gestionnaire est vérifiée uniquement lorsqu'elle est déclenchée ; Il est préférable de détecter à l'avance une erreur dans son nom via SubExists et de vérifier le script dans IDE.

Dans C# le gestionnaire doit être explicitement enregistré : RegisterRoutine("Handler", Handler). Les modifications apportées à HP, au mana et à l'endurance passent par la file d'attente des événements natifs ; La mort et SeeNewPlayer sont comparés à des instantanés du monde local. Les abonnements directs avec arguments sont disponibles via SubscribeEvent("UO.JournalEntry", handler) et des noms natifs similaires. Tous les abonnements sont libérés lorsque cette exécution est terminée ou annulée.

## Fichiers C# téléchargés

En plus des délégués locaux, le gestionnaire actuel prend en charge les entrées C# explicitement chargées avec une clé comme Child.csx::Main. SubExists et FunRunning acceptent une telle clé ; CallSub exécute le fichier sans Args, et Exec("exec Child.csx::Main 'north gate' 42") passe Args. La clé avec des espaces est entourée de guillemets à l'intérieur de Exec. Un nom court unique est acceptable, un nom ambigu ne sélectionne pas un fichier au hasard. L'inscription locale est prioritaire. Un lancement de fichier a son propre contexte et sa propre durée de vie dans le monde/gestionnaire actuel ; les délégués locaux appartiennent à l'exécution qui les a inscrits.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Annuler une cible incomplète une fois après la mort - script direct

**Paramètres et déroulement de l’exécution :**

- L'observation dure huit secondes. La mort d'un personnage déjà mort n'appelle pas immédiatement le gestionnaire. Le deuxième événement de décès après la résurrection n'est plus traité dans cet exemple.
- Le gestionnaire vérifie le curseur actif de la cible au moment de l'exécution et appelle ensuite CancelTarget. Une file d'attente préparée sans curseur actif n'est pas annulée dans cet exemple. Le script ne ressuscite pas le personnage, n'arrête pas tous les scripts et ne termine pas Main. N'exécutez pas l'exemple si vous souhaitez garder la cible active.

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Avertissement d'endurance répété : forme courte - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 24 × 250 ms – six secondes. 10 est notre seuil dans le gestionnaire, pas l'argument supplémentaire SetEvent. L'augmentation de l'endurance est également provoquée par le gestionnaire, mais avec une valeur de 10 le message ne s'affiche pas.
- true, "OnFatigue" est différent de true, true : cette dernière option spécifie la répétition sans procédure. Le script n'augmente pas l'endurance et ne modifie pas la vitesse du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Basculer le gestionnaire de mana sans accumuler d'abonnements - classe de script

**Paramètres et déroulement de l’exécution :**

- Pendant les deux premières secondes, chaque changement détecté déclenche OnManaLog. Pendant les trois secondes suivantes, OnLowMana est utilisé. L’enregistrement d’un deuxième gestionnaire ne le déclenche pas en soi.
- Le remplacement n’interrompt pas l’ancienne procédure déjà en cours. Ces gestionnaires courts n’utilisent pas les variables locales principales. Si l'imposition de procédures est interdite, le manager peut refuser le lancement - pour ce mode, vérifiez Mana directement dans Main.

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
