[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

Charge les données sur HTTP/HTTPS. Convient pour lire les paramètres de votre service ou recevoir un fichier ; ne gère pas la connexion du jeu et n'exécute pas le code téléchargé.

## Paramètres

- `URL` - Obligatoire string : adresse complète http:// ou https://. Remplacez exemple.com par l'adresse de votre service. Le jeu et le serveur de jeu ne sont pas nécessaires pour cette requête ; La connexion réseau normale du processus est utilisée, et non le profil proxy du jeu.
- `LStream` est un standard facultatif .NET System.IO.Stream, inscriptible : par exemple new System.IO.MemoryStream() ou System.IO.File.Create(path). Sans cela ou avec 0/null le texte se lit HTTP_Body(). Le thread reçoit les octets d'origine. Pour un flux recherché, le contenu précédent est réinitialisé à zéro et la position avant et après l'écriture devient 0 ; Le thread non recherché reçoit une écriture à la position actuelle. La création de FileStream via File.Create annule immédiatement le fichier ; le répertoire parent doit exister. Un argument inapproprié ou un flux en lecture seule est rejeté avant la requête.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; le résultat ne peut pas être utilisé comme bool, ID ou nombre d'octets. Le texte après une requête normale est lu par HTTP_Body(), les données binaires sont lues à partir du flux transmis.

## Comportement

- La dernière réponse est stockée uniquement dans le runtime actuel du script. Le prochain GET/POST de ce runtime le remplace ; les autres scripts exécutés simultanément ne le modifient pas. La réponse n'est pas enregistrée dans le profil. Si vous en avez besoin après la prochaine requête, copiez au préalable le corps et les en-têtes dans les variables.
- GET/POST attendez une réponse dans le fil de script en cours d'exécution. Le temps total pour demander et lire le corps est de 20 secondes. L'arrêt du script annule l'attente ; HTTP_Body/HTTP_Header n'attendez rien. Le corps entier est chargé en mémoire même lorsque FileStream est transféré ; Il ne s’agit pas d’un téléchargement en continu de fichiers volumineux.
- Le texte est décodé selon le jeu de caractères de la réponse, en l'absence/encodage inconnu - UTF-8. Les réponses HTTP 4xx/5xx sont également lues. Lorsqu'il y a une erreur réseau ou un délai d'attente, le client écrit une erreur, le corps et les en-têtes deviennent vides ; Try/Catch ne remplace pas la vérification de la réponse attendue. L'annulation du script s'étend plus loin. Une erreur d'écriture de fichier local ou d'argument non valide peut être détectée par Try/Catch.
- GET sans fil met à jour le texte et les titres. GET avec le flux écrit des octets, efface HTTP_Body et enregistre les en-têtes. Même une réponse vide/erreur réseau remplace le contenu du flux par des données vides : pour enregistrer l'ancien fichier, téléchargez-le d'abord sur MemoryStream et vérifiez les données.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire la configuration JSON avec vérification de plage - script direct

**Paramètres et déroulement de l’exécution :**

- example.com - adresse de démonstration ; remplacez-le par le vôtre. System.Text.Json lit le corps de la réponse et n'accepte que l'entier minMana de 0 à 100. Un JSON vide/invalide donne la valeur par défaut 30.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### 2. Vérifiez les octets binaires avant d'enregistrer le fichier - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le standard System.IO.MemoryStream est transmis. Il reçoit les octets originaux de la réponse ; HTTP_Body devient vide. Le download.bin existant n'est remplacé qu'après réception de données non vides. Vérifier la longueur ne prouve pas que le contenu est correct.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

### 3. Téléchargez la réponse binaire directement dans FileStream - classe de script

**Paramètres et déroulement de l’exécution :**

- System.IO.File.Create crée ou annule immédiatement un fichier ; GET écrit les octets d'origine. Si la réponse est vide, le fichier restera vide. Pour enregistrer la version précédente, utilisez d'abord MemoryStream comme dans le script précédent. using ferme le flux.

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```
