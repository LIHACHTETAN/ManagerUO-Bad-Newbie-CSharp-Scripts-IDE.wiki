[Українська](API-UO-UseRec) · [Русский](RU-API-UO-UseRec) · [English](EN-API-UO-UseRec) · [Deutsch](DE-API-UO-UseRec) · [Français](FR-API-UO-UseRec) · [Italiano](IT-API-UO-UseRec) · [Español](ES-API-UO-UseRec) · [繁體中文](ZH-TW-API-UO-UseRec) · [日本語](JA-API-UO-UseRec) · [한국어](KO-API-UO-UseRec)

# UO.UseRec

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.UseRec();
```

Répète la commande héritée enregistrée UO.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments saisis. Entrée non/invalide - message local, aucune action. Une entrée valide appelle ExecuteLegacyManualAlias avec le nom et les arguments enregistrés.
- L'indicateur replayingLegacyAction protège la relecture de l'écriture elle-même et est effacé `finally`, même en cas d'erreur. L'entrée n'est pas supprimée après répétition : UseRec peut être rappelé. Les noms/serial sont résolus en fonction des types enregistrés et du monde actuel.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.
- L'entrée conserve les types d'arguments int, double, string, récursive Array et void. Les autres objets sont écrits sous forme de texte ToString ; l'objet/poignée actif n'est pas restauré lors de la répétition.
- RecordedAction est l'état général du profil, et recordNextLegacyAction/replayingLegacyAction sont les champs privés de ce InjectionApiUO. Seule cette instance enregistre son prochain appel hérité. Un autre script peut effacer ou refaire une écriture partagée, mais n'utilise pas l'indicateur d'attente d'écriture de cette instance.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Répète la commande héritée enregistrée UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- TryDeserializeRecordedLegacyAction vérifie le préfixe YOKOREC1 et les arguments saisis. Entrée non/invalide - message local, aucune action. Une entrée valide appelle ExecuteLegacyManualAlias avec le nom et les arguments enregistrés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'indicateur replayingLegacyAction protège la relecture de l'écriture elle-même et est effacé `finally`, même en cas d'erreur. L'entrée n'est pas supprimée après répétition : UseRec peut être rappelé. Les noms/serial sont résolus en fonction des types enregistrés et du monde actuel.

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```
