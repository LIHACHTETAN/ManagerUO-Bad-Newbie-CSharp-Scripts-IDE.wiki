[Українська](API-UO-SendGumpSelect) · [Русский](RU-API-UO-SendGumpSelect) · [English](EN-API-UO-SendGumpSelect) · [Deutsch](DE-API-UO-SendGumpSelect) · [Français](FR-API-UO-SendGumpSelect) · [Italiano](IT-API-UO-SendGumpSelect) · [Español](ES-API-UO-SendGumpSelect) · [繁體中文](ZH-TW-API-UO-SendGumpSelect) · [日本語](JA-API-UO-SendGumpSelect) · [한국어](KO-API-UO-SendGumpSelect)

# UO.SendGumpSelect

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

Envoie le ButtonID pour le serveur sélectionné.

## Paramètres

- `triggerId` - int ou chaîne numérique - Server ButtonID. 0 signifie généralement fermer/refuser, mais l'action exacte est déterminée par le serveur. Un ButtonID visible dans l’arborescence n’est pas requis.
- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; vérifiez GetGumpID/GetGumpSerial avant d'agir. Utilisé uniquement sous forme de deux arguments (gumpIndex, triggerId).
- `serial` — Dans les formes d'argument 3/4, le bit numérique 32 serial. 0 ou -1 désactive le filtre serial ; les nombres restants, y compris les nombres négatifs avec le bit le plus significatif, sont comparés exactement.
- `gumpId` — Dans les formulaires d'argument 3/4, le GumpID numérique 32-bit. 0 ou -1 désactive le filtre GumpID. Les chaînes hexadécimales sont autorisées ; les noms AddObject ne sont pas autorisés ici.
- `timeout` — Quatrième argument facultatif, int millisecondes pour attendre une paire ID correspondante. Par défaut, 0 est une tentative immédiate ; le négatif est limité à 0. Revérifiez l'intervalle 20 ms.

## Valeur de retour

int — 1, si un serveur en direct est trouvé et que la réponse est appelée ; 0 si la fenêtre n'est pas trouvée avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Un argument sélectionne le gump précédemment sélectionné par ce script ; s'il est fermé/non sélectionné - le dernier élément de la liste actuelle. Deux arguments spécifient un index strict. Trois/quatre - une paire de ID avec filtres.
- La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas réponse directe du serveur avec changement de page : le bouton SwitchPage nécessite NumGumpButton.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Répondre à la fenêtre sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- SelectGump sélectionne le type/serial 0x12345678 ou signale l'absence ; 100 - ID du bouton.
- S'il n'y a plus de fenêtre sélectionnée, le formulaire à un argument utilise la dernière fenêtre disponible. Pour une identité stricte, utilisez un formulaire avec deux ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

### 2. Répondre au premier élément de la liste - fonction de script

**Paramètres et déroulement de l’exécution :**

- 0 — index, 100 — ButtonID. Ce n'est pas serial=0 ni GumpID=100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Répondre spécifiquement à la fenêtre à partir de l'instantané - classe de script

**Paramètres et déroulement de l’exécution :**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. La modification de l'index ne redirigera pas la réponse vers un autre type/propriétaire.
- Les valeurs Serial/GumpID 0/-1 sont des filtres sans contrainte ; les paires identiques ne distinguent pas les instances rouvertes.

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
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Attendez-vous à un type spécifique - script direct

**Paramètres et déroulement de l’exécution :**

- 0 désactive le filtre serial ; 0x87654321 — exacte ID avec le bit le plus significatif ; 100 — bouton ; 2000 — attente maximale en ms. Non utilisé comme caractère générique inconditionnel.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```
