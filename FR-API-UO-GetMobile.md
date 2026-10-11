[Українська](API-UO-GetMobile) · [Русский](RU-API-UO-GetMobile) · [English](EN-API-UO-GetMobile) · [Deutsch](DE-API-UO-GetMobile) · [Français](FR-API-UO-GetMobile) · [Italiano](IT-API-UO-GetMobile) · [Español](ES-API-UO-GetMobile) · [繁體中文](ZH-TW-API-UO-GetMobile) · [日本語](JA-API-UO-GetMobile) · [한국어](KO-API-UO-GetMobile)

# UO.GetMobile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetMobile(object? arg0);
```

Collecte un enregistrement compact des propriétés une par une ID.

## Paramètres

- `ID` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

## Valeur de retour

Tableau de 9 champs : [0] int serial, [1] string nom, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notoriété, [8] int direction 0..7. Pour l'inconnu ID le tableau a également des champs 9 : le ID passé est stocké, le nom est vide, les propriétés numériques indisponibles sont 0. Ce n'est pas un enregistrement Pascal complet de TMobile.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Avoir neuf champs ne confirme pas l'existence du personnage ; utilisez Exists. La commande elle-même ne vérifie pas que ID appartient à Mobile. Le nom/les coordonnées de l'élément et les propriétés de zéro caractère peuvent être renvoyées.
- HP/MaxHP d'un autre caractère dépend de l'échelle envoyée par le serveur. Z est la hauteur, pas la couche d'équipement.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lisez le nom et la santé de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ID=self. [1] est le nom, [5]/[6] sont le HP actuel et maximum, pas Mana.
- Le tableau a corrigé neuf champs. Un nom vide et 0/0 sont possibles avant d'entrer dans le monde.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

### 2. Lire les coordonnées du personnage sélectionné - fonction script

**Paramètres et déroulement de l’exécution :**

- lasttarget doit pointer vers le personnage. [2]/[3]/[4] - X/Y/Z du monde.
- Tout d'abord, la présence de l'objet est vérifiée. Si la cible est un objet dans le sac, les coordonnées font référence à son gump.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifier l'état de la classe de script Mobile sélectionnée

**Paramètres et déroulement de l’exécution :**

- [7] - valeur de notoriété, [8] - direction 0..7. Aucun champ n'est un type.
- La commande lit les données connues, ne dirige pas le personnage et ne change pas de mode de combat.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
