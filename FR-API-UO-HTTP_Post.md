[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

Envoie un texte à son service HTTP en utilisant la méthode POST et renvoie le texte de réponse. Par exemple, un script peut signaler un arrêt d'itinéraire. Il ne s'agit pas d'une commande Telegram/Discord toute faite : leur protocole, leur autorisation et leur format de demande nécessitent un support séparé.

## Paramètres

- `URL` - Obligatoire string : adresse complète http:// ou https://. Remplacez exemple.com par l'adresse de votre service. Le jeu et le serveur de jeu ne sont pas nécessaires pour cette requête ; La connexion réseau normale du processus est utilisée, et non le profil proxy du jeu.
- `PostData` — Obligatoire string avec le corps de la demande. Envoyé par UTF-8 avec Content-Type : text/plain ; charset=utf-8. Il n'y a pas d'encodage de formulaire automatique ni de passage à application/json. System.Text.Json.JsonSerializer.Serialize génère uniquement du texte : l'exemple de serveur doit accepter JSON exactement comme text/plain. Vous ne pouvez pas configurer d'en-têtes personnalisés à l'aide de ces commandes.

## Valeur de retour

string — texte de réponse ; il est également accessible via HTTP_Body(). Ce n'est pas bool ni le code HTTP. Une chaîne vide n'indique pas une erreur, mais une chaîne non vide n'indique pas la réussite de l'opération sur le serveur.

## Comportement

- La dernière réponse est stockée uniquement dans le runtime actuel du script. Le prochain GET/POST de ce runtime le remplace ; les autres scripts exécutés simultanément ne le modifient pas. La réponse n'est pas enregistrée dans le profil. Si vous en avez besoin après la prochaine requête, copiez au préalable le corps et les en-têtes dans les variables.
- GET/POST attendez une réponse dans le fil de script en cours d'exécution. Le temps total pour demander et lire le corps est de 20 secondes. L'arrêt du script annule l'attente ; HTTP_Body/HTTP_Header n'attendez rien. Le corps entier est chargé en mémoire même lorsque FileStream est transféré ; Il ne s’agit pas d’un téléchargement en continu de fichiers volumineux.
- Le texte est décodé selon le jeu de caractères de la réponse, en l'absence/encodage inconnu - UTF-8. Les réponses HTTP 4xx/5xx sont également lues. Lorsqu'il y a une erreur réseau ou un délai d'attente, le client écrit une erreur, le corps et les en-têtes deviennent vides ; Try/Catch ne remplace pas la vérification de la réponse attendue. L'annulation du script s'étend plus loin. Une erreur d'écriture de fichier local ou d'argument non valide peut être détectée par Try/Catch.
- POST met à jour le corps et les en-têtes et renvoie le même corps sous forme de chaîne. Ne répétez pas POST automatiquement simplement parce que la réponse est vide : le serveur a peut-être déjà effectué l'action. La vérification d'acceptation/de statut dans les exemples est un accord avec votre service, et non un signe intégré de réussite HTTP.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifiez la réponse convenue du service - script direct

**Paramètres et déroulement de l’exécution :**

- Le service accepte le texte Route arrêtée et, par accord, répond par accepté. Main renvoie true uniquement avec ce texte ; Il s'agit d'une vérification du protocole de votre service, pas d'une vérification du code HTTP.
- Les adresses example.com sont illustratives et ne fournissent pas un tel service. Remplacez-les par les vôtres ; l'exécution de l'exemple crée une véritable requête HTTP. L'exemple n'effectue pas d'actions de jeu.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Envoyer la réponse JSON sérialisée et analyser la réponse JSON - fonction de script

**Paramètres et déroulement de l’exécution :**

- System.Text.Json.JsonSerializer échappe aux chaînes du dictionnaire. La valeur d'état est lue après vérification de JSON ; Remplacez l'adresse de démonstration par la vôtre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

### 3. Enregistrer la réponse jusqu'à la prochaine requête - classe de script

**Paramètres et déroulement de l’exécution :**

- firstReply et firstHeaders stockent la réponse POST. Le GET suivant remplace les tampons internes, mais les variables locales contiennent toujours la première réponse.
- Les adresses example.com sont illustratives et ne fournissent pas un tel service. Remplacez-les par les vôtres ; l'exécution de l'exemple crée une véritable requête HTTP. L'exemple n'effectue pas d'actions de jeu.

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```
