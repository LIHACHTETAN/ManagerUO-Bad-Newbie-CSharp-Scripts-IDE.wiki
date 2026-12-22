[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Compétences

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Appliquer les compétences, lire les valeurs et gérer les verrous de compétences. Le nom de la compétence et la disponibilité de l'action dépendent des données supportées par le client/serveur.

## Compétences : noms et numéros exacts

[Ouvrir le catalogue complet et les exemples](FR-Skill-Catalog)

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| UseSkill | [UO.UseSkill](FR-UO-Topic-skills#uo-useskill) |
| Skill Value | [UO.GetSkillValue](FR-UO-Topic-skills#uo-getskillvalue) · [UO.SkillVal](FR-UO-Topic-skills#uo-skillval) |
| Skill Current Value | [UO.GetSkillCurrentValue](FR-UO-Topic-skills#uo-getskillcurrentvalue) |
| Skill Cap | [UO.GetSkillCap](FR-UO-Topic-skills#uo-getskillcap) |
| Skill Locks | [UO.GetSkillLockState](FR-UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](FR-UO-Topic-skills#uo-setskilllockstate) |
| Tracking | [UO.Track](FR-UO-Topic-skills#uo-track) |
| Snooping | [UO.Snoop](FR-UO-Topic-skills#uo-snoop) |
| Stealth | [UO.StealthCnt](FR-UO-Topic-skills#uo-stealthcnt) · [UO.UseSkill](FR-UO-Topic-skills#uo-useskill) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Compétences

[UO.UseSkill](FR-UO-Topic-skills#uo-useskill) · [UO.GetSkillCap](FR-UO-Topic-skills#uo-getskillcap) · [UO.GetSkillCurrentValue](FR-UO-Topic-skills#uo-getskillcurrentvalue) · [UO.GetSkillValue](FR-UO-Topic-skills#uo-getskillvalue) · [UO.GetSkillLockState](FR-UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](FR-UO-Topic-skills#uo-setskilllockstate) · [UO.SkillLockState](FR-UO-Topic-skills#uo-skilllockstate) · [UO.SkillVal](FR-UO-Topic-skills#uo-skillval) · [UO.Track](FR-UO-Topic-skills#uo-track) · [UO.Snoop](FR-UO-Topic-skills#uo-snoop) · [UO.StealthCnt](FR-UO-Topic-skills#uo-stealthcnt) · [UO.TicksSkill](FR-UO-Topic-skills#uo-ticksskill)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.UseSkill

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-skills#uo-useskill)

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetSkillValue

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-skills#uo-getskillvalue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

## Référence complète des commandes

---

<a name="uo-getskillcap"></a>
## UO.GetSkillCap

[Українська](UO-Topic-skills#uo-getskillcap) · [Русский](RU-UO-Topic-skills#uo-getskillcap) · [English](EN-UO-Topic-skills#uo-getskillcap) · [Deutsch](DE-UO-Topic-skills#uo-getskillcap) · [Français](FR-UO-Topic-skills#uo-getskillcap) · [Italiano](IT-UO-Topic-skills#uo-getskillcap) · [Español](ES-UO-Topic-skills#uo-getskillcap) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcap) · [日本語](JA-UO-Topic-skills#uo-getskillcap) · [한국어](KO-UO-Topic-skills#uo-getskillcap)

<a name="uo-getskillcap-signatures-c"></a>
### Signatures C#

```csharp
double UO.GetSkillCap(object? skillName);
```

Lit la limite de compétences reçue du serveur.

<a name="uo-getskillcap-paramètres"></a>
### Paramètres

- `skillName` - Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.

<a name="uo-getskillcap-valeur-de-retour"></a>
### Valeur de retour

double (Double) - points de compétence par incréments de 0,1, par exemple 95,1, pas 951. Le champ CapFixed est divisé par 10 directement en Double. 0 signifie zéro compétence ou aucun personnage/compétence. Le résultat n'est pas bool. Les legs SkillVal/BaseVal ont une échelle différente – ne mélangez pas ces familles.

<a name="uo-getskillcap-comportement"></a>
### Comportement

- La lecture s'effectue via Invoke sur le thread de jeu en fonction des données déjà reçues ; les paquets réseau ne sont pas envoyés. La compétence n'est ni utilisée ni entraînée. Deux requêtes - deux instantanés distincts.
- Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

<a name="uo-getskillcap-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getskillcap-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetSkillCap("Mining");
UO.Print("GetSkillCap: " + Convert.ToString(result));
```

<a name="uo-getskillcap-1-lecture-et-sortie---script-direct"></a>
#### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = "Mining";
var value = UO.GetSkillCap(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcap-2-appliquer-en-condition-ou-en-comparaison---fonction-script"></a>
#### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCap("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcap-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

<a name="uo-getskillcap-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCap(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillcap-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getskillcap-uogetskillcapskillname--uogetskillcapany"></a>
#### `UO.GetSkillCap(skillName)` — `UO.GetSkillCap(Any)`

**Paramètres:** `skillName` (Any)

**Résultat:** `double` / `Decimal`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-41bd3a14bc8cc243).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](FR-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskillcurrentvalue"></a>
## UO.GetSkillCurrentValue

[Українська](UO-Topic-skills#uo-getskillcurrentvalue) · [Русский](RU-UO-Topic-skills#uo-getskillcurrentvalue) · [English](EN-UO-Topic-skills#uo-getskillcurrentvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillcurrentvalue) · [Français](FR-UO-Topic-skills#uo-getskillcurrentvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillcurrentvalue) · [Español](ES-UO-Topic-skills#uo-getskillcurrentvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcurrentvalue) · [日本語](JA-UO-Topic-skills#uo-getskillcurrentvalue) · [한국어](KO-UO-Topic-skills#uo-getskillcurrentvalue)

<a name="uo-getskillcurrentvalue-signatures-c"></a>
### Signatures C#

```csharp
double UO.GetSkillCurrentValue(object? skillName);
```

Lit la valeur effective de la compétence avec les modificateurs.

<a name="uo-getskillcurrentvalue-paramètres"></a>
### Paramètres

- `skillName` - Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.

<a name="uo-getskillcurrentvalue-valeur-de-retour"></a>
### Valeur de retour

double (Double) - points de compétence par incréments de 0,1, par exemple 95,1, pas 951. Le champ ValueFixed est divisé par 10 directement en Double. 0 signifie zéro compétence ou aucun personnage/compétence. Le résultat n'est pas bool. Les legs SkillVal/BaseVal ont une échelle différente – ne mélangez pas ces familles.

<a name="uo-getskillcurrentvalue-comportement"></a>
### Comportement

- La lecture s'effectue via Invoke sur le thread de jeu en fonction des données déjà reçues ; les paquets réseau ne sont pas envoyés. La compétence n'est ni utilisée ni entraînée. Deux requêtes - deux instantanés distincts.
- Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

<a name="uo-getskillcurrentvalue-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getskillcurrentvalue-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetSkillCurrentValue("Mining");
UO.Print("GetSkillCurrentValue: " + Convert.ToString(result));
```

<a name="uo-getskillcurrentvalue-1-lecture-et-sortie---script-direct"></a>
#### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcurrentvalue-2-appliquer-en-condition-ou-en-comparaison---fonction-script"></a>
#### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcurrentvalue-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

<a name="uo-getskillcurrentvalue-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillcurrentvalue-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getskillcurrentvalue-uogetskillcurrentvalueskillname--uogetskillcurrentvalueany"></a>
#### `UO.GetSkillCurrentValue(skillName)` — `UO.GetSkillCurrentValue(Any)`

**Paramètres:** `skillName` (Any)

**Résultat:** `double` / `Decimal`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1cc8aa1bae70065b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](FR-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskilllockstate"></a>
## UO.GetSkillLockState

[Українська](UO-Topic-skills#uo-getskilllockstate) · [Русский](RU-UO-Topic-skills#uo-getskilllockstate) · [English](EN-UO-Topic-skills#uo-getskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-getskilllockstate) · [Français](FR-UO-Topic-skills#uo-getskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-getskilllockstate) · [Español](ES-UO-Topic-skills#uo-getskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskilllockstate) · [日本語](JA-UO-Topic-skills#uo-getskilllockstate) · [한국어](KO-UO-Topic-skills#uo-getskilllockstate)

<a name="uo-getskilllockstate-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetSkillLockState(object? skillName);
```

Lit le mode de changement de compétence locale.

<a name="uo-getskilllockstate-paramètres"></a>
### Paramètres

- `skillName` - Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.

<a name="uo-getskilllockstate-valeur-de-retour"></a>
### Valeur de retour

int : 0 - augmentation, 1 - diminution, 2 - blocage. Il s'agit d'un code de mode, pas true/false. Pour une compétence inconnue ou un personnage manquant, −1 est renvoyé.

<a name="uo-getskilllockstate-comportement"></a>
### Comportement

- La lecture s'effectue via Invoke sur le thread de jeu en fonction des données déjà reçues ; les paquets réseau ne sont pas envoyés. La compétence n'est ni utilisée ni entraînée. Deux requêtes - deux instantanés distincts.
- Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

<a name="uo-getskilllockstate-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getskilllockstate-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetSkillLockState("Mining");
UO.Print("GetSkillLockState: " + Convert.ToString(result));
```

<a name="uo-getskilllockstate-1-lecture-et-sortie---script-direct"></a>
#### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="uo-getskilllockstate-2-appliquer-en-condition-ou-en-comparaison---fonction-script"></a>
#### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetSkillLockState("Mining");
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

<a name="uo-getskilllockstate-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

<a name="uo-getskilllockstate-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskilllockstate-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getskilllockstate-uogetskilllockstateskillname--uogetskilllockstateany"></a>
#### `UO.GetSkillLockState(skillName)` — `UO.GetSkillLockState(Any)`

**Paramètres:** `skillName` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e84fb89f2c16a4fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](FR-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskillvalue"></a>
## UO.GetSkillValue

[Українська](UO-Topic-skills#uo-getskillvalue) · [Русский](RU-UO-Topic-skills#uo-getskillvalue) · [English](EN-UO-Topic-skills#uo-getskillvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillvalue) · [Français](FR-UO-Topic-skills#uo-getskillvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillvalue) · [Español](ES-UO-Topic-skills#uo-getskillvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillvalue) · [日本語](JA-UO-Topic-skills#uo-getskillvalue) · [한국어](KO-UO-Topic-skills#uo-getskillvalue)

<a name="uo-getskillvalue-signatures-c"></a>
### Signatures C#

```csharp
double UO.GetSkillValue(object? skillName);
```

Lit la valeur de base de la compétence sans modificateurs.

<a name="uo-getskillvalue-paramètres"></a>
### Paramètres

- `skillName` - Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.

<a name="uo-getskillvalue-valeur-de-retour"></a>
### Valeur de retour

double (Double) - points de compétence par incréments de 0,1, par exemple 95,1, pas 951. Le champ BaseFixed est divisé par 10 directement en Double. 0 signifie zéro compétence ou aucun personnage/compétence. Le résultat n'est pas bool. Les legs SkillVal/BaseVal ont une échelle différente – ne mélangez pas ces familles.

<a name="uo-getskillvalue-comportement"></a>
### Comportement

- La lecture s'effectue via Invoke sur le thread de jeu en fonction des données déjà reçues ; les paquets réseau ne sont pas envoyés. La compétence n'est ni utilisée ni entraînée. Deux requêtes - deux instantanés distincts.
- Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

<a name="uo-getskillvalue-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getskillvalue-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetSkillValue("Mining");
UO.Print("GetSkillValue: " + Convert.ToString(result));
```

<a name="uo-getskillvalue-1-lecture-et-sortie---script-direct"></a>
#### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillvalue-2-appliquer-en-condition-ou-en-comparaison---fonction-script"></a>
#### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillvalue-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

<a name="uo-getskillvalue-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillvalue-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getskillvalue-uogetskillvalueskillname--uogetskillvalueany"></a>
#### `UO.GetSkillValue(skillName)` — `UO.GetSkillValue(Any)`

**Paramètres:** `skillName` (Any)

**Résultat:** `double` / `Decimal`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-587fbf94ab7ebb1c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](FR-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setskilllockstate"></a>
## UO.SetSkillLockState

[Українська](UO-Topic-skills#uo-setskilllockstate) · [Русский](RU-UO-Topic-skills#uo-setskilllockstate) · [English](EN-UO-Topic-skills#uo-setskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-setskilllockstate) · [Français](FR-UO-Topic-skills#uo-setskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-setskilllockstate) · [Español](ES-UO-Topic-skills#uo-setskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-setskilllockstate) · [日本語](JA-UO-Topic-skills#uo-setskilllockstate) · [한국어](KO-UO-Topic-skills#uo-setskilllockstate)

<a name="uo-setskilllockstate-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetSkillLockState(object? skillName, object? skillState);
```

Demande un changement en mode compétence.

<a name="uo-setskilllockstate-paramètres"></a>
### Paramètres

- `skillName` - Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- `skillState` — Mode obligatoire : 0 — augmentation, 1 — diminution, 2 — blocage. Ce sont trois codes, pas bool ; true/false ne remplacent pas les noms de tous les modes.

<a name="uo-setskilllockstate-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être utilisé comme un succès/échec ou comparé à true. La lecture suivante montre le modèle local, pas la confirmation du serveur.

<a name="uo-setskilllockstate-comportement"></a>
### Comportement

- Une requête valide envoie un paquet via GameActions et change immédiatement de mode local. Le serveur peut appliquer ses propres restrictions ; Les augmentations de compétences ou de statistiques ne sont pas garanties. Les compétences inconnues, les index/modes invalides et les caractères manquants sont ignorés sans package.
- Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

<a name="uo-setskilllockstate-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setskilllockstate-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetSkillLockState");
UO.SetSkillLockState("Mining", 2);
```

<a name="uo-setskilllockstate-1-lecture-et-sortie---script-direct"></a>
#### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = "Mining";
var mode = 2;
UO.SetSkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-setskilllockstate-2-appliquer-en-condition-ou-en-comparaison---fonction-script"></a>
#### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetSkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setskilllockstate-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

<a name="uo-setskilllockstate-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SetSkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setskilllockstate-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setskilllockstate-uosetskilllockstateskillname-skillstate--uosetskilllockstateanyany"></a>
#### `UO.SetSkillLockState(skillName, skillState)` — `UO.SetSkillLockState(Any,Any)`

**Paramètres:** `skillName` (Any), `skillState` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-9a257937f8dcf08e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](FR-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-skilllockstate"></a>
## UO.SkillLockState

[Українська](UO-Topic-skills#uo-skilllockstate) · [Русский](RU-UO-Topic-skills#uo-skilllockstate) · [English](EN-UO-Topic-skills#uo-skilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-skilllockstate) · [Français](FR-UO-Topic-skills#uo-skilllockstate) · [Italiano](IT-UO-Topic-skills#uo-skilllockstate) · [Español](ES-UO-Topic-skills#uo-skilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skilllockstate) · [日本語](JA-UO-Topic-skills#uo-skilllockstate) · [한국어](KO-UO-Topic-skills#uo-skilllockstate)

<a name="uo-skilllockstate-signatures-c"></a>
### Signatures C#

```csharp
void UO.SkillLockState(object? skillName, object? skillState);
```

Demande un changement en mode compétence.

<a name="uo-skilllockstate-paramètres"></a>
### Paramètres

- `skillName` - Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- `skillState` — Mode obligatoire : 0 — augmentation, 1 — diminution, 2 — blocage. Ce sont trois codes, pas bool ; true/false ne remplacent pas les noms de tous les modes.

<a name="uo-skilllockstate-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être utilisé comme un succès/échec ou comparé à true. La lecture suivante montre le modèle local, pas la confirmation du serveur.

<a name="uo-skilllockstate-comportement"></a>
### Comportement

- Une requête valide envoie un paquet via GameActions et change immédiatement de mode local. Le serveur peut appliquer ses propres restrictions ; Les augmentations de compétences ou de statistiques ne sont pas garanties. Les compétences inconnues, les index/modes invalides et les caractères manquants sont ignorés sans package.
- Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

<a name="uo-skilllockstate-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-skilllockstate-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SkillLockState");
UO.SkillLockState("Mining", 2);
```

<a name="uo-skilllockstate-1-lecture-et-sortie---script-direct"></a>
#### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = "Mining";
var mode = 2;
UO.SkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-skilllockstate-2-appliquer-en-condition-ou-en-comparaison---fonction-script"></a>
#### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-skilllockstate-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-skilllockstate-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-skilllockstate-uoskilllockstateskillname-skillstate--uoskilllockstateanyany"></a>
#### `UO.SkillLockState(skillName, skillState)` — `UO.SkillLockState(Any,Any)`

**Paramètres:** `skillName` (Any), `skillState` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a6bbf283af267e7a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](FR-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-skillval"></a>
## UO.SkillVal

[Українська](UO-Topic-skills#uo-skillval) · [Русский](RU-UO-Topic-skills#uo-skillval) · [English](EN-UO-Topic-skills#uo-skillval) · [Deutsch](DE-UO-Topic-skills#uo-skillval) · [Français](FR-UO-Topic-skills#uo-skillval) · [Italiano](IT-UO-Topic-skills#uo-skillval) · [Español](ES-UO-Topic-skills#uo-skillval) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skillval) · [日本語](JA-UO-Topic-skills#uo-skillval) · [한국어](KO-UO-Topic-skills#uo-skillval)

<a name="uo-skillval-signatures-c"></a>
### Signatures C#

```csharp
int UO.SkillVal(object? skillName);
int UO.SkillVal(object? skill, object? variant);
```

Lit la valeur héritée d'une compétence ou son mode/croissance.

<a name="uo-skillval-paramètres"></a>
### Paramètres

- `variant` - Facultatif int : 0 - valeur effective (par défaut), 1 - valeur de base, 2 - augmentation de la valeur de base à partir de la première lecture de cette compétence en exécution, 3 - mode blocage.
- `skillName` — Nom issu du dictionnaire d'exécution skillNameToSkillId, par exemple "Mining". La casse n'est pas importante, mais les espaces ne sont pas coupés et _ n'est pas remplacé. Le texte numérique de cette fonction héritée n'est pas un index ; un nom inconnu affiche un message et donne 0.
- `skill` — Nom issu du dictionnaire d'exécution skillNameToSkillId, par exemple "Mining". La casse n'est pas importante, mais les espaces ne sont pas coupés et _ n'est pas remplacé. Le texte numérique de cette fonction héritée n'est pas un index ; un nom inconnu affiche un message et donne 0.

<a name="uo-skillval-valeur-de-retour"></a>
### Valeur de retour

int : options 0/1/2 - dixièmes de points de compétence (951 = 95.1) ; option 3 - mode 0/1/2 ou -1 s'il n'y a pas de joueur/compétence. Le nom/variante inconnu donne 0. L'option 2 peut être négative si la base est inférieure au temps d'exécution de base enregistré, y compris en l'absence de Player et base=0. Ce n'est pas bool.

<a name="uo-skillval-comportement"></a>
### Comportement

- Avant de choisir la variante, SkillBaseVal est pris et, si la compétence est lue pour la première fois, la ligne de base est enregistrée. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.
- Une variante incorrecte affiche un message et donne 0, mais la ligne de base a peut-être déjà été créée. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées par des lunettes double et ont une échelle différente.

<a name="uo-skillval-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-skillval-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.SkillVal("Mining");
UO.Print("SkillVal: " + Convert.ToString(result));
```

<a name="uo-skillval-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la valeur héritée d'une compétence ou son mode/croissance.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

<a name="uo-skillval-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Avant de choisir la variante, SkillBaseVal est pris et, si la compétence est lue pour la première fois, la ligne de base est enregistrée. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

<a name="uo-skillval-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Une variante incorrecte affiche un message et donne 0, mais la ligne de base a peut-être déjà été créée. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées par des lunettes double et ont une échelle différente.

<a name="uo-skillval-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-skillval-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-skillval-uoskillvalskillname--uoskillvalstring"></a>
#### `UO.SkillVal(skillName)` — `UO.SkillVal(String)`

**Paramètres:** `skillName` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](FR-Runtime-Helpers-C#helper-cd2c5ac597adcd0a).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](FR-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(skillName, 0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```

<a name="uo-skillval-uoskillvalskill-variant--uoskillvalanyany"></a>
#### `UO.SkillVal(skill, variant)` — `UO.SkillVal(Any,Any)`

**Paramètres:** `skill` (Any), `variant` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`](FR-Runtime-Helpers-6#helper-6aed10a9d1f6aee8).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](FR-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snoop"></a>
## UO.Snoop

[Українська](UO-Topic-skills#uo-snoop) · [Русский](RU-UO-Topic-skills#uo-snoop) · [English](EN-UO-Topic-skills#uo-snoop) · [Deutsch](DE-UO-Topic-skills#uo-snoop) · [Français](FR-UO-Topic-skills#uo-snoop) · [Italiano](IT-UO-Topic-skills#uo-snoop) · [Español](ES-UO-Topic-skills#uo-snoop) · [繁體中文](ZH-TW-UO-Topic-skills#uo-snoop) · [日本語](JA-UO-Topic-skills#uo-snoop) · [한국어](KO-UO-Topic-skills#uo-snoop)

<a name="uo-snoop-signatures-c"></a>
### Signatures C#

```csharp
void UO.Snoop();
void UO.Snoop(object? container);
```

Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.

<a name="uo-snoop-paramètres"></a>
### Paramètres

- `container` - Facultatif serial/alias. La valeur par défaut est bridge.LastTarget. La commande ne vérifie pas IsContainer ni l'affiliation.

<a name="uo-snoop-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-snoop-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). Il s'agit d'une requête de double-clic classique et non d'un algorithme client distinct pour la compétence Snooping.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="uo-snoop-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-snoop-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Snoop");
UO.Snoop();
```

<a name="uo-snoop-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.

```csharp
UO.Snoop();
```

<a name="uo-snoop-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). Il s'agit d'une requête de double-clic classique et non d'un algorithme client distinct pour la compétence Snooping.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-snoop-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snoop-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-snoop-uosnoop--uosnoop"></a>
#### `UO.Snoop()` — `UO.Snoop()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a name="uo-snoop-uosnoopcontainer--uosnoopany"></a>
#### `UO.Snoop(container)` — `UO.Snoop(Any)`

**Paramètres:** `container` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stealthcnt"></a>
## UO.StealthCnt

[Українська](UO-Topic-skills#uo-stealthcnt) · [Русский](RU-UO-Topic-skills#uo-stealthcnt) · [English](EN-UO-Topic-skills#uo-stealthcnt) · [Deutsch](DE-UO-Topic-skills#uo-stealthcnt) · [Français](FR-UO-Topic-skills#uo-stealthcnt) · [Italiano](IT-UO-Topic-skills#uo-stealthcnt) · [Español](ES-UO-Topic-skills#uo-stealthcnt) · [繁體中文](ZH-TW-UO-Topic-skills#uo-stealthcnt) · [日本語](JA-UO-Topic-skills#uo-stealthcnt) · [한국어](KO-UO-Topic-skills#uo-stealthcnt)

<a name="uo-stealthcnt-signatures-c"></a>
### Signatures C#

```csharp
int UO.StealthCnt();
```

Lit le compteur de décalage de furtivité local du personnage.

<a name="uo-stealthcnt-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-stealthcnt-valeur-de-retour"></a>
### Valeur de retour

int est la somme accumulée max(abs(deltaX),abs(deltaY)) entre les appels à IsHidden. Il ne s'agit pas d'un nombre garanti d'étapes furtives du serveur ni de la limite restante.

<a name="uo-stealthcnt-comportement"></a>
### Comportement

- Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1). En mode furtif, compare avec les X/Y enregistrés précédemment, ajoute le décalage et met à jour les coordonnées.
- Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n’augmente pas le compteur.

<a name="uo-stealthcnt-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-stealthcnt-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.StealthCnt();
UO.Print("StealthCnt: " + Convert.ToString(result));
```

<a name="uo-stealthcnt-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le compteur de décalage de furtivité local du personnage.

```csharp
UO.Print(UO.StealthCnt());
```

<a name="uo-stealthcnt-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1). En mode furtif, compare avec les X/Y enregistrés précédemment, ajoute le décalage et met à jour les coordonnées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

<a name="uo-stealthcnt-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n’augmente pas le compteur.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stealthcnt-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-stealthcnt-uostealthcnt--uostealthcnt"></a>
#### `UO.StealthCnt()` — `UO.StealthCnt()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.StealthCnt`](FR-Runtime-Helpers-2#helper-23e4362d84b102fd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](FR-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksskill"></a>
## UO.TicksSkill

[Українська](UO-Topic-skills#uo-ticksskill) · [Русский](RU-UO-Topic-skills#uo-ticksskill) · [English](EN-UO-Topic-skills#uo-ticksskill) · [Deutsch](DE-UO-Topic-skills#uo-ticksskill) · [Français](FR-UO-Topic-skills#uo-ticksskill) · [Italiano](IT-UO-Topic-skills#uo-ticksskill) · [Español](ES-UO-Topic-skills#uo-ticksskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-ticksskill) · [日本語](JA-UO-Topic-skills#uo-ticksskill) · [한국어](KO-UO-Topic-skills#uo-ticksskill)

<a name="uo-ticksskill-signatures-c"></a>
### Signatures C#

```csharp
int UO.TicksSkill();
```

Lit la marque enregistrée TicksSkill.

<a name="uo-ticksskill-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-ticksskill-valeur-de-retour"></a>
### Valeur de retour

int — marque UO.Timer en dixièmes de seconde à partir du début de l'exécution. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

<a name="uo-ticksskill-comportement"></a>
### Comportement

- Renvoie le champ ticksSkill. Il est mis à jour par le UseSkill/UseSkillAtTarget accepté avec succès ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

<a name="uo-ticksskill-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-ticksskill-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.TicksSkill();
UO.Print("TicksSkill: " + Convert.ToString(result));
```

<a name="uo-ticksskill-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la marque enregistrée TicksSkill.

```csharp
var stamp = UO.TicksSkill();
UO.Print(stamp);
```

<a name="uo-ticksskill-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Renvoie le champ ticksSkill. Il est mis à jour par le UseSkill/UseSkillAtTarget accepté avec succès ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksSkill();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksskill-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

<a name="uo-ticksskill-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        var before = UO.TicksSkill();
        UO.Wait(250);
        var after = UO.TicksSkill();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksskill-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-ticksskill-uoticksskill--uoticksskill"></a>
#### `UO.TicksSkill()` — `UO.TicksSkill()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksSkill`](FR-Runtime-Helpers-8#helper-8413268c9ac41c6f).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-track"></a>
## UO.Track

[Українська](UO-Topic-skills#uo-track) · [Русский](RU-UO-Topic-skills#uo-track) · [English](EN-UO-Topic-skills#uo-track) · [Deutsch](DE-UO-Topic-skills#uo-track) · [Français](FR-UO-Topic-skills#uo-track) · [Italiano](IT-UO-Topic-skills#uo-track) · [Español](ES-UO-Topic-skills#uo-track) · [繁體中文](ZH-TW-UO-Topic-skills#uo-track) · [日本語](JA-UO-Topic-skills#uo-track) · [한국어](KO-UO-Topic-skills#uo-track)

<a name="uo-track-signatures-c"></a>
### Signatures C#

```csharp
void UO.Track();
void UO.Track(object? flag);
void UO.Track(object? flagRaw, object? x, object? y);
```

Crée ou supprime une flèche locale vers les coordonnées. Aide à marquer le lieu de retour. Ne déclenche pas la compétence Pistage, ne recherche pas de créatures et ne déplace pas le personnage.

<a name="uo-track-paramètres"></a>
### Paramètres

- `flag` — 0 — supprime la flèche locale ; tout autre tout - spectacle. UO.Track() et UO.Track(1) le placent dans le X/Y actuel du personnage. UO.Track(1, x, y) le place au point indiqué ; UO.Track(0, x, y) ignore les coordonnées. La forme à deux paramètres n'est pas incluse dans le API enregistré.
- `flagRaw` — 0 — supprime la flèche locale ; tout autre tout - spectacle. UO.Track() et UO.Track(1) le placent dans le X/Y actuel du personnage. UO.Track(1, x, y) le place au point indiqué ; UO.Track(0, x, y) ignore les coordonnées. La forme à deux paramètres n'est pas incluse dans le API enregistré.
- `x` — Coordonnées des cellules sur la carte actuelle, pas les pixels de la fenêtre. Le Z et le numéro de carte ne sont pas acceptés. Sélectionnez un point existant sur votre carte ; l'équipe ne vérifie pas le terrain, ne trace pas d'itinéraire ou ne suit pas une cible en mouvement.
- `y` — Coordonnées des cellules sur la carte actuelle, pas les pixels de la fenêtre. Le Z et le numéro de carte ne sont pas acceptés. Sélectionnez un point existant sur votre carte ; l'équipe ne vérifie pas le terrain, ne trace pas d'itinéraire ou ne suit pas une cible en mouvement.

<a name="uo-track-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur ; la commande ne renvoie pas de succès de déplacement ou bool. Seul le jeton local est modifié.

<a name="uo-track-comportement"></a>
### Comportement

- Les flèches du serveur et locales sont stockées séparément. Track(0) ne supprime pas la flèche du serveur. Sans graphique, le marqueur est enregistré et apparaît à l'ouverture de la fenêtre. La fermeture de la fenêtre de jeu ne supprime pas les marqueurs ; rompre la connexion les efface. Le serveur peut déplacer ou supprimer sa flèche. Les coordonnées ne prouvent pas que l'objectif est réalisable.
- Coordonnées des cellules sur la carte actuelle, pas les pixels de la fenêtre. Le Z et le numéro de carte ne sont pas acceptés. Sélectionnez un point existant sur votre carte ; l'équipe ne vérifie pas le terrain, ne trace pas d'itinéraire ou ne suit pas une cible en mouvement.
- 0 — supprime la flèche locale ; tout autre tout - spectacle. UO.Track() et UO.Track(1) le placent dans le X/Y actuel du personnage. UO.Track(1, x, y) le place au point indiqué ; UO.Track(0, x, y) ignore les coordonnées. La forme à deux paramètres n'est pas incluse dans le API enregistré.

<a name="uo-track-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-track-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="uo-track-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- UO.Track() mémorise le point actuel : après avoir quitté, la flèche pointe vers l'arrière. Le point n'est pas mis à jour automatiquement suivant le caractère.

```csharp
UO.Track();
```

<a name="uo-track-2-condition-de-jeu---fonction-scénario"></a>
#### 2. Condition de jeu - fonction scénario

**Paramètres et déroulement de l’exécution :**

- Affiche une flèche locale vers 1450,1690 sur la carte actuelle. Si vous êtes déjà dans un carré, Track(0) le supprime. Remplacez vos coordonnées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-track-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La fonction MarkIfDistant utilise les mêmes X/Y et distance : si la cible est plus loin que deux cellules, elle met une flèche, sinon elle la supprime. La fonction entière est présentée ci-dessous ; il n’y a aucun mouvement ni attente de réussite ici.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-track-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-track-uotrack--uotrack"></a>
#### `UO.Track()` — `UO.Track()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](FR-Runtime-Helpers-C#helper-cfd336780e1cc50d).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](FR-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](FR-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](FR-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a name="uo-track-uotrackflag--uotrackany"></a>
#### `UO.Track(flag)` — `UO.Track(Any)`

**Paramètres:** `flag` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](FR-Runtime-Helpers-6#helper-6cbc3862ce739a06).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](FR-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](FR-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](FR-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a name="uo-track-uotrackflagraw-x-y--uotrackanyanyany"></a>
#### `UO.Track(flagRaw, x, y)` — `UO.Track(Any,Any,Any)`

**Paramètres:** `flagRaw` (Any), `x` (Any), `y` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](FR-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](FR-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useskill"></a>
## UO.UseSkill

[Українська](UO-Topic-skills#uo-useskill) · [Русский](RU-UO-Topic-skills#uo-useskill) · [English](EN-UO-Topic-skills#uo-useskill) · [Deutsch](DE-UO-Topic-skills#uo-useskill) · [Français](FR-UO-Topic-skills#uo-useskill) · [Italiano](IT-UO-Topic-skills#uo-useskill) · [Español](ES-UO-Topic-skills#uo-useskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-useskill) · [日本語](JA-UO-Topic-skills#uo-useskill) · [한국어](KO-UO-Topic-skills#uo-useskill)

<a name="uo-useskill-signatures-c"></a>
### Signatures C#

```csharp
int UO.UseSkill(object? skillName);
```

Demande au serveur d'utiliser la compétence par son nom. Exactement un paramètre : skillName. UO.UseSkill("Hiding") essaie de cacher son propre personnage. Si la compétence a besoin d'une cible, sélectionnez-la avec le viseur du jeu ou à l'avance avec une commande séparée WaitTargetObject.

<a name="uo-useskill-paramètres"></a>
### Paramètres

- `skillName` - Chaîne obligatoire - le nom anglais exact de la compétence, tel que "Masquage", "Anatomie" ou "Méditation". Le cas n’est pas important ; les espaces et les traits de soulignement ne sont pas automatiquement corrigés. Le numéro de compétence, serial, self, la distance, la notoriété, maxZ et l'attente ne sont pas transférés ici. [Tous les noms](FR-Skill-Catalog).

<a name="uo-useskill-valeur-de-retour"></a>
### Valeur de retour

int : 1/true—le client a accepté la demande ; 0/false - nom inconnu ou échec local. Il ne s’agit pas d’une réussite de compétence, d’une croissance de compétence ou d’un signe de furtivité. Pour la furtivité, lisez Hidden(). Vous pouvez écrire if UO.UseSkill("Hiding") { ... } ou comparer avec 1/true. Un argument manquant ou supplémentaire est une erreur d'appel.

<a name="uo-useskill-comportement"></a>
### Comportement

- Forme unique : UO.UseSkill(skillName). Il n'y a pas de deuxième paramètre ou de paramètres ultérieurs. La recherche, la cible et l'attente sont effectuées par d'autres commandes.
- La dissimulation et la méditation ne nécessitent pas la sélection d’un autre objet. Ne leur préparez pas WaitTargetObject : la rafale restante peut répondre à la vue du prochain étranger.
- L'anatomie utilise une lunette. Appelez UseSkill("Anatomy") et sélectionnez le personnage avec la souris. Pour répondre automatiquement, exécutez d'abord WaitTargetObject, puis UseSkill : de cette façon vous ne manquerez pas la réponse rapide du serveur.
- UseSkill ne crée ni n'efface la file d'attente cible. Si vous avez préparé une réponse, effacez-la CancelWaitTarget en cas d'échec/d'expiration. N'exécutez pas d'autres scénarios d'observation en même temps.
- L'empoisonnement, la provocation et d'autres compétences en plusieurs étapes nécessitent un traitement séparé de cibles/outils supplémentaires. Un objet présélectionné ne complète aucune compétence.
- Le nom dans le dictionnaire ne garantit pas une utilisation sans outil. L'exploitation minière nécessite un outil ; les sorts sont lancés par Cast. Les règles et le succès sont déterminés par le serveur.
- Une demande acceptée met à jour TicksSkill. L'équipe ne s'attend pas à de la furtivité, à des effets, à une augmentation des compétences ou à une consommation de file d'attente.

<a name="uo-useskill-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-useskill-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="uo-useskill-1-masquer-via-le-masquage---script-direct"></a>
#### 1. Masquer via le masquage - script direct

**Paramètres et déroulement de l’exécution :**

- Se cacher est le seul argument. UO.Wait(1000) donne le temps de répondre ; Hidden lit le flag reçu. Renvoyer 1 depuis UseSkill ne signifie pas que vous vous êtes échappé.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useskill-2-anatomie-avec-une-cible-préparée-séparément---fonction-de-script"></a>
#### 2. Anatomie avec une cible préparée séparément - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'anatomie est le seul paramètre UseSkill ; mobile fait référence à WaitTargetObject. ASC convertit la chaîne hexadécimale GetSerial en un nombre pour la vérification de la plage. 1500 — millisecondes à attendre dans l'exemple. Efface enfin la file d'attente restante ; voir le résultat Anatomie dans le jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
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
```

<a name="uo-useskill-3-méditation-et-observation-du-mana---cours-de-script"></a>
#### 3. Méditation et observation du mana - Cours de script

**Paramètres et déroulement de l’exécution :**

- La méditation est invoquée sans but. avant de stocker le mana précédent, 2000 est la période d'observation. La croissance du mana peut avoir d’autres raisons ; Ce n’est pas une preuve de méditation ni une promesse d’un taux de récupération fixe.

<a name="uo-useskill-compétences"></a>
### Compétences

[Compétences](FR-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useskill-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**Paramètres:** `skillName` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](FR-Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](FR-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
