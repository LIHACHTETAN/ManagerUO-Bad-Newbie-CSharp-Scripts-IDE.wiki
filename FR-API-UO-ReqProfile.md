[Українська](API-UO-ReqProfile) · [Русский](RU-API-UO-ReqProfile) · [English](EN-API-UO-ReqProfile) · [Deutsch](DE-API-UO-ReqProfile) · [Français](FR-API-UO-ReqProfile) · [Italiano](IT-API-UO-ReqProfile) · [Español](ES-API-UO-ReqProfile) · [繁體中文](ZH-TW-API-UO-ReqProfile) · [日本語](JA-API-UO-ReqProfile) · [한국어](KO-API-UO-ReqProfile)

# UO.ReqProfile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

Imprime le texte du profil connu du personnage.

## Paramètres

- `mobile` - Facultatif serial/alias. Sans argument - "lasttarget". Il ne s'agit pas d'un profil de paramètres locaux ClassicUO.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis jusqu'à 3 secondes vérifie CharacterPanels.Profile.CurrentText avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout, il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.
- Pour la valeur de string, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime le texte du profil connu du personnage.

```csharp
UO.ReqProfile();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis jusqu'à 3 secondes vérifie CharacterPanels.Profile.CurrentText avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout, il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ReqProfile("self");
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Pour la valeur de string, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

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
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
