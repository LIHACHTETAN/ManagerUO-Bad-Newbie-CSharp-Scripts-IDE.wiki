[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.Messenger(object? arg0);
```

Crée un objet pour les notifications textuelles et la réception de messages Telegram, Discord ou Viber. Par exemple, le script pourrait signaler la fin de la collecte de ressources ou rechercher une demande d'arrêt émanant d'un utilisateur prédéfini. La création d'un objet ne connecte pas encore le bot et n'envoie rien.

## Paramètres

- `provider` - string : « télégramme », « discorde » ou « viber » ; le cas n'est pas important. D'autres valeurs provoquent une erreur.

## Valeur de retour

Objet Messenger. Ce n'est ni bool ni ID. Les messages ID, les expéditeurs et les chats dans cet objet sont toujours string : comparez-les aux chaînes, ne convertissez pas via Convert.ToInt32/Convert.ToDouble.

## Comportement

- `Provider() → string` ; `Connected() → 1/0` (true/false) : Fournisseur et résultat du dernier contrôle d'autorisation. Connected ne garantit pas la disponibilité d'Internet à ce moment-là.
- `Connect(token) → null` : vérifie le jeton du bot ; `ConnectFromFile(path) → null` : Lit le jeton UTF-8 du fichier jusqu'à 1024 octets. Le chemin relatif est calculé à partir du dossier de script actuel. La reconnexion nécessite Disconnect. Les erreurs peuvent être détectées par Try/Catch.
- `Disconnect() → null` : arrête la réception locale, efface le jeton et les curseurs ; l'objet peut être à nouveau connecté. `Dispose() → null` : ferme complètement l'objet.
- `SendMessage(text, recipient) → string` : ID message reçu. Paramètres - chat texte et chaîne ID Télégramme, chaîne ID Discord ou ID abonné Viber. Limites de longueur : 4096/2000/7000 respectivement ; également Viber JSON ≤30000 octets. Le texte vide est interdit. Discord ne crée pas de mentions de tout le monde/rôles.
- `WatchChannel(channelId) → null` : Discord, mémorise le dernier message actuel et ne lit que les suivants. `WatchChannel(channelId, afterMessageId) → null` : commence après la chaîne donnée ID ; "0" inclut l'historique. Jusqu'à 32 canaux par objet.
- `Receive(timeoutSeconds) → Array` ; `Receive()` : 0 délai d'attente. Plage 0..20 secondes ; un tableau vide signifie qu'aucun message texte n'est disponible. Telegram utilise l'interrogation long, Discord interroge les chaînes sélectionnées, Viber lit la file d'attente des webhooks. La requête réseau peut prendre jusqu'à 30 secondes.
- Chaque MessengerMessage : `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. Une publication Telegram d'une chaîne peut ne pas avoir SenderId. Les pièces jointes, les événements non textuels et les messages Discord des robots ne seront pas renvoyés.
- `RetryAfter() → int` : combien de secondes attendre après avoir limité le service. Avant l'expiration de cette période, les nouvelles requêtes HTTP ne sont pas exécutées. L'envoi après un échec n'est pas répété automatiquement : le serveur peut avoir déjà reçu le message.
- `StartReceiver(localPort, publicHttpsUrl) → int` : Viber uniquement ; port 1..65535, renvoie le port local occupé. L'adresse publique HTTPS doit se terminer par /viber/ et transmettre POST à 127.0.0.1:port/viber/ avec le corps d'origine et l'en-tête de signature à l'avance. La méthode enregistre un webhook auprès de Viber.
- Vous avez besoin d'un jeton de bot, pas d'un mot de passe de compte personnel. Le télégramme avec un webhook existant est rejeté sans le supprimer. Discord nécessite des autorisations de lecture/envoi de chaîne et MESSAGE_CONTENT pour le texte accessible ; Viber envoie aux utilisateurs abonnés.
- Recevoir enregistre le curseur uniquement après avoir analysé la pile entière. Telegram/Discord renvoie jusqu'à 100 entrées par requête ; appelez à nouveau la réception pour les paquets suivants. Discord sans le deuxième argument WatchChannel ignore l'ancienne histoire.
- Viber vérifie le HMAC-SHA256 du corps source. File d'attente - Les messages 100 répétés ID sont stockés pour les dernières livraisons 2048 ; le débordement donne HTTP 503 pour une nouvelle tentative par service. Vous avez besoin d'un proxy HTTPS avec Content-Length ; les requêtes fragmentées sur l’entrée locale sont rejetées.
- Le jeton n'est pas enregistré dans le profil Connect, le texte d'erreur ou l'historique des arguments. Utilisez ConnectFromFile pour éviter de le stocker dans des variables de script visibles par le débogueur. Ne publiez pas de fichiers de jetons.
- Créez un objet dans une procédure. Pas plus de 32 en même temps ; Utiliser/Dispose le libère plus tôt. Lorsqu'un script se termine, échoue ou s'arrête, tous ses objets messager sont fermés. La fermeture du récepteur Viber ne supprime pas le webhook du service.
- Il s'agit d'une interface texte : elle n'exécute pas le texte reçu sous forme de code et ne connecte pas les comptes de jeu. Les conditions pour faire confiance à l'expéditeur sont définies par le script lui-même.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Télégramme : notification après la fin des travaux - script direct

**Paramètres et déroulement de l’exécution :**

- Placez telegram-token.txt à côté du script, remplacez 12345678 par votre chat ID. L'exemple envoie une notification et renvoie la chaîne ID ; recevoir une réponse du serveur ne confirme pas la lecture humaine.
- Vous avez besoin de vos propres paramètres de bot. Les exemples sont testés avec des réponses aux tests locaux ; ils n'ont pas été envoyés à de vrais utilisateurs.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2. Discord : demande d'arrêt de l'utilisateur sélectionné – Fonction de script

**Paramètres et déroulement de l’exécution :**

- Entrez votre chaîne et l'expéditeur autorisé ID. true signifie que ce chèque a reçu le texte stop de sa part ; l’exemple lui-même n’arrête pas le mouvement. Ce résultat peut être utilisé dans votre propre condition de cycle de service.
- Vous avez besoin de vos propres paramètres de bot. Les exemples sont testés avec des réponses aux tests locaux ; ils n'ont pas été envoyés à de vrais utilisateurs.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 3. Charger les paramètres du récepteur à partir du fichier JSON - classe de script

**Paramètres et déroulement de l’exécution :**

- System.Text.Json lit le port local/publicUrl. Le jeton est stocké dans un fichier local distinct ; les expéditions réelles ne sont pas effectuées par cet exemple. Le SenderId de confiance est coché, pas le texte entrant arbitraire.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
