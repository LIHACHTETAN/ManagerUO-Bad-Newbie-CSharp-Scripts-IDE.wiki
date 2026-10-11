[Українська](API-UO-ConsoleEntryReply) · [Русский](RU-API-UO-ConsoleEntryReply) · [English](EN-API-UO-ConsoleEntryReply) · [Deutsch](DE-API-UO-ConsoleEntryReply) · [Français](FR-API-UO-ConsoleEntryReply) · [Italiano](IT-API-UO-ConsoleEntryReply) · [Español](ES-API-UO-ConsoleEntryReply) · [繁體中文](ZH-TW-API-UO-ConsoleEntryReply) · [日本語](JA-API-UO-ConsoleEntryReply) · [한국어](KO-API-UO-ConsoleEntryReply)

# UO.ConsoleEntryReply

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ConsoleEntryReply(object? arg0);
```

Répond avec du texte à l'invite du serveur actif via MessageManager.SendServerPromptResponse.

## Paramètres

- `Text` — La valeur à convertir en chaîne. Une chaîne vide est envoyée comme réponse vide.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Les deux équipes se dirigent vers ReplyServerPrompt. Le type de package ASCII/Unicode est sélectionné en fonction de l'état d'invite du serveur enregistré ; Le nom de la commande ne force pas un codage séparé. S'il n'y a pas d'invite active, le gestionnaire n'envoie pas de réponse.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Réponse à l'invite - script direct

**Paramètres et déroulement de l’exécution :**

- L'envoi fait référence à la demande d'entrée actuelle du serveur.

```csharp
UO.ConsoleEntryReply("reply");
```

### 2. Réponse vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un texte vide est envoyé au responsable sous forme de réponse vide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

### 3. Réponse de la variable - classe de script

**Paramètres et déroulement de l’exécution :**

- Le nom de la variable n'affecte pas le format d'invite du serveur sélectionné.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```
