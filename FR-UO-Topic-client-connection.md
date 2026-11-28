[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Client et connexion

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Connexion, statut d'entrée dans le monde, latence, adresse du serveur et liste des personnages.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Connect | [UO.Connect](FR-UO-Topic-client-connection#uo-connect) |
| Disconnect | [UO.Disconnect](FR-UO-Topic-client-connection#uo-disconnect) |
| Connected | [UO.Connected](FR-UO-Topic-client-connection#uo-connected) |
| Online | [UO.Online](FR-UO-Topic-client-connection#uo-online) |
| Ping | [UO.GetPing](FR-UO-Topic-client-connection#uo-getping) |
| Server IP | [UO.GameServerIPString](FR-UO-Topic-client-connection#uo-gameserveripstring) |
| Shard Name | [UO.ShardName](FR-UO-Topic-client-connection#uo-shardname) |
| Shard Path | [UO.ShardPath](FR-UO-Topic-client-connection#uo-shardpath) |
| Liste des personnages | [UO.GetCharsListForShard](FR-UO-Topic-client-connection#uo-getcharslistforshard) |
| Resend | [UO.Resend](FR-UO-Topic-client-connection#uo-resend) |
| CheckLag | [UO.CheckLag](FR-UO-Topic-client-connection#uo-checklag) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Connexion

[UO.Connect](FR-UO-Topic-client-connection#uo-connect) · [UO.Disconnect](FR-UO-Topic-client-connection#uo-disconnect) · [UO.Connected](FR-UO-Topic-client-connection#uo-connected) · [UO.Online](FR-UO-Topic-client-connection#uo-online) · [UO.IsOnline](FR-UO-Topic-client-connection#uo-isonline) · [UO.ConnectedTime](FR-UO-Topic-client-connection#uo-connectedtime) · [UO.DisconnectedTime](FR-UO-Topic-client-connection#uo-disconnectedtime) · [UO.GetPing](FR-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](FR-UO-Topic-client-connection#uo-checklag) · [UO.GameServerIPString](FR-UO-Topic-client-connection#uo-gameserveripstring) · [UO.ShardName](FR-UO-Topic-client-connection#uo-shardname) · [UO.ShardPath](FR-UO-Topic-client-connection#uo-shardpath) · [UO.GetCharsListForShard](FR-UO-Topic-client-connection#uo-getcharslistforshard) · [UO.Resend](FR-UO-Topic-client-connection#uo-resend) · [UO.CloseUO](FR-UO-Topic-client-connection#uo-closeuo)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Connected

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-client-connection#uo-connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-client-connection#uo-gameserveripstring)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

## Référence complète des commandes

---

<a name="uo-checklag"></a>
## UO.CheckLag

[Українська](UO-Topic-client-connection#uo-checklag) · [Русский](RU-UO-Topic-client-connection#uo-checklag) · [English](EN-UO-Topic-client-connection#uo-checklag) · [Deutsch](DE-UO-Topic-client-connection#uo-checklag) · [Français](FR-UO-Topic-client-connection#uo-checklag) · [Italiano](IT-UO-Topic-client-connection#uo-checklag) · [Español](ES-UO-Topic-client-connection#uo-checklag) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-checklag) · [日本語](JA-UO-Topic-client-connection#uo-checklag) · [한국어](KO-UO-Topic-client-connection#uo-checklag)

<a name="uo-checklag-signatures-c"></a>
### Signatures C#

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Vérifie si une nouvelle réponse du serveur de jeu a été reçue dans le délai imparti. Pratique avant de poursuivre le script après un délai réseau.

<a name="uo-checklag-paramètres"></a>
### Paramètres

- `timeout` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.
- `timeoutMS` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.
- `retries` - tentatives - nombre TOTAL de tentatives, pas le nombre de répétitions supplémentaires. Se convertit en int et est limité de bas en haut à un. Par exemple, (250, 3) - jusqu'à trois tentatives à 250 ms ; une réponse réussie termine la vérification plus tôt.

<a name="uo-checklag-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - nouvelle réponse reçue ; 0 (condition non remplie) - la demande est impossible ou le délai est expiré. Single parameter registration object? actually returns this int. Il ne s'agit pas de la valeur du ping ni du nombre de tentatives.

<a name="uo-checklag-comportement"></a>
### Comportement

- CheckLag() fait une tentative, en attendant jusqu'à 10000 ms. CheckLag(timeoutMS) - une tentative avec l'attente spécifiée. CheckLag(timeout, retries) répète la vérification jusqu'à ce que le succès ou le nombre total de tentatives soit épuisé.
- L'attente retarde le script d'appel plutôt que de confirmer l'action du jeu. La commande ne se reconnecte pas et ne modifie pas les paramètres réseau. Le serveur peut ne pas répondre à l'écho : un échec en soi ne prouve pas que la connexion est rompue. Le timing dépend également de la programmation des flux ; N'appelez pas une vérification active sur chaque image. L'arrêt du script interrompt l'attente.
- [UO.GetPing](FR-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](FR-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](FR-UO-Topic-client-connection#uo-isonline)

<a name="uo-checklag-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-checklag-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="uo-checklag-1-checklag---1---script-direct"></a>
#### 1. CheckLag - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Un formulaire sans paramètres peut attendre jusqu'à 10 secondes. true signifie une nouvelle réponse d'écho. Le masquage est appelé par une commande distincte et peut être remplacé par les mécanismes du jeu.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-2-checklag--2--fonction-de-script"></a>
#### 2. CheckLag — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- 250 — attente d'une tentative, 3 — nombre total de tentatives. En cas de succès, aucune autre tentative n'est effectuée ; avec 0 le script ne continue pas. Il ne s'agit pas d'une mesure de ping 250 ms ou de trois répétitions supplémentaires.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-3-checklag---3---classe-de-scénario"></a>
#### 3. CheckLag - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- CanContinue(timeoutMs, tentatives) vérifie d'abord UO.IsOnline, puis la dernière réponse. false et 0 sont équivalents pour ce prédicat. Les tentatives 500 ms et 2 sont spécifiées séparément ; La fonction ne déclenche pas de reconnexion automatique.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-checklag-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](FR-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](FR-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**Paramètres:** `timeoutMS` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](FR-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**Paramètres:** `timeout` (Any), `retries` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](FR-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](FR-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeuo"></a>
## UO.CloseUO

[Українська](UO-Topic-client-connection#uo-closeuo) · [Русский](RU-UO-Topic-client-connection#uo-closeuo) · [English](EN-UO-Topic-client-connection#uo-closeuo) · [Deutsch](DE-UO-Topic-client-connection#uo-closeuo) · [Français](FR-UO-Topic-client-connection#uo-closeuo) · [Italiano](IT-UO-Topic-client-connection#uo-closeuo) · [Español](ES-UO-Topic-client-connection#uo-closeuo) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-closeuo) · [日本語](JA-UO-Topic-client-connection#uo-closeuo) · [한국어](KO-UO-Topic-client-connection#uo-closeuo)

<a name="uo-closeuo-signatures-c"></a>
### Signatures C#

```csharp
void UO.CloseUO();
```

Demande à l’application client actuelle de quitter via Client.Game.Exit.

<a name="uo-closeuo-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-closeuo-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-closeuo-comportement"></a>
### Comportement

- CloseUO est envoyé vers le même pont.CloseHandle. La sortie est exécutée sur le thread de jeu ; si Client.Game est manquant, il n'y a aucune action. La commande n'est pas un arrêt d'un Gump séparé.

<a name="uo-closeuo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-closeuo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="uo-closeuo-1-terminer-le-client---script-direct"></a>
#### 1. Terminer le client - Script direct

**Paramètres et déroulement de l’exécution :**

- L'appel demande la résiliation de l'application client.

```csharp
UO.CloseUO();
```

<a name="uo-closeuo-2-condition-de-terminaison-explicite---fonction-de-script"></a>
#### 2. Condition de terminaison explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'exemple montre une condition contrôlée ; la valeur 0 maintient le client ouvert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeuo-3-procédure-dachèvement---classe-de-script"></a>
#### 3. Procédure d'achèvement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un assistant entièrement déclaré permet une activation explicite de la sortie.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeuo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](FR-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connect"></a>
## UO.Connect

[Українська](UO-Topic-client-connection#uo-connect) · [Русский](RU-UO-Topic-client-connection#uo-connect) · [English](EN-UO-Topic-client-connection#uo-connect) · [Deutsch](DE-UO-Topic-client-connection#uo-connect) · [Français](FR-UO-Topic-client-connection#uo-connect) · [Italiano](IT-UO-Topic-client-connection#uo-connect) · [Español](ES-UO-Topic-client-connection#uo-connect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connect) · [日本語](JA-UO-Topic-client-connection#uo-connect) · [한국어](KO-UO-Topic-client-connection#uo-connect)

<a name="uo-connect-signatures-c"></a>
### Signatures C#

```csharp
void UO.Connect();
```

Demande la connexion ou la reconnexion de la session client en cours.

<a name="uo-connect-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-connect-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-connect-comportement"></a>
### Comportement

- Dans une session manager, appelle SessionControl.RequestConnect. Dans le client autonome, la connexion active/préparée reste inchangée.
- Car GameScene prévoit une reconnexion enregistrée afin de ne pas changer de scène lors de sa Mise à jour. Dans LoginScene utilise le compte actuel et le mot de passe enregistré, active la reconnexion et appelle Connect avec le fragment/caractère mémorisé même lorsque la reconnexion automatique est désactivée.
- L'équipe n'attend pas d'entrer dans le monde. Vérifiez UO.Connected après une attente séparée si d'autres actions nécessitent une connexion.

<a name="uo-connect-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-connect-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

<a name="uo-connect-1-connecter---script-direct"></a>
#### 1. Connecter - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel initie uniquement une connexion.

```csharp
UO.Connect();
```

<a name="uo-connect-2-se-connecter-en-labsence-de-connexion---fonction-de-script"></a>
#### 2. Se connecter en l'absence de connexion - fonction de script

**Paramètres et déroulement de l’exécution :**

- La vérification peut éviter une nouvelle demande.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connect-3-vérifier-létat-plus-tard---classe-de-script"></a>
#### 3. Vérifier l'état plus tard - Classe de script

**Paramètres et déroulement de l’exécution :**

- Attendre 1000 ms ne garantit pas l'entrée ; la sortie affiche le drapeau actuel réel.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connect-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-connect-uoconnect--uoconnect"></a>
#### `UO.Connect()` — `UO.Connect()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](FR-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connected"></a>
## UO.Connected

[Українська](UO-Topic-client-connection#uo-connected) · [Русский](RU-UO-Topic-client-connection#uo-connected) · [English](EN-UO-Topic-client-connection#uo-connected) · [Deutsch](DE-UO-Topic-client-connection#uo-connected) · [Français](FR-UO-Topic-client-connection#uo-connected) · [Italiano](IT-UO-Topic-client-connection#uo-connected) · [Español](ES-UO-Topic-client-connection#uo-connected) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connected) · [日本語](JA-UO-Topic-client-connection#uo-connected) · [한국어](KO-UO-Topic-client-connection#uo-connected)

<a name="uo-connected-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.Connected();
```

Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.

<a name="uo-connected-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-connected-valeur-de-retour"></a>
### Valeur de retour

int. 1 - il y a un joueur, une carte chargée et une prise de jeu active en même temps ; sinon 0. Une fenêtre client ouverte, une liste de caractères ou une connexion TCP lors de la phase de connexion ne signifie pas 1. Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-connected-comportement"></a>
### Comportement

- Il n'y a pas de paramètres : serial, type, nom du personnage et IP ne peuvent pas être transférés. UO.Online(), UO.Connected() et UO.IsOnline() vérifient la même chose. Il s'agit de l'état du propriétaire de session donné, et non d'un autre profil de gestionnaire.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

<a name="uo-connected-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-connected-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connected-1-nexécutez-pas-la-compétence-de-jeu-hors-ligne---script-direct"></a>
#### 1. N'exécutez pas la compétence de jeu hors ligne - script direct

**Paramètres et déroulement de l’exécution :**

- false est équivalent à 0. return termine Main à UseSkill. Le masquage est le seul paramètre de UseSkill, le nom de la compétence. Avec 1 le script demande uniquement d'utiliser la compétence ; le résultat dépend de l'état du personnage et du serveur.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-2-demander-une-connexion-en-labsence-de-connexion---fonction-script"></a>
#### 2. Demander une connexion en l'absence de connexion - fonction script

**Paramètres et déroulement de l’exécution :**

- La comparaison avec 0 vérifie la connexion actuelle, pas le paramètre de reconnexion automatique. Connect sans arguments utilise les paramètres enregistrés et n'attend pas la fin de la connexion. La répétition d'une commande lors d'une connexion déjà démarrée ne doit pas créer de deuxième session.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-3-attendez-que-le-monde-soit-prêt-avec-une-limite-de-temps---classe-de-scénario"></a>
#### 3. Attendez que le monde soit prêt avec une limite de temps - classe de scénario

**Paramètres et déroulement de l’exécution :**

- WaitForWorld(timeoutMs) est une fonction définie par l'utilisateur entièrement affichée, pas une commande intégrée. 5000 — budget en ms, UO.Wait(50) — intervalle de contrôle. Une valeur négative donne false ; 0 ne permet qu'un monde tout fait. Timer mesure les secondes, donc la différence est multipliée par 1000. La pause automatique doit être désactivée à l'avance, sinon Main quitte. La fonction n'appelle pas Connect et n'annule pas l'entrée démarrée à l'expiration du délai.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connected-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-connected-uoconnected--uoconnected"></a>
#### `UO.Connected()` — `UO.Connected()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](FR-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connectedtime"></a>
## UO.ConnectedTime

[Українська](UO-Topic-client-connection#uo-connectedtime) · [Русский](RU-UO-Topic-client-connection#uo-connectedtime) · [English](EN-UO-Topic-client-connection#uo-connectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-connectedtime) · [Français](FR-UO-Topic-client-connection#uo-connectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-connectedtime) · [Español](ES-UO-Topic-client-connection#uo-connectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connectedtime) · [日本語](JA-UO-Topic-client-connection#uo-connectedtime) · [한국어](KO-UO-Topic-client-connection#uo-connectedtime)

<a name="uo-connectedtime-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ConnectedTime();
```

Renvoie le tampon du calendrier de la dernière entrée réussie du personnage dans le monde. Vous aide à comprendre si la connexion a changé pendant l'attente ou la pause avant de continuer la même tâche.

<a name="uo-connectedtime-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-connectedtime-valeur-de-retour"></a>
### Valeur de retour

double : nombre de jours de 1899-12-30, partie fractionnaire - heure de la journée (OLE Date d'automatisation). 0 signifie que ce propriétaire de session n'est pas encore entré dans le monde. Après la déconnexion, la dernière marque d'entrée est conservée. Ce n'est pas bool ou la durée en secondes.

<a name="uo-connectedtime-comportement"></a>
### Comportement

- Il n'y a pas d'arguments. L'historique est commun aux scripts d'un même propriétaire de session : démarrage tardif, pause et fermeture IDE ne modifient pas les marques. Un nouveau processus de session commence une nouvelle histoire ; ce n'est pas un journal de toutes les connexions.
- Une tentative de connexion échouée sans que le personnage n'apparaisse dans le monde n'est pas considérée comme une connexion réussie. Les contrôles hors ligne répétés ne modifient pas l'heure d'arrêt. Pour l'état actuel, utilisez UO.Connected() plutôt qu'une date non nulle.
- Les horloges sont extraites de l'horloge locale de l'ordinateur. La différence multipliée par 86400 donne les secondes calendaires ; Changer l’horloge/le fuseau horaire peut fausser les résultats. Pour les délais d'attente, utilisez Timer() monotone. Les appels individuels ne forment pas un instantané atomique ; la même marque n'est pas une connexion ID unique.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

<a name="uo-connectedtime-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-connectedtime-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connectedtime-1-demandez-la-toute-première-entrée---script-direct"></a>
#### 1. Demandez la toute première entrée - script direct

**Paramètres et déroulement de l’exécution :**

- 0 vérifie l'absence d'entrées dans ce processus particulier. Connect utilise le profil enregistré et demande uniquement une connexion. Cet exemple ne restaure pas intentionnellement une connexion déjà terminée.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-2-réinitialiser-la-cible-attendue-après-une-nouvelle-connexion---fonction-de-script"></a>
#### 2. Réinitialiser la cible attendue après une nouvelle connexion - fonction de script

**Paramètres et déroulement de l’exécution :**

- 30.0 — suivi du budget en quelques secondes Timer ; 250 — intervalle UO.Wait en ms. Après avoir modifié la marque d'entrée, CancelWaitTarget efface la cible différée précédente. S'il n'y a pas de nouvelle entrée, la boucle se termine sans cette action.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-3-tester-la-connexion-avant-de-continuer---classe-de-script"></a>
#### 3. Tester la connexion avant de continuer - Classe de script

**Paramètres et déroulement de l’exécution :**

- SameConnection(connexion) renvoie bool. Nous sauvegardons la marque, attendons 500 ms, puis interdisons la poursuite s'il n'y a pas de connexion ou si l'entrée change. Il s'agit d'un nouveau test et non d'une garantie de disponibilité future du serveur.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connectedtime-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](FR-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnect"></a>
## UO.Disconnect

[Українська](UO-Topic-client-connection#uo-disconnect) · [Русский](RU-UO-Topic-client-connection#uo-disconnect) · [English](EN-UO-Topic-client-connection#uo-disconnect) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnect) · [Français](FR-UO-Topic-client-connection#uo-disconnect) · [Italiano](IT-UO-Topic-client-connection#uo-disconnect) · [Español](ES-UO-Topic-client-connection#uo-disconnect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnect) · [日本語](JA-UO-Topic-client-connection#uo-disconnect) · [한국어](KO-UO-Topic-client-connection#uo-disconnect)

<a name="uo-disconnect-signatures-c"></a>
### Signatures C#

```csharp
void UO.Disconnect();
```

Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.

<a name="uo-disconnect-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-disconnect-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-disconnect-comportement"></a>
### Comportement

- Si la reconnexion automatique est désactivée, BeginScriptControlledDisconnect enregistre le travailleur qui effectue l'appel pour plus tard UO.Connect. La session gestionnaire reçoit RequestDisconnect.
- Le client autonome appelle Socket.Disconnect et PrepareForReconnect. Lorsque la reconnexion globale est activée, elle planifie explicitement la transition de scène enregistrée. Dans LoginScene efface la fenêtre contextuelle et renvoie Main.
- Le retour de void ne rapporte pas le résultat de la reconnexion. L'état de la connexion est lu séparément ; Les paramètres de reconnexion automatique peuvent lancer une nouvelle connexion.

<a name="uo-disconnect-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-disconnect-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

<a name="uo-disconnect-1-déconnecter-la-session---script-direct"></a>
#### 1. Déconnecter la session - script direct

**Paramètres et déroulement de l’exécution :**

- La commande annule à la fois le transport actif et installé.

```csharp
UO.Disconnect();
```

<a name="uo-disconnect-2-reconnexion-explicite---fonction-de-script"></a>
#### 2. Reconnexion explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Avec AR désactivé, le travailleur appelant peut atteindre Connect lui-même.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-disconnect-3-désactiver-la-session-connectée-uniquement---classe-de-script"></a>
#### 3. Désactiver la session connectée uniquement - classe de script

**Paramètres et déroulement de l’exécution :**

- La condition utilise un indicateur local pour la session en cours.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnect-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-disconnect-uodisconnect--uodisconnect"></a>
#### `UO.Disconnect()` — `UO.Disconnect()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](FR-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnectedtime"></a>
## UO.DisconnectedTime

[Українська](UO-Topic-client-connection#uo-disconnectedtime) · [Русский](RU-UO-Topic-client-connection#uo-disconnectedtime) · [English](EN-UO-Topic-client-connection#uo-disconnectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnectedtime) · [Français](FR-UO-Topic-client-connection#uo-disconnectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-disconnectedtime) · [Español](ES-UO-Topic-client-connection#uo-disconnectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime) · [日本語](JA-UO-Topic-client-connection#uo-disconnectedtime) · [한국어](KO-UO-Topic-client-connection#uo-disconnectedtime)

<a name="uo-disconnectedtime-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.DisconnectedTime();
```

Renvoie le tampon du calendrier de la dernière fois que la connexion au jeu a été perdue. Il est nécessaire pour diagnostiquer une rupture et estimer la durée d'une connexion terminée, et non pour déterminer le nombre de tentatives de connexion.

<a name="uo-disconnectedtime-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-disconnectedtime-valeur-de-retour"></a>
### Valeur de retour

double : nombre de jours de 1899-12-30 avec partie fractionnaire de jour. Après la pause - le moment où le client a remarqué la panne ; avant la première pause est le moment où le propriétaire de la session a été créé. Ce n'est pas un indicateur hors ligne ni des millisecondes.

<a name="uo-disconnectedtime-comportement"></a>
### Comportement

- Il n'y a pas d'arguments. L'historique est commun aux scripts d'un même propriétaire de session : démarrage tardif, pause et fermeture IDE ne modifient pas les marques. Un nouveau processus de session commence une nouvelle histoire ; ce n'est pas un journal de toutes les connexions.
- Une tentative de connexion échouée sans que le personnage n'apparaisse dans le monde n'est pas considérée comme une connexion réussie. Les contrôles hors ligne répétés ne modifient pas l'heure d'arrêt. Pour l'état actuel, utilisez UO.Connected() plutôt qu'une date non nulle.
- Les horloges sont extraites de l'horloge locale de l'ordinateur. La différence multipliée par 86400 donne les secondes calendaires ; Changer l’horloge/le fuseau horaire peut fausser les résultats. Pour les délais d'attente, utilisez Timer() monotone. Les appels individuels ne forment pas un instantané atomique ; la même marque n'est pas une connexion ID unique.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

<a name="uo-disconnectedtime-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-disconnectedtime-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-disconnectedtime-1-estimer-la-durée-dune-connexion-terminée---script-direct"></a>
#### 1. Estimer la durée d'une connexion terminée - script direct

**Paramètres et déroulement de l’exécution :**

- CompletedConnectionSeconds() renvoie les secondes ou -1 s'il n'y a pas de connexion terminée ou si l'entrée a changé entre les lectures. 86400 — secondes dans une journée. Seul le dernier couple entrée/rupture est recalculé ; La fonction ne résume pas l'historique de toutes les sessions.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-2-demander-une-connexion-après-une-courte-attente-hors-ligne---fonction-de-script"></a>
#### 2. Demander une connexion après une courte attente hors ligne - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lorsque la pause automatique est activée, ce contrôleur se ferme immédiatement ; Pour travailler hors ligne, il doit être éteint au préalable. Après UO.Wait(1000) hors ligne et la marque de rupture précédente sont à nouveau vérifiées. Connect ne garantit pas le succès et ne remplace pas le paramètre de reconnexion automatique.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-3-notez-la-pause-entre-les-vérifications---classe-de-script"></a>
#### 3. Notez la pause entre les vérifications - classe de script

**Paramètres et déroulement de l’exécution :**

- La comparaison avec previousLoss remarque une pause même après la rentrée. 30 secondes limitent la surveillance pendant l'exécution du script, WaitAsync(250) libère le thread entre les vérifications. Plusieurs interruptions peuvent être combinées en une seule notification.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnectedtime-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-disconnectedtime-uodisconnectedtime--uodisconnectedtime"></a>
#### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](FR-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gameserveripstring"></a>
## UO.GameServerIPString

[Українська](UO-Topic-client-connection#uo-gameserveripstring) · [Русский](RU-UO-Topic-client-connection#uo-gameserveripstring) · [English](EN-UO-Topic-client-connection#uo-gameserveripstring) · [Deutsch](DE-UO-Topic-client-connection#uo-gameserveripstring) · [Français](FR-UO-Topic-client-connection#uo-gameserveripstring) · [Italiano](IT-UO-Topic-client-connection#uo-gameserveripstring) · [Español](ES-UO-Topic-client-connection#uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring) · [日本語](JA-UO-Topic-client-connection#uo-gameserveripstring) · [한국어](KO-UO-Topic-client-connection#uo-gameserveripstring)

<a name="uo-gameserveripstring-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GameServerIPString();
```

Lit l'adresse du serveur configurée à partir des paramètres globaux du client.

<a name="uo-gameserveripstring-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-gameserveripstring-valeur-de-retour"></a>
### Valeur de retour

string — Settings.GlobalSettings.IP ou une chaîne vide s'il n'y a pas de valeur.

<a name="uo-gameserveripstring-comportement"></a>
### Comportement

- GameServerAddress dans le pont actuel lit le paramètre global IP. Il ne s'agit pas d'une requête DNS/réseau, ni d'une vérification de l'adresse réelle du homologue ; une session gestionnaire peut avoir ses propres paramètres de connexion.

<a name="uo-gameserveripstring-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gameserveripstring-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gameserveripstring-1-lire-ladresse---script-direct"></a>
#### 1. Lire l'adresse - script direct

**Paramètres et déroulement de l’exécution :**

- Le paramètre global actuel IP est renvoyé.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="uo-gameserveripstring-2-rechercher-une-adresse-vide---fonction-de-script"></a>
#### 2. Rechercher une adresse vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Une valeur vide indique aucune configuration et non une défaillance réseau mesurée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gameserveripstring-3-enregistrer-un-instantané---classe-de-script"></a>
#### 3. Enregistrer un instantané - Classe de script

**Paramètres et déroulement de l’exécution :**

- La variable stocke la chaîne obtenue par le premier appel.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gameserveripstring-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](FR-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcharslistforshard"></a>
## UO.GetCharsListForShard

[Українська](UO-Topic-client-connection#uo-getcharslistforshard) · [Русский](RU-UO-Topic-client-connection#uo-getcharslistforshard) · [English](EN-UO-Topic-client-connection#uo-getcharslistforshard) · [Deutsch](DE-UO-Topic-client-connection#uo-getcharslistforshard) · [Français](FR-UO-Topic-client-connection#uo-getcharslistforshard) · [Italiano](IT-UO-Topic-client-connection#uo-getcharslistforshard) · [Español](ES-UO-Topic-client-connection#uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getcharslistforshard) · [日本語](JA-UO-Topic-client-connection#uo-getcharslistforshard) · [한국어](KO-UO-Topic-client-connection#uo-getcharslistforshard)

<a name="uo-getcharslistforshard-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetCharsListForShard();
```

Renvoie les noms de caractères de la partition actuelle connus du client.

<a name="uo-getcharslistforshard-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getcharslistforshard-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes. Il n'y a aucun nom connu et le caractère actuel est un tableau vide.

<a name="uo-getcharslistforshard-comportement"></a>
### Comportement

- La session du gestionnaire lit SessionControl.Characters. En mode autonome, LastCharacterManager est utilisé en premier pour le compte/serveur ; si la liste est vide, lisez LoginScene. Caractères sans noms vides ; alors le Player.Name actuel est utilisé comme seul élément.
- Ce sont des noms localement connus ; la commande ne demande pas une liste complète au serveur et ne garantit pas la fraîcheur du cache.

<a name="uo-getcharslistforshard-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getcharslistforshard-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcharslistforshard-1-imprimer-les-noms---script-direct"></a>
#### 1. Imprimer les noms - script direct

**Paramètres et déroulement de l’exécution :**

- La boucle fonctionne sur un véritable tableau de noms connus.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcharslistforshard-2-prénom-connu--fonction-de-script"></a>
#### 2. Prénom connu – Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'index 0 n'est utilisé que pour un tableau non vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcharslistforshard-3-nombre-de-noms---classe-de-script"></a>
#### 3. Nombre de noms - classe de script

**Paramètres et déroulement de l’exécution :**

- La taille de la liste n'indique pas le nombre d'emplacements de compte sur le serveur.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcharslistforshard-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](FR-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getping"></a>
## UO.GetPing

[Українська](UO-Topic-client-connection#uo-getping) · [Русский](RU-UO-Topic-client-connection#uo-getping) · [English](EN-UO-Topic-client-connection#uo-getping) · [Deutsch](DE-UO-Topic-client-connection#uo-getping) · [Français](FR-UO-Topic-client-connection#uo-getping) · [Italiano](IT-UO-Topic-client-connection#uo-getping) · [Español](ES-UO-Topic-client-connection#uo-getping) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getping) · [日本語](JA-UO-Topic-client-connection#uo-getping) · [한국어](KO-UO-Topic-client-connection#uo-getping)

<a name="uo-getping-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Lit le délai de réponse du serveur de jeu. Sans argument, utilise la dernière dimension ; avec un délai d'attente demande une nouvelle réponse.

<a name="uo-getping-paramètres"></a>
### Paramètres

- `timeout` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.

<a name="uo-getping-valeur-de-retour"></a>
### Valeur de retour

int, millisecondes. Valeur >= 0 – mesure ; Les ms 0 sont également acceptables. -1 - pas de mesure : pour un formulaire argumenté, la demande n'a pas été complétée ou la réponse n'a pas été reçue à temps. Ce n'est PAS bool ; 0 ne peut pas être considéré comme un échec et -1 comme une réussite.

<a name="uo-getping-comportement"></a>
### Comportement

- GetPing() n'envoie rien et lit immédiatement le dernier ServerPing. L'ancienne valeur en elle-même ne prouve pas que la connexion fonctionne désormais. Il s'agit de la dernière mesure d'écho du serveur, pas du ping de l'indicateur TCP lissé/sauvegardé et non du ping ICMP (hôte). GetPing(timeout) attend une nouvelle réponse puis lit la dernière mesure du serveur.
- L'attente retarde le script d'appel plutôt que de confirmer l'action du jeu. La commande ne se reconnecte pas et ne modifie pas les paramètres réseau. Le serveur peut ne pas répondre à l'écho : un échec en soi ne prouve pas que la connexion est rompue. Le timing dépend également de la programmation des flux ; N'appelez pas une vérification active sur chaque image. L'arrêt du script interrompt l'attente.
- [UO.GetPing](FR-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](FR-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](FR-UO-Topic-client-connection#uo-isonline)

<a name="uo-getping-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getping-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="uo-getping-1-getping---1---script-direct"></a>
#### 1. GetPing - 1 - script direct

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

<a name="uo-getping-2-getping--2--fonction-de-script"></a>
#### 2. GetPing — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- 1000 — attente maximale d'une nouvelle réponse en millisecondes. A -1 la procédure se termine. Si la mesure réussit, le masquage est demandé ; une réponse d'écho ne prouve pas une utilisation réussie de la compétence.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-getping-3-getping---3---classe-de-scénario"></a>
#### 3. GetPing - 3 - classe de scénario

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getping-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](FR-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](FR-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Paramètres:** `timeout` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](FR-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](FR-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isonline"></a>
## UO.IsOnline

[Українська](UO-Topic-client-connection#uo-isonline) · [Русский](RU-UO-Topic-client-connection#uo-isonline) · [English](EN-UO-Topic-client-connection#uo-isonline) · [Deutsch](DE-UO-Topic-client-connection#uo-isonline) · [Français](FR-UO-Topic-client-connection#uo-isonline) · [Italiano](IT-UO-Topic-client-connection#uo-isonline) · [Español](ES-UO-Topic-client-connection#uo-isonline) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-isonline) · [日本語](JA-UO-Topic-client-connection#uo-isonline) · [한국어](KO-UO-Topic-client-connection#uo-isonline)

<a name="uo-isonline-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsOnline();
```

Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.

<a name="uo-isonline-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-isonline-valeur-de-retour"></a>
### Valeur de retour

int. 1 - il y a un joueur, une carte chargée et une prise de jeu active en même temps ; sinon 0. Une fenêtre client ouverte, une liste de caractères ou une connexion TCP lors de la phase de connexion ne signifie pas 1. Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-isonline-comportement"></a>
### Comportement

- Il n'y a pas de paramètres : serial, type, nom du personnage et IP ne peuvent pas être transférés. UO.Online(), UO.Connected() et UO.IsOnline() vérifient la même chose. Il s'agit de l'état du propriétaire de session donné, et non d'un autre profil de gestionnaire.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

<a name="uo-isonline-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isonline-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="uo-isonline-1-nexécutez-pas-la-compétence-de-jeu-hors-ligne---script-direct"></a>
#### 1. N'exécutez pas la compétence de jeu hors ligne - script direct

**Paramètres et déroulement de l’exécution :**

- false est équivalent à 0. return termine Main à UseSkill. Le masquage est le seul paramètre de UseSkill, le nom de la compétence. Avec 1 le script demande uniquement d'utiliser la compétence ; le résultat dépend de l'état du personnage et du serveur.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-2-demander-une-connexion-en-labsence-de-connexion---fonction-script"></a>
#### 2. Demander une connexion en l'absence de connexion - fonction script

**Paramètres et déroulement de l’exécution :**

- La comparaison avec 0 vérifie la connexion actuelle, pas le paramètre de reconnexion automatique. Connect sans arguments utilise les paramètres enregistrés et n'attend pas la fin de la connexion. La répétition d'une commande lors d'une connexion déjà démarrée ne doit pas créer de deuxième session.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-3-attendez-que-le-monde-soit-prêt-avec-une-limite-de-temps---classe-de-scénario"></a>
#### 3. Attendez que le monde soit prêt avec une limite de temps - classe de scénario

**Paramètres et déroulement de l’exécution :**

- WaitForWorld(timeoutMs) est une fonction définie par l'utilisateur entièrement affichée, pas une commande intégrée. 5000 — budget en ms, UO.Wait(50) — intervalle de contrôle. Une valeur négative donne false ; 0 ne permet qu'un monde tout fait. Timer mesure les secondes, donc la différence est multipliée par 1000. La pause automatique doit être désactivée à l'avance, sinon Main quitte. La fonction n'appelle pas Connect et n'annule pas l'entrée démarrée à l'expiration du délai.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isonline-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](FR-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](FR-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-online"></a>
## UO.Online

[Українська](UO-Topic-client-connection#uo-online) · [Русский](RU-UO-Topic-client-connection#uo-online) · [English](EN-UO-Topic-client-connection#uo-online) · [Deutsch](DE-UO-Topic-client-connection#uo-online) · [Français](FR-UO-Topic-client-connection#uo-online) · [Italiano](IT-UO-Topic-client-connection#uo-online) · [Español](ES-UO-Topic-client-connection#uo-online) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-online) · [日本語](JA-UO-Topic-client-connection#uo-online) · [한국어](KO-UO-Topic-client-connection#uo-online)

<a name="uo-online-signatures-c"></a>
### Signatures C#

```csharp
int UO.Online();
```

Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.

<a name="uo-online-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-online-valeur-de-retour"></a>
### Valeur de retour

int. 1 - il y a un joueur, une carte chargée et une prise de jeu active en même temps ; sinon 0. Une fenêtre client ouverte, une liste de caractères ou une connexion TCP lors de la phase de connexion ne signifie pas 1. Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-online-comportement"></a>
### Comportement

- Il n'y a pas de paramètres : serial, type, nom du personnage et IP ne peuvent pas être transférés. UO.Online(), UO.Connected() et UO.IsOnline() vérifient la même chose. Il s'agit de l'état du propriétaire de session donné, et non d'un autre profil de gestionnaire.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

<a name="uo-online-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-online-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="uo-online-1-nexécutez-pas-la-compétence-de-jeu-hors-ligne---script-direct"></a>
#### 1. N'exécutez pas la compétence de jeu hors ligne - script direct

**Paramètres et déroulement de l’exécution :**

- false est équivalent à 0. return termine Main à UseSkill. Le masquage est le seul paramètre de UseSkill, le nom de la compétence. Avec 1 le script demande uniquement d'utiliser la compétence ; le résultat dépend de l'état du personnage et du serveur.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-2-demander-une-connexion-en-labsence-de-connexion---fonction-script"></a>
#### 2. Demander une connexion en l'absence de connexion - fonction script

**Paramètres et déroulement de l’exécution :**

- La comparaison avec 0 vérifie la connexion actuelle, pas le paramètre de reconnexion automatique. Connect sans arguments utilise les paramètres enregistrés et n'attend pas la fin de la connexion. La répétition d'une commande lors d'une connexion déjà démarrée ne doit pas créer de deuxième session.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-3-attendez-que-le-monde-soit-prêt-avec-une-limite-de-temps---classe-de-scénario"></a>
#### 3. Attendez que le monde soit prêt avec une limite de temps - classe de scénario

**Paramètres et déroulement de l’exécution :**

- WaitForWorld(timeoutMs) est une fonction définie par l'utilisateur entièrement affichée, pas une commande intégrée. 5000 — budget en ms, UO.Wait(50) — intervalle de contrôle. Une valeur négative donne false ; 0 ne permet qu'un monde tout fait. Timer mesure les secondes, donc la différence est multipliée par 1000. La pause automatique doit être désactivée à l'avance, sinon Main quitte. La fonction n'appelle pas Connect et n'annule pas l'entrée démarrée à l'expiration du délai.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-online-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](Runtime-Helpers-C.md#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](FR-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resend"></a>
## UO.Resend

[Українська](UO-Topic-client-connection#uo-resend) · [Русский](RU-UO-Topic-client-connection#uo-resend) · [English](EN-UO-Topic-client-connection#uo-resend) · [Deutsch](DE-UO-Topic-client-connection#uo-resend) · [Français](FR-UO-Topic-client-connection#uo-resend) · [Italiano](IT-UO-Topic-client-connection#uo-resend) · [Español](ES-UO-Topic-client-connection#uo-resend) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-resend) · [日本語](JA-UO-Topic-client-connection#uo-resend) · [한국어](KO-UO-Topic-client-connection#uo-resend)

<a name="uo-resend-signatures-c"></a>
### Signatures C#

```csharp
void UO.Resend();
```

Envoie une demande pour resynchroniser le monde.

<a name="uo-resend-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-resend-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-resend-comportement"></a>
### Comportement

- Resync envoie NetClient.Socket.Send_Resync sur le fil de discussion du jeu. Il s'agit d'une demande de mise à jour, pas d'une reconnexion ou d'un accusé de réception de données.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="uo-resend-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-resend-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

<a name="uo-resend-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Envoie une demande pour resynchroniser le monde.

```csharp
UO.Resend();
```

<a name="uo-resend-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Resync envoie NetClient.Socket.Send_Resync sur le fil de discussion du jeu. Il s'agit d'une demande de mise à jour, pas d'une reconnexion ou d'un accusé de réception de données.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-resend-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resend-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-resend-uoresend--uoresend"></a>
#### `UO.Resend()` — `UO.Resend()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](FR-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardname"></a>
## UO.ShardName

[Українська](UO-Topic-client-connection#uo-shardname) · [Русский](RU-UO-Topic-client-connection#uo-shardname) · [English](EN-UO-Topic-client-connection#uo-shardname) · [Deutsch](DE-UO-Topic-client-connection#uo-shardname) · [Français](FR-UO-Topic-client-connection#uo-shardname) · [Italiano](IT-UO-Topic-client-connection#uo-shardname) · [Español](ES-UO-Topic-client-connection#uo-shardname) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardname) · [日本語](JA-UO-Topic-client-connection#uo-shardname) · [한국어](KO-UO-Topic-client-connection#uo-shardname)

<a name="uo-shardname-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ShardName();
```

Lit le nom du fragment.

<a name="uo-shardname-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-shardname-valeur-de-retour"></a>
### Valeur de retour

string — texte du champ du pont.ShardName; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion et ce n'est pas un ID numérique.

<a name="uo-shardname-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier le profil ou la sélection du serveur.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-shardname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-shardname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardname-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le nom du fragment.

```csharp
var value = UO.ShardName();
UO.Print(value);
```

<a name="uo-shardname-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier le profil ou la sélection du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardname-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.ShardName();
        UO.Wait(500);
        var after = UO.ShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-shardname-uoshardname--uoshardname"></a>
#### `UO.ShardName()` — `UO.ShardName()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-9ecd8c4659ef2bff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](FR-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardpath"></a>
## UO.ShardPath

[Українська](UO-Topic-client-connection#uo-shardpath) · [Русский](RU-UO-Topic-client-connection#uo-shardpath) · [English](EN-UO-Topic-client-connection#uo-shardpath) · [Deutsch](DE-UO-Topic-client-connection#uo-shardpath) · [Français](FR-UO-Topic-client-connection#uo-shardpath) · [Italiano](IT-UO-Topic-client-connection#uo-shardpath) · [Español](ES-UO-Topic-client-connection#uo-shardpath) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardpath) · [日本語](JA-UO-Topic-client-connection#uo-shardpath) · [한국어](KO-UO-Topic-client-connection#uo-shardpath)

<a name="uo-shardpath-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ShardPath();
```

Lit le chemin du profil actuel.

<a name="uo-shardpath-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-shardpath-valeur-de-retour"></a>
### Valeur de retour

string — texte du champ du pont.CurrentProfilePath; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion et ce n'est pas un ID numérique.

<a name="uo-shardpath-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility renvoie bridge.CurrentProfilePath sans modifier le profil ou la sélection du serveur.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-shardpath-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-shardpath-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ShardPath();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardpath-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le chemin du profil actuel.

```csharp
var value = UO.ShardPath();
UO.Print(value);
```

<a name="uo-shardpath-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility renvoie bridge.CurrentProfilePath sans modifier le profil ou la sélection du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardPath();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardpath-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.ShardPath();
        UO.Wait(500);
        var after = UO.ShardPath();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardpath-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-shardpath-uoshardpath--uoshardpath"></a>
#### `UO.ShardPath()` — `UO.ShardPath()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-c573b56e1240b078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](FR-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
