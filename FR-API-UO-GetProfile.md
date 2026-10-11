[Українська](API-UO-GetProfile) · [Русский](RU-API-UO-GetProfile) · [English](EN-API-UO-GetProfile) · [Deutsch](DE-API-UO-GetProfile) · [Français](FR-API-UO-GetProfile) · [Italiano](IT-API-UO-GetProfile) · [Español](ES-API-UO-GetProfile) · [繁體中文](ZH-TW-API-UO-GetProfile) · [日本語](JA-API-UO-GetProfile) · [한국어](KO-API-UO-GetProfile)

# UO.GetProfile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetProfile(object? arg0);
```

Lit la description du caractère public que le serveur envoie pour la fenêtre Profil. Utile pour lire des notes ou rechercher du texte dans la description du personnage sélectionné. Ce ne sont pas des paramètres de profil de gestionnaire.

## Paramètres

- `serial` — Character Serial : un nombre, une chaîne avec ID 0x... ou un sélecteur d'objet tel que "self" ou "lasttarget". Il ne s'agit pas d'un type de corps, d'un nom de fichier ou d'un profil de gestionnaire.

## Valeur de retour

string — texte de la description principale, sans titre ni signature. Une description vide est légale ; un résultat vierge est également possible s'il n'y a pas de réponse dans les 3 secondes. Ce n'est pas true/false. Une demande est envoyée à chaque appel ; si la description est déjà enregistrée dans la session, elle est renvoyée immédiatement, incluant un brouillon de la fenêtre ouverte. Cela ne garantit pas une nouvelle réponse du serveur.

## Comportement

- La description et son brouillon appartiennent à la séance. La fermeture de la fenêtre de jeu les enregistre sans les publier, leur ouverture restaure la fenêtre Profil. La fermeture explicite de votre propre profil envoie le texte modifié une fois ; le texte de quelqu'un d'autre n'est pas envoyé. La nouvelle réponse du serveur remplace les anciennes données, la déconnexion de la connexion les efface. GetProfile ne modifie rien lui-même.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- "self" - description de votre personnage ; pas la configuration du compte. Le texte reçu du serveur ou déjà enregistré dans la session est affiché.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Condition de jeu - fonction scénario

**Paramètres et déroulement de l’exécution :**

- Nécessite un lasttarget existant. FindText recherche le mot « Guérisseur » sensible à la casse dans le texte libre. S'il y a une correspondance, AddObject enregistre le serial sélectionné sous le nom healerNote. Il s'agit d'une note d'utilisateur et non d'un justificatif de profession NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La fonction entière HasPublicNote est donnée ci-dessous. Teste l'existence d'un objet et d'une sous-chaîne, renvoyant true/false. "Guilde" - texte de démonstration ; une réponse vide ne confirme pas l'absence d'un tel enregistrement sur le serveur.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```
