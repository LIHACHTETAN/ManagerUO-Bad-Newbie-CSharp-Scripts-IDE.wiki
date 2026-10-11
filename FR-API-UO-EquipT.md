[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## Paramètres

- `layer` — Couche d'équipement. La ligne « Rhand » est la main droite (1), « Lhand » est la main gauche (2) ; un nombre numérique est également acceptable. Tous les noms reconnus sont répertoriés dans le tableau des couches. La chaîne "1" ne remplace pas le nombre 1 : un nom de chaîne inconnu provoque une erreur. Sélectionnez la couche réelle de l'objet lui-même : la commande ne modifie pas son emplacement valide.
- `type` - Un objet graphic, par exemple 0x0F51 - un poignard. Ce n'est pas serial d'une chose particulière ni graphic d'un corps mobile. Un nombre ou une chaîne hexadécimale numérique. La couleur n'est pas spécifiée : tout hue est recherché ; la recherche inclut de manière récursive les sous-conteneurs chargés du sac à dos. -1/0xFFFF car les recherches par caractères génériques sont ici pratiquement inutiles pour choisir les armes : la première chose qui ne correspond peut-être pas à la couche sera prise.

## Valeur de retour

void : Ce formulaire C# ne renvoie pas de valeur. N'attribuez pas son appel à une variable et ne l'utilisez pas dans if. Pour tester l'acceptation d'une requête avec deux arguments entiers, utilisez UO.Equipt. Dans les deux cas, vérifiez l'équipement réel après que le serveur ait répondu via ObjAtLayer et GetType.

## Comportement

- Les deux arguments sont requis. D'abord FindType recherche un article dans le sac à dos, puis Equip vérifie son adéquation. La recherche met à jour les résultats globaux FindItem/FindCount/GetFoundItems. S'il existe plusieurs correspondances, le premier élément adapté à la recherche est sélectionné ; Il n'y a pas de choix séparé pour la qualité, hue ou le nom.
- Le client vérifie le drapeau portable, la couche réelle de l'article (1..29) et la capacité de le soulever. L'élément doit être chargé. Le serveur décide en outre si son port est autorisé ; une demande locale acceptée ne prouve pas le succès.
- Si un élément est manquant, le formulaire void affiche le message Aucun élément trouvé ; la forme numérique renvoie 0. Si vous devez sélectionner un élément spécifique par couleur/serial, utilisez FindType et Equip séparés. [UO.Equip](FR-API-UO-Equip) prend ID de l'élément trouvé.
- En attendant une réponse, ne démarrez pas en même temps un autre transfert d’article. Vérifiez les changements de calque plutôt que de répéter l'action à l'infini.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Équiper le poignard par nom de couche de chaîne - script direct

**Paramètres et déroulement de l’exécution :**

- La ligne Rhand sélectionne le calque de droite. Le poignard doit être accessible dans un sac à dos chargé. N'importe quelle couleur ; le nombre d'arguments est toujours de deux.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Gérer l'échec du formulaire de numéro - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 1 - couche, 0x0F51 - type. La chaîne C# forme EquipT renvoie void ; L'acceptation d'une demande ne peut être vérifiée par son résultat. 300 ms - attente courte par exemple ; l'absence de chose après cela ne prouve pas une panne définitive du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction complète : mettez et attendez le type souhaité - classe de script

**Paramètres et déroulement de l’exécution :**

- timeoutMs=2000 spécifie l'attente maximale en millisecondes. Vérifier chaque ms 50 n'envoie pas de rééquipement. true pour cette fonction personnalisée signifie que le client voit déjà le type souhaité sur le calque ; il s'agit d'un contrôle plus fort que l'acceptation de la demande par Equipt.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
