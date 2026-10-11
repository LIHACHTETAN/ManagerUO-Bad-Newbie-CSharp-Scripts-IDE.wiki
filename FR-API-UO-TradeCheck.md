[Українська](API-UO-TradeCheck) · [Русский](RU-API-UO-TradeCheck) · [English](EN-API-UO-TradeCheck) · [Deutsch](DE-API-UO-TradeCheck) · [Français](FR-API-UO-TradeCheck) · [Italiano](IT-API-UO-TradeCheck) · [Español](ES-API-UO-TradeCheck) · [繁體中文](ZH-TW-API-UO-TradeCheck) · [日本語](JA-API-UO-TradeCheck) · [한국어](KO-API-UO-TradeCheck)

# UO.TradeCheck

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.TradeCheck(object? arg0);
dynamic UO.TradeCheck(object? arg0, object? arg1);
int UO.TradeCheck(object? arg0, object? arg1, object? arg2);
```

Lit les indicateurs de consentement ; le formulaire à trois paramètres modifie également sa propre case à cocher.

## Paramètres

- `windowIndex` — Entier : index de la fenêtre actuelle de 0 à TradeCount()-1. Un index négatif ou manquant produit un résultat vide. Ce n'est pas serial.
- `TradeNum` — Entier : index de la fenêtre actuelle de 0 à TradeCount()-1. Un index négatif ou manquant produit un résultat vide. Ce n'est pas serial.
- `Num` — Forme à deux paramètres uniquement : 1 — propre drapeau, 2 — drapeau du partenaire ; d'autres significations donnent 0. TradeNum commence ici par 0.
- `checkbox` — Forme à trois paramètres uniquement : 0 — votre propre drapeau, 1 — celui de votre partenaire. Le drapeau de quelqu'un d'autre est seulement lu ; une autre signification est donnée par 0.
- `stateValue` — Uniquement avec checkbox=0 : 0/false supprime le consentement, tout nombre non nul/true inclut. Si checkbox=1 la valeur est ignorée.

## Valeur de retour

int : 1 (condition remplie) - la case sélectionnée est cochée ; 0 (condition non remplie) - retirée, la fenêtre est manquante ou le côté est incorrect. Le formulaire d'enregistrement renvoie le statut plutôt que l'indication d'une transaction réussie : décocher la case renvoie 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade nombre de fenêtres avec 1 ; TradeContainer/TradeOpponent/TradeName et toutes les formes de TradeCheck - à partir de 0. Il s'agit d'une compatibilité évidente de ce client : les ouvrages de référence externes pour différents moteurs utilisent des points de référence différents.
- La lecture s'effectue sur le fil du jeu en utilisant les fenêtres live du monde actuel. Les fenêtres fermées ne comptent pas. Les appels de lecture n'envoient pas de paquets et n'attendent pas de réponse. L'ordre de UI peut changer lors de l'ouverture, de la fermeture et du déplacement de la fenêtre vers le haut ; le numéro n'est pas un identifiant permanent.
- ConfirmTrade et son enregistrement TradeCheck envoient le paquet uniquement lorsque le consentement change. Le consentement de quelqu'un d'autre est déterminé par le serveur. CancelTrade envoie l'annulation une fois. 1/true est un état/traitement local et ne constitue pas une garantie de finalisation de l'échange. Les noms et les deux accords ne prouvent pas que la composition des éléments n'a pas changé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lecture ou action directe - script direct

**Paramètres et déroulement de l’exécution :**

- UO.TradeCheck(0) et UO.TradeCheck(0,1) lisent leur accord de la première fenêtre ; UO.TradeCheck(0,2) - celui de quelqu'un d'autre. Il n'y a pas d'enregistrement ni de confirmation automatique.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

### 2. Autres scripts et options - Fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.TradeCheck(0,0,false) retire son consentement. UO.TradeCheck(0,1,false) ne lit que le consentement du partenaire : false ne peut pas changer le côté de quelqu'un d'autre. Nous attendons le résultat 0 après retrait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
