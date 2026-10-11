[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Attack(object? arg0);
```

Dirige une demande d'attaque vers un serial spécifique. Convient lorsque la cible a déjà été sélectionnée par l'utilisateur ou trouvée par une autre équipe ; Il n’y a pas de recherche indépendante par vêtements/distance ici.

## Paramètres

- `id` — Série mobile : int, chaîne décimale/hexadécimale ou nom d'objet résoluble (par exemple lasttarget ou nom AddObject). Pas graphic/type ou le nom de la classe. Argument requis ; 0 n'est pas un ordre pour arrêter le combat. Pour sélectionner une cible sans son ID, utilisez la recherche ou la cible de jeu.
- `ObjID` — Série mobile : int, chaîne décimale/hexadécimale ou nom d'objet résoluble (par exemple lasttarget ou nom AddObject). Pas graphic/type ou le nom de la classe. Argument requis ; 0 n'est pas un ordre pour arrêter le combat. Pour sélectionner une cible sans son ID, utilisez la recherche ou la cible de jeu.

## Valeur de retour

void - aucune valeur. Écrivez UO.Attack(enemy) sur une ligne séparée, pas var result=UO.Attack(...). La fin d'un appel ne confirme pas un succès, un dommage ou l'acceptation du serveur.

## Comportement

- Le défi lui-même ne repousse pas les morts, les lointains, les self, les alliés, les serial vides ou les objets. Vérifiez la cible sélectionnée ; filtrer de préférence mobile à partir de GetMobiles/FindMan.
- Le standard GameActions.Attack est utilisé : la question d'une attaque criminelle avec EnabledCriminalActionQuery est possible. En cours normal, LastAttack/NewTargetSystemSerial sont mis à jour et un paquet de demande d'attaque est envoyé.
- La commande n’active pas WarMode, n’effectue pas de double-clic, ne calcule pas d’itinéraire et ne démarre pas de boucle d’attaques répétées. Le mode combat et la suite du combat dépendent du serveur.
- Une erreur de résolution peut se produire pour une chaîne avec un nom d'objet inconnu. Le test Exists prouve la présence d'un objet, mais pas qu'il s'agit de mobile ; GetMobiles est donné par les mobiles.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Attaquez la dernière cible active sélectionnée après vérification - script direct

**Paramètres et déroulement de l’exécution :**

- lasttarget peut être un objet ou un personnage amical. La liste autorisée exclut ces cas ; Attack est appelé au maximum une fois.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Trouvez d'abord l'ennemi, puis attaquez lorsque l'altitude est disponible - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindMan renvoie serial et n'attaque pas. La vérification IsDead est ajoutée séparément car FindMan n'a pas de aliveOnly.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Cible la plus proche avec contrôle de géométrie séparé - classe de scénario

**Paramètres et déroulement de l’exécution :**

- GetMobiles est déjà ordonné le plus proche=true. S'il y a un mur devant la première cible, la suivante est vérifiée ; la présence de visibleOnly ne remplace pas en soi CheckLOS. La vérification du serveur peut varier.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
