[Українська](UO-Topic-character-Part-2) · [Русский](RU-UO-Topic-character-Part-2) · [English](EN-UO-Topic-character-Part-2) · [Deutsch](DE-UO-Topic-character-Part-2) · [Français](FR-UO-Topic-character-Part-2) · [Italiano](IT-UO-Topic-character-Part-2) · [Español](ES-UO-Topic-character-Part-2) · [繁體中文](ZH-TW-UO-Topic-character-Part-2) · [日本語](JA-UO-Topic-character-Part-2) · [한국어](KO-UO-Topic-character-Part-2)

# Personnage — 2

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Parties de la référence

[1](FR-UO-Topic-character) · [2](FR-UO-Topic-character-Part-2) · [3](FR-UO-Topic-character-Part-3) · [4](FR-UO-Topic-character-Part-4)

## Référence complète des commandes

---

<a name="uo-getintelligence"></a>
## UO.GetIntelligence

[Українська](UO-Topic-character-Part-2#uo-getintelligence) · [Русский](RU-UO-Topic-character-Part-2#uo-getintelligence) · [English](EN-UO-Topic-character-Part-2#uo-getintelligence) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getintelligence) · [Français](FR-UO-Topic-character-Part-2#uo-getintelligence) · [Italiano](IT-UO-Topic-character-Part-2#uo-getintelligence) · [Español](ES-UO-Topic-character-Part-2#uo-getintelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getintelligence) · [日本語](JA-UO-Topic-character-Part-2#uo-getintelligence) · [한국어](KO-UO-Topic-character-Part-2#uo-getintelligence)

<a name="uo-getintelligence-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetIntelligence();
```

Lit l'intelligence actuelle (Intelligence, INT) du personnage.

<a name="uo-getintelligence-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getintelligence-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="uo-getintelligence-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Intelligence si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Noms de caractéristiques équivalents avec UO. et sans cela, non sensible à la casse : `Int Intelligence GetInt GetIntelligence`.

<a name="uo-getintelligence-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getintelligence-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.GetIntelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-getintelligence-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetIntelligence();
    await Delay(1000);
    var after = UO.GetIntelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getintelligence-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetIntelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlife"></a>
## UO.GetLife

[Українська](UO-Topic-character-Part-2#uo-getlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getlife) · [English](EN-UO-Topic-character-Part-2#uo-getlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getlife) · [Français](FR-UO-Topic-character-Part-2#uo-getlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getlife) · [Español](ES-UO-Topic-character-Part-2#uo-getlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getlife)

<a name="uo-getlife-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetLife();
```

Lit l’état de santé actuel à partir du modèle local.

<a name="uo-getlife-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getlife-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ Hits, pas le pourcentage et non bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getlife-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getlife-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlife-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(value));
```

<a name="uo-getlife-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetLife();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlife-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ce nom n'a pas de forme avec ID. ReadValue sans paramètres lit self ; les deux appels sont séparés par UO.Wait(1000). La comparaison de deux instantanés peut manquer des modifications intermédiaires.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getluck"></a>
## UO.GetLuck

[Українська](UO-Topic-character-Part-2#uo-getluck) · [Русский](RU-UO-Topic-character-Part-2#uo-getluck) · [English](EN-UO-Topic-character-Part-2#uo-getluck) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getluck) · [Français](FR-UO-Topic-character-Part-2#uo-getluck) · [Italiano](IT-UO-Topic-character-Part-2#uo-getluck) · [Español](ES-UO-Topic-character-Part-2#uo-getluck) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getluck) · [日本語](JA-UO-Topic-character-Part-2#uo-getluck) · [한국어](KO-UO-Topic-character-Part-2#uo-getluck)

<a name="uo-getluck-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetLuck();
```

Lit le compteur de statut de votre personnage : points de chance.

<a name="uo-getluck-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getluck-valeur-de-retour"></a>
### Valeur de retour

int — points de chance, 0..65535 dans le modèle client. 0 peut être une valeur réelle, aucune donnée ou un joueur manquant/détruit. Il s'agit de quantité, pas de bool, ID ou de type : 1 signifie une unité, pas de succès. La commande ne parcourt pas les objets et ne renvoie pas de tableau.

<a name="uo-getluck-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.Luck si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Luck lit les points de chance du serveur stockés sous UInt16 à partir du type de statut >= 4. Il ne s'agit pas d'un pourcentage, d'un nombre aléatoire ou d'une garantie de la qualité du butin. Lors de la lecture, le client ne calcule pas le taux de drop et n'ajoute pas de bonus d'équipement.
- CharacterStatus vérifie le corps requis avant la mise à jour. Weight est disponible dans son propre statut étendu, slots - de type 3, Luck - de type 4, serveur WeightMax - de type 5. Un package compact/ancien sans compteur optionnel quitte son cache précédent. Le nouveau Player repart de zéro ; l'appel ne prouve pas la réception d'un nouveau statut.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="uo-getluck-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getluck-1-afficher-le-compteur-enregistré---script-direct"></a>
#### 1. Afficher le compteur enregistré - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke un appel sans argument à son propre caractère ; Convert.ToString formate le numéro du journal sans changer sa signification.

```csharp
var value = UO.GetLuck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-getluck-2-observer-le-changement---fonction-de-script"></a>
#### 2. Observer le changement - Fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) sépare l'avant et l'après de 500 millisecondes. la différence peut être positive, nulle ou négative ; Les mises à jour intermédiaires et les changements de personnages peuvent être ignorés. La pause en est un exemple.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetLuck();
    await Delay(500);
    var after = UO.GetLuck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getluck-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- LuckAtLeast(minimum) reçoit une exigence numérique ; 1000 est un exemple, pas une limite ou un pourcentage. Rejette l'absence d'un Joueur, lit la chance une fois et renvoie bool : true ou false par valeur >= minimum. La chance elle-même n'est pas bool. Les points mis en cache sont comparés et les chutes de butin ne sont pas prévues.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetLuck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmana"></a>
## UO.GetMana

[Українська](UO-Topic-character-Part-2#uo-getmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmana) · [English](EN-UO-Topic-character-Part-2#uo-getmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmana)

<a name="uo-getmana-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetMana();
dynamic UO.GetMana(object? arg0);
```

Lit le mana actuel du modèle local.

<a name="uo-getmana-paramètres"></a>
### Paramètres

- `ObjID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-getmana-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ Mana, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getmana-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getmana-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmana-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(value));
```

<a name="uo-getmana-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmana-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — objet précédemment sélectionné ; Exists vérifie la disponibilité. obj est le seul paramètre de ReadValue. La fonction renvoie le numéro de commande inchangé et est donné dans son intégralité.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxhp"></a>
## UO.GetMaxHP

[Українська](UO-Topic-character-Part-2#uo-getmaxhp) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxhp) · [English](EN-UO-Topic-character-Part-2#uo-getmaxhp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxhp) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxhp) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxhp) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxhp) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxhp) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxhp)

<a name="uo-getmaxhp-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetMaxHP();
int UO.GetMaxHP(object? arg0);
```

Lit la santé maximale du modèle local.

<a name="uo-getmaxhp-paramètres"></a>
### Paramètres

- `ObjID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.
- `id` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-getmaxhp-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ HitsMax, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getmaxhp-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getmaxhp-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmaxhp-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(value));
```

<a name="uo-getmaxhp-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxhp-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — objet précédemment sélectionné ; Exists vérifie la disponibilité. obj est le seul paramètre de ReadValue. La fonction renvoie le numéro de commande inchangé et est donné dans son intégralité.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxlife"></a>
## UO.GetMaxLife

[Українська](UO-Topic-character-Part-2#uo-getmaxlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxlife) · [English](EN-UO-Topic-character-Part-2#uo-getmaxlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxlife) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxlife) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxlife)

<a name="uo-getmaxlife-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetMaxLife();
```

Lit la santé maximale du modèle local.

<a name="uo-getmaxlife-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getmaxlife-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ HitsMax, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getmaxlife-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getmaxlife-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmaxlife-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(value));
```

<a name="uo-getmaxlife-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxlife-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ce nom n'a pas de forme avec ID. ReadValue sans paramètres lit self ; les deux appels sont séparés par UO.Wait(1000). La comparaison de deux instantanés peut manquer des modifications intermédiaires.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getmaxmana"></a>
## UO.GetMaxMana

[Українська](UO-Topic-character-Part-2#uo-getmaxmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxmana) · [English](EN-UO-Topic-character-Part-2#uo-getmaxmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxmana)

<a name="uo-getmaxmana-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetMaxMana();
dynamic UO.GetMaxMana(object? arg0);
```

Lit le mana maximum du modèle local.

<a name="uo-getmaxmana-paramètres"></a>
### Paramètres

- `ObjID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-getmaxmana-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ ManaMax, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getmaxmana-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getmaxmana-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmaxmana-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(value));
```

<a name="uo-getmaxmana-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxmana-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — objet précédemment sélectionné ; Exists vérifie la disponibilité. obj est le seul paramètre de ReadValue. La fonction renvoie le numéro de commande inchangé et est donné dans son intégralité.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxstam"></a>
## UO.GetMaxStam

[Українська](UO-Topic-character-Part-2#uo-getmaxstam) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstam) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstam) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstam) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstam) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstam) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstam) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstam) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstam)

<a name="uo-getmaxstam-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetMaxStam();
dynamic UO.GetMaxStam(object? arg0);
```

Lit l'endurance maximale du modèle local.

<a name="uo-getmaxstam-paramètres"></a>
### Paramètres

- `ObjID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-getmaxstam-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ StaminaMax, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getmaxstam-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getmaxstam-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmaxstam-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(value));
```

<a name="uo-getmaxstam-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstam-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — objet précédemment sélectionné ; Exists vérifie la disponibilité. obj est le seul paramètre de ReadValue. La fonction renvoie le numéro de commande inchangé et est donné dans son intégralité.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxstamina"></a>
## UO.GetMaxStamina

[Українська](UO-Topic-character-Part-2#uo-getmaxstamina) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstamina) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstamina) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstamina) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstamina) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstamina) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstamina) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstamina) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstamina)

<a name="uo-getmaxstamina-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetMaxStamina();
```

Lit l'endurance maximale du modèle local.

<a name="uo-getmaxstamina-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getmaxstamina-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ StaminaMax, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getmaxstamina-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getmaxstamina-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmaxstamina-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(value));
```

<a name="uo-getmaxstamina-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstamina-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ce nom n'a pas de forme avec ID. ReadValue sans paramètres lit self ; les deux appels sont séparés par UO.Wait(1000). La comparaison de deux instantanés peut manquer des modifications intermédiaires.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getmaxweight"></a>
## UO.GetMaxWeight

[Українська](UO-Topic-character-Part-2#uo-getmaxweight) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxweight) · [English](EN-UO-Topic-character-Part-2#uo-getmaxweight) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxweight) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxweight) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxweight) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxweight) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxweight) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxweight)

<a name="uo-getmaxweight-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetMaxWeight();
```

Lit le compteur de statut de votre personnage : poids maximum en pierres.

<a name="uo-getmaxweight-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getmaxweight-valeur-de-retour"></a>
### Valeur de retour

int — poids maximum en pierres, 0..65535 dans le modèle client. 0 peut être une valeur réelle, aucune donnée ou un joueur manquant/détruit. Il s'agit de quantité, pas de bool, ID ou de type : 1 signifie une unité, pas de succès. La commande ne parcourt pas les objets et ne renvoie pas de tableau.

<a name="uo-getmaxweight-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.WeightMax si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- MaxWeight lit le cache WeightMax. Le statut natif type >= 5 fixe la limite du serveur à UInt16, même si elle est égale à 0. L'ancien statut étendu le calcule une fois à réception : protocole UO >= 5.0.0a - 7 * floor(Convert.ToString / 2) + 40; le plus ancien est Convert.ToString * 4 + 25. Le résultat est enregistré sous UInt16 ; les valeurs extrêmes sont enveloppées modulo 65536. Convert.ToString=101 donne respectivement 390 ou 429. Lors de la modification de Convert.ToString séparément, le getter lui-même ne recalcule pas la limite.
- CharacterStatus vérifie le corps requis avant la mise à jour. Weight est disponible dans son propre statut étendu, slots - de type 3, Luck - de type 4, serveur WeightMax - de type 5. Un package compact/ancien sans compteur optionnel quitte son cache précédent. Le nouveau Player repart de zéro ; l'appel ne prouve pas la réception d'un nouveau statut.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="uo-getmaxweight-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmaxweight-1-afficher-le-compteur-enregistré---script-direct"></a>
#### 1. Afficher le compteur enregistré - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke un appel sans argument à son propre caractère ; Convert.ToString formate le numéro du journal sans changer sa signification.

```csharp
var value = UO.GetMaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-getmaxweight-2-observer-le-changement---fonction-de-script"></a>
#### 2. Observer le changement - Fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) sépare l'avant et l'après de 500 millisecondes. la différence peut être positive, nulle ou négative ; Les mises à jour intermédiaires et les changements de personnages peuvent être ignorés. La pause en est un exemple.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetMaxWeight();
    await Delay(500);
    var after = UO.GetMaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getmaxweight-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- CanCarry(extra) obtient un poids supplémentaire en pierres ; 10 est un exemple, pas le nombre de piles. Rejette les extras négatifs, aucun joueur ou maximum <= 0, lit le poids et la limite actuels, puis renvoie bool : true ou false par extra <= maximum - courant. La soustraction évite le débordement de courant + supplémentaire. En cas de surcharge, le résultat est false même pour extra=0. Il s'agit d'une évaluation locale, pas d'une résolution de serveur ; les lectures ne sont pas atomiques et le poids nul peut être inconnu.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.GetMaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getparalisa"></a>
## UO.GetParalisa

[Українська](UO-Topic-character-Part-2#uo-getparalisa) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalisa) · [English](EN-UO-Topic-character-Part-2#uo-getparalisa) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalisa) · [Français](FR-UO-Topic-character-Part-2#uo-getparalisa) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalisa) · [Español](ES-UO-Topic-character-Part-2#uo-getparalisa) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalisa) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalisa) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalisa)

<a name="uo-getparalisa-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetParalisa();
int UO.GetParalisa(object? arg0);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="uo-getparalisa-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="uo-getparalisa-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="uo-getparalisa-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="uo-getparalisa-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getparalisa-1-testez-vous-via-true---script-direct"></a>
#### 1. Testez-vous via true - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides sélectionnent self. state stocke un instantané du drapeau ; true est la constante numérique 1.
- Un résultat de false n'exclut pas un mur, un manque d'endurance ou toute autre raison d'arrêt.

```csharp
var state = UO.GetParalisa();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalisa-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalisa(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalisa-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
#### 3. Attente limitée pour la levée de la paralysie - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 100 ms. Chaque appel sans argument lit à nouveau self.
- Après le cycle, la présence de self est vérifiée séparément. Il s'agit d'une observation pendant environ une seconde plus l'exécution des commandes, et non d'une suppression garantie de la paralysie.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalisa()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalisa()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getparalysed"></a>
## UO.GetParalysed

[Українська](UO-Topic-character-Part-2#uo-getparalysed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalysed) · [English](EN-UO-Topic-character-Part-2#uo-getparalysed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalysed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalysed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalysed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalysed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalysed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalysed)

<a name="uo-getparalysed-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetParalysed();
int UO.GetParalysed(object? arg0);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="uo-getparalysed-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="uo-getparalysed-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="uo-getparalysed-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="uo-getparalysed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getparalysed-1-testez-vous-via-true---script-direct"></a>
#### 1. Testez-vous via true - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides sélectionnent self. state stocke un instantané du drapeau ; true est la constante numérique 1.
- Un résultat de false n'exclut pas un mur, un manque d'endurance ou toute autre raison d'arrêt.

```csharp
var state = UO.GetParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalysed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalysed-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
#### 3. Attente limitée pour la levée de la paralysie - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 100 ms. Chaque appel sans argument lit à nouveau self.
- Après le cycle, la présence de self est vérifiée séparément. Il s'agit d'une observation pendant environ une seconde plus l'exécution des commandes, et non d'une suppression garantie de la paralysie.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getparalyzed"></a>
## UO.GetParalyzed

[Українська](UO-Topic-character-Part-2#uo-getparalyzed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalyzed) · [English](EN-UO-Topic-character-Part-2#uo-getparalyzed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalyzed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalyzed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalyzed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalyzed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalyzed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalyzed)

<a name="uo-getparalyzed-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetParalyzed();
int UO.GetParalyzed(object? arg0);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="uo-getparalyzed-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="uo-getparalyzed-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="uo-getparalyzed-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="uo-getparalyzed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getparalyzed-1-testez-vous-via-true---script-direct"></a>
#### 1. Testez-vous via true - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides sélectionnent self. state stocke un instantané du drapeau ; true est la constante numérique 1.
- Un résultat de false n'exclut pas un mur, un manque d'endurance ou toute autre raison d'arrêt.

```csharp
var state = UO.GetParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalyzed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalyzed-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
#### 3. Attente limitée pour la levée de la paralysie - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 100 ms. Chaque appel sans argument lit à nouveau self.
- Après le cycle, la présence de self est vérifiée séparément. Il s'agit d'une observation pendant environ une seconde plus l'exécution des commandes, et non d'une suppression garantie de la paralysie.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getphysicalresist"></a>
## UO.GetPhysicalResist

[Українська](UO-Topic-character-Part-2#uo-getphysicalresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getphysicalresist) · [English](EN-UO-Topic-character-Part-2#uo-getphysicalresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getphysicalresist) · [Français](FR-UO-Topic-character-Part-2#uo-getphysicalresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getphysicalresist) · [Español](ES-UO-Topic-character-Part-2#uo-getphysicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getphysicalresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getphysicalresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getphysicalresist)

<a name="uo-getphysicalresist-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetPhysicalResist();
```

Lit le champ de résistance du personnage actuel : armure physique/résistance.

<a name="uo-getphysicalresist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getphysicalresist-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getphysicalresist-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PhysicalResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- PhysicalResistance - champ armure/statut du serveur : le serveur classique peut transmettre l'indice d'armure, et les règles avec résistances peuvent transmettre une résistance physique. API ne convertit pas de l'un à l'autre et ne calcule pas le pourcentage de réduction des dégâts. Armor et les alias physiques lisent le même champ.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.

<a name="uo-getphysicalresist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getphysicalresist-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetPhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getphysicalresist-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPhysicalResist();
    await Delay(500);
    var after = UO.GetPhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getphysicalresist-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getplayerstatustext"></a>
## UO.GetPlayerStatusText

[Українська](UO-Topic-character-Part-2#uo-getplayerstatustext) · [Русский](RU-UO-Topic-character-Part-2#uo-getplayerstatustext) · [English](EN-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Français](FR-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Italiano](IT-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Español](ES-UO-Topic-character-Part-2#uo-getplayerstatustext) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getplayerstatustext) · [日本語](JA-UO-Topic-character-Part-2#uo-getplayerstatustext) · [한국어](KO-UO-Topic-character-Part-2#uo-getplayerstatustext)

<a name="uo-getplayerstatustext-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetPlayerStatusText(object? arg0);
```

Génère un court texte du nom et de la santé de l'objet.

<a name="uo-getplayerstatustext-paramètres"></a>
### Paramètres

- `ObjID` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

<a name="uo-getplayerstatustext-valeur-de-retour"></a>
### Valeur de retour

string au format « nom HP/MaxHP ». Par exemple "Corbeau 75/100". Pour un objet inconnu, généralement "0/0" avec un espace en tête. Il s'agit de texte, pas de structure, de bool ou d'un aperçu de statut ouvert.

<a name="uo-getplayerstatustext-comportement"></a>
### Comportement

- GetName/GetHP/GetMaxHP sont lus sans demander de mise à jour. N'analysez pas le texte par espace pour obtenir ID ou HP : le nom peut contenir des espaces, utilisez des commandes getter distinctes pour les nombres.

<a name="uo-getplayerstatustext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getplayerstatustext-1-montrez-votre-santé---script-direct"></a>
#### 1. Montrez votre santé - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=self - caractère actuel.
- Print affiche le texte terminé dans le journal.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

<a name="uo-getplayerstatustext-2-vérifiez-la-cible-avant-de-lafficher---fonction-de-script"></a>
#### 2. Vérifiez la cible avant de l'afficher - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=serial de la dernière cible.
- Exists empêche la sortie d'un objet inconnu comme 0/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getplayerstatustext-3-enregistrer-deux-instantanés---classe-de-script"></a>
#### 3. Enregistrer deux instantanés - Classe de script

**Paramètres et déroulement de l’exécution :**

- 500 - millisecondes entre les lectures.
- Le texte du nom/HP est comparé, pas toutes les caractéristiques du personnage.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpoisonresist"></a>
## UO.GetPoisonResist

[Українська](UO-Topic-character-Part-2#uo-getpoisonresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisonresist) · [English](EN-UO-Topic-character-Part-2#uo-getpoisonresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisonresist) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisonresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisonresist) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisonresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisonresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisonresist)

<a name="uo-getpoisonresist-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetPoisonResist();
```

Lit le champ de résistance du personnage actuel : poison.

<a name="uo-getpoisonresist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getpoisonresist-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getpoisonresist-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PoisonResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.

<a name="uo-getpoisonresist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getpoisonresist-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetPoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getpoisonresist-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPoisonResist();
    await Delay(500);
    var after = UO.GetPoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getpoisonresist-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpoisoned"></a>
## UO.GetPoisoned

[Українська](UO-Topic-character-Part-2#uo-getpoisoned) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisoned) · [English](EN-UO-Topic-character-Part-2#uo-getpoisoned) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisoned) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisoned) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisoned) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisoned) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisoned) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisoned)

<a name="uo-getpoisoned-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetPoisoned();
int UO.GetPoisoned(object? arg0);
```

Vérifie l'empoisonnement du personnage.

<a name="uo-getpoisoned-paramètres"></a>
### Paramètres

- `value` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-getpoisoned-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsPoisoned, 0 n'a pas d'indicateur ou mobile est manquant. Le degré de poison et le temps restant ne sont pas restitués.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-getpoisoned-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Pour Poisoned/Flying la version du protocole est prise en compte : jusqu'à 7.0.0.0 le bit 0x04 signifie poison ; commençant par 7.0.0.0 cela signifie fuite et le poison est stocké séparément. Le vol n'est pas calculé à partir de Z.

<a name="uo-getpoisoned-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getpoisoned-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.GetPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpoisoned-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpoisoned-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.GetPoisoned();
        await Delay(500);
        var after = UO.GetPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrace"></a>
## UO.GetRace

[Українська](UO-Topic-character-Part-2#uo-getrace) · [Русский](RU-UO-Topic-character-Part-2#uo-getrace) · [English](EN-UO-Topic-character-Part-2#uo-getrace) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getrace) · [Français](FR-UO-Topic-character-Part-2#uo-getrace) · [Italiano](IT-UO-Topic-character-Part-2#uo-getrace) · [Español](ES-UO-Topic-character-Part-2#uo-getrace) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getrace) · [日本語](JA-UO-Topic-character-Part-2#uo-getrace) · [한국어](KO-UO-Topic-character-Part-2#uo-getrace)

<a name="uo-getrace-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetRace();
```

Lit la race du personnage à partir du modèle client.

<a name="uo-getrace-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getrace-valeur-de-retour"></a>
### Valeur de retour

int — 1=humain, 2=elfe, 3=gargouille selon le modèle client. 0 signifie qu'aucun caractère n'est chargé. Ce n'est pas body/graphic et non serial.

<a name="uo-getrace-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-getrace-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getrace-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La race du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(value));
```

<a name="uo-getrace-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La race du personnage est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetRace();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getrace-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Changement par rapport : race de personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.GetRace();
        await Delay(1000);
        var after = UO.GetRace();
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

<a name="uo-getresist"></a>
## UO.GetResist

[Українська](UO-Topic-character-Part-2#uo-getresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getresist) · [English](EN-UO-Topic-character-Part-2#uo-getresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresist) · [Français](FR-UO-Topic-character-Part-2#uo-getresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresist) · [Español](ES-UO-Topic-character-Part-2#uo-getresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getresist)

<a name="uo-getresist-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetResist(object? arg0);
```

Lit l'une des résistances de votre personnage à l'aide d'un sélecteur numérique ou de chaîne.

<a name="uo-getresist-paramètres"></a>
### Paramètres

- `resistance` — une résistance est requise. Nombres : 0=physique, 1=feu, 2=froid, 3=poison, 4=énergie. Lignes : physique/physique/armure, feu, froid, poison, énergie. La casse et les espaces de fin sont ignorés. Il n'y a pas de serial, type, hue, de vue ou de deuxième argument.

<a name="uo-getresist-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getresist-comportement"></a>
### Comportement

- GetResistance distingue d'abord le type de valeur : les chaînes "1" et "0" sont des noms inconnus, donnent 0 et ne sont pas des sélecteurs numériques. Une non-chaîne double rejette la fraction à zéro : 1.9 -> feu, -0.9 -> physique. true=1 sélectionne le feu, false=0 sélectionne le physique ; Array/null est également converti en 0. Utilisez un entier explicite ou un nom valide. Les noms AddObject ne sont pas autorisés.
- GetResistance sélectionne exactement un champ de pont. Les nombres/noms inconnus donnent int 0 sans lire le champ. La commande ne supprime pas cinq valeurs de manière atomique et ne modifie pas la résistance.
- PhysicalResistance - champ armure/statut du serveur : le serveur classique peut transmettre l'indice d'armure, et les règles avec résistances peuvent transmettre une résistance physique. API ne convertit pas de l'un à l'autre et ne calcule pas le pourcentage de réduction des dégâts. Armor et les alias physiques lisent le même champ.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="uo-getresist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getresist-1-sélectionnez-par-nom-avec-une-casse-différente---script-direct"></a>
#### 1. Sélectionnez par nom avec une casse différente - script direct

**Paramètres et déroulement de l’exécution :**

- résistance=" FiRe " sélectionne le feu après avoir supprimé les espaces de fin et n'est pas sensible à la casse. la valeur reste un nombre signé ; la vue n'apparaît pas.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

<a name="uo-getresist-2-comparez-les-sélecteurs-numériques-et-de-chaîne---fonction-de-script"></a>
#### 2. Comparez les sélecteurs numériques et de chaîne - fonction de script

**Paramètres et déroulement de l’exécution :**

- 2 sélectionne le froid ; "poison" - poison. Ce sont des sélecteurs, pas serial. La comparaison de deux instantanés renvoie bool ; Poison Resistance ne dit pas si un personnage est empoisonné.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getresist-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.
- le sélecteur est passé de la fonction à GetResist sans modification ; l'exemple utilise "feu". La fonction vérifie la présence du Player, mais ne valide pas le sélecteur arbitraire et ne confirme pas la fraîcheur du statut. Utilisez le sélecteur dans la liste ci-dessus.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistcold"></a>
## UO.GetResistCold

[Українська](UO-Topic-character-Part-2#uo-getresistcold) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistcold) · [English](EN-UO-Topic-character-Part-2#uo-getresistcold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistcold) · [Français](FR-UO-Topic-character-Part-2#uo-getresistcold) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistcold) · [Español](ES-UO-Topic-character-Part-2#uo-getresistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistcold) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistcold) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistcold)

<a name="uo-getresistcold-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetResistCold();
```

Lit le champ de résistance du personnage actuel : froid.

<a name="uo-getresistcold-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getresistcold-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getresistcold-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.ColdResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.

<a name="uo-getresistcold-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getresistcold-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-getresistcold-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistCold();
    await Delay(500);
    var after = UO.GetResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistcold-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistenergy"></a>
## UO.GetResistEnergy

[Українська](UO-Topic-character-Part-2#uo-getresistenergy) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistenergy) · [English](EN-UO-Topic-character-Part-2#uo-getresistenergy) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistenergy) · [Français](FR-UO-Topic-character-Part-2#uo-getresistenergy) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistenergy) · [Español](ES-UO-Topic-character-Part-2#uo-getresistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistenergy) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistenergy) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistenergy)

<a name="uo-getresistenergy-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetResistEnergy();
```

Lit le champ de résistance du personnage actuel : énergie.

<a name="uo-getresistenergy-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getresistenergy-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getresistenergy-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.EnergyResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.

<a name="uo-getresistenergy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getresistenergy-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-getresistenergy-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistEnergy();
    await Delay(500);
    var after = UO.GetResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistenergy-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistfire"></a>
## UO.GetResistFire

[Українська](UO-Topic-character-Part-2#uo-getresistfire) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistfire) · [English](EN-UO-Topic-character-Part-2#uo-getresistfire) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistfire) · [Français](FR-UO-Topic-character-Part-2#uo-getresistfire) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistfire) · [Español](ES-UO-Topic-character-Part-2#uo-getresistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistfire) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistfire) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistfire)

<a name="uo-getresistfire-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetResistFire();
```

Lit le champ de résistance du personnage actuel : le feu.

<a name="uo-getresistfire-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getresistfire-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getresistfire-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.FireResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.

<a name="uo-getresistfire-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getresistfire-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-getresistfire-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistFire();
    await Delay(500);
    var after = UO.GetResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistfire-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistphysical"></a>
## UO.GetResistPhysical

[Українська](UO-Topic-character-Part-2#uo-getresistphysical) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistphysical) · [English](EN-UO-Topic-character-Part-2#uo-getresistphysical) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistphysical) · [Français](FR-UO-Topic-character-Part-2#uo-getresistphysical) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistphysical) · [Español](ES-UO-Topic-character-Part-2#uo-getresistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistphysical) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistphysical) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistphysical)

<a name="uo-getresistphysical-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetResistPhysical();
```

Lit le champ de résistance du personnage actuel : armure physique/résistance.

<a name="uo-getresistphysical-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getresistphysical-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getresistphysical-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PhysicalResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- PhysicalResistance - champ armure/statut du serveur : le serveur classique peut transmettre l'indice d'armure, et les règles avec résistances peuvent transmettre une résistance physique. API ne convertit pas de l'un à l'autre et ne calcule pas le pourcentage de réduction des dégâts. Armor et les alias physiques lisent le même champ.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.

<a name="uo-getresistphysical-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getresistphysical-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getresistphysical-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPhysical();
    await Delay(500);
    var after = UO.GetResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistphysical-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistpoison"></a>
## UO.GetResistPoison

[Українська](UO-Topic-character-Part-2#uo-getresistpoison) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistpoison) · [English](EN-UO-Topic-character-Part-2#uo-getresistpoison) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistpoison) · [Français](FR-UO-Topic-character-Part-2#uo-getresistpoison) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistpoison) · [Español](ES-UO-Topic-character-Part-2#uo-getresistpoison) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistpoison) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistpoison) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistpoison)

<a name="uo-getresistpoison-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetResistPoison();
```

Lit le champ de résistance du personnage actuel : poison.

<a name="uo-getresistpoison-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getresistpoison-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="uo-getresistpoison-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PoisonResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.

<a name="uo-getresistpoison-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getresistpoison-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getresistpoison-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPoison();
    await Delay(500);
    var after = UO.GetResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistpoison-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getsex"></a>
## UO.GetSex

[Українська](UO-Topic-character-Part-2#uo-getsex) · [Русский](RU-UO-Topic-character-Part-2#uo-getsex) · [English](EN-UO-Topic-character-Part-2#uo-getsex) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getsex) · [Français](FR-UO-Topic-character-Part-2#uo-getsex) · [Italiano](IT-UO-Topic-character-Part-2#uo-getsex) · [Español](ES-UO-Topic-character-Part-2#uo-getsex) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getsex) · [日本語](JA-UO-Topic-character-Part-2#uo-getsex) · [한국어](KO-UO-Topic-character-Part-2#uo-getsex)

<a name="uo-getsex-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetSex();
```

Lit le code de sexe et de race à partir du modèle client.

<a name="uo-getsex-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getsex-valeur-de-retour"></a>
### Valeur de retour

int - code compatible : 0=humain mâle, 1=humaine femelle, 2=elfe mâle, 3=elfe femelle, 4=gargouille mâle, 5=gargouille femelle. Sans personnage également 0, alors vérifiez Exists(self) pour la disponibilité. Ce n'est pas une simple femelle bool.

<a name="uo-getsex-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-getsex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getsex-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. Le sexe et le code de race sont stockés en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(value));
```

<a name="uo-getsex-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. Le sexe et le code de race sont utilisés dans le calcul ou la condition indiquée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetSex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getsex-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement est comparé : sexe et code racial. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.GetSex();
        await Delay(1000);
        var after = UO.GetSex();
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

<a name="uo-getstam"></a>
## UO.GetStam

[Українська](UO-Topic-character-Part-2#uo-getstam) · [Русский](RU-UO-Topic-character-Part-2#uo-getstam) · [English](EN-UO-Topic-character-Part-2#uo-getstam) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstam) · [Français](FR-UO-Topic-character-Part-2#uo-getstam) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstam) · [Español](ES-UO-Topic-character-Part-2#uo-getstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstam) · [日本語](JA-UO-Topic-character-Part-2#uo-getstam) · [한국어](KO-UO-Topic-character-Part-2#uo-getstam)

<a name="uo-getstam-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetStam();
dynamic UO.GetStam(object? arg0);
```

Lit l'endurance actuelle du modèle local.

<a name="uo-getstam-paramètres"></a>
### Paramètres

- `ObjID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-getstam-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ Stamina, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getstam-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getstam-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstam-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(value));
```

<a name="uo-getstam-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetStam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstam-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — objet précédemment sélectionné ; Exists vérifie la disponibilité. obj est le seul paramètre de ReadValue. La fonction renvoie le numéro de commande inchangé et est donné dans son intégralité.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstamina"></a>
## UO.GetStamina

[Українська](UO-Topic-character-Part-2#uo-getstamina) · [Русский](RU-UO-Topic-character-Part-2#uo-getstamina) · [English](EN-UO-Topic-character-Part-2#uo-getstamina) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstamina) · [Français](FR-UO-Topic-character-Part-2#uo-getstamina) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstamina) · [Español](ES-UO-Topic-character-Part-2#uo-getstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstamina) · [日本語](JA-UO-Topic-character-Part-2#uo-getstamina) · [한국어](KO-UO-Topic-character-Part-2#uo-getstamina)

<a name="uo-getstamina-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetStamina();
```

Lit l'endurance actuelle du modèle local.

<a name="uo-getstamina-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getstamina-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ Stamina, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-getstamina-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-getstamina-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstamina-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(value));
```

<a name="uo-getstamina-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetStamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstamina-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ce nom n'a pas de forme avec ID. ReadValue sans paramètres lit self ; les deux appels sont séparés par UO.Wait(1000). La comparaison de deux instantanés peut manquer des modifications intermédiaires.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getstatlockstate"></a>
## UO.GetStatLockState

[Українська](UO-Topic-character-Part-2#uo-getstatlockstate) · [Русский](RU-UO-Topic-character-Part-2#uo-getstatlockstate) · [English](EN-UO-Topic-character-Part-2#uo-getstatlockstate) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstatlockstate) · [Français](FR-UO-Topic-character-Part-2#uo-getstatlockstate) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstatlockstate) · [Español](ES-UO-Topic-character-Part-2#uo-getstatlockstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstatlockstate) · [日本語](JA-UO-Topic-character-Part-2#uo-getstatlockstate) · [한국어](KO-UO-Topic-character-Part-2#uo-getstatlockstate)

<a name="uo-getstatlockstate-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetStatLockState(object? arg0);
```

Lit le mode de changement des caractéristiques locales.

<a name="uo-getstatlockstate-paramètres"></a>
### Paramètres

- `statNum` - Numéro de caractéristique obligatoire : 0 - Convert.ToString, 1 - DEX, 2 - INT. Ce n'est pas sa valeur actuelle ni le nom de la chaîne.

<a name="uo-getstatlockstate-valeur-de-retour"></a>
### Valeur de retour

int : 0 - augmentation, 1 - diminution, 2 - blocage. Il s'agit d'un code de mode, pas true/false. Pour un nombre en dehors de 0..2 renvoie −1. Si le caractère est manquant, un nombre valide renvoie 0 par défaut ; ce n'est pas une confirmation de l'état du serveur.

<a name="uo-getstatlockstate-comportement"></a>
### Comportement

- La lecture s'effectue via Invoke sur le thread de jeu en fonction des données déjà reçues ; les paquets réseau ne sont pas envoyés. La compétence n'est ni utilisée ni entraînée. Deux requêtes - deux instantanés distincts.
- Numéro caractéristique obligatoire : 0 - Convert.ToString, 1 - DEX, 2 - INT. Ce n'est pas sa valeur actuelle ni le nom de la chaîne.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

<a name="uo-getstatlockstate-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstatlockstate-1-lecture-et-sortie---script-direct"></a>
#### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = 0;
var mode = UO.GetStatLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="uo-getstatlockstate-2-appliquer-en-condition-ou-en-comparaison---fonction-script"></a>
#### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mode = UO.GetStatLockState(0);
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatlockstate-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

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
        var before = ReadMode(0);
        await Delay(1000);
        var after = ReadMode(0);
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetStatLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getstatus"></a>
## UO.GetStatus

[Українська](UO-Topic-character-Part-2#uo-getstatus) · [Русский](RU-UO-Topic-character-Part-2#uo-getstatus) · [English](EN-UO-Topic-character-Part-2#uo-getstatus) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstatus) · [Français](FR-UO-Topic-character-Part-2#uo-getstatus) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstatus) · [Español](ES-UO-Topic-character-Part-2#uo-getstatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstatus) · [日本語](JA-UO-Topic-character-Part-2#uo-getstatus) · [한국어](KO-UO-Topic-character-Part-2#uo-getstatus)

<a name="uo-getstatus-signatures-c"></a>
### Signatures C#

```csharp
void UO.GetStatus(object? arg0);
```

Envoie une requête au serveur pour l'état du mobile spécifié.

<a name="uo-getstatus-paramètres"></a>
### Paramètres

- `id` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="uo-getstatus-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-getstatus-comportement"></a>
### Comportement

- Le formulaire string résout le nom via GetObject ; La forme int restitue directement serial. Le pont appelle GameActions.RequestMobileStatus(world,serial,true). La commande ne renvoie pas de données et n'attend pas de réponse. Lisez GetHP/GetMaxHP et les autres getters séparément après la mise à jour mondiale.

<a name="uo-getstatus-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstatus-1-demander-un-statut-personnel---script-direct"></a>
#### 1. Demander un statut personnel - script direct

**Paramètres et déroulement de l’exécution :**

- Une demande de statut est envoyée sans attendre de réponse.

```csharp
UO.GetStatus("self");
```

<a name="uo-getstatus-2-requête-par-serial---fonction-de-script"></a>
#### 2. Requête par serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le formulaire int envoie la même requête.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="uo-getstatus-3-lire-après-une-pause---cours-de-script"></a>
#### 3. Lire après une pause - cours de script

**Paramètres et déroulement de l’exécution :**

- Une pause ne garantit pas une nouvelle réponse ; les getters renvoient le modèle local actuel.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getstr"></a>
## UO.GetStr

[Українська](UO-Topic-character-Part-2#uo-getstr) · [Русский](RU-UO-Topic-character-Part-2#uo-getstr) · [English](EN-UO-Topic-character-Part-2#uo-getstr) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstr) · [Français](FR-UO-Topic-character-Part-2#uo-getstr) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstr) · [Español](ES-UO-Topic-character-Part-2#uo-getstr) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstr) · [日本語](JA-UO-Topic-character-Part-2#uo-getstr) · [한국어](KO-UO-Topic-character-Part-2#uo-getstr)

<a name="uo-getstr-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetStr();
int UO.GetStr(object? arg0);
```

Lit la puissance actuelle (Strength, Convert.ToString) du personnage.

<a name="uo-getstr-paramètres"></a>
### Paramètres

- `ObjID` — ObjID sous la forme affichée uniquement, avec un argument : serial numéro de caractère, chaîne hexadécimale/0x, "self", "lasttarget" ou nom AddObject. Sélectionne un objet autre que graphic/type. Sans argument, le caractère actuel est lu.

<a name="uo-getstr-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="uo-getstr-comportement"></a>
### Comportement

- Sont pris en charge () pour self et (ObjID) pour un objet explicite. Il n'y a pas d'autres arguments facultatifs.
- Lit Player.Strength si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Noms de caractéristiques équivalents avec UO. et sans cela, non sensible à la casse : `Convert.ToString Strength GetStr GetStrength`.
- ExecuteClientApiCompatibility.Arg résout d'abord le nom de l'objet, puis convertit le numéro. Une chaîne non numérique inconnue provoque une erreur de conversion, pas une cible. double est réduit à int, Array/void est réduit à 0. Pour sélectionner un caractère, utilisez le bon serial, pas de telles transformations.

<a name="uo-getstr-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstr-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-getstr-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getstr-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-getstr-4-sélectionnez-le-caractère-par-serial-et-le-nom-de-lobjet---script-direct"></a>
#### 4. Sélectionnez le caractère par serial et le nom de l'objet - script direct

**Paramètres et déroulement de l’exécution :**

- id est le résultat de UO.Self(), pas le type. AddObject stocke ID sous la forme statSubject sans portée car le deuxième argument est spécifié. Les deux appels sélectionnent le même caractère, mais les lectures ne sont pas atomiques.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-getstrength"></a>
## UO.GetStrength

[Українська](UO-Topic-character-Part-2#uo-getstrength) · [Русский](RU-UO-Topic-character-Part-2#uo-getstrength) · [English](EN-UO-Topic-character-Part-2#uo-getstrength) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstrength) · [Français](FR-UO-Topic-character-Part-2#uo-getstrength) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstrength) · [Español](ES-UO-Topic-character-Part-2#uo-getstrength) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstrength) · [日本語](JA-UO-Topic-character-Part-2#uo-getstrength) · [한국어](KO-UO-Topic-character-Part-2#uo-getstrength)

<a name="uo-getstrength-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetStrength();
```

Lit la puissance actuelle (Strength, Convert.ToString) du personnage.

<a name="uo-getstrength-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getstrength-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="uo-getstrength-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Strength si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Noms de caractéristiques équivalents avec UO. et sans cela, non sensible à la casse : `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-getstrength-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstrength-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-getstrength-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getstrength-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettitle"></a>
## UO.GetTitle

[Українська](UO-Topic-character-Part-2#uo-gettitle) · [Русский](RU-UO-Topic-character-Part-2#uo-gettitle) · [English](EN-UO-Topic-character-Part-2#uo-gettitle) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gettitle) · [Français](FR-UO-Topic-character-Part-2#uo-gettitle) · [Italiano](IT-UO-Topic-character-Part-2#uo-gettitle) · [Español](ES-UO-Topic-character-Part-2#uo-gettitle) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gettitle) · [日本語](JA-UO-Topic-character-Part-2#uo-gettitle) · [한국어](KO-UO-Topic-character-Part-2#uo-gettitle)

<a name="uo-gettitle-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetTitle(object? arg0);
```

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.

<a name="uo-gettitle-paramètres"></a>
### Paramètres

- `ObjID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

<a name="uo-gettitle-valeur-de-retour"></a>
### Valeur de retour

string — texte du champ Titre pour Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Il ne s'agit pas de serial, d'un nom complet ou d'un tableau de propriétés. GetAltName utilise le même champ que GetTitle.

<a name="uo-gettitle-comportement"></a>
### Comportement

- L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject seul ; la réponse arrive de manière asynchrone.
- Une chaîne vide est également acceptable pour un caractère existant. La vérification Exists répond à une autre question : si l'objet est chargé.
- Dans cette implémentation, le nom alternatif est mappé au champ Titre du personnage.

<a name="uo-gettitle-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettitle-1-titre-de-votre-personnage---script-direct"></a>
#### 1. Titre de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=self — caractère du client actuel.
- title contient uniquement le titre ; un champ vide ne signifie pas une erreur de script.

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

<a name="uo-gettitle-2-vérifier-le-caractère-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le caractère sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
- La cible de l'élément n'a pas de champ Titre et donnera une chaîne vide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettitle-3-demander-le-nom-avant-de-lire---classe-de-script"></a>
#### 3. Demander le nom avant de lire - classe de script

**Paramètres et déroulement de l’exécution :**

- 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas un paramètre getter.
- Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des chaînes vides.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getweight"></a>
## UO.GetWeight

[Українська](UO-Topic-character-Part-2#uo-getweight) · [Русский](RU-UO-Topic-character-Part-2#uo-getweight) · [English](EN-UO-Topic-character-Part-2#uo-getweight) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getweight) · [Français](FR-UO-Topic-character-Part-2#uo-getweight) · [Italiano](IT-UO-Topic-character-Part-2#uo-getweight) · [Español](ES-UO-Topic-character-Part-2#uo-getweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getweight) · [日本語](JA-UO-Topic-character-Part-2#uo-getweight) · [한국어](KO-UO-Topic-character-Part-2#uo-getweight)

<a name="uo-getweight-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetWeight();
```

Lit le compteur de statut de votre personnage : poids actuel en pierres.

<a name="uo-getweight-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getweight-valeur-de-retour"></a>
### Valeur de retour

int — poids actuel en pierres, 0..65535 dans le modèle client. 0 peut être une valeur réelle, aucune donnée ou un joueur manquant/détruit. Il s'agit de quantité, pas de bool, ID ou de type : 1 signifie une unité, pas de succès. La commande ne parcourt pas les objets et ne renvoie pas de tableau.

<a name="uo-getweight-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.Weight si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Weight lit le poids total rapporté par le serveur en pierres. Les poids du corps, de l'équipement et des sacs fermés inclus dans le montant sont déterminés par les règles du tesson. L'équipe ne parcourt pas les conteneurs, n'additionne pas le poids des articles et ne met pas à jour les sacs fermés. Il ne s'agit pas de la propriété Weight d'un élément individuel, ni du nombre d'éléments.
- CharacterStatus vérifie le corps requis avant la mise à jour. Weight est disponible dans son propre statut étendu, slots - de type 3, Luck - de type 4, serveur WeightMax - de type 5. Un package compact/ancien sans compteur optionnel quitte son cache précédent. Le nouveau Player repart de zéro ; l'appel ne prouve pas la réception d'un nouveau statut.
- RegisterCharacterGetterAliases ajoute les fonctions sans argument manquantes et les noms en ligne pour le champ. Les branches de compatibilité existantes lisent le même champ de pont. La casse du nom n'a pas d'importance ; intrinsèque sans parenthèses est lu à nouveau s'il n'est pas remplacé par une variable.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="uo-getweight-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getweight-1-afficher-le-compteur-enregistré---script-direct"></a>
#### 1. Afficher le compteur enregistré - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke un appel sans argument à son propre caractère ; Convert.ToString formate le numéro du journal sans changer sa signification.

```csharp
var value = UO.GetWeight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="uo-getweight-2-observer-le-changement---fonction-de-script"></a>
#### 2. Observer le changement - Fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) sépare l'avant et l'après de 500 millisecondes. la différence peut être positive, nulle ou négative ; Les mises à jour intermédiaires et les changements de personnages peuvent être ignorés. La pause en est un exemple.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetWeight();
    await Delay(500);
    var after = UO.GetWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getweight-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- CanCarry(extra) obtient un poids supplémentaire en pierres ; 10 est un exemple, pas le nombre de piles. Rejette les extras négatifs, aucun joueur ou maximum <= 0, lit le poids et la limite actuels, puis renvoie bool : true ou false par extra <= maximum - courant. La soustraction évite le débordement de courant + supplémentaire. En cas de surcharge, le résultat est false même pour extra=0. Il s'agit d'une évaluation locale, pas d'une résolution de serveur ; les lectures ne sont pas atomiques et le poids nul peut être inconnu.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetWeight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getyellowbar"></a>
## UO.GetYellowBar

[Українська](UO-Topic-character-Part-2#uo-getyellowbar) · [Русский](RU-UO-Topic-character-Part-2#uo-getyellowbar) · [English](EN-UO-Topic-character-Part-2#uo-getyellowbar) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getyellowbar) · [Français](FR-UO-Topic-character-Part-2#uo-getyellowbar) · [Italiano](IT-UO-Topic-character-Part-2#uo-getyellowbar) · [Español](ES-UO-Topic-character-Part-2#uo-getyellowbar) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getyellowbar) · [日本語](JA-UO-Topic-character-Part-2#uo-getyellowbar) · [한국어](KO-UO-Topic-character-Part-2#uo-getyellowbar)

<a name="uo-getyellowbar-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetYellowBar(object? arg0);
```

Vérifie le mobile du drapeau de la barre de santé jaune.

<a name="uo-getyellowbar-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `MobID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="uo-getyellowbar-valeur-de-retour"></a>
### Valeur de retour

int 1 — le mobile chargé a l'attribut IsYellowHits. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit d'un indicateur serveur/compatible, pas d'une couleur de thème IDE ou d'une quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-getyellowbar-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Il s'agit d'un indicateur serveur/compatible, pas de la couleur du thème IDE ou de la quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

<a name="uo-getyellowbar-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getyellowbar-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Il s'agit d'un indicateur serveur/compatible, pas de la couleur du thème IDE ou de la quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

```csharp
var state = UO.GetYellowBar("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="uo-getyellowbar-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ IsYellowHits. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetYellowBar(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getyellowbar-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetYellowBar(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetYellowBar(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gold"></a>
## UO.Gold

[Українська](UO-Topic-character-Part-2#uo-gold) · [Русский](RU-UO-Topic-character-Part-2#uo-gold) · [English](EN-UO-Topic-character-Part-2#uo-gold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gold) · [Français](FR-UO-Topic-character-Part-2#uo-gold) · [Italiano](IT-UO-Topic-character-Part-2#uo-gold) · [Español](ES-UO-Topic-character-Part-2#uo-gold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gold) · [日本語](JA-UO-Topic-character-Part-2#uo-gold) · [한국어](KO-UO-Topic-character-Part-2#uo-gold)

<a name="uo-gold-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.Gold();
```

Lit la quantité d'or à partir du statut actuel du personnage.

<a name="uo-gold-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-gold-valeur-de-retour"></a>
### Valeur de retour

int/double est la somme non négative 0..4294967295. Jusqu'à 2147483647 inclus, int est renvoyé, au-dessus de double (Double), représentant exactement tout entier non signé de 32 bits. 0 signifie également qu'il n'y a actuellement aucun joueur non supprimé ni aucun montant reçu. Ce n'est pas bool, ID, le nombre de piles ou le contournement du sac à dos/banque.

<a name="uo-gold-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Lit le cache Player.Gold à partir de CharacterStatus (0x11). Le serveur détermine quel or est inclus dans son compteur ; l'équipe ne fouille pas les sacs et ne demande pas les soldes bancaires. Joueur non/détruit - 0 ; un cadeau fantôme peut maintenir un montant de statut.
- ReadGoldValue lit bridge.Gold une fois. L'ancien pont C# conserve la signature Int32 et transmet les bits UInt32. une conversion non vérifiée restaure la somme non signée ; un petit montant se transforme en int, un grand montant en double. Le bit le plus significatif ne rend plus le solde négatif. La conversion est locale, il n'y a pas de packages.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="uo-gold-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gold-1-retirer-le-montant-reçu---script-direct"></a>
#### 1. Retirer le montant reçu - script direct

**Paramètres et déroulement de l’exécution :**

- montant stocke un résultat ; Convert.ToString le formate pour le magazine. L’or n’est ni recherché, ni transporté, ni dépensé.

```csharp
var amount = UO.Gold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="uo-gold-2-fonction-complète-canafford-à-gros-prix---fonction-script"></a>
#### 2. Fonction complète CanAfford à gros prix - fonction script

**Paramètres et déroulement de l’exécution :**

- price=3000000000.0 est un exemple de prix, pas la limite. CanAfford(price) rejette un prix négatif ou aucun joueur, lit le montant une fois et renvoie bool : true ou false si montant >= prix. The amount itself is not bool. La fonction est entièrement définie ci-dessous.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.Gold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gold-3-observer-le-changement-déquilibre---classe-de-script"></a>
#### 3. Observer le changement d'équilibre - Classe de script

**Paramètres et déroulement de l’exécution :**

- before/after separates UO.Wait(500) milliseconds. différence=après-avant peut être négatif lorsque le solde diminue ; This is not a fixed unsigned counter overflow. Les mises à jour intermédiaires et les changements de personnages peuvent être manqués.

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
        var before = UO.Gold();
        await Delay(500);
        var after = UO.Gold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-hp"></a>
## UO.HP

[Українська](UO-Topic-character-Part-2#uo-hp) · [Русский](RU-UO-Topic-character-Part-2#uo-hp) · [English](EN-UO-Topic-character-Part-2#uo-hp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-hp) · [Français](FR-UO-Topic-character-Part-2#uo-hp) · [Italiano](IT-UO-Topic-character-Part-2#uo-hp) · [Español](ES-UO-Topic-character-Part-2#uo-hp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-hp) · [日本語](JA-UO-Topic-character-Part-2#uo-hp) · [한국어](KO-UO-Topic-character-Part-2#uo-hp)

<a name="uo-hp-signatures-c"></a>
### Signatures C#

```csharp
int UO.HP();
```

Lit l’état de santé actuel à partir du modèle local.

<a name="uo-hp-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-hp-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ Hits, pas le pourcentage et non bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="uo-hp-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="uo-hp-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-hp-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

<a name="uo-hp-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.HP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hp-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ce nom n'a pas de forme avec ID. ReadValue sans paramètres lit self ; les deux appels sont séparés par UO.Wait(1000). La comparaison de deux instantanés peut manquer des modifications intermédiaires.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.HP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-hidden"></a>
## UO.Hidden

[Українська](UO-Topic-character-Part-2#uo-hidden) · [Русский](RU-UO-Topic-character-Part-2#uo-hidden) · [English](EN-UO-Topic-character-Part-2#uo-hidden) · [Deutsch](DE-UO-Topic-character-Part-2#uo-hidden) · [Français](FR-UO-Topic-character-Part-2#uo-hidden) · [Italiano](IT-UO-Topic-character-Part-2#uo-hidden) · [Español](ES-UO-Topic-character-Part-2#uo-hidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-hidden) · [日本語](JA-UO-Topic-character-Part-2#uo-hidden) · [한국어](KO-UO-Topic-character-Part-2#uo-hidden)

<a name="uo-hidden-signatures-c"></a>
### Signatures C#

```csharp
int UO.Hidden();
int UO.Hidden(object? arg0);
```

Teste la furtivité du personnage.

<a name="uo-hidden-paramètres"></a>
### Paramètres

- `idText` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.
- `id` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-hidden-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsHidden, 0 n'a pas d'indicateur ou mobile est manquant. Il s'agit d'un drapeau de serveur, pas d'une visibilité derrière un mur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-hidden-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="uo-hidden-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-hidden-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.Hidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hidden-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Hidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hidden-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.Hidden();
        await Delay(500);
        var after = UO.Hidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-int"></a>
## UO.Int

[Українська](UO-Topic-character-Part-2#uo-int) · [Русский](RU-UO-Topic-character-Part-2#uo-int) · [English](EN-UO-Topic-character-Part-2#uo-int) · [Deutsch](DE-UO-Topic-character-Part-2#uo-int) · [Français](FR-UO-Topic-character-Part-2#uo-int) · [Italiano](IT-UO-Topic-character-Part-2#uo-int) · [Español](ES-UO-Topic-character-Part-2#uo-int) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-int) · [日本語](JA-UO-Topic-character-Part-2#uo-int) · [한국어](KO-UO-Topic-character-Part-2#uo-int)

<a name="uo-int-signatures-c"></a>
### Signatures C#

```csharp
int UO.Int();
```

Lit l'intelligence actuelle (Intelligence, INT) du personnage.

<a name="uo-int-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-int-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="uo-int-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Intelligence si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Noms de caractéristiques équivalents avec UO. et sans cela, non sensible à la casse : `Int Intelligence GetInt GetIntelligence`.

<a name="uo-int-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-int-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.Int();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-int-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Int();
    await Delay(1000);
    var after = UO.Int();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-int-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Int();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-intelligence"></a>
## UO.Intelligence

[Українська](UO-Topic-character-Part-2#uo-intelligence) · [Русский](RU-UO-Topic-character-Part-2#uo-intelligence) · [English](EN-UO-Topic-character-Part-2#uo-intelligence) · [Deutsch](DE-UO-Topic-character-Part-2#uo-intelligence) · [Français](FR-UO-Topic-character-Part-2#uo-intelligence) · [Italiano](IT-UO-Topic-character-Part-2#uo-intelligence) · [Español](ES-UO-Topic-character-Part-2#uo-intelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-intelligence) · [日本語](JA-UO-Topic-character-Part-2#uo-intelligence) · [한국어](KO-UO-Topic-character-Part-2#uo-intelligence)

<a name="uo-intelligence-signatures-c"></a>
### Signatures C#

```csharp
int UO.Intelligence();
```

Lit l'intelligence actuelle (Intelligence, INT) du personnage.

<a name="uo-intelligence-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-intelligence-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="uo-intelligence-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Intelligence si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Noms de caractéristiques équivalents avec UO. et sans cela, non sensible à la casse : `Int Intelligence GetInt GetIntelligence`.

<a name="uo-intelligence-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-intelligence-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-intelligence-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-intelligence-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isalive"></a>
## UO.IsAlive

[Українська](UO-Topic-character-Part-2#uo-isalive) · [Русский](RU-UO-Topic-character-Part-2#uo-isalive) · [English](EN-UO-Topic-character-Part-2#uo-isalive) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isalive) · [Français](FR-UO-Topic-character-Part-2#uo-isalive) · [Italiano](IT-UO-Topic-character-Part-2#uo-isalive) · [Español](ES-UO-Topic-character-Part-2#uo-isalive) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isalive) · [日本語](JA-UO-Topic-character-Part-2#uo-isalive) · [한국어](KO-UO-Topic-character-Part-2#uo-isalive)

<a name="uo-isalive-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsAlive();
int UO.IsAlive(object? arg0);
```

Vérifie la présence d'un objet sans signe de mort.

<a name="uo-isalive-paramètres"></a>
### Paramètres

- `value` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-isalive-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - le serial positif existe et n'est pas marqué comme mort. Le fameux item donne aussi 1 : ce n'est pas le filtre mobile. Un objet mort/manquant donne 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-isalive-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="uo-isalive-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isalive-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.IsAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isalive-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isalive-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isdead"></a>
## UO.IsDead

[Українська](UO-Topic-character-Part-2#uo-isdead) · [Русский](RU-UO-Topic-character-Part-2#uo-isdead) · [English](EN-UO-Topic-character-Part-2#uo-isdead) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isdead) · [Français](FR-UO-Topic-character-Part-2#uo-isdead) · [Italiano](IT-UO-Topic-character-Part-2#uo-isdead) · [Español](ES-UO-Topic-character-Part-2#uo-isdead) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isdead) · [日本語](JA-UO-Topic-character-Part-2#uo-isdead) · [한국어](KO-UO-Topic-character-Part-2#uo-isdead)

<a name="uo-isdead-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? arg0);
```

Vérifie la mort du personnage.

<a name="uo-isdead-paramètres"></a>
### Paramètres

- `ObjID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="uo-isdead-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsDead, 0 n'a aucun signe ou mobile est absent. HP=0 en soi ne signifie pas la mort.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-isdead-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="uo-isdead-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isdead-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.IsDead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isdead-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isdead-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isfemale"></a>
## UO.IsFemale

[Українська](UO-Topic-character-Part-2#uo-isfemale) · [Русский](RU-UO-Topic-character-Part-2#uo-isfemale) · [English](EN-UO-Topic-character-Part-2#uo-isfemale) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isfemale) · [Français](FR-UO-Topic-character-Part-2#uo-isfemale) · [Italiano](IT-UO-Topic-character-Part-2#uo-isfemale) · [Español](ES-UO-Topic-character-Part-2#uo-isfemale) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isfemale) · [日本語](JA-UO-Topic-character-Part-2#uo-isfemale) · [한국어](KO-UO-Topic-character-Part-2#uo-isfemale)

<a name="uo-isfemale-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsFemale(object? arg0);
```

Vérifie le signe du sexe féminin mobile.

<a name="uo-isfemale-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `MobID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="uo-isfemale-valeur-de-retour"></a>
### Valeur de retour

int 1 — le mobile chargé a l'attribut IsFemale. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-isfemale-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

<a name="uo-isfemale-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isfemale-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfemale-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ IsFemale. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfemale-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isflying"></a>
## UO.IsFlying

[Українська](UO-Topic-character-Part-2#uo-isflying) · [Русский](RU-UO-Topic-character-Part-2#uo-isflying) · [English](EN-UO-Topic-character-Part-2#uo-isflying) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isflying) · [Français](FR-UO-Topic-character-Part-2#uo-isflying) · [Italiano](IT-UO-Topic-character-Part-2#uo-isflying) · [Español](ES-UO-Topic-character-Part-2#uo-isflying) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isflying) · [日本語](JA-UO-Topic-character-Part-2#uo-isflying) · [한국어](KO-UO-Topic-character-Part-2#uo-isflying)

<a name="uo-isflying-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsFlying();
int UO.IsFlying(object? arg0);
```

Vérifie si le personnage vole actuellement. Ceci est généralement nécessaire pour Gargoyle : par exemple, avant de démarrer un itinéraire ou avant de demander l'autorisation d'un vol. Répond à la question « Mon personnage vole-t-il maintenant ? » sans argument. La commande lit uniquement l'état : elle ne permet pas de voler, d'atterrir ou de déplacer le personnage.

<a name="uo-isflying-paramètres"></a>
### Paramètres

- `value` - Caractère serial facultatif : nombre, chaîne hexadécimale, self, lasttarget ou nom stocké via UO.AddObject. Sans argument, votre personnage est utilisé. Il s'agit de ID du mobile spécifique, pas de graphic/type et non de la coordonnée de Z. Un nom inconnu, un mobile manquant/supprimé ou un élément donne 0.

<a name="uo-isflying-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsFlying, 0 n'a pas d'indicateur ou mobile est manquant. L'altitude Z en elle-même ne signifie pas un vol.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-isflying-comportement"></a>
### Comportement

- La principale application du jeu est le vol de Gargoyle. Cependant, le getter ne vérifie pas la course : dans ce client, il lit le bit 0x04 du mobile avec la version de protocole 7.0.0.0 et plus récente. Sur l'ancien protocole, il renvoie 0. Se tenir sur un toit, un Z élevé, des animations d'ailes ou la course de gargouilles elle-même ne sont pas des preuves de vol activées.
- Il existe un UO.ToggleFly() distinct pour changer d'état : il envoie une demande de commutation plutôt qu'une commande "allumer". Si vous êtes déjà en vol, un appel répété demande l'atterrissage. Le serveur peut échouer ; après y avoir été invité, relisez Flying avec une attente limitée. false est également possible sans personnage/données disponibles, alors vérifiez Connected avant de jouer l'action.
- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="uo-isflying-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isflying-1-vérifier-le-mode-avant-la-prochaine-étape-de-script---script-direct"></a>
#### 1. Vérifier le mode avant la prochaine étape de script - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. true est égal à 1, false est égal à 0 ; si UO.Flying() { ... } est acceptable. Cet exemple ne change rien.

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isflying-2-vérifier-le-caractère-précédemment-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le caractère précédemment sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- ReadState(obj) prend serial/alias et renvoie l'état. La définition complète est ci-dessous ; l'absence d'objet est traitée avant la lecture. Le caractère de quelqu'un d'autre est également vérifié par rapport aux données déjà reçues par le client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isflying-3-demandez-un-vol-une-fois-et-attendez-le-résultat---classe-de-scénario"></a>
#### 3. Demandez un vol une fois et attendez le résultat - classe de scénario

**Paramètres et déroulement de l’exécution :**

- L'exemple concerne votre Gargouille sur un serveur prenant en charge le vol. EnsureFlight(timeoutMs) renvoie 1/true si un vol est observé, sinon 0/false. 2000 — limite d'attente en millisecondes ; vérifie toutes les 50 ms. Si vous êtes déjà en vol, ToggleFly n'est pas appelé. Au maximum une demande est envoyée, puis l'état de la réponse est vérifié. Le délai de pause/planification du script peut augmenter le temps réel.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
