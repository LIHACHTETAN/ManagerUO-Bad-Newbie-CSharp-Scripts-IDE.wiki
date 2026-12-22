# Commandes UO 12

<a name="entry-api-uo-getmaxstam"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxstam) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxstam) · [English](EN-UO-Commands-10#entry-api-uo-getmaxstam) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxstam) · [Français](FR-UO-Commands-12#entry-api-uo-getmaxstam) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxstam) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxstam) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxstam) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxstam) · [한국어](KO-UO-Commands-12#entry-api-uo-getmaxstam)

<a name="entry-api-uo-getmaxstam-uogetmaxstam"></a>
## UO.GetMaxStam

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmaxstam-signatures-c"></a>
### Signatures C

```csharp
int UO.GetMaxStam();
dynamic UO.GetMaxStam(object? objID);
```

Lit l'endurance maximale du modèle local.

<a name="entry-api-uo-getmaxstam-paramètres"></a>
### Paramètres

- `objID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-getmaxstam-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ StaminaMax, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="entry-api-uo-getmaxstam-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="entry-api-uo-getmaxstam-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmaxstam-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxstam-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxstam-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getmaxstam-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — objet précédemment sélectionné ; Exists vérifie la disponibilité. obj est le seul paramètre de ReadValue. La fonction renvoie le numéro de commande inchangé et est donné dans son intégralité.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxstam-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmaxstam-uogetmaxstam--uogetmaxstam"></a>
#### `UO.GetMaxStam()` — `UO.GetMaxStam()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStam]`](FR-Runtime-Helpers-5#helper-58123b27b6ce1d07).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](FR-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getmaxstam-uogetmaxstamobjid--uogetmaxstamany"></a>
#### `UO.GetMaxStam(objID)` — `UO.GetMaxStam(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-23e6ac3843073b71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](FR-Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxstamina"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxstamina) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxstamina) · [English](EN-UO-Commands-10#entry-api-uo-getmaxstamina) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxstamina) · [Français](FR-UO-Commands-12#entry-api-uo-getmaxstamina) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxstamina) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxstamina) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxstamina) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxstamina) · [한국어](KO-UO-Commands-12#entry-api-uo-getmaxstamina)

<a name="entry-api-uo-getmaxstamina-uogetmaxstamina"></a>
## UO.GetMaxStamina

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmaxstamina-signatures-c"></a>
### Signatures C

```csharp
int UO.GetMaxStamina();
```

Lit l'endurance maximale du modèle local.

<a name="entry-api-uo-getmaxstamina-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getmaxstamina-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ StaminaMax, pas un pourcentage ou bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="entry-api-uo-getmaxstamina-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="entry-api-uo-getmaxstamina-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmaxstamina-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxstamina-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxstamina-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getmaxstamina-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxstamina-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmaxstamina-uogetmaxstamina--uogetmaxstamina"></a>
#### `UO.GetMaxStamina()` — `UO.GetMaxStamina()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStamina]`](FR-Runtime-Helpers-F#helper-fee04bd9e5187916).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](FR-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxweight"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxweight) · [Русский](RU-UO-Commands-14#entry-api-uo-getmaxweight) · [English](EN-UO-Commands-10#entry-api-uo-getmaxweight) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxweight) · [Français](FR-UO-Commands-12#entry-api-uo-getmaxweight) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxweight) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxweight) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxweight) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxweight) · [한국어](KO-UO-Commands-12#entry-api-uo-getmaxweight)

<a name="entry-api-uo-getmaxweight-uogetmaxweight"></a>
## UO.GetMaxWeight

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmaxweight-signatures-c"></a>
### Signatures C

```csharp
int UO.GetMaxWeight();
```

Lit le compteur de statut de votre personnage : poids maximum en pierres.

<a name="entry-api-uo-getmaxweight-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getmaxweight-valeur-de-retour"></a>
### Valeur de retour

int — poids maximum en pierres, 0..65535 dans le modèle client. 0 peut être une valeur réelle, aucune donnée ou un joueur manquant/détruit. Il s'agit de quantité, pas de bool, ID ou de type : 1 signifie une unité, pas de succès. La commande ne parcourt pas les objets et ne renvoie pas de tableau.

<a name="entry-api-uo-getmaxweight-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.WeightMax si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- MaxWeight lit le cache WeightMax. Le statut natif type >= 5 fixe la limite du serveur à UInt16, même si elle est égale à 0. L'ancien statut étendu le calcule une fois à réception : protocole UO >= 5.0.0a - 7 * floor(Strength / 2) + 40; le plus ancien est Strength * 4 + 25. Le résultat est enregistré sous UInt16 ; les valeurs extrêmes sont enveloppées modulo 65536. Strength=101 donne respectivement 390 ou 429. Lors de la modification de Strength séparément, le getter lui-même ne recalcule pas la limite.
- CharacterStatus vérifie le corps requis avant la mise à jour. Weight est disponible dans son propre statut étendu, slots - de type 3, Luck - de type 4, serveur WeightMax - de type 5. Un package compact/ancien sans compteur optionnel quitte son cache précédent. Le nouveau Player repart de zéro ; l'appel ne prouve pas la réception d'un nouveau statut.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="entry-api-uo-getmaxweight-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmaxweight-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetMaxWeight();
UO.Print("GetMaxWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxweight-1-afficher-le-compteur-enregistré---script-direct"></a>
#### 1. Afficher le compteur enregistré - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke un appel sans argument à son propre caractère ; Convert.ToString formate le numéro du journal sans changer sa signification.

```csharp
var value = UO.GetMaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxweight-2-observer-le-changement---fonction-de-script"></a>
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

<a name="entry-api-uo-getmaxweight-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- CanCarry(extra) obtient un poids supplémentaire en pierres ; 10 est un exemple, pas le nombre de piles. Rejette les extras négatifs, aucun joueur ou maximum <= 0, lit le poids et la limite actuels, puis renvoie bool : true ou false par extra <= maximum - courant. La soustraction évite le débordement de courant + supplémentaire. En cas de surcharge, le résultat est false même pour extra=0. Il s'agit d'une évaluation locale, pas d'une résolution de serveur ; les lectures ne sont pas atomiques et le poids nul peut être inconnu.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxweight-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmaxweight-uogetmaxweight--uogetmaxweight"></a>
#### `UO.GetMaxWeight()` — `UO.GetMaxWeight()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`](FR-Runtime-Helpers-7#helper-71dd229996974103).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](FR-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmenuitems"></a>

[Українська](UO-Commands-13#entry-api-uo-getmenuitems) · [Русский](RU-UO-Commands-14#entry-api-uo-getmenuitems) · [English](EN-UO-Commands-10#entry-api-uo-getmenuitems) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmenuitems) · [Français](FR-UO-Commands-12#entry-api-uo-getmenuitems) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmenuitems) · [Español](ES-UO-Commands-11#entry-api-uo-getmenuitems) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmenuitems) · [日本語](JA-UO-Commands-12#entry-api-uo-getmenuitems) · [한국어](KO-UO-Commands-12#entry-api-uo-getmenuitems)

<a name="entry-api-uo-getmenuitems-uogetmenuitems"></a>
## UO.GetMenuItems

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmenuitems-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetMenuItems(object? caption);
```

Lit les éléments de l'ancien menu du serveur déjà ouvert.

<a name="entry-api-uo-getmenuitems-paramètres"></a>
### Paramètres

- `caption` — Sous-chaîne du titre de l'ancien menu du serveur ; recherchez OrdinalIgnoreCase. Une ligne vide correspond à n'importe quel en-tête.

<a name="entry-api-uo-getmenuitems-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes. Lignes de nom/description de l'article GetBadNewbieItems. L'absence d'un menu approprié entraîne un tableau vide.

<a name="entry-api-uo-getmenuitems-comportement"></a>
### Comportement

- Le dernier menu non supprimé avec la sous-chaîne de titre correspondante est sélectionné. La commande n'ouvre pas le menu, ne place pas de crochet et ne sélectionne pas d'élément. Ce n'est pas un menu contextuel ou un aperçu de serveur ordinaire.
- L'ordre correspond aux points du modèle. La liste est un instantané ; les modifications de menu ultérieures ne mettent pas à jour la matrice enregistrée.

<a name="entry-api-uo-getmenuitems-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmenuitems-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmenuitems-1-afficher-tous-les-éléments---script-direct"></a>
#### 1. Afficher tous les éléments - script direct

**Paramètres et déroulement de l’exécution :**

- Un tableau vide est protégé contre les boucles.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getmenuitems-2-le-premier-point-est-la-fonction-script"></a>
#### 2. Le premier point est la fonction script

**Paramètres et déroulement de l’exécution :**

- L'index 0 est lu uniquement après vérification de la taille.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmenuitems-3-enregistrer-linstantané-avant-de-fermer---classe-de-script"></a>
#### 3. Enregistrer l'instantané avant de fermer - Classe de script

**Paramètres et déroulement de l’exécution :**

- La baie reste disponible après l'annulation du menu du serveur.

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmenuitems-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmenuitems-uogetmenuitemscaption--uogetmenuitemsany"></a>
#### `UO.GetMenuItems(caption)` — `UO.GetMenuItems(Any)`

**Paramètres:** `caption` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-6d2cfed2c462cfe9).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](FR-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmenuitemsex"></a>

[Українська](UO-Commands-13#entry-api-uo-getmenuitemsex) · [Русский](RU-UO-Commands-14#entry-api-uo-getmenuitemsex) · [English](EN-UO-Commands-11#entry-api-uo-getmenuitemsex) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmenuitemsex) · [Français](FR-UO-Commands-12#entry-api-uo-getmenuitemsex) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmenuitemsex) · [Español](ES-UO-Commands-11#entry-api-uo-getmenuitemsex) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmenuitemsex) · [日本語](JA-UO-Commands-12#entry-api-uo-getmenuitemsex) · [한국어](KO-UO-Commands-12#entry-api-uo-getmenuitemsex)

<a name="entry-api-uo-getmenuitemsex-uogetmenuitemsex"></a>
## UO.GetMenuItemsEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmenuitemsex-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetMenuItemsEx(object? caption);
```

Lit les éléments de l'ancien menu du serveur déjà ouvert.

<a name="entry-api-uo-getmenuitemsex-paramètres"></a>
### Paramètres

- `caption` — Sous-chaîne du titre de l'ancien menu du serveur ; recherchez OrdinalIgnoreCase. Une ligne vide correspond à n'importe quel en-tête.

<a name="entry-api-uo-getmenuitemsex-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes. Chaînes graphicHex|hueHex|index|name, par exemple 0x0001|0x0000|1|choice. L'absence d'un menu approprié entraîne un tableau vide.

<a name="entry-api-uo-getmenuitemsex-comportement"></a>
### Comportement

- Le dernier menu non supprimé avec la sous-chaîne de titre correspondante est sélectionné. La commande n'ouvre pas le menu, ne place pas de crochet et ne sélectionne pas d'élément. Ce n'est pas un menu contextuel ou un aperçu de serveur ordinaire.
- L'ordre correspond aux points du modèle. La liste est un instantané ; les modifications de menu ultérieures ne mettent pas à jour la matrice enregistrée.

<a name="entry-api-uo-getmenuitemsex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmenuitemsex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmenuitemsex-1-afficher-tous-les-éléments---script-direct"></a>
#### 1. Afficher tous les éléments - script direct

**Paramètres et déroulement de l’exécution :**

- Un tableau vide est protégé contre les boucles.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getmenuitemsex-2-le-premier-point-est-la-fonction-script"></a>
#### 2. Le premier point est la fonction script

**Paramètres et déroulement de l’exécution :**

- L'index 0 est lu uniquement après vérification de la taille.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmenuitemsex-3-enregistrer-linstantané-avant-de-fermer---classe-de-script"></a>
#### 3. Enregistrer l'instantané avant de fermer - Classe de script

**Paramètres et déroulement de l’exécution :**

- La baie reste disponible après l'annulation du menu du serveur.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmenuitemsex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmenuitemsex-uogetmenuitemsexcaption--uogetmenuitemsexany"></a>
#### `UO.GetMenuItemsEx(caption)` — `UO.GetMenuItemsEx(Any)`

**Paramètres:** `caption` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-fba3d54c9d334e2a).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](FR-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmobile"></a>

[Українська](UO-Commands-13#entry-api-uo-getmobile) · [Русский](RU-UO-Commands-14#entry-api-uo-getmobile) · [English](EN-UO-Commands-11#entry-api-uo-getmobile) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmobile) · [Français](FR-UO-Commands-12#entry-api-uo-getmobile) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmobile) · [Español](ES-UO-Commands-11#entry-api-uo-getmobile) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmobile) · [日本語](JA-UO-Commands-12#entry-api-uo-getmobile) · [한국어](KO-UO-Commands-12#entry-api-uo-getmobile)

<a name="entry-api-uo-getmobile-uogetmobile"></a>
## UO.GetMobile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmobile-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetMobile(object? id);
```

Collecte un enregistrement compact des propriétés une par une ID.

<a name="entry-api-uo-getmobile-paramètres"></a>
### Paramètres

- `id` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

<a name="entry-api-uo-getmobile-valeur-de-retour"></a>
### Valeur de retour

Tableau de 9 champs : [0] int serial, [1] string nom, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notoriété, [8] int direction 0..7. Pour l'inconnu ID le tableau a également des champs 9 : le ID passé est stocké, le nom est vide, les propriétés numériques indisponibles sont 0. Ce n'est pas un enregistrement Pascal complet de TMobile.

<a name="entry-api-uo-getmobile-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Avoir neuf champs ne confirme pas l'existence du personnage ; utilisez Exists. La commande elle-même ne vérifie pas que ID appartient à Mobile. Le nom/les coordonnées de l'élément et les propriétés de zéro caractère peuvent être renvoyées.
- HP/MaxHP d'un autre caractère dépend de l'échelle envoyée par le serveur. Z est la hauteur, pas la couche d'équipement.

<a name="entry-api-uo-getmobile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmobile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetMobile("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmobile-1-lisez-le-nom-et-la-santé-de-votre-personnage---script-direct"></a>
#### 1. Lisez le nom et la santé de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ID=self. [1] est le nom, [5]/[6] sont le HP actuel et maximum, pas Mana.
- Le tableau a corrigé neuf champs. Un nom vide et 0/0 sont possibles avant d'entrer dans le monde.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

<a name="entry-api-uo-getmobile-2-lire-les-coordonnées-du-personnage-sélectionné---fonction-script"></a>
#### 2. Lire les coordonnées du personnage sélectionné - fonction script

**Paramètres et déroulement de l’exécution :**

- lasttarget doit pointer vers le personnage. [2]/[3]/[4] - X/Y/Z du monde.
- Tout d'abord, la présence de l'objet est vérifiée. Si la cible est un objet dans le sac, les coordonnées font référence à son gump.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmobile-3-vérifier-létat-de-la-classe-de-script-mobile-sélectionnée"></a>
#### 3. Vérifier l'état de la classe de script Mobile sélectionnée

**Paramètres et déroulement de l’exécution :**

- [7] - valeur de notoriété, [8] - direction 0..7. Aucun champ n'est un type.
- La commande lit les données connues, ne dirige pas le personnage et ne change pas de mode de combat.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmobile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmobile-uogetmobileid--uogetmobileany"></a>
#### `UO.GetMobile(id)` — `UO.GetMobile(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-af1b3c5f8d25a804).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](FR-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](FR-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](FR-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](FR-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmobile":

                {

                    int id = Arg(0);

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),

                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),

                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))

                    });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmobiles"></a>

