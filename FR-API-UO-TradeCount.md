[Українська](API-UO-TradeCount) · [Русский](RU-API-UO-TradeCount) · [English](EN-API-UO-TradeCount) · [Deutsch](DE-API-UO-TradeCount) · [Français](FR-API-UO-TradeCount) · [Italiano](IT-API-UO-TradeCount) · [Español](ES-API-UO-TradeCount) · [繁體中文](ZH-TW-API-UO-TradeCount) · [日本語](JA-API-UO-TradeCount) · [한국어](KO-API-UO-TradeCount)

# UO.TradeCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.TradeCount();
```

Renvoie le nombre de fenêtres d'échange ouvertes.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int : nombre de fenêtres de 0. Il s'agit d'une quantité, pas de bool ; pour vérifier la disponibilité, utilisez > 0.

## Comportement

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade nombre de fenêtres avec 1 ; TradeContainer/TradeOpponent/TradeName et toutes les formes de TradeCheck - à partir de 0. Il s'agit d'une compatibilité évidente de ce client : les ouvrages de référence externes pour différents moteurs utilisent des points de référence différents.
- La lecture s'effectue sur le fil du jeu en utilisant les fenêtres live du monde actuel. Les fenêtres fermées ne comptent pas. Les appels de lecture n'envoient pas de paquets et n'attendent pas de réponse. L'ordre de UI peut changer lors de l'ouverture, de la fermeture et du déplacement de la fenêtre vers le haut ; le numéro n'est pas un identifiant permanent.
- ConfirmTrade et son enregistrement TradeCheck envoient le paquet uniquement lorsque le consentement change. Le consentement de quelqu'un d'autre est déterminé par le serveur. CancelTrade envoie l'annulation une fois. 1/true est un état/traitement local et ne constitue pas une garantie de finalisation de l'échange. Les noms et les deux accords ne prouvent pas que la composition des éléments n'a pas changé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lecture ou action directe - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel est effectué une seule fois, le résultat est stocké dans valeur/résultat. 0 est le premier index, 1 est le premier nombre (voir la syntaxe de cette commande). HEX affiche le serial numérique ; Convert.ToString — nombre ou chaîne.

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

### 2. Autres scripts et options - Fonction de script

**Paramètres et déroulement de l’exécution :**

- avant/après - deux instantanés distincts avec un intervalle de 500 millisecondes. La pause n'attend pas un échange précis ; Entre les lectures, l'état peut changer plusieurs fois.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Assistant complet avec toutes les fonctionnalités - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant est donné dans son intégralité et est en fait appelé depuis Main. Les vérifications Range/ID réduisent le risque d'erreur, mais plusieurs appels ne sont pas atomiques : la fenêtre peut changer entre eux. Pour l'action expectedPartner — caractère serial enregistré ; il ne s’agit pas d’une révision du prix ou du contenu de l’échange.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```
