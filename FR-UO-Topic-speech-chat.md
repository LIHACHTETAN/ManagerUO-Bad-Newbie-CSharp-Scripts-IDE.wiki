[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Discours et discussion

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Discours des personnages, émotions, canaux de discussion et filtres. L'impression locale des messages dans le client se situe dans le client UI.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Say | [UO.Say](FR-UO-Topic-speech-chat#uo-say) |
| SayU | [UO.SayU](FR-UO-Topic-speech-chat#uo-sayu) |
| UOSay | [UO.UOSay](FR-UO-Topic-speech-chat#uo-uosay) |
| Emote | [UO.EmoteAction](FR-UO-Topic-speech-chat#uo-emoteaction) · [UO.Bow](FR-UO-Topic-speech-chat#uo-bow) · [UO.Salute](FR-UO-Topic-speech-chat#uo-salute) |
| Speech Filters | [UO.FilterSpeech](FR-UO-Topic-speech-chat#uo-filterspeech) |
| Global Chat | [UO.GlobalChatSendMsg](FR-UO-Topic-speech-chat#uo-globalchatsendmsg) · [UO.GlobalChatActiveChannel](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) |
| Channels | [UO.GlobalChatChannelsList](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) |
| Ignore Users | [UO.AddChatUserIgnore](FR-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](FR-UO-Topic-speech-chat#uo-clearchatuserignore) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Discours

[UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.SayU](FR-UO-Topic-speech-chat#uo-sayu) · [UO.UOSay](FR-UO-Topic-speech-chat#uo-uosay) · [UO.UOSayColor](FR-UO-Topic-speech-chat#uo-uosaycolor) · [UO.Msg](FR-UO-Topic-speech-chat#uo-msg) · [UO.UOAMessage](FR-UO-Topic-speech-chat#uo-uoamessage) · [UO.FixTalk](FR-UO-Topic-speech-chat#uo-fixtalk)

### Émote

[UO.Bow](FR-UO-Topic-speech-chat#uo-bow) · [UO.Salute](FR-UO-Topic-speech-chat#uo-salute) · [UO.EmoteAction](FR-UO-Topic-speech-chat#uo-emoteaction)

### Filtres / Canaux

[UO.FilterSpeech](FR-UO-Topic-speech-chat#uo-filterspeech) · [UO.AddChatUserIgnore](FR-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](FR-UO-Topic-speech-chat#uo-clearchatuserignore) · [UO.GlobalChatActiveChannel](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) · [UO.GlobalChatChannelsList](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) · [UO.GlobalChatSendMsg](FR-UO-Topic-speech-chat#uo-globalchatsendmsg)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Say

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-speech-chat#uo-say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-speech-chat#uo-globalchatsendmsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```

## Référence complète des commandes

---

<a name="uo-addchatuserignore"></a>
## UO.AddChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-addchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-addchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-addchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-addchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-addchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-addchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-addchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-addchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-addchatuserignore)

<a name="uo-addchatuserignore-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre fonctionne sur ce client et n'envoie pas de requête au serveur.

<a name="uo-addchatuserignore-paramètres"></a>
### Paramètres

- `UserName` est le nom de l'expéditeur du journal. Une valeur vide ou contenant des espaces est ignorée ; les espaces de bord sont supprimés.

<a name="uo-addchatuserignore-valeur-de-retour"></a>
### Valeur de retour

`void`. La commande ne renvoie pas d'ajout réussi.

<a name="uo-addchatuserignore-comportement"></a>
### Comportement

- La comparaison du nom de l'expéditeur n'est pas sensible à la casse. Les messages provenant d'un nom correspondant sont masqués par un filtre de journal local ; Cela ne bloque pas un joueur sur le serveur. `UO.ClearChatUserIgnore()` efface toute la liste locale des noms. La suppression du filtre ne restaure pas les enregistrements qui ont déjà été exclus de l'affichage.

<a name="uo-addchatuserignore-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addchatuserignore-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-1-masquez-les-nouvelles-entrées-de-journal-sous-ce-nom-dans-le-locataire-actuel---scénario-direct"></a>
#### 1. Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-2-passez-le-nom-via-une-variable-chaîne---fonction-de-script"></a>
#### 2. Passez le nom via une variable chaîne. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passez le nom via une variable chaîne.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="uo-addchatuserignore-3-ajoutez-deux-noms-au-filtre-local--lappel-ne-les-bloque-pas-sur-le-serveur---cours-de-script"></a>
#### 3. Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur. - cours de script

**Paramètres et déroulement de l’exécution :**

- Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

---

<a name="uo-bow"></a>
## UO.Bow

[Українська](UO-Topic-speech-chat#uo-bow) · [Русский](RU-UO-Topic-speech-chat#uo-bow) · [English](EN-UO-Topic-speech-chat#uo-bow) · [Deutsch](DE-UO-Topic-speech-chat#uo-bow) · [Français](FR-UO-Topic-speech-chat#uo-bow) · [Italiano](IT-UO-Topic-speech-chat#uo-bow) · [Español](ES-UO-Topic-speech-chat#uo-bow) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-bow) · [日本語](JA-UO-Topic-speech-chat#uo-bow) · [한국어](KO-UO-Topic-speech-chat#uo-bow)

<a name="uo-bow-signatures-c"></a>
### Signatures C#

```csharp
void UO.Bow();
```

Envoie l'action du personnage à l'arc via GameActions.EmoteAction.

<a name="uo-bow-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-bow-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-bow-comportement"></a>
### Comportement

- C'est l'animation/action du personnage. La commande ne renvoie pas de confirmation du serveur et n'attend pas la fin de l'animation.

<a name="uo-bow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-bow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="uo-bow-1-arc---script-direct"></a>
#### 1. Arc - script direct

**Paramètres et déroulement de l’exécution :**

- Envoyez un arc.

```csharp
UO.Bow();
```

<a name="uo-bow-2-inclinez-vous-lors-de-la-connexion---fonction-de-script"></a>
#### 2. Inclinez-vous lors de la connexion - fonction de script

**Paramètres et déroulement de l’exécution :**

- La vérification de la connexion précède l'envoi de l'action.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bow-3-procédure-hello---classe-de-script"></a>
#### 3. Procédure Hello - Classe de script

**Paramètres et déroulement de l’exécution :**

- La procédure entièrement déclarée envoie la même action.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

---

<a name="uo-clearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-clearchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-clearchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-clearchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-clearchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-clearchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-clearchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-clearchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-clearchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-clearchatuserignore)

<a name="uo-clearchatuserignore-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearChatUserIgnore();
```

Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.

<a name="uo-clearchatuserignore-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clearchatuserignore-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-clearchatuserignore-comportement"></a>
### Comportement

- La suppression des filtres ne supprime pas les entrées de l'historique ni n'annule les filtres de texte AddJournalIgnore.

<a name="uo-clearchatuserignore-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearchatuserignore-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Réactivez l'affichage des messages au nom du fournisseur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="uo-clearchatuserignore-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

---

<a name="uo-emoteaction"></a>
## UO.EmoteAction

[Українська](UO-Topic-speech-chat#uo-emoteaction) · [Русский](RU-UO-Topic-speech-chat#uo-emoteaction) · [English](EN-UO-Topic-speech-chat#uo-emoteaction) · [Deutsch](DE-UO-Topic-speech-chat#uo-emoteaction) · [Français](FR-UO-Topic-speech-chat#uo-emoteaction) · [Italiano](IT-UO-Topic-speech-chat#uo-emoteaction) · [Español](ES-UO-Topic-speech-chat#uo-emoteaction) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-emoteaction) · [日本語](JA-UO-Topic-speech-chat#uo-emoteaction) · [한국어](KO-UO-Topic-speech-chat#uo-emoteaction)

<a name="uo-emoteaction-signatures-c"></a>
### Signatures C#

```csharp
void UO.EmoteAction(object? arg0);
```

Envoie le nom de la chaîne d'action/animation du personnage à GameActions.EmoteAction.

<a name="uo-emoteaction-paramètres"></a>
### Paramètres

- `action` — Nom de l'action, tel que s'incliner ou saluer ; converti en string. La reconnaissance des actions est effectuée par GameActions.

<a name="uo-emoteaction-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-emoteaction-comportement"></a>
### Comportement

- Il s'agit d'une action de personnage, et non d'une impression d'une phrase dans un magazine. La commande ne renvoie pas de confirmation du serveur et n'attend pas l'animation.

<a name="uo-emoteaction-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-emoteaction-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-1-arc---script-direct"></a>
#### 1. Arc - script direct

**Paramètres et déroulement de l’exécution :**

- Le nom de l'action est arc.

```csharp
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-2-bienvenue--fonction-de-script"></a>
#### 2. Bienvenue — fonction de script

**Paramètres et déroulement de l’exécution :**

- Le salut du nom de l'action est transmis.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="uo-emoteaction-3-nom-de-la-variable---classe-de-script"></a>
#### 3. Nom de la variable - classe de script

**Paramètres et déroulement de l’exécution :**

- La chaîne d'action est transmise sans attribuer de cible d'objet.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

---

<a name="uo-filterspeech"></a>
## UO.FilterSpeech

[Українська](UO-Topic-speech-chat#uo-filterspeech) · [Русский](RU-UO-Topic-speech-chat#uo-filterspeech) · [English](EN-UO-Topic-speech-chat#uo-filterspeech) · [Deutsch](DE-UO-Topic-speech-chat#uo-filterspeech) · [Français](FR-UO-Topic-speech-chat#uo-filterspeech) · [Italiano](IT-UO-Topic-speech-chat#uo-filterspeech) · [Español](ES-UO-Topic-speech-chat#uo-filterspeech) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-filterspeech) · [日本語](JA-UO-Topic-speech-chat#uo-filterspeech) · [한국어](KO-UO-Topic-speech-chat#uo-filterspeech)

<a name="uo-filterspeech-signatures-c"></a>
### Signatures C#

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? arg0);
```

Active ou désactive le filtre vocal du client.

<a name="uo-filterspeech-paramètres"></a>
### Paramètres

- `enabled` — Valeur facultative : sans argument, le filtre est activé ; 0 s'éteint, int non nul s'allume.

<a name="uo-filterspeech-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-filterspeech-comportement"></a>
### Comportement

- Écrit l'indicateur normalisé dans l'état d'exécution et le transmet au gestionnaire. Le filtre affecte le traitement du client ; les événements du serveur et les autres paramètres de journal restent séparés.

<a name="uo-filterspeech-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-filterspeech-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="uo-filterspeech-1-activer-sans-argument---script-direct"></a>
#### 1. Activer sans argument - script direct

**Paramètres et déroulement de l’exécution :**

- Un nombre nul d’arguments signifie inclure et non lire.

```csharp
UO.FilterSpeech();
```

<a name="uo-filterspeech-2-désactiver---fonction-de-script"></a>
#### 2. Désactiver - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un 0 explicite désactive le filtre client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="uo-filterspeech-3-allumer-puis-éteindre---classe-de-script"></a>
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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

---

<a name="uo-fixtalk"></a>
## UO.FixTalk

[Українська](UO-Topic-speech-chat#uo-fixtalk) · [Русский](RU-UO-Topic-speech-chat#uo-fixtalk) · [English](EN-UO-Topic-speech-chat#uo-fixtalk) · [Deutsch](DE-UO-Topic-speech-chat#uo-fixtalk) · [Français](FR-UO-Topic-speech-chat#uo-fixtalk) · [Italiano](IT-UO-Topic-speech-chat#uo-fixtalk) · [Español](ES-UO-Topic-speech-chat#uo-fixtalk) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-fixtalk) · [日本語](JA-UO-Topic-speech-chat#uo-fixtalk) · [한국어](KO-UO-Topic-speech-chat#uo-fixtalk)

<a name="uo-fixtalk-signatures-c"></a>
### Signatures C#

```csharp
void UO.FixTalk();
```

Imprime un avis indiquant que le correctif client natif existant FixTalk n'est pas requis par ClassicUO.

<a name="uo-fixtalk-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-fixtalk-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-fixtalk-comportement"></a>
### Comportement

- La branche ExecuteLegacyManualAlias appelle uniquement SystemMessage. Il ne corrige pas le mouvement, la parole, les conteneurs ou le protocole réseau.

<a name="uo-fixtalk-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-fixtalk-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.FixTalk");
UO.FixTalk();
```

<a name="uo-fixtalk-1-avis-de-compatibilité---script-direct"></a>
#### 1. Avis de compatibilité - Script direct

**Paramètres et déroulement de l’exécution :**

- Le message décrit le manque de besoin de l'ancien correctif.

```csharp
UO.FixTalk();
```

<a name="uo-fixtalk-2-procédure-dappel---fonction-script"></a>
#### 2. Procédure d'appel - fonction script

**Paramètres et déroulement de l’exécution :**

- La procédure de compatibilité ne change pas le monde du jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

<a name="uo-fixtalk-3-suite-du-script---classe-de-script"></a>
#### 3. Suite du script - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après le message de diagnostic, l'exécution continue.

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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```

---

<a name="uo-globalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatactivechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatactivechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatactivechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatactivechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatactivechannel)

<a name="uo-globalchatactivechannel-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Lit ChatManager.CurrentChannelName.

<a name="uo-globalchatactivechannel-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-globalchatactivechannel-valeur-de-retour"></a>
### Valeur de retour

string — CurrentChannelName ou une chaîne vide si le canal n'est pas sélectionné.

<a name="uo-globalchatactivechannel-comportement"></a>
### Comportement

- Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; le canal lui-même n'est pas entré.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-globalchatactivechannel-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-globalchatactivechannel-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatactivechannel-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="uo-globalchatactivechannel-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; le canal lui-même n'est pas entré.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatactivechannel-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-globalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[Українська](UO-Topic-speech-chat#uo-globalchatchannelslist) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatchannelslist) · [English](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Français](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Español](ES-UO-Topic-speech-chat#uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatchannelslist) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatchannelslist) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatchannelslist)

<a name="uo-globalchatchannelslist-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge renvoie ChatManager.Channels.Keys.OrderBy(nom => nom).

<a name="uo-globalchatchannelslist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-globalchatchannelslist-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes de noms de canaux, triées par nom. Une table locale vide produit un tableau vide.

<a name="uo-globalchatchannelslist-comportement"></a>
### Comportement

- Bridge renvoie ChatManager.Channels.Keys.OrderBy(nom => nom). La liste est connue du client et peut ne pas être complète tant que le serveur n'est pas mis à jour.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-globalchatchannelslist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-globalchatchannelslist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatchannelslist-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Bridge renvoie ChatManager.Channels.Keys.OrderBy(nom => nom).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="uo-globalchatchannelslist-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge renvoie ChatManager.Channels.Keys.OrderBy(nom => nom). La liste est connue du client et peut ne pas être complète tant que le serveur n'est pas mis à jour.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatchannelslist-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-globalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[Українська](UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel)

<a name="uo-globalchatjoinchannel-signatures-c"></a>
### Signatures C#

```csharp
void UO.GlobalChatJoinChannel(object? arg0);
```

Demande l’entrée dans le canal de discussion mondial.

<a name="uo-globalchatjoinchannel-paramètres"></a>
### Paramètres

- `ChName` — Envoyez du texte via ToString ; enregistré comme transmis.

<a name="uo-globalchatjoinchannel-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-globalchatjoinchannel-comportement"></a>
### Comportement

- Envoie un Send_ChatJoinCommand avec le nom de canal donné. La présence d'un canal et l'autorisation d'entrer sont déterminées par le serveur. Le nom du canal actif local est lu séparément.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="uo-globalchatjoinchannel-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-globalchatjoinchannel-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande l’entrée dans le canal de discussion mondial.

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Envoie un Send_ChatJoinCommand avec le nom de canal donné. La présence d'un canal et l'autorisation d'entrer sont déterminées par le serveur. Le nom du canal actif local est lu séparément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatjoinchannel-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-globalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatleavechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatleavechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatleavechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatleavechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatleavechannel)

<a name="uo-globalchatleavechannel-signatures-c"></a>
### Signatures C#

```csharp
void UO.GlobalChatLeaveChannel();
```

Demande de quitter le canal de discussion mondial.

<a name="uo-globalchatleavechannel-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-globalchatleavechannel-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-globalchatleavechannel-comportement"></a>
### Comportement

- GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="uo-globalchatleavechannel-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-globalchatleavechannel-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande de quitter le canal de discussion mondial.

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="uo-globalchatleavechannel-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

---

<a name="uo-globalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[Українська](UO-Topic-speech-chat#uo-globalchatsendmsg) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatsendmsg) · [English](EN-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Français](FR-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Español](ES-UO-Topic-speech-chat#uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatsendmsg) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatsendmsg) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

<a name="uo-globalchatsendmsg-signatures-c"></a>
### Signatures C#

```csharp
void UO.GlobalChatSendMsg(object? arg0);
```

Envoie un message au chat global.

<a name="uo-globalchatsendmsg-paramètres"></a>
### Paramètres

- `MsgText` — Envoyez du texte via ToString ; enregistré comme transmis.

<a name="uo-globalchatsendmsg-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-globalchatsendmsg-comportement"></a>
### Comportement

- Envoie un Send_ChatMessageCommand avec le texte transmis. Le canal utilise l'état de discussion client/serveur ; l'équipe ne choisit pas elle-même la chaîne.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="uo-globalchatsendmsg-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-globalchatsendmsg-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Envoie un message au chat global.

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Envoie un Send_ChatMessageCommand avec le texte transmis. Le canal utilise l'état de discussion client/serveur ; l'équipe ne choisit pas elle-même la chaîne.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatsendmsg-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-msg"></a>
## UO.Msg

[Українська](UO-Topic-speech-chat#uo-msg) · [Русский](RU-UO-Topic-speech-chat#uo-msg) · [English](EN-UO-Topic-speech-chat#uo-msg) · [Deutsch](DE-UO-Topic-speech-chat#uo-msg) · [Français](FR-UO-Topic-speech-chat#uo-msg) · [Italiano](IT-UO-Topic-speech-chat#uo-msg) · [Español](ES-UO-Topic-speech-chat#uo-msg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-msg) · [日本語](JA-UO-Topic-speech-chat#uo-msg) · [한국어](KO-UO-Topic-speech-chat#uo-msg)

<a name="uo-msg-signatures-c"></a>
### Signatures C#

```csharp
void UO.Msg(object? arg0);
```

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-msg-paramètres"></a>
### Paramètres

<a name="uo-msg-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-msg-comportement"></a>
### Comportement

- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- `UO.Print` ajoute une nouvelle entrée au journal des messages du jeu : lisez ou enregistrez d'abord la chaîne/le résultat de recherche souhaité, puis enregistrez le message de diagnostic. Dans une boucle rapide, enregistrez les messages lorsque des changements se produisent plutôt qu'à chaque itération.
- Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.
- Malgré le nom du serveur ou la similitude avec un message réseau, la commande n'imprime que le texte local. Pour parler au monde, utilisez UO.Say.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-msg-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-msg-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.Msg("Hello from C#");
```

<a name="uo-msg-1-bref-rapport---script-direct"></a>
#### 1. Bref rapport - script direct

**Paramètres et déroulement de l’exécution :**

- Processed=12 — nombre de démonstration d'éléments déjà traités. Convert.ToString le transforme en chaîne. Cet exemple ne rapporte qu'un nombre ; il ne transfère pas les objets eux-mêmes.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-msg-2-avertissement-de-surcharge---fonction-de-script"></a>
#### 2. Avertissement de surcharge - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le poids et le maximum du personnage sont lus. Un maximum nul/inconnu n’est pas considéré comme une surcharge. Si poids >= maximum, une ligne est imprimée et Main se termine ; les objets ne sont pas jetés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-msg-3-signaler-les-modifications-de-poids-uniquement---classe-de-script"></a>
#### 3. Signaler les modifications de poids uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Main se souvient du poids, attend 1000 millisecondes et appelle le ReportWeight entièrement déclaré. L'assistant n'imprime que si le poids a changé et renvoie le nouveau poids pour le prochain contrôle. Il ne crée pas lui-même une boucle infinie.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-salute"></a>
## UO.Salute

[Українська](UO-Topic-speech-chat#uo-salute) · [Русский](RU-UO-Topic-speech-chat#uo-salute) · [English](EN-UO-Topic-speech-chat#uo-salute) · [Deutsch](DE-UO-Topic-speech-chat#uo-salute) · [Français](FR-UO-Topic-speech-chat#uo-salute) · [Italiano](IT-UO-Topic-speech-chat#uo-salute) · [Español](ES-UO-Topic-speech-chat#uo-salute) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-salute) · [日本語](JA-UO-Topic-speech-chat#uo-salute) · [한국어](KO-UO-Topic-speech-chat#uo-salute)

<a name="uo-salute-signatures-c"></a>
### Signatures C#

```csharp
void UO.Salute();
```

Demande une animation de salutation.

<a name="uo-salute-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-salute-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-salute-comportement"></a>
### Comportement

- Salute appelle GameActions.EmoteAction("salute") via Invoke. Il s'agit d'une action de personnage, pas d'un texte UO.Say.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="uo-salute-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-salute-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Salute");
UO.Salute();
```

<a name="uo-salute-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande une animation de salutation.

```csharp
UO.Salute();
```

<a name="uo-salute-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Salute appelle GameActions.EmoteAction("salute") via Invoke. Il s'agit d'une action de personnage, pas d'un texte UO.Say.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Salute();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-salute-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.Salute();
        UO.Wait(1000);
        UO.Print("Salute requested");
        return null;
    }
}
```

---

<a name="uo-say"></a>
## UO.Say

[Українська](UO-Topic-speech-chat#uo-say) · [Русский](RU-UO-Topic-speech-chat#uo-say) · [English](EN-UO-Topic-speech-chat#uo-say) · [Deutsch](DE-UO-Topic-speech-chat#uo-say) · [Français](FR-UO-Topic-speech-chat#uo-say) · [Italiano](IT-UO-Topic-speech-chat#uo-say) · [Español](ES-UO-Topic-speech-chat#uo-say) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-say) · [日本語](JA-UO-Topic-speech-chat#uo-say) · [한국어](KO-UO-Topic-speech-chat#uo-say)

<a name="uo-say-signatures-c"></a>
### Signatures C#

```csharp
void UO.Say(object? arg0);
```

Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.

<a name="uo-say-paramètres"></a>
### Paramètres

<a name="uo-say-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-say-comportement"></a>
### Comportement

- Pour la version de protocole 2.0.0 et versions ultérieures, le client envoie la parole Unicode ; pour le plus âgé - discours ASCII. Le nom SayU ne force pas l'ancien protocole à Unicode. Sans couleur explicite, SpeechHue du profil est pris ; 0xFFFF dans UO.UOSayColor sélectionne également cette couleur. Le texte est envoyé au serveur, mais le script ne l'exécute pas sous forme de code.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-say-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-say-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Say");
UO.Say("bank");
```

<a name="uo-say-1-contacter-un-banquier---script-direct"></a>
#### 1. Contacter un banquier - script direct

**Paramètres et déroulement de l’exécution :**

- Connected est vérifié avant expédition. la banque est une ligne de discours, pas le nom API. Pour ouvrir une banque, vous avez généralement besoin d'un NPC approprié à proximité ; si le serveur utilise une expression différente, remplacez-la.

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-2-commande-à-un-animal-sélectionné-par-son-nom---fonction-de-script"></a>
#### 2. Commande à un animal sélectionné par son nom - fonction de script

**Paramètres et déroulement de l’exécution :**

- petName est le nom de votre animal, ici Shadow. Cela constitue une ligne. Shadow follow me. Il s'agit d'un ordre pour que votre animal vous suive, plutôt que UO.Follow, qui déplace votre personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.Say(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-3-demander-à-la-banque-uniquement-en-cas-de-surcharge---classe-de-script"></a>
#### 3. Demander à la banque uniquement en cas de surcharge - classe de script

**Paramètres et déroulement de l’exécution :**

- RequestBankIfHeavy vérifie la connexion et le poids maximum positif fiable. Ce n'est qu'en cas de surcharge qu'il envoie une banque et renvoie 1 en signe d'une requête envoyée. 0—demande non envoyée. Ce résultat appartient à l'assistant et non à la commande vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.Say("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-sayu"></a>
## UO.SayU

[Українська](UO-Topic-speech-chat#uo-sayu) · [Русский](RU-UO-Topic-speech-chat#uo-sayu) · [English](EN-UO-Topic-speech-chat#uo-sayu) · [Deutsch](DE-UO-Topic-speech-chat#uo-sayu) · [Français](FR-UO-Topic-speech-chat#uo-sayu) · [Italiano](IT-UO-Topic-speech-chat#uo-sayu) · [Español](ES-UO-Topic-speech-chat#uo-sayu) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-sayu) · [日本語](JA-UO-Topic-speech-chat#uo-sayu) · [한국어](KO-UO-Topic-speech-chat#uo-sayu)

<a name="uo-sayu-signatures-c"></a>
### Signatures C#

```csharp
void UO.SayU(object? arg0);
```

Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.

<a name="uo-sayu-paramètres"></a>
### Paramètres

<a name="uo-sayu-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-sayu-comportement"></a>
### Comportement

- Pour la version de protocole 2.0.0 et versions ultérieures, le client envoie la parole Unicode ; pour le plus âgé - discours ASCII. Le nom SayU ne force pas l'ancien protocole à Unicode. Sans couleur explicite, SpeechHue du profil est pris ; 0xFFFF dans UO.UOSayColor sélectionne également cette couleur. Le texte est envoyé au serveur, mais le script ne l'exécute pas sous forme de code.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-sayu-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-sayu-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SayU");
UO.SayU("bank");
```

<a name="uo-sayu-1-contacter-un-banquier---script-direct"></a>
#### 1. Contacter un banquier - script direct

**Paramètres et déroulement de l’exécution :**

- Connected est vérifié avant expédition. la banque est une ligne de discours, pas le nom API. Pour ouvrir une banque, vous avez généralement besoin d'un NPC approprié à proximité ; si le serveur utilise une expression différente, remplacez-la.

```csharp
if (Truth(UO.Connected()))
{
    UO.SayU("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-2-commande-à-un-animal-sélectionné-par-son-nom---fonction-de-script"></a>
#### 2. Commande à un animal sélectionné par son nom - fonction de script

**Paramètres et déroulement de l’exécution :**

- petName est le nom de votre animal, ici Shadow. Cela constitue une ligne. Shadow follow me. Il s'agit d'un ordre pour que votre animal vous suive, plutôt que UO.Follow, qui déplace votre personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.SayU(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-3-demander-à-la-banque-uniquement-en-cas-de-surcharge---classe-de-script"></a>
#### 3. Demander à la banque uniquement en cas de surcharge - classe de script

**Paramètres et déroulement de l’exécution :**

- RequestBankIfHeavy vérifie la connexion et le poids maximum positif fiable. Ce n'est qu'en cas de surcharge qu'il envoie une banque et renvoie 1 en signe d'une requête envoyée. 0—demande non envoyée. Ce résultat appartient à l'assistant et non à la commande vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.SayU("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-uoamessage"></a>
## UO.UOAMessage

[Українська](UO-Topic-speech-chat#uo-uoamessage) · [Русский](RU-UO-Topic-speech-chat#uo-uoamessage) · [English](EN-UO-Topic-speech-chat#uo-uoamessage) · [Deutsch](DE-UO-Topic-speech-chat#uo-uoamessage) · [Français](FR-UO-Topic-speech-chat#uo-uoamessage) · [Italiano](IT-UO-Topic-speech-chat#uo-uoamessage) · [Español](ES-UO-Topic-speech-chat#uo-uoamessage) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uoamessage) · [日本語](JA-UO-Topic-speech-chat#uo-uoamessage) · [한국어](KO-UO-Topic-speech-chat#uo-uoamessage)

<a name="uo-uoamessage-signatures-c"></a>
### Signatures C#

```csharp
void UO.UOAMessage(object? arg0);
```

Imprime un message local à ClassicUO avec hue défini sur UO.FontColor. Convient aux notifications de script concernant l'inventaire, l'état de l'itinéraire ou l'achèvement d'une étape.

<a name="uo-uoamessage-paramètres"></a>
### Paramètres

<a name="uo-uoamessage-valeur-de-retour"></a>
### Valeur de retour

void : ne renvoie pas de texte, d'index de journal ou true/false. L'appel effectue une sortie locale ; Aucune confirmation d'affichage n'est renvoyée.

<a name="uo-uoamessage-comportement"></a>
### Comportement

- Utilise l'état.FontColor du runtime actuel, à l'origine 0x03B2. L'enregistrement passe par la zone de message inférieure et le journal client, ainsi que par la sortie IDE.
- N'envoie pas de parole au serveur, ne provoque pas de fenêtre pop-up, n'envoie pas de message à un autre joueur. Le UO.Print régulier a sa propre couleur.
- Pour la couleur d'un message sans changer d'état.FontColor vous pouvez utiliser UO.Print(text,color).

<a name="uo-uoamessage-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-uoamessage-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="uo-uoamessage-1-alerte-dinventaire-en-surbrillance---script-direct"></a>
#### 1. Alerte d'inventaire en surbrillance - Script direct

**Paramètres et déroulement de l’exécution :**

- 0x0021 — indice hue ; La teinte finale dépend des fichiers de teintes du client. Le message est visible localement ; ce n'est pas prononcé par le personnage.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uoamessage-2-procédure-générale-de-notification-des-couleurs---fonction-de-script"></a>
#### 2. Procédure générale de notification des couleurs - Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'avis complet accepte le texte et hue. Le dernier hue installé reste pour le prochain UOAMessage de ce runtime. Il n'y a pas de FontColor() intégré à lire ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-uoamessage-3-revenir-à-la-couleur-de-base-connue---classe-de-script"></a>
#### 3. Revenir à la couleur de base connue - Classe de script

**Paramètres et déroulement de l’exécution :**

- 0x03B2 — valeur initiale FontColor du nouveau runtime. Enfin, renvoie exactement la base sélectionnée lors de la gestion normale de l'achèvement/des erreurs ; il ne restaure pas la valeur précédente inconnue.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

---

<a name="uo-uosay"></a>
## UO.UOSay

[Українська](UO-Topic-speech-chat#uo-uosay) · [Русский](RU-UO-Topic-speech-chat#uo-uosay) · [English](EN-UO-Topic-speech-chat#uo-uosay) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosay) · [Français](FR-UO-Topic-speech-chat#uo-uosay) · [Italiano](IT-UO-Topic-speech-chat#uo-uosay) · [Español](ES-UO-Topic-speech-chat#uo-uosay) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosay) · [日本語](JA-UO-Topic-speech-chat#uo-uosay) · [한국어](KO-UO-Topic-speech-chat#uo-uosay)

<a name="uo-uosay-signatures-c"></a>
### Signatures C#

```csharp
void UO.UOSay(object? arg0);
```

Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.

<a name="uo-uosay-paramètres"></a>
### Paramètres

<a name="uo-uosay-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-uosay-comportement"></a>
### Comportement

- Pour la version de protocole 2.0.0 et versions ultérieures, le client envoie la parole Unicode ; pour le plus âgé - discours ASCII. Le nom SayU ne force pas l'ancien protocole à Unicode. Sans couleur explicite, SpeechHue du profil est pris ; 0xFFFF dans UO.UOSayColor sélectionne également cette couleur. Le texte est envoyé au serveur, mais le script ne l'exécute pas sous forme de code.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-uosay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="uo-uosay-1-contacter-un-banquier---script-direct"></a>
#### 1. Contacter un banquier - script direct

**Paramètres et déroulement de l’exécution :**

- Connected est vérifié avant expédition. la banque est une ligne de discours, pas le nom API. Pour ouvrir une banque, vous avez généralement besoin d'un NPC approprié à proximité ; si le serveur utilise une expression différente, remplacez-la.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-2-commande-à-un-animal-sélectionné-par-son-nom---fonction-de-script"></a>
#### 2. Commande à un animal sélectionné par son nom - fonction de script

**Paramètres et déroulement de l’exécution :**

- petName est le nom de votre animal, ici Shadow. Cela constitue une ligne. Shadow follow me. Il s'agit d'un ordre pour que votre animal vous suive, plutôt que UO.Follow, qui déplace votre personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-3-demander-à-la-banque-uniquement-en-cas-de-surcharge---classe-de-script"></a>
#### 3. Demander à la banque uniquement en cas de surcharge - classe de script

**Paramètres et déroulement de l’exécution :**

- RequestBankIfHeavy vérifie la connexion et le poids maximum positif fiable. Ce n'est qu'en cas de surcharge qu'il envoie une banque et renvoie 1 en signe d'une requête envoyée. 0—demande non envoyée. Ce résultat appartient à l'assistant et non à la commande vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-uosaycolor"></a>
## UO.UOSayColor

[Українська](UO-Topic-speech-chat#uo-uosaycolor) · [Русский](RU-UO-Topic-speech-chat#uo-uosaycolor) · [English](EN-UO-Topic-speech-chat#uo-uosaycolor) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosaycolor) · [Français](FR-UO-Topic-speech-chat#uo-uosaycolor) · [Italiano](IT-UO-Topic-speech-chat#uo-uosaycolor) · [Español](ES-UO-Topic-speech-chat#uo-uosaycolor) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosaycolor) · [日本語](JA-UO-Topic-speech-chat#uo-uosaycolor) · [한국어](KO-UO-Topic-speech-chat#uo-uosaycolor)

<a name="uo-uosaycolor-signatures-c"></a>
### Signatures C#

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.

<a name="uo-uosaycolor-paramètres"></a>
### Paramètres

- `Color` - UO hue, pas RGB. Nombre ou chaîne hexadécimale ; le pont utilise les bits faibles 16. A ne pas confondre avec graphic/type. 0x0044 dans l'exemple est le hue sélectionné. Pour la version de protocole 2.0.0 et ultérieure, le client envoie la parole Unicode ; pour le plus âgé - discours ASCII. Le nom SayU ne force pas l'ancien protocole à Unicode. Sans couleur évidente, on prend SpeechHue du profil ; 0xFFFF dans UO.UOSayColor sélectionne également cette couleur. Le texte est envoyé au serveur, mais le script ne l'exécute pas sous forme de code.

<a name="uo-uosaycolor-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-uosaycolor-comportement"></a>
### Comportement

- Pour la version de protocole 2.0.0 et versions ultérieures, le client envoie la parole Unicode ; pour le plus âgé - discours ASCII. Le nom SayU ne force pas l'ancien protocole à Unicode. Sans couleur explicite, SpeechHue du profil est pris ; 0xFFFF dans UO.UOSayColor sélectionne également cette couleur. Le texte est envoyé au serveur, mais le script ne l'exécute pas sous forme de code.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosaycolor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-uosaycolor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="uo-uosaycolor-1-contacter-un-banquier---script-direct"></a>
#### 1. Contacter un banquier - script direct

**Paramètres et déroulement de l’exécution :**

- Connected est vérifié avant expédition. la banque est une ligne de discours, pas le nom API. Pour ouvrir une banque, vous avez généralement besoin d'un NPC approprié à proximité ; si le serveur utilise une expression différente, remplacez-la.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-2-commande-à-un-animal-sélectionné-par-son-nom---fonction-de-script"></a>
#### 2. Commande à un animal sélectionné par son nom - fonction de script

**Paramètres et déroulement de l’exécution :**

- petName est le nom de votre animal, ici Shadow. Cela constitue une ligne. Shadow follow me. Il s'agit d'un ordre pour que votre animal vous suive, plutôt que UO.Follow, qui déplace votre personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-3-demander-à-la-banque-uniquement-en-cas-de-surcharge---classe-de-script"></a>
#### 3. Demander à la banque uniquement en cas de surcharge - classe de script

**Paramètres et déroulement de l’exécution :**

- RequestBankIfHeavy vérifie la connexion et le poids maximum positif fiable. Ce n'est qu'en cas de surcharge qu'il envoie une banque et renvoie 1 en signe d'une requête envoyée. 0—demande non envoyée. Ce résultat appartient à l'assistant et non à la commande vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
