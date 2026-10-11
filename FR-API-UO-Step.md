[Українська](API-UO-Step) · [Русский](RU-API-UO-Step) · [English](EN-API-UO-Step) · [Deutsch](DE-API-UO-Step) · [Français](FR-API-UO-Step) · [Italiano](IT-API-UO-Step) · [Español](ES-API-UO-Step) · [繁體中文](ZH-TW-API-UO-Step) · [日本語](JA-API-UO-Step) · [한국어](KO-API-UO-Step)

# UO.Step

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.

## Paramètres

- `Direction` — Direction 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. L'implémentation applique un &7; utilisez 0..7 pour plus de clarté.
- `Running` - true/1 - requête d'exécution, false/0 - étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.

## Valeur de retour

int : 7 — le pas est confirmé ou seul un tour est effectué ; 5 — le serveur a rejeté l'étape ; 4 — le délai de confirmation a expiré (jusqu'à 10000 ms) ; 3 — étape bloquée par le client ; 2 — la file d'attente est pleine ; 0 - panne générale, arrêt ou endurance insuffisante. Ce n'est pas true/false : par exemple, le code non nul 5 signifie échec.

## Comportement

- Une équipe peut faire pivoter le personnage en premier ; cela ne signifie pas nécessairement passer à la case suivante.
- moveCheckStamina, moveExitOnDisconnect et moveOpenDoor sont pris en compte. L'interdiction du serveur et l'interdiction locale sont différentes.
- Ne répétez pas la commande en boucle sans analyser le résultat et UO.Wait : La file d'attente de mouvements et la vitesse du serveur sont limitées.
- QueueStep sur le flux de jeu vérifie le joueur, la connexion, la direction, la file d'attente, le tempo et le trafic local. Avant Player.Walk, chaque appel enregistre séparément les générations Confirm/Deny de sa séquence et de Walker ; renvoie ensuite le résultat avec cet instantané. Step et en attente StepControlled vérifient uniquement cette paire stockée, pas les champs communs de la requête suivante ; le joueur/marcheur remplaçant termine l'attente par un refus général. La confirmation d'une autre commande régulière ne confirme pas cette étape. La rotation sans mouvement reste un cas à part.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Étape Est - Script Direct

**Paramètres et déroulement de l’exécution :**

- Direction=2 — E, Running=false — étape.
- Le code exact 7 est vérifié ; Pour confirmer le mouvement, comparez X/Y avant et après.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distinguer la rotation de la traduction - fonction de script

**Paramètres et déroulement de l’exécution :**

- Direction=0 — N. Les coordonnées sont lues avant et après l'appel.
- Une position inchangée est possible en cas de rotation ou de défaillance, le résultat est donc nécessaire séparément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Gérer les pannes de serveur lors de l'exécution - classe de script

**Paramètres et déroulement de l’exécution :**

- Direction=4 — S, Running=true.
- Code 5—échec du serveur. UO.Wait=250 ms spécifie une pause pour le script et ne garantit pas que la prochaine tentative réussira.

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
