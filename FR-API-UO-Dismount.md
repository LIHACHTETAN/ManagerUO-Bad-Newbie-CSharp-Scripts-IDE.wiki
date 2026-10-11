[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Dismount();
```

Demande le démontage si le personnage est actuellement monté.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne distincte, ne comparez pas le résultat avec 1/true. Vérifiez la couche 25 après que le serveur ait répondu.

## Comportement

- La commande envoie une requête pour utiliser l'objet de protocole UO (0x06), sans émulation de souris. Il contourne le gestionnaire de double-clic commun de l'interface : en mode guerre, la requête n'est pas remplacée par une attaque.
- L'état du support est lu à partir de la couche 25. Cela change après les données du serveur ; le retour du commandement ne confirme pas l'achèvement de l'atterrissage/débarquement.
- Les demandes de montage/démontage répétées sont temporairement fusionnées : aucune nouvelle demande n'est envoyée jusqu'à ce qu'un changement de couche, un changement de personnage ou 5 secondes se soient écoulés. Cela protège contre la duplication entre les scripts.
- Si le personnage est absent, hors jeu ou pour un personnage mort, la requête n'est pas envoyée. Les règles finales concernant la propriété, la disponibilité et les sièges sont déterminées par le serveur.
- Si le calque 25 est vide, il n'y a pas d'invite et paperdoll ne s'ouvre pas. Un objet bateau de service avec graphic 0x3E96 ne compte pas comme une monture normale pour cette équipe.
- UO.Exec("dismount") appelle le même gestionnaire et utilise la même protection contre la relecture. Vous ne pouvez pas passer de paramètres dans la ligne de démontage : un argument supplémentaire provoque une erreur et n'envoie pas la requête.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Demander le démontage - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres. Il n'y a pas non plus de valeur de retour.

```csharp
UO.Dismount();
```

### 2. Vérifier la présence d'un élément monté avant la demande - fonction de script

**Paramètres et déroulement de l’exécution :**

- monté - ID de l'élément de couche, pas la cible pour appeler à nouveau Mount. Dismount ne prend aucun argument.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'attente de couche vide complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Helper renvoie true si le calque est déjà vide ou est devenu vide dans les délais attendus. Il n’envoie pas plus d’une demande.
- Il s'agit d'une vérification de l'état du client après la réponse du serveur, et non de la valeur de retour de UO.Dismount.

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
