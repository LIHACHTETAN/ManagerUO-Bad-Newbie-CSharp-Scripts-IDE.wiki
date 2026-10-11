[Українська](API-UO-GetAltName) · [Русский](RU-API-UO-GetAltName) · [English](EN-API-UO-GetAltName) · [Deutsch](DE-API-UO-GetAltName) · [Français](FR-API-UO-GetAltName) · [Italiano](IT-API-UO-GetAltName) · [Español](ES-API-UO-GetAltName) · [繁體中文](ZH-TW-API-UO-GetAltName) · [日本語](JA-API-UO-GetAltName) · [한국어](KO-API-UO-GetAltName)

# UO.GetAltName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetAltName(object? arg0);
```

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.

## Paramètres

- `ObjID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

## Valeur de retour

string — texte du champ Titre pour Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Il ne s'agit pas de serial, d'un nom complet ou d'un tableau de propriétés. GetAltName utilise le même champ que GetTitle.

## Comportement

- L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject seul ; la réponse arrive de manière asynchrone.
- Une chaîne vide est également acceptable pour un caractère existant. La vérification Exists répond à une autre question : si l'objet est chargé.
- Dans cette implémentation, le nom alternatif est mappé au champ Titre du personnage.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Titre de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=self — caractère du client actuel.
- title contient uniquement le titre ; un champ vide ne signifie pas une erreur de script.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

### 2. Vérifier le caractère sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
- La cible de l'élément n'a pas de champ Titre et donnera une chaîne vide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Demander le nom avant de lire - classe de script

**Paramètres et déroulement de l’exécution :**

- 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas un paramètre getter.
- Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des chaînes vides.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
