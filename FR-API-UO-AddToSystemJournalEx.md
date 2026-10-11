[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Affiche une ligne locale dans la fenêtre de jeu et se connecte avec un affichage approximatif de la conception spécifiée. Utile pour les messages de diagnostic de script distinctifs.

## Paramètres

- `TextColor` — Couleur du texte au format 0xRRGGBB, pas UO hue. Le canal alpha n'est pas utilisé. Exemple 0xFF8800 - orange ; le moteur sélectionne la couleur la plus proche dans la palette UO.
- `BGColor` - Nombre négatif - arrière-plan par défaut ; non négatif - RGB 0xRRGGBB. L'arrière-plan demandé est écrit dans la sortie de IDE, mais un rectangle de couleur distinct derrière la ligne n'est pas dessiné dans la fenêtre de jeu.
- `FontSize` — Taille demandée en points : la valeur <= 0 est remplacée par 10, puis la plage 4..72 est appliquée. Le numéro de police du jeu est calculé sous la forme (taille + 1) / 3 ; Il n'y a pas de taille exacte du bureau dans la fenêtre de jeu.
- `FontName` — Nom de la police pour écrire les informations de conception dans la sortie IDE. Les espaces autour des bords sont supprimés ; une valeur vide signifie Consolas. Cette commande ne charge pas de police Windows arbitraire dans la fenêtre de jeu.

## Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

## Comportement

- Les cinq arguments sont requis : Text, TextColor, BGColor, FontSize, FontName. Le texte est visible localement ; dans IDE, le design demandé est également enregistré. La couleur d’arrière-plan et le nom de la police sont des éléments de conception et il n’est pas garanti qu’ils soient reproduits exactement. ConColor ne change pas le RGB explicitement passé.
- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- [UO.Print](FR-API-UO-Print) · [UO.CharPrint](FR-API-UO-CharPrint) · [UO.ClientPrintEx](FR-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](FR-API-UO-AddToSystemJournalEx)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. UO.AddToSystemJournalEx - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Message orange, arrière-plan par défaut - 1, taille 12 : cela donne à la police du jeu 4. Les consoles sont stockées dans les informations IDE. La couleur peut varier du RGB exact en raison de la palette du jeu.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Une valeur BGColor positive de 0x112233 stocke la demande d'arrière-plan dans IDE. Pour FontSize=0 10 est utilisé, FontName vide devient Consolas. Dans la fenêtre de jeu, l'arrière-plan n'est pas repeint selon ce paramètre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ReportCount est une procédure entièrement déclarée. Il signale uniquement les changements de quantité, en sélectionnant le vert RGB pour augmenter et le rouge pour diminuer. Renvoie une nouvelle quantité pour la prochaine comparaison ; le résultat appartient à ReportCount, pas à AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
