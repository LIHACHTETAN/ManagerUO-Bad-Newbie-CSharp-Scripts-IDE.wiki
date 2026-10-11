[Українська](API-UO-StepQ) · [Русский](RU-API-UO-StepQ) · [English](EN-API-UO-StepQ) · [Deutsch](DE-API-UO-StepQ) · [Français](FR-API-UO-StepQ) · [Italiano](IT-API-UO-StepQ) · [Español](ES-API-UO-StepQ) · [繁體中文](ZH-TW-API-UO-StepQ) · [日本語](JA-API-UO-StepQ) · [한국어](KO-API-UO-StepQ)

# UO.StepQ

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Demande une étape dans la file d'attente ; le formulaire complémentaire peut attendre que la file d'attente se libère et soit confirmée.

## Paramètres

- `direction` — Direction 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. L'implémentation applique un &7; utilisez 0..7 pour plus de clarté.
- `run` - true/1 - requête d'exécution, false/0 - étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.
- `timeout` — Temps d'attente de file d'attente facultatif en ms. 0/negative n'attend pas la sortie ; avec waitForAck=true et timeout=0 la confirmation est attendue avant 10000 ms. Si la valeur est positive, l'attente de confirmation reçoit une période distincte de même durée.
- `queue` — Indicateur facultatif, par défaut true. false transmet forcePacket lors de la demande d'une étape ; ne remplace pas les restrictions du serveur et n'efface pas la file d'attente accumulée.
- `waitForAck` - false/absent - renvoie immédiatement le résultat de l'instruction. true — pour l'étape envoyée, attendre la confirmation/refus.

## Valeur de retour

int sans waitForAck : 0..255 — séquence de la demande envoyée, y compris 0 valide ; 256 - tourner uniquement ; -2 — obstacle sur le client ; -1 - panne générale/file d'attente pleine/arrêt/endurance. Avec waitForAck=true : 7 - confirmation, 5 - panne du serveur, 4 - timeout ; -1/-2/256 conservent le sens précédent. Le numéro 7 sous la forme sans attente est une séquence, pas une confirmation. Vérifiez les codes numériques spécifiques ; if (résultat) pour int dans C# n'est pas valide.

## Comportement

- Une équipe peut faire pivoter le personnage en premier ; cela ne signifie pas nécessairement passer à la case suivante.
- moveCheckStamina, moveExitOnDisconnect et moveOpenDoor sont pris en compte. L'interdiction du serveur et l'interdiction locale sont différentes.
- Ne répétez pas la commande en boucle sans analyser le résultat et UO.Wait : La file d'attente de mouvements et la vitesse du serveur sont limitées.
- Sans attendre, la commande ne confirme pas le changement de position. LastStepQUsedDoor indique une tentative d'ouverture de la porte, pas le résultat de l'étape.
- QueueStep sur le flux de jeu vérifie le joueur, la connexion, la direction, la file d'attente, le tempo et le trafic local. Avant Player.Walk, chaque appel enregistre séparément les générations Confirm/Deny de sa séquence et de Walker ; renvoie ensuite le résultat avec cet instantané. Step et en attente StepControlled vérifient uniquement cette paire stockée, pas les champs communs de la requête suivante ; le joueur/marcheur remplaçant termine l'attente par un refus général. La confirmation d'une autre commande régulière ne confirme pas cette étape. La rotation sans mouvement reste un cas à part.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Obtenez la séquence sans attendre - script direct

**Paramètres et déroulement de l’exécution :**

- direction=2 — E, run=false. Deux arguments signifient un réglage normal sans attendre de confirmation.
- séquence=0 est un succès de mise en scène valide ; séquence=256 signifie rotation.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Attendre la confirmation - fonction de script

**Paramètres et déroulement de l’exécution :**

- direction=4 — S, run=true, timeout=1500 MS. file d'attente =true, waitForAck=true.
- L'attente d'un siège puis l'accusé de réception peuvent prendre jusqu'à deux intervalles 1500 ms. 256 nécessite une prise en compte séparée de la rotation.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Traiter séparément le mur local - classe de script

**Paramètres et déroulement de l’exécution :**

- direction=6 — W, run=false ; timeout=0 ne fait pas la queue ; queue=false requêtes forcePacket, waitForAck=false.
- ForcePacket ne donne pas le droit de traverser le mur. Pour -2, calculez un itinéraire différent au lieu de l'envoyer à nouveau vers la même cellule.

## Vitesse de conduite standard

Intervalle minimum de pas : marche - marche 400 ms, course 200 ms ; équitation - marche 200 ms, course 100 ms.

Il s'agit de limites client standard et non de paramètres automatiquement définis pour votre partition. La vitesse du serveur et les modes de vol sont comptés séparément. Les minuteries de script peuvent ralentir le mouvement, mais ne réduisent pas ces limites.

Les étapes, les itinéraires, Follow, les commandes souris/touches et la carte utilisent la file d'attente partagée du personnage. Le remplacement de l'itinéraire, le virage ou l'ajustement de la position par le serveur n'annule pas la pause restante après la demande d'étape. Après le délai, il n'y a pas de rafale rapide pour compenser les images perdues. L’attente de confirmation, les obstacles et une mauvaise communication peuvent ralentir le mouvement.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
