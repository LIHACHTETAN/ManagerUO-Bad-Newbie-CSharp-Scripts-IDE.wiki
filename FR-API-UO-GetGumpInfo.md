[Українська](API-UO-GetGumpInfo) · [Русский](RU-API-UO-GetGumpInfo) · [English](EN-API-UO-GetGumpInfo) · [Deutsch](DE-API-UO-GetGumpInfo) · [Français](FR-API-UO-GetGumpInfo) · [Italiano](IT-API-UO-GetGumpInfo) · [Español](ES-API-UO-GetGumpInfo) · [繁體中文](ZH-TW-API-UO-GetGumpInfo) · [日本語](JA-API-UO-GetGumpInfo) · [한국어](KO-API-UO-GetGumpInfo)

# UO.GetGumpInfo

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

Renvoie un instantané cohérent des identifiants et des éléments d'un seul serveur Gump.

## Paramètres

- `GumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

## Valeur de retour

Tableau - exactement cinq éléments : [0] int serial ; [1] int GumpID ; [2] Tableau<string> de textes non vides ; [3] Tableau<string> descriptions des boutons normaux ; [4] Tableau<string> descriptions de tous les éléments vivants, y compris ceux imbriqués. Un Gump invalide/fermé ou ignoré par ce script produit un tableau vide []. ID avec le bit le plus significatif est représenté par un int négatif. Un tableau de texte vide ne signifie pas en soi qu’il n’y a pas de fenêtre.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- L'intégralité de l'instantané est copiée dans une seule demande de fil de jeu. Changer/fermer la fenêtre après le retour ne modifie pas le tableau enregistré.
- La description du champ indique le type, la page, ID, X/Y, les dimensions. Les boutons contiennent en outre ButtonID, action, toPage et graphic ; switches - ID, checked, inactive/active. Texts may contain spaces and =; La chaîne ne peut pas être analysée de manière inconditionnelle par des espaces.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial masque le résultat de cette lecture uniquement dans le script courant ; ClearGumpsIgnore supprime ces filtres. GetGumpsCount ne diminue pas.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lisez les deux ID - script direct

**Paramètres et déroulement de l’exécution :**

- GumpIndex=0 — le premier morceau de serveur. La vérification de la longueur protège l'accès aux champs de fenêtre manquants.
- info[0] — serial, info[1] — GumpID; les deux appartiennent au même enregistrement.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Liste des vrais ButtonIDs - fonction de script

**Paramètres et déroulement de l’exécution :**

- info[3] — tableau de descriptions de boutons ; le champ ButtonID dans la ligne spécifie ID pour la réponse. i est juste l'index de ligne, pas le ButtonID.
- Les boutons radio sont des boutons radio et apparaissent dans info[4], pas dans la liste des boutons normaux.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Enregistrer le texte jusqu'à la fermeture - classe de script

**Paramètres et déroulement de l’exécution :**

- info[2] - copie des textes. La fermeture n'est autorisée que pour la fenêtre non inhibée NoClose.
- La fermeture n'efface pas les textes enregistrés ; Un tableau vide de textes est également acceptable pour une fenêtre existante.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
