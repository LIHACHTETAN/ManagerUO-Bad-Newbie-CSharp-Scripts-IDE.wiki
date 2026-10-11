[Українська](UO-Topic-world-geometry-Part-2) · [Русский](RU-UO-Topic-world-geometry-Part-2) · [English](EN-UO-Topic-world-geometry-Part-2) · [Deutsch](DE-UO-Topic-world-geometry-Part-2) · [Français](FR-UO-Topic-world-geometry-Part-2) · [Italiano](IT-UO-Topic-world-geometry-Part-2) · [Español](ES-UO-Topic-world-geometry-Part-2) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2) · [日本語](JA-UO-Topic-world-geometry-Part-2) · [한국어](KO-UO-Topic-world-geometry-Part-2)

# Monde et géométrie — 2

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Parties de la référence

[1](FR-UO-Topic-world-geometry) · [2](FR-UO-Topic-world-geometry-Part-2)

## Référence complète des commandes

---

<a name="uo-removeuserstatic"></a>
## UO.RemoveUserStatic

[Українська](UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [English](EN-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

<a name="uo-removeuserstatic-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.RemoveUserStatic(object? arg0);
```

Supprime l'enregistrement statique de l'utilisateur à ID.

<a name="uo-removeuserstatic-paramètres"></a>
### Paramètres

- `ID` - int ID, renvoyé AddUserStatic ; pas graphic/type.

<a name="uo-removeuserstatic-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 - l'enregistrement a été supprimé, 0 - ID manquait.

<a name="uo-removeuserstatic-comportement"></a>
### Comportement

- Premier état.UserStatics.Supprimer ; seulement si la suppression réussit, bridge.RemoveUserStatic(id) est appelé. La suppression ne s'applique pas aux fichiers de cartes statiques standard.
- La géométrie personnalisée locale est supprimée de l'état actuel. Les éléments du serveur et autres éléments ID ne changent pas.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-removeuserstatic-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-removeuserstatic-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-removeuserstatic-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime l'enregistrement statique de l'utilisateur à ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="uo-removeuserstatic-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Premier état.UserStatics.Supprimer ; seulement si la suppression réussit, bridge.RemoveUserStatic(id) est appelé. La suppression ne s'applique pas aux fichiers de cartes statiques standard.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removeuserstatic-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La géométrie personnalisée locale est supprimée de l'état actuel. Les éléments du serveur et autres éléments ID ne changent pas.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-userstaticexists"></a>
## UO.UserStaticExists

[Українська](UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [English](EN-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

<a name="uo-userstaticexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.UserStaticExists(object? arg0);
```

Vérifie la présence de ID dans les enregistrements statiques utilisateur.

<a name="uo-userstaticexists-paramètres"></a>
### Paramètres

- `id` — int ID AddUserStatic ; pas graphic/type et non serial.

<a name="uo-userstaticexists-valeur-de-retour"></a>
### Valeur de retour

Drapeau numérique int : 1 - la clé est dans l'état. UserStatics, 0 - absents.

<a name="uo-userstaticexists-comportement"></a>
### Comportement

- Seul ContainsKey est vérifié dans le dictionnaire d'exécution. La visibilité d'un objet sur la carte, la création réussie d'un objet pont et le monde du serveur ne sont pas vérifiés.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-userstaticexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-userstaticexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="uo-userstaticexists-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Vérifie la présence de ID dans les enregistrements statiques utilisateur.

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="uo-userstaticexists-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Seul ContainsKey est vérifié dans le dictionnaire d'exécution. La visibilité d'un objet sur la carte, la création réussie d'un objet pont et le monde du serveur ne sont pas vérifiés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-userstaticexists-3-fonction-dassistance-complète---classe-de-script"></a>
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-worldnum"></a>
## UO.WorldNum

[Українська](UO-Topic-world-geometry-Part-2#uo-worldnum) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-worldnum) · [English](EN-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-worldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-worldnum) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-worldnum) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-worldnum)

<a name="uo-worldnum-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.WorldNum();
```

Lit le numéro de carte actuel à partir du modèle client.

<a name="uo-worldnum-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-worldnum-valeur-de-retour"></a>
### Valeur de retour

int — index de la carte actuelle du client, généralement 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Le serveur utilisateur peut utiliser un jeu de cartes différent. 0 est une carte à part entière, pas le signe d'une erreur.

<a name="uo-worldnum-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-worldnum-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-worldnum-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.WorldNum();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-worldnum-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. Le numéro de carte actuel est stocké en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.WorldNum();
UO.Print("WorldNum: " + Convert.ToString(value));
```

<a name="uo-worldnum-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. Le numéro de carte actuel est utilisé dans le calcul ou la condition indiquée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.WorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-worldnum-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement comparé est le numéro de la carte actuelle. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.WorldNum();
        await Delay(1000);
        var after = UO.WorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-x"></a>
## UO.X

[Українська](UO-Topic-world-geometry-Part-2#uo-x) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-x) · [English](EN-UO-Topic-world-geometry-Part-2#uo-x) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-x) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-x) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-x) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-x) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-x) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-x) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-x)

<a name="uo-x-signatures-c"></a>
### Signatures C#

```csharp
int UO.X();
```

Lit la coordonnée X à partir du modèle client.

<a name="uo-x-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-x-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée X de l'objet chargé. Pour un élément de personnage/monde, il s'agit de la cellule du monde ; pour un article dans le sac, il s'agit des coordonnées à l'intérieur du conteneur. Un objet inconnu donne 0, mais X=0 est également valide.

<a name="uo-x-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-x-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-x-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.X();
UO.Print("X: " + Convert.ToString(result));
```

<a name="uo-x-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La coordonnée x est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.X();
UO.Print("X: " + Convert.ToString(value));
```

<a name="uo-x-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La coordonnée x est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.X();
    UO.Print("Two tiles east would be X=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-x-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement est comparé : la coordonnée X. L’exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.X();
        await Delay(1000);
        var after = UO.X();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-y"></a>
## UO.Y

[Українська](UO-Topic-world-geometry-Part-2#uo-y) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-y) · [English](EN-UO-Topic-world-geometry-Part-2#uo-y) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-y) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-y) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-y) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-y) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-y) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-y) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-y)

<a name="uo-y-signatures-c"></a>
### Signatures C#

```csharp
int UO.Y();
```

Lit la coordonnée Y à partir du modèle client.

<a name="uo-y-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-y-valeur-de-retour"></a>
### Valeur de retour

int — Coordonnée Y de l'objet chargé. Pour un objet de personnage/monde, il s'agit de la cellule du monde, pour un objet dans le sac, il s'agit de la position à l'intérieur du conteneur. Un objet inconnu donne 0.

<a name="uo-y-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-y-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-y-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Y();
UO.Print("Y: " + Convert.ToString(result));
```

<a name="uo-y-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La coordonnée y est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

<a name="uo-y-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La coordonnée y est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Y();
    UO.Print("Two tiles south would be Y=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-y-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement est comparé : la coordonnée Y. L’exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.Y();
        await Delay(1000);
        var after = UO.Y();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-z"></a>
## UO.Z

[Українська](UO-Topic-world-geometry-Part-2#uo-z) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-z) · [English](EN-UO-Topic-world-geometry-Part-2#uo-z) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-z) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-z) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-z) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-z) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-z) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-z) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-z)

<a name="uo-z-signatures-c"></a>
### Signatures C#

```csharp
int UO.Z();
```

Lit la hauteur Z à partir du modèle client.

<a name="uo-z-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-z-valeur-de-retour"></a>
### Valeur de retour

int est la hauteur de l'objet en unités mondiales, généralement -128..127. Il ne s'agit pas d'un numéro d'étage ou d'une couche d'équipement. 0 peut être la hauteur réelle ou le résultat de l'absence d'un objet.

<a name="uo-z-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-z-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-z-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Z();
UO.Print("Z: " + Convert.ToString(result));
```

<a name="uo-z-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La hauteur z est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

<a name="uo-z-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La hauteur z est utilisée dans le calcul ou la condition indiquée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Z();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        UO.Print("Height above land: " + Convert.ToString(value - land[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-z-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement comparé est la hauteur Z. L'exemple ne change rien au monde et n'attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.Z();
        await Delay(1000);
        var after = UO.Z();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
