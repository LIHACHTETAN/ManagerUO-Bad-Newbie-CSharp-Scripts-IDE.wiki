[Українська](API-UO-GetPing) · [Русский](RU-API-UO-GetPing) · [English](EN-API-UO-GetPing) · [Deutsch](DE-API-UO-GetPing) · [Français](FR-API-UO-GetPing) · [Italiano](IT-API-UO-GetPing) · [Español](ES-API-UO-GetPing) · [繁體中文](ZH-TW-API-UO-GetPing) · [日本語](JA-API-UO-GetPing) · [한국어](KO-API-UO-GetPing)

# UO.GetPing

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetPing();
int UO.GetPing(object? arg0);
```

Lit le délai de réponse du serveur de jeu. Sans argument, utilise la dernière dimension ; avec un délai d'attente demande une nouvelle réponse.

## Paramètres

- `timeout` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.

## Valeur de retour

int, millisecondes. Valeur >= 0 – mesure ; Les ms 0 sont également acceptables. -1 - pas de mesure : pour un formulaire argumenté, la demande n'a pas été complétée ou la réponse n'a pas été reçue à temps. Ce n'est PAS bool ; 0 ne peut pas être considéré comme un échec et -1 comme une réussite.

## Comportement

- GetPing() n'envoie rien et lit immédiatement le dernier ServerPing. L'ancienne valeur en elle-même ne prouve pas que la connexion fonctionne désormais. Il s'agit de la dernière mesure d'écho du serveur, pas du ping de l'indicateur TCP lissé/sauvegardé et non du ping ICMP (hôte). GetPing(timeout) attend une nouvelle réponse puis lit la dernière mesure du serveur.
- L'attente retarde le script d'appel plutôt que de confirmer l'action du jeu. La commande ne se reconnecte pas et ne modifie pas les paramètres réseau. Le serveur peut ne pas répondre à l'écho : un échec en soi ne prouve pas que la connexion est rompue. Le timing dépend également de la programmation des flux ; N'appelez pas une vérification active sur chaque image. L'arrêt du script interrompt l'attente.
- [UO.GetPing](FR-API-UO-GetPing) · [UO.CheckLag](FR-API-UO-CheckLag) · [UO.IsOnline](FR-API-UO-IsOnline)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. GetPing - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Lire le cache sans nouvelle requête réseau. L'exemple sélectionne 50 ou 200 ms pour attendre le script lui-même à un seuil de 250 ms. La dimension inconnue est traitée séparément. Ces chiffres sont un exemple de paramètre et non une limite universelle de serveur.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GetPing — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- 1000 — attente maximale d'une nouvelle réponse en millisecondes. A -1 la procédure se termine. Si la mesure réussit, le masquage est demandé ; une réponse d'écho ne prouve pas une utilisation réussie de la compétence.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetPing - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- MeanPing(échantillons, timeoutMs) affiché dans son intégralité : 3 tentatives de 500 ms ; les mesures infructueuses sont exclues de la moyenne. S'il n'y en a pas, -1 est renvoyé. échantillons limités à 1 – 10 ; UO.Wait(100) réduit le taux de requêtes entre les tentatives.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
