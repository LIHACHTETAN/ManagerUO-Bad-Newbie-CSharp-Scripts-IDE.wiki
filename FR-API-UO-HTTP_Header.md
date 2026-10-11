[Українська](API-UO-HTTP_Header) · [Русский](RU-API-UO-HTTP_Header) · [English](EN-API-UO-HTTP_Header) · [Deutsch](DE-API-UO-HTTP_Header) · [Français](FR-API-UO-HTTP_Header) · [Italiano](IT-API-UO-HTTP_Header) · [Español](ES-API-UO-HTTP_Header) · [繁體中文](ZH-TW-API-UO-HTTP_Header) · [日本語](JA-API-UO-HTTP_Header) · [한국어](KO-API-UO-HTTP_Header)

# UO.HTTP_Header

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.HTTP_Header();
```

Lit les en-têtes de la dernière réponse HTTP de ce script : par exemple, Content-Type, pour connaître le format de données déclaré. Il ne s'agit pas du corps de la réponse, des en-têtes de requête ou du code numérique HTTP.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

string — chaînes de la forme Nom : valeur, séparées par CRLF. Avant la première requête et après l'erreur réseau - une ligne vide. Les lignes HTTP/1.1 200 OK ne sont pas ici ; Le code d'état n'est pas représenté par une commande distincte. L'ordre et la casse des noms ne sont pas garantis.

## Comportement

- La dernière réponse est stockée uniquement dans le runtime actuel du script. Le prochain GET/POST de ce runtime le remplace ; les autres scripts exécutés simultanément ne le modifient pas. La réponse n'est pas enregistrée dans le profil. Si vous en avez besoin après la prochaine requête, copiez au préalable le corps et les en-têtes dans les variables.
- GET/POST attendez une réponse dans le fil de script en cours d'exécution. Le temps total pour demander et lire le corps est de 20 secondes. L'arrêt du script annule l'attente ; HTTP_Body/HTTP_Header n'attendez rien. Le corps entier est chargé en mémoire même lorsque FileStream est transféré ; Il ne s’agit pas d’un téléchargement en continu de fichiers volumineux.
- Le texte est décodé selon le jeu de caractères de la réponse, en l'absence/encodage inconnu - UTF-8. Les réponses HTTP 4xx/5xx sont également lues. Lorsqu'il y a une erreur réseau ou un délai d'attente, le client écrit une erreur, le corps et les en-têtes deviennent vides ; Try/Catch ne remplace pas la vérification de la réponse attendue. L'annulation du script s'étend plus loin. Une erreur d'écriture de fichier local ou d'argument non valide peut être détectée par Try/Catch.
- HTTP_Header combine les en-têtes de la réponse et son contenu. Après le binaire GET, ils sont également disponibles. Le nom doit être vérifié sans tenir compte de la casse. Content-Type est une instruction de serveur, pas une vérification de contenu ; n'exécutez pas le texte téléchargé sous forme de code.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire l'en-tête de réponse sans respecter la casse - script direct

**Paramètres et déroulement de l’exécution :**

- Les titres sont analysés ligne par ligne. Le nom Content-Type est comparé sans tenir compte de la casse ; s'il n'y a pas de chaîne, une chaîne vide est renvoyée.

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

### 2. Vérifiez déclaré JSON Content-Type - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le texte d'en-tête enregistré localement est vérifié. Content-Type lui-même ne garantit pas l'exactitude de JSON ; vérifiez le contenu séparément System.Text.Json.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

### 3. Enregistrer les en-têtes de réponse binaire - Classe de script

**Paramètres et déroulement de l’exécution :**

- GET transmet les octets sources à System.IO.MemoryStream. Les derniers en-têtes de réponse indiquent toujours HTTP_Header ; le texte HTTP_Body de ce formulaire est vide. Seuls les en-têtes sont enregistrés dans le fichier.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```
