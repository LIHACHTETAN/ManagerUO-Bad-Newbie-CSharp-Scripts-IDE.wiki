[Українська](API-UO-ExtChangeProfile) · [Русский](RU-API-UO-ExtChangeProfile) · [English](EN-API-UO-ExtChangeProfile) · [Deutsch](DE-API-UO-ExtChangeProfile) · [Français](FR-API-UO-ExtChangeProfile) · [Italiano](IT-API-UO-ExtChangeProfile) · [Español](ES-API-UO-ExtChangeProfile) · [繁體中文](ZH-TW-API-UO-ExtChangeProfile) · [日本語](JA-API-UO-ExtChangeProfile) · [한국어](KO-API-UO-ExtChangeProfile)

# UO.ExtChangeProfile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ExtChangeProfile(object? arg0);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1, object? arg2);
```

Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.

## Paramètres

- `ProfileName` — Profil/nom de personnage enregistré résolu par TryResolveProfileCharacter pour le fragment sélectionné. Un nom vide/inconnu donne -4.
- `ShardName` — Nom de partition facultatif. Une valeur vide utilise CurrentProfile.ServerName, World.ServerName ou LastServerName.
- `CharName` - Nom du personnage facultatif. Une valeur vide utilise le nom du profil enregistré.

## Valeur de retour

int : 0 — la sélection est préparée ; -2 — la session de gestionnaire ou le monde de connexion/de jeu est actif ; -3 — plus d'un script est exécuté ; -4 - le nom/le fragment de profil n'est pas autorisé.

## Comportement

- ChangeProfile transmet un fragment/caractère vide ; ExtChangeProfile autorise un fragment et un caractère explicites. Dans la session du gestionnaire, vous devez sélectionner une autre session dans ClassicUO Manager - la session en cours enregistre son profil.
- En cas de succès, enregistre et décharge le profil actuel, modifie LastServerName, enregistre les paramètres et attribue le caractère suivant. La connexion elle-même ne démarre pas ; Connect est appelé séparément.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifier le code d'échec - script direct

**Paramètres et déroulement de l’exécution :**

- Utilisez le nom du profil réellement enregistré ; un code négatif décrit un échec.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2. Nom vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un client autonome désactivé sans autre violation renvoie -4 pour un nom vide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3. Connexion après sélection réussie - classe de script

**Paramètres et déroulement de l’exécution :**

- Connect n'est appelé qu'après le code 0 ; La réponse du serveur n'a pas encore été confirmée.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
