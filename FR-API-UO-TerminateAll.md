[Українська](API-UO-TerminateAll) · [Русский](RU-API-UO-TerminateAll) · [English](EN-API-UO-TerminateAll) · [Deutsch](DE-API-UO-TerminateAll) · [Français](FR-API-UO-TerminateAll) · [Italiano](IT-API-UO-TerminateAll) · [Español](ES-API-UO-TerminateAll) · [繁體中文](ZH-TW-API-UO-TerminateAll) · [日本語](JA-API-UO-TerminateAll) · [한국어](KO-API-UO-TerminateAll)

# UO.TerminateAll

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.TerminateAll();
```

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void : aucun résultat. La commande demande l'annulation de toutes les exécutions en cours et rend le contrôle au code appelant s'il n'a pas lui-même été annulé. Les threads de travail sont nettoyés après le déclenchement de leurs contrôles d'annulation.

## Comportement

- La syntaxe exacte est UO.TerminateAll(), sans espace à l'intérieur du nom ni argument. UO.Terminate("all") est pris en charge comme notation alternative compatible.
- Arrête les procédures en cours d'exécution, les procédures mises en pause et avec point d'arrêt manuellement, les attentes intégrées et les exécutions retardées enregistrées. Il est sécuritaire de rappeler lorsqu’il n’y a pas de travail.
- La suppression des sites touristiques locaux et des itinéraires automatiques prend en compte leurs propriétaires. Le parcours restant du script arrêté est annulé sur le thread de jeu ; le nouvel itinéraire de l'utilisateur qui l'a remplacé est enregistré. Les packages de mouvements déjà envoyés ne sont pas annulés.
- L'annulation n'annule pas les actions déjà envoyées au serveur. Le code de plug-in natif tiers sans prise en charge de l'annulation ne peut pas être détruit en toute sécurité avec le flux. Les nouveaux démarrages explicites après l'exécution de la commande sont autorisés ; lorsque la case est cochée, ils attendent que l'espace se libère dans le sens où la tentative est ignorée plutôt que mise en file d'attente jusqu'à ce que le nettoyage soit terminé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Empêcher tous les scripts de vérifier à l'intérieur d'un script de travail - script direct

**Paramètres et déroulement de l’exécution :**

- TerminateAll n'a aucun paramètre. La condition UO.Dead() vérifie la mort du personnage avant la prochaine itération.
- Lorsque la condition est remplie, l'exécution principale en cours et les exécutions restantes C# sont annulées. Le message Print se trouve avant l'arrêt, car après lui le code de cette procédure s'arrête.
- WaitAsync(250) spécifie la pause 250 millisecondes entre les vérifications dans cet exemple. La commande stop ne modifie pas la durée des pauses normales du script.

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Formulaire compatible avec all - fonction script

**Paramètres et déroulement de l’exécution :**

- Cette notation alternative utilise UO.Terminate avec un paramètre subrutineName="all". C'est l'équivalent de UO.TerminateAll().
- La chaîne all est une valeur spéciale, pas le nom de la procédure qui doit être déclarée. EmergencyStop est également annulé.
- Pour la touche de jeu d'urgence, utilisez la commande sur une ligne du premier exemple : la procédure séparée EmergencyStop est elle-même soumise à l'interdiction des exécutions parallèles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

### 3. Arrêter l'opération générale si un objet requis devient indisponible - classe de script

**Paramètres et déroulement de l’exécution :**

- GetSerial stocke serial l'objet requis, ici son propre sac à dos. Exists=0 signifie que cet objet est actuellement inconnu du client.
- TerminateAll est appelé sans arguments uniquement lorsque la condition sélectionnée n'est pas respectée. Cette politique arrête toutes les procédures, pas seulement le travail sur un sac à dos donné.
- Tout d'abord, le motif de l'arrêt s'affiche. Une fois la demande d'annulation effectuée, la procédure en cours prend également fin ; on ne peut pas compter sur la prochaine action.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Arrêtez tout travail après avoir perdu la connexion - script direct

**Paramètres et déroulement de l’exécution :**

- S'il n'y a pas de connexion, tous les démarrages sont arrêtés. La commande ne renvoie pas le nombre de scripts annulés et annule également l'exécution en cours.

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```