[Українська](UO-Commands-14#entry-api-uo-getmobiles) · [Русский](RU-UO-Commands-14#entry-api-uo-getmobiles) · [English](EN-UO-Commands-11#entry-api-uo-getmobiles) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmobiles) · [Français](FR-UO-Commands-12#entry-api-uo-getmobiles) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmobiles) · [Español](ES-UO-Commands-11#entry-api-uo-getmobiles) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmobiles) · [日本語](JA-UO-Commands-12#entry-api-uo-getmobiles) · [한국어](KO-UO-Commands-12#entry-api-uo-getmobiles)

<a name="entry-api-uo-getmobiles-uogetmobiles"></a>
## UO.GetMobiles

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmobiles-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetMobiles();
dynamic UO.GetMobiles(object? distance);
dynamic UO.GetMobiles(object? distance, object? notoriety);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly, object? visibleOnly);
```

Obtient un tableau ID de caractères chargés correspondants/NPC. Il est nécessaire lorsque le script doit vérifier plusieurs cibles, sélectionner la sienne, calculer l'environnement ou ajouter sa propre condition avant une action.

<a name="entry-api-uo-getmobiles-paramètres"></a>
### Paramètres

- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `notoriety` — Statut de la relation avec le personnage reçu du serveur : 0 — inconnu, 1 — Innocent, 2 — Allié, 3 — Gris, 4 — Criminel, 5 — Ennemi, 6 — Meurtrier, 7 - Invulnérable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres - l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne l'ennemi plutôt que de sélectionner automatiquement n'importe quel NPC/monstre ; les valeurs réelles dépendent du serveur.
- `body` - Graphique du corps du personnage/NPC, pas ID d'un personnage spécifique et non type de l'armure portée. Un nombre, une chaîne hexadécimale, la chaîne "0x0190|0x0191" ou un tableau de nombres. 0x0190 (400) - mâle humain ; 0x0191 (401) - femme humaine. Le masque unit les deux corps. La liste n'inclut pas automatiquement d'autres races, fantômes ou transformations ; tableau des types de corps graphiques standard. Un nombre négatif (-1 par défaut), 0xFFFF, "any", une chaîne vide ou un tableau vide seul - n'importe quel corps. Un texte inconnu sans numéro valide produit un résultat vide.
- `maxZ` — Abs maximum (Z de la cible - Z du propre personnage), inclus, en unités Z du monde. Il ne s'agit pas du nombre d'étages ou de cellules X/Y. maxZ=4 avec le joueur Z 10 autorise la cible Z 6..14 ; 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, un Z égal peut éliminer la cible souhaitée. Même une petite différence de Z ne prouve pas l’accessibilité du sol.
- `nearest` - true/1 trie le tableau de près à loin, puis par serial s'il est égal. false/0 préserve la commande client par défaut. Il ne s'agit pas d'un rayon supplémentaire ou d'une sélection d'un objet.
- `includeSelf` - true/1 vous permet d'activer self si tous les autres filtres et Ignore le permettent. false/0 exclut self par défaut. L'inclusion ne garantit pas la présence de self dans le résultat.
- `aliveOnly` - true/1 exclut les mobiles avec IsDead != 0 ; false/0 n'ajoute pas cette condition par défaut. Ne pas comparer HP à zéro, ne pas rechercher d'objets cadavres et ne pas garantir que la cible restera en vie après avoir été invoquée.
- `visibleOnly` - true/1 nécessite IsVisible=1 selon l'état actuel de ClassicUO ; false/0 n'ajoute pas de condition par défaut. Il s'agit de la visibilité de l'objet chargé pour le client, et non d'une vérification du mur/de la ligne de vue. Pour la vérification géométrique, il existe un UO.CheckLOS séparé avec des coordonnées ; le serveur peut toujours rejeter l'action.

<a name="entry-api-uo-getmobiles-valeur-de-retour"></a>
### Valeur de retour

Tableau<int> - serial mobiles. Un tableau vide signifie qu’il n’y a aucune correspondance ; vérifiez ArrayLength avant les cibles[0]. Pas body/type, pas total HP, pas 1/0. La forme sans argument s'applique toujours FindDistance/FindVertical/Ignore et exclut self.

<a name="entry-api-uo-getmobiles-comportement"></a>
### Comportement

- Recherche locale : uniquement les mobiles déjà téléchargés. Ignore est pris en compte ; self est exclu, à l'exception du includeSelf=true explicite dans les commandes qui le prennent en charge. Les conteneurs et les objets ne sont pas mobiles.
- Les conditions s'appliquent ensemble (AND). Les alternatives valides au sein de body/notoriété sont combinées via OR. La recherche ne change pas FindItem, FindCount et GetFoundItems.
- Dans body/notoriété, le masque avec les numéros valides utilise ceux-ci : "any|5" le limite toujours à 5. Les éléments vides/invalides à côté des nombres valides sont ignorés. Sans restriction, passez -1 séparément. Ne portez pas cette règle à classMask : le nom de classe inconnu rejette la liste entière.
- Les équipes n'ouvrent pas de zone du monde, ne courent pas vers le but et ne vérifient pas la praticabilité du parcours. Entre la sélection et le traitement par le serveur, l'état du monde peut changer.
- La transmission de true et 1 est équivalente pour les drapeaux, false et 0 également. D'autres nombres non nuls sont également convertis en true, mais 8/9 ne sont pas des modes séparés ; utilisez clair true/false.
- Les arguments de position 0..8 sont pris en charge. classMask et la couleur ne sont pas présents dans cette commande ; ne reportez pas ici l'ordre des arguments AttackNearest.
- Tableau - instantané ID. La cible peut disparaître plus tard ; revérifiez Exists s'il y a eu une attente entre la recherche et l'action. Rien n’attaque tout seul.

<a name="entry-api-uo-getmobiles-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmobiles-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetMobiles(5, 2, -1, 8, true, false, true, true);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmobiles-1-sélectionnez-lallié-le-plus-proche-et-activez-le-suivi---script-direct"></a>
#### 1. Sélectionnez l'allié le plus proche et activez le suivi - script direct

**Paramètres et déroulement de l’exécution :**

- nearestFirst=true fait des alliés[0] l'allié le plus proche. Follow inclut la marche en arrière-plan ; arrête UO.Follow(0). Le nom/la classe de l'allié n'est pas déterminé par cette commande.

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmobiles-2-comptez-les-cibles-dangereuses-et-sélectionnez-une-action-en-fonction-de-leur-nombre---fonction-script"></a>
#### 2. Comptez les cibles dangereuses et sélectionnez une action en fonction de leur nombre - fonction script

**Paramètres et déroulement de l’exécution :**

- Ici le plus proche=false convient : le compteur est important. ArrayLength est le nombre de mobiles, pas le nombre d'éléments dans la pile. Alarm imprime un avis dans le journal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true);
    var count = ArrayLength(enemies);
    if (Truth(count == 1))
    {
        UO.Attack(enemies[0]);
    }
    else if (Truth(count > 1))
    {
        UO.Alarm();
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmobiles-3-liste-sur-la-même-cellule-et-hauteur-y-compris-elle-même---classe-de-script"></a>
#### 3. Liste sur la même cellule et hauteur, y compris elle-même - classe de script

**Paramètres et déroulement de l’exécution :**

- distance=0 - identique X/Y, maxZ=0 - identique Z. body est limité à deux graphic. includeSelf=true autorise self, mais il doit toujours correspondre à body et aliveOnly. L'exemple rapporte d'autres caractères sur le même carré.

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
        var sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false);
        var i = 0;
        var others = 0;
        while (Truth(i < ArrayLength(sameCell)))
        {
            if (Truth(sameCell[i] != UO.GetSerial("self")))
            {
                others += 1;
            }

            i += 1;
        }

        if (Truth(others > 0))
        {
            UO.Alarm();
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmobiles-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmobiles-uogetmobiles--uogetmobiles"></a>
#### `UO.GetMobiles()` — `UO.GetMobiles()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance--uogetmobilesany"></a>
#### `UO.GetMobiles(distance)` — `UO.GetMobiles(Any)`

