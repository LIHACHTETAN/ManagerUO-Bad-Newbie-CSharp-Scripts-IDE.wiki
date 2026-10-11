[Українська](API-UO-SetSilentMode) · [Русский](RU-API-UO-SetSilentMode) · [English](EN-API-UO-SetSilentMode) · [Deutsch](DE-API-UO-SetSilentMode) · [Français](FR-API-UO-SetSilentMode) · [Italiano](IT-API-UO-SetSilentMode) · [Español](ES-API-UO-SetSilentMode) · [繁體中文](ZH-TW-API-UO-SetSilentMode) · [日本語](JA-API-UO-SetSilentMode) · [한국어](KO-API-UO-SetSilentMode)

# UO.SetSilentMode

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetSilentMode(object? arg0);
```

Modifie le runtime du drapeau local SilentMode.

## Paramètres

- `Value` - 0 s'éteint ; tout entier non nul inclut.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.

```csharp
UO.SetSilentMode(1);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(0);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```
