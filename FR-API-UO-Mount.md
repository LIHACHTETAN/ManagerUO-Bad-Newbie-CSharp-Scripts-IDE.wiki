[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

Demande de monter la monture/l'élément sélectionné.

## Paramètres

- `mount` - Cibles serial facultatives. Sans argument, LastTarget est pris. Il s'agit de ID, pas de graphic/type. Un mobile actif doit être chargé et pas plus loin qu'une cellule ; l'objet doit être dans l'inventaire du personnage (par exemple, une monture éthérée). Un élément arbitraire de l'inventaire ne devient pas montable : c'est le serveur qui décide.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne distincte, ne comparez pas le résultat avec 1/true. Vérifiez la couche 25 après que le serveur ait répondu.

## Comportement

- La commande envoie une requête pour utiliser l'objet de protocole UO (0x06), sans émulation de souris. Il contourne le gestionnaire de double-clic commun de l'interface : en mode guerre, la requête n'est pas remplacée par une attaque.
- L'état du support est lu à partir de la couche 25. Cela change après les données du serveur ; le retour du commandement ne confirme pas l'achèvement de l'atterrissage/débarquement.
- Les demandes de montage/démontage répétées sont temporairement fusionnées : aucune nouvelle demande n'est envoyée jusqu'à ce qu'un changement de couche, un changement de personnage ou 5 secondes se soient écoulés. Cela protège contre la duplication entre les scripts.
- Si le personnage est absent, hors jeu ou pour un personnage mort, la requête n'est pas envoyée. Les règles finales concernant la propriété, la disponibilité et les sièges sont déterminées par le serveur.
- Si le personnage est déjà monté, la cible est 0/self, détruite, morte ou indisponible dans les conditions spécifiées, la requête n'est pas envoyée. L'objet au sol est rejeté.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Atterrissage sur lasttarget sans paramètres - script direct

**Paramètres et déroulement de l’exécution :**

- Aucun argument : LastTarget est utilisé. Print ne confirme pas le consentement du serveur.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Passez ID explicite et vérifiez la couche - fonction de script

**Paramètres et déroulement de l’exécution :**

- mount=target, le numéro 25 fait référence à la couche de caractères personnalisée. Si vous roulez déjà, une nouvelle demande n'est pas nécessaire.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction complète avec attente limitée - Classe de script

**Paramètres et déroulement de l’exécution :**

- cible — cibles ID. Une requête, puis jusqu'à 20 attend 50 ms. true/false renvoie notre assistant, UO.Mount lui-même renvoie Unit.
- false signifie que la couche n'est pas apparue dans ce délai ; une réponse tardive du serveur est toujours possible.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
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
