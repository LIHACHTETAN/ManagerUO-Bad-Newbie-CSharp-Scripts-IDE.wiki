[Українська](API-UO-PlayWav) · [Русский](RU-API-UO-PlayWav) · [English](EN-API-UO-PlayWav) · [Deutsch](DE-API-UO-PlayWav) · [Français](FR-API-UO-PlayWav) · [Italiano](IT-API-UO-PlayWav) · [Español](ES-API-UO-PlayWav) · [繁體中文](ZH-TW-API-UO-PlayWav) · [日本語](JA-API-UO-PlayWav) · [한국어](KO-API-UO-PlayWav)

# UO.PlayWav

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.PlayWav(object? arg0);
```

Lit un fichier audio local.

## Paramètres

- `file` — Chemin d'accès au fichier audio. Le chemin absolu est conservé, le chemin relatif est résolu à partir de CUOEnviroment.ExecutablePath. L'extension elle-même n'est pas vérifiée : le fichier lit SoundEffect.FromStream.
- `FileName` — Chemin d'accès au fichier audio. Le chemin absolu est conservé, le chemin relatif est résolu à partir de CUOEnviroment.ExecutablePath. L'extension elle-même n'est pas vérifiée : le fichier lit SoundEffect.FromStream.

## Valeur de retour

Indicateur numérique int : 1 - sound.Play() accepté, 0 - aucun fichier, échec de lecture ou erreur détectée. Ce n'est pas la fin de la lecture.

## Comportement

- Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée de _sounds et supprime/élimine les anciens lorsque la limite est atteinte.
- Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. La commande n'attend pas la fin du son et ne transfère pas le fichier vers le serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit un fichier audio local.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée de _sounds et supprime/élimine les anciens lorsque la limite est atteinte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. La commande n'attend pas la fin du son et ne transfère pas le fichier vers le serveur.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
