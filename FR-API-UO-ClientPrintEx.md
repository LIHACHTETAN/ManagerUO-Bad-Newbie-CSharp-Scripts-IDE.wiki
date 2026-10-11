[Українська](API-UO-ClientPrintEx) · [Русский](RU-API-UO-ClientPrintEx) · [English](EN-API-UO-ClientPrintEx) · [Deutsch](DE-API-UO-ClientPrintEx) · [Français](FR-API-UO-ClientPrintEx) · [Italiano](IT-API-UO-ClientPrintEx) · [Español](ES-API-UO-ClientPrintEx) · [繁體中文](ZH-TW-API-UO-ClientPrintEx) · [日本語](JA-API-UO-ClientPrintEx) · [한국어](KO-API-UO-ClientPrintEx)

# UO.ClientPrintEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage. Il ne s'agit pas du discours du personnage ni du message en bas de la fenêtre de jeu.

## Paramètres

- `SenderID` est la série de l'objet, pas graphic/type ou une coordonnée. UO.CharPrint sous forme de trois arguments comprend également self, lasttarget et les noms d'objets stockés. Pour SenderID dans UO.ClientPrintEx, utilisez un numéro, tel que UO.Hex2Int(UO.GetSerial("self")); les alias de chaîne n'y sont pas résolus en tant qu'objets.
- `Color` est UO hue, pas RGB. Les bits 16 de poids faible du nombre sont pris ; 0x0044 en est un exemple. -1 devient 0xFFFF plutôt que de signifier "n'importe quelle couleur". La couleur ConColor n'est pas utilisée ici.
- `Font` — Numéro de police UO, pas la taille en points ou le nom de la police Windows. Le nombre est limité à la plage 0..255 ; La disponibilité d'une police spécifique dépend des fichiers du jeu. Dans l'exemple, 3 est le numéro de police normal.

## Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

## Comportement

- L'objet doit exister dans le monde chargé et ne pas être supprimé ; le texte vide ou la cible manquante ne sont pas dessinés. La commande ne télécharge pas l'objet depuis le serveur. Le serveur et les autres joueurs ne reçoivent pas ce message. Sans la fenêtre de jeu, l’inscription ne peut être vue dans le monde ; ce n'est pas un remplacement pour le syslog du gestionnaire.
- UO.CharPrint(color, msg) sélectionne son personnage. UO.CharPrint(id, color, msg) sélectionne l'objet spécifié. Les deux formulaires utilisent la police 3. UO.ClientPrintEx nécessite les quatre arguments dans l'ordre SenderID, Color, Font, Text.
- Le numéro de police est UO, et non la taille en points ou le nom de la police Windows. Le nombre est limité à la plage 0..255 ; La disponibilité d'une police spécifique dépend des fichiers du jeu. Dans l'exemple, 3 est le numéro de police normal.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.
- [UO.Print](FR-API-UO-Print) · [UO.CharPrint](FR-API-UO-CharPrint) · [UO.ClientPrintEx](FR-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](FR-API-UO-AddToSystemJournalEx)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. UO.ClientPrintEx - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- La première forme CharPrint place Ready au-dessus de son caractère. ClientPrintEx le reçoit serial via UO.Hex2Int(UO.GetSerial("self")) et transmet explicitement la police à 3. L'inscription n'inclut aucun mode de jeu.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

### 2. UO.ClientPrintEx — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- target — serial de la dernière cible. Zéro signifie qu’il n’y a personne à taguer dans cet exemple. Cible sélectionnée - signature locale uniquement : la cible n'est pas attaquée et la cible du serveur actif n'est pas remplie.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ClientPrintEx - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ShowWeightWarning est déclaré intégralement ci-dessous. Elle compare le poids à une limite positive connue et n'écrit sur son personnage qu'en cas de surcharge ; ne jette rien. Convert.ToString transforme le poids en texte.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
