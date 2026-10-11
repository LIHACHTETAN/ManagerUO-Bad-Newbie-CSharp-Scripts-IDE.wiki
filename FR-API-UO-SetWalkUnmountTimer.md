[Українська](API-UO-SetWalkUnmountTimer) · [Русский](RU-API-UO-SetWalkUnmountTimer) · [English](EN-API-UO-SetWalkUnmountTimer) · [Deutsch](DE-API-UO-SetWalkUnmountTimer) · [Français](FR-API-UO-SetWalkUnmountTimer) · [Italiano](IT-API-UO-SetWalkUnmountTimer) · [Español](ES-API-UO-SetWalkUnmountTimer) · [繁體中文](ZH-TW-API-UO-SetWalkUnmountTimer) · [日本語](JA-API-UO-SetWalkUnmountTimer) · [한국어](KO-API-UO-SetWalkUnmountTimer)

# UO.SetWalkUnmountTimer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetWalkUnmountTimer(object? arg0);
```

Définit l'intervalle de pas de marche. Utilisez-le pour ralentir intentionnellement ou revenir à la vitesse standard. Vous ne pouvez pas accélérer le mouvement au-delà du tempo standard avec cette commande.

## Paramètres

- `Value` — Nombre entier requis de millisecondes. Plage 400..2000 ; les valeurs plus petites, y compris 0 et les valeurs négatives, montent jusqu'à 400, les valeurs plus grandes diminuent jusqu'à 2000.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée. Pour lire l'espacement appliqué, utilisez UO.GetWalkUnmountTimer(). Ceci ne constitue pas une confirmation de l'étape par le serveur.

## Comportement

- Le réglage s'applique au mode marche. La valeur standard et minimale autorisée est 400 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Restaurer le tempo standard - script direct

**Paramètres et déroulement de l’exécution :**

- Value=400 — millisecondes. L'appel établit un mouvement ultérieur, mais ne démarre pas d'itinéraire.

```csharp
UO.SetWalkUnmountTimer(400);
```

### 2. Ralentir temporairement une demande de mouvement - fonction de script

**Paramètres et déroulement de l’exécution :**

- Value=500 ajoute 100 ms à l'intervalle standard. Le changement s'applique uniquement à la marche. Par exemple, sélectionnez une direction libre.
- UO.Step obtient Direction=2 et Running=false. Le code 7 ne peut signifier que tourner ; les autres codes ne sont pas true/false. `finally` restaure le paramètre précédent lors d'un arrêt normal ou d'une gestion des erreurs.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifier la protection contre une valeur trop faible - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après que Value=1 appliqué soit égal à 400. L'exemple ne déplace pas le caractère et restaure l'espacement d'origine.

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
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```
