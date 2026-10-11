[Українська](API-UO-SetGump) · [Русский](RU-API-UO-SetGump) · [English](EN-API-UO-SetGump) · [Deutsch](DE-API-UO-SetGump) · [Français](FR-API-UO-SetGump) · [Italiano](IT-API-UO-SetGump) · [Español](ES-API-UO-SetGump) · [繁體中文](ZH-TW-API-UO-SetGump) · [日本語](JA-API-UO-SetGump) · [한국어](KO-API-UO-SetGump)

# UO.SetGump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Modifie le champ d'un serveur Gump existant.

## Paramètres

- `gumpId` - Forme à quatre arguments uniquement : serial/id ou index Gump nul. Le formulaire à trois utilise -1 - le dernier gum sélectionné.
- `identifier` — Chaîne "checkbox", "radio" ou "textentry", la casse n'est pas importante. Un nom non pris en charge ne modifie pas le champ.
- `key` - int : premier élément LocalSerial/ID, puis index zéro parmi les éléments du type spécifié. Aucun élément - message d'erreur.
- `stateValue` — Pour case à cocher/radio : "coché", "true" insensible à la casse ou non reconnu par zéro int inclut ; l'autre s'éteint. Pour la saisie de texte - tout le texte via ToString.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SetGumpValue appelle TrySetGumpValue ; avec 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas de hook en attente d'une nouvelle fenêtre.
- Changer la case à cocher/l'entrée de texte n'envoie pas de réponse au serveur par lui-même. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; Les boutons radio sont traités dans une vue séparée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie le champ d'un serveur Gump existant.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- SetGumpValue appelle TrySetGumpValue ; avec 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas de hook en attente d'une nouvelle fenêtre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Changer la case à cocher/l'entrée de texte n'envoie pas de réponse au serveur par lui-même. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; Les boutons radio sont traités dans une vue séparée.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
