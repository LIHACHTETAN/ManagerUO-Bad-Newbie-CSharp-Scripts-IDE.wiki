[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Magie

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Pages détaillées des commandes: [UO.TicksSpell](FR-API-UO-TicksSpell)

Sorts, capacités et mouvements avec magie. Pour une action ciblée, fixez l’objectif à l’avance et vérifiez les conditions d’application.

## Sorts : tous les noms et numéros

[Ouvrir le catalogue complet et les exemples](FR-Spell-Catalog)

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Cast | [UO.Cast](FR-UO-Topic-magic#uocast-1) |
| CastToObject | [UO.CastToObject](FR-UO-Topic-magic#uocasttoobject-1) |
| CastAbility | [UO.CastAbility](FR-UO-Topic-magic#uocastability) |
| Active Spell Ability | [UO.IsActiveSpellAbility](FR-UO-Topic-magic#uoisactivespellability) |
| Spell Timers | [UO.TicksSpell](FR-UO-Topic-magic#uoticksspell) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Fonderie

[UO.Cast](FR-UO-Topic-magic#uocast-1) · [UO.CastToObject](FR-UO-Topic-magic#uocasttoobject-1) · [UO.CastAbility](FR-UO-Topic-magic#uocastability) · [UO.IsActiveSpellAbility](FR-UO-Topic-magic#uoisactivespellability) · [UO.TicksSpell](FR-UO-Topic-magic#uoticksspell)

### Voyage

[UO.AddRecall](FR-UO-Topic-magic#uoaddrecall) · [UO.AddGate](FR-UO-Topic-magic#uoaddgate)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Cast

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-magic#uocast-1)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-magic#uocasttoobject-1)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

## Référence complète des commandes

---

<a name="uo-addgate"></a>
## UO.AddGate

[Українська](UO-Topic-magic#uoaddgate) · [Русский](RU-UO-Topic-magic#uoaddgate) · [English](EN-UO-Topic-magic#uoaddgate) · [Deutsch](DE-UO-Topic-magic#uoaddgate) · [Français](FR-UO-Topic-magic#uoaddgate) · [Italiano](IT-UO-Topic-magic#uoaddgate) · [Español](ES-UO-Topic-magic#uoaddgate) · [繁體中文](ZH-TW-UO-Topic-magic#uoaddgate) · [日本語](JA-UO-Topic-magic#uoaddgate) · [한국어](KO-UO-Topic-magic#uoaddgate)

<a name="uo-addgate-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddGate(object? bookSerial);
```

<a name="uo-addgate-paramètres"></a>
### Paramètres

- `bookSerial` est une valeur d'identifiant que le script compatible enregistre en tant qu'entrée de liste héritée. Au moment de l'exécution actuelle, la valeur est sérialisée en chaîne ; La commande ne vérifie pas l'existence d'un objet dans le monde.

<a name="uo-addgate-valeur-de-retour"></a>
### Valeur de retour

`void`. L'équipe ne confirme pas la disponibilité du livre ni la création du portail de jeu.

<a name="uo-addgate-comportement"></a>
### Comportement

- La valeur est ajoutée à la liste `AddGate` de l'état d'exécution actuel. Dans ClassicUO, cette liste de compatibilité ne déclenche pas d'action de jeu et n'a pas de getter public documenté à lire.

<a name="uo-addgate-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addgate-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="uo-addgate-1-enregistrez-lid-en-tant-que-données-héritées-sans-ouvrir-le-portail---scénario-direct"></a>
#### 1. Enregistrez l'ID en tant que données héritées sans ouvrir le portail. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez l'ID en tant que données héritées sans ouvrir le portail.

```csharp
UO.AddGate("0x40012345");
```

<a name="uo-addgate-2-utilisez-la-valeur-de-la-chaîne-transmise-à-un-script-compatible---fonction-de-script"></a>
#### 2. Utilisez la valeur de la chaîne transmise à un script compatible. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Utilisez la valeur de la chaîne transmise à un script compatible.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

<a name="uo-addgate-3-écrivez-la-valeur-dans-la-liste-dexécution-addgate---cours-de-script"></a>
#### 3. Écrivez la valeur dans la liste d'exécution AddGate. - cours de script

**Paramètres et déroulement de l’exécution :**

- Écrivez la valeur dans la liste d'exécution AddGate.
- L'appel stocke les données de compatibilité ; il n'utilise pas le livre dans le monde.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addgate-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-addgate-uoaddgatebookserial--uoaddgateany"></a>
#### `UO.AddGate(bookSerial)` — `UO.AddGate(Any)`

**Paramètres:** `bookSerial` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-1114d0aca126fde8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addrecall"></a>
## UO.AddRecall

[Українська](UO-Topic-magic#uoaddrecall) · [Русский](RU-UO-Topic-magic#uoaddrecall) · [English](EN-UO-Topic-magic#uoaddrecall) · [Deutsch](DE-UO-Topic-magic#uoaddrecall) · [Français](FR-UO-Topic-magic#uoaddrecall) · [Italiano](IT-UO-Topic-magic#uoaddrecall) · [Español](ES-UO-Topic-magic#uoaddrecall) · [繁體中文](ZH-TW-UO-Topic-magic#uoaddrecall) · [日本語](JA-UO-Topic-magic#uoaddrecall) · [한국어](KO-UO-Topic-magic#uoaddrecall)

<a name="uo-addrecall-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddRecall(object? bookSerial);
```

<a name="uo-addrecall-paramètres"></a>
### Paramètres

- `bookSerial` est une valeur d'identifiant que le script compatible enregistre en tant qu'entrée de liste héritée. Le runtime sérialise la valeur transmise dans une chaîne.

<a name="uo-addrecall-valeur-de-retour"></a>
### Valeur de retour

`void`. L'appel ne renvoie aucun résultat et ne confirme pas la présence du livre.

<a name="uo-addrecall-comportement"></a>
### Comportement

- La valeur est ajoutée à la liste `AddRecall` de l'état d'exécution actuel. Dans ClassicUO, cette liste de compatibilité elle-même n'envoie pas de commandes de jeu et n'a pas de getter public documenté à lire.

<a name="uo-addrecall-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addrecall-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="uo-addrecall-1-enregistrez-la-valeur-en-tant-que-données-de-compatibilité-nexécutez-pas-recall---scénario-direct"></a>
#### 1. Enregistrez la valeur en tant que données de compatibilité, n'exécutez pas Recall. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez la valeur en tant que données de compatibilité, n'exécutez pas Recall.

```csharp
UO.AddRecall("0x40012345");
```

<a name="uo-addrecall-2-passez-lidentifiant-via-une-variable-chaîne---fonction-de-script"></a>
#### 2. Passez l'identifiant via une variable chaîne. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passez l'identifiant via une variable chaîne.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

<a name="uo-addrecall-3-chaque-appel-ajoute-une-entrée-distincte-à-addrecall-du-runtime-actuel---cours-de-script"></a>
#### 3. Chaque appel ajoute une entrée distincte à AddRecall du runtime actuel. - cours de script

**Paramètres et déroulement de l’exécution :**

- Chaque appel ajoute une entrée distincte à AddRecall du runtime actuel.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addrecall-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-addrecall-uoaddrecallbookserial--uoaddrecallany"></a>
#### `UO.AddRecall(bookSerial)` — `UO.AddRecall(Any)`

**Paramètres:** `bookSerial` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-B#helper-b5b1904f13e472a5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cast"></a>
## UO.Cast

[Українська](UO-Topic-magic#uocast-1) · [Русский](RU-UO-Topic-magic#uocast-1) · [English](EN-UO-Topic-magic#uocast-1) · [Deutsch](DE-UO-Topic-magic#uocast-1) · [Français](FR-UO-Topic-magic#uocast-1) · [Italiano](IT-UO-Topic-magic#uocast-1) · [Español](ES-UO-Topic-magic#uocast-1) · [繁體中文](ZH-TW-UO-Topic-magic#uocast-1) · [日本語](JA-UO-Topic-magic#uocast-1) · [한국어](KO-UO-Topic-magic#uocast-1)

<a name="uo-cast-signatures-c"></a>
### Signatures C#

```csharp
int UO.Cast(object? spellName);
```

Demande l'utilisation d'un sort par nom. Exactement un paramètre : spellName, par exemple UO.Cast("Heal"). La cible est sélectionnée séparément : avec la souris en utilisant le réticule apparu ou via WaitTargetObject avant Cast. Accepter une demande ne confirme pas un effet réussi.

<a name="uo-cast-paramètres"></a>
### Paramètres

- `spellName` - Ligne obligatoire - le nom anglais du sort entre guillemets : "Heal", "Cure", "Greater Heal". Les noms ne sont pas traduits avec l'interface. Le dictionnaire reconnaît également les alias intégrés et les mots orthographiés. Le numérique ID, y compris la chaîne "29", la cible, la distance, la notoriété, maxZ et l'attente ne sont pas des paramètres Cast. [Tous les noms et écoles](FR-Spell-Catalog).

<a name="uo-cast-valeur-de-retour"></a>
### Valeur de retour

int : 1/true—le client a accepté la demande ; 0/false - le nom n'est pas reconnu ou la demande est localement rejetée. Vous pouvez écrire if UO.Cast("Heal") { ... } ou comparer avec 1/true. Ce ne sont pas des sorts ID ou des preuves de guérison/dégâts. Un argument manquant ou supplémentaire provoque une erreur. Le commandement ne s'attend pas à viser et à terminer le sort.

<a name="uo-cast-comportement"></a>
### Comportement

- Forme unique : UO.Cast(spellName). Il n’y a pas de deuxième argument ou d’argument ultérieur. La recherche d'une cible, la préparation d'une réponse, l'attente et l'effacement sont effectués par des commandes distinctes.
- Pour sélectionner manuellement, effacez votre file d'attente précédente CancelWaitTarget, appelez Cast et cliquez sur l'objet souhaité avec votre réticule. Le Cast lui-même ne vide pas la file d'attente : le script aurait pu le préparer à l'avance.
- Pour une cible automatique, appelez d'abord WaitTargetObject(serial/alias), puis Cast(name). Cet ordre vous permet de répondre à la visée rapide du serveur. Pour les sorts sans portée, ne préparez pas de réponse.
- Le serveur détermine la disponibilité du sort, les ressources, la cible valide, la portée et l'effet. Un résultat positif ne fait que confirmer l'acceptation locale de la demande.
- La file d'attente préparée peut rester sans surveillance en cas de panne du serveur. Supprimez-le CancelWaitTarget après une attente limitée ou un échec local. N'exécutez pas d'autres scripts en parallèle avec la cible.
- Une demande acceptée met à jour TicksSpell. Cast n'attend pas que HP soit animé, soigné ou modifié. Le catalogue ID explique le protocole interne, mais ne remplace pas le nom dans l'argument.

<a name="uo-cast-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-cast-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Cast("Cure");
UO.Print("Cast: " + Convert.ToString(result));
```

<a name="uo-cast-1-cure--sélectionnez-la-cible-avec-la-souris---script-direct"></a>
#### 1. Cure : sélectionnez la cible avec la souris - script direct

**Paramètres et déroulement de l’exécution :**

- Cure est le seul argument de Cast. Après le lancement, sélectionnez le personnage à l'aide du viseur du jeu. Vérifiez la panne du serveur et le résultat dans le jeu.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cast-2-guérir--cible-séparée-pour-vous-même---fonction-de-script"></a>
#### 2. Guérir : cible séparée pour vous-même - fonction de script

**Paramètres et déroulement de l’exécution :**

- self — argument WaitTargetObject ; Guérir est le seul argument de Cast. 3000 - trois secondes pour viser dans cet exemple, ce n'est pas une garantie d'achèvement de la guérison. Supprime enfin la réponse restante et en cas d'échec.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cast-3-fonction-complète-pour-lallié-sélectionné---classe-de-scénario"></a>
#### 3. Fonction complète pour l'allié sélectionné - classe de scénario

**Paramètres et déroulement de l’exécution :**

- spellName, target, cleanupDelayMs - paramètres de votre fonction CastAtObject, pas de surcharge UO.Cast. En interne, Cast n'accepte que spellName. ASC convertit la chaîne ID en nombre ; 4000 — délai de suppression de la file d'attente. true signifie acceptation de la demande et non réussite du traitement.

<a name="uo-cast-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cast-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-cast-uocastspellname--uocaststring"></a>
#### `UO.Cast(spellName)` — `UO.Cast(String)`

**Paramètres:** `spellName` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Cast`](FR-Runtime-Helpers-F#helper-fc74e9e407031700).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").")`.
- [`InjectionScript.Runtime.InjectionApiUO.CastCore`](FR-Runtime-Helpers-0#helper-03658929093ca8af): `CastCore(spellName)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-castability"></a>
## UO.CastAbility

[Українська](UO-Topic-magic#uocastability) · [Русский](RU-UO-Topic-magic#uocastability) · [English](EN-UO-Topic-magic#uocastability) · [Deutsch](DE-UO-Topic-magic#uocastability) · [Français](FR-UO-Topic-magic#uocastability) · [Italiano](IT-UO-Topic-magic#uocastability) · [Español](ES-UO-Topic-magic#uocastability) · [繁體中文](ZH-TW-UO-Topic-magic#uocastability) · [日本語](JA-UO-Topic-magic#uocastability) · [한국어](KO-UO-Topic-magic#uocastability)

<a name="uo-castability-signatures-c"></a>
### Signatures C#

```csharp
int UO.CastAbility(object? abilityId);
```

Bascule la capacité actuellement sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une capacité déjà sélectionnée la désélectionne.

<a name="uo-castability-paramètres"></a>
### Paramètres

- `abilityId` — Nom de la capacité ou chaîne numérique résolue par ResolveClassicUOAbilityId ; la valeur inconnue donne 0.

<a name="uo-castability-valeur-de-retour"></a>
### Valeur de retour

int 1 — le client a appelé la capacité primaire/secondaire actuelle ; 0 - aucun personnage, ID inconnu ou la capacité ne correspond pas à l'arme actuelle.

<a name="uo-castability-comportement"></a>
### Comportement

- 1 décrit l'acceptation d'une demande client, plutôt qu'un succès ou une radiation de ressources par le serveur. ID, qui n'est pas la capacité primaire/secondaire actuelle, renvoie 0 même si elle se trouve dans le répertoire.
- GameActions.UsePrimaryAbility/UseSecondaryAbility vérifiez le bit 0x80. Lorsque le bit est désactivé, désélectionnez l'autre option et envoyez la capacité sélectionnée ; lorsqu'il est déjà activé, envoyez ID 0 pour le désactiver. Ensuite, le bit est commuté. Le retour de 1 confirme l'appel à cette branche client, y compris l'arrêt.

<a name="uo-castability-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-castability-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CastAbility(UO.GetAbilityID("Armor Ignore"));
UO.Print("CastAbility: " + Convert.ToString(result));
```

<a name="uo-castability-1-résoudre-le-nom-de-la-capacité--script-direct"></a>
#### 1. Résoudre le nom de la capacité – Script direct

**Paramètres et déroulement de l’exécution :**

- La disponibilité dans le catalogue est distincte de la correspondance des armes.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-castability-2-appel-par-nom---fonction-de-script"></a>
#### 2. Appel par nom - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le nom se résout en ID et est comparé à l'arme actuelle.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="uo-castability-3-id-invalide---classe-de-script"></a>
#### 3. ID invalide - classe de script

**Paramètres et déroulement de l’exécution :**

- Zero est en dehors du répertoire et renvoie 0 sans activation.

<a name="uo-castability-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-castability-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-castability-uocastabilityabilityid--uocastabilityinteger"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(Integer)`

**Paramètres:** `abilityId` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](FR-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](FR-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="uo-castability-uocastabilityabilityid--uocastabilitystring"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(String)`

**Paramètres:** `abilityId` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](FR-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](FR-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](FR-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-casttoobject"></a>
## UO.CastToObject

[Українська](UO-Topic-magic#uocasttoobject-1) · [Русский](RU-UO-Topic-magic#uocasttoobject-1) · [English](EN-UO-Topic-magic#uocasttoobject-1) · [Deutsch](DE-UO-Topic-magic#uocasttoobject-1) · [Français](FR-UO-Topic-magic#uocasttoobject-1) · [Italiano](IT-UO-Topic-magic#uocasttoobject-1) · [Español](ES-UO-Topic-magic#uocasttoobject-1) · [繁體中文](ZH-TW-UO-Topic-magic#uocasttoobject-1) · [日本語](JA-UO-Topic-magic#uocasttoobject-1) · [한국어](KO-UO-Topic-magic#uocasttoobject-1)

<a name="uo-casttoobject-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.CastToObject(object? spellName, object? objID);
```

Place une cible d'objet en attente et envoie un sort par nom ou numérique ID.

<a name="uo-casttoobject-paramètres"></a>
### Paramètres

- `spellName` - string avec le nom du sort, y compris un trait de soulignement au lieu d'un espace, ou un numérique ID pour bridge.Cast.
- `objID` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="uo-casttoobject-valeur-de-retour"></a>
### Valeur de retour

int/boolean result 1 — le client a accepté la demande Cast ; 0 — demande rejetée. La réussite du sort n'est pas confirmée par le serveur.

<a name="uo-casttoobject-comportement"></a>
### Comportement

- La forme chaîne passe par CastAtTarget ; la forme numérique met WaitTargetObject, puis bridge.Cast. Si Cast échoue, la cible en attente est annulée. Après acceptation, ticksSpell est mis à jour.
- Bridge rejette spellId non positif, aucune connexion et caractère mort. Le minuteur marque l'envoi, pas la fin du casting ; le résultat de l'impact sur l'objet dépend du serveur.

<a name="uo-casttoobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-casttoobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-casttoobject-1-offrez-vous---script-direct"></a>
#### 1. Offrez-vous - script direct

**Paramètres et déroulement de l’exécution :**

- Heal fait de self la cible du prochain curseur du serveur.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="uo-casttoobject-2-numérique-id---fonction-de-script"></a>
#### 2. Numérique ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- La forme numérique transmet ID 4 au client ; 1 signifie envoyer une demande.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="uo-casttoobject-3-vérifier-lobjet-sélectionné---classe-de-script"></a>
#### 3. Vérifier l'objet sélectionné - Classe de script

**Paramètres et déroulement de l’exécution :**

- Une vérification d'existence locale permet d'éviter d'utiliser le lasttarget manquant.

<a name="uo-casttoobject-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-casttoobject-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-casttoobject-uocasttoobjectspellname-objid--uocasttoobjectanyany"></a>
#### `UO.CastToObject(spellName, objID)` — `UO.CastToObject(Any,Any)`

**Paramètres:** `spellName` (Any), `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-dead15661a0b61b8).
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](FR-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](FR-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](FR-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isactivespellability"></a>
## UO.IsActiveSpellAbility

[Українська](UO-Topic-magic#uoisactivespellability) · [Русский](RU-UO-Topic-magic#uoisactivespellability) · [English](EN-UO-Topic-magic#uoisactivespellability) · [Deutsch](DE-UO-Topic-magic#uoisactivespellability) · [Français](FR-UO-Topic-magic#uoisactivespellability) · [Italiano](IT-UO-Topic-magic#uoisactivespellability) · [Español](ES-UO-Topic-magic#uoisactivespellability) · [繁體中文](ZH-TW-UO-Topic-magic#uoisactivespellability) · [日本語](JA-UO-Topic-magic#uoisactivespellability) · [한국어](KO-UO-Topic-magic#uoisactivespellability)

<a name="uo-isactivespellability-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.IsActiveSpellAbility(object? spellName);
```

Vérifie si le serveur a signalé l'état actif de la capacité/du sort sélectionné. Utile avant de réactiver une capacité canalisée. Il n'allume rien, ne lance ni ne sélectionne de cible.

<a name="uo-isactivespellability-paramètres"></a>
### Paramètres

- `spellName` - Le seul paramètre obligatoire : un nom anglais du catalogue de sorts ou l'intégralité du ID. Par exemple, « Confiance » et 402 représentent le même sort Bushido. Le cas n’est pas important ; les traits de soulignement dans le nom sont remplacés par des espaces. La droite numérique est également reconnue. Ne transmettez pas le caractère ID, le type d'objet ou le numéro de compétence.

<a name="uo-isactivespellability-valeur-de-retour"></a>
### Valeur de retour

int : 1 - le serveur a signalé l'état actif de ce ID ; 0 - il n'existe actuellement aucun état actif de ce type. Dans C# vérifiez le résultat numérique : if (UO.IsActiveSpellAbility(402) != 0) { ... }. Il s'agit d'un signe logique, pas du numéro, de l'heure ou du résultat du dernier lancer. Nom inconnu, ID en dehors de 1…65535 et aucun état résultant donne également 0.

<a name="uo-isactivespellability-comportement"></a>
### Comportement

- La liste met à jour le package serveur 0xBF/0x25 : l'activation ajoute ID, la désactivation le supprime. Fonctionne sans fenêtre graphique et sans bouton orthographique à l'écran. La fermeture d'une fenêtre enregistre l'état ; rompre la connexion l'efface. Répondre 0 ne prouve pas que le personnage est incapable de lancer le sort. Le serveur doit envoyer ce statut ; Ce n’est pas une vérification universelle pour tous les buffs. Pour les soins/rappels instantanés, un tel exemple ne confirme pas un lancer réussi. La durée du sort, le mana restant, la disponibilité et le succès ne sont pas déterminés par cette commande.

<a name="uo-isactivespellability-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isactivespellability-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.IsActiveSpellAbility(402);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isactivespellability-1-vérification-de-létat-à-laide-de-id---script-direct"></a>
#### 1. Vérification de l'état à l'aide de ID - script direct

**Paramètres et déroulement de l’exécution :**

- 402 - ID Confiance. La variable active contient soit 1, soit 0 ; true équivaut ici à 1. Le message décrit l'état reçu, et non le résultat de la tentative de diffusion.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isactivespellability-2-ne-pas-répéter-la-capacité-active--fonction-de-script"></a>
#### 2. Ne pas répéter la capacité active – Fonction de script

**Paramètres et déroulement de l’exécution :**

- "Confiance" - le même ID 402. Cast n'accepte que le nom. La demande est envoyée une fois s'il n'y a pas de statut actif ; cela ne garantit pas le succès sur le serveur. N'exécutez pas cet extrait dans une boucle rapide ; la réponse du serveur peut être retardée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isactivespellability-3-en-attente-dun-accusé-de-réception-avec-limite---classe-de-script"></a>
#### 3. En attente d'un accusé de réception avec limite - Classe de script

**Paramètres et déroulement de l’exécution :**

- épeler - nom ou ID ; attendu — true pour allumer, false pour éteindre ; timeoutMs — limite d'attente en millisecondes. Main attend jusqu'à 500 ms avec des vérifications toutes les 25 ms et ne lance rien. La fonction renvoie true s'il y a une correspondance, sinon false. Il s’agit là d’une attente limitée d’un État local, et non d’une preuve de la raison de son changement ; le temps réel peut augmenter si le script est en pause ou en charge.

<a name="uo-isactivespellability-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isactivespellability-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-isactivespellability-uoisactivespellabilityspellname--uoisactivespellabilityany"></a>
#### `UO.IsActiveSpellAbility(spellName)` — `UO.IsActiveSpellAbility(Any)`

**Paramètres:** `spellName` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a0ef094f08888bdb).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](FR-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](FR-Runtime-Helpers-4#helper-44f3cc04fa63cc80): `bridge.IsActiveSpell(spellId.Value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isactivespellability":

                {

                    int? spellId = arguments[0].Kind == InjectionValueKind.String

                        ? ConvertSpellName(Text(0).Replace('_', ' '))

                        : (int?)Arg(0);

                    return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksspell"></a>
## UO.TicksSpell

[Українська](UO-Topic-magic#uoticksspell) · [Русский](RU-UO-Topic-magic#uoticksspell) · [English](EN-UO-Topic-magic#uoticksspell) · [Deutsch](DE-UO-Topic-magic#uoticksspell) · [Français](FR-UO-Topic-magic#uoticksspell) · [Italiano](IT-UO-Topic-magic#uoticksspell) · [Español](ES-UO-Topic-magic#uoticksspell) · [繁體中文](ZH-TW-UO-Topic-magic#uoticksspell) · [日本語](JA-UO-Topic-magic#uoticksspell) · [한국어](KO-UO-Topic-magic#uoticksspell)

<a name="uo-ticksspell-signatures-c"></a>
### Signatures C#

```csharp
int UO.TicksSpell();
```

Lit la marque enregistrée TicksSpell.

<a name="uo-ticksspell-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-ticksspell-valeur-de-retour"></a>
### Valeur de retour

int — marque UO.Timer en dixièmes de seconde à partir du début de l'exécution. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

<a name="uo-ticksspell-comportement"></a>
### Comportement

- Renvoie le champ ticksSpell. Il est mis à jour par le Cast/CastAtTarget accepté avec succès ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

<a name="uo-ticksspell-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-ticksspell-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.TicksSpell();
UO.Print("TicksSpell: " + Convert.ToString(result));
```

<a name="uo-ticksspell-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la marque enregistrée TicksSpell.

```csharp
var stamp = UO.TicksSpell();
UO.Print(stamp);
```

<a name="uo-ticksspell-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Renvoie le champ ticksSpell. Il est mis à jour par le Cast/CastAtTarget accepté avec succès ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksSpell();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksspell-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

<a name="uo-ticksspell-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        var before = UO.TicksSpell();
        UO.Wait(250);
        var after = UO.TicksSpell();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksspell-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-ticksspell-uoticksspell--uoticksspell"></a>
#### `UO.TicksSpell()` — `UO.TicksSpell()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksSpell`](FR-Runtime-Helpers-0#helper-0f7ee75cbf4705e0).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TicksSpell() => ticksSpell;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
