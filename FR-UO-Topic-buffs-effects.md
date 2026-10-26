[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buffs et effets

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Panneau de vérification des effets et de l'état. Un contrôle de statut négatif ne signifie pas que tous les effets possibles sont absents.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) |
| Poison | [UO.Poisoned](FR-UO-Topic-character-Part-4#uopoisoned) |
| Paralyze | [UO.Paralyzed](FR-UO-Topic-character-Part-4#uoparalyzed) |
| Frozen | [UO.Frozen](FR-UO-Topic-character#uofrozen) |
| Flying | [UO.Flying](FR-UO-Topic-character#uoflying) |
| Résistance | [UO.GetResist](FR-UO-Topic-character-Part-2#uogetresist) · [UO.GetPhysicalResist](FR-UO-Topic-character-Part-2#uogetphysicalresist) · [UO.GetFireResist](FR-UO-Topic-character-Part-2#uogetfireresist) · [UO.GetColdResist](FR-UO-Topic-character#uogetcoldresist) · [UO.GetPoisonResist](FR-UO-Topic-character-Part-2#uogetpoisonresist) · [UO.GetEnergyResist](FR-UO-Topic-character#uogetenergyresist) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Barre de buff

[UO.GetBuffBarInfo](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetBuffBarInfo

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-character-Part-4#uoparalyzed)

```csharp
var state = UO.Paralyzed();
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

## Référence complète des commandes

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Русский](RU-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [English](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Deutsch](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Français](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Italiano](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Español](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [日本語](JA-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [한국어](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

<a name="uo-getbuffbarinfo-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetBuffBarInfo();
```

Renvoie un instantané des icônes de buff du personnage actuel.

<a name="uo-getbuffbarinfo-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getbuffbarinfo-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes de format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 pour Timer=uint.MaxValue ; sinon max(0,Timer-Time.Ticks). Aucun caractère/icône – tableau vide.

<a name="uo-getbuffbarinfo-comportement"></a>
### Comportement

- Les données sont extraites de Player.BuffIcons.Values, sans requête au serveur. La valeur remainingMilliseconds fait référence au temporisateur client et peut être obsolète ; -1 désigne une minuterie indéfinie, pas une erreur. Le texte peut contenir | caractères, il ne devrait donc pas contenir exactement quatre mots simples.

<a name="uo-getbuffbarinfo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getbuffbarinfo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1-afficher-un-instantané-de-la-barre-de-buffs---script-direct"></a>
#### 1. Afficher un instantané de la barre de buffs - script direct

**Paramètres et déroulement de l’exécution :**

- Chaque ligne contient type, graphic, le reste de la minuterie et le texte.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2-nombre-de-buffs-connus---fonction-script"></a>
#### 2. Nombre de buffs connus - fonction script

**Paramètres et déroulement de l’exécution :**

- La taille reflète les icônes client actuelles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3-nouvelle-photo-après-une-pause---cours-de-script"></a>
#### 3. Nouvelle photo après une pause - cours de script

**Paramètres et déroulement de l’exécution :**

- Le nouvel appel relit l'ensemble en cours ; l'ancien tableau reste un instantané.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getbuffbarinfo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](FR-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
