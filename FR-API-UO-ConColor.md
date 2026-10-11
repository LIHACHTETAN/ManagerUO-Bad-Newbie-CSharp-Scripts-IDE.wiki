[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ConColor(object? arg0);
```

Définit UO hue pour les messages système ultérieurs de ce runtime de script.

## Paramètres

- `color` - UO hue, pas RGB. Nombre ou chaîne hexadécimale ; le pont utilise les bits faibles 16. A ne pas confondre avec graphic/type. 0x0044 dans l'exemple est le hue sélectionné.

## Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

## Comportement

- Affecte les UO.ClientPrint, UO.AddToJournal et UO.AddToSystemJournal suivants. Ne recolore pas les lignes précédentes, ne modifie pas le profil SpeechHue et ne change pas la couleur de UO.Print sans argument de couleur. L'ancien getter de couleur n'est pas là : stockez le hue régulier sélectionné dans sa variable.
- [UO.Print](FR-API-UO-Print) · [UO.CharPrint](FR-API-UO-CharPrint) · [UO.Say](FR-API-UO-Say) · [UO.ConColor](FR-API-UO-ConColor)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. UO.ConColor - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0044 devient la couleur de la ligne système suivante. ConColor lui-même n'imprime rien.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2. UO.ConColor — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Le Print normal conserve sa couleur 0x03B2 et AddToJournal utilise le 0x0044 spécifié. Les deux messages sont locaux.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3. UO.ConColor - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- usualHue=0x0440 est clairement la couleur normale sélectionnée, pas l'ancienne valeur lue. Le try utilise le 0x0035 temporaire ; `finally` renvoie usualHue, puis la ligne suivante est à nouveau imprimée en couleur normale.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```
