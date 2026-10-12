[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Fenêtres Gump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Lecture des fenêtres du serveur et envoi des réponses : boutons, cases à cocher, boutons radio et champs. La fenêtre ID, le propriétaire serial et l'index de la fenêtre ouverte ne sont pas interchangeables.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| GetGump | [UO.GetGump](FR-UO-Topic-gumps#uo-getgump) |
| GetGumpInfo | [UO.GetGumpInfo](FR-UO-Topic-gumps#uo-getgumpinfo) |
| Gump ID / Serial | [UO.GetGumpID](FR-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](FR-UO-Topic-gumps#uo-getgumpserial) |
| Text Lines | [UO.GetGumpTextLines](FR-UO-Topic-gumps#uo-getgumptextlines) · [UO.GetGumpFullLines](FR-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](FR-UO-Topic-gumps#uo-getgumpshortlines) |
| Buttons | [UO.GetGumpButtonsDescription](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.NumGumpButton](FR-UO-Topic-gumps#uo-numgumpbutton) |
| CheckBox | [UO.NumGumpCheckBox](FR-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.GumpAutoCheckBox](FR-UO-Topic-gumps#uo-gumpautocheckbox) |
| RadioButton | [UO.NumGumpRadiobutton](FR-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.GumpAutoRadiobutton](FR-UO-Topic-gumps#uo-gumpautoradiobutton) |
| TextEntry | [UO.NumGumpTextEntry](FR-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoTextEntry](FR-UO-Topic-gumps#uo-gumpautotextentry) |
| WaitGump | [UO.WaitGump](FR-UO-Topic-gumps#uo-waitgump) |
| SelectGump | [UO.SelectGump](FR-UO-Topic-gumps#uo-selectgump) |
| SendGumpSelect | [UO.SendGumpSelect](FR-UO-Topic-gumps#uo-sendgumpselect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](FR-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](FR-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](FR-UO-Topic-gumps#uo-cleargumpsignore) |
| Close Gump | [UO.IsGumpCanBeClosed](FR-UO-Topic-gumps#uo-isgumpcanbeclosed) · [UO.CloseClientGump](FR-UO-Topic-gumps#uo-closeclientgump) · [UO.CancelGump](FR-UO-Topic-gumps#uo-cancelgump) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Informations sur Gump

[UO.GetGump](FR-UO-Topic-gumps#uo-getgump) · [UO.GetGumpID](FR-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](FR-UO-Topic-gumps#uo-getgumpserial) · [UO.GetGumpCount](FR-UO-Topic-gumps#uo-getgumpcount) · [UO.GetGumpsCount](FR-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](FR-UO-Topic-gumps#uo-getgumpinfo) · [UO.GetGumpButtonsDescription](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.GetGumpFullLines](FR-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](FR-UO-Topic-gumps#uo-getgumpshortlines) · [UO.GetGumpTextLines](FR-UO-Topic-gumps#uo-getgumptextlines) · [UO.GumpObject](FR-UO-Topic-gumps#uo-gumpobject) · [UO.LastGump](FR-UO-Topic-gumps#uo-lastgump) · [UO.IsGump](FR-UO-Topic-gumps#uo-isgump) · [UO.GumpExists](FR-UO-Topic-gumps#uo-gumpexists) · [UO.IsGumpCanBeClosed](FR-UO-Topic-gumps#uo-isgumpcanbeclosed)

### Réponses

[UO.NumGumpButton](FR-UO-Topic-gumps#uo-numgumpbutton) · [UO.NumGumpCheckBox](FR-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.NumGumpRadiobutton](FR-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.NumGumpTextEntry](FR-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoCheckBox](FR-UO-Topic-gumps#uo-gumpautocheckbox) · [UO.GumpAutoRadiobutton](FR-UO-Topic-gumps#uo-gumpautoradiobutton) · [UO.GumpAutoTextEntry](FR-UO-Topic-gumps#uo-gumpautotextentry) · [UO.WaitGump](FR-UO-Topic-gumps#uo-waitgump) · [UO.WaitGumpCheck](FR-UO-Topic-gumps#uo-waitgumpcheck) · [UO.WaitGumpEntry](FR-UO-Topic-gumps#uo-waitgumpentry) · [UO.SelectGump](FR-UO-Topic-gumps#uo-selectgump) · [UO.SendGumpSelect](FR-UO-Topic-gumps#uo-sendgumpselect) · [UO.SetGump](FR-UO-Topic-gumps#uo-setgump)

### Ignore / Fermer

[UO.AddGumpIgnoreByID](FR-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](FR-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](FR-UO-Topic-gumps#uo-cleargumpsignore) · [UO.CancelGump](FR-UO-Topic-gumps#uo-cancelgump) · [UO.CloseClientGump](FR-UO-Topic-gumps#uo-closeclientgump)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetGumpInfo

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-gumps#uo-getgumpinfo)

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitGump

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-gumps#uo-waitgump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

## Référence complète des commandes

---

<a name="uo-addgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[Українська](UO-Topic-gumps#uo-addgumpignorebyid) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyid) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyid) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyid) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyid) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyid) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyid) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyid) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyid)

<a name="uo-addgumpignorebyid-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddGumpIgnoreByID(object? id);
```

Ajoute le Gump numérique ID à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyid-paramètres"></a>
### Paramètres

- `id` est un Gump numérique ID qui renvoie `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyid-valeur-de-retour"></a>
### Valeur de retour

`void`. L'ajout de ID ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

<a name="uo-addgumpignorebyid-comportement"></a>
### Comportement

<a name="uo-addgumpignorebyid-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addgumpignorebyid-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-1-éliminez-le-gump-avec-id-123-du-résultat-de-uogetgumpinfo---scénario-direct"></a>
#### 1. Éliminez le gump avec ID 123 du résultat de UO.GetGumpInfo. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Éliminez le gump avec ID 123 du résultat de UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-2-stockez-id-dans-une-variable-avant-de-lever-lexception---fonction-de-script"></a>
#### 2. Stockez ID dans une variable avant de lever l'exception. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Stockez ID dans une variable avant de lever l'exception.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="uo-addgumpignorebyid-3-ajoutez-du-id--chaque-exception-affecte-getgumpinfo---cours-de-script"></a>
#### 3. Ajoutez du ID ; chaque exception affecte GetGumpInfo. - cours de script

**Paramètres et déroulement de l’exécution :**

- Ajoutez du ID ; chaque exception affecte GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addgumpignorebyid-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-addgumpignorebyid-uoaddgumpignorebyidid--uoaddgumpignorebyidany"></a>
#### `UO.AddGumpIgnoreByID(id)` — `UO.AddGumpIgnoreByID(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-2a3188f0d83c8372).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[Українська](UO-Topic-gumps#uo-addgumpignorebyserial) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyserial) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyserial) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyserial) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyserial) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyserial) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyserial) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyserial) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyserial)

<a name="uo-addgumpignorebyserial-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddGumpIgnoreBySerial(object? serial);
```

Ajoute serial gump à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyserial-paramètres"></a>
### Paramètres

- `serial` est un Gump numérique serial qui renvoie `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyserial-valeur-de-retour"></a>
### Valeur de retour

`void`. L'ajout de serial ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

<a name="uo-addgumpignorebyserial-comportement"></a>
### Comportement

<a name="uo-addgumpignorebyserial-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addgumpignorebyserial-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-1-éliminez-le-gump-avec-serial-1073741824-du-résultat-uogetgumpinfo---scénario-direct"></a>
#### 1. Éliminez le gump avec serial 1073741824 du résultat UO.GetGumpInfo. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Éliminez le gump avec serial 1073741824 du résultat UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-2-passez-serial-de-la-variable---fonction-de-script"></a>
#### 2. Passez serial de la variable. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passez serial de la variable.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="uo-addgumpignorebyserial-3-éliminez-deux-gumps-serial-de-la-sortie-de-getgumpinfo---cours-de-script"></a>
#### 3. Éliminez deux gumps serial de la sortie de GetGumpInfo. - cours de script

**Paramètres et déroulement de l’exécution :**

- Éliminez deux gumps serial de la sortie de GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addgumpignorebyserial-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-addgumpignorebyserial-uoaddgumpignorebyserialserial--uoaddgumpignorebyserialany"></a>
#### `UO.AddGumpIgnoreBySerial(serial)` — `UO.AddGumpIgnoreBySerial(Any)`

**Paramètres:** `serial` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7f1675c567b2c112).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelgump"></a>
## UO.CancelGump

[Українська](UO-Topic-gumps#uo-cancelgump) · [Русский](RU-UO-Topic-gumps#uo-cancelgump) · [English](EN-UO-Topic-gumps#uo-cancelgump) · [Deutsch](DE-UO-Topic-gumps#uo-cancelgump) · [Français](FR-UO-Topic-gumps#uo-cancelgump) · [Italiano](IT-UO-Topic-gumps#uo-cancelgump) · [Español](ES-UO-Topic-gumps#uo-cancelgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cancelgump) · [日本語](JA-UO-Topic-gumps#uo-cancelgump) · [한국어](KO-UO-Topic-gumps#uo-cancelgump)

<a name="uo-cancelgump-signatures-c"></a>
### Signatures C#

```csharp
void UO.CancelGump();
void UO.CancelGump(object? gumpId);
```

Ferme le serveur Gump sélectionné via un résolveur compatible CloseSimpleGump.

<a name="uo-cancelgump-paramètres"></a>
### Paramètres

- `gumpId` - Facultatif int/valeur numérique. Le résolveur recherche d'abord un serveur/local correspondant serial, puis l'index gump du serveur. Sans argument, -1 est passé et le dernier gump est sélectionné.

<a name="uo-cancelgump-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-cancelgump-comportement"></a>
### Comportement

- Un argument nommé gumpId ne garantit pas de rechercher uniquement ID. CloseGumpUnsafe pour le serveur Gump envoie le bouton 0, puis supprime la fenêtre locale. Si Gump n'est pas trouvé, il n'y a aucune action. Ce n'est pas CancelMenu, et cela n'efface pas non plus le WaitGump en attente.

<a name="uo-cancelgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-cancelgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CancelGump");
UO.CancelGump();
```

<a name="uo-cancelgump-1-fermer-le-dernier-gump---script-direct"></a>
#### 1. Fermer le dernier Gump - script direct

**Paramètres et déroulement de l’exécution :**

- Le formulaire sans argument sélectionne le dernier Gump de serveur disponible.

```csharp
UO.CancelGump();
```

<a name="uo-cancelgump-2-fermez-gump-par-id-connu---fonction-de-script"></a>
#### 2. Fermez Gump par ID connu - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le ID réel du premier gum est utilisé ; la liste peut changer entre les appels.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cancelgump-3-dernier-index-explicite---classe-de-script"></a>
#### 3. Dernier index explicite - classe de script

**Paramètres et déroulement de l’exécution :**

- La valeur -1 sélectionne explicitement le dernier gump dans le résolveur.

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
        UO.CancelGump(-1);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-cancelgump-uocancelgump--uocancelgump"></a>
#### `UO.CancelGump()` — `UO.CancelGump()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-9#helper-90d06d1767bfe638).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](FR-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<a name="uo-cancelgump-uocancelgumpgumpid--uocancelgumpany"></a>
#### `UO.CancelGump(gumpId)` — `UO.CancelGump(Any)`

**Paramètres:** `gumpId` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-9#helper-90d06d1767bfe638).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](FR-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Українська](UO-Topic-gumps#uo-cleargumpsignore) · [Русский](RU-UO-Topic-gumps#uo-cleargumpsignore) · [English](EN-UO-Topic-gumps#uo-cleargumpsignore) · [Deutsch](DE-UO-Topic-gumps#uo-cleargumpsignore) · [Français](FR-UO-Topic-gumps#uo-cleargumpsignore) · [Italiano](IT-UO-Topic-gumps#uo-cleargumpsignore) · [Español](ES-UO-Topic-gumps#uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cleargumpsignore) · [日本語](JA-UO-Topic-gumps#uo-cleargumpsignore) · [한국어](KO-UO-Topic-gumps#uo-cleargumpsignore)

<a name="uo-cleargumpsignore-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearGumpsIgnore();
```

Efface les deux ensembles de runtime gump ID et gump serial ignorés.

<a name="uo-cleargumpsignore-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-cleargumpsignore-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-cleargumpsignore-comportement"></a>
### Comportement

- Ne ferme pas les fenêtres. Une fois effacé, GetGumpInfo peut à nouveau renvoyer un instantané du gump précédemment ignoré.

<a name="uo-cleargumpsignore-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-cleargumpsignore-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Efface les deux ensembles de runtime gump ID et gump serial ignorés.

```csharp
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Supprimez la règle d'ignorance ajoutée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="uo-cleargumpsignore-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cleargumpsignore-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-cleargumpsignore-uocleargumpsignore--uocleargumpsignore"></a>
#### `UO.ClearGumpsIgnore()` — `UO.ClearGumpsIgnore()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-cf53488cc8e74306).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientgump"></a>
## UO.CloseClientGump

[Українська](UO-Topic-gumps#uo-closeclientgump) · [Русский](RU-UO-Topic-gumps#uo-closeclientgump) · [English](EN-UO-Topic-gumps#uo-closeclientgump) · [Deutsch](DE-UO-Topic-gumps#uo-closeclientgump) · [Français](FR-UO-Topic-gumps#uo-closeclientgump) · [Italiano](IT-UO-Topic-gumps#uo-closeclientgump) · [Español](ES-UO-Topic-gumps#uo-closeclientgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-closeclientgump) · [日本語](JA-UO-Topic-gumps#uo-closeclientgump) · [한국어](KO-UO-Topic-gumps#uo-closeclientgump)

<a name="uo-closeclientgump-signatures-c"></a>
### Signatures C#

```csharp
void UO.CloseClientGump(object? id);
```

Supprime les gumps du serveur local dont le ServerSerial correspond au ID transmis.

<a name="uo-closeclientgump-paramètres"></a>
### Paramètres

- `id` - int/numérique ID gump par rapport à ServerSerial. Ce n'est pas un index de liste, ni un serial local.

<a name="uo-closeclientgump-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-closeclientgump-comportement"></a>
### Comportement

- Parcourt ServerGumpsUnsafe, crée un instantané de toutes les correspondances et appelle Dispose. N'envoie pas le bouton 0 ou le résultat du formulaire au serveur. S'il n'y a pas de correspondance, rien ne change.

<a name="uo-closeclientgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-closeclientgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="uo-closeclientgump-1-fermez-le-premier-gump-par-id---script-direct"></a>
#### 1. Fermez le premier Gump par ID - script direct

**Paramètres et déroulement de l’exécution :**

- GetGumpID fournit le serveur ID ; CloseClientGump supprime les fenêtres locales correspondantes.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientgump-2-id-de-variable---fonction-de-script"></a>
#### 2. ID de variable - fonction de script

**Paramètres et déroulement de l’exécution :**

- Spécifiez ID du serveur Gump souhaité ; aucune correspondance n’est acceptable.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="uo-closeclientgump-3-reclose---classe-de-script"></a>
#### 3. Reclose - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après le premier Dispose, la deuxième fermeture ne trouve généralement plus la fenêtre.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeclientgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-closeclientgump-uocloseclientgumpid--uocloseclientgumpany"></a>
#### `UO.CloseClientGump(id)` — `UO.CloseClientGump(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-85822abf6387f354).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](FR-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgump"></a>
## UO.GetGump

[Українська](UO-Topic-gumps#uo-getgump) · [Русский](RU-UO-Topic-gumps#uo-getgump) · [English](EN-UO-Topic-gumps#uo-getgump) · [Deutsch](DE-UO-Topic-gumps#uo-getgump) · [Français](FR-UO-Topic-gumps#uo-getgump) · [Italiano](IT-UO-Topic-gumps#uo-getgump) · [Español](ES-UO-Topic-gumps#uo-getgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgump) · [日本語](JA-UO-Topic-gumps#uo-getgump) · [한국어](KO-UO-Topic-gumps#uo-getgump)

<a name="uo-getgump-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetGump(object? identifier);
dynamic UO.GetGump(object? gumpId, object? identifier);
dynamic UO.GetGump(object? gumpId, object? identifier, object? key);
```

Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de fenêtre.

<a name="uo-getgump-paramètres"></a>
### Paramètres

- `gumpId` - Premier int facultatif dans les formes (gumpId,identifiant) ​​et (gumpId,identifiant,clé). int ou chaîne numérique : recherche d'abord une correspondance exacte GumpID/serial, puis l'index avec 0. -1 est le gump sélectionné par ce script, et s'il n'y est pas, le dernier de la liste courante. Les autres int négatifs conservent le 32-bit ID. Il s'agit d'un sélecteur, par opposition au strict GumpIndex dans NumGump*.
- `identifier` - string insensible à la casse. Toutes les valeurs et types de résultats pris en charge sont répertoriés dans la section Retours. Le nom inconnu renvoie une chaîne vide.
- `key` - Facultatif int, par défaut - 1. Indexez avec 0 pour bouton/texte/object/commande ; ce n'est pas un contrôle ID. Un index négatif et hors limites entraîne 0 pour le bouton ou une chaîne vide pour les champs de texte. Les autres identifiants n'utilisent pas de clé.

<a name="uo-getgump-valeur-de-retour"></a>
### Valeur de retour

Le type du résultat dépend de l'identifiant. int : bouton – nombre de boutons réguliers ; bouton — ButtonID par clé d'index ; textlen — nombre d'éléments de texte disponibles ; injid — index de la fenêtre actuelle ; répondu — 0 (l'historique des réponses n'est pas stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de contrôles en direct, y compris ceux imbriqués. string : serial et gumpid - chaînes hexadécimales 0xXXXXXXXX ; text — texte de l'élément à la clé d'index ; object — nom du type de contrôle ; command — description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge). S'il n'y a pas de fenêtre, les identifiants numériques donnent 0, les identifiants de chaîne donnent une chaîne vide. injid=0 est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas Array ou Pascal TGumpInfo.

<a name="uo-getgump-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- SelectGump/InfoGump spécifie la fenêtre sélectionnée uniquement dans le runtime actuel. Si la fenêtre sélectionnée est fermée, le dernier élément de la liste actuelle est utilisé, qui n'est pas nécessairement l'élément le plus récent dans le temps.
- textlen/text fait référence aux contrôles de texte disponibles, et non au pool de chaînes d'origine du package serveur. object/command fait référence à l'ensemble de l'arborescence des contrôles en direct. Les index de différentes listes ne peuvent pas être mélangés.
- Chaque appel lit l'état actuel séparément. Pour les serial, GumpID et listes correspondants, utilisez GetGumpInfo.

<a name="uo-getgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgump-1-lire-id-de-la-fenêtre-sélectionnée---script-direct"></a>
#### 1. Lire ID de la fenêtre sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- gumpid et serial renvoient des chaînes déjà formatées en hexadécimal ; aucun Hex supplémentaire n’est nécessaire. Les lignes vides signifient qu'il n'y a pas de fenêtre lors de la lecture.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-getgump-2-énumérer-buttonid---fonction-de-script"></a>
#### 2. Énumérer ButtonID - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Buttonlen — nombre de boutons ; i est l'index de la ligne de 0 à count-1. bouton - ID pour la réponse, pas pour les graphiques ou l'index. Lorsque vous changez de fenêtre, relisez la liste.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgump-3-lire-le-texte-après-sélection---classe-de-script"></a>
#### 3. Lire le texte après sélection - classe de script

**Paramètres et déroulement de l’exécution :**

- 0x12345678 est un exemple de GumpID/serial, remplacez ID par le formulaire souhaité. text with key=0 lit le premier contrôle de texte disponible ; c'est une liste différente du bouton.
- SelectGump signale l'absence de la fenêtre spécifiée, mais ne bloque pas la lecture ultérieure : vérifiez séparément le gumpid renvoyé si nécessaire.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgump-uogetgumpidentifier--uogetgumpstring"></a>
#### `UO.GetGump(identifier)` — `UO.GetGump(String)`

**Paramètres:** `identifier` (String)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](FR-Runtime-Helpers-8#helper-8899db8da108f8f7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

<a name="uo-getgump-uogetgumpgumpid-identifier--uogetgumpintegerstring"></a>
#### `UO.GetGump(gumpId, identifier)` — `UO.GetGump(Integer,String)`

**Paramètres:** `gumpId` (Integer/String), `identifier` (String/Integer)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](FR-Runtime-Helpers-4#helper-40b8dec6b6ee1ad5).
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](FR-Runtime-Helpers-9#helper-99db0597cb789c7d): `GetGump(gumpId, identifier, -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

<a name="uo-getgump-uogetgumpgumpid-identifier--uogetgumpstringinteger"></a>
#### `UO.GetGump(gumpId, identifier)` — `UO.GetGump(String,Integer)`

**Paramètres:** `gumpId` (Integer/String), `identifier` (String/Integer)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](FR-Runtime-Helpers-7#helper-7472c7736b7b8a35).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, key)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

<a name="uo-getgump-uogetgumpgumpid-identifier-key--uogetgumpintegerstringinteger"></a>
#### `UO.GetGump(gumpId, identifier, key)` — `UO.GetGump(Integer,String,Integer)`

**Paramètres:** `gumpId` (Integer), `identifier` (String), `key` (Integer)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](FR-Runtime-Helpers-9#helper-99db0597cb789c7d).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](FR-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](FR-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(gumpId, identifier, key)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier, int key)

            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[Українська](UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Русский](RU-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [English](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Français](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Español](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [日本語](JA-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [한국어](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription)

<a name="uo-getgumpbuttonsdescription-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetGumpButtonsDescription(object? gumpIndex);
```

Renvoie les descriptions des boutons Gump du serveur standard.

<a name="uo-getgumpbuttonsdescription-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpbuttonsdescription-valeur-de-retour"></a>
### Valeur de retour

Array<string> - descriptions des boutons normaux. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

<a name="uo-getgumpbuttonsdescription-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Chaque ligne contient ButtonID, action, toPage et graphiques. Les boutons radio ne sont pas des boutons de réponse ordinaires.
- Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie que le tableau.

<a name="uo-getgumpbuttonsdescription-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpbuttonsdescription-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpbuttonsdescription-1-lire-la-première-ligne---script-direct"></a>
#### 1. Lire la première ligne - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. ArrayLength vérifie la présence d'une ligne avant d'appeler des lignes[0].

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-2-parcourir-toutes-les-lignes-sans-fenêtre-automatique---fonction-de-script"></a>
#### 2. Parcourir toutes les lignes sans fenêtre automatique - fonction de script

**Paramètres et déroulement de l’exécution :**

- SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple imprime toujours les chaînes.
- i est l'index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description correspondante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-3-lire-les-données-de-la-dernière-fenêtre-de-serveur-ouverte---classe-de-script"></a>
#### 3. Lire les données de la dernière fenêtre de serveur ouverte - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nombre est converti en index de la dernière fenêtre. Les données sont lues à partir du serveur Gump chargé ; les fenêtres locales ne sont pas incluses ici.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpbuttonsdescription-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpbuttonsdescription-uogetgumpbuttonsdescriptiongumpindex--uogetgumpbuttonsdescriptionany"></a>
#### `UO.GetGumpButtonsDescription(gumpIndex)` — `UO.GetGumpButtonsDescription(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-efc928b1f1a7bcd8).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](FR-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](FR-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpcount"></a>
## UO.GetGumpCount

[Українська](UO-Topic-gumps#uo-getgumpcount) · [Русский](RU-UO-Topic-gumps#uo-getgumpcount) · [English](EN-UO-Topic-gumps#uo-getgumpcount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpcount) · [Français](FR-UO-Topic-gumps#uo-getgumpcount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpcount) · [Español](ES-UO-Topic-gumps#uo-getgumpcount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpcount) · [日本語](JA-UO-Topic-gumps#uo-getgumpcount) · [한국어](KO-UO-Topic-gumps#uo-getgumpcount)

<a name="uo-getgumpcount-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetGumpCount();
```

Version courte GetGumpsCount : nombre de gumps de serveur actifs.

<a name="uo-getgumpcount-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getgumpcount-valeur-de-retour"></a>
### Valeur de retour

int >= 0 — nombre de fenêtres, pas l'index de la dernière fenêtre. 0 — la liste est vide.

<a name="uo-getgumpcount-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

<a name="uo-getgumpcount-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpcount-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="uo-getgumpcount-1-vérifier-les-fenêtres-du-serveur---script-direct"></a>
#### 1. Vérifier les fenêtres du serveur - script direct

**Paramètres et déroulement de l’exécution :**

- Il s'agit du nombre de Gumps du serveur, pas de l'index de la fenêtre ; Le sac à dos local et la carte ne sont pas inclus ici.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="uo-getgumpcount-2-lire-les-id-de-fenêtre-ouverte---fonction-de-script"></a>
#### 2. Lire les ID de fenêtre ouverte - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Les index partent de zéro. La liste peut changer entre les appels, donc la quantité actuelle est vérifiée avant la lecture.

```csharp
return  RunScenario();
 object? RunScenario()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="uo-getgumpcount-3-attendre-la-fenêtre-chronométrée---classe-de-script"></a>
#### 3. Attendre la fenêtre chronométrée - classe de script

**Paramètres et déroulement de l’exécution :**

- L'attente est limitée par un timeout. La simple présence d’une fenêtre ne prouve pas qu’il s’agisse d’un gâchis nécessaire ; pour sélectionner, cochez-le ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpcount-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpcount-uogetgumpcount--uogetgumpcount"></a>
#### `UO.GetGumpCount()` — `UO.GetGumpCount()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGumpCount`](FR-Runtime-Helpers-A#helper-a606847703f4d62d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](FR-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpfulllines"></a>
## UO.GetGumpFullLines

[Українська](UO-Topic-gumps#uo-getgumpfulllines) · [Русский](RU-UO-Topic-gumps#uo-getgumpfulllines) · [English](EN-UO-Topic-gumps#uo-getgumpfulllines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpfulllines) · [Français](FR-UO-Topic-gumps#uo-getgumpfulllines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpfulllines) · [Español](ES-UO-Topic-gumps#uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpfulllines) · [日本語](JA-UO-Topic-gumps#uo-getgumpfulllines) · [한국어](KO-UO-Topic-gumps#uo-getgumpfulllines)

<a name="uo-getgumpfulllines-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetGumpFullLines(object? gumpIndex);
```

Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur imbriqués.

<a name="uo-getgumpfulllines-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpfulllines-valeur-de-retour"></a>
### Valeur de retour

Array<string> - descriptions de tous les éléments vivants, y compris ceux imbriqués. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

<a name="uo-getgumpfulllines-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Descriptions de l'arborescence de contrôle actuelle : type, page, ID, X/Y, tailles et champs pris en charge. Il ne s'agit pas d'un package de balisage de serveur brut.
- Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie que le tableau.

<a name="uo-getgumpfulllines-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpfulllines-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpfulllines-1-lire-la-première-ligne---script-direct"></a>
#### 1. Lire la première ligne - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. ArrayLength vérifie la présence d'une ligne avant d'appeler des lignes[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-2-parcourir-toutes-les-lignes-sans-fenêtre-automatique---fonction-de-script"></a>
#### 2. Parcourir toutes les lignes sans fenêtre automatique - fonction de script

**Paramètres et déroulement de l’exécution :**

- SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple imprime toujours les chaînes.
- i est l'index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description correspondante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-3-lire-les-données-de-la-dernière-fenêtre-de-serveur-ouverte---classe-de-script"></a>
#### 3. Lire les données de la dernière fenêtre de serveur ouverte - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nombre est converti en index de la dernière fenêtre. Les données sont lues à partir du serveur Gump chargé ; les fenêtres locales ne sont pas incluses ici.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpfulllines-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpfulllines-uogetgumpfulllinesgumpindex--uogetgumpfulllinesany"></a>
#### `UO.GetGumpFullLines(gumpIndex)` — `UO.GetGumpFullLines(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-98563d7c34c76b81).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](FR-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](FR-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpid"></a>
## UO.GetGumpID

[Українська](UO-Topic-gumps#uo-getgumpid) · [Русский](RU-UO-Topic-gumps#uo-getgumpid) · [English](EN-UO-Topic-gumps#uo-getgumpid) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpid) · [Français](FR-UO-Topic-gumps#uo-getgumpid) · [Italiano](IT-UO-Topic-gumps#uo-getgumpid) · [Español](ES-UO-Topic-gumps#uo-getgumpid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpid) · [日本語](JA-UO-Topic-gumps#uo-getgumpid) · [한국어](KO-UO-Topic-gumps#uo-getgumpid)

<a name="uo-getgumpid-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetGumpID(object? gumpIndex);
```

Lit l'ID de type de fenêtre GumpID à partir de l'index Gump du serveur.

<a name="uo-getgumpid-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpid-valeur-de-retour"></a>
### Valeur de retour

int — Identificateur de type de fenêtre 32 bits GumpID. 0 est un index invalide (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus significatif est défini, int est négatif : utilisez Hex(value) pour afficher. Ce n'est pas un type d'un sujet ou un index.

<a name="uo-getgumpid-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Pour une paire serial/GumpID correspondante, utilisez un GetGumpInfo : les champs info[0] et info[1].

<a name="uo-getgumpid-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpid-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="uo-getgumpid-1-afficher-id-en-hexadécimal---script-direct"></a>
#### 1. Afficher ID en hexadécimal - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du int négatif.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-2-limite-de-la-liste-de-contrôle---fonction-de-script"></a>
#### 2. Limite de la liste de contrôle - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Avec une liste immuable, le nombre est après le dernier index, donc manquant=0. Le dernier index valide est count-1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-3-rechercher-une-fenêtre-ouverte-par-id-connu---classe-de-script"></a>
#### 3. Rechercher une fenêtre ouverte par ID connu - classe de script

**Paramètres et déroulement de l’exécution :**

- 0x999 est un exemple de ID ; remplacez-le par le vrai ID de la fenêtre souhaitée. Index, ID et serial propriétaire sont des valeurs différentes.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpid-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpid-uogetgumpidgumpindex--uogetgumpidany"></a>
#### `UO.GetGumpID(gumpIndex)` — `UO.GetGumpID(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-928dbd5956640094).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](FR-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpinfo"></a>
## UO.GetGumpInfo

[Українська](UO-Topic-gumps#uo-getgumpinfo) · [Русский](RU-UO-Topic-gumps#uo-getgumpinfo) · [English](EN-UO-Topic-gumps#uo-getgumpinfo) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpinfo) · [Français](FR-UO-Topic-gumps#uo-getgumpinfo) · [Italiano](IT-UO-Topic-gumps#uo-getgumpinfo) · [Español](ES-UO-Topic-gumps#uo-getgumpinfo) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpinfo) · [日本語](JA-UO-Topic-gumps#uo-getgumpinfo) · [한국어](KO-UO-Topic-gumps#uo-getgumpinfo)

<a name="uo-getgumpinfo-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetGumpInfo(object? gumpIndex);
```

Renvoie un instantané cohérent des identifiants et des éléments d'un seul serveur Gump.

<a name="uo-getgumpinfo-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpinfo-valeur-de-retour"></a>
### Valeur de retour

Tableau - exactement cinq éléments : [0] int serial ; [1] int GumpID ; [2] Tableau<string> de textes non vides ; [3] Tableau<string> descriptions des boutons normaux ; [4] Tableau<string> descriptions de tous les éléments vivants, y compris ceux imbriqués. Un Gump invalide/fermé ou ignoré par ce script produit un tableau vide []. ID avec le bit le plus significatif est représenté par un int négatif. Un tableau de texte vide ne signifie pas en soi qu’il n’y a pas de fenêtre.

<a name="uo-getgumpinfo-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- L'intégralité de l'instantané est copiée dans une seule demande de fil de jeu. Changer/fermer la fenêtre après le retour ne modifie pas le tableau enregistré.
- La description du champ indique le type, la page, ID, X/Y, les dimensions. Les boutons contiennent en outre ButtonID, action, toPage et graphic ; switches - ID, checked, inactive/active. Texts may contain spaces and =; La chaîne ne peut pas être analysée de manière inconditionnelle par des espaces.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial masque le résultat de cette lecture uniquement dans le script courant ; ClearGumpsIgnore supprime ces filtres. GetGumpsCount ne diminue pas.

<a name="uo-getgumpinfo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpinfo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetGumpInfo(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpinfo-1-lisez-les-deux-id---script-direct"></a>
#### 1. Lisez les deux ID - script direct

**Paramètres et déroulement de l’exécution :**

- GumpIndex=0 — le premier morceau de serveur. La vérification de la longueur protège l'accès aux champs de fenêtre manquants.
- info[0] — serial, info[1] — GumpID; les deux appartiennent au même enregistrement.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-2-liste-des-vrais-buttonids---fonction-de-script"></a>
#### 2. Liste des vrais ButtonIDs - fonction de script

**Paramètres et déroulement de l’exécution :**

- info[3] — tableau de descriptions de boutons ; le champ ButtonID dans la ligne spécifie ID pour la réponse. i est juste l'index de ligne, pas le ButtonID.
- Les boutons radio sont des boutons radio et apparaissent dans info[4], pas dans la liste des boutons normaux.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-3-enregistrer-le-texte-jusquà-la-fermeture---classe-de-script"></a>
#### 3. Enregistrer le texte jusqu'à la fermeture - classe de script

**Paramètres et déroulement de l’exécution :**

- info[2] - copie des textes. La fermeture n'est autorisée que pour la fenêtre non inhibée NoClose.
- La fermeture n'efface pas les textes enregistrés ; Un tableau vide de textes est également acceptable pour une fenêtre existante.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpinfo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpinfo-uogetgumpinfogumpindex--uogetgumpinfoany"></a>
#### `UO.GetGumpInfo(gumpIndex)` — `UO.GetGumpInfo(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8eba7024948fb4b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](FR-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](FR-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](FR-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](FR-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](FR-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Text)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumpinfo":

                {

                    int index = Arg(0);

                    GumpSnapshot snapshot;

                    if (bridge is IApiGumpAccess reader)

                        snapshot = reader.ReadGump(index);

                    else

                    {

                        int id = bridge.GetGumpId(index);

                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,

                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));

                    }

                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)

                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),

                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)

                    });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpserial"></a>
## UO.GetGumpSerial

[Українська](UO-Topic-gumps#uo-getgumpserial) · [Русский](RU-UO-Topic-gumps#uo-getgumpserial) · [English](EN-UO-Topic-gumps#uo-getgumpserial) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpserial) · [Français](FR-UO-Topic-gumps#uo-getgumpserial) · [Italiano](IT-UO-Topic-gumps#uo-getgumpserial) · [Español](ES-UO-Topic-gumps#uo-getgumpserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpserial) · [日本語](JA-UO-Topic-gumps#uo-getgumpserial) · [한국어](KO-UO-Topic-gumps#uo-getgumpserial)

<a name="uo-getgumpserial-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetGumpSerial(object? gumpIndex);
```

Lit le propriétaire de l'instance/de la fenêtre serial par index Gump du serveur.

<a name="uo-getgumpserial-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpserial-valeur-de-retour"></a>
### Valeur de retour

int est le 32-bit serial de l'instance/propriétaire de la fenêtre. 0 est un index invalide (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus significatif est défini, int est négatif : utilisez Hex(value) pour afficher. Ce n'est pas le type du sujet et ce n'est pas un index.

<a name="uo-getgumpserial-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Pour une paire serial/GumpID correspondante, utilisez un GetGumpInfo : les champs info[0] et info[1].

<a name="uo-getgumpserial-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpserial-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="uo-getgumpserial-1-afficher-id-en-hexadécimal---script-direct"></a>
#### 1. Afficher ID en hexadécimal - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du int négatif.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-2-limite-de-la-liste-de-contrôle---fonction-de-script"></a>
#### 2. Limite de la liste de contrôle - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Avec une liste immuable, le nombre est après le dernier index, donc manquant=0. Le dernier index valide est count-1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-3-afficher-les-propriétaires-de-toutes-les-fenêtres-de-serveur-chargées---classe-de-script"></a>
#### 3. Afficher les propriétaires de toutes les fenêtres de serveur chargées - classe de script

**Paramètres et déroulement de l’exécution :**

- Serial appartient à la fenêtre du serveur ou à son propriétaire en vertu du contrat de commande. Il ne peut pas être utilisé à la place de l’index Gump.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpserial-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpserial-uogetgumpserialgumpindex--uogetgumpserialany"></a>
#### `UO.GetGumpSerial(gumpIndex)` — `UO.GetGumpSerial(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-28cf92173b32bd1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](FR-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpshortlines"></a>
## UO.GetGumpShortLines

[Українська](UO-Topic-gumps#uo-getgumpshortlines) · [Русский](RU-UO-Topic-gumps#uo-getgumpshortlines) · [English](EN-UO-Topic-gumps#uo-getgumpshortlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpshortlines) · [Français](FR-UO-Topic-gumps#uo-getgumpshortlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpshortlines) · [Español](ES-UO-Topic-gumps#uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpshortlines) · [日本語](JA-UO-Topic-gumps#uo-getgumpshortlines) · [한국어](KO-UO-Topic-gumps#uo-getgumpshortlines)

<a name="uo-getgumpshortlines-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetGumpShortLines(object? gumpIndex);
```

Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.

<a name="uo-getgumpshortlines-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpshortlines-valeur-de-retour"></a>
### Valeur de retour

Array<string> - descriptions des éléments de texte et des boutons. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

<a name="uo-getgumpshortlines-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- La liste restreinte exclut les décorations sans texte et sans type Button ; comprend des boutons radio.
- Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie que le tableau.

<a name="uo-getgumpshortlines-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpshortlines-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpshortlines-1-lire-la-première-ligne---script-direct"></a>
#### 1. Lire la première ligne - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. ArrayLength vérifie la présence d'une ligne avant d'appeler des lignes[0].

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-2-parcourir-toutes-les-lignes-sans-fenêtre-automatique---fonction-de-script"></a>
#### 2. Parcourir toutes les lignes sans fenêtre automatique - fonction de script

**Paramètres et déroulement de l’exécution :**

- SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple imprime toujours les chaînes.
- i est l'index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description correspondante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-3-lire-les-données-de-la-dernière-fenêtre-de-serveur-ouverte---classe-de-script"></a>
#### 3. Lire les données de la dernière fenêtre de serveur ouverte - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nombre est converti en index de la dernière fenêtre. Les données sont lues à partir du serveur Gump chargé ; les fenêtres locales ne sont pas incluses ici.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpshortlines-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpshortlines-uogetgumpshortlinesgumpindex--uogetgumpshortlinesany"></a>
#### `UO.GetGumpShortLines(gumpIndex)` — `UO.GetGumpShortLines(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e6c24ae8d103f910).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](FR-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](FR-Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumptextlines"></a>
## UO.GetGumpTextLines

[Українська](UO-Topic-gumps#uo-getgumptextlines) · [Русский](RU-UO-Topic-gumps#uo-getgumptextlines) · [English](EN-UO-Topic-gumps#uo-getgumptextlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumptextlines) · [Français](FR-UO-Topic-gumps#uo-getgumptextlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumptextlines) · [Español](ES-UO-Topic-gumps#uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumptextlines) · [日本語](JA-UO-Topic-gumps#uo-getgumptextlines) · [한국어](KO-UO-Topic-gumps#uo-getgumptextlines)

<a name="uo-getgumptextlines-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetGumpTextLines(object? gumpIndex);
```

Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des commutateurs Gump du serveur.

<a name="uo-getgumptextlines-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumptextlines-valeur-de-retour"></a>
### Valeur de retour

Array<string> — textes non vides des étiquettes, HTML, champs de saisie et étiquettes de commutateur. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

<a name="uo-getgumptextlines-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Texte uniquement ; ButtonID, les dimensions et la structure ne sont pas inclus. N'imprime rien de plus.
- GetGumpTextLines n'ouvre pas de fenêtre de texte.

<a name="uo-getgumptextlines-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumptextlines-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumptextlines-1-lire-la-première-ligne---script-direct"></a>
#### 1. Lire la première ligne - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. ArrayLength vérifie la présence d'une ligne avant d'appeler des lignes[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-2-parcourir-toutes-les-lignes-sans-fenêtre-automatique---fonction-de-script"></a>
#### 2. Parcourir toutes les lignes sans fenêtre automatique - fonction de script

**Paramètres et déroulement de l’exécution :**

- SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple imprime toujours les chaînes.
- i est l'index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description correspondante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-3-lire-les-données-de-la-dernière-fenêtre-de-serveur-ouverte---classe-de-script"></a>
#### 3. Lire les données de la dernière fenêtre de serveur ouverte - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nombre est converti en index de la dernière fenêtre. Les données sont lues à partir du serveur Gump chargé ; les fenêtres locales ne sont pas incluses ici.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumptextlines-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumptextlines-uogetgumptextlinesgumpindex--uogetgumptextlinesany"></a>
#### `UO.GetGumpTextLines(gumpIndex)` — `UO.GetGumpTextLines(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e929db72c8b3576f).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](FR-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpscount"></a>
## UO.GetGumpsCount

[Українська](UO-Topic-gumps#uo-getgumpscount) · [Русский](RU-UO-Topic-gumps#uo-getgumpscount) · [English](EN-UO-Topic-gumps#uo-getgumpscount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpscount) · [Français](FR-UO-Topic-gumps#uo-getgumpscount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpscount) · [Español](ES-UO-Topic-gumps#uo-getgumpscount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpscount) · [日本語](JA-UO-Topic-gumps#uo-getgumpscount) · [한국어](KO-UO-Topic-gumps#uo-getgumpscount)

<a name="uo-getgumpscount-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetGumpsCount();
```

Renvoie le nombre de Gumps de serveur actifs.

<a name="uo-getgumpscount-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getgumpscount-valeur-de-retour"></a>
### Valeur de retour

int >= 0 — nombre de fenêtres, pas l'index de la dernière fenêtre. 0 — la liste est vide.

<a name="uo-getgumpscount-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

<a name="uo-getgumpscount-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgumpscount-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="uo-getgumpscount-1-rechercher-windows---script-direct"></a>
#### 1. Rechercher Windows - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. count=0 signifie qu'il n'y a aucune fenêtre de serveur dans la liste actuelle.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-2-liste-id---fonction-de-script"></a>
#### 2. Liste ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- i est l'index avec 0. Le ID résultant identifie les types de fenêtres plutôt que les positions dans la liste.
- Si les fenêtres changent au cours de la promenade, la liste doit être relue ; count ne bloque pas l’interface.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-3-lire-le-dernier-élément-de-la-liste---classe-de-script"></a>
#### 3. Lire le dernier élément de la liste - classe de script

**Paramètres et déroulement de l’exécution :**

- count-1 est le dernier index de la liste actuelle, et non une garantie de la fenêtre la plus récente. info est vide si la fenêtre a disparu avant la lecture.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpscount-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getgumpscount-uogetgumpscount--uogetgumpscount"></a>
#### `UO.GetGumpsCount()` — `UO.GetGumpsCount()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3787d50e993604b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](FR-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[Українська](UO-Topic-gumps#uo-gumpautocheckbox) · [Русский](RU-UO-Topic-gumps#uo-gumpautocheckbox) · [English](EN-UO-Topic-gumps#uo-gumpautocheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautocheckbox) · [Français](FR-UO-Topic-gumps#uo-gumpautocheckbox) · [Italiano](IT-UO-Topic-gumps#uo-gumpautocheckbox) · [Español](ES-UO-Topic-gumps#uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautocheckbox) · [日本語](JA-UO-Topic-gumps#uo-gumpautocheckbox) · [한국어](KO-UO-Topic-gumps#uo-gumpautocheckbox)

<a name="uo-gumpautocheckbox-signatures-c"></a>
### Signatures C#

```csharp
void UO.GumpAutoCheckBox(object? checkBoxID, object? value);
```

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.

<a name="uo-gumpautocheckbox-paramètres"></a>
### Paramètres

- `checkBoxID` - int - exact ID de l'élément du type correspondant. Ce n'est pas un index, ni un GumpID, ni une fenêtre serial ; 0 est l'habituel ID, sans substitution du premier élément.
- `value` - int - 1 activer, 0 désactiver. Les valeurs numériques non nulles incluent également : 0/1 sont recommandés. La sélection d'un bouton radio désélectionne les boutons radio voisins de son groupe.

<a name="uo-gumpautocheckbox-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

<a name="uo-gumpautocheckbox-comportement"></a>
### Comportement

- Vérifie d’abord les fenêtres existantes dans l’ordre actuel de l’interface, puis les dispositions de serveur nouvelles ou mises à jour. Se déclenche une fois lors de la première correspondance de type et ID. Pour une fenêtre spécifique, utilisez NumGump* avec un index.
- Tous les champs en attente sont appliqués avant les réponses automatiques des boutons. Répétez le même type et ID dans un script remplace une valeur qui n'a pas encore été exécutée. Limite — 1024 champs client en attente ; le dépassement provoque une erreur de script.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

<a name="uo-gumpautocheckbox-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gumpautocheckbox-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-1-remplissage-immédiat---script-direct"></a>
#### 1. Remplissage immédiat - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier paramètre 33 est un exemple ID de l'élément souhaité ; remplacez-le par le vrai ID de InfoGump. La seconde est la valeur à définir. S'il n'y a aucun élément, l'action reste en attente.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-2-remplir-avant-douvrir---fonction-de-script"></a>
#### 2. Remplir avant d'ouvrir - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 33 est ID de l'élément, 100 est un exemple de ButtonID de confirmation, 0x40001234 est serial de l'objet qui ouvre le formulaire. Remplacez les trois valeurs par les vôtres. Le champ sera rempli avant la réponse, même si la fenêtre arrive plus tard.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautocheckbox-3-remplacement-dune-valeur-en-attente---classe-de-script"></a>
#### 3. Remplacement d'une valeur en attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels utilisent ID 33. Si l'élément n'est pas encore apparu, la dernière valeur s'applique. Si la fenêtre est déjà ouverte, les deux modifications sont effectuées immédiatement dans l'ordre.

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpautocheckbox-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-gumpautocheckbox-uogumpautocheckboxcheckboxid-value--uogumpautocheckboxanyany"></a>
#### `UO.GumpAutoCheckBox(checkBoxID, value)` — `UO.GumpAutoCheckBox(Any,Any)`

**Paramètres:** `checkBoxID` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-28cfda0722e95f0b).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](FR-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[Українська](UO-Topic-gumps#uo-gumpautoradiobutton) · [Русский](RU-UO-Topic-gumps#uo-gumpautoradiobutton) · [English](EN-UO-Topic-gumps#uo-gumpautoradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautoradiobutton) · [Français](FR-UO-Topic-gumps#uo-gumpautoradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-gumpautoradiobutton) · [Español](ES-UO-Topic-gumps#uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautoradiobutton) · [日本語](JA-UO-Topic-gumps#uo-gumpautoradiobutton) · [한국어](KO-UO-Topic-gumps#uo-gumpautoradiobutton)

<a name="uo-gumpautoradiobutton-signatures-c"></a>
### Signatures C#

```csharp
void UO.GumpAutoRadiobutton(object? radiobuttonID, object? value);
```

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.

<a name="uo-gumpautoradiobutton-paramètres"></a>
### Paramètres

- `radiobuttonID` - int - exact ID de l'élément du type correspondant. Ce n'est pas un index, ni un GumpID, ni une fenêtre serial ; 0 est l'habituel ID, sans substitution du premier élément.
- `value` - int - 1 activer, 0 désactiver. Les valeurs numériques non nulles incluent également : 0/1 sont recommandés. La sélection d'un bouton radio désélectionne les boutons radio voisins de son groupe.

<a name="uo-gumpautoradiobutton-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

<a name="uo-gumpautoradiobutton-comportement"></a>
### Comportement

- Vérifie d’abord les fenêtres existantes dans l’ordre actuel de l’interface, puis les dispositions de serveur nouvelles ou mises à jour. Se déclenche une fois lors de la première correspondance de type et ID. Pour une fenêtre spécifique, utilisez NumGump* avec un index.
- Tous les champs en attente sont appliqués avant les réponses automatiques des boutons. Répétez le même type et ID dans un script remplace une valeur qui n'a pas encore été exécutée. Limite — 1024 champs client en attente ; le dépassement provoque une erreur de script.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

<a name="uo-gumpautoradiobutton-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gumpautoradiobutton-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-1-remplissage-immédiat---script-direct"></a>
#### 1. Remplissage immédiat - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier paramètre 33 est un exemple ID de l'élément souhaité ; remplacez-le par le vrai ID de InfoGump. La seconde est la valeur à définir. S'il n'y a aucun élément, l'action reste en attente.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-2-remplir-avant-douvrir---fonction-de-script"></a>
#### 2. Remplir avant d'ouvrir - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 33 est ID de l'élément, 100 est un exemple de ButtonID de confirmation, 0x40001234 est serial de l'objet qui ouvre le formulaire. Remplacez les trois valeurs par les vôtres. Le champ sera rempli avant la réponse, même si la fenêtre arrive plus tard.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautoradiobutton-3-remplacement-dune-valeur-en-attente---classe-de-script"></a>
#### 3. Remplacement d'une valeur en attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels utilisent ID 33. Si l'élément n'est pas encore apparu, la dernière valeur s'applique. Si la fenêtre est déjà ouverte, les deux modifications sont effectuées immédiatement dans l'ordre.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpautoradiobutton-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-gumpautoradiobutton-uogumpautoradiobuttonradiobuttonid-value--uogumpautoradiobuttonanyany"></a>
#### `UO.GumpAutoRadiobutton(radiobuttonID, value)` — `UO.GumpAutoRadiobutton(Any,Any)`

**Paramètres:** `radiobuttonID` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-fd308f0d26dad287).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](FR-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpautotextentry"></a>
## UO.GumpAutoTextEntry

[Українська](UO-Topic-gumps#uo-gumpautotextentry) · [Русский](RU-UO-Topic-gumps#uo-gumpautotextentry) · [English](EN-UO-Topic-gumps#uo-gumpautotextentry) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautotextentry) · [Français](FR-UO-Topic-gumps#uo-gumpautotextentry) · [Italiano](IT-UO-Topic-gumps#uo-gumpautotextentry) · [Español](ES-UO-Topic-gumps#uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautotextentry) · [日本語](JA-UO-Topic-gumps#uo-gumpautotextentry) · [한국어](KO-UO-Topic-gumps#uo-gumpautotextentry)

<a name="uo-gumpautotextentry-signatures-c"></a>
### Signatures C#

```csharp
void UO.GumpAutoTextEntry(object? textEntryID, object? value);
```

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.

<a name="uo-gumpautotextentry-paramètres"></a>
### Paramètres

- `textEntryID` - int - exact ID de l'élément du type correspondant. Ce n'est pas un index, ni un GumpID, ni une fenêtre serial ; 0 est l'habituel ID, sans substitution du premier élément.
- `value` - string - texte du champ, comprenant une ligne vide à effacer. Les restrictions sur la longueur et les caractères autorisés du champ lui-même sont conservées.

<a name="uo-gumpautotextentry-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

<a name="uo-gumpautotextentry-comportement"></a>
### Comportement

- Vérifie d’abord les fenêtres existantes dans l’ordre actuel de l’interface, puis les dispositions de serveur nouvelles ou mises à jour. Se déclenche une fois lors de la première correspondance de type et ID. Pour une fenêtre spécifique, utilisez NumGump* avec un index.
- Tous les champs en attente sont appliqués avant les réponses automatiques des boutons. Répétez le même type et ID dans un script remplace une valeur qui n'a pas encore été exécutée. Limite — 1024 champs client en attente ; le dépassement provoque une erreur de script.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.
- Le texte délimité par un champ peut être raccourci ou rejeté ; l'élément trouvé consomme toujours une action unique. La commande n'envoie pas de réponse de bouton et n'attend pas le serveur. Pour vérifier, utilisez GetGumpInfo/NumGumpTextEntry.

<a name="uo-gumpautotextentry-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gumpautotextentry-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-1-remplissage-immédiat---script-direct"></a>
#### 1. Remplissage immédiat - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier paramètre 33 est un exemple ID de l'élément souhaité ; remplacez-le par le vrai ID de InfoGump. La seconde est la valeur à définir. S'il n'y a aucun élément, l'action reste en attente.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-2-remplir-avant-douvrir---fonction-de-script"></a>
#### 2. Remplir avant d'ouvrir - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 33 est ID de l'élément, 100 est un exemple de ButtonID de confirmation, 0x40001234 est serial de l'objet qui ouvre le formulaire. Remplacez les trois valeurs par les vôtres. Le champ sera rempli avant la réponse, même si la fenêtre arrive plus tard.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautotextentry-3-remplacement-dune-valeur-en-attente---classe-de-script"></a>
#### 3. Remplacement d'une valeur en attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels utilisent ID 33. Si l'élément n'est pas encore apparu, la dernière valeur s'applique. Si la fenêtre est déjà ouverte, les deux modifications sont effectuées immédiatement dans l'ordre.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpautotextentry-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-gumpautotextentry-uogumpautotextentrytextentryid-value--uogumpautotextentryanyany"></a>
#### `UO.GumpAutoTextEntry(textEntryID, value)` — `UO.GumpAutoTextEntry(Any,Any)`

**Paramètres:** `textEntryID` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b811916c34614a7a).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](FR-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpexists"></a>
## UO.GumpExists

[Українська](UO-Topic-gumps#uo-gumpexists) · [Русский](RU-UO-Topic-gumps#uo-gumpexists) · [English](EN-UO-Topic-gumps#uo-gumpexists) · [Deutsch](DE-UO-Topic-gumps#uo-gumpexists) · [Français](FR-UO-Topic-gumps#uo-gumpexists) · [Italiano](IT-UO-Topic-gumps#uo-gumpexists) · [Español](ES-UO-Topic-gumps#uo-gumpexists) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpexists) · [日本語](JA-UO-Topic-gumps#uo-gumpexists) · [한국어](KO-UO-Topic-gumps#uo-gumpexists)

<a name="uo-gumpexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.GumpExists(object? id);
int UO.GumpExists(object? firstId, object? secondId);
```

Vérifie la présence d'un serveur Gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.

<a name="uo-gumpexists-paramètres"></a>
### Paramètres

- `id` — Forme à un argument : numérique serial, GumpID ou index avec 0. -1 ne sélectionne pas ici le dernier gump.
- `firstId` — Forme à deux arguments : numérique 32-bit serial, y compris négatif int avec le bit le plus significatif.
- `secondId` — Forme à deux arguments : GumpID exact de 32 bits. 0 est un nombre exact, pas un caractère générique. Seul -1 revient à la vérification à un argument de firstId comme serial/GumpID/index.

<a name="uo-gumpexists-valeur-de-retour"></a>
### Valeur de retour

int - 1, si la fenêtre correspondante existe maintenant ; 0 sinon. Ne renvoie pas l'index, serial ou le nombre de correspondances.

<a name="uo-gumpexists-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Le contrôle ne sélectionne pas de fenêtre et ne la réserve pas. Le couple ID est vérifié dans son ensemble ; ID avec le bit le plus significatif ne désactive pas le filtre.

<a name="uo-gumpexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gumpexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="uo-gumpexists-1-vérifiez-id-connu---script-direct"></a>
#### 1. Vérifiez ID connu - script direct

**Paramètres et déroulement de l’exécution :**

- 0x87654321 — le GumpID ou serial souhaité. Un argument ne fait pas de distinction entre ces espaces ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="uo-gumpexists-2-vérifier-la-paire-exacte---fonction-de-script"></a>
#### 2. Vérifier la paire exacte - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le premier numéro est serial, le second est GumpID. Les deux sont négatifs dans le int signé, mais la comparaison préserve tous les bits 32.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpexists-3-vérifier-les-identifiants-enregistrés---classe-de-script"></a>
#### 3. Vérifier les identifiants enregistrés - Classe de script

**Paramètres et déroulement de l’exécution :**

- info[0]/info[1] appartiennent à la même image. exist=1 signifie que la paire existe maintenant ; une fenêtre rouverte avec la même paire n'est pas différente de la précédente.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpexists-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-gumpexists-uogumpexistsid--uogumpexistsany"></a>
#### `UO.GumpExists(id)` — `UO.GumpExists(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](FR-Runtime-Helpers-D#helper-d270ddca2ddf12db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](FR-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a name="uo-gumpexists-uogumpexistsfirstid-secondid--uogumpexistsanyany"></a>
#### `UO.GumpExists(firstId, secondId)` — `UO.GumpExists(Any,Any)`

**Paramètres:** `firstId` (Any), `secondId` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](FR-Runtime-Helpers-7#helper-77759895f17add8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](FR-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpobject"></a>
## UO.GumpObject

[Українська](UO-Topic-gumps#uo-gumpobject) · [Русский](RU-UO-Topic-gumps#uo-gumpobject) · [English](EN-UO-Topic-gumps#uo-gumpobject) · [Deutsch](DE-UO-Topic-gumps#uo-gumpobject) · [Français](FR-UO-Topic-gumps#uo-gumpobject) · [Italiano](IT-UO-Topic-gumps#uo-gumpobject) · [Español](ES-UO-Topic-gumps#uo-gumpobject) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpobject) · [日本語](JA-UO-Topic-gumps#uo-gumpobject) · [한국어](KO-UO-Topic-gumps#uo-gumpobject)

<a name="uo-gumpobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.GumpObject(object? gumpId);
```

Sélectionne un serveur Gump existant pour les appels ultérieurs.

<a name="uo-gumpobject-paramètres"></a>
### Paramètres

- `gumpId` - int : correspond d'abord à LocalSerial ou ServerSerial, puis indexe zéro dans la liste de Gumps actuelle. Ce ne sont pas des boutons ID.

<a name="uo-gumpobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-gumpobject-comportement"></a>
### Comportement

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.
- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

<a name="uo-gumpobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gumpobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="uo-gumpobject-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Sélectionne un serveur Gump existant pour les appels ultérieurs.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpobject-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-gumpobject-uogumpobjectgumpid--uogumpobjectany"></a>
#### `UO.GumpObject(gumpId)` — `UO.GumpObject(Any)`

**Paramètres:** `gumpId` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-7#helper-7332653f8ee70df2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](FR-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isgump"></a>
## UO.IsGump

[Українська](UO-Topic-gumps#uo-isgump) · [Русский](RU-UO-Topic-gumps#uo-isgump) · [English](EN-UO-Topic-gumps#uo-isgump) · [Deutsch](DE-UO-Topic-gumps#uo-isgump) · [Français](FR-UO-Topic-gumps#uo-isgump) · [Italiano](IT-UO-Topic-gumps#uo-isgump) · [Español](ES-UO-Topic-gumps#uo-isgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgump) · [日本語](JA-UO-Topic-gumps#uo-isgump) · [한국어](KO-UO-Topic-gumps#uo-isgump)

<a name="uo-isgump-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsGump();
```

Vérifie s'il existe au moins un serveur Gump actif.

<a name="uo-isgump-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-isgump-valeur-de-retour"></a>
### Valeur de retour

int — 1, si la liste n'est pas vide ; 0 si vide. C'est un signe de disponibilité, pas le nombre de fenêtres.

<a name="uo-isgump-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

<a name="uo-isgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="uo-isgump-1-lecture-conditionnelle--script-direct"></a>
#### 1. Lecture conditionnelle – Script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. GetGumpInfo(0) lit le premier élément et peut renvoyer un tableau vide si la fenêtre a déjà été fermée.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgump-2-distinguer-quantité-et-présence---fonction-script"></a>
#### 2. Distinguer quantité et présence - fonction script

**Paramètres et déroulement de l’exécution :**

- Avec trois fenêtres stables présentes=1, count=3.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="uo-isgump-3-attente-limitée---classe-de-script"></a>
#### 3. Attente limitée - Classe de script

**Paramètres et déroulement de l’exécution :**

- N'attendez pas plus d'environ 3000 ms, vérifiez toutes les 50 ms. Le cadeau final montre l'état après l'attente.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-isgump-uoisgump--uoisgump"></a>
#### `UO.IsGump()` — `UO.IsGump()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1cbb65a27becb975).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](FR-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Українська](UO-Topic-gumps#uo-isgumpcanbeclosed) · [Русский](RU-UO-Topic-gumps#uo-isgumpcanbeclosed) · [English](EN-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Français](FR-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Italiano](IT-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Español](ES-UO-Topic-gumps#uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgumpcanbeclosed) · [日本語](JA-UO-Topic-gumps#uo-isgumpcanbeclosed) · [한국어](KO-UO-Topic-gumps#uo-isgumpcanbeclosed)

<a name="uo-isgumpcanbeclosed-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsGumpCanBeClosed(object? gumpIndex);
```

Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.

<a name="uo-isgumpcanbeclosed-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-isgumpcanbeclosed-valeur-de-retour"></a>
### Valeur de retour

int — 1, si la fenêtre existe et CanCloseWithRightClick est activée ; sinon 0. Ceci n’est pas dû à la fermeture ou à la présence d’un bouton Annuler.

<a name="uo-isgumpcanbeclosed-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- NoClose interdit CloseSimpleGump ; la possibilité d'envoyer ButtonID au serveur est une action distincte.

<a name="uo-isgumpcanbeclosed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isgumpcanbeclosed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="uo-isgumpcanbeclosed-1-clôture-conditionnelle---script-direct"></a>
#### 1. Clôture conditionnelle - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. La vérification et la clôture sont des défis différents ; l'indice peut changer entre eux.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-2-afficher-la-désactivation-de-la-fermeture---fonction-de-script"></a>
#### 2. Afficher la désactivation de la fermeture - Fonction de script

**Paramètres et déroulement de l’exécution :**

- closesable=0 sur une fenêtre existante signifie que la fenêtre ne peut pas être fermée, pas l'absence de la fenêtre.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-3-index-non-valide---classe-de-script"></a>
#### 3. Index non valide - classe de script

**Paramètres et déroulement de l’exécution :**

- -1 n'est pas valide pour cette commande d'index et donne 0 ; Ce n'est pas la dernière sélection de fenêtre.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isgumpcanbeclosed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-isgumpcanbeclosed-uoisgumpcanbeclosedgumpindex--uoisgumpcanbeclosedany"></a>
#### `UO.IsGumpCanBeClosed(gumpIndex)` — `UO.IsGumpCanBeClosed(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-0852acc1d32907ac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](FR-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastgump"></a>
## UO.LastGump

[Українська](UO-Topic-gumps#uo-lastgump) · [Русский](RU-UO-Topic-gumps#uo-lastgump) · [English](EN-UO-Topic-gumps#uo-lastgump) · [Deutsch](DE-UO-Topic-gumps#uo-lastgump) · [Français](FR-UO-Topic-gumps#uo-lastgump) · [Italiano](IT-UO-Topic-gumps#uo-lastgump) · [Español](ES-UO-Topic-gumps#uo-lastgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-lastgump) · [日本語](JA-UO-Topic-gumps#uo-lastgump) · [한국어](KO-UO-Topic-gumps#uo-lastgump)

<a name="uo-lastgump-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.LastGump(object? identifier);
dynamic UO.LastGump(object? identifier, object? key);
```

Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou le dernier élément de la liste courante.

<a name="uo-lastgump-paramètres"></a>
### Paramètres

- `identifier` - string insensible à la casse. Toutes les valeurs et types de résultats pris en charge sont répertoriés dans la section Retours. Le nom inconnu renvoie une chaîne vide.
- `key` - Facultatif int, par défaut - 1. Indexez avec 0 pour bouton/texte/object/commande ; ce n'est pas un contrôle ID. Un index négatif et hors limites entraîne 0 pour le bouton ou une chaîne vide pour les champs de texte. Les autres identifiants n'utilisent pas de clé.

<a name="uo-lastgump-valeur-de-retour"></a>
### Valeur de retour

Le type du résultat dépend de l'identifiant. int : bouton – nombre de boutons réguliers ; bouton — ButtonID par clé d'index ; textlen — nombre d'éléments de texte disponibles ; injid — index de la fenêtre actuelle ; répondu — 0 (l'historique des réponses n'est pas stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de contrôles en direct, y compris ceux imbriqués. string : serial et gumpid - chaînes hexadécimales 0xXXXXXXXX ; text — texte de l'élément à la clé d'index ; object — nom du type de contrôle ; command — description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge). S'il n'y a pas de fenêtre, les identifiants numériques donnent 0, les identifiants de chaîne donnent une chaîne vide. injid=0 est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas Array ou Pascal TGumpInfo.

<a name="uo-lastgump-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- SelectGump/InfoGump spécifie la fenêtre sélectionnée uniquement dans le runtime actuel. Si la fenêtre sélectionnée est fermée, le dernier élément de la liste actuelle est utilisé, qui n'est pas nécessairement l'élément le plus récent dans le temps.
- textlen/text fait référence aux contrôles de texte disponibles, et non au pool de chaînes d'origine du package serveur. object/command fait référence à l'ensemble de l'arborescence des contrôles en direct. Les index de différentes listes ne peuvent pas être mélangés.
- Chaque appel lit l'état actuel séparément. Pour les serial, GumpID et listes correspondants, utilisez GetGumpInfo.

<a name="uo-lastgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-lastgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastgump-1-lire-id-de-la-fenêtre-sélectionnée---script-direct"></a>
#### 1. Lire ID de la fenêtre sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- gumpid et serial renvoient des chaînes déjà formatées en hexadécimal ; aucun Hex supplémentaire n’est nécessaire. Les lignes vides signifient qu'il n'y a pas de fenêtre lors de la lecture.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-lastgump-2-énumérer-buttonid---fonction-de-script"></a>
#### 2. Énumérer ButtonID - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Buttonlen — nombre de boutons ; i est l'index de la ligne de 0 à count-1. bouton - ID pour la réponse, pas pour les graphiques ou l'index. Lorsque vous changez de fenêtre, relisez la liste.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastgump-3-lire-le-texte-après-sélection---classe-de-script"></a>
#### 3. Lire le texte après sélection - classe de script

**Paramètres et déroulement de l’exécution :**

- 0x12345678 est un exemple de GumpID/serial, remplacez ID par le formulaire souhaité. text with key=0 lit le premier contrôle de texte disponible ; c'est une liste différente du bouton.
- SelectGump signale l'absence de la fenêtre spécifiée, mais ne bloque pas la lecture ultérieure : vérifiez séparément le gumpid renvoyé si nécessaire.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-lastgump-uolastgumpidentifier--uolastgumpstring"></a>
#### `UO.LastGump(identifier)` — `UO.LastGump(String)`

**Paramètres:** `identifier` (String)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-4#helper-401e20bd202fb9a7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a name="uo-lastgump-uolastgumpidentifier-key--uolastgumpstringinteger"></a>
#### `UO.LastGump(identifier, key)` — `UO.LastGump(String,Integer)`

**Paramètres:** `identifier` (String), `key` (Integer)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-7#helper-7961ca739090ec56).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](FR-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](FR-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumpbutton"></a>
## UO.NumGumpButton

[Українська](UO-Topic-gumps#uo-numgumpbutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpbutton) · [English](EN-UO-Topic-gumps#uo-numgumpbutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpbutton) · [Français](FR-UO-Topic-gumps#uo-numgumpbutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpbutton) · [Español](ES-UO-Topic-gumps#uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpbutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpbutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpbutton)

<a name="uo-numgumpbutton-signatures-c"></a>
### Signatures C#

```csharp
int UO.NumGumpButton(object? gumpIndex, object? value);
```

Active un bouton Gump de serveur existant en fonction de l'index de fenêtre strict et de l'ID de bouton exact.

<a name="uo-numgumpbutton-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `value` - int - ButtonID à partir de la description d'un bouton normal. Pas le numéro de ligne, pas le bouton graphic, pas le GumpID.

<a name="uo-numgumpbutton-valeur-de-retour"></a>
### Valeur de retour

int (bool) - 1, si la fenêtre et le bouton sont trouvés et que l'action locale est effectuée ; 0 s'il n'y a pas de fenêtre/bouton. Changer la page renvoie également 1. Ceci ne constitue pas une confirmation du traitement du serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-numgumpbutton-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Le bouton SwitchPage change de page localement. Le bouton Activer provoque une réponse instinctive ; la fenêtre se ferme généralement. Contrairement à SendGumpSelect, cette commande nécessite un ButtonID existant dans l'arborescence de contrôle.

<a name="uo-numgumpbutton-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-numgumpbutton-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="uo-numgumpbutton-1-appuyez-sur-un-bouton-bien-connu---script-direct"></a>
#### 1. Appuyez sur un bouton bien connu - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est l'index de la fenêtre, 77 est un exemple de ButtonID de l'inspecteur. Votre formulaire a besoin de son vrai ID.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-2-vérifiez-dabord-le-type-de-fenêtre---fonction-de-script"></a>
#### 2. Vérifiez d'abord le type de fenêtre - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 0x12345678 est le GumpID attendu, 100 est le ButtonID. Ces deux nombres appartiennent à des espaces ID différents.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-3-changer-la-case-à-cocher-avant-le-bouton---classe-de-script"></a>
#### 3. Changer la case à cocher avant le bouton - Classe de script

**Paramètres et déroulement de l’exécution :**

- 33 - case à cocher ID, 1 - activer, 100 - bouton ID. L’état de la case à cocher sera inclus dans la réponse uniquement pour le bouton Activer.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumpbutton-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-numgumpbutton-uonumgumpbuttongumpindex-value--uonumgumpbuttonanyany"></a>
#### `UO.NumGumpButton(gumpIndex, value)` — `UO.NumGumpButton(Any,Any)`

**Paramètres:** `gumpIndex` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3eee58472c3d56a3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](FR-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Українська](UO-Topic-gumps#uo-numgumpcheckbox) · [Русский](RU-UO-Topic-gumps#uo-numgumpcheckbox) · [English](EN-UO-Topic-gumps#uo-numgumpcheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpcheckbox) · [Français](FR-UO-Topic-gumps#uo-numgumpcheckbox) · [Italiano](IT-UO-Topic-gumps#uo-numgumpcheckbox) · [Español](ES-UO-Topic-gumps#uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpcheckbox) · [日本語](JA-UO-Topic-gumps#uo-numgumpcheckbox) · [한국어](KO-UO-Topic-gumps#uo-numgumpcheckbox)

<a name="uo-numgumpcheckbox-signatures-c"></a>
### Signatures C#

```csharp
int UO.NumGumpCheckBox(object? gumpIndex, object? cbid, object? value);
```

Définit l'état de l'indicateur dans le serveur Gump par index.

<a name="uo-numgumpcheckbox-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `cbid` - int - l'élément ID exact de la description de Gump. Il ne s'agit pas du numéro de série de l'élément ; le ID manquant n'est pas remplacé par un index.
- `value` - int - 1 activer/sélectionner, 0 désactiver. Les valeurs numériques non nulles, true et cochées sont également reconnues. 0 et 1 sont recommandés.

<a name="uo-numgumpcheckbox-valeur-de-retour"></a>
### Valeur de retour

int (bool) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index est invalide, le type ID/element est manquant, ou si le champ n'a pas pris une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-numgumpcheckbox-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.
- La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

<a name="uo-numgumpcheckbox-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-numgumpcheckbox-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="uo-numgumpcheckbox-1-définissez-la-valeur-et-vérifiez-le-résultat---script-direct"></a>
#### 1. Définissez la valeur et vérifiez le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre ; 33 — exact CBID ; 1 - nouvelle valeur. Remplacez 33 par ID de votre gump.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpcheckbox-2-effacer-la-valeur---fonction-de-script"></a>
#### 2. Effacer la valeur - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 0 efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpcheckbox-3-remplir-avant-de-répondre---classe-de-script"></a>
#### 3. Remplir avant de répondre - Classe de script

**Paramètres et déroulement de l’exécution :**

- 100 - exemple de confirmation ButtonID du serveur ; il doit être remplacé ID de votre fenêtre. 0 à SendGumpSelect(0,100) est l'index de la fenêtre.
- La réponse peut fermer le gump et modifier les index. envoyé désigne un envoi local, résultat d'une opération non confirmée par le serveur.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumpcheckbox-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-numgumpcheckbox-uonumgumpcheckboxgumpindex-cbid-value--uonumgumpcheckboxanyanyany"></a>
#### `UO.NumGumpCheckBox(gumpIndex, cbid, value)` — `UO.NumGumpCheckBox(Any,Any,Any)`

**Paramètres:** `gumpIndex` (Any), `cbid` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7784e001c8ba1ba0).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](FR-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Українська](UO-Topic-gumps#uo-numgumpradiobutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpradiobutton) · [English](EN-UO-Topic-gumps#uo-numgumpradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpradiobutton) · [Français](FR-UO-Topic-gumps#uo-numgumpradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpradiobutton) · [Español](ES-UO-Topic-gumps#uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpradiobutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpradiobutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpradiobutton)

<a name="uo-numgumpradiobutton-signatures-c"></a>
### Signatures C#

```csharp
int UO.NumGumpRadiobutton(object? gumpIndex, object? radiobuttonID, object? value);
```

Définit l'état d'un bouton radio dans un serveur Gump par index.

<a name="uo-numgumpradiobutton-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `radiobuttonID` - int - l'élément ID exact de la description de Gump. Il ne s'agit pas du numéro de série de l'élément ; le ID manquant n'est pas remplacé par un index.
- `value` - int - 1 activer/sélectionner, 0 désactiver. Les valeurs numériques non nulles, true et cochées sont également reconnues. 0 et 1 sont recommandés.

<a name="uo-numgumpradiobutton-valeur-de-retour"></a>
### Valeur de retour

int (bool) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index est invalide, le type ID/element est manquant, ou si le champ n'a pas pris une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-numgumpradiobutton-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.
- La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

<a name="uo-numgumpradiobutton-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-numgumpradiobutton-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="uo-numgumpradiobutton-1-définissez-la-valeur-et-vérifiez-le-résultat---script-direct"></a>
#### 1. Définissez la valeur et vérifiez le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre ; 33 — RadiobuttonID exact ; 1 - nouvelle valeur. Remplacez 33 par ID de votre gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpradiobutton-2-effacer-la-valeur---fonction-de-script"></a>
#### 2. Effacer la valeur - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 0 efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpradiobutton-3-remplir-avant-de-répondre---classe-de-script"></a>
#### 3. Remplir avant de répondre - Classe de script

**Paramètres et déroulement de l’exécution :**

- 100 - exemple de confirmation ButtonID du serveur ; il doit être remplacé ID de votre fenêtre. 0 à SendGumpSelect(0,100) est l'index de la fenêtre.
- La réponse peut fermer le gump et modifier les index. envoyé désigne un envoi local, résultat d'une opération non confirmée par le serveur.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumpradiobutton-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-numgumpradiobutton-uonumgumpradiobuttongumpindex-radiobuttonid-value--uonumgumpradiobuttonanyanyany"></a>
#### `UO.NumGumpRadiobutton(gumpIndex, radiobuttonID, value)` — `UO.NumGumpRadiobutton(Any,Any,Any)`

**Paramètres:** `gumpIndex` (Any), `radiobuttonID` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f7b8d2ff632f4086).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](FR-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumptextentry"></a>
## UO.NumGumpTextEntry

[Українська](UO-Topic-gumps#uo-numgumptextentry) · [Русский](RU-UO-Topic-gumps#uo-numgumptextentry) · [English](EN-UO-Topic-gumps#uo-numgumptextentry) · [Deutsch](DE-UO-Topic-gumps#uo-numgumptextentry) · [Français](FR-UO-Topic-gumps#uo-numgumptextentry) · [Italiano](IT-UO-Topic-gumps#uo-numgumptextentry) · [Español](ES-UO-Topic-gumps#uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumptextentry) · [日本語](JA-UO-Topic-gumps#uo-numgumptextentry) · [한국어](KO-UO-Topic-gumps#uo-numgumptextentry)

<a name="uo-numgumptextentry-signatures-c"></a>
### Signatures C#

```csharp
int UO.NumGumpTextEntry(object? gumpIndex, object? textEntryID, object? value);
```

Définit le texte du champ de saisie dans le serveur Gump par index.

<a name="uo-numgumptextentry-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `textEntryID` - int - l'élément ID exact de la description de Gump. Il ne s'agit pas du numéro de série de l'élément ; le ID manquant n'est pas remplacé par un index.
- `value` - string - nouveau texte. Une chaîne vide efface le champ ; les restrictions de longueur/caractère sur le champ lui-même sont conservées.

<a name="uo-numgumptextentry-valeur-de-retour"></a>
### Valeur de retour

int (bool) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index est invalide, le type ID/element est manquant, ou si le champ n'a pas pris une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-numgumptextentry-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.
- La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

<a name="uo-numgumptextentry-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-numgumptextentry-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="uo-numgumptextentry-1-définissez-la-valeur-et-vérifiez-le-résultat---script-direct"></a>
#### 1. Définissez la valeur et vérifiez le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre ; 33 — exact TextEntryID ; '500' est la nouvelle valeur. Remplacez 33 par ID de votre gump.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumptextentry-2-effacer-la-valeur---fonction-de-script"></a>
#### 2. Effacer la valeur - Fonction de script

**Paramètres et déroulement de l’exécution :**

- '' efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumptextentry-3-remplir-avant-de-répondre---classe-de-script"></a>
#### 3. Remplir avant de répondre - Classe de script

**Paramètres et déroulement de l’exécution :**

- 100 - exemple de confirmation ButtonID du serveur ; il doit être remplacé ID de votre fenêtre. 0 à SendGumpSelect(0,100) est l'index de la fenêtre.
- La réponse peut fermer le gump et modifier les index. envoyé désigne un envoi local, résultat d'une opération non confirmée par le serveur.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumptextentry-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-numgumptextentry-uonumgumptextentrygumpindex-textentryid-value--uonumgumptextentryanyanyany"></a>
#### `UO.NumGumpTextEntry(gumpIndex, textEntryID, value)` — `UO.NumGumpTextEntry(Any,Any,Any)`

**Paramètres:** `gumpIndex` (Any), `textEntryID` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-52edb019b57501d2).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](FR-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-selectgump"></a>
## UO.SelectGump

[Українська](UO-Topic-gumps#uo-selectgump) · [Русский](RU-UO-Topic-gumps#uo-selectgump) · [English](EN-UO-Topic-gumps#uo-selectgump) · [Deutsch](DE-UO-Topic-gumps#uo-selectgump) · [Français](FR-UO-Topic-gumps#uo-selectgump) · [Italiano](IT-UO-Topic-gumps#uo-selectgump) · [Español](ES-UO-Topic-gumps#uo-selectgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-selectgump) · [日本語](JA-UO-Topic-gumps#uo-selectgump) · [한국어](KO-UO-Topic-gumps#uo-selectgump)

<a name="uo-selectgump-signatures-c"></a>
### Signatures C#

```csharp
void UO.SelectGump(object? id);
```

Sélectionne un serveur Gump existant pour les appels ultérieurs.

<a name="uo-selectgump-paramètres"></a>
### Paramètres

- `id` - int : correspond d'abord à LocalSerial ou ServerSerial, puis indexe zéro dans la liste de Gumps actuelle. Ce ne sont pas des boutons ID.

<a name="uo-selectgump-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-selectgump-comportement"></a>
### Comportement

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.
- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

<a name="uo-selectgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-selectgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SelectGump");
UO.SelectGump(0);
```

<a name="uo-selectgump-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Sélectionne un serveur Gump existant pour les appels ultérieurs.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-selectgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-selectgump-uoselectgumpid--uoselectgumpany"></a>
#### `UO.SelectGump(id)` — `UO.SelectGump(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SelectGump`](FR-Runtime-Helpers-0#helper-00f440995d134e92).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](FR-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(NumberConversions.ToInt(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(InjectionValue id) => bridge.SelectGump(NumberConversions.ToInt(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sendgumpselect"></a>
## UO.SendGumpSelect

[Українська](UO-Topic-gumps#uo-sendgumpselect) · [Русский](RU-UO-Topic-gumps#uo-sendgumpselect) · [English](EN-UO-Topic-gumps#uo-sendgumpselect) · [Deutsch](DE-UO-Topic-gumps#uo-sendgumpselect) · [Français](FR-UO-Topic-gumps#uo-sendgumpselect) · [Italiano](IT-UO-Topic-gumps#uo-sendgumpselect) · [Español](ES-UO-Topic-gumps#uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-sendgumpselect) · [日本語](JA-UO-Topic-gumps#uo-sendgumpselect) · [한국어](KO-UO-Topic-gumps#uo-sendgumpselect)

<a name="uo-sendgumpselect-signatures-c"></a>
### Signatures C#

```csharp
int UO.SendGumpSelect(object? triggerId);
int UO.SendGumpSelect(object? gumpIndex, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId, object? timeout);
```

Envoie le ButtonID pour le serveur sélectionné.

<a name="uo-sendgumpselect-paramètres"></a>
### Paramètres

- `triggerId` - int ou chaîne numérique - Server ButtonID. 0 signifie généralement fermer/refuser, mais l'action exacte est déterminée par le serveur. Un ButtonID visible dans l’arborescence n’est pas requis.
- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; vérifiez GetGumpID/GetGumpSerial avant d'agir. Utilisé uniquement sous forme de deux arguments (gumpIndex, triggerId).
- `serial` — Dans les formes d'argument 3/4, le bit numérique 32 serial. 0 ou -1 désactive le filtre serial ; les nombres restants, y compris les nombres négatifs avec le bit le plus significatif, sont comparés exactement.
- `gumpId` — Dans les formulaires d'argument 3/4, le GumpID numérique 32-bit. 0 ou -1 désactive le filtre GumpID. Les chaînes hexadécimales sont autorisées ; les noms AddObject ne sont pas autorisés ici.
- `timeout` — Quatrième argument facultatif, int millisecondes pour attendre une paire ID correspondante. Par défaut, 0 est une tentative immédiate ; le négatif est limité à 0. Revérifiez l'intervalle 20 ms.

<a name="uo-sendgumpselect-valeur-de-retour"></a>
### Valeur de retour

int — 1, si un serveur en direct est trouvé et que la réponse est appelée ; 0 si la fenêtre n'est pas trouvée avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.

<a name="uo-sendgumpselect-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Un argument sélectionne le gump précédemment sélectionné par ce script ; s'il est fermé/non sélectionné - le dernier élément de la liste actuelle. Deux arguments spécifient un index strict. Trois/quatre - une paire de ID avec filtres.
- La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas réponse directe du serveur avec changement de page : le bouton SwitchPage nécessite NumGumpButton.

<a name="uo-sendgumpselect-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-sendgumpselect-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="uo-sendgumpselect-1-répondre-à-la-fenêtre-sélectionnée---script-direct"></a>
#### 1. Répondre à la fenêtre sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- SelectGump sélectionne le type/serial 0x12345678 ou signale l'absence ; 100 - ID du bouton.
- S'il n'y a plus de fenêtre sélectionnée, le formulaire à un argument utilise la dernière fenêtre disponible. Pour une identité stricte, utilisez un formulaire avec deux ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="uo-sendgumpselect-2-répondre-au-premier-élément-de-la-liste---fonction-de-script"></a>
#### 2. Répondre au premier élément de la liste - fonction de script

**Paramètres et déroulement de l’exécution :**

- 0 — index, 100 — ButtonID. Ce n'est pas serial=0 ni GumpID=100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sendgumpselect-3-répondre-spécifiquement-à-la-fenêtre-à-partir-de-linstantané---classe-de-script"></a>
#### 3. Répondre spécifiquement à la fenêtre à partir de l'instantané - classe de script

**Paramètres et déroulement de l’exécution :**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. La modification de l'index ne redirigera pas la réponse vers un autre type/propriétaire.
- Les valeurs Serial/GumpID 0/-1 sont des filtres sans contrainte ; les paires identiques ne distinguent pas les instances rouvertes.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-sendgumpselect-4-attendez-vous-à-un-type-spécifique---script-direct"></a>
#### 4. Attendez-vous à un type spécifique - script direct

**Paramètres et déroulement de l’exécution :**

- 0 désactive le filtre serial ; 0x87654321 — exacte ID avec le bit le plus significatif ; 100 — bouton ; 2000 — attente maximale en ms. Non utilisé comme caractère générique inconditionnel.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendgumpselect-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectinteger"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(Integer)`

**Paramètres:** `triggerId` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](FR-Runtime-Helpers-9#helper-9c12b0ec9806a1ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](FR-Runtime-Helpers-8#helper-8489c61cbb8d66e4): `bridge.SendGumpSelect(triggerId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

<a name="uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectstring"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(String)`

**Paramètres:** `triggerId` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](FR-Runtime-Helpers-E#helper-ec27a642e69c34a0).
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](FR-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a name="uo-sendgumpselect-uosendgumpselectgumpindex-triggerid--uosendgumpselectanyany"></a>
#### `UO.SendGumpSelect(gumpIndex, triggerId)` — `UO.SendGumpSelect(Any,Any)`

**Paramètres:** `gumpIndex` (Any), `triggerId` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](FR-Runtime-Helpers-8#helper-8f96978554de3410).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](FR-Runtime-Helpers-7#helper-7f6262f238ee69ed): `bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpIndex)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

<a name="uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid--uosendgumpselectanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId)` — `UO.SendGumpSelect(Any,Any,Any)`

**Paramètres:** `serial` (Any), `gumpId` (Any), `triggerId` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](FR-Runtime-Helpers-0#helper-0a794b39fdce483e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](FR-Runtime-Helpers-1#helper-1e8f154c5b817182): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

<a name="uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid-timeout--uosendgumpselectanyanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId, timeout)` — `UO.SendGumpSelect(Any,Any,Any,Any)`

**Paramètres:** `serial` (Any), `gumpId` (Any), `triggerId` (Any), `timeout` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](FR-Runtime-Helpers-3#helper-31e45ff9f13dd58b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](FR-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setgump"></a>
## UO.SetGump

[Українська](UO-Topic-gumps#uo-setgump) · [Русский](RU-UO-Topic-gumps#uo-setgump) · [English](EN-UO-Topic-gumps#uo-setgump) · [Deutsch](DE-UO-Topic-gumps#uo-setgump) · [Français](FR-UO-Topic-gumps#uo-setgump) · [Italiano](IT-UO-Topic-gumps#uo-setgump) · [Español](ES-UO-Topic-gumps#uo-setgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-setgump) · [日本語](JA-UO-Topic-gumps#uo-setgump) · [한국어](KO-UO-Topic-gumps#uo-setgump)

<a name="uo-setgump-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetGump(object? identifier, object? key, object? stateValue);
void UO.SetGump(object? gumpId, object? identifier, object? key, object? stateValue);
```

Modifie le champ d'un serveur Gump existant.

<a name="uo-setgump-paramètres"></a>
### Paramètres

- `gumpId` - Forme à quatre arguments uniquement : serial/id ou index Gump nul. Le formulaire à trois utilise -1 - le dernier gum sélectionné.
- `identifier` — Chaîne "checkbox", "radio" ou "textentry", la casse n'est pas importante. Un nom non pris en charge ne modifie pas le champ.
- `key` - int : premier élément LocalSerial/ID, puis index zéro parmi les éléments du type spécifié. Aucun élément - message d'erreur.
- `stateValue` — Pour case à cocher/radio : "coché", "true" insensible à la casse ou non reconnu par zéro int inclut ; l'autre s'éteint. Pour la saisie de texte - tout le texte via ToString.

<a name="uo-setgump-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-setgump-comportement"></a>
### Comportement

- SetGumpValue appelle TrySetGumpValue ; avec 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas de hook en attente d'une nouvelle fenêtre.
- Changer la case à cocher/l'entrée de texte n'envoie pas de réponse au serveur par lui-même. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; Les boutons radio sont traités dans une vue séparée.

<a name="uo-setgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="uo-setgump-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie le champ d'un serveur Gump existant.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- SetGumpValue appelle TrySetGumpValue ; avec 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas de hook en attente d'une nouvelle fenêtre.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Changer la case à cocher/l'entrée de texte n'envoie pas de réponse au serveur par lui-même. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; Les boutons radio sont traités dans une vue séparée.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setgump-uosetgumpidentifier-key-statevalue--uosetgumpanyanyany"></a>
#### `UO.SetGump(identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any)`

**Paramètres:** `identifier` (Any), `key` (Any), `stateValue` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](FR-Runtime-Helpers-F#helper-f593fce9237202cf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a name="uo-setgump-uosetgumpgumpid-identifier-key-statevalue--uosetgumpanyanyanyany"></a>
#### `UO.SetGump(gumpId, identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any,Any)`

**Paramètres:** `gumpId` (Any), `identifier` (Any), `key` (Any), `stateValue` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](FR-Runtime-Helpers-A#helper-ac989b0985111711).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitgump"></a>
## UO.WaitGump

[Українська](UO-Topic-gumps#uo-waitgump) · [Русский](RU-UO-Topic-gumps#uo-waitgump) · [English](EN-UO-Topic-gumps#uo-waitgump) · [Deutsch](DE-UO-Topic-gumps#uo-waitgump) · [Français](FR-UO-Topic-gumps#uo-waitgump) · [Italiano](IT-UO-Topic-gumps#uo-waitgump) · [Español](ES-UO-Topic-gumps#uo-waitgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgump) · [日本語](JA-UO-Topic-gumps#uo-waitgump) · [한국어](KO-UO-Topic-gumps#uo-waitgump)

<a name="uo-waitgump-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitGump(object? value);
void UO.WaitGump(object? trigger1, object? trigger2);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15, object? trigger16);
```

Enregistre une séquence de réponses uniques aux boutons. Le script continue de s'exécuter immédiatement ; l'absence de fenêtre n'entraîne pas de délai de 30-seconde.

<a name="uo-waitgump-paramètres"></a>
### Paramètres

- `value` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger1` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger2` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger3` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger4` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger5` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger6` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger7` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger8` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger9` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger10` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger11` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger12` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger13` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger14` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger15` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.
- `trigger16` — Élément de séquence : int ButtonID, numérique string, chaîne avec |/virgule ou tableau de tels éléments. L'ordre est de gauche à droite. Les limites générales et les règles triggerId s'appliquent. Value est le nom du seul paramètre de la forme object?, qui accepte également un tableau.

<a name="uo-waitgump-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

<a name="uo-waitgump-comportement"></a>
### Comportement

- Recherche un véritable bouton d'activation avec le ButtonID souhaité ; Les boutons permettant de changer de page et de fenêtre sans le bouton requis sont ignorés. Les ID suivants ne contournent pas le premier en attente. Pour une livraison de balisage - pas plus d'une réponse dans une fenêtre. Le balisage mis à jour peut utiliser le même objet window.
- Le prochain WaitGump du même script termine sa séquence en attente. La recherche ne se limite pas à GumpID : utilisez NumGumpButton ou SendGumpSelect pour une sélection précise. ButtonID=0 ne fonctionnera que s'il existe un bouton d'activation existant avec ID 0 ; Ce n’est pas une fermeture universelle.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

<a name="uo-waitgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waitgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

<a name="uo-waitgump-1-une-réponse---script-direct"></a>
#### 1. Une réponse - script direct

**Paramètres et déroulement de l’exécution :**

- 100 — ButtonID de la réponse. WaitGump l'enregistre avant UseObject ; la poursuite de l'exécution ne signifie pas que le serveur a déjà accepté la réponse.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

<a name="uo-waitgump-2-plusieurs-étapes---fonction-de-script"></a>
#### 2. Plusieurs étapes - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 7, 22 et 1 sont les ButtonID des formulaires séquentiels. Ces ID sont vérifiés dans l'ordre. Le nombre d'arguments ne précise pas le délai ; l'appel enregistre toute la séquence.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-waitgump-3-annuler-les-attentes---classe-de-script"></a>
#### 3. Annuler les attentes - Classe de script

**Paramètres et déroulement de l’exécution :**

- La ligne 7|22|1 spécifie la même séquence. TerminateAll efface ensuite toutes les gommes en attente et arrête toutes les procédures ; c'est une action mondiale.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waitgump-uowaitgumpvalue--uowaitgumpany"></a>
#### `UO.WaitGump(value)` — `UO.WaitGump(Any)`

**Paramètres:** `value` (Any/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-867410bb7b937c11).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(arguments)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

<a name="uo-waitgump-uowaitgumpvalue--uowaitgumpinteger"></a>
#### `UO.WaitGump(value)` — `UO.WaitGump(Integer)`

**Paramètres:** `value` (Any/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](FR-Runtime-Helpers-2#helper-2405752653d8f98a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](FR-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```

<a name="uo-waitgump-uowaitgumpvalue--uowaitgumpstring"></a>
#### `UO.WaitGump(value)` — `UO.WaitGump(String)`

**Paramètres:** `value` (Any/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](FR-Runtime-Helpers-D#helper-df4f6aff12c81042).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(chain)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](FR-Runtime-Helpers-2#helper-2405752653d8f98a): `WaitGump(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(string triggerId)

        {

            string text = (triggerId ?? string.Empty).Trim();

            if (text.Contains('|') || text.Contains(','))

            {

                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray();

                CompactWaitGump(chain);

                return;

            }

            WaitGump(NumberConversions.ToInt(triggerId));

        }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2--uowaitgumpanyany"></a>
#### `UO.WaitGump(trigger1, trigger2)` — `UO.WaitGump(Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3--uowaitgumpanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3)` — `UO.WaitGump(Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4--uowaitgumpanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4)` — `UO.WaitGump(Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5--uowaitgumpanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5)` — `UO.WaitGump(Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6--uowaitgumpanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7--uowaitgumpanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8--uowaitgumpanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9--uowaitgumpanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10--uowaitgumpanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11--uowaitgumpanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13-trigger14--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13-trigger14-trigger15--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13-trigger14-trigger15-trigger16--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15, trigger16)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any), `trigger16` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](FR-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitgumpcheck"></a>
## UO.WaitGumpCheck

[Українська](UO-Topic-gumps#uo-waitgumpcheck) · [Русский](RU-UO-Topic-gumps#uo-waitgumpcheck) · [English](EN-UO-Topic-gumps#uo-waitgumpcheck) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpcheck) · [Français](FR-UO-Topic-gumps#uo-waitgumpcheck) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpcheck) · [Español](ES-UO-Topic-gumps#uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpcheck) · [日本語](JA-UO-Topic-gumps#uo-waitgumpcheck) · [한국어](KO-UO-Topic-gumps#uo-waitgumpcheck)

<a name="uo-waitgumpcheck-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitGumpCheck(object? index, object? state);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2, object? index3, object? state3);
```

Modifie jusqu'à trois champs de case à cocher du Gump actuel.

<a name="uo-waitgumpcheck-paramètres"></a>
### Paramètres

- `index` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `index2` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `index3` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `state` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `state2` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `state3` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.

<a name="uo-waitgumpcheck-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-waitgumpcheck-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "checkbox", sélecteur, valeur) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.
- Le nom UO.Wait ne signifie pas attendre : il n'y a pas de blocage ni de file d'attente pour un futur gump. Si le champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

<a name="uo-waitgumpcheck-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waitgumpcheck-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="uo-waitgumpcheck-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie jusqu'à trois champs de case à cocher du Gump actuel.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "checkbox", sélecteur, valeur) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nom UO.Wait ne signifie pas attendre : il n'y a pas de blocage ni de file d'attente pour un futur gump. Si le champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitgumpcheck-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waitgumpcheck-uowaitgumpcheckindex-state--uowaitgumpcheckanyany"></a>
#### `UO.WaitGumpCheck(index, state)` — `UO.WaitGumpCheck(Any,Any)`

**Paramètres:** `index` (Any), `state` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2--uowaitgumpcheckanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2)` — `UO.WaitGumpCheck(Any,Any,Any,Any)`

**Paramètres:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2-index3-state3--uowaitgumpcheckanyanyanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2, index3, state3)` — `UO.WaitGumpCheck(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any), `index3` (Any), `state3` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitgumpentry"></a>
## UO.WaitGumpEntry

[Українська](UO-Topic-gumps#uo-waitgumpentry) · [Русский](RU-UO-Topic-gumps#uo-waitgumpentry) · [English](EN-UO-Topic-gumps#uo-waitgumpentry) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpentry) · [Français](FR-UO-Topic-gumps#uo-waitgumpentry) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpentry) · [Español](ES-UO-Topic-gumps#uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpentry) · [日本語](JA-UO-Topic-gumps#uo-waitgumpentry) · [한국어](KO-UO-Topic-gumps#uo-waitgumpentry)

<a name="uo-waitgumpentry-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitGumpEntry(object? index, object? text);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2, object? index3, object? text3);
```

Modifie jusqu'à trois champs de saisie de texte du Gump actuel.

<a name="uo-waitgumpentry-paramètres"></a>
### Paramètres

- `index` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `index2` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `index3` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `text` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `text2` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `text3` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.

<a name="uo-waitgumpentry-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-waitgumpentry-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", sélecteur, valeur) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.
- Le nom UO.Wait ne signifie pas attendre : il n'y a pas de blocage ni de file d'attente pour un futur gump. Si le champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

<a name="uo-waitgumpentry-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waitgumpentry-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="uo-waitgumpentry-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie jusqu'à trois champs de saisie de texte du Gump actuel.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", sélecteur, valeur) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nom UO.Wait ne signifie pas attendre : il n'y a pas de blocage ni de file d'attente pour un futur gump. Si le champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitgumpentry-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waitgumpentry-uowaitgumpentryindex-text--uowaitgumpentryanyany"></a>
#### `UO.WaitGumpEntry(index, text)` — `UO.WaitGumpEntry(Any,Any)`

**Paramètres:** `index` (Any), `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2--uowaitgumpentryanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2)` — `UO.WaitGumpEntry(Any,Any,Any,Any)`

**Paramètres:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2-index3-text3--uowaitgumpentryanyanyanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2, index3, text3)` — `UO.WaitGumpEntry(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any), `index3` (Any), `text3` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