**Paramètres:** `distance` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance-notoriety--uogetmobilesanyany"></a>
#### `UO.GetMobiles(distance, notoriety)` — `UO.GetMobiles(Any,Any)`

**Paramètres:** `distance` (Any), `notoriety` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance-notoriety-body--uogetmobilesanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body)` — `UO.GetMobiles(Any,Any,Any)`

**Paramètres:** `distance` (Any), `notoriety` (Any), `body` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz--uogetmobilesanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ)` — `UO.GetMobiles(Any,Any,Any,Any)`

**Paramètres:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest--uogetmobilesanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest)` — `UO.GetMobiles(Any,Any,Any,Any,Any)`

**Paramètres:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself--uogetmobilesanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly--uogetmobilesanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="entry-api-uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly-visibleonly--uogetmobilesanyanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly, visibleOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](FR-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](FR-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmultiallparts"></a>

[Українська](UO-Commands-14#entry-api-uo-getmultiallparts) · [Русский](RU-UO-Commands-14#entry-api-uo-getmultiallparts) · [English](EN-UO-Commands-11#entry-api-uo-getmultiallparts) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmultiallparts) · [Français](FR-UO-Commands-12#entry-api-uo-getmultiallparts) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmultiallparts) · [Español](ES-UO-Commands-11#entry-api-uo-getmultiallparts) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmultiallparts) · [日本語](JA-UO-Commands-12#entry-api-uo-getmultiallparts) · [한국어](KO-UO-Commands-12#entry-api-uo-getmultiallparts)

<a name="entry-api-uo-getmultiallparts-uogetmultiallparts"></a>
## UO.GetMultiAllParts

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmultiallparts-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetMultiAllParts(object? multiID);
```

Lit les enregistrements d'un composant d'une maison.

<a name="entry-api-uo-getmultiallparts-paramètres"></a>
### Paramètres

- `multiID` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type. Il devrait y avoir ID chargé à la maison dans HouseManager.

<a name="entry-api-uo-getmultiallparts-valeur-de-retour"></a>
### Valeur de retour

Tableau<Array<int>>. Chaque ligne contient 9 champs : [0] graphic/type composants, [1] hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage X du multi, [6] multiOffsetY - décalage Y, [7] multiOffsetZ - décalage Z, [8] multiSerial - serial à la maison. Aucun composant - tableau vide. Le graphique n'est pas ID ; Les différents composants statiques n'ont pas ici leur propre serial.

<a name="entry-api-uo-getmultiallparts-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les composants connus et non supprimés HouseManager sont renvoyés. Les cartes statiques et les terrains séparés ne sont pas inclus dans cette liste. Les lignes sont un instantané ; l'ordre fixe ou le tri Z n'est pas promis.

<a name="entry-api-uo-getmultiallparts-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmultiallparts-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

```csharp
var multis = (object?[])UO.GetMultis();
if (multis.Length > 0) {
    var parts = (object?[])UO.GetMultiAllParts(multis[0]);
    UO.Print("Parts: " + parts.Length);
}
```

<a name="entry-api-uo-getmultiallparts-1-compter-les-composants---script-direct"></a>
#### 1. Compter les composants - script direct

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, une maison chargée est sélectionnée.
- La longueur est le nombre de composants, et non leur hauteur ou le nombre de maisons.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmultiallparts-2-lire-graphic-et-position-du-premier-composant---fonction-de-script"></a>
#### 2. Lire graphic et position du premier composant - fonction de script

**Paramètres et déroulement de l’exécution :**

- parts[0] est la première ligne du tableau. Son [0] - type, [2]/[3]/[4] - monde X/Y/Z.
- Les indices [5]/[6]/[7] contiennent à la place des décalages relatifs.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmultiallparts-3-composants-traverse-et-propriétaires-de-sortie---classe-de-script"></a>
#### 3. Composants Traverse et propriétaires de sortie - Classe de script

**Paramètres et déroulement de l’exécution :**

- [8] est serial à la maison, [7] est le décalage des composants Z.
- Ne transmettez pas part[0] à une commande attendant serial à la maison : c'est graphic d'un composant distinct.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmultiallparts-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmultiallparts-uogetmultiallpartsmultiid--uogetmultiallpartsany"></a>
#### `UO.GetMultiAllParts(multiID)` — `UO.GetMultiAllParts(Any)`

