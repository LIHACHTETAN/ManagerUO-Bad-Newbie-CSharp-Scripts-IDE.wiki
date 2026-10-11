[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Écrit une valeur de chaîne dans le registre Windows EasyUO.

## Paramètres

- `number` — Numéro de valeur int, formaté double sans préfixe *.
- `value` — Envoyez du texte via ToString ; enregistré comme transmis.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Sous Windows, ouvre/crée HKCU\Software\EasyUO avec autorisation d'écriture, SetValue(decimalNumber,value,RegistryValueKind.string). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.
- Il s'agit d'une entrée permanente externe dans le registre de l'utilisateur actuel, sans portée globale du runtime ni du jeu serial. Les erreurs d'accès au registre ne sont pas masquées par cette fonction.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Écrit une valeur de chaîne dans le registre Windows EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Sous Windows, ouvre/crée HKCU\Software\EasyUO avec autorisation d'écriture, SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'une entrée permanente externe dans le registre de l'utilisateur actuel, sans portée globale du runtime ni du jeu serial. Les erreurs d'accès au registre ne sont pas masquées par cette fonction.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```
