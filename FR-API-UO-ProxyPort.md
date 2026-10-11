[Українська](API-UO-ProxyPort) · [Русский](RU-API-UO-ProxyPort) · [English](EN-API-UO-ProxyPort) · [Deutsch](DE-API-UO-ProxyPort) · [Français](FR-API-UO-ProxyPort) · [Italiano](IT-API-UO-ProxyPort) · [Español](ES-API-UO-ProxyPort) · [繁體中文](ZH-TW-API-UO-ProxyPort) · [日本語](JA-API-UO-ProxyPort) · [한국어](KO-API-UO-ProxyPort)

# UO.ProxyPort

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ProxyPort();
```

Lit le port proxy du profil actuel pour vérifier la paire adresse/port.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int : port proxy configuré dans 1..65535 ; 0 pour une connexion directe. Ce n'est pas un port de serveur de jeu.

## Comportement

- Il n'y a pas de paramètres. Lit les paramètres du propriétaire de cette session, y compris sans connexion. N'active ni ne désactive le proxy, n'y accède pas, ne se reconnecte pas et ne révèle pas le mot de passe. Un Full standard sans proxy géré renvoie les valeurs de connexion directe. Pour appliquer les modifications de connexion, modifiez le profil et redémarrez sa session. Le profil est utilisé à la fois pour la connexion et pour la connexion aux jeux.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. UO.ProxyPort - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Main renvoie le paramètre actuel. Pour proxy.example.invalid :1080, l'adresse est "proxy.example.invalid", port 1080, UseProxy == 1. Pour une connexion directe, respectivement "", 0, 0. L'exemple de domaine est un stub et non un proxy fonctionnel.

```csharp
return UO.ProxyPort();
```

### 2. UO.ProxyPort — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- RouteLabel construit la signature de la route configurée : adresse:port ou « direct » pour une connexion directe. Le login et le mot de passe ne sont pas lisibles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ProxyPort - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- RequireRoute reçoit l'adresse="proxy.example.invalid", port=1080. Vérifie les trois paramètres jusqu'à UO.Connect. Un décalage donne 0 sans connexion. Le match demande à se connecter et donne 1 ; Il s'agit d'une demande et non d'une confirmation d'entrée dans le jeu. Remplacez les deux fiches ; UO.Connected vérifier séparément.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
