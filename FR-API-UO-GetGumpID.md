[Українська](API-UO-GetGumpID) · [Русский](RU-API-UO-GetGumpID) · [English](EN-API-UO-GetGumpID) · [Deutsch](DE-API-UO-GetGumpID) · [Français](FR-API-UO-GetGumpID) · [Italiano](IT-API-UO-GetGumpID) · [Español](ES-API-UO-GetGumpID) · [繁體中文](ZH-TW-API-UO-GetGumpID) · [日本語](JA-API-UO-GetGumpID) · [한국어](KO-API-UO-GetGumpID)

# UO.GetGumpID

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetGumpID(object? arg0);
```

Lit l'ID de type de fenêtre GumpID à partir de l'index Gump du serveur.

## Paramètres

- `GumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

## Valeur de retour

int — Identificateur de type de fenêtre 32 bits GumpID. 0 est un index invalide (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus significatif est défini, int est négatif : utilisez Hex(value) pour afficher. Ce n'est pas un type d'un sujet ou un index.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Pour une paire serial/GumpID correspondante, utilisez un GetGumpInfo : les champs info[0] et info[1].

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Afficher ID en hexadécimal - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du int négatif.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Limite de la liste de contrôle - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Avec une liste immuable, le nombre est après le dernier index, donc manquant=0. Le dernier index valide est count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Rechercher une fenêtre ouverte par ID connu - classe de script

**Paramètres et déroulement de l’exécution :**

- 0x999 est un exemple de ID ; remplacez-le par le vrai ID de la fenêtre souhaitée. Index, ID et serial propriétaire sont des valeurs différentes.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```
