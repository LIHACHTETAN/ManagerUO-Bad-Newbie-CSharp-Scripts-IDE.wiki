[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# Conteneurs

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Pages détaillées des commandes: [UO.LastContainer](FR-API-UO-LastContainer)

Lisez le contenu, ouvrez et sélectionnez le conteneur de destination. Un conteneur fermé ou pas encore chargé ne fournit pas au client une liste complète des éléments.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Backpack | [UO.Backpack](FR-UO-Topic-containers#uobackpack) |
| Bank | [UO.ObjAtLayerEx](FR-UO-Topic-character-Part-4#uoobjatlayerex) · [UO.OpenContainer](FR-UO-Topic-containers#uoopencontainer-1) |
| OpenContainer | [UO.OpenContainer](FR-UO-Topic-containers#uoopencontainer-1) |
| LastContainer | [UO.LastContainer](FR-UO-Topic-containers#uolastcontainer) |
| ContainerOf | [UO.ContainerOf](FR-UO-Topic-containers#uocontainerof) · [UO.GetParent](FR-UO-Topic-containers#uogetparent) |
| IsContainer | [UO.IsContainer](FR-UO-Topic-containers#uoiscontainer) |
| Conteneurs imbriqués | [UO.GetContent](FR-UO-Topic-containers#uogetcontent) · [UO.FindTypeEx](FR-UO-Topic-search-Part-2#uofindtypeex) · [UO.FindTypesArrayEx](FR-UO-Topic-search-Part-2#uofindtypesarrayex) |
| Receiving Container | [UO.SetReceivingContainer](FR-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](FR-UO-Topic-containers#uounsetreceivingcontainer) |
| Catch Bag | [UO.SetCatchBag](FR-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](FR-UO-Topic-containers#uounsetcatchbag) |
| Container Transfers | [UO.MoveItem](FR-UO-Topic-items-Part-2#uomoveitem) · [UO.MoveItems](FR-UO-Topic-items-Part-2#uomoveitems) · [UO.MassMove](FR-UO-Topic-items#uomassmove-1) · [UO.EmptyContainer](FR-UO-Topic-items#uoemptycontainer) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Backpack / Ground

[UO.Backpack](FR-UO-Topic-containers#uobackpack) · [UO.Ground](FR-UO-Topic-containers#uoground)

### OpenContainer

[UO.OpenContainer](FR-UO-Topic-containers#uoopencontainer-1)

### LastContainer

[UO.LastContainer](FR-UO-Topic-containers#uolastcontainer)

### ContainerOf

[UO.ContainerOf](FR-UO-Topic-containers#uocontainerof) · [UO.GetParent](FR-UO-Topic-containers#uogetparent) · [UO.ContainerOff](FR-UO-Topic-containers#uocontaineroff)

### IsContainer

[UO.IsContainer](FR-UO-Topic-containers#uoiscontainer)

### Conteneurs imbriqués

[UO.GetContent](FR-UO-Topic-containers#uogetcontent)

### Conteneur de réception

[UO.SetReceivingContainer](FR-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](FR-UO-Topic-containers#uounsetreceivingcontainer)

### Sac de capture

[UO.SetCatchBag](FR-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](FR-UO-Topic-containers#uounsetcatchbag)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.OpenContainer

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-containers#uoopencontainer-1)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-items#uoemptycontainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Référence complète des commandes

---

<a name="uo-backpack"></a>
## UO.Backpack

[Українська](UO-Topic-containers#uobackpack) · [Русский](RU-UO-Topic-containers#uobackpack) · [English](EN-UO-Topic-containers#uobackpack) · [Deutsch](DE-UO-Topic-containers#uobackpack) · [Français](FR-UO-Topic-containers#uobackpack) · [Italiano](IT-UO-Topic-containers#uobackpack) · [Español](ES-UO-Topic-containers#uobackpack) · [繁體中文](ZH-TW-UO-Topic-containers#uobackpack) · [日本語](JA-UO-Topic-containers#uobackpack) · [한국어](KO-UO-Topic-containers#uobackpack)

<a name="uo-backpack-signatures-c"></a>
### Signatures C#

```csharp
int UO.Backpack();
```

Renvoie le ID du sac à dos équipé du personnage actuel.

<a name="uo-backpack-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-backpack-valeur-de-retour"></a>
### Valeur de retour

int - serial/ID, pas graphic/type, couche, nombre d'éléments ou bool. 0—il n'y a aucun objet actuel. Tous les bits 32 serial sont sauvegardés ; vérifiez != 0, pas == true ou > 0. Le résultat enregistré n'est pas lui-même mis à jour. Recherche un élément non supprimé sur le calque Backpack du lecteur actuel. Aucun joueur/détruit, aucun sac à dos ou sac retiré - 0. Renvoie le conteneur, pas le contenu ; ne crée pas de nouveau sac.

<a name="uo-backpack-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Lit les données locales via Invoke sur le flux du jeu ; l'annulation du script interrompt l'attente de ce thread. N'envoie pas le colis, n'ouvre pas le conteneur/cible et ne transfère pas l'article.
- Le self/backpack intégré sans parenthèses est relu à moins qu'il ne soit remplacé par une variable de script. Les noms de chaînes sont traités par la commande de réception. Dans la destination de transport, "self" signifie le sac à dos et UO.Self() renvoie le serial du personnage. Pour le conteneur ID, utilisez explicitement UO.Backpack().
- World.Clear supprime le joueur ; les lectures ultérieures donnent 0. Entrer dans le monde ou changer de sac équipé peut changer ID. Les lectures individuelles ne sont pas atomiques. Un ID différent de zéro ne prouve pas la connexion, la résolution du serveur ou le chargement du contenu.

<a name="uo-backpack-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-backpack-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="uo-backpack-1-lire-et-afficher-id---script-direct"></a>
#### 1. Lire et afficher ID - script direct

**Paramètres et déroulement de l’exécution :**

- id stocke le résultat d'un appel ; HEX formate serial pour le journal. L’exemple ne sélectionne ni n’utilise rien.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-backpack-2-détecter-le-changement-id---fonction-de-script"></a>
#### 2. Détecter le changement ID - Fonction de script

**Paramètres et déroulement de l’exécution :**

- avant/après sont lus à des intervalles de 250 ms. UO.Wait ajouté à titre d'exemple uniquement. L'égalité signifie un ID final identique ; des changements intermédiaires peuvent être manqués.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-backpack-3-fonction-complète-isownserial---classe-de-script"></a>
#### 3. Fonction complète IsOwnSerial - classe de script

**Paramètres et déroulement de l’exécution :**

- candidat - enregistré ID LastTarget. IsOwnSerial (candidat) prend un serial et renvoie bool : true pour le propre ID actuel non nul, sinon false. La définition de la fonction est donnée dans son intégralité ; la cible ne change pas.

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-backpack-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containerof"></a>
## UO.ContainerOf

[Українська](UO-Topic-containers#uocontainerof) · [Русский](RU-UO-Topic-containers#uocontainerof) · [English](EN-UO-Topic-containers#uocontainerof) · [Deutsch](DE-UO-Topic-containers#uocontainerof) · [Français](FR-UO-Topic-containers#uocontainerof) · [Italiano](IT-UO-Topic-containers#uocontainerof) · [Español](ES-UO-Topic-containers#uocontainerof) · [繁體中文](ZH-TW-UO-Topic-containers#uocontainerof) · [日本語](JA-UO-Topic-containers#uocontainerof) · [한국어](KO-UO-Topic-containers#uocontainerof)

<a name="uo-containerof-signatures-c"></a>
### Signatures C#

```csharp
string UO.ContainerOf(object? name);
```

Lit le parent immédiat de l'élément.

<a name="uo-containerof-paramètres"></a>
### Paramètres

- `name` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

<a name="uo-containerof-valeur-de-retour"></a>
### Valeur de retour

string de la forme "0x40001234" - serial du propriétaire du conteneur/personnage. Pour un objet au sol c'est soit "0x00000000" soit "0xFFFFFFFF". Pour un nom/objet inconnu ou un mobile - "0x00000000". Ce n'est pas le graphic du conteneur, ni le ID de l'élément lui-même, ni le propriétaire racine du sac imbriqué.

<a name="uo-containerof-comportement"></a>
### Comportement

- Le champ Conteneur d'un élément local est lu, sans parcours récursif et sans appel au serveur. Vérifiez Exists avant d'interpréter un résultat nul. Ground utilise deux représentations valides.

<a name="uo-containerof-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-containerof-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="uo-containerof-1-connaître-le-conteneur-dun-élément---script-direct"></a>
#### 1. Connaître le conteneur d'un élément - script direct

**Paramètres et déroulement de l’exécution :**

- l'élément est serial de la pile trouvée. type=0x0EED est transmis uniquement par FindType.
- parent désigne le sac à dos réel, et non le personnage qui contient le sac à dos.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-2-découvrez-le-propriétaire-du-sac-à-dos---fonction-script"></a>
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
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-3-vérifier-lélément-au-sol---classe-de-script"></a>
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
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containerof-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**Paramètres:** `name` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](FR-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuocontainerof).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](FR-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containeroff"></a>
## UO.ContainerOff

[Українська](UO-Topic-containers#uocontaineroff) · [Русский](RU-UO-Topic-containers#uocontaineroff) · [English](EN-UO-Topic-containers#uocontaineroff) · [Deutsch](DE-UO-Topic-containers#uocontaineroff) · [Français](FR-UO-Topic-containers#uocontaineroff) · [Italiano](IT-UO-Topic-containers#uocontaineroff) · [Español](ES-UO-Topic-containers#uocontaineroff) · [繁體中文](ZH-TW-UO-Topic-containers#uocontaineroff) · [日本語](JA-UO-Topic-containers#uocontaineroff) · [한국어](KO-UO-Topic-containers#uocontaineroff)

<a name="uo-containeroff-signatures-c"></a>
### Signatures C#

```csharp
void UO.ContainerOff();
```

Réinitialise le conteneur d’exécution de réception désigné.

<a name="uo-containeroff-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-containeroff-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-containeroff-comportement"></a>
### Comportement

- Appelle UnsetReceivingContainer et écrit State.ReceivingContainer=0. Les opérations Grab suivantes sans affectation explicite utilisent le sac à dos s'il en est un disponible. Les objets ne bougent pas et la fenêtre du conteneur ne se ferme pas.

<a name="uo-containeroff-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-containeroff-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="uo-containeroff-1-réinitialiser-laffectation---script-direct"></a>
#### 1. Réinitialiser l'affectation - script direct

**Paramètres et déroulement de l’exécution :**

- L'état ReceivingContainer devient 0.

```csharp
UO.ContainerOff();
```

<a name="uo-containeroff-2-réinitialisation-après-affectation---fonction-de-script"></a>
#### 2. Réinitialisation après affectation - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'affectation est effacée ; l'action ne déplace pas le contenu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

<a name="uo-containeroff-3-réinitialiser---classe-de-script"></a>
#### 3. Réinitialiser - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'état nul permet une réinitialisation répétée.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containeroff-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](FR-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontent"></a>
## UO.GetContent

[Українська](UO-Topic-containers#uogetcontent) · [Русский](RU-UO-Topic-containers#uogetcontent) · [English](EN-UO-Topic-containers#uogetcontent) · [Deutsch](DE-UO-Topic-containers#uogetcontent) · [Français](FR-UO-Topic-containers#uogetcontent) · [Italiano](IT-UO-Topic-containers#uogetcontent) · [Español](ES-UO-Topic-containers#uogetcontent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetcontent) · [日本語](JA-UO-Topic-containers#uogetcontent) · [한국어](KO-UO-Topic-containers#uogetcontent)

<a name="uo-getcontent-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetContent(object? id);
```

Lit le contenu direct d'un conteneur ou d'objets chargés au sol.

<a name="uo-getcontent-paramètres"></a>
### Paramètres

- `id` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type. Les lignes my/backpack sélectionnent le sac à dos. Seuls les terrains sélectionnés explicites 0, "0" ou "ground". Un alias inconnu, un sac à dos manquant, un ID négatif ou un type de valeur inapproprié génèrent un tableau vide.

<a name="uo-getcontent-valeur-de-retour"></a>
### Valeur de retour

Tableau<int> - serial de chaque enfant direct. Pour ground/0 - articles hors conteneurs ; Les deux marques au sol normales 0 et 0xFFFFFFFF sont prises en compte. Sans entrées, un tableau vide est renvoyé. La liste contient ID, pas type et aucun calque.

<a name="uo-getcontent-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Il n'y a pas de parcours récursif de sacs imbriqués, de tri à distance, de filtre Ignore ou FindDistance/FindVertical. L'instantané FindType habituel reste inchangé.
- Un coffre non ouvert peut paraître vide : l'absence de données reçues ne prouve pas que le serveur est vide. Utilisez d’abord le conteneur ouvert et attendez son contenu.

<a name="uo-getcontent-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getcontent-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetContent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontent-1-obtenir-la-taille-de-la-liste---script-direct"></a>
#### 1. Obtenir la taille de la liste - script direct

**Paramètres et déroulement de l’exécution :**

- ID="backpack" - le sac à dos du personnage actuel, éléments directement imbriqués uniquement.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas le montant du montant en piles. La liste vide donne 0.

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontent-2-parcourez-tous-les-éléments-trouvés-id---fonction-de-script"></a>
#### 2. Parcourez tous les éléments trouvés ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- ID="backpack" - le sac à dos du personnage actuel, éléments directement imbriqués uniquement.
- items[i] — numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetContent("backpack");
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

<a name="uo-getcontent-3-vérifier-le-premier-enregistrement-avant-de-lire---classe-de-script"></a>
#### 3. Vérifier le premier enregistrement avant de lire - Classe de script

**Paramètres et déroulement de l’exécution :**

- ID="backpack" - le sac à dos du personnage actuel, éléments directement imbriqués uniquement.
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
        var items = UO.GetContent("backpack");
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

<a name="uo-getcontent-4-obtenez-tous-les-éléments-de-terrain-téléchargés---script-direct"></a>
#### 4. Obtenez tous les éléments de terrain téléchargés - script direct

**Paramètres et déroulement de l’exécution :**

- ID="ground" sélectionne explicitement le sol. NPC/joueurs ne sont pas inclus dans cette liste.
- Le rayon de recherche ici n'est pas limité à FindDistance. Pour le filtre de type et de distance, il y a GetWorldItems(type, couleur, distance).

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontent-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getcontent-uogetcontentid--uogetcontentany"></a>
#### `UO.GetContent(id)` — `UO.GetContent(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](FR-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetequipment): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](FR-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetcontent): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getparent"></a>
## UO.GetParent

[Українська](UO-Topic-containers#uogetparent) · [Русский](RU-UO-Topic-containers#uogetparent) · [English](EN-UO-Topic-containers#uogetparent) · [Deutsch](DE-UO-Topic-containers#uogetparent) · [Français](FR-UO-Topic-containers#uogetparent) · [Italiano](IT-UO-Topic-containers#uogetparent) · [Español](ES-UO-Topic-containers#uogetparent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetparent) · [日本語](JA-UO-Topic-containers#uogetparent) · [한국어](KO-UO-Topic-containers#uogetparent)

<a name="uo-getparent-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetParent(object? objID);
```

Lit le parent immédiat de l'élément.

<a name="uo-getparent-paramètres"></a>
### Paramètres

- `objID` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

<a name="uo-getparent-valeur-de-retour"></a>
### Valeur de retour

int - serial propriétaire du conteneur/personnage. Pour un élément au sol, il s'agit de 0 ou -1 (bits 0xFFFFFFFF), selon la saisie du client. Pour un objet inconnu ou Mobile - 0. Ce n'est pas le graphic du conteneur, ni le ID de l'élément lui-même, ni le propriétaire racine du sac imbriqué.

<a name="uo-getparent-comportement"></a>
### Comportement

- Le champ Conteneur d'un élément local est lu, sans parcours récursif et sans appel au serveur. Vérifiez Exists avant d'interpréter un résultat nul. Ground utilise deux représentations valides.

<a name="uo-getparent-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getparent-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetParent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getparent-1-connaître-le-conteneur-dun-élément---script-direct"></a>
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

<a name="uo-getparent-2-découvrez-le-propriétaire-du-sac-à-dos---fonction-script"></a>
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

<a name="uo-getparent-3-vérifier-lélément-au-sol---classe-de-script"></a>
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
<a name="uo-getparent-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getparent-uogetparentobjid--uogetparentany"></a>
#### `UO.GetParent(objID)` — `UO.GetParent(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](FR-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ground"></a>
## UO.Ground

[Українська](UO-Topic-containers#uoground) · [Русский](RU-UO-Topic-containers#uoground) · [English](EN-UO-Topic-containers#uoground) · [Deutsch](DE-UO-Topic-containers#uoground) · [Français](FR-UO-Topic-containers#uoground) · [Italiano](IT-UO-Topic-containers#uoground) · [Español](ES-UO-Topic-containers#uoground) · [繁體中文](ZH-TW-UO-Topic-containers#uoground) · [日本語](JA-UO-Topic-containers#uoground) · [한국어](KO-UO-Topic-containers#uoground)

<a name="uo-ground-signatures-c"></a>
### Signatures C#

```csharp
int UO.Ground();
```

Renvoie un indicatif de terrain spécial pour le paramètre de conteneur de recherche ou la destination de transfert.

<a name="uo-ground-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-ground-valeur-de-retour"></a>
### Valeur de retour

int, toujours 0. Ce zéro est un indicateur de sol valide, pas false, pas une erreur de recherche, pas un élément ID, graphic, un numéro de carte ou des coordonnées. Ne cochez pas Ground() comme signe de succès ; vérifiez le résultat de la recherche ou du transfert qui a transmis cette valeur.

<a name="uo-ground-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. L'appel Ground() lui-même ne recherche rien, ne déplace rien, n'ouvre pas de cible, n'envoie pas de paquets et ne modifie pas les résultats de la recherche précédente. Avant d'entrer dans le jeu, il renvoie également 0.
- Envoyez les commandes FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx ou MoveItem à la position du conteneur/destination. La recherche voit les objets du monde chargés, mais ne charge pas les cellules distantes. Pour le transfert au sol, X/Y/Z sont les coordonnées du monde, pas les pixels de la fenêtre du conteneur.
- FindType(type, couleur) apparaît toujours dans l'inventaire : le deuxième paramètre est la couleur. Pour le terrain, écrivez FindType(type, couleur, UO.Ground()). Dans l'ancien compact FindType/MoveItem le numéro -1 indique l'inventaire ; en compatible FindTypeEx/FindTypesArrayEx/CountEx - 1 est également autorisé comme masse. Utilisez UO.Ground() ou le nom explicite ground, ne transférez pas de désignations numériques entre différentes commandes sans vérifier.
- Les différences de notation entre les commandes et les exemples ci-dessus décrivent ce client.

<a name="uo-ground-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-ground-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="uo-ground-1-lire-le-symbole-de-la-terre---écriture-directe"></a>
#### 1. Lire le symbole de la terre - écriture directe

**Paramètres et déroulement de l’exécution :**

- la destination reçoit int 0, Print génère ce numéro. L’appel en lui-même ne jette rien.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="uo-ground-2-trouver-une-pile-dor-au-sol---fonction-script"></a>
#### 2. Trouver une pile d'or au sol - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0EED - graphiques dorés ; le second -1 signifie n'importe quel hue. Ground() définit une recherche dans le monde, false désactive la récursion du conteneur. FindTypeEx renvoie un serial ou 0 s'il n'y a aucun résultat. != 0 vérifie ce serial. Le courant FindDistance/FindVertical et la liste Ignore sont utilisés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ground-3-fonction-complète-pour-trouver-deux-graphiques-sur-terre---classe-de-script"></a>
#### 3. Fonction complète pour trouver deux graphiques sur Terre - classe de script

**Paramètres et déroulement de l’exécution :**

- FindGroundTypes(firstType, secondType, rayon, hauteur) recherche l'or 0x0EED et la perle noire 0x0F7A avec rayon=5 et hauteur=10. déclarer les types de variables[1] crée deux cellules ; couleurs[0] et conteneurs[0] - un chacun. La pile entière compte pour un résultat ; les types/couleurs sont des alternatives, les conteneurs qui se croisent ne dupliquent pas ID. La fonction renvoie le tableau enregistré serial ; Restaure enfin les deux limites. Sorties principales tous les ID. Le code fonction est donné dans son intégralité.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="uo-ground-4-déplacer-un-élément-connu-vers-la-cellule-dun-personnage---script-direct"></a>
#### 4. Déplacer un élément connu vers la cellule d'un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Remplacez 0x40001001 par serial d'un élément disponible. IsObjectExists vérifie d'abord l'objet chargé. MoveItem(article, montant, destination, X, Y, Z) : montant=0 - la pile entière, Ground() - le terrain, GetX/GetY/GetZ - la cellule du monde du personnage. le résultat est 1 si le client a accepté la demande de transfert, sinon 0. C'est le résultat de MoveItem, pas de Ground(), et non d'une confirmation de livraison du serveur.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ground-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iscontainer"></a>
## UO.IsContainer

[Українська](UO-Topic-containers#uoiscontainer) · [Русский](RU-UO-Topic-containers#uoiscontainer) · [English](EN-UO-Topic-containers#uoiscontainer) · [Deutsch](DE-UO-Topic-containers#uoiscontainer) · [Français](FR-UO-Topic-containers#uoiscontainer) · [Italiano](IT-UO-Topic-containers#uoiscontainer) · [Español](ES-UO-Topic-containers#uoiscontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uoiscontainer) · [日本語](JA-UO-Topic-containers#uoiscontainer) · [한국어](KO-UO-Topic-containers#uoiscontainer)

<a name="uo-iscontainer-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsContainer(object? objID);
```

Vérifie l'indicateur Conteneur dans les données de tuile du type graphique de l'élément chargé.

<a name="uo-iscontainer-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="uo-iscontainer-valeur-de-retour"></a>
### Valeur de retour

int 1 - un élément connu a un attribut de conteneur dans ses données graphic. int 0 - il n'y a pas de signe de ce type, l'objet est mobile, inconnu ou supprimé. Il ne s'agit pas du nombre d'objets contenus dans le conteneur, ni du signe d'une décharge ouverte, ni d'une confirmation de l'accès au contenu.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-iscontainer-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.

<a name="uo-iscontainer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-iscontainer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="uo-iscontainer-1-vérifier-le-dernier-élément-utilisé---script-direct"></a>
#### 1. Vérifier le dernier élément utilisé - script direct

**Paramètres et déroulement de l’exécution :**

- item est le serial de l'objet lastobject, pas son type.
- La commande lit uniquement l'attribut du conteneur et ne l'ouvre pas.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-2-sélectionnez-le-conteneur-avant-la-recherche---fonction-de-script"></a>
#### 2. Sélectionnez le conteneur avant la recherche - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le sac doit être sélectionné à l'avance et son contenu doit être connu du client.
- FindType reçoit de l'or type, n'importe quel conteneur hue et serial. Un résultat vide ne prouve pas que le conteneur du serveur est vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-3-vérifier-séparément-la-présence-et-la-classification---classe-de-scénario"></a>
#### 3. Vérifier séparément la présence et la classification - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Exists et IsContainer répondent à des questions différentes sur le même serial.
- Si les données des tuiles ne conviennent pas ou ne sont pas encore disponibles, la classification peut différer de celle attendue ; ne l'utilisez pas pour vérifier les droits de la poitrine.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iscontainer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiscontainer): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastcontainer"></a>
## UO.LastContainer

[Українська](UO-Topic-containers#uolastcontainer) · [Русский](RU-UO-Topic-containers#uolastcontainer) · [English](EN-UO-Topic-containers#uolastcontainer) · [Deutsch](DE-UO-Topic-containers#uolastcontainer) · [Français](FR-UO-Topic-containers#uolastcontainer) · [Italiano](IT-UO-Topic-containers#uolastcontainer) · [Español](ES-UO-Topic-containers#uolastcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uolastcontainer) · [日本語](JA-UO-Topic-containers#uolastcontainer) · [한국어](KO-UO-Topic-containers#uolastcontainer)

<a name="uo-lastcontainer-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.LastContainer();
```

Lit serial du dernier conteneur.

<a name="uo-lastcontainer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-lastcontainer-valeur-de-retour"></a>
### Valeur de retour

int — enregistré serial ; 0 signifie que serial n'est pas installé. Ce n'est pas bool ni graphic/type ; un ID différent de zéro peut ne plus exister dans le monde.

<a name="uo-lastcontainer-comportement"></a>
### Comportement

- Source du champ : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-lastcontainer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-lastcontainer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LastContainer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastcontainer-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit serial du dernier conteneur.

```csharp
var id = UO.LastContainer();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastcontainer-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Source du champ : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastContainer();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastcontainer-3-fonction-dassistance-complète---classe-de-script"></a>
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
        var before = UO.LastContainer();
        UO.Wait(500);
        var after = UO.LastContainer();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastcontainer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-lastcontainer-uolastcontainer--uolastcontainer"></a>
#### `UO.LastContainer()` — `UO.LastContainer()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetlastcontainer): `bridge.GetLastContainer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opencontainer"></a>
## UO.OpenContainer

[Українська](UO-Topic-containers#uoopencontainer-1) · [Русский](RU-UO-Topic-containers#uoopencontainer-1) · [English](EN-UO-Topic-containers#uoopencontainer-1) · [Deutsch](DE-UO-Topic-containers#uoopencontainer-1) · [Français](FR-UO-Topic-containers#uoopencontainer-1) · [Italiano](IT-UO-Topic-containers#uoopencontainer-1) · [Español](ES-UO-Topic-containers#uoopencontainer-1) · [繁體中文](ZH-TW-UO-Topic-containers#uoopencontainer-1) · [日本語](JA-UO-Topic-containers#uoopencontainer-1) · [한국어](KO-UO-Topic-containers#uoopencontainer-1)

<a name="uo-opencontainer-signatures-c"></a>
### Signatures C#

```csharp
void UO.OpenContainer(object? id);
void UO.OpenContainer(object? id, object? timeout);
```

Demandes d'ouverture d'un conteneur.

<a name="uo-opencontainer-paramètres"></a>
### Paramètres

- `id` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `timeout` — Facultatif int, millisecondes ; la valeur par défaut est 0. Une valeur négative n’ajoute pas d’anticipation.

<a name="uo-opencontainer-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-opencontainer-comportement"></a>
### Comportement

- Bridge.OpenContainer appelle UseObject(id), puis UO.Wait(timeout) uniquement si timeout>0. La pause est fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.
- Sans délai d'attente, il n'y a pas de pause. La fin de la pause ne doit pas être considérée comme une preuve que le contenu est ouvert ou complètement chargé.

<a name="uo-opencontainer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-opencontainer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.OpenContainer");
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demandes d'ouverture d'un conteneur.

```csharp
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.OpenContainer appelle UseObject(id), puis UO.Wait(timeout) uniquement si timeout>0. La pause est fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opencontainer-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sans délai d'attente, il n'y a pas de pause. La fin de la pause ne doit pas être considérée comme une preuve que le contenu est ouvert ou complètement chargé.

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
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opencontainer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-opencontainer-uoopencontainerid--uoopencontainerany"></a>
#### `UO.OpenContainer(id)` — `UO.OpenContainer(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](FR-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

<a name="uo-opencontainer-uoopencontainerid-timeout--uoopencontaineranyany"></a>
#### `UO.OpenContainer(id, timeout)` — `UO.OpenContainer(Any,Any)`

**Paramètres:** `id` (Any), `timeout` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](FR-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(timeout)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcatchbag"></a>
## UO.SetCatchBag

[Українська](UO-Topic-containers#uosetcatchbag) · [Русский](RU-UO-Topic-containers#uosetcatchbag) · [English](EN-UO-Topic-containers#uosetcatchbag) · [Deutsch](DE-UO-Topic-containers#uosetcatchbag) · [Français](FR-UO-Topic-containers#uosetcatchbag) · [Italiano](IT-UO-Topic-containers#uosetcatchbag) · [Español](ES-UO-Topic-containers#uosetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uosetcatchbag) · [日本語](JA-UO-Topic-containers#uosetcatchbag) · [한국어](KO-UO-Topic-containers#uosetcatchbag)

<a name="uo-setcatchbag-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="uo-setcatchbag-paramètres"></a>
### Paramètres

- `container` — Numéro de série du conteneur, son nom enregistré, "backpack" ou "my". 0 annule l'attribution. Sans arguments, lastobject est utilisé - le dernier objet appliqué, non réinitialisé. Si le nom ne se résout pas en serial positif, l'affectation est supprimée. L'installation elle-même ne vérifie pas la disponibilité du serveur ni l'adéquation de l'objet à la migration.

<a name="uo-setcatchbag-valeur-de-retour"></a>
### Valeur de retour

void : Aucune valeur de retour. Vous ne pouvez pas utiliser var résultat = UO.SetCatchBag(...), si UO.SetCatchBag(...), ou attendre le nombre 1 comme confirmation. Le mouvement réel est effectué par une commande distincte, par exemple Grab.

<a name="uo-setcatchbag-comportement"></a>
### Comportement

- UO.SetCatchBag() et UO.SetReceivingContainer() ont des valeurs de forme différentes sans arguments : le premier prend lastobject, le second réinitialise le conteneur.
- Réinitialisation explicite : UO.UnsetCatchBag(), UO.UnsetReceivingContainer() ou UO.SetCatchBag(0). Après la réinitialisation, Grab utilise son sac à dos sans mission distincte.
- Le réglage de serial ne signifie pas que le serveur autorisera l'élément à y être placé. La distance, l'existence et la disponibilité sont vérifiées lors du transfert effectif.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="uo-setcatchbag-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setcatchbag-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="uo-setcatchbag-1-attribuez-explicitement-votre-sac-à-dos---script-direct"></a>
#### 1. Attribuez explicitement votre sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- Le paramètre de conteneur unique reçoit la chaîne "backpack". Le runtime le permet dans serial de votre sac à dos.
- L'appel est écrit sur une ligne séparée sans résultat var car il renvoie Unit. Le message Print décrit le paramétrage et ne confirme pas le transfert de l'élément.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="uo-setcatchbag-2-sélectionner-le-dernier-conteneur-utilisé---fonction-de-script"></a>
#### 2. Sélectionner le dernier conteneur utilisé - fonction de script

**Paramètres et déroulement de l’exécution :**

- Cette surcharge n'a pas de paramètres : en interne le nom lastobject est utilisé.
- Les parenthèses vides ne signifient pas une réinitialisation. Présélectionnez le conteneur approprié par un simple double-clic. La disponibilité du sac de transport dépend de l'état actuel du jeu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

<a name="uo-setcatchbag-3-définissez-un-serial-spécifique-puis-renvoyez-la-destination-par-défaut---classe-de-script"></a>
#### 3. Définissez un serial spécifique, puis renvoyez la destination par défaut - classe de script

**Paramètres et déroulement de l’exécution :**

- Lors du premier appel, containers=bag contient la chaîne hexadécimale serial. 0x40001234 est un exemple, vous devez le remplacer par votre propre valeur.
- Lors du deuxième appel, containers=0 le désattribue. Le Grab suivant sans conteneur explicite utilise un sac à dos.
- La réinitialisation est située après le bloc de report prévu. La définition et la réinitialisation ne renvoient pas de résultat et ne déplacent pas les éléments d'elles-mêmes.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setcatchbag-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**Paramètres:** `container` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setreceivingcontainer"></a>
## UO.SetReceivingContainer

[Українська](UO-Topic-containers#uosetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uosetreceivingcontainer) · [English](EN-UO-Topic-containers#uosetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uosetreceivingcontainer) · [Français](FR-UO-Topic-containers#uosetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uosetreceivingcontainer) · [Español](ES-UO-Topic-containers#uosetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uosetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uosetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uosetreceivingcontainer)

<a name="uo-setreceivingcontainer-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

Définit le conteneur de réception pour le futur Grab.

<a name="uo-setreceivingcontainer-paramètres"></a>
### Paramètres

- `id` - Facultatif serial/alias. "my"/"backpack" - sac à dos actuel. Le positif ID est conservé sans contrôle d'existence ; 0/negative/no argument efface le paramètre.

<a name="uo-setreceivingcontainer-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-setreceivingcontainer-comportement"></a>
### Comportement

- La chaîne est résolue GetObject, sauf pour le spécial my/backpack. Bridge.SetReceivingContainer attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.
- Après le nettoyage, Grab utilise le sac à dos sans but explicite. Un ID positif à lui seul ne confirme pas que le conteneur est chargé ou accessible au serveur.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="uo-setreceivingcontainer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setreceivingcontainer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="uo-setreceivingcontainer-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Définit le conteneur de réception pour le futur Grab.

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="uo-setreceivingcontainer-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- La chaîne est résolue GetObject, sauf pour le spécial my/backpack. Bridge.SetReceivingContainer attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer();
    return null;
}
```

<a name="uo-setreceivingcontainer-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après le nettoyage, Grab utilise le sac à dos sans but explicite. Un ID positif à lui seul ne confirme pas que le conteneur est chargé ou accessible au serveur.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setreceivingcontainer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](FR-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](FR-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](FR-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](FR-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgesetreceivingcontainer): `bridge.SetReceivingContainer(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](FR-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetcatchbag"></a>
## UO.UnsetCatchBag

[Українська](UO-Topic-containers#uounsetcatchbag) · [Русский](RU-UO-Topic-containers#uounsetcatchbag) · [English](EN-UO-Topic-containers#uounsetcatchbag) · [Deutsch](DE-UO-Topic-containers#uounsetcatchbag) · [Français](FR-UO-Topic-containers#uounsetcatchbag) · [Italiano](IT-UO-Topic-containers#uounsetcatchbag) · [Español](ES-UO-Topic-containers#uounsetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetcatchbag) · [日本語](JA-UO-Topic-containers#uounsetcatchbag) · [한국어](KO-UO-Topic-containers#uounsetcatchbag)

<a name="uo-unsetcatchbag-signatures-c"></a>
### Signatures C#

```csharp
void UO.UnsetCatchBag();
```

Efface le conteneur de réception pour Grab.

<a name="uo-unsetcatchbag-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-unsetcatchbag-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-unsetcatchbag-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; le pont attribue ReceivingContainer=0. Next Grab utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="uo-unsetcatchbag-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-unsetcatchbag-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Efface le conteneur de réception pour Grab.

```csharp
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; le pont attribue ReceivingContainer=0. Next Grab utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

<a name="uo-unsetcatchbag-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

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
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unsetcatchbag-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-7).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[Українська](UO-Topic-containers#uounsetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uounsetreceivingcontainer) · [English](EN-UO-Topic-containers#uounsetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uounsetreceivingcontainer) · [Français](FR-UO-Topic-containers#uounsetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uounsetreceivingcontainer) · [Español](ES-UO-Topic-containers#uounsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uounsetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uounsetreceivingcontainer)

<a name="uo-unsetreceivingcontainer-signatures-c"></a>
### Signatures C#

```csharp
void UO.UnsetReceivingContainer();
```

Efface le conteneur de réception enregistré.

<a name="uo-unsetreceivingcontainer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-unsetreceivingcontainer-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-unsetreceivingcontainer-comportement"></a>
### Comportement

- UnsetReceivingContainer attribue ReceivingContainer=0. Next Grab utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="uo-unsetreceivingcontainer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-unsetreceivingcontainer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Efface le conteneur de réception enregistré.

```csharp
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- UnsetReceivingContainer attribue ReceivingContainer=0. Next Grab utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
    return null;
}
```

<a name="uo-unsetreceivingcontainer-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unsetreceivingcontainer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](FR-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
