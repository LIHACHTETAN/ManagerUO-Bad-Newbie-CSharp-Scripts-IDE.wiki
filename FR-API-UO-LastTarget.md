[Українська](API-UO-LastTarget) · [Русский](RU-API-UO-LastTarget) · [English](EN-API-UO-LastTarget) · [Deutsch](DE-API-UO-LastTarget) · [Français](FR-API-UO-LastTarget) · [Italiano](IT-API-UO-LastTarget) · [Español](ES-API-UO-LastTarget) · [繁體中文](ZH-TW-API-UO-LastTarget) · [日本語](JA-API-UO-LastTarget) · [한국어](KO-API-UO-LastTarget)

# UO.LastTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.LastTarget();
```

Lit serial du dernier objet cible enregistré.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int - serial/ID, pas type et non bool. 0 signifie l'absence d'un but-objet ; le sol et le statique ont également serial 0, bien que les coordonnées puissent être stockées. Tous les bits 32 sont conservés. Pour rechercher un ID non nul, utilisez != 0, pas > 0, ou == true.

## Comportement

- Aucun paramètre. N'allume pas le viseur, ne sélectionne pas de nouvelle cible, n'attaque pas et n'envoie pas de paquets. LastTarget est différent de LastAttack et LastStatus. Le choix normal self ne remplace pas la dernière cible ; un ClientMarkChar explicite peut le changer.
- À SetEntity l'Entity.X/Y connue est préservée ; pour un élément dans un conteneur, il peut s'agir des coordonnées du contenu. SetLand/SetStatic sauvegarde le monde X/Y du point sélectionné. Le mouvement/suppression ultérieur de l'objet ne modifie pas les coordonnées enregistrées. Pour la position actuelle, utilisez GetX/GetY(serial).
- Clear and World.Clear enregistrement clair, y compris lorsque les scripts sont enregistrés. Les serial inconnus dans un cadre explicite n'héritent pas des X/Y précédents : ils deviennent 0. Cela ne garantit pas que la cible existe sur le serveur.
- La lecture de serial et X/Y par des commandes distinctes n'est pas atomique. Pour l'objet cible LastTile stocke le réseau X/Y=65535 ; il ne s'agit pas d'une position d'objet enregistrée. Pour la terre/statique LastTile(1)/(2), lisez X/Y sélectionné. lasttarget sans parenthèses est une valeur active intégrée à moins qu'elle ne soit remplacée par une variable.
- World.Clear appelle ClearWorldState : réinitialise le rappel actif, la cible enregistrée et le paquet de relecture. Une réinitialisation normale enregistre l'historique. Le TargetLast interne envoie le paquet stocké uniquement à la cible du serveur actif ; sans historique ou pour un rappel local, il n'envoie rien et enregistre la cible. Un rappel client actif reçoit null une fois en guise d'annulation : ClientTargetResponsePresent devient 1 lorsque la réponse est vide. Une sélection terminée n'est plus notifiée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire la valeur stockée - script direct

**Paramètres et déroulement de l’exécution :**

- la valeur est le seul résultat de la commande ; HEX affiche ID, Convert.ToString est la coordonnée. L'appel ne sélectionne rien.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Comparez la position enregistrée et actuelle - fonction de script

**Paramètres et déroulement de l’exécution :**

- id - enregistré serial. Exists vérifie la présence d'un objet avant GetX/GetY. Les coordonnées enregistrées et celles actuelles peuvent différer. Avec serial=0 l'exemple imprime le point sélectionné, mais 0 lui-même ne prouve pas que le point a été sélectionné.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Assistant complet ReadTargetValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum/maximum spécifie la plage acceptable du résultat de l'assistant, pas les paramètres API. L'assistant est complètement défini ; -1 est son propre signe de sortie de portée. Pour ID, la vérification stocke tout serial non nul, y compris le bit le plus significatif, au lieu de la plage.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
