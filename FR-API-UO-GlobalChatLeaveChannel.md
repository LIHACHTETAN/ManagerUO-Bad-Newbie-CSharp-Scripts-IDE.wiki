[Українська](API-UO-GlobalChatLeaveChannel) · [Русский](RU-API-UO-GlobalChatLeaveChannel) · [English](EN-API-UO-GlobalChatLeaveChannel) · [Deutsch](DE-API-UO-GlobalChatLeaveChannel) · [Français](FR-API-UO-GlobalChatLeaveChannel) · [Italiano](IT-API-UO-GlobalChatLeaveChannel) · [Español](ES-API-UO-GlobalChatLeaveChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatLeaveChannel) · [日本語](JA-API-UO-GlobalChatLeaveChannel) · [한국어](KO-API-UO-GlobalChatLeaveChannel)

# UO.GlobalChatLeaveChannel

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.GlobalChatLeaveChannel();
```

Demande de quitter le canal de discussion mondial.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande de quitter le canal de discussion mondial.

```csharp
UO.GlobalChatLeaveChannel();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```
