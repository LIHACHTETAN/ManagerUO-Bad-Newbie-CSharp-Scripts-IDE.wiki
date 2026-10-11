[Українська](API-UO-UOAMessage) · [Русский](RU-API-UO-UOAMessage) · [English](EN-API-UO-UOAMessage) · [Deutsch](DE-API-UO-UOAMessage) · [Français](FR-API-UO-UOAMessage) · [Italiano](IT-API-UO-UOAMessage) · [Español](ES-API-UO-UOAMessage) · [繁體中文](ZH-TW-API-UO-UOAMessage) · [日本語](JA-API-UO-UOAMessage) · [한국어](KO-API-UO-UOAMessage)

# UO.UOAMessage

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.UOAMessage(object? arg0);
```

Imprime un message local à ClassicUO avec hue défini sur UO.FontColor. Convient aux notifications de script concernant l'inventaire, l'état de l'itinéraire ou l'achèvement d'une étape.

## Paramètres

## Valeur de retour

void : ne renvoie pas de texte, d'index de journal ou true/false. L'appel effectue une sortie locale ; Aucune confirmation d'affichage n'est renvoyée.

## Comportement

- Utilise l'état.FontColor du runtime actuel, à l'origine 0x03B2. L'enregistrement passe par la zone de message inférieure et le journal client, ainsi que par la sortie IDE.
- N'envoie pas de parole au serveur, ne provoque pas de fenêtre pop-up, n'envoie pas de message à un autre joueur. Le UO.Print régulier a sa propre couleur.
- Pour la couleur d'un message sans changer d'état.FontColor vous pouvez utiliser UO.Print(text,color).

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Alerte d'inventaire en surbrillance - Script direct

**Paramètres et déroulement de l’exécution :**

- 0x0021 — indice hue ; La teinte finale dépend des fichiers de teintes du client. Le message est visible localement ; ce n'est pas prononcé par le personnage.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Procédure générale de notification des couleurs - Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'avis complet accepte le texte et hue. Le dernier hue installé reste pour le prochain UOAMessage de ce runtime. Il n'y a pas de FontColor() intégré à lire ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3. Revenir à la couleur de base connue - Classe de script

**Paramètres et déroulement de l’exécution :**

- 0x03B2 — valeur initiale FontColor du nouveau runtime. Enfin, renvoie exactement la base sélectionnée lors de la gestion normale de l'achèvement/des erreurs ; il ne restaure pas la valeur précédente inconnue.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
