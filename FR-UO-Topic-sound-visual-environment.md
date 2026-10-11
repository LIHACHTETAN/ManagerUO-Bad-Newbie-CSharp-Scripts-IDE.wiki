[Українська](UO-Topic-sound-visual-environment) · [Русский](RU-UO-Topic-sound-visual-environment) · [English](EN-UO-Topic-sound-visual-environment) · [Deutsch](DE-UO-Topic-sound-visual-environment) · [Français](FR-UO-Topic-sound-visual-environment) · [Italiano](IT-UO-Topic-sound-visual-environment) · [Español](ES-UO-Topic-sound-visual-environment) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment) · [日本語](JA-UO-Topic-sound-visual-environment) · [한국어](KO-UO-Topic-sound-visual-environment)

# Sound et environnement visuel

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Sons, éclairage, effets de saison et météo client.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Sound | [UO.Sound](FR-UO-Topic-sound-visual-environment#uo-sound) |
| PlayWav | [UO.PlayWav](FR-UO-Topic-sound-visual-environment#uo-playwav) |
| Light | [UO.Light](FR-UO-Topic-sound-visual-environment#uo-light) |
| Season | [UO.SetSeason](FR-UO-Topic-sound-visual-environment#uo-setseason) |
| Weather Filter | [UO.FilterWeather](FR-UO-Topic-sound-visual-environment#uo-filterweather) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Environnement

[UO.Sound](FR-UO-Topic-sound-visual-environment#uo-sound) · [UO.PlayWav](FR-UO-Topic-sound-visual-environment#uo-playwav) · [UO.Alarm](FR-UO-Topic-sound-visual-environment#uo-alarm) · [UO.Light](FR-UO-Topic-sound-visual-environment#uo-light) · [UO.SetSeason](FR-UO-Topic-sound-visual-environment#uo-setseason) · [UO.FilterWeather](FR-UO-Topic-sound-visual-environment#uo-filterweather) · [UO.TicksAnim](FR-UO-Topic-sound-visual-environment#uo-ticksanim)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.PlayWav

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-sound-visual-environment#uo-playwav)

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### UO.Light

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-sound-visual-environment#uo-light)

```csharp
UO.Light();
```

## Référence complète des commandes

---

<a name="uo-alarm"></a>
## UO.Alarm

[Українська](UO-Topic-sound-visual-environment#uo-alarm) · [Русский](RU-UO-Topic-sound-visual-environment#uo-alarm) · [English](EN-UO-Topic-sound-visual-environment#uo-alarm) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-alarm) · [Français](FR-UO-Topic-sound-visual-environment#uo-alarm) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-alarm) · [Español](ES-UO-Topic-sound-visual-environment#uo-alarm) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm) · [日本語](JA-UO-Topic-sound-visual-environment#uo-alarm) · [한국어](KO-UO-Topic-sound-visual-environment#uo-alarm)

<a name="uo-alarm-signatures-c"></a>
### Signatures C#

```csharp
void UO.Alarm();
```

Imprime le mot Alarm dans le syslog local ClassicUO. À utiliser comme note sur l'occurrence d'une condition dans le script.

<a name="uo-alarm-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-alarm-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Exécuter sur une ligne distincte. Il ne s'agit pas de bool ou d'une confirmation que l'utilisateur a vu le message.

<a name="uo-alarm-comportement"></a>
### Comportement

- Seule la forme UO.Alarm() sans paramètres est enregistrée. Pour votre propre texte, utilisez UO.Print(text).
- La commande ne joue pas de son, ne fait pas clignoter une icône et n'active pas de fenêtre. Le message reste local : il n'est pas envoyé sur le chat du jeu.

<a name="uo-alarm-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-alarm-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="uo-alarm-1-marquer-le-journal---script-direct"></a>
#### 1. Marquer le journal - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; Le mot Alarm apparaît dans le journal système.

```csharp
UO.Alarm();
```

<a name="uo-alarm-2-avertir-lorsque-la-santé-est-faible---fonction-de-script"></a>
#### 2. Avertir lorsque la santé est faible - fonction de script

**Paramètres et déroulement de l’exécution :**

- Alarm n'a pas d'option de texte. Life renvoie le nombre HP ; Print ajoute une description claire de la raison.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alarm-3-résultat-de-la-recherche-de-marques---classe-de-script"></a>
#### 3. Résultat de la recherche de marques - Classe de script

**Paramètres et déroulement de l’exécution :**

- 0x0EED - type or, -1 - n'importe quelle couleur, backpack - sac à dos. Alarm est appelé uniquement lorsque serial est trouvé ; Ne mettez pas un tel appel en boucle sans tarder.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-filterweather"></a>
## UO.FilterWeather

[Українська](UO-Topic-sound-visual-environment#uo-filterweather) · [Русский](RU-UO-Topic-sound-visual-environment#uo-filterweather) · [English](EN-UO-Topic-sound-visual-environment#uo-filterweather) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-filterweather) · [Français](FR-UO-Topic-sound-visual-environment#uo-filterweather) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-filterweather) · [Español](ES-UO-Topic-sound-visual-environment#uo-filterweather) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather) · [日本語](JA-UO-Topic-sound-visual-environment#uo-filterweather) · [한국어](KO-UO-Topic-sound-visual-environment#uo-filterweather)

<a name="uo-filterweather-signatures-c"></a>
### Signatures C#

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

Active ou désactive le filtre météo client.

<a name="uo-filterweather-paramètres"></a>
### Paramètres

- `enabled` — Valeur facultative : sans argument, le filtre est activé ; 0 s'éteint, int non nul s'allume.

<a name="uo-filterweather-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-filterweather-comportement"></a>
### Comportement

- Écrit l'indicateur normalisé dans l'état d'exécution et le transmet au gestionnaire. Le filtre affecte le traitement du client ; les événements du serveur et les autres paramètres de journal restent séparés.

<a name="uo-filterweather-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-filterweather-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="uo-filterweather-1-activer-sans-argument---script-direct"></a>
#### 1. Activer sans argument - script direct

**Paramètres et déroulement de l’exécution :**

- Un nombre nul d’arguments signifie inclure et non lire.

```csharp
UO.FilterWeather();
```

<a name="uo-filterweather-2-désactiver---fonction-de-script"></a>
#### 2. Désactiver - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un 0 explicite désactive le filtre client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="uo-filterweather-3-allumer-puis-éteindre---classe-de-script"></a>
#### 3. Allumer puis éteindre - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le filtre s'allume et revient clairement à l'état éteint.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

---

<a name="uo-light"></a>
## UO.Light

[Українська](UO-Topic-sound-visual-environment#uo-light) · [Русский](RU-UO-Topic-sound-visual-environment#uo-light) · [English](EN-UO-Topic-sound-visual-environment#uo-light) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-light) · [Français](FR-UO-Topic-sound-visual-environment#uo-light) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-light) · [Español](ES-UO-Topic-sound-visual-environment#uo-light) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-light) · [日本語](JA-UO-Topic-sound-visual-environment#uo-light) · [한국어](KO-UO-Topic-sound-visual-environment#uo-light)

<a name="uo-light-signatures-c"></a>
### Signatures C#

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

Définit localement l’éclairage global du client.

<a name="uo-light-paramètres"></a>
### Paramètres

- `value` — Entier facultatif : 0..30, limité à cette plage. La forme sans argument utilise 0 ; Il s'agit d'une écriture, pas d'une lecture.

<a name="uo-light-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-light-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias passe Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.
- Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.

<a name="uo-light-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-light-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="uo-light-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Définit localement l’éclairage global du client.

```csharp
UO.Light();
```

<a name="uo-light-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias passe Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

<a name="uo-light-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

---

<a name="uo-playwav"></a>
## UO.PlayWav

[Українська](UO-Topic-sound-visual-environment#uo-playwav) · [Русский](RU-UO-Topic-sound-visual-environment#uo-playwav) · [English](EN-UO-Topic-sound-visual-environment#uo-playwav) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-playwav) · [Français](FR-UO-Topic-sound-visual-environment#uo-playwav) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-playwav) · [Español](ES-UO-Topic-sound-visual-environment#uo-playwav) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav) · [日本語](JA-UO-Topic-sound-visual-environment#uo-playwav) · [한국어](KO-UO-Topic-sound-visual-environment#uo-playwav)

<a name="uo-playwav-signatures-c"></a>
### Signatures C#

```csharp
int UO.PlayWav(object? arg0);
```

Lit un fichier audio local.

<a name="uo-playwav-paramètres"></a>
### Paramètres

- `file` — Chemin d'accès au fichier audio. Le chemin absolu est conservé, le chemin relatif est résolu à partir de CUOEnviroment.ExecutablePath. L'extension elle-même n'est pas vérifiée : le fichier lit SoundEffect.FromStream.
- `FileName` — Chemin d'accès au fichier audio. Le chemin absolu est conservé, le chemin relatif est résolu à partir de CUOEnviroment.ExecutablePath. L'extension elle-même n'est pas vérifiée : le fichier lit SoundEffect.FromStream.

<a name="uo-playwav-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 - sound.Play() accepté, 0 - aucun fichier, échec de lecture ou erreur détectée. Ce n'est pas la fin de la lecture.

<a name="uo-playwav-comportement"></a>
### Comportement

- Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée de _sounds et supprime/élimine les anciens lorsque la limite est atteinte.
- Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. La commande n'attend pas la fin du son et ne transfère pas le fichier vers le serveur.

<a name="uo-playwav-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-playwav-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="uo-playwav-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit un fichier audio local.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="uo-playwav-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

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

<a name="uo-playwav-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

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

---

<a name="uo-setseason"></a>
## UO.SetSeason

[Українська](UO-Topic-sound-visual-environment#uo-setseason) · [Русский](RU-UO-Topic-sound-visual-environment#uo-setseason) · [English](EN-UO-Topic-sound-visual-environment#uo-setseason) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-setseason) · [Français](FR-UO-Topic-sound-visual-environment#uo-setseason) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-setseason) · [Español](ES-UO-Topic-sound-visual-environment#uo-setseason) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason) · [日本語](JA-UO-Topic-sound-visual-environment#uo-setseason) · [한국어](KO-UO-Topic-sound-visual-environment#uo-setseason)

<a name="uo-setseason-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetSeason(object? arg0);
```

Modifie localement la saison affichée.

<a name="uo-setseason-paramètres"></a>
### Paramètres

- `season` — int : 0..4; les valeurs inférieures à 0/au-dessus de 4 sont limitées à la limite la plus proche. Le numéro correspond à l'énumération Saison du client.

<a name="uo-setseason-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-setseason-comportement"></a>
### Comportement

- Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.
- Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.

<a name="uo-setseason-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setseason-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="uo-setseason-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie localement la saison affichée.

```csharp
UO.SetSeason(0);
```

<a name="uo-setseason-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="uo-setseason-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

---

<a name="uo-sound"></a>
## UO.Sound

[Українська](UO-Topic-sound-visual-environment#uo-sound) · [Русский](RU-UO-Topic-sound-visual-environment#uo-sound) · [English](EN-UO-Topic-sound-visual-environment#uo-sound) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-sound) · [Français](FR-UO-Topic-sound-visual-environment#uo-sound) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-sound) · [Español](ES-UO-Topic-sound-visual-environment#uo-sound) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-sound) · [日本語](JA-UO-Topic-sound-visual-environment#uo-sound) · [한국어](KO-UO-Topic-sound-visual-environment#uo-sound)

<a name="uo-sound-signatures-c"></a>
### Signatures C#

```csharp
void UO.Sound(object? arg0);
```

Lit le son sur ID à partir des ressources client.

<a name="uo-sound-paramètres"></a>
### Paramètres

- `soundId` - int ID son de ressource UO; pas le chemin vers WAV ni la durée.

<a name="uo-sound-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-sound-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.
- Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande void ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

<a name="uo-sound-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-sound-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="uo-sound-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le son sur ID à partir des ressources client.

```csharp
UO.Sound(0x0040);
```

<a name="uo-sound-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="uo-sound-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

---

<a name="uo-ticksanim"></a>
## UO.TicksAnim

[Українська](UO-Topic-sound-visual-environment#uo-ticksanim) · [Русский](RU-UO-Topic-sound-visual-environment#uo-ticksanim) · [English](EN-UO-Topic-sound-visual-environment#uo-ticksanim) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-ticksanim) · [Français](FR-UO-Topic-sound-visual-environment#uo-ticksanim) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-ticksanim) · [Español](ES-UO-Topic-sound-visual-environment#uo-ticksanim) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-ticksanim) · [日本語](JA-UO-Topic-sound-visual-environment#uo-ticksanim) · [한국어](KO-UO-Topic-sound-visual-environment#uo-ticksanim)

<a name="uo-ticksanim-signatures-c"></a>
### Signatures C#

```csharp
int UO.TicksAnim();
```

Lit la marque enregistrée TicksAnim.

<a name="uo-ticksanim-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-ticksanim-valeur-de-retour"></a>
### Valeur de retour

int — marque UO.Timer en dixièmes de seconde à partir du début de l'exécution. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

<a name="uo-ticksanim-comportement"></a>
### Comportement

- Renvoie le champ ticksAnim. Il est mis à jour par Morph ou un résultat Move non nul ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

<a name="uo-ticksanim-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-ticksanim-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

<a name="uo-ticksanim-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la marque enregistrée TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

<a name="uo-ticksanim-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Renvoie le champ ticksAnim. Il est mis à jour par Morph ou un résultat Move non nul ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksanim-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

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
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before = after);
        return null;
    }
}
```
