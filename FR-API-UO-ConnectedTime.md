[Українська](API-UO-ConnectedTime) · [Русский](RU-API-UO-ConnectedTime) · [English](EN-API-UO-ConnectedTime) · [Deutsch](DE-API-UO-ConnectedTime) · [Français](FR-API-UO-ConnectedTime) · [Italiano](IT-API-UO-ConnectedTime) · [Español](ES-API-UO-ConnectedTime) · [繁體中文](ZH-TW-API-UO-ConnectedTime) · [日本語](JA-API-UO-ConnectedTime) · [한국어](KO-API-UO-ConnectedTime)

# UO.ConnectedTime

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ConnectedTime();
```

Renvoie le tampon du calendrier de la dernière entrée réussie du personnage dans le monde. Vous aide à comprendre si la connexion a changé pendant l'attente ou la pause avant de continuer la même tâche.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

double : nombre de jours de 1899-12-30, partie fractionnaire - heure de la journée (OLE Date d'automatisation). 0 signifie que ce propriétaire de session n'est pas encore entré dans le monde. Après la déconnexion, la dernière marque d'entrée est conservée. Ce n'est pas bool ou la durée en secondes.

## Comportement

- Il n'y a pas d'arguments. L'historique est commun aux scripts d'un même propriétaire de session : démarrage tardif, pause et fermeture IDE ne modifient pas les marques. Un nouveau processus de session commence une nouvelle histoire ; ce n'est pas un journal de toutes les connexions.
- Une tentative de connexion échouée sans que le personnage n'apparaisse dans le monde n'est pas considérée comme une connexion réussie. Les contrôles hors ligne répétés ne modifient pas l'heure d'arrêt. Pour l'état actuel, utilisez UO.Connected() plutôt qu'une date non nulle.
- Les horloges sont extraites de l'horloge locale de l'ordinateur. La différence multipliée par 86400 donne les secondes calendaires ; Changer l’horloge/le fuseau horaire peut fausser les résultats. Pour les délais d'attente, utilisez Timer() monotone. Les appels individuels ne forment pas un instantané atomique ; la même marque n'est pas une connexion ID unique.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Demandez la toute première entrée - script direct

**Paramètres et déroulement de l’exécution :**

- 0 vérifie l'absence d'entrées dans ce processus particulier. Connect utilise le profil enregistré et demande uniquement une connexion. Cet exemple ne restaure pas intentionnellement une connexion déjà terminée.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Réinitialiser la cible attendue après une nouvelle connexion - fonction de script

**Paramètres et déroulement de l’exécution :**

- 30.0 — suivi du budget en quelques secondes Timer ; 250 — intervalle UO.Wait en ms. Après avoir modifié la marque d'entrée, CancelWaitTarget efface la cible différée précédente. S'il n'y a pas de nouvelle entrée, la boucle se termine sans cette action.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Tester la connexion avant de continuer - Classe de script

**Paramètres et déroulement de l’exécution :**

- SameConnection(connexion) renvoie bool. Nous sauvegardons la marque, attendons 500 ms, puis interdisons la poursuite s'il n'y a pas de connexion ou si l'entrée change. Il s'agit d'un nouveau test et non d'une garantie de disponibilité future du serveur.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