**Paramètres:** `multiID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a77295c6341adaf1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`](FR-Runtime-Helpers-B#helper-b43c0e81f545fcfc): `bridge.GetMultiAllParts(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmultiallparts":

                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmultipartsatposition"></a>

[Українська](UO-Commands-14#entry-api-uo-getmultipartsatposition) · [Русский](RU-UO-Commands-14#entry-api-uo-getmultipartsatposition) · [English](EN-UO-Commands-11#entry-api-uo-getmultipartsatposition) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmultipartsatposition) · [Français](FR-UO-Commands-12#entry-api-uo-getmultipartsatposition) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmultipartsatposition) · [Español](ES-UO-Commands-11#entry-api-uo-getmultipartsatposition) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmultipartsatposition) · [日本語](JA-UO-Commands-12#entry-api-uo-getmultipartsatposition) · [한국어](KO-UO-Commands-12#entry-api-uo-getmultipartsatposition)

<a name="entry-api-uo-getmultipartsatposition-uogetmultipartsatposition"></a>
## UO.GetMultiPartsAtPosition

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmultipartsatposition-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetMultiPartsAtPosition(object? x, object? y);
```

Lit les composants des maisons dans la cellule mondiale spécifiée.

<a name="entry-api-uo-getmultipartsatposition-paramètres"></a>
### Paramètres

- `x` — Coordonnée mondiale X de la cellule actuelle de la carte, pas le décalage à l'intérieur de la maison.
- `y` — Coordonnée mondiale Y de la cellule. Les composants de toutes les maisons chargées dans cette cellule, à toutes les hauteurs Z, sont renvoyés.

<a name="entry-api-uo-getmultipartsatposition-valeur-de-retour"></a>
### Valeur de retour

Tableau<Array<int>>. Chaque ligne contient 9 champs : [0] graphic/type composants, [1] hue, [2] monde X, [3] monde Y, [4] monde Z, [5] multiOffsetX - décalage X du multi, [6] multiOffsetY - décalage Y, [7] multiOffsetZ - décalage Z, [8] multiSerial - serial à la maison. Aucun composant - tableau vide. Le graphique n'est pas ID ; Les différents composants statiques n'ont pas ici leur propre serial.

<a name="entry-api-uo-getmultipartsatposition-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les composants connus et non supprimés HouseManager sont renvoyés. Les cartes statiques et les terrains séparés ne sont pas inclus dans cette liste. Les lignes sont un instantané ; l'ordre fixe ou le tri Z n'est pas promis.

<a name="entry-api-uo-getmultipartsatposition-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmultipartsatposition-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmultipartsatposition-1-compter-les-composants---script-direct"></a>
#### 1. Compter les composants - script direct

**Paramètres et déroulement de l’exécution :**

- X/Y - la position actuelle du personnage.
- La longueur est le nombre de composants, et non leur hauteur ou le nombre de maisons.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getmultipartsatposition-2-lire-graphic-et-position-du-premier-composant---fonction-de-script"></a>
#### 2. Lire graphic et position du premier composant - fonction de script

**Paramètres et déroulement de l’exécution :**

- parts[0] est la première ligne du tableau. Son [0] - type, [2]/[3]/[4] - monde X/Y/Z.
- Les indices [5]/[6]/[7] contiennent à la place des décalages relatifs.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmultipartsatposition-3-composants-traverse-et-propriétaires-de-sortie---classe-de-script"></a>
#### 3. Composants Traverse et propriétaires de sortie - Classe de script

**Paramètres et déroulement de l’exécution :**

- [8] est serial à la maison, [7] est le décalage des composants Z.
- Ne transmettez pas part[0] à une commande attendant serial à la maison : c'est graphic d'un composant distinct.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmultipartsatposition-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmultipartsatposition-uogetmultipartsatpositionx-y--uogetmultipartsatpositionanyany"></a>
#### `UO.GetMultiPartsAtPosition(x, y)` — `UO.GetMultiPartsAtPosition(Any,Any)`

**Paramètres:** `x` (Any), `y` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a5a455f20bc891e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`](FR-Runtime-Helpers-D#helper-db7518b811eda830): `bridge.GetMultiPartsAtPosition(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmultipartsatposition":

                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmultis"></a>

[Українська](UO-Commands-14#entry-api-uo-getmultis) · [Русский](RU-UO-Commands-14#entry-api-uo-getmultis) · [English](EN-UO-Commands-11#entry-api-uo-getmultis) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmultis) · [Français](FR-UO-Commands-12#entry-api-uo-getmultis) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmultis) · [Español](ES-UO-Commands-11#entry-api-uo-getmultis) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmultis) · [日本語](JA-UO-Commands-12#entry-api-uo-getmultis) · [한국어](KO-UO-Commands-12#entry-api-uo-getmultis)

<a name="entry-api-uo-getmultis-uogetmultis"></a>
## UO.GetMultis

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getmultis-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetMultis();
```

Liste des objets chargés reconnus par le client comme home/multi.

<a name="entry-api-uo-getmultis-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getmultis-valeur-de-retour"></a>
### Valeur de retour

Array<int> est serial d'éléments du monde pour lesquels IsHouse renvoie 1. Un tableau vide s'il n'existe pas de tels objets. Il s'agit de maisons ID, pas d'une liste de composants graphiques, ni de coordonnées, ni d'une liste de toutes les maisons sur le serveur.

<a name="entry-api-uo-getmultis-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les données sont lues à partir des éléments du monde chargés. Pour les composants d'une maison, utilisez GetMultiAllParts(serial).

<a name="entry-api-uo-getmultis-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getmultis-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetMultis();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmultis-1-obtenir-la-taille-de-la-liste---script-direct"></a>
#### 1. Obtenir la taille de la liste - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; Les éléments maison/multi chargés sont sélectionnés.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas le montant du montant en piles. La liste vide donne 0.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getmultis-2-parcourez-tous-les-éléments-trouvés-id---fonction-de-script"></a>
#### 2. Parcourez tous les éléments trouvés ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; Les éléments maison/multi chargés sont sélectionnés.
- items[i] — numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMultis();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmultis-3-vérifier-le-premier-enregistrement-avant-de-lire---classe-de-script"></a>
#### 3. Vérifier le premier enregistrement avant de lire - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; Les éléments maison/multi chargés sont sélectionnés.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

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
        var items = UO.GetMultis();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmultis-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getmultis-uogetmultis--uogetmultis"></a>
#### `UO.GetMultis()` — `UO.GetMultis()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b365aecac816c8c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](FR-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](FR-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getname"></a>

[Українська](UO-Commands-14#entry-api-uo-getname) · [Русский](RU-UO-Commands-14#entry-api-uo-getname) · [English](EN-UO-Commands-11#entry-api-uo-getname) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getname) · [Français](FR-UO-Commands-12#entry-api-uo-getname) · [Italiano](IT-UO-Commands-11#entry-api-uo-getname) · [Español](ES-UO-Commands-11#entry-api-uo-getname) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getname) · [日本語](JA-UO-Commands-13#entry-api-uo-getname) · [한국어](KO-UO-Commands-12#entry-api-uo-getname)

<a name="entry-api-uo-getname-uogetname"></a>
## UO.GetName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getname-signatures-c"></a>
### Signatures C

```csharp
string UO.GetName();
string UO.GetName(object? id);
```

Lit le nom d'un élément ou d'un personnage connu du client.

<a name="entry-api-uo-getname-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

<a name="entry-api-uo-getname-valeur-de-retour"></a>
### Valeur de retour

string — nom de l'objet. Un objet inconnu ou un nom qui n'a pas encore été obtenu donne la chaîne vide "". Ce n'est pas serial, ni type, ni la liste complète des propriétés de l'info-bulle.

<a name="entry-api-uo-getname-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.

<a name="entry-api-uo-getname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetName();
UO.Print("GetName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getname-1-imprimer-le-nom-du-personnage---script-direct"></a>
#### 1. Imprimer le nom du personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Sans argument, self est utilisé.
- Le résultat est le texte du nom, il peut être affiché directement.

```csharp
var name = UO.GetName();
UO.Print(name);
```

<a name="entry-api-uo-getname-2-processus-nom-de-cible-inconnu---fonction-de-script"></a>
#### 2. Processus nom de cible inconnu - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — alias de l'objet. GetName n'ouvre pas de nouvelle cible.
- Un nom vide ne prouve pas l'absence d'un objet : les informations sur serial sans nom auraient pu venir en premier.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getname-3-comparer-le-nom-sans-tenir-compte-de-la-casse---classe-de-script"></a>
#### 3. Comparer le nom sans tenir compte de la casse - classe de script

**Paramètres et déroulement de l’exécution :**

- ToLowerInvariant convertit la chaîne en minuscules pour comparaison.
- Le nom est défini par le serveur et peut être localisé. Pour filtrer par type de graphique, utilisez FindType/GetGraphic.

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getname-uogetname--uogetname"></a>
#### `UO.GetName()` — `UO.GetName()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](FR-Runtime-Helpers-9#helper-9170ed8d05c0fee2).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](FR-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetName() => GetName("self");
```

<a name="entry-api-uo-getname-uogetnameid--uogetnameany"></a>
#### `UO.GetName(id)` — `UO.GetName(Any)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `string` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-91dd5170c7dc3a97).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getname-uogetnameid--uogetnameinteger"></a>
#### `UO.GetName(id)` — `UO.GetName(Integer)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](FR-Runtime-Helpers-C#helper-c7c70e739cf45b1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => bridge.GetName(id);
```

<a name="entry-api-uo-getname-uogetnameid--uogetnamestring"></a>
#### `UO.GetName(id)` — `UO.GetName(String)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](FR-Runtime-Helpers-B#helper-b0effe3373382b8d).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](FR-Runtime-Helpers-C#helper-c7c70e739cf45b1d): `GetName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetName(string id) => GetName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getnextstepz"></a>

[Українська](UO-Commands-14#entry-api-uo-getnextstepz) · [Русский](RU-UO-Commands-14#entry-api-uo-getnextstepz) · [English](EN-UO-Commands-11#entry-api-uo-getnextstepz) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getnextstepz) · [Français](FR-UO-Commands-12#entry-api-uo-getnextstepz) · [Italiano](IT-UO-Commands-11#entry-api-uo-getnextstepz) · [Español](ES-UO-Commands-12#entry-api-uo-getnextstepz) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getnextstepz) · [日本語](JA-UO-Commands-13#entry-api-uo-getnextstepz) · [한국어](KO-UO-Commands-12#entry-api-uo-getnextstepz)

<a name="entry-api-uo-getnextstepz-uogetnextstepz"></a>
## UO.GetNextStepZ

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getnextstepz-signatures-c"></a>
### Signatures C

```csharp
int UO.GetNextStepZ(object? currX, object? currY, object? destX, object? destY, object? worldNum, object? currZ);
```

Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.

<a name="entry-api-uo-getnextstepz-paramètres"></a>
### Paramètres

- `currX` — Monde initial X, généralement UO.GetX().
- `currY` — Monde initial Y, généralement UO.GetY().
- `destX` — Destination X. Pour vérifier une étape spécifique, passez une cellule adjacente.
- `destY` — Destination Y ; avec DestX, il définit la direction d'une étape plutôt que l'itinéraire complet.
- `worldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.
- `currZ` — Hauteur initiale Z, généralement UO.GetZ() ; le calcul géométrique utilise la plage -128..127.

<a name="entry-api-uo-getnextstepz-valeur-de-retour"></a>
### Valeur de retour

int — Z calculé de l'étape suivante ; 0 et les nombres négatifs sont des hauteurs valides. Lorsqu'un personnage ou une autre carte 0 est désactivé. La méthode renvoie le composant Z de la vérification même en cas d'échec ; le numéro lui-même ne constitue pas une confirmation de passage. Pour le drapeau et la hauteur ensemble, utilisez IsWorldCellPassable et lisez [0]/[1].

<a name="entry-api-uo-getnextstepz-comportement"></a>
### Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.
- Le calcul ne fait pas un pas et n’ouvre pas la porte. Il vérifie la géométrie locale ; le serveur peut rejeter le mouvement réel. Si le pont ne renvoie pas Z, CurrZ est utilisé.

<a name="entry-api-uo-getnextstepz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getnextstepz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetNextStepZ(UO.GetX(), UO.GetY(), UO.GetX() + 1, UO.GetY(), UO.WorldNum(), UO.GetZ());
UO.Print("GetNextStepZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-getnextstepz-1-découvrez-la-hauteur-estimée-de-la-marche-est---script-direct"></a>
#### 1. Découvrez la hauteur estimée de la marche est - script direct

**Paramètres et déroulement de l’exécution :**

- Six paramètres : original X/Y, adjacent X/Y, carte et original Z. nextZ est la hauteur, pas true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

<a name="entry-api-uo-getnextstepz-2-voyage-séparé-de-laltitude-réelle-0---fonction-script"></a>
#### 2. Voyage séparé de l'altitude réelle 0 - fonction script

**Paramètres et déroulement de l’exécution :**

- L'appel est effectué uniquement lorsqu'il existe une connexion connue. Entre la vérification et la lecture, la connexion peut être perdue ; Z=0 n'est toujours pas un code de réussite.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getnextstepz-3-vérifier-létape-suivante-à-partir-de-la-hauteur-actuelle---classe-de-script"></a>
#### 3. Vérifier l'étape suivante à partir de la hauteur actuelle - classe de script

**Paramètres et déroulement de l’exécution :**

- Les coordonnées des cellules source et cible sont transmises séparément. Le résultat est la hauteur attendue, même en cas d'obstruction ; le drapeau de passe donne séparément IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getnextstepz-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getnextstepz-uogetnextstepzcurrx-curry-destx-desty-worldnum-currz--uogetnextstepzanyanyanyanyanyany"></a>
#### `UO.GetNextStepZ(currX, currY, destX, destY, worldNum, currZ)` — `UO.GetNextStepZ(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `currX` (Any), `currY` (Any), `destX` (Any), `destY` (Any), `worldNum` (Any), `currZ` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-036932991082b973).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](FR-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](FR-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](FR-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getnextstepz":

                {

                    if (bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber)

                        return new InjectionValue(0);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4));

                    return new InjectionValue(step.Length > 1 ? step[1] : Arg(5));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getnotoriety"></a>

[Українська](UO-Commands-14#entry-api-uo-getnotoriety) · [Русский](RU-UO-Commands-14#entry-api-uo-getnotoriety) · [English](EN-UO-Commands-11#entry-api-uo-getnotoriety) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getnotoriety) · [Français](FR-UO-Commands-12#entry-api-uo-getnotoriety) · [Italiano](IT-UO-Commands-11#entry-api-uo-getnotoriety) · [Español](ES-UO-Commands-12#entry-api-uo-getnotoriety) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getnotoriety) · [日本語](JA-UO-Commands-13#entry-api-uo-getnotoriety) · [한국어](KO-UO-Commands-12#entry-api-uo-getnotoriety)

<a name="entry-api-uo-getnotoriety-uogetnotoriety"></a>
## UO.GetNotoriety

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getnotoriety-signatures-c"></a>
### Signatures C

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? id);
```

Lit la réputation du personnage à partir du modèle client.

<a name="entry-api-uo-getnotoriety-paramètres"></a>
### Paramètres

- `id` — Objet facultatif uniquement dans les formes à paramètre unique spécifiées : serial nombre/chaîne hexadécimale, "self", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type. Sans argument, son propre caractère est lu. Avant de lire un autre objet, vérifiez UO.Exists ; un nom inconnu n'ouvre pas la portée.

<a name="entry-api-uo-getnotoriety-valeur-de-retour"></a>
### Valeur de retour

int — 0=inconnu, 1=innocent, 2=allié, 3=gris, 4=criminel, 5=ennemi, 6=meurtrier, 7=invulnérable. Il s'agit d'un code de statut, pas de hue, de karma ou de renommée. Inconnu mobile donne 0.

<a name="entry-api-uo-getnotoriety-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getnotoriety-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getnotoriety-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(result));
```

<a name="entry-api-uo-getnotoriety-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La réputation du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

<a name="entry-api-uo-getnotoriety-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La réputation du personnage est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getnotoriety-3-lire-la-propriété-de-lobjet-sélectionné---classe-de-script"></a>
#### 3. Lire la propriété de l'objet sélectionné - classe de script

**Paramètres et déroulement de l’exécution :**

- L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client. Graphic/type n'est pas transféré ici.
- Les données d'un autre objet peuvent être inconnues même si Exists est positif. Pour les coordonnées d'un article dans un sac, la position du conteneur est obtenue et non le point mondial.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetNotoriety("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getnotoriety-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getnotoriety-uogetnotoriety--uogetnotoriety"></a>
#### `UO.GetNotoriety()` — `UO.GetNotoriety()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`](FR-Runtime-Helpers-4#helper-417c2f66cdb83cef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](FR-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getnotoriety-uogetnotorietyid--uogetnotorietyany"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Any)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `int` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e3a4bb53caaf97e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](FR-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a name="entry-api-uo-getnotoriety-uogetnotorietyid--uogetnotorietyinteger"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Integer)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](FR-Runtime-Helpers-2#helper-233922806957f2b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](FR-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a name="entry-api-uo-getnotoriety-uogetnotorietyid--uogetnotorietystring"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(String)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](FR-Runtime-Helpers-3#helper-3d1ad995edb94a90).
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](FR-Runtime-Helpers-2#helper-233922806957f2b4): `GetNotoriety(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getparalisa"></a>

[Українська](UO-Commands-14#entry-api-uo-getparalisa) · [Русский](RU-UO-Commands-14#entry-api-uo-getparalisa) · [English](EN-UO-Commands-11#entry-api-uo-getparalisa) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparalisa) · [Français](FR-UO-Commands-12#entry-api-uo-getparalisa) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparalisa) · [Español](ES-UO-Commands-12#entry-api-uo-getparalisa) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparalisa) · [日本語](JA-UO-Commands-13#entry-api-uo-getparalisa) · [한국어](KO-UO-Commands-12#entry-api-uo-getparalisa)

<a name="entry-api-uo-getparalisa-uogetparalisa"></a>
## UO.GetParalisa

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getparalisa-signatures-c"></a>
### Signatures C

```csharp
int UO.GetParalisa();
int UO.GetParalisa(object? value);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="entry-api-uo-getparalisa-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="entry-api-uo-getparalisa-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="entry-api-uo-getparalisa-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="entry-api-uo-getparalisa-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getparalisa-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetParalisa();
UO.Print("GetParalisa: " + Convert.ToString(result));
```

<a name="entry-api-uo-getparalisa-1-testez-vous-via-true---script-direct"></a>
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

<a name="entry-api-uo-getparalisa-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getparalisa-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getparalisa-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getparalisa-uogetparalisa--uogetparalisa"></a>
#### `UO.GetParalisa()` — `UO.GetParalisa()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](FR-Runtime-Helpers-5#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-D#helper-d7ecc654c635a9e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getparalisa-uogetparalisavalue--uogetparalisaany"></a>
#### `UO.GetParalisa(value)` — `UO.GetParalisa(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](FR-Runtime-Helpers-5#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-3#helper-38bcdd043d862343).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getparalysed"></a>

[Українська](UO-Commands-14#entry-api-uo-getparalysed) · [Русский](RU-UO-Commands-14#entry-api-uo-getparalysed) · [English](EN-UO-Commands-11#entry-api-uo-getparalysed) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparalysed) · [Français](FR-UO-Commands-12#entry-api-uo-getparalysed) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparalysed) · [Español](ES-UO-Commands-12#entry-api-uo-getparalysed) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparalysed) · [日本語](JA-UO-Commands-13#entry-api-uo-getparalysed) · [한국어](KO-UO-Commands-12#entry-api-uo-getparalysed)

<a name="entry-api-uo-getparalysed-uogetparalysed"></a>
## UO.GetParalysed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getparalysed-signatures-c"></a>
### Signatures C

```csharp
int UO.GetParalysed();
int UO.GetParalysed(object? value);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="entry-api-uo-getparalysed-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="entry-api-uo-getparalysed-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="entry-api-uo-getparalysed-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="entry-api-uo-getparalysed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getparalysed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetParalysed();
UO.Print("GetParalysed: " + Convert.ToString(result));
```

<a name="entry-api-uo-getparalysed-1-testez-vous-via-true---script-direct"></a>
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

<a name="entry-api-uo-getparalysed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getparalysed-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getparalysed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getparalysed-uogetparalysed--uogetparalysed"></a>
#### `UO.GetParalysed()` — `UO.GetParalysed()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](FR-Runtime-Helpers-3#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-F#helper-f64d4e0e7c936176).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getparalysed-uogetparalysedvalue--uogetparalysedany"></a>
#### `UO.GetParalysed(value)` — `UO.GetParalysed(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](FR-Runtime-Helpers-3#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-C#helper-c7460e4e98ab99f7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getparalyzed"></a>

[Українська](UO-Commands-14#entry-api-uo-getparalyzed) · [Русский](RU-UO-Commands-14#entry-api-uo-getparalyzed) · [English](EN-UO-Commands-11#entry-api-uo-getparalyzed) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparalyzed) · [Français](FR-UO-Commands-12#entry-api-uo-getparalyzed) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparalyzed) · [Español](ES-UO-Commands-12#entry-api-uo-getparalyzed) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparalyzed) · [日本語](JA-UO-Commands-13#entry-api-uo-getparalyzed) · [한국어](KO-UO-Commands-12#entry-api-uo-getparalyzed)

<a name="entry-api-uo-getparalyzed-uogetparalyzed"></a>
## UO.GetParalyzed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getparalyzed-signatures-c"></a>
### Signatures C

```csharp
int UO.GetParalyzed();
int UO.GetParalyzed(object? value);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="entry-api-uo-getparalyzed-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="entry-api-uo-getparalyzed-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="entry-api-uo-getparalyzed-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="entry-api-uo-getparalyzed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getparalyzed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetParalyzed();
UO.Print("GetParalyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-getparalyzed-1-testez-vous-via-true---script-direct"></a>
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

<a name="entry-api-uo-getparalyzed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getparalyzed-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getparalyzed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getparalyzed-uogetparalyzed--uogetparalyzed"></a>
#### `UO.GetParalyzed()` — `UO.GetParalyzed()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](FR-Runtime-Helpers-4#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-A#helper-aa28816391286f39).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getparalyzed-uogetparalyzedvalue--uogetparalyzedany"></a>
#### `UO.GetParalyzed(value)` — `UO.GetParalyzed(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](FR-Runtime-Helpers-4#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-5#helper-5f691f2bc8284b4e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getparent"></a>

[Українська](UO-Commands-14#entry-api-uo-getparent) · [Русский](RU-UO-Commands-14#entry-api-uo-getparent) · [English](EN-UO-Commands-11#entry-api-uo-getparent) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparent) · [Français](FR-UO-Commands-12#entry-api-uo-getparent) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparent) · [Español](ES-UO-Commands-12#entry-api-uo-getparent) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparent) · [日本語](JA-UO-Commands-13#entry-api-uo-getparent) · [한국어](KO-UO-Commands-12#entry-api-uo-getparent)

<a name="entry-api-uo-getparent-uogetparent"></a>
## UO.GetParent

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getparent-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetParent(object? objID);
```

Lit le parent immédiat de l'élément.

<a name="entry-api-uo-getparent-paramètres"></a>
### Paramètres

- `objID` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

<a name="entry-api-uo-getparent-valeur-de-retour"></a>
### Valeur de retour

int - serial propriétaire du conteneur/personnage. Pour un élément au sol, il s'agit de 0 ou -1 (bits 0xFFFFFFFF), selon la saisie du client. Pour un objet inconnu ou Mobile - 0. Ce n'est pas le graphic du conteneur, ni le ID de l'élément lui-même, ni le propriétaire racine du sac imbriqué.

<a name="entry-api-uo-getparent-comportement"></a>
### Comportement

- Le champ Conteneur d'un élément local est lu, sans parcours récursif et sans appel au serveur. Vérifiez Exists avant d'interpréter un résultat nul. Ground utilise deux représentations valides.

<a name="entry-api-uo-getparent-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getparent-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetParent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getparent-1-connaître-le-conteneur-dun-élément---script-direct"></a>
#### 1. Connaître le conteneur d'un élément - script direct

**Paramètres et déroulement de l’exécution :**

- l'élément est serial de la pile trouvée. type=0x0EED est transmis uniquement par FindType.
- parent désigne le sac à dos réel, et non le personnage qui contient le sac à dos.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getparent-2-découvrez-le-propriétaire-du-sac-à-dos---fonction-script"></a>
#### 2. Découvrez le propriétaire du sac à dos - fonction script

**Paramètres et déroulement de l’exécution :**

- L’argument est le sac à dos lui-même.
- Le parent du sac à dos équipé sera le serial du personnage.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getparent-3-vérifier-lélément-au-sol---classe-de-script"></a>
#### 3. Vérifier l'élément au sol - Classe de script

**Paramètres et déroulement de l’exécution :**

- GetContent("ground") donne ID les objets en dehors des conteneurs.
- Les deux représentations de la terre sont valables. Un parent nul sans Exists ne suffit pas pour déduire la position d'un élément.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getparent-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getparent-uogetparentobjid--uogetparentany"></a>
#### `UO.GetParent(objID)` — `UO.GetParent(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-cdfc110d7103dbb3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](FR-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpatharray"></a>

<a name="entry-api-uo-getpatharray-uogetpatharray"></a>
## UO.GetPathArray

[Українська](UO-Topic-movement#uo-getpatharray) · [Русский](RU-UO-Topic-movement#uo-getpatharray) · [English](EN-UO-Topic-movement#uo-getpatharray) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray) · [Français](FR-UO-Topic-movement#uo-getpatharray) · [Italiano](IT-UO-Topic-movement#uo-getpatharray) · [Español](ES-UO-Topic-movement#uo-getpatharray) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray) · [日本語](JA-UO-Topic-movement#uo-getpatharray) · [한국어](KO-UO-Topic-movement#uo-getpatharray)

<a name="entry-api-uo-getpatharray-uo-getpatharray-signatures-c"></a>
<a name="entry-api-uo-getpatharray-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetPathArray(object? xdst, object? ydst, object? optimized, object? accuracy);
```

Renvoie le chemin depuis la position actuelle du personnage vers X/Y sans effectuer de déplacement.

<a name="entry-api-uo-getpatharray-uo-getpatharray-paramètres"></a>
<a name="entry-api-uo-getpatharray-paramètres"></a>
### Paramètres

- `xdst` — Coordonnée mondiale X de la destination, 0..65535. Ce n'est pas serial ou une position à l'intérieur d'un gump.
- `ydst` — Coordonnée mondiale Y de la destination, 0..65535.
- `optimized` - true permet les transitions diagonales ; false laisse quatre directions droites sous cette forme compatible. Ceci est différent de la signification optimisée de MoveXY.
- `accuracy` — Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite un X/Y précis.

<a name="entry-api-uo-getpatharray-uo-getpatharray-valeur-de-retour"></a>
<a name="entry-api-uo-getpatharray-valeur-de-retour"></a>
### Valeur de retour

Tableau d'enregistrements `[x,y,z]`, chaque champ est int. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre d'étapes est ArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau vide `[]` signifie que le chemin valide complet n'est pas obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.

<a name="entry-api-uo-getpatharray-uo-getpatharray-comportement"></a>
<a name="entry-api-uo-getpatharray-comportement"></a>
### Comportement

- L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour exécuter, utilisez MoveXYZ et vérifiez leur propre résultat.
- La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client.
- UO.LimitMove limite la distance à la destination : 2000 par défaut, zéro sans limite. Les limites cachées de 4096 pas/nœuds et 10000 nœuds sont supprimées. Le travail se déroule par tranches interruptibles. GetPathArray respecte le seuil d’endurance moveThroughNPC et moveOpenDoor.
- Dans le client, le calcul est divisé en parties allant jusqu'à 32 nœuds avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe.
- La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur.
- SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes d'exécution au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l’intérieur d’un mur comme position de départ valide.
- La carte et les X/Y/Z initiaux viennent du personnage ; tolérance Z : 255. moveThroughNPC fournit le seuil d’endurance ; moveOpenDoor permet de planifier par les portes. GetPathArray n’ouvre pas les portes et ne déplace pas le personnage.

<a name="entry-api-uo-getpatharray-uo-getpatharray-scripts-c-autonomes"></a>
<a name="entry-api-uo-getpatharray-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getpatharray-uo-getpatharray-exemple-simple"></a>
<a name="entry-api-uo-getpatharray-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getpatharray-uo-getpatharray-1-découvrez-le-nombre-détapes---script-direct"></a>
<a name="entry-api-uo-getpatharray-1-découvrez-le-nombre-détapes---script-direct"></a>
#### 1. Découvrez le nombre d'étapes - script direct

**Paramètres et déroulement de l’exécution :**

- Xdst - cinq cellules à l'est ; Ydst ancien; Optimisé=true ; Précision=0.
- le nombre inclut le point de départ. La soustraction 1 n'est effectuée qu'après avoir vérifié un tableau non vide.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpatharray-uo-getpatharray-2-énumérer-les-coordonnées-de-litinéraire---fonction-de-script"></a>
<a name="entry-api-uo-getpatharray-2-énumérer-les-coordonnées-de-litinéraire---fonction-de-script"></a>
#### 2. Énumérer les coordonnées de l'itinéraire - fonction de script

**Paramètres et déroulement de l’exécution :**

- Cible 1445/1690 ; Optimized=false exclut les diagonales ; Accuracy=1 résout la cellule la plus proche dans le carré de tolérance.
- point[0]/[1]/[2] - X/Y/Z. Ce n'est pas un type graphic, serial ou surface.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpatharray-uo-getpatharray-implémentation-de-la-commande"></a>
<a name="entry-api-uo-getpatharray-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpatharray-uo-getpatharray-uogetpatharrayxdst-ydst-optimized-accuracy--uogetpatharrayanyanyanyany"></a>
<a name="entry-api-uo-getpatharray-uogetpatharrayxdst-ydst-optimized-accuracy--uogetpatharrayanyanyanyany"></a>
#### `UO.GetPathArray(xdst, ydst, optimized, accuracy)` — `UO.GetPathArray(Any,Any,Any,Any)`

**Paramètres:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-084436625bc54921).
- La carte et les X/Y/Z initiaux viennent du personnage ; tolérance Z : 255. moveThroughNPC fournit le seuil d’endurance ; moveOpenDoor permet de planifier par les portes. GetPathArray n’ouvre pas les portes et ne déplace pas le personnage.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](FR-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getpatharray":

                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),

                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getpatharray-uo-getpatharray3d"></a>


<a name="entry-api-uo-getpatharray3d"></a>

<a name="entry-api-uo-getpatharray3d-uogetpatharray3d"></a>
## UO.GetPathArray3D

[Українська](UO-Topic-movement#uo-getpatharray3d) · [Русский](RU-UO-Topic-movement#uo-getpatharray3d) · [English](EN-UO-Topic-movement#uo-getpatharray3d) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray3d) · [Français](FR-UO-Topic-movement#uo-getpatharray3d) · [Italiano](IT-UO-Topic-movement#uo-getpatharray3d) · [Español](ES-UO-Topic-movement#uo-getpatharray3d) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray3d) · [日本語](JA-UO-Topic-movement#uo-getpatharray3d) · [한국어](KO-UO-Topic-movement#uo-getpatharray3d)

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-signatures-c"></a>
<a name="entry-api-uo-getpatharray3d-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors, object? allowDiagonal);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors, object? allowDiagonal, object? deniedSteps);
```

Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la hauteur et filtres supplémentaires.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-paramètres"></a>
<a name="entry-api-uo-getpatharray3d-paramètres"></a>
### Paramètres

- `startX` — Monde initial X, 0..65535.
- `startY` — Monde initial Y, 0..65535.
- `startZ` — Hauteur initiale -128..127.
- `finishX` — Ciblez le monde X, 0..65535.
- `finishY` — Ciblez le monde Y, 0..65535.
- `finishZ` — Hauteur cible -128..127.
- `map` — Numéro de la carte actuellement chargée, par exemple UO.WorldNum(). L'autre carte donne un tableau vide comprenant la correspondance X/Y/Z.
- `accuracyXY` — Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite un X/Y précis.
- `accuracyZ` — Tolérance de hauteur : abs (Z réel - Z requis), limité par 0..255. Zéro nécessite une altitude précise ; 255 désactive virtuellement la limite Z.
- `run` - Indicateur d'exécution compatible requis. La requête ne bouge rien ; sous cette forme, Optimisé est toujours true, donc l'exécution ne modifie pas la séquence de cellules ni le nombre d'étapes.
- UO.LimitMove limite la distance à la destination : 2000 par défaut, zéro sans limite. Les limites cachées de 4096 pas/nœuds et 10000 nœuds sont supprimées. Le travail se déroule par tranches interruptibles. GetPathArray respecte le seuil d’endurance moveThroughNPC et moveOpenDoor.
- `maxSteps` — Nombre facultatif d’arêtes du chemin, sans le point de départ. maxSteps > 0 impose une limite ; zéro, négatif ou absent ne limite pas le nombre de pas. UO.LimitMove vérifie séparément la distance au but.
- `maxDistance` — Limite facultative de la distance initiale max(abs(dx),abs(dy)) jusqu'à la cible. 0/absence le désactive. Il ne s'agit pas de l'écart autorisé lors du parcours ni de la longueur du chemin trouvé.
- `avoidMobiles` - true exclut les caractères chargés X/Y, sauf self, par instantané au début de l'appel ; La hauteur de ce filtre n'est pas prise en compte. La valeur par défaut est false. Le contrôle normal de dédouanement du client s’applique toujours.
- `avoidStatics` - true exclut une cellule avec toute entrée statique, même traversable ou à une hauteur différente. La valeur par défaut est false. Il s’agit d’un filtre strict, et pas seulement d’une interdiction des murs infranchissables.
- `allowDoors` - true permet un chemin provisoire à travers une tuile de porte trouvée, même si la porte fermée échoue au contrôle normal. La valeur par défaut est false. La porte ne s'ouvre pas ; l'accès, le Z et la perméabilité doivent être à nouveau vérifiés en cours d'exécution.
- `allowDiagonal` - true/absent autorise huit directions avec vérification d'angle ; false - seulement quatre directions vers l'avant.
- `deniedSteps` — Déplacements orientés à exclure de ce calcul. Chaque ligne contient cinq entiers : `[x, y, z, nextX, nextY]`. X/Y vont de 0 à 65535, Z de −128 à 127. La case suivante doit être adjacente. Le trajet inverse reste possible si la carte le permet. Un tableau vide n’ajoute aucune restriction.

```csharp
var deniedSteps = new[] { new[] { 100, 100, 0, 101, 100 } };
object? path = UO.GetPathArray3D(100, 100, 0, 102, 100, 0, 0, 0, 0, false,
    32, 12, false, true, false, true, deniedSteps);
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-valeur-de-retour"></a>
<a name="entry-api-uo-getpatharray3d-valeur-de-retour"></a>
### Valeur de retour

Tableau d'enregistrements `[x,y,z]`, chaque champ est int. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre d'étapes est ArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau vide `[]` signifie que le chemin valide complet n'est pas obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-comportement"></a>
<a name="entry-api-uo-getpatharray3d-comportement"></a>
### Comportement

- L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour exécuter, utilisez MoveXYZ et vérifiez leur propre résultat.
- La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client.
- UO.LimitMove limite la distance à la destination : 2000 par défaut, zéro sans limite. Les limites cachées de 4096 pas/nœuds et 10000 nœuds sont supprimées. Le travail se déroule par tranches interruptibles. GetPathArray respecte le seuil d’endurance moveThroughNPC et moveOpenDoor.
- Dans le client, le calcul est divisé en parties allant jusqu'à 32 nœuds avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe.
- La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur.
- SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes d'exécution au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l’intérieur d’un mur comme position de départ valide.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-scripts-c-autonomes"></a>
<a name="entry-api-uo-getpatharray3d-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-exemple-simple"></a>
<a name="entry-api-uo-getpatharray3d-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-1-chemin-à-même-hauteur-avec-tolérance-précise---script-direct"></a>
<a name="entry-api-uo-getpatharray3d-1-chemin-à-même-hauteur-avec-tolérance-précise---script-direct"></a>
#### 1. Chemin à même hauteur avec tolérance précise - script direct

**Paramètres et déroulement de l’exécution :**

- Les trois premières valeurs sont les X/Y/Z d'origine ; les trois suivants sont le but.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 nécessitent une position précise. run=false ne déclenche pas la marche.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-2-tous-les-paramètres-avec-des-filtres-sont-une-fonction-de-script"></a>
<a name="entry-api-uo-getpatharray3d-2-tous-les-paramètres-avec-des-filtres-sont-une-fonction-de-script"></a>
#### 2. Tous les paramètres avec des filtres sont une fonction de script

**Paramètres et déroulement de l’exécution :**

- Cible 1445/1690/20 ; accuracyXY=1, accuracyZ=2; run=true reste un indicateur de compatibilité.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Le tableau est peut-être vide.
- Le dégagement des portes est une hypothèse de planification ; il n'y a aucune garantie d'ouverture et de passage.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-3-lire-le-dernier-point-atteint---classe-de-script"></a>
<a name="entry-api-uo-getpatharray3d-3-lire-le-dernier-point-atteint---classe-de-script"></a>
#### 3. Lire le dernier point atteint - Classe de script

**Paramètres et déroulement de l’exécution :**

- accuracyXY=2/accuracyZ=5 résolvent le point approprié le plus proche ; maxSteps=100.
- last est la dernière entrée du plan, pas la position actuelle du personnage. L'équipe ne le bouge pas.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-execution"></a>
<a name="entry-api-uo-getpatharray3d-exécution-dans-le-moteur"></a>
### Exécution dans le moteur

- [`CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3). Convertit les arguments en valeurs internes. Si `deniedSteps` est fourni, valide le tableau et le transmet à la recherche de chemin.
- [`ReadDeniedPathSteps`](FR-Runtime-Helpers-F#helper-denied-path-steps). Transforme les déplacements orientés en un ensemble sans doublons. Chaque déplacement relie un départ à une case adjacente. Une ligne ou des coordonnées invalides lèvent une exception.
- [`BuildPortablePath`](FR-Runtime-Helpers-B#helper-be0df3cfc7b5aefb). Vérifie les coordonnées, la carte et la portée. Calcule le chemin avec les déplacements autorisés, en appliquant les exclusions de cases, d’objets et de déplacements. Au besoin, les contrôles sont répartis sur le fil de jeu.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-implémentation-de-la-commande"></a>
<a name="entry-api-uo-getpatharray3d-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run--uogetpatharray3danyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run--uogetpatharray3danyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors, allowDiagonal)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any), `allowDiagonal` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal-deniedsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors, allowDiagonal, deniedSteps)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any), `allowDiagonal` (Any), `deniedSteps` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](FR-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](FR-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getpatharray3d-uo-getrun"></a>


<a name="entry-api-uo-getpausescriptondisconnectstatus"></a>

[Українська](UO-Commands-14#entry-api-uo-getpausescriptondisconnectstatus) · [Русский](RU-UO-Commands-14#entry-api-uo-getpausescriptondisconnectstatus) · [English](EN-UO-Commands-11#entry-api-uo-getpausescriptondisconnectstatus) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [Français](FR-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [Español](ES-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpausescriptondisconnectstatus) · [日本語](JA-UO-Commands-13#entry-api-uo-getpausescriptondisconnectstatus) · [한국어](KO-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus)

<a name="entry-api-uo-getpausescriptondisconnectstatus-uogetpausescriptondisconnectstatus"></a>
## UO.GetPauseScriptOnDisconnectStatus

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getpausescriptondisconnectstatus-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

Lit la règle de pause à la déconnexion du propriétaire de l'exécution C# courante.

<a name="entry-api-uo-getpausescriptondisconnectstatus-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getpausescriptondisconnectstatus-valeur-de-retour"></a>
### Valeur de retour


1 indique que la pause à la déconnexion est activée pour ce propriétaire ; 0 indique qu'elle est désactivée.

<a name="entry-api-uo-getpausescriptondisconnectstatus-comportement"></a>
### Comportement


- Lit le même indicateur local à l'exécution que UO.PauseScriptsOnDisconnect(). Il s'agit d'une règle de déconnexion, pas de l'état de pause actuel ni d'un indicateur de l'interface. La lecture ne suspend ni ne reprend l'exécution.

<a name="entry-api-uo-getpausescriptondisconnectstatus-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getpausescriptondisconnectstatus-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getpausescriptondisconnectstatus-1-paramètres-de-lecture---script-direct"></a>
#### 1. Paramètres de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la règle de pause à la déconnexion du propriétaire de l'exécution C# courante.

```csharp
var enabled = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-getpausescriptondisconnectstatus-2-vérifiez-séparément-la-connexion---fonction-de-script"></a>
#### 2. Vérifiez séparément la connexion - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'indicateur de configuration et la connexion sont lus indépendamment.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(pauseOnDisconnect) + " " + Convert.ToString(online));
    return null;
}
```

<a name="entry-api-uo-getpausescriptondisconnectstatus-3-enregistrer-la-valeur---classe-de-script"></a>
#### 3. Enregistrer la valeur - Classe de script

**Paramètres et déroulement de l’exécution :**

- La variable contient un instantané du paramètre au moment de la lecture.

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
        var saved = UO.GetPauseScriptOnDisconnectStatus();
        await Delay(100);
        UO.Print(Convert.ToString(saved));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpausescriptondisconnectstatus-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpausescriptondisconnectstatus-uogetpausescriptondisconnectstatus--uogetpausescriptondisconnectstatus"></a>
#### `UO.GetPauseScriptOnDisconnectStatus()` — `UO.GetPauseScriptOnDisconnectStatus()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-ab4f4e8aec086a7e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus`](FR-Runtime-Helpers-9#helper-91a6521675ace3d8): `bridge.GetPauseScriptOnDisconnectStatus()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpetscurrent"></a>

[Українська](UO-Commands-14#entry-api-uo-getpetscurrent) · [Русский](RU-UO-Commands-15#entry-api-uo-getpetscurrent) · [English](EN-UO-Commands-11#entry-api-uo-getpetscurrent) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpetscurrent) · [Français](FR-UO-Commands-12#entry-api-uo-getpetscurrent) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpetscurrent) · [Español](ES-UO-Commands-12#entry-api-uo-getpetscurrent) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpetscurrent) · [日本語](JA-UO-Commands-13#entry-api-uo-getpetscurrent) · [한국어](KO-UO-Commands-12#entry-api-uo-getpetscurrent)

<a name="entry-api-uo-getpetscurrent-uogetpetscurrent"></a>
## UO.GetPetsCurrent

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getpetscurrent-signatures-c"></a>
### Signatures C

```csharp
int UO.GetPetsCurrent();
```

Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée. Followers montre les emplacements de contrôle occupés, FollowersMax est leur limite totale. Il ne s'agit pas du nombre d'animaux à proximité ni de la commande de mouvement Follow.
Lit le compteur de statut de votre personnage : emplacements de contrôle d'animaux occupés.

<a name="entry-api-uo-getpetscurrent-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getpetscurrent-valeur-de-retour"></a>
### Valeur de retour

int — emplacements de contrôle des animaux occupés, 0..255 dans le modèle client. 0 peut être une valeur réelle, aucune donnée ou un joueur manquant/détruit. Il s'agit de quantité, pas de bool, ID ou de type : 1 signifie une unité, pas de succès. La commande ne parcourt pas les objets et ne renvoie pas de tableau.

<a name="entry-api-uo-getpetscurrent-comportement"></a>
### Comportement

- Par exemple, 3 de 5 est occupé - l'emplacement 2 est libre. La valeur 4 peut signifier quatre créatures pour un emplacement, une pour quatre ou une autre combinaison. Pour une créature à 2, l'emplacement de contrôle « occupé < maximum » n'est pas suffisant : vous avez besoin de maximum - courant >= 2. Le coût d'une créature spécifique et la limite sont déterminés par le serveur ; ne remplacez pas la constante 5 par FollowersMax.
- 0 ne prouve pas que l'animal est perdu, mort ou relâché : il peut être vide ou son statut n'a pas encore été mis à jour. Une augmentation du compteur n’est qu’un signe supplémentaire d’un changement de contrôle ; cela ne détermine pas quelle créature est apprivoisée. Vérifiez également les messages du serveur et de l'animal lui-même. Ces emplacements ne sont pas égaux aux places dans l’écurie.
- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.Followers si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- PetsCurrent/Followers signale les emplacements de contrôle occupés à partir de son statut type >= 3. Un animal peut occuper plusieurs emplacements ; Les règles relatives aux créatures invoquées et apprivoisées sont fixées par le serveur. Il ne s'agit pas du nombre d'animaux mobile visibles, ni de la liste des animaux ID, ni du nombre d'animaux à proximité.
- CharacterStatus vérifie le corps requis avant la mise à jour. Weight est disponible dans son propre statut étendu, slots - de type 3, Luck - de type 4, serveur WeightMax - de type 5. Un package compact/ancien sans compteur optionnel quitte son cache précédent. Le nouveau Player repart de zéro ; l'appel ne prouve pas la réception d'un nouveau statut.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="entry-api-uo-getpetscurrent-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getpetscurrent-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetPetsCurrent();
UO.Print("GetPetsCurrent: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpetscurrent-1-calculer-les-emplacements-disponibles-avant-de-quitter---script-direct"></a>
#### 1. Calculer les emplacements disponibles avant de quitter - script direct

**Paramètres et déroulement de l’exécution :**

- courant - occupé, maximum - limite, freeSlots - différence. Avec une limite inconnue/zéro ou des données incohérentes, l'exemple se termine sans affirmer que l'espace est libre. La commande lit uniquement le dernier statut, ne demande pas de nouvelle mise à jour.

```csharp
var current = UO.GetPetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetscurrent-2-vérifier-la-capacité-avant-dapprivoiser-les-animaux---fonction-de-script"></a>
#### 2. Vérifier la capacité avant d'apprivoiser les animaux - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Sélectionnez d'abord l'animal souhaité pour que son ID soit dans lasttarget. requiredSlots=2 - exemple de paramètre, remplacez-le par le coût réel de cette créature sur votre serveur. S'il n'y a pas assez d'espace, la cible n'est pas fixée et la compétence n'est pas appelée. Sinon, la file d'attente de la cible est préparée AVANT l'unique argument UseSkill("Animal Taming"). Lancer une tentative ne garantit pas le succès : la compétence, la portée, la capacité à apprivoiser et la réponse du serveur sont importantes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetPetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetscurrent-3-vérification-de-réutilisation-pour-des-créatures-de-coûts-différents---classe-de-scénario"></a>
#### 3. Vérification de réutilisation pour des créatures de coûts différents - classe de scénario

**Paramètres et déroulement de l’exécution :**

- CanAddFollower est une aide utilisateur entièrement déclarée, pas une nouvelle commande UO. Il renvoie 1/true s'il y a une limite de cache suffisante, sinon 0/false. Le paramètre extraSlots est le coût de la créature AJOUTÉE, pas son type/ID. 2 - exemple ; La fonction n’apprivoise ni n’invoque. Le contrôle doit être répété immédiatement avant l'action.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetPetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpetscurrent-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpetscurrent-uogetpetscurrent--uogetpetscurrent"></a>
#### `UO.GetPetsCurrent()` — `UO.GetPetsCurrent()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`](FR-Runtime-Helpers-D#helper-de42215e00170610).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](FR-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpetsmax"></a>

[Українська](UO-Commands-14#entry-api-uo-getpetsmax) · [Русский](RU-UO-Commands-15#entry-api-uo-getpetsmax) · [English](EN-UO-Commands-11#entry-api-uo-getpetsmax) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpetsmax) · [Français](FR-UO-Commands-12#entry-api-uo-getpetsmax) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpetsmax) · [Español](ES-UO-Commands-12#entry-api-uo-getpetsmax) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpetsmax) · [日本語](JA-UO-Commands-13#entry-api-uo-getpetsmax) · [한국어](KO-UO-Commands-12#entry-api-uo-getpetsmax)

<a name="entry-api-uo-getpetsmax-uogetpetsmax"></a>
## UO.GetPetsMax

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getpetsmax-signatures-c"></a>
### Signatures C

```csharp
int UO.GetPetsMax();
```

Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée. Followers montre les emplacements de contrôle occupés, FollowersMax est leur limite totale. Il ne s'agit pas du nombre d'animaux à proximité ni de la commande de mouvement Follow.
Lit le compteur de statut de votre personnage : emplacements maximum de contrôle des animaux de compagnie.

<a name="entry-api-uo-getpetsmax-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getpetsmax-valeur-de-retour"></a>
### Valeur de retour

int — nombre maximum d'emplacements de contrôle d'animaux de compagnie, 0..255 dans le modèle client. 0 peut être une valeur réelle, aucune donnée ou un joueur manquant/détruit. Il s'agit de quantité, pas de bool, ID ou de type : 1 signifie une unité, pas de succès. La commande ne parcourt pas les objets et ne renvoie pas de tableau.

<a name="entry-api-uo-getpetsmax-comportement"></a>
### Comportement

- Par exemple, 3 de 5 est occupé - l'emplacement 2 est libre. La valeur 4 peut signifier quatre créatures pour un emplacement, une pour quatre ou une autre combinaison. Pour une créature à 2, l'emplacement de contrôle « occupé < maximum » n'est pas suffisant : vous avez besoin de maximum - courant >= 2. Le coût d'une créature spécifique et la limite sont déterminés par le serveur ; ne remplacez pas la constante 5 par FollowersMax.
- 0 ne prouve pas que l'animal est perdu, mort ou relâché : il peut être vide ou son statut n'a pas encore été mis à jour. Une augmentation du compteur n’est qu’un signe supplémentaire d’un changement de contrôle ; cela ne détermine pas quelle créature est apprivoisée. Vérifiez également les messages du serveur et de l'animal lui-même. Ces emplacements ne sont pas égaux aux places dans l’écurie.
- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.FollowersMax si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- PetsMax/FollowersMax indique la limite totale d'emplacements autorisée par le serveur à partir du type d'état >= 3, pas les emplacements libres. Il peut y avoir plus d'emplacements occupés que la limite. Considérez la capacité libre comme le courant maximum, en remplaçant le résultat négatif par 0. L’équipe ne lâche rien, n’apprivoise pas, n’invoque rien.
- CharacterStatus vérifie le corps requis avant la mise à jour. Weight est disponible dans son propre statut étendu, slots - de type 3, Luck - de type 4, serveur WeightMax - de type 5. Un package compact/ancien sans compteur optionnel quitte son cache précédent. Le nouveau Player repart de zéro ; l'appel ne prouve pas la réception d'un nouveau statut.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="entry-api-uo-getpetsmax-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getpetsmax-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetPetsMax();
UO.Print("GetPetsMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpetsmax-1-calculer-les-emplacements-disponibles-avant-de-quitter---script-direct"></a>
#### 1. Calculer les emplacements disponibles avant de quitter - script direct

**Paramètres et déroulement de l’exécution :**

- courant - occupé, maximum - limite, freeSlots - différence. Avec une limite inconnue/zéro ou des données incohérentes, l'exemple se termine sans affirmer que l'espace est libre. La commande lit uniquement le dernier statut, ne demande pas de nouvelle mise à jour.

```csharp
var current = UO.Followers();
var maximum = UO.GetPetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetsmax-2-vérifier-la-capacité-avant-dapprivoiser-les-animaux---fonction-de-script"></a>
#### 2. Vérifier la capacité avant d'apprivoiser les animaux - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Sélectionnez d'abord l'animal souhaité pour que son ID soit dans lasttarget. requiredSlots=2 - exemple de paramètre, remplacez-le par le coût réel de cette créature sur votre serveur. S'il n'y a pas assez d'espace, la cible n'est pas fixée et la compétence n'est pas appelée. Sinon, la file d'attente de la cible est préparée AVANT l'unique argument UseSkill("Animal Taming"). Lancer une tentative ne garantit pas le succès : la compétence, la portée, la capacité à apprivoiser et la réponse du serveur sont importantes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetPetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetsmax-3-vérification-de-réutilisation-pour-des-créatures-de-coûts-différents---classe-de-scénario"></a>
#### 3. Vérification de réutilisation pour des créatures de coûts différents - classe de scénario

**Paramètres et déroulement de l’exécution :**

- CanAddFollower est une aide utilisateur entièrement déclarée, pas une nouvelle commande UO. Il renvoie 1/true s'il y a une limite de cache suffisante, sinon 0/false. Le paramètre extraSlots est le coût de la créature AJOUTÉE, pas son type/ID. 2 - exemple ; La fonction n’apprivoise ni n’invoque. Le contrôle doit être répété immédiatement avant l'action.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetPetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpetsmax-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpetsmax-uogetpetsmax--uogetpetsmax"></a>
#### `UO.GetPetsMax()` — `UO.GetPetsMax()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`](FR-Runtime-Helpers-2#helper-285bed8c2820be8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](FR-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


