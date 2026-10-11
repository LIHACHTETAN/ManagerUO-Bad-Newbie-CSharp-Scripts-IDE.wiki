[Українська](API-UO-GetWalkUnmountTimer) · [Русский](RU-API-UO-GetWalkUnmountTimer) · [English](EN-API-UO-GetWalkUnmountTimer) · [Deutsch](DE-API-UO-GetWalkUnmountTimer) · [Français](FR-API-UO-GetWalkUnmountTimer) · [Italiano](IT-API-UO-GetWalkUnmountTimer) · [Español](ES-API-UO-GetWalkUnmountTimer) · [繁體中文](ZH-TW-API-UO-GetWalkUnmountTimer) · [日本語](JA-API-UO-GetWalkUnmountTimer) · [한국어](KO-API-UO-GetWalkUnmountTimer)

# UO.GetWalkUnmountTimer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int de 400 à 2000 inclus - intervalle configuré en millisecondes. La valeur par défaut est 400. Il s'agit du nombre de fois, pas de true/false, ni de ID, et non du nombre de cellules passées.

## Comportement

- Le réglage s'applique au mode marche. La valeur standard et minimale autorisée est 400 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifier l'intervalle actuel - script direct

**Paramètres et déroulement de l’exécution :**

- UO.GetWalkUnmountTimer() est appelé sans arguments. delayMs — intervalle de marche ; les autres modes ne sont pas mesurés ici.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2. Estimer la contribution des retards sur un itinéraire court - fonction scénario

**Paramètres et déroulement de l’exécution :**

- steps=5 est le nombre d'étapes à évaluer, pas un paramètre de commande. La multiplication donne uniquement la contribution des délais configurés ; il ne s'agit pas d'une promesse d'heure d'arrivée ou d'un délai d'attente d'itinéraire.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3. Supprimer le ralentissement précédemment ajouté - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent est comparé à 400 ms. L'intervalle standard est défini, les trois autres modes sont enregistrés. Le personnage ne bouge pas du défi lui-même.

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
