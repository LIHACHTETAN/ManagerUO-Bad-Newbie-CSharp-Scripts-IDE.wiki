[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## Paramètres

- `subrutineName` - Chaîne facultative : nom de la procédure en cours d'exécution, par exemple Harvest ; ou la clé exacte du répertoire, par exemple Harvest.csx::Main. Le cas n'est pas important. "tout" signifie tout arrêter et équivaut à UO.TerminateAll(). Une chaîne vide, comme aucun argument, sélectionne la dernière procédure en cours d'exécution. Un nom inconnu non vide n'arrête rien.

## Valeur de retour

void : la commande ne renvoie pas de nombre et n'attend pas la fin du thread de travail. Elle demande immédiatement une annulation. L'exécution s'arrête au prochain contrôle d'annulation ; les pauses, les points d'arrêt et les attentes intégrées sont interrompus. Les actions du serveur déjà envoyées avant l'annulation ne sont pas annulées.

## Comportement

- UO.Terminate() sélectionne les procédures par ordre d'exécution plutôt que par nom, ligne d'éditeur, heure de la dernière action ou ordre d'affichage. Une procédure en pause est également considérée comme en cours d'exécution.
- La cible locale appartenant à ce parcours est effacée et la route automatique restante est annulée. L'annulation du mouvement est effectuée sur le fil de jeu ; si l'itinéraire a déjà été remplacé par un autre trajet ou un autre utilisateur, l'ancien propriétaire ne l'arrête pas. Les étapes envoyées au serveur ne sont pas rappelées.
- La commande reste disponible lorsque le paramètre pour un lancement simultané est activé. Une procédure annulée libère de l'espace uniquement après que son thread de travail a été effacé ; Avant cela, le nouveau lancement est ignoré.
- L'arrêt par nom annule également les démarrages en attente correspondants. Les procédures terminées ne sont pas modifiées. Le client signale l'absence de lancement approprié dans le statut. Un appel bloqué vers un plugin natif tiers qui ne prend pas en charge l'annulation ne peut pas être interrompu en toute sécurité en supprimant de force le thread.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Arrêtez de récolter par votre nom, en laissant d'autres procédures - script direct

**Paramètres et déroulement de l’exécution :**

- Le paramètre unique subrutineName reçoit la valeur procedureName, qui est la chaîne Harvest.
- Toutes les procédures exécutées simultanément portant le nom Harvest sont annulées, y compris à partir de différents fichiers. Une procédure portant un nom différent, tel que Heal, continue de s'exécuter.
- Print indique qu'une demande d'annulation a été envoyée, plutôt que de confirmer l'achèvement de tous les fils de discussion. Cette méthode utilitaire doit pouvoir s'exécuter ; lorsque l'interdiction des procédures parallèles est activée, utilisez le même UO.Terminate("Harvest") directement dans la macro de commande.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. Sélectionnez Principal uniquement à partir d'un fichier spécifique - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le paramètre subrutineName reçoit la clé complète Harvest.csx::Main : le nom du fichier relatif à Autoload, deux deux-points et le nom de la procédure.
- Remplacez l'exemple de clé par la clé exacte de votre procédure. Pour la deuxième annonce du même nom, l'annuaire peut contenir le suffixe #2.
- Cette clé ne correspond pas à heal.csx::Main : l'autre fichier reste en cours d'exécution. Si la clé n'est pas trouvée, aucune procédure aléatoire n'est sélectionnée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Formulaire de console compatible via Exec - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Exec reçoit un paramètre de commande de chaîne. À l'intérieur de la ligne, terminate est une commande et Harvest est son seul argument avec le nom de la procédure.
- Il s'agit de la même demande d'arrêt que UO.Terminate("Harvest"). Dans le chat de jeu, le préfixe standard est, terminez Harvest.
- N'ajoutez pas le nom du fichier à la place du nom de la procédure sans le ::; séparateur. Pour une sélection précise, utilisez le formulaire de l’exemple précédent.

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. Arrêter la dernière exécution lorsque la santé est faible - script direct

**Paramètres et déroulement de l’exécution :**

- Le formulaire sans arguments sélectionne le dernier script en cours d'exécution, y compris celui en pause. Il s’agit d’une politique d’exemple et non d’une réponse obligatoire à une mauvaise santé ; un message s'affiche avant la demande d'annulation.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
