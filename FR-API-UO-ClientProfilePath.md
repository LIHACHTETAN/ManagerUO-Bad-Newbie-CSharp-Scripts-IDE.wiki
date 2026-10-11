[Українська](API-UO-ClientProfilePath) · [Русский](RU-API-UO-ClientProfilePath) · [English](EN-API-UO-ClientProfilePath) · [Deutsch](DE-API-UO-ClientProfilePath) · [Français](FR-API-UO-ClientProfilePath) · [Italiano](IT-API-UO-ClientProfilePath) · [Español](ES-API-UO-ClientProfilePath) · [繁體中文](ZH-TW-API-UO-ClientProfilePath) · [日本語](JA-API-UO-ClientProfilePath) · [한국어](KO-API-UO-ClientProfilePath)

# UO.ClientProfilePath

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.ClientProfilePath();
```

Renvoie le répertoire du profil client actuel.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

string — chemin d'accès au répertoire. Ce n'est pas bool, ni un tableau, ni ID. Un chemin vide signifie que la valeur n'est pas disponible ; ne l'utilisez pas comme dossier de travail actuel par défaut.

## Comportement

- Lisez ProfileManager.ProfilePath ; si le profil n'a pas encore été sélectionné, une chaîne vide est renvoyée. L'appel lui-même ne crée pas de profil et ne transfère pas les paramètres.
- La commande lit uniquement le chemin, n'ouvre, ne crée ni n'enregistre rien. Le délimiteur de fin ne doit pas être supposé ; l'exemple d'assistance l'ajoute si nécessaire.
- Le nom est le nom du jeu/client API et s'écrit avec UO. ClientPath renvoie le répertoire client, ClientProfilePath renvoie le répertoire du profil actif.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Chemin de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. dossier - chaîne ; une valeur vide est traitée séparément.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Comparer le dossier client au dossier de profil - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Ces dossiers ont des objectifs différents. Le script affiche les deux lignes sans modifier la configuration ou le profil.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction complète pour construire le chemin d'accès à votre fichier - classe de script

**Paramètres et déroulement de l’exécution :**

- ChildPath est affiché dans son intégralité : dossier est le répertoire résultant, feuille est le nom du fichier. Il s'agit d'une concaténation de chaînes pour un nom donné, et non d'un normalisateur de chemin universel.
- Le fichier n'est ni créé ni lu ; Vous pouvez d’abord vérifier la chaîne résultante.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
