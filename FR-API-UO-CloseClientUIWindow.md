[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

Ferme la fenêtre client locale du type spécifié pour un objet spécifique. Par exemple, vous pouvez supprimer la poupée de papier du personnage, son statut ou la fenêtre du sac à dos. La commande ne ferme pas le client du jeu et ne répond pas aux boutons Gump du serveur.

## Paramètres

- `UIWindowType` — Code de fenêtre numérique obligatoire : 0 — paperdoll (équipement), 1 — statut du personnage, 2 — profil, 3 — conteneur. Il s'agit d'une liste distincte de quatre codes, pas du corps graphic/type ni du gump du serveur ID. Les autres numéros ne trouvent pas la fenêtre.
- `ID` — Série de l'objet auquel appartient la fenêtre : caractère self/serial pour les types 0..2, conteneur backpack/serial pour le type 3. Accepte un nombre, une chaîne hexadécimale ou un alias d'objet résoluble. Ce n'est pas le numéro de fenêtre dans la liste InfoGumps. Un alias d'objet inconnu est converti en 0.

## Valeur de retour

void - aucune valeur. L'appel est écrit sur une ligne séparée, sans var result = et sans if UO.CloseClientUIWindow(...). S’il n’y a pas de fenêtre ouverte appropriée, rien ne se passe ; la commande ne renvoie pas true/false.

## Comportement

- Les deux paramètres sont obligatoires. La classe window et LocalSerial sont comparées. Appeler avec (3, self) ne signifie pas sac à dos : le sac à dos nécessite backpack.
- Le contournement affecte les fenêtres ouvertes et non encore détruites de ce type/serial ; toutes les fenêtres correspondantes sont fermées sur le fil de jeu. Les fenêtres restantes restent ouvertes.
- L'interface se ferme, les éléments ne sont pas supprimés du conteneur et le personnage ne disparaît pas du monde. On peut le répéter sans risque : si la fenêtre est déjà fermée, il n'y a pas de correspondance.
- Pour les boîtes de dialogue côté serveur, étudiez [UO.CloseSimpleGump](FR-API-UO-CloseSimpleGump) et [UO.NumGumpButton](FR-API-UO-NumGumpButton) ; les codes 0..3 de cette commande ne s'y appliquent pas.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Retirez votre poupée de papier - script direct

**Paramètres et déroulement de l’exécution :**

- Seule la fenêtre de l'équipement de votre personnage se ferme ; son statut, son profil et son sac à dos restent des fenêtres séparées.

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2. Fermez la fenêtre du sac à dos après avoir travaillé avec des objets - fonction de script

**Paramètres et déroulement de l’exécution :**

- Si le sac à dos n’a pas été ouvert, l’action ne changera rien. Cette commande ne déplace pas les éléments et ne renvoie aucun résultat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Supprimer le statut et le profil du personnage sélectionné - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 1 - statut, 2 - profil. L'identifiant est serial du mobile sélectionné. ASC(text,0) analyse ici la chaîne serial en un nombre avec un 0 de rechange. La procédure utilisateur ne promet rien sur la présence d'une fenêtre ; les deux appels ont Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
