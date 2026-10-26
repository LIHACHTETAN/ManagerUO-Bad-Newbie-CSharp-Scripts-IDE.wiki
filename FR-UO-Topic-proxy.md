[Українська](UO-Topic-proxy) · [Русский](RU-UO-Topic-proxy) · [English](EN-UO-Topic-proxy) · [Deutsch](DE-UO-Topic-proxy) · [Français](FR-UO-Topic-proxy) · [Italiano](IT-UO-Topic-proxy) · [Español](ES-UO-Topic-proxy) · [繁體中文](ZH-TW-UO-Topic-proxy) · [日本語](JA-UO-Topic-proxy) · [한국어](KO-UO-Topic-proxy)

# Proxy

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Noms compatibles API pour les proxys. La simple présence d'un nom dans le registre ne prouve pas la prise en charge du transport : les restrictions réelles sont indiquées sur chaque fiche.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| UseProxy | [UO.UseProxy](FR-UO-Topic-proxy#uouseproxy) |
| ProxyIP | [UO.ProxyIP](FR-UO-Topic-proxy#uoproxyip-1) |
| ProxyPort | [UO.ProxyPort](FR-UO-Topic-proxy#uoproxyport-1) |
| Authentication | [UO.UseProxy](FR-UO-Topic-proxy#uouseproxy) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Configuration du proxy

[UO.UseProxy](FR-UO-Topic-proxy#uouseproxy) · [UO.ProxyIP](FR-UO-Topic-proxy#uoproxyip-1) · [UO.ProxyPort](FR-UO-Topic-proxy#uoproxyport-1)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.ProxyIP

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-proxy#uoproxyip-1)

```csharp
return UO.ProxyIP();
```

### UO.ProxyPort

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-proxy#uoproxyport-1)

```csharp
return UO.ProxyPort();
```

## Référence complète des commandes

---

<a name="uo-proxyip"></a>
## UO.ProxyIP

[Українська](UO-Topic-proxy#uoproxyip-1) · [Русский](RU-UO-Topic-proxy#uoproxyip-1) · [English](EN-UO-Topic-proxy#uoproxyip-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyip-1) · [Français](FR-UO-Topic-proxy#uoproxyip-1) · [Italiano](IT-UO-Topic-proxy#uoproxyip-1) · [Español](ES-UO-Topic-proxy#uoproxyip-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyip-1) · [日本語](JA-UO-Topic-proxy#uoproxyip-1) · [한국어](KO-UO-Topic-proxy#uoproxyip-1)

<a name="uo-proxyip-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ProxyIP();
```

Lit l'adresse proxy du profil actuel pour vérifier l'itinéraire sélectionné avant de se connecter.

<a name="uo-proxyip-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-proxyip-valeur-de-retour"></a>
### Valeur de retour

string : Le IP ou DNS spécifié est le nom du proxy. Une chaîne vide pour une jointure directe. Le nom DNS n'est pas converti en IP ici ; Ce n'est pas l'adresse du serveur de jeu.

<a name="uo-proxyip-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Lit les paramètres du propriétaire de cette session, y compris sans connexion. N'active ni ne désactive le proxy, n'y accède pas, ne se reconnecte pas et ne révèle pas le mot de passe. Un Full standard sans proxy géré renvoie les valeurs de connexion directe. Pour appliquer les modifications de connexion, modifiez le profil et redémarrez sa session. Le profil est utilisé à la fois pour la connexion et pour la connexion aux jeux.

<a name="uo-proxyip-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-proxyip-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyip-1-uoproxyip---1---script-direct"></a>
#### 1. UO.ProxyIP - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Main renvoie le paramètre actuel. Pour proxy.example.invalid :1080, l'adresse est "proxy.example.invalid", port 1080, UseProxy == 1. Pour une connexion directe, respectivement "", 0, 0. L'exemple de domaine est un stub et non un proxy fonctionnel.

```csharp
return UO.ProxyIP();
```

<a name="uo-proxyip-2-uoproxyip--2--fonction-de-script"></a>
#### 2. UO.ProxyIP — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Le tableau contient deux adresses résolues avec une correspondance exacte. La boucle compare le nom configuré uniquement si UseProxy == 1 et renvoie 1 s'il y a une correspondance, sinon 0. Replace the names with your own. Il s'agit d'une vérification de la configuration et non de l'authenticité du proxy distant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-proxyip-3-uoproxyip---3---classe-de-scénario"></a>
#### 3. UO.ProxyIP - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- RequireRoute reçoit l'adresse="proxy.example.invalid", port=1080. Vérifie les trois paramètres jusqu'à UO.Connect. Un décalage donne 0 sans connexion. Le match demande à se connecter et donne 1 ; Il s'agit d'une demande et non d'une confirmation d'entrée dans le jeu. Remplacez les deux fiches ; UO.Connected vérifier séparément.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyip-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-proxyip-uoproxyip--uoproxyip"></a>
#### `UO.ProxyIP()` — `UO.ProxyIP()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-553e956dc1c03feb).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-proxyport"></a>
## UO.ProxyPort

[Українська](UO-Topic-proxy#uoproxyport-1) · [Русский](RU-UO-Topic-proxy#uoproxyport-1) · [English](EN-UO-Topic-proxy#uoproxyport-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyport-1) · [Français](FR-UO-Topic-proxy#uoproxyport-1) · [Italiano](IT-UO-Topic-proxy#uoproxyport-1) · [Español](ES-UO-Topic-proxy#uoproxyport-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyport-1) · [日本語](JA-UO-Topic-proxy#uoproxyport-1) · [한국어](KO-UO-Topic-proxy#uoproxyport-1)

<a name="uo-proxyport-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ProxyPort();
```

Lit le port proxy du profil actuel pour vérifier la paire adresse/port.

<a name="uo-proxyport-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-proxyport-valeur-de-retour"></a>
### Valeur de retour

int : port proxy configuré dans 1..65535 ; 0 pour une connexion directe. Ce n'est pas un port de serveur de jeu.

<a name="uo-proxyport-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Lit les paramètres du propriétaire de cette session, y compris sans connexion. N'active ni ne désactive le proxy, n'y accède pas, ne se reconnecte pas et ne révèle pas le mot de passe. Un Full standard sans proxy géré renvoie les valeurs de connexion directe. Pour appliquer les modifications de connexion, modifiez le profil et redémarrez sa session. Le profil est utilisé à la fois pour la connexion et pour la connexion aux jeux.

<a name="uo-proxyport-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-proxyport-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyport-1-uoproxyport---1---script-direct"></a>
#### 1. UO.ProxyPort - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Main renvoie le paramètre actuel. Pour proxy.example.invalid :1080, l'adresse est "proxy.example.invalid", port 1080, UseProxy == 1. Pour une connexion directe, respectivement "", 0, 0. L'exemple de domaine est un stub et non un proxy fonctionnel.

```csharp
return UO.ProxyPort();
```

<a name="uo-proxyport-2-uoproxyport--2--fonction-de-script"></a>
#### 2. UO.ProxyPort — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- RouteLabel construit la signature de la route configurée : adresse:port ou « direct » pour une connexion directe. Le login et le mot de passe ne sont pas lisibles.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-proxyport-3-uoproxyport---3---classe-de-scénario"></a>
#### 3. UO.ProxyPort - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- RequireRoute reçoit l'adresse="proxy.example.invalid", port=1080. Vérifie les trois paramètres jusqu'à UO.Connect. Un décalage donne 0 sans connexion. Le match demande à se connecter et donne 1 ; Il s'agit d'une demande et non d'une confirmation d'entrée dans le jeu. Remplacez les deux fiches ; UO.Connected vérifier séparément.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyport-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-proxyport-uoproxyport--uoproxyport"></a>
#### `UO.ProxyPort()` — `UO.ProxyPort()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-9bb9af5afb96e1a3).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useproxy"></a>
## UO.UseProxy

[Українська](UO-Topic-proxy#uouseproxy) · [Русский](RU-UO-Topic-proxy#uouseproxy) · [English](EN-UO-Topic-proxy#uouseproxy) · [Deutsch](DE-UO-Topic-proxy#uouseproxy) · [Français](FR-UO-Topic-proxy#uouseproxy) · [Italiano](IT-UO-Topic-proxy#uouseproxy) · [Español](ES-UO-Topic-proxy#uouseproxy) · [繁體中文](ZH-TW-UO-Topic-proxy#uouseproxy) · [日本語](JA-UO-Topic-proxy#uouseproxy) · [한국어](KO-UO-Topic-proxy#uouseproxy)

<a name="uo-useproxy-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.UseProxy();
```

Vérifie si cette session est configurée pour se connecter via un proxy.

<a name="uo-useproxy-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-useproxy-valeur-de-retour"></a>
### Valeur de retour

int 1 (true) si le proxy est configuré, sinon 0 (false). Dans C# vérifiez si (result != 0) ou if (result == 1); le résultat est de type int, donc if (résultat) et la comparaison avec true ne sont pas autorisés. L'unité ne confirme pas la disponibilité du proxy ni l'autorisation réussie.

<a name="uo-useproxy-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Lit les paramètres du propriétaire de cette session, y compris sans connexion. N'active ni ne désactive le proxy, n'y accède pas, ne se reconnecte pas et ne révèle pas le mot de passe. Un Full standard sans proxy géré renvoie les valeurs de connexion directe. Pour appliquer les modifications de connexion, modifiez le profil et redémarrez sa session. Le profil est utilisé à la fois pour la connexion et pour la connexion aux jeux.

<a name="uo-useproxy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-useproxy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-useproxy-1-uouseproxy---1---script-direct"></a>
#### 1. UO.UseProxy - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Main renvoie le paramètre actuel. Pour proxy.example.invalid :1080, l'adresse est "proxy.example.invalid", port 1080, UseProxy == 1. Pour une connexion directe, respectivement "", 0, 0. L'exemple de domaine est un stub et non un proxy fonctionnel.

```csharp
return UO.UseProxy();
```

<a name="uo-useproxy-2-uouseproxy--2--fonction-de-script"></a>
#### 2. UO.UseProxy — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- RouteLabel construit la signature de la route configurée : adresse:port ou « direct » pour une connexion directe. Le login et le mot de passe ne sont pas lisibles.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-useproxy-3-uouseproxy---3---classe-de-scénario"></a>
#### 3. UO.UseProxy - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- RequireRoute reçoit l'adresse="proxy.example.invalid", port=1080. Vérifie les trois paramètres jusqu'à UO.Connect. Un décalage donne 0 sans connexion. Le match demande à se connecter et donne 1 ; Il s'agit d'une demande et non d'une confirmation d'entrée dans le jeu. Remplacez les deux fiches ; UO.Connected vérifier séparément.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useproxy-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-d6e629239f63f115).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
