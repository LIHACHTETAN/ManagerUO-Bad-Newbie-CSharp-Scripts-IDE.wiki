[Українська](API-UO-CloseSimpleGump) · [Русский](RU-API-UO-CloseSimpleGump) · [English](EN-API-UO-CloseSimpleGump) · [Deutsch](DE-API-UO-CloseSimpleGump) · [Français](FR-API-UO-CloseSimpleGump) · [Italiano](IT-API-UO-CloseSimpleGump) · [Español](ES-API-UO-CloseSimpleGump) · [繁體中文](ZH-TW-API-UO-CloseSimpleGump) · [日本語](JA-API-UO-CloseSimpleGump) · [한국어](KO-API-UO-CloseSimpleGump)

# UO.CloseSimpleGump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.CloseSimpleGump(object? arg0);
```

Ferme localement un serveur Gump qui peut être fermé par un index strict.

## Paramètres

- `GumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

## Valeur de retour

void - ne renvoie rien. Le résultat ne doit pas être interprété comme une confirmation du serveur ou de bool.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Un index invalide et NoClose ne changent rien. La commande n'envoie pas la réponse du bouton au serveur. Pour cette réponse, utilisez SendGumpSelect.
- La fermeture modifie la liste et les index. Pour fermer en masse, parcourez la liste du dernier index au premier.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Fermez la première fenêtre - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est un index, pas ID. Si la fenêtre interdit la fermeture, elle reste ouverte.

```csharp
UO.CloseSimpleGump(0);
```

### 2. Fermez toutes les fenêtres activées - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le parcours inversé réduit l’impact des changements d’index après la clôture. Lorsque vous ouvrez de nouvelles fenêtres en parallèle, vérifiez à nouveau la liste.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Enregistrer les informations avant de fermer - classe de script

**Paramètres et déroulement de l’exécution :**

- info[1] - GumpID enregistré. L'action ne renvoie rien, le résultat n'est donc pas affecté à la variable.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
