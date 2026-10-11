[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre fonctionne sur ce client et n'envoie pas de requête au serveur.

## Paramètres

- `UserName` est le nom de l'expéditeur du journal. Une valeur vide ou contenant des espaces est ignorée ; les espaces de bord sont supprimés.

## Valeur de retour

`void`. La commande ne renvoie pas d'ajout réussi.

## Comportement

- La comparaison du nom de l'expéditeur n'est pas sensible à la casse. Les messages provenant d'un nom correspondant sont masqués par un filtre de journal local ; Cela ne bloque pas un joueur sur le serveur. `UO.ClearChatUserIgnore()` efface toute la liste locale des noms. La suppression du filtre ne restaure pas les enregistrements qui ont déjà été exclus de l'affichage.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2. Passez le nom via une variable chaîne. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passez le nom via une variable chaîne.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3. Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur. - cours de script

**Paramètres et déroulement de l’exécution :**

- Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
