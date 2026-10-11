[Українська](API-UO-DressSavedSet) · [Русский](RU-API-UO-DressSavedSet) · [English](EN-API-UO-DressSavedSet) · [Deutsch](DE-API-UO-DressSavedSet) · [Français](FR-API-UO-DressSavedSet) · [Italiano](IT-API-UO-DressSavedSet) · [Español](ES-API-UO-DressSavedSet) · [繁體中文](ZH-TW-API-UO-DressSavedSet) · [日本語](JA-API-UO-DressSavedSet) · [한국어](KO-API-UO-DressSavedSet)

# UO.DressSavedSet

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.DressSavedSet();
```

Restaure un ensemble de vêtements enregistré en appelant UO.SetDress() sans nom.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

En fait, drapeau numérique int : 1 (condition remplie) - toutes les demandes nécessaires sont acceptées localement ou les couches nécessaires correspondent déjà ; 0 (condition non remplie) - aucune numérotation, aucune connexion ou au moins une demande a été rejetée. Inscription object ? permet cela int. Il ne s'agit pas de ID, du nombre d'articles portés ou de la confirmation du serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- Vêtements : couches 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armes : 1 et 2 uniquement. Les cheveux, la barbe, le sac à dos, l'animal et la banque ne sont pas inclus dans ces ensembles.
- Les éléments spécifiques serial déjà chargés sont enregistrés dans leurs propres couches. Enregistrer à nouveau le même nom remplace l'entrée. Les calques vides ont également du sens : une fois restaurés, les calques occupés correspondants seront libérés dans leur propre sac à dos. Par conséquent, un ensemble complètement vide enregistré supprime les éléments de ses calques.
- L'ensemble est stocké dans l'état d'exécution. L'appel lui-même ne crée pas de fichier et ne garantit pas que l'ensemble sera transféré vers un autre profil ou un nouveau runtime. Tout d’abord, enregistrez l’ensemble souhaité dans son état utilisé. Le chargement/sauvegarde de l'état général du client est un mécanisme distinct.
- Une correspondance exacte entre le ID actuel et enregistré est ignorée, sans être à nouveau utilisée/relancée. Un élément manquant n'est pas remplacé par un type similaire. L'échec d'une opération n'annule pas celles qui ont réussi et n'interfère pas avec les tentatives des autres ; Il n'y a pas de restauration automatique. Besoin d'une connexion et de trucs chargés. Une fois retiré, un véritable sac à dos est utilisé.
- UO.Set("equipfordress", 0) sélectionne la demande d'utilisation de l'élément (mode initial) ; valeur non nulle - ramassage/équipement. La couche portable souhaitée est vérifiée dans les deux modes. Un article déjà porté ne peut pas être remplacé par un usage répété. DressSpeed est valable après la demande acceptée, le retrait respecte en outre DropDelay.
- Dress et Arm renvoient null même en cas d'échec. Le message indiquant que les demandes ont été acceptées ne signifie pas une confirmation par le serveur. Pour une continuation en fonction de l'enfilage, vérifiez les couches réelles avec des attentes limitées.
- [UO.SetDress](FR-API-UO-SetDress) · [UO.Dress](FR-API-UO-Dress) · [UO.DressSavedSet](FR-API-UO-DressSavedSet) · [UO.SetArm](FR-API-UO-SetArm) · [UO.Arm](FR-API-UO-Arm) · [UO.DressSpeed](FR-API-UO-DressSpeed)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Utilisation directe - script direct

**Paramètres et déroulement de l’exécution :**

- L'ensemble requis doit être enregistré au préalable dans le même état d'exécution. N'appelez pas SetDress/SetArm juste avant chaque restauration : cela écrasera la cible avec les éléments actuels.

```csharp
return UO.DressSavedSet();
```

### 2. Noms et mode de requête - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Une adresse d'équipement non nulle sélectionne le ramassage/l'équipement ; 350 — millisecondes DressSpeed. Ces paramètres restent au moment de l'exécution après l'exemple. Le retrait et l'enfilage sont décidés par le serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

### 3. Script d'assistance complet - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — ID éléments qui doivent être inclus dans un ensemble précédemment enregistré. La couche de contrôle 3 signifie chaussures, 1 signifie main droite. AwaitSlot effectue des vérifications jusqu'à 20 avec une pause ms de 100 et ne répète pas la commande. Cela confirme uniquement l'élément sélectionné, pas l'ensemble de l'ensemble.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
