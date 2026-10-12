[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Réponse manuelle avec curseur cible et réponse prédéfinie WaitTarget. Fixer un objectif attendu et effectuer une action sont des opérations distinctes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Target | [UO.Target](FR-UO-Topic-targeting#uo-target) |
| TargetID | [UO.TargetID](FR-UO-Topic-targeting#uo-targetid) |
| TargetToObject | [UO.TargetToObject](FR-UO-Topic-targeting#uo-targettoobject) |
| TargetToTile | [UO.TargetToTile](FR-UO-Topic-targeting#uo-targettotile) |
| TargetToXYZ | [UO.TargetToXYZ](FR-UO-Topic-targeting#uo-targettoxyz) |
| TargetByResource | [UO.TargetByResource](FR-UO-Topic-targeting#uo-targetbyresource) |
| WaitTarget | [UO.WaitTarget](FR-UO-Topic-targeting#uo-waittarget) |
| WaitTargetObject | [UO.WaitTargetObject](FR-UO-Topic-targeting#uo-waittargetobject) |
| WaitTargetType | [UO.WaitTargetType](FR-UO-Topic-targeting#uo-waittargettype) |
| WaitTargetTile | [UO.WaitTargetTile](FR-UO-Topic-targeting#uo-waittargettile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](FR-UO-Topic-targeting#uo-waittargetxyz) |
| WaitTargetSelf | [UO.WaitTargetSelf](FR-UO-Topic-targeting#uo-waittargetself) |
| LastTarget | [UO.LastTarget](FR-UO-Topic-targeting#uo-lasttarget) |
| CancelTarget | [UO.CancelTarget](FR-UO-Topic-targeting#uo-canceltarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](FR-UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](FR-UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.WaitForClientTargetResponse](FR-UO-Topic-targeting#uo-waitforclienttargetresponse) · [UO.ClientTargetResponse](FR-UO-Topic-targeting#uo-clienttargetresponse) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Cibles

[UO.Target](FR-UO-Topic-targeting#uo-target) · [UO.TargetID](FR-UO-Topic-targeting#uo-targetid) · [UO.Targeting](FR-UO-Topic-targeting#uo-targeting) · [UO.TargetPresent](FR-UO-Topic-targeting#uo-targetpresent) · [UO.TargetToObject](FR-UO-Topic-targeting#uo-targettoobject) · [UO.TargetToTile](FR-UO-Topic-targeting#uo-targettotile) · [UO.TargetToXYZ](FR-UO-Topic-targeting#uo-targettoxyz) · [UO.TargetByResource](FR-UO-Topic-targeting#uo-targetbyresource) · [UO.LastTarget](FR-UO-Topic-targeting#uo-lasttarget) · [UO.LastTargetX](FR-UO-Topic-targeting#uo-lasttargetx) · [UO.LastTargetY](FR-UO-Topic-targeting#uo-lasttargety) · [UO.LastTile](FR-UO-Topic-targeting#uo-lasttile) · [UO.TicksTarget](FR-UO-Topic-targeting#uo-tickstarget)

### Waiting / Annuler

[UO.WaitTarget](FR-UO-Topic-targeting#uo-waittarget) · [UO.WaitTargetObject](FR-UO-Topic-targeting#uo-waittargetobject) · [UO.WaitTargetType](FR-UO-Topic-targeting#uo-waittargettype) · [UO.WaitTargetObjectType](FR-UO-Topic-targeting#uo-waittargetobjecttype) · [UO.WaitTargetTile](FR-UO-Topic-targeting#uo-waittargettile) · [UO.WaitTargetXYZ](FR-UO-Topic-targeting#uo-waittargetxyz) · [UO.WaitTargetSelf](FR-UO-Topic-targeting#uo-waittargetself) · [UO.WaitTargetGround](FR-UO-Topic-targeting#uo-waittargetground) · [UO.WaitTargetLast](FR-UO-Topic-targeting#uo-waittargetlast) · [UO.WaitForTarget](FR-UO-Topic-targeting#uo-waitfortarget) · [UO.IsWaitTargetActive](FR-UO-Topic-targeting#uo-iswaittargetactive) · [UO.CancelTarget](FR-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](FR-UO-Topic-targeting#uo-cancelwaittarget)

### Réponse du client Target

[UO.ClientRequestObjectTarget](FR-UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](FR-UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.ClientTargetResponse](FR-UO-Topic-targeting#uo-clienttargetresponse) · [UO.ClientTargetResponsePresent](FR-UO-Topic-targeting#uo-clienttargetresponsepresent) · [UO.WaitForClientTargetResponse](FR-UO-Topic-targeting#uo-waitforclienttargetresponse)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.WaitTargetObject

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-targeting#uo-waittargetobject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-targeting#uo-targettoxyz)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Référence complète des commandes

---

<a name="uo-canceltarget"></a>
## UO.CancelTarget

[Українська](UO-Topic-targeting#uo-canceltarget) · [Русский](RU-UO-Topic-targeting#uo-canceltarget) · [English](EN-UO-Topic-targeting#uo-canceltarget) · [Deutsch](DE-UO-Topic-targeting#uo-canceltarget) · [Français](FR-UO-Topic-targeting#uo-canceltarget) · [Italiano](IT-UO-Topic-targeting#uo-canceltarget) · [Español](ES-UO-Topic-targeting#uo-canceltarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-canceltarget) · [日本語](JA-UO-Topic-targeting#uo-canceltarget) · [한국어](KO-UO-Topic-targeting#uo-canceltarget)

<a name="uo-canceltarget-signatures-c"></a>
### Signatures C#

```csharp
void UO.CancelTarget();
```

Annule le curseur actif et efface les réponses préparées en forme de croix.

<a name="uo-canceltarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-canceltarget-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-canceltarget-comportement"></a>
### Comportement

- Les réponses déjà envoyées au serveur ne sont pas rappelées.
- La cible de rappel locale est annulée ; Pour une cible de serveur active, une annulation de cible est envoyée.
- La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

<a name="uo-canceltarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-canceltarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CancelTarget");
UO.CancelTarget();
```

<a name="uo-canceltarget-1-annuler-la-préparation---script-direct"></a>
#### 1. Annuler la préparation - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- La réponse en attente à self est supprimée.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

<a name="uo-canceltarget-2-remplacer-un-point---fonction-de-script-préalablement-préparé"></a>
#### 2. Remplacer un point - fonction de script préalablement préparé

**Paramètres et déroulement de l’exécution :**

- 1445/1690/0 est un exemple d'un nouveau point dans le monde.
- Les anciennes réponses sont supprimées avant de fixer un nouvel objectif.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-canceltarget-3-refuser-après-expiration-du-délai---classe-de-script"></a>
#### 3. Refuser après expiration du délai - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=1000 ms est une limitation de cet exemple.
- La file d'attente restante est vérifiée, pas la réussite de la compétence. S'il n'y a pas de réticule du serveur, la prochaine commande étrangère ne recevra pas l'ancienne réponse.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-canceltarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-canceltarget-uocanceltarget--uocanceltarget"></a>
#### `UO.CancelTarget()` — `UO.CancelTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](FR-Runtime-Helpers-1#helper-114c01138961e82b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](FR-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](FR-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](FR-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Targeting cancelled")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()

        {

            var waitTargetQueue = bridge.GetWaitTargetQueue();

            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)

            {

                bridge.CancelTarget();

                SystemMessage("Targeting cancelled");

            }

            else

                SystemMessage("Error: no target to cancel");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelwaittarget"></a>
## UO.CancelWaitTarget

[Українська](UO-Topic-targeting#uo-cancelwaittarget) · [Русский](RU-UO-Topic-targeting#uo-cancelwaittarget) · [English](EN-UO-Topic-targeting#uo-cancelwaittarget) · [Deutsch](DE-UO-Topic-targeting#uo-cancelwaittarget) · [Français](FR-UO-Topic-targeting#uo-cancelwaittarget) · [Italiano](IT-UO-Topic-targeting#uo-cancelwaittarget) · [Español](ES-UO-Topic-targeting#uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-cancelwaittarget) · [日本語](JA-UO-Topic-targeting#uo-cancelwaittarget) · [한국어](KO-UO-Topic-targeting#uo-cancelwaittarget)

<a name="uo-cancelwaittarget-signatures-c"></a>
### Signatures C#

```csharp
void UO.CancelWaitTarget();
```

Efface les réponses préparées en forme de croix.

<a name="uo-cancelwaittarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-cancelwaittarget-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-cancelwaittarget-comportement"></a>
### Comportement

- Les réponses déjà envoyées au serveur ne sont pas rappelées.
- Le curseur ouvert reste actif ; il peut être traité manuellement ultérieurement.
- La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

<a name="uo-cancelwaittarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-cancelwaittarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-1-annuler-la-préparation---script-direct"></a>
#### 1. Annuler la préparation - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- La réponse en attente à self est supprimée.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-2-remplacer-un-point---fonction-de-script-préalablement-préparé"></a>
#### 2. Remplacer un point - fonction de script préalablement préparé

**Paramètres et déroulement de l’exécution :**

- 1445/1690/0 est un exemple d'un nouveau point dans le monde.
- Les anciennes réponses sont supprimées avant de fixer un nouvel objectif.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-cancelwaittarget-3-refuser-après-expiration-du-délai---classe-de-script"></a>
#### 3. Refuser après expiration du délai - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=1000 ms est une limitation de cet exemple.
- La file d'attente restante est vérifiée, pas la réussite de la compétence. S'il n'y a pas de réticule du serveur, la prochaine commande étrangère ne recevra pas l'ancienne réponse.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelwaittarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](FR-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[Українська](UO-Topic-targeting#uo-clientrequestobjecttarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequestobjecttarget) · [English](EN-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Français](FR-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Español](ES-UO-Topic-targeting#uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequestobjecttarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequestobjecttarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequestobjecttarget)

<a name="uo-clientrequestobjecttarget-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClientRequestObjectTarget();
```

Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.

<a name="uo-clientrequestobjecttarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clientrequestobjecttarget-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-clientrequestobjecttarget-comportement"></a>
### Comportement

- Le résultat précédent de ce runtime est réinitialisé. La commande revient immédiatement, sans attendre un clic.
- Le résultat se lit ClientTargetResponse après WaitForClientTargetResponse ou ClientTargetResponsePresent.
- L'arrêt d'une procédure en cours supprime la portée qui lui appartient dans la trame la plus proche. Si une autre requête a déjà remplacé le curseur, son annulation n'est pas affectée.
- Un réticule de l’interface client ne peut pas être utilisé simultanément pour deux sélections manuelles indépendantes. Ne démarrez pas une nouvelle demande tant que la précédente n'a pas été traitée.

<a name="uo-clientrequestobjecttarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientrequestobjecttarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="uo-clientrequestobjecttarget-1-sélectionnez-un-élément-ou-un-personnage---script-direct"></a>
#### 1. Sélectionnez un élément ou un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- 5000 — cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le résultat précédent.
- Un tableau de cinq champs indique l'objet sélectionné. result[0] est serial, pas type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequestobjecttarget-2-cancel-est-une-réponse-mais-pas-un-objet---fonction-de-script"></a>
#### 2. Cancel est une réponse, mais pas un objet - fonction de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget annule la sélection locale ; le rappel renvoie un résultat vide.
- ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas au résultat[0] sans vérifier la longueur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequestobjecttarget-3-sélectionnez-un-objet-et-enregistrez-la-référence-nommée---classe-de-script"></a>
#### 3. Sélectionnez un objet et enregistrez la référence nommée - Classe de script

**Paramètres et déroulement de l’exécution :**

- La réponse contient cinq champs ; serial est dans le résultat[0]. Le délai d'attente et l'annulation ne produisent pas de serial utilisable.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientrequestobjecttarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](FR-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[Українська](UO-Topic-targeting#uo-clientrequesttiletarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequesttiletarget) · [English](EN-UO-Topic-targeting#uo-clientrequesttiletarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequesttiletarget) · [Français](FR-UO-Topic-targeting#uo-clientrequesttiletarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequesttiletarget) · [Español](ES-UO-Topic-targeting#uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequesttiletarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequesttiletarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequesttiletarget)

<a name="uo-clientrequesttiletarget-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClientRequestTileTarget();
```

Ouvre un réticule local pour sélectionner manuellement un point/une tuile ou un objet.

<a name="uo-clientrequesttiletarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clientrequesttiletarget-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-clientrequesttiletarget-comportement"></a>
### Comportement

- Le résultat précédent de ce runtime est réinitialisé. La commande revient immédiatement, sans attendre un clic.
- Le résultat se lit ClientTargetResponse après WaitForClientTargetResponse ou ClientTargetResponsePresent.
- L'arrêt d'une procédure en cours supprime la portée qui lui appartient dans la trame la plus proche. Si une autre requête a déjà remplacé le curseur, son annulation n'est pas affectée.
- Un réticule de l’interface client ne peut pas être utilisé simultanément pour deux sélections manuelles indépendantes. Ne démarrez pas une nouvelle demande tant que la précédente n'a pas été traitée.

<a name="uo-clientrequesttiletarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientrequesttiletarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="uo-clientrequesttiletarget-1-lire-les-coordonnées-de-la-tuile-sélectionnée---script-direct"></a>
#### 1. Lire les coordonnées de la tuile sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- résultat[1] - graphic, résultat[2]/[3]/[4] - X/Y/Z. La tuile monde serial a un résultat[0] égal à 0.
- Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche statique dans ce tableau.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequesttiletarget-2-enregistrer-les-coordonnées-de-la-cellule-sélectionnée---fonction-script"></a>
#### 2. Enregistrer les coordonnées de la cellule sélectionnée - fonction script

**Paramètres et déroulement de l’exécution :**

- Pour la cellule, X/Y/Z sont dans les champs 2/3/4. Chaînes de magasins mondiaux ; graphic et serial ne remplacent pas ici les coordonnées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="uo-clientrequesttiletarget-3-abandonner-la-sélection-de-cellule-locale---classe-de-script"></a>
#### 3. Abandonner la sélection de cellule locale - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget remplace le curseur local. La présence d'un rappel après annulation ne signifie pas la présence d'une sélection réussie.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientrequesttiletarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](FR-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienttargetresponse"></a>
## UO.ClientTargetResponse

[Українська](UO-Topic-targeting#uo-clienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponse) · [English](EN-UO-Topic-targeting#uo-clienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponse)

<a name="uo-clienttargetresponse-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ClientTargetResponse();
```

Copie le résultat du dernier ClientRequest* local dans un tableau.

<a name="uo-clienttargetresponse-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clienttargetresponse-valeur-de-retour"></a>
### Valeur de retour

Tableau de cinq int : [0]=serial objet (0 près du sol/statique), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Un tableau vide est renvoyé avant la sélection, après avoir été réinitialisé par une nouvelle requête, ou lors d'une annulation ou d'une sélection inappropriée. Manquant hue, carte, index de couche statique et attribut terrestre/statique. Ce n'est pas un objet avec des champs nommés.

<a name="uo-clienttargetresponse-comportement"></a>
### Comportement

- La lecture ne consomme pas le résultat : il peut être relu. Le nouveau ClientRequest* le remplace.
- Vérifiez toujours ArrayLength(result)=5 avant d'accéder aux index.

<a name="uo-clienttargetresponse-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clienttargetresponse-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponse-1-sélectionnez-un-élément-ou-un-personnage---script-direct"></a>
#### 1. Sélectionnez un élément ou un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- 5000 — cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le résultat précédent.
- Un tableau de cinq champs indique l'objet sélectionné. result[0] est serial, pas type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponse-2-lire-les-coordonnées-de-la-tuile-sélectionnée---fonction-script"></a>
#### 2. Lire les coordonnées de la tuile sélectionnée - fonction script

**Paramètres et déroulement de l’exécution :**

- résultat[1] - graphic, résultat[2]/[3]/[4] - X/Y/Z. La tuile monde serial a un résultat[0] égal à 0.
- Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche statique dans ce tableau.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponse-3-cancel-est-une-réponse-mais-pas-un-objet---classe-de-script"></a>
#### 3. Cancel est une réponse, mais pas un objet - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget annule la sélection locale ; le rappel renvoie un résultat vide.
- ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas au résultat[0] sans vérifier la longueur.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienttargetresponse-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](FR-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[Українська](UO-Topic-targeting#uo-clienttargetresponsepresent) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponsepresent) · [English](EN-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponsepresent) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponsepresent) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponsepresent)

<a name="uo-clienttargetresponsepresent-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Vérifie si une réponse a été reçue à la dernière demande de sélection locale.

<a name="uo-clienttargetresponsepresent-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clienttargetresponsepresent-valeur-de-retour"></a>
### Valeur de retour

int 1 — le rappel a déjà répondu, y compris l'annulation ; 0 - la nouvelle sélection n'est pas encore terminée. La valeur 1 ne garantit pas l'existence de l'objet : lorsqu'elle est annulée, ClientTargetResponse renvoie un Array vide.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-clienttargetresponsepresent-comportement"></a>
### Comportement

- N'indique pas la présence d'un viseur de serveur et ne décrit pas la file d'attente WaitTarget.
- La lecture du résultat ne réinitialise pas ce flag ; il est réinitialisé au prochain ClientRequest*.

<a name="uo-clienttargetresponsepresent-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clienttargetresponsepresent-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponsepresent-1-annuler-est-une-réponse-mais-pas-un-objet--script-simple"></a>
#### 1. Annuler est une réponse, mais pas un objet – script simple

**Paramètres et déroulement de l’exécution :**

- CancelTarget annule la sélection locale ; le rappel renvoie un résultat vide.
- ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas au résultat[0] sans vérifier la longueur.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponsepresent-2-vérifier-létat-de-préparation-après-avoir-sélectionné-un-objet---fonction-de-script"></a>
#### 2. Vérifier l'état de préparation après avoir sélectionné un objet - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'état de préparation de la réponse et son contenu sont vérifiés. L'attribut 1 n'est pas l'objet serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="uo-clienttargetresponsepresent-3-sondage-sur-létat-de-préparation-à-la-sélection-de-cellules---classe-de-script"></a>
#### 3. Sondage sur l'état de préparation à la sélection de cellules - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'interrogation est limitée à cinq secondes. S'il n'y a pas de réponse, le curseur est annulé ; Les champs X/Y/Z sont lus uniquement à partir de la réponse complète.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienttargetresponsepresent-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](FR-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswaittargetactive"></a>
## UO.IsWaitTargetActive

[Українська](UO-Topic-targeting#uo-iswaittargetactive) · [Русский](RU-UO-Topic-targeting#uo-iswaittargetactive) · [English](EN-UO-Topic-targeting#uo-iswaittargetactive) · [Deutsch](DE-UO-Topic-targeting#uo-iswaittargetactive) · [Français](FR-UO-Topic-targeting#uo-iswaittargetactive) · [Italiano](IT-UO-Topic-targeting#uo-iswaittargetactive) · [Español](ES-UO-Topic-targeting#uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-iswaittargetactive) · [日本語](JA-UO-Topic-targeting#uo-iswaittargetactive) · [한국어](KO-UO-Topic-targeting#uo-iswaittargetactive)

<a name="uo-iswaittargetactive-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.IsWaitTargetActive();
```

Vérifie si les réponses préparées restent dans la file d'attente cible.

<a name="uo-iswaittargetactive-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-iswaittargetactive-valeur-de-retour"></a>
### Valeur de retour

int 1 - il y a une cible différée non annulée d'un objet, d'une tuile ou une annulation de la prochaine vue ; 0 - la file d'attente est vide. Il ne s'agit pas d'avoir un curseur ouvert ; pour le curseur, utilisez TargetPresent/Targeting.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-iswaittargetactive-comportement"></a>
### Comportement

- La file d'attente entière du client est lue. Si plusieurs procédures s'exécutent simultanément, les réponses de chacune d'elles sont prises en compte.
- Zéro signifie simplement qu’aucune réponse n’est en attente. Il ne confirme pas l'utilisation réussie d'une compétence ou d'un sort sur le serveur.

<a name="uo-iswaittargetactive-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-iswaittargetactive-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-iswaittargetactive-1-préparation-du-chèque---script-direct"></a>
#### 1. Préparation du chèque - script direct

**Paramètres et déroulement de l’exécution :**

- Après WaitTargetSelf et avant la cible du serveur 1 est attendue.
- CancelWaitTarget efface la file d'attente ; le test suivant donne 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="uo-iswaittargetactive-2-attendre-sans-relâche-que-la-réponse-soit-dépensée---fonction-de-script"></a>
#### 2. Attendre sans relâche que la réponse soit dépensée - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le contrôle n'a aucun paramètre. UO.Wait=50 ms, attentes maximales de 20.
- Si la réponse demeure, elle est annulée. Ajoutez une vérification du résultat de l'action du serveur séparément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswaittargetactive-3-afficher-la-différence-entre-la-file-dattente-et-la-vue---classe-de-script"></a>
#### 3. Afficher la différence entre la file d'attente et la vue - classe de script

**Paramètres et déroulement de l’exécution :**

- La première ligne montre les réponses différées, la seconde l'état de la vue.
- Une file d'attente sans curseur et un curseur sans file d'attente sont possibles ; ces valeurs ne sont pas interchangeables.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswaittargetactive-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](FR-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttarget"></a>
## UO.LastTarget

[Українська](UO-Topic-targeting#uo-lasttarget) · [Русский](RU-UO-Topic-targeting#uo-lasttarget) · [English](EN-UO-Topic-targeting#uo-lasttarget) · [Deutsch](DE-UO-Topic-targeting#uo-lasttarget) · [Français](FR-UO-Topic-targeting#uo-lasttarget) · [Italiano](IT-UO-Topic-targeting#uo-lasttarget) · [Español](ES-UO-Topic-targeting#uo-lasttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttarget) · [日本語](JA-UO-Topic-targeting#uo-lasttarget) · [한국어](KO-UO-Topic-targeting#uo-lasttarget)

<a name="uo-lasttarget-signatures-c"></a>
### Signatures C#

```csharp
int UO.LastTarget();
```

Lit serial du dernier objet cible enregistré.

<a name="uo-lasttarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-lasttarget-valeur-de-retour"></a>
### Valeur de retour

int - serial/ID, pas type et non bool. 0 signifie l'absence d'un but-objet ; le sol et le statique ont également serial 0, bien que les coordonnées puissent être stockées. Tous les bits 32 sont conservés. Pour rechercher un ID non nul, utilisez != 0, pas > 0, ou == true.

<a name="uo-lasttarget-comportement"></a>
### Comportement

- Aucun paramètre. N'allume pas le viseur, ne sélectionne pas de nouvelle cible, n'attaque pas et n'envoie pas de paquets. LastTarget est différent de LastAttack et LastStatus. Le choix normal self ne remplace pas la dernière cible ; un ClientMarkChar explicite peut le changer.
- À SetEntity l'Entity.X/Y connue est préservée ; pour un élément dans un conteneur, il peut s'agir des coordonnées du contenu. SetLand/SetStatic sauvegarde le monde X/Y du point sélectionné. Le mouvement/suppression ultérieur de l'objet ne modifie pas les coordonnées enregistrées. Pour la position actuelle, utilisez GetX/GetY(serial).
- Clear and World.Clear enregistrement clair, y compris lorsque les scripts sont enregistrés. Les serial inconnus dans un cadre explicite n'héritent pas des X/Y précédents : ils deviennent 0. Cela ne garantit pas que la cible existe sur le serveur.
- La lecture de serial et X/Y par des commandes distinctes n'est pas atomique. Pour l'objet cible LastTile stocke le réseau X/Y=65535 ; il ne s'agit pas d'une position d'objet enregistrée. Pour la terre/statique LastTile(1)/(2), lisez X/Y sélectionné. lasttarget sans parenthèses est une valeur active intégrée à moins qu'elle ne soit remplacée par une variable.
- World.Clear appelle ClearWorldState : réinitialise le rappel actif, la cible enregistrée et le paquet de relecture. Une réinitialisation normale enregistre l'historique. Le TargetLast interne envoie le paquet stocké uniquement à la cible du serveur actif ; sans historique ou pour un rappel local, il n'envoie rien et enregistre la cible. Un rappel client actif reçoit null une fois en guise d'annulation : ClientTargetResponsePresent devient 1 lorsque la réponse est vide. Une sélection terminée n'est plus notifiée.

<a name="uo-lasttarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-lasttarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="uo-lasttarget-1-lire-la-valeur-stockée---script-direct"></a>
#### 1. Lire la valeur stockée - script direct

**Paramètres et déroulement de l’exécution :**

- la valeur est le seul résultat de la commande ; HEX affiche ID, Convert.ToString est la coordonnée. L'appel ne sélectionne rien.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lasttarget-2-comparez-la-position-enregistrée-et-actuelle---fonction-de-script"></a>
#### 2. Comparez la position enregistrée et actuelle - fonction de script

**Paramètres et déroulement de l’exécution :**

- id - enregistré serial. Exists vérifie la présence d'un objet avant GetX/GetY. Les coordonnées enregistrées et celles actuelles peuvent différer. Avec serial=0 l'exemple imprime le point sélectionné, mais 0 lui-même ne prouve pas que le point a été sélectionné.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttarget-3-assistant-complet-readtargetvalue---classe-de-script"></a>
#### 3. Assistant complet ReadTargetValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum/maximum spécifie la plage acceptable du résultat de l'assistant, pas les paramètres API. L'assistant est complètement défini ; -1 est son propre signe de sortie de portée. Pour ID, la vérification stocke tout serial non nul, y compris le bit le plus significatif, au lieu de la plage.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttargetx"></a>
## UO.LastTargetX

[Українська](UO-Topic-targeting#uo-lasttargetx) · [Русский](RU-UO-Topic-targeting#uo-lasttargetx) · [English](EN-UO-Topic-targeting#uo-lasttargetx) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargetx) · [Français](FR-UO-Topic-targeting#uo-lasttargetx) · [Italiano](IT-UO-Topic-targeting#uo-lasttargetx) · [Español](ES-UO-Topic-targeting#uo-lasttargetx) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargetx) · [日本語](JA-UO-Topic-targeting#uo-lasttargetx) · [한국어](KO-UO-Topic-targeting#uo-lasttargetx)

<a name="uo-lasttargetx-signatures-c"></a>
### Signatures C#

```csharp
int UO.LastTargetX();
```

Lit la coordonnée X enregistrée lorsque la dernière cible a été sélectionnée.

<a name="uo-lasttargetx-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-lasttargetx-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée enregistrée de X, pas un pixel de l'écran. Avant/après Effacer ou pour un objet inconnu - 0 ; la coordonnée réelle 0 est également acceptable. Ce n'est pas bool. Pour le sol/statique, cela fonctionne également avec LastTarget()=0.

<a name="uo-lasttargetx-comportement"></a>
### Comportement

- Aucun paramètre. N'allume pas le viseur, ne sélectionne pas de nouvelle cible, n'attaque pas et n'envoie pas de paquets. LastTarget est différent de LastAttack et LastStatus. Le choix normal self ne remplace pas la dernière cible ; un ClientMarkChar explicite peut le changer.
- À SetEntity l'Entity.X/Y connue est préservée ; pour un élément dans un conteneur, il peut s'agir des coordonnées du contenu. SetLand/SetStatic sauvegarde le monde X/Y du point sélectionné. Le mouvement/suppression ultérieur de l'objet ne modifie pas les coordonnées enregistrées. Pour la position actuelle, utilisez GetX/GetY(serial).
- Clear and World.Clear enregistrement clair, y compris lorsque les scripts sont enregistrés. Les serial inconnus dans un cadre explicite n'héritent pas des X/Y précédents : ils deviennent 0. Cela ne garantit pas que la cible existe sur le serveur.
- La lecture de serial et X/Y par des commandes distinctes n'est pas atomique. Pour l'objet cible LastTile stocke le réseau X/Y=65535 ; il ne s'agit pas d'une position d'objet enregistrée. Pour la terre/statique LastTile(1)/(2), lisez X/Y sélectionné. lasttarget sans parenthèses est une valeur active intégrée à moins qu'elle ne soit remplacée par une variable.
- World.Clear appelle ClearWorldState : réinitialise le rappel actif, la cible enregistrée et le paquet de relecture. Une réinitialisation normale enregistre l'historique. Le TargetLast interne envoie le paquet stocké uniquement à la cible du serveur actif ; sans historique ou pour un rappel local, il n'envoie rien et enregistre la cible. Un rappel client actif reçoit null une fois en guise d'annulation : ClientTargetResponsePresent devient 1 lorsque la réponse est vide. Une sélection terminée n'est plus notifiée.

<a name="uo-lasttargetx-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-lasttargetx-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="uo-lasttargetx-1-lire-la-valeur-stockée---script-direct"></a>
#### 1. Lire la valeur stockée - script direct

**Paramètres et déroulement de l’exécution :**

- la valeur est le seul résultat de la commande ; HEX affiche ID, Convert.ToString est la coordonnée. L'appel ne sélectionne rien.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargetx-2-comparez-la-position-enregistrée-et-actuelle---fonction-de-script"></a>
#### 2. Comparez la position enregistrée et actuelle - fonction de script

**Paramètres et déroulement de l’exécution :**

- id - enregistré serial. Exists vérifie la présence d'un objet avant GetX/GetY. Les coordonnées enregistrées et celles actuelles peuvent différer. Avec serial=0 l'exemple imprime le point sélectionné, mais 0 lui-même ne prouve pas que le point a été sélectionné.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttargetx-3-assistant-complet-readtargetvalue---classe-de-script"></a>
#### 3. Assistant complet ReadTargetValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum/maximum spécifie la plage acceptable du résultat de l'assistant, pas les paramètres API. L'assistant est complètement défini ; -1 est son propre signe de sortie de portée. Pour ID, la vérification stocke tout serial non nul, y compris le bit le plus significatif, au lieu de la plage.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttargetx-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](FR-Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttargety"></a>
## UO.LastTargetY

[Українська](UO-Topic-targeting#uo-lasttargety) · [Русский](RU-UO-Topic-targeting#uo-lasttargety) · [English](EN-UO-Topic-targeting#uo-lasttargety) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargety) · [Français](FR-UO-Topic-targeting#uo-lasttargety) · [Italiano](IT-UO-Topic-targeting#uo-lasttargety) · [Español](ES-UO-Topic-targeting#uo-lasttargety) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargety) · [日本語](JA-UO-Topic-targeting#uo-lasttargety) · [한국어](KO-UO-Topic-targeting#uo-lasttargety)

<a name="uo-lasttargety-signatures-c"></a>
### Signatures C#

```csharp
int UO.LastTargetY();
```

Lit la coordonnée Y enregistrée lorsque la dernière cible a été sélectionnée.

<a name="uo-lasttargety-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-lasttargety-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée enregistrée de Y, pas un pixel de l'écran. Avant/après Effacer ou pour un objet inconnu - 0 ; la coordonnée réelle 0 est également acceptable. Ce n'est pas bool. Pour le sol/statique, cela fonctionne également avec LastTarget()=0.

<a name="uo-lasttargety-comportement"></a>
### Comportement

- Aucun paramètre. N'allume pas le viseur, ne sélectionne pas de nouvelle cible, n'attaque pas et n'envoie pas de paquets. LastTarget est différent de LastAttack et LastStatus. Le choix normal self ne remplace pas la dernière cible ; un ClientMarkChar explicite peut le changer.
- À SetEntity l'Entity.X/Y connue est préservée ; pour un élément dans un conteneur, il peut s'agir des coordonnées du contenu. SetLand/SetStatic sauvegarde le monde X/Y du point sélectionné. Le mouvement/suppression ultérieur de l'objet ne modifie pas les coordonnées enregistrées. Pour la position actuelle, utilisez GetX/GetY(serial).
- Clear and World.Clear enregistrement clair, y compris lorsque les scripts sont enregistrés. Les serial inconnus dans un cadre explicite n'héritent pas des X/Y précédents : ils deviennent 0. Cela ne garantit pas que la cible existe sur le serveur.
- La lecture de serial et X/Y par des commandes distinctes n'est pas atomique. Pour l'objet cible LastTile stocke le réseau X/Y=65535 ; il ne s'agit pas d'une position d'objet enregistrée. Pour la terre/statique LastTile(1)/(2), lisez X/Y sélectionné. lasttarget sans parenthèses est une valeur active intégrée à moins qu'elle ne soit remplacée par une variable.
- World.Clear appelle ClearWorldState : réinitialise le rappel actif, la cible enregistrée et le paquet de relecture. Une réinitialisation normale enregistre l'historique. Le TargetLast interne envoie le paquet stocké uniquement à la cible du serveur actif ; sans historique ou pour un rappel local, il n'envoie rien et enregistre la cible. Un rappel client actif reçoit null une fois en guise d'annulation : ClientTargetResponsePresent devient 1 lorsque la réponse est vide. Une sélection terminée n'est plus notifiée.

<a name="uo-lasttargety-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-lasttargety-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="uo-lasttargety-1-lire-la-valeur-stockée---script-direct"></a>
#### 1. Lire la valeur stockée - script direct

**Paramètres et déroulement de l’exécution :**

- la valeur est le seul résultat de la commande ; HEX affiche ID, Convert.ToString est la coordonnée. L'appel ne sélectionne rien.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargety-2-comparez-la-position-enregistrée-et-actuelle---fonction-de-script"></a>
#### 2. Comparez la position enregistrée et actuelle - fonction de script

**Paramètres et déroulement de l’exécution :**

- id - enregistré serial. Exists vérifie la présence d'un objet avant GetX/GetY. Les coordonnées enregistrées et celles actuelles peuvent différer. Avec serial=0 l'exemple imprime le point sélectionné, mais 0 lui-même ne prouve pas que le point a été sélectionné.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttargety-3-assistant-complet-readtargetvalue---classe-de-script"></a>
#### 3. Assistant complet ReadTargetValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum/maximum spécifie la plage acceptable du résultat de l'assistant, pas les paramètres API. L'assistant est complètement défini ; -1 est son propre signe de sortie de portée. Pour ID, la vérification stocke tout serial non nul, y compris le bit le plus significatif, au lieu de la plage.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttargety-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](FR-Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lasttile"></a>
## UO.LastTile

[Українська](UO-Topic-targeting#uo-lasttile) · [Русский](RU-UO-Topic-targeting#uo-lasttile) · [English](EN-UO-Topic-targeting#uo-lasttile) · [Deutsch](DE-UO-Topic-targeting#uo-lasttile) · [Français](FR-UO-Topic-targeting#uo-lasttile) · [Italiano](IT-UO-Topic-targeting#uo-lasttile) · [Español](ES-UO-Topic-targeting#uo-lasttile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttile) · [日本語](JA-UO-Topic-targeting#uo-lasttile) · [한국어](KO-UO-Topic-targeting#uo-lasttile)

<a name="uo-lasttile-signatures-c"></a>
### Signatures C#

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

Lit la dernière cible de tuile enregistrée.

<a name="uo-lasttile-paramètres"></a>
### Paramètres

- `index` - Facultatif int 0..3 : 0=graphic, 1=X, 2=Y, 3=Z. Hors de portée - 0. Sans index, la ligne de l'enregistrement entier est renvoyée.

<a name="uo-lasttile-valeur-de-retour"></a>
### Valeur de retour

Sans arguments string "graphic X Y Z" avec champs décimaux ; avec index - int d'un champ. L'entrée manquante/courte est complétée par des zéros.

<a name="uo-lasttile-comportement"></a>
### Comportement

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un vrai graphic/coordonnée ou aucun champ.
- La commande lit uniquement la cible de tuile enregistrée ; ne crée pas de cible et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise une vérification de présence d'enregistrement distincte.

<a name="uo-lasttile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-lasttile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="uo-lasttile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la dernière cible de tuile enregistrée.

```csharp
UO.Print(UO.LastTile());
```

<a name="uo-lasttile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un vrai graphic/coordonnée ou aucun champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="uo-lasttile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La commande lit uniquement la cible de tuile enregistrée ; ne crée pas de cible et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise une vérification de présence d'enregistrement distincte.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lasttile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](FR-Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](FR-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](FR-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**Paramètres:** `index` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](FR-Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](FR-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-target"></a>
## UO.Target

[Українська](UO-Topic-targeting#uo-target) · [Русский](RU-UO-Topic-targeting#uo-target) · [English](EN-UO-Topic-targeting#uo-target) · [Deutsch](DE-UO-Topic-targeting#uo-target) · [Français](FR-UO-Topic-targeting#uo-target) · [Italiano](IT-UO-Topic-targeting#uo-target) · [Español](ES-UO-Topic-targeting#uo-target) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-target) · [日本語](JA-UO-Topic-targeting#uo-target) · [한국어](KO-UO-Topic-targeting#uo-target)

<a name="uo-target-signatures-c"></a>
### Signatures C#

```csharp
void UO.Target();
void UO.Target(object? @object);
void UO.Target(object? targetKey, object? target);
void UO.Target(object? targetKey, object? target, object? targetType, object? @type, object? x, object? y, object? z);
```

Annule/définit la cible attendue ou envoie un paquet cible explicite.

<a name="uo-target-paramètres"></a>
### Paramètres

- `object` — Un argument : serial/alias est placé via WaitTargetObject. Sans arguments - CancelTarget.
- `targetKey` — Dans les formes 2/7 des arguments int de la requête cible ID, généralement UO.TargetID(). Il est transmis directement dans le package et ne nécessite aucune pression sur une touche.
- `target` — Formulaire 2 : serial/alias ou "lasttile". Forme 7 : objet serial ; "ground" laisse serial=0.
- `targetType` - Formulaire 7 uniquement : cible de type de protocole, généralement objet 0, tuile 1. Réductible à byte.
- `type` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.
- `x` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.
- `y` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.
- `z` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.

<a name="uo-target-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-target-comportement"></a>
### Comportement

- Les formulaires sans argument suivent ExecuteLegacyManualAlias et contrôlent la file d'attente. Les formulaires 2/7 appellent Target directement et envoient Send_TargetObject, pas la file d'attente de la cible suivante.
- Sous la forme 2, « lasttile » prend le graphic/X/Y/Z de la tuile cible stockée ; son absence affiche un message. Un alias d'objet inconnu affiche également un message. La forme 7 avec targetType=0 tente de résoudre serial ; les autres types laissent serial=0.
- Bridge.Target ne vérifie pas le curseur/correspondance actif targetKey ; passer le courant ID. N'utilisez pas l'ancienne clé de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.
- Les formes explicites des arguments 2/7 envoient le paquet directement : le serial négatif devient 0, targetKey est réduit à uint ; cette branche n'efface pas le curseur/la file d'attente locale ni ne met à jour TicksTarget. TargetToObject/TargetToTile utilisent un chemin différent pour la visée active du client.

<a name="uo-target-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-target-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="uo-target-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Annule/définit la cible attendue ou envoie un paquet cible explicite.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="uo-target-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les formulaires sans argument suivent ExecuteLegacyManualAlias et contrôlent la file d'attente. Les formulaires 2/7 appellent Target directement et envoient Send_TargetObject, pas la file d'attente de la cible suivante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-target-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge.Target ne vérifie pas le curseur/correspondance actif targetKey ; passer le courant ID. N'utilisez pas l'ancienne clé de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-target-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-target-uotarget--uotarget"></a>
#### `UO.Target()` — `UO.Target()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](FR-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="uo-target-uotargetobject--uotargetany"></a>
#### `UO.Target(object)` — `UO.Target(Any)`

**Paramètres:** `object` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](FR-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="uo-target-uotargettargetkey-target--uotargetanyany"></a>
#### `UO.Target(targetKey, target)` — `UO.Target(Any,Any)`

**Paramètres:** `targetKey` (Any), `target` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](FR-Runtime-Helpers-B#helper-b83d8e306a5bf074).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](FR-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](FR-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a name="uo-target-uotargettargetkey-target-targettype-type-x-y-z--uotargetanyanyanyanyanyanyany"></a>
#### `UO.Target(targetKey, target, targetType, type, x, y, z)` — `UO.Target(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `targetKey` (Any), `target` (Any), `targetType` (Any), `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](FR-Runtime-Helpers-0#helper-0b33b8a261f4e332).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](FR-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetbyresource"></a>
## UO.TargetByResource

[Українська](UO-Topic-targeting#uo-targetbyresource) · [Русский](RU-UO-Topic-targeting#uo-targetbyresource) · [English](EN-UO-Topic-targeting#uo-targetbyresource) · [Deutsch](DE-UO-Topic-targeting#uo-targetbyresource) · [Français](FR-UO-Topic-targeting#uo-targetbyresource) · [Italiano](IT-UO-Topic-targeting#uo-targetbyresource) · [Español](ES-UO-Topic-targeting#uo-targetbyresource) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetbyresource) · [日本語](JA-UO-Topic-targeting#uo-targetbyresource) · [한국어](KO-UO-Topic-targeting#uo-targetbyresource)

<a name="uo-targetbyresource-signatures-c"></a>
### Signatures C#

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

Recherche un élément à graphic, prépare une cible donnée et utilise l'élément trouvé.

<a name="uo-targetbyresource-paramètres"></a>
### Paramètres

- `objID` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `resource` — Graphique/type d'élément à rechercher, ResolveType autorisé ; ce n'est pas le numéro du champ ressource de Pascal API.

<a name="uo-targetbyresource-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-targetbyresource-comportement"></a>
### Comportement

- Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si trouvé != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).
- Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n’envoie pas de paquet de ressource-cible distinct ; scope=0 sélectionne les éléments avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est passé à bridge, mais cette branche scope0 elle-même utilise RootContainer.

<a name="uo-targetbyresource-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-targetbyresource-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche un élément à graphic, prépare une cible donnée et utilise l'élément trouvé.

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si trouvé != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetbyresource-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n’envoie pas de paquet de ressource-cible distinct ; scope=0 sélectionne les éléments avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est passé à bridge, mais cette branche scope0 elle-même utilise RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetbyresource-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**Paramètres:** `objID` (Any), `resource` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](FR-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetid"></a>
## UO.TargetID

[Українська](UO-Topic-targeting#uo-targetid) · [Русский](RU-UO-Topic-targeting#uo-targetid) · [English](EN-UO-Topic-targeting#uo-targetid) · [Deutsch](DE-UO-Topic-targeting#uo-targetid) · [Français](FR-UO-Topic-targeting#uo-targetid) · [Italiano](IT-UO-Topic-targeting#uo-targetid) · [Español](ES-UO-Topic-targeting#uo-targetid) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetid) · [日本語](JA-UO-Topic-targeting#uo-targetid) · [한국어](KO-UO-Topic-targeting#uo-targetid)

<a name="uo-targetid-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.TargetID();
```

Lit l'ID du curseur cible actuel.

<a name="uo-targetid-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-targetid-valeur-de-retour"></a>
### Valeur de retour

int - 32 bit ID du curseur, pas serial du dernier objet. S'il n'y a pas de curseur, 0 est renvoyé. Si le bit de poids fort est activé, int est négatif ; Int2Hex sauvegarde ses bits. Le réel cursorID=0 et la portée locale peuvent également donner 0 : vérifiez TargetPresent pour l'activité. Dans ce client, la substitution spéciale non nulle du nul ID n'est pas utilisée.

<a name="uo-targetid-comportement"></a>
### Comportement

- LastTarget/GetSerial("lasttarget") fait référence à l'objet sélectionné, TargetID fait référence à la requête cible. Ces valeurs ne peuvent pas être remplacées les unes par les autres.

<a name="uo-targetid-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-targetid-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetid-1-imprimer-id-du-curseur-actif---script-direct"></a>
#### 1. Imprimer ID du curseur actif - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- Int2Hex vous permet de voir tous les bits de ID, y compris le bit le plus significatif.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetid-2-distinguer-deux-types-id---fonction-de-script"></a>
#### 2. Distinguer deux types ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- curseur — ID de la vue, object — serial de l'objet.
- Dans TargetToObject, object est passé, pas le curseur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="uo-targetid-3-vérification-après-attente---classe-de-script"></a>
#### 3. Vérification après attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- 1000 — délai d'attente en millisecondes.
- Le signe d'occurrence est le résultat WaitForTarget ; Le signe du curseur n'est pas vérifié pour cela.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetid-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](FR-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targetpresent"></a>
## UO.TargetPresent

[Українська](UO-Topic-targeting#uo-targetpresent) · [Русский](RU-UO-Topic-targeting#uo-targetpresent) · [English](EN-UO-Topic-targeting#uo-targetpresent) · [Deutsch](DE-UO-Topic-targeting#uo-targetpresent) · [Français](FR-UO-Topic-targeting#uo-targetpresent) · [Italiano](IT-UO-Topic-targeting#uo-targetpresent) · [Español](ES-UO-Topic-targeting#uo-targetpresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetpresent) · [日本語](JA-UO-Topic-targeting#uo-targetpresent) · [한국어](KO-UO-Topic-targeting#uo-targetpresent)

<a name="uo-targetpresent-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.TargetPresent();
```

Vérifie un curseur de sélection de cible actif dans le client.

<a name="uo-targetpresent-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-targetpresent-valeur-de-retour"></a>
### Valeur de retour

int 1 - TargetManager.IsTargeting installé ; 0 - aucun curseur actif. La cible de rappel locale est également prise en compte. Ce n'est pas serial ou l'état de file d'attente WaitTarget.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-targetpresent-comportement"></a>
### Comportement

- Lit l'état une fois ; n'attend pas que le curseur apparaisse.
- Pour attendre un réticule du serveur après une action de jeu, utilisez WaitForTarget. Pour le résultat du local ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targetpresent-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-targetpresent-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.TargetPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetpresent-1-afficher-létat---script-direct"></a>
#### 1. Afficher l'état - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- 1 ou 0 s'affiche.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

<a name="uo-targetpresent-2-annuler-le-curseur-ouvert---fonction-de-script"></a>
#### 2. Annuler le curseur ouvert - fonction de script

**Paramètres et déroulement de l’exécution :**

- La condition est vérifiée par le curseur actif.
- CancelTarget dans ce client efface également les réponses préparées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetpresent-3-après-avoir-demandé-une-action-de-jeu---classe-de-script"></a>
#### 3. Après avoir demandé une action de jeu - classe de script

**Paramètres et déroulement de l’exécution :**

- UseSkill demande la compétence, WaitForTarget attend jusqu'à 3000 ms.
- TargetToObject répond uniquement à la cible du serveur actif ; S'il y a un délai d'attente, la branche n'est pas exécutée.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targetpresent-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-targetpresent-uotargetpresent--uotargetpresent"></a>
#### `UO.TargetPresent()` — `UO.TargetPresent()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-08fc82ffa4885afa).
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](FR-Runtime-Helpers-9#helper-9b373f1db195c12b): `IsTargeting()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettoobject"></a>
## UO.TargetToObject

[Українська](UO-Topic-targeting#uo-targettoobject) · [Русский](RU-UO-Topic-targeting#uo-targettoobject) · [English](EN-UO-Topic-targeting#uo-targettoobject) · [Deutsch](DE-UO-Topic-targeting#uo-targettoobject) · [Français](FR-UO-Topic-targeting#uo-targettoobject) · [Italiano](IT-UO-Topic-targeting#uo-targettoobject) · [Español](ES-UO-Topic-targeting#uo-targettoobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoobject) · [日本語](JA-UO-Topic-targeting#uo-targettoobject) · [한국어](KO-UO-Topic-targeting#uo-targettoobject)

<a name="uo-targettoobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.TargetToObject(object? objID);
```

Répond immédiatement à un objet serial cible de serveur déjà actif.

<a name="uo-targettoobject-paramètres"></a>
### Paramètres

- `objID` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, vérifiez Exists ; un alias non résolu donne serial 0.

<a name="uo-targettoobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-targettoobject-comportement"></a>
### Comportement

- Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Les ClientRequest* locaux et autres vues de rappel ne sont pas traités par cette commande.
- Le serveur détermine si la cible est valide. Pour un serial saturé de mémoire, ID est envoyé avec zéro champ graphique/coordonnée.

<a name="uo-targettoobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-targettoobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TargetToObject");
UO.TargetToObject("self");
```

<a name="uo-targettoobject-1-répondre-à-open-sight---script-direct"></a>
#### 1. Répondre à open Sight - script direct

**Paramètres et déroulement de l’exécution :**

- Les paramètres définissent le personnage lui-même.
- Rien n’est ajouté à la future file d’attente des portées.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-2-attendez-dabord-la-vue---fonction-de-script"></a>
#### 2. Attendez d'abord la vue - fonction de script

**Paramètres et déroulement de l’exécution :**

- 3000 — attente maximale en millisecondes ; L'action qui a demandé la vue doit être effectuée préalablement.
- La commande n'est appelée qu'après l'apparition du viseur ; l'action du jeu peut alors se terminer par une panne du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-3-vérifier-la-réponse-différée---classe-de-script"></a>
#### 3. Vérifier la réponse différée - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget ferme l'ancien viseur et efface la file d'attente.
- En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 à moins qu'un autre script ne la modifie.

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
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettoobject-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-targettoobject-uotargettoobjectobjid--uotargettoobjectany"></a>
#### `UO.TargetToObject(objID)` — `UO.TargetToObject(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a5d9c9fbd6ef904b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](FR-Runtime-Helpers-A#helper-a85a2a8befb4e862): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettotile"></a>
## UO.TargetToTile

[Українська](UO-Topic-targeting#uo-targettotile) · [Русский](RU-UO-Topic-targeting#uo-targettotile) · [English](EN-UO-Topic-targeting#uo-targettotile) · [Deutsch](DE-UO-Topic-targeting#uo-targettotile) · [Français](FR-UO-Topic-targeting#uo-targettotile) · [Italiano](IT-UO-Topic-targeting#uo-targettotile) · [Español](ES-UO-Topic-targeting#uo-targettotile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettotile) · [日本語](JA-UO-Topic-targeting#uo-targettotile) · [한국어](KO-UO-Topic-targeting#uo-targettotile)

<a name="uo-targettotile-signatures-c"></a>
### Signatures C#

```csharp
void UO.TargetToTile(object? tile, object? x, object? y, object? z);
```

Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.

<a name="uo-targettotile-paramètres"></a>
### Paramètres

- `tile` - Tuile Graphique/type, 0..65535, pas serial. Zéro indique une cible de coordonnées sans graphiques spécifiés.
- `x` — Coordonnée du monde X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `y` — Coordonnée Y du monde sur la carte actuelle, 0..65535.
- `z` - Hauteur du point de jeu, pour une cible réseau, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

<a name="uo-targettotile-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-targettotile-comportement"></a>
### Comportement

- Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Les ClientRequest* locaux et autres vues de rappel ne sont pas traités par cette commande.
- Une cible avec graphic=0 nécessite un réticule ; Le viseur d'objet n'accepte pas le sol.

<a name="uo-targettotile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-targettotile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TargetToTile");
UO.TargetToTile(0x0CCA, 1445, 1690, 0);
```

<a name="uo-targettotile-1-répondre-à-open-sight---script-direct"></a>
#### 1. Répondre à open Sight - script direct

**Paramètres et déroulement de l’exécution :**

- Les paramètres donnent un exemple de point réel : remplacez les coordonnées et graphic par les valeurs souhaitées.
- Rien n’est ajouté à la future file d’attente des portées.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToTile(0x0CCA, 1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-2-attendez-dabord-la-vue---fonction-de-script"></a>
#### 2. Attendez d'abord la vue - fonction de script

**Paramètres et déroulement de l’exécution :**

- 3000 — attente maximale en millisecondes ; L'action qui a demandé la vue doit être effectuée préalablement.
- La commande n'est appelée qu'après l'apparition du viseur ; l'action du jeu peut alors se terminer par une panne du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-3-vérifier-la-réponse-différée---classe-de-script"></a>
#### 3. Vérifier la réponse différée - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget ferme l'ancien viseur et efface la file d'attente.
- En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 à moins qu'un autre script ne la modifie.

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettotile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-targettotile-uotargettotiletile-x-y-z--uotargettotileanyanyanyany"></a>
#### `UO.TargetToTile(tile, x, y, z)` — `UO.TargetToTile(Any,Any,Any,Any)`

**Paramètres:** `tile` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-24ad0fd53c70d6a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](FR-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targettoxyz"></a>
## UO.TargetToXYZ

[Українська](UO-Topic-targeting#uo-targettoxyz) · [Русский](RU-UO-Topic-targeting#uo-targettoxyz) · [English](EN-UO-Topic-targeting#uo-targettoxyz) · [Deutsch](DE-UO-Topic-targeting#uo-targettoxyz) · [Français](FR-UO-Topic-targeting#uo-targettoxyz) · [Italiano](IT-UO-Topic-targeting#uo-targettoxyz) · [Español](ES-UO-Topic-targeting#uo-targettoxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoxyz) · [日本語](JA-UO-Topic-targeting#uo-targettoxyz) · [한국어](KO-UO-Topic-targeting#uo-targettoxyz)

<a name="uo-targettoxyz-signatures-c"></a>
### Signatures C#

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.

<a name="uo-targettoxyz-paramètres"></a>
### Paramètres

- `x` — Coordonnée du monde X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `y` — Coordonnée Y du monde sur la carte actuelle, 0..65535.
- `z` - Hauteur du point de jeu, pour une cible réseau, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

<a name="uo-targettoxyz-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-targettoxyz-comportement"></a>
### Comportement

- Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Les ClientRequest* locaux et autres vues de rappel ne sont pas traités par cette commande.
- Une cible avec graphic=0 nécessite un réticule ; Le viseur d'objet n'accepte pas le sol.

<a name="uo-targettoxyz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-targettoxyz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="uo-targettoxyz-1-répondre-à-open-sight---script-direct"></a>
#### 1. Répondre à open Sight - script direct

**Paramètres et déroulement de l’exécution :**

- Les paramètres donnent un exemple de point réel : remplacez les coordonnées et graphic par les valeurs souhaitées.
- Rien n’est ajouté à la future file d’attente des portées.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-2-attendez-dabord-la-vue---fonction-de-script"></a>
#### 2. Attendez d'abord la vue - fonction de script

**Paramètres et déroulement de l’exécution :**

- 3000 — attente maximale en millisecondes ; L'action qui a demandé la vue doit être effectuée préalablement.
- La commande n'est appelée qu'après l'apparition du viseur ; l'action du jeu peut alors se terminer par une panne du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-3-vérifier-la-réponse-différée---classe-de-script"></a>
#### 3. Vérifier la réponse différée - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget ferme l'ancien viseur et efface la file d'attente.
- En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 à moins qu'un autre script ne la modifie.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targettoxyz-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](FR-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-targeting"></a>
## UO.Targeting

[Українська](UO-Topic-targeting#uo-targeting) · [Русский](RU-UO-Topic-targeting#uo-targeting) · [English](EN-UO-Topic-targeting#uo-targeting) · [Deutsch](DE-UO-Topic-targeting#uo-targeting) · [Français](FR-UO-Topic-targeting#uo-targeting) · [Italiano](IT-UO-Topic-targeting#uo-targeting) · [Español](ES-UO-Topic-targeting#uo-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targeting) · [日本語](JA-UO-Topic-targeting#uo-targeting) · [한국어](KO-UO-Topic-targeting#uo-targeting)

<a name="uo-targeting-signatures-c"></a>
### Signatures C#

```csharp
int UO.Targeting();
```

Vérifie un curseur de sélection de cible actif dans le client.

<a name="uo-targeting-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-targeting-valeur-de-retour"></a>
### Valeur de retour

int 1 - TargetManager.IsTargeting installé ; 0 - aucun curseur actif. La cible de rappel locale est également prise en compte. Ce n'est pas serial ou l'état de file d'attente WaitTarget.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-targeting-comportement"></a>
### Comportement

- Lit l'état une fois ; n'attend pas que le curseur apparaisse.
- Pour attendre un réticule du serveur après une action de jeu, utilisez WaitForTarget. Pour le résultat du local ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targeting-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-targeting-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="uo-targeting-1-afficher-létat---script-direct"></a>
#### 1. Afficher l'état - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- 1 ou 0 s'affiche.

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="uo-targeting-2-annuler-le-curseur-ouvert---fonction-de-script"></a>
#### 2. Annuler le curseur ouvert - fonction de script

**Paramètres et déroulement de l’exécution :**

- La condition est vérifiée par le curseur actif.
- CancelTarget dans ce client efface également les réponses préparées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targeting-3-après-avoir-demandé-une-action-de-jeu---classe-de-script"></a>
#### 3. Après avoir demandé une action de jeu - classe de script

**Paramètres et déroulement de l’exécution :**

- UseSkill demande la compétence, WaitForTarget attend jusqu'à 3000 ms.
- TargetToObject répond uniquement à la cible du serveur actif ; S'il y a un délai d'attente, la branche n'est pas exécutée.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-targeting-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](FR-Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](FR-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tickstarget"></a>
## UO.TicksTarget

[Українська](UO-Topic-targeting#uo-tickstarget) · [Русский](RU-UO-Topic-targeting#uo-tickstarget) · [English](EN-UO-Topic-targeting#uo-tickstarget) · [Deutsch](DE-UO-Topic-targeting#uo-tickstarget) · [Français](FR-UO-Topic-targeting#uo-tickstarget) · [Italiano](IT-UO-Topic-targeting#uo-tickstarget) · [Español](ES-UO-Topic-targeting#uo-tickstarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-tickstarget) · [日本語](JA-UO-Topic-targeting#uo-tickstarget) · [한국어](KO-UO-Topic-targeting#uo-tickstarget)

<a name="uo-tickstarget-signatures-c"></a>
### Signatures C#

```csharp
int UO.TicksTarget();
```

Lit le dernier horodatage de provisionnement de la cible via WaitTargetObject/WaitTargetTile et leurs shells appelants.

<a name="uo-tickstarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-tickstarget-valeur-de-retour"></a>
### Valeur de retour

int — la valeur de UO.Timer au moment de la préparation, en dixièmes de seconde à partir du début de l'exécution. Avant la première formation de ce type - 0. Il s'agit d'une marque, pas d'une durée d'attente, pas d'une milliseconde, ni d'un objectif ID.

<a name="uo-tickstarget-comportement"></a>
### Comportement

- Immédiat TargetToObject/TargetToTile/TargetToXYZ ne prépare pas la file d'attente et ne met pas à jour cette marque.
- Certaines commandes de recherche transmettent la réponse directement via le pont ; TicksTarget n'est pas le temps universel de tout changement de cible.

<a name="uo-tickstarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-tickstarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="uo-tickstarget-1-rappelez-vous-le-moment-de-la-préparation---script-direct"></a>
#### 1. Rappelez-vous le moment de la préparation - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; WaitTargetSelf met à jour l'élévation.
- le timbre se mesure en dixièmes de seconde.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="uo-tickstarget-2-calculer-le-temps-écoulé---fonction-de-script"></a>
#### 2. Calculer le temps écoulé - Fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=250 millisecondes.
- En raison de la nature discrète de la marque, le temps écoulé est généralement 2 ou 3 plutôt que 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-tickstarget-3-assurez-vous-de-la-même-heure-pour-le-numérique-serial---classe-de-scénario"></a>
#### 3. Assurez-vous de la même heure pour le numérique serial - classe de scénario

**Paramètres et déroulement de l’exécution :**

- selfId - int serial de votre personnage.
- La forme numérique met à jour la marque comme la forme chaîne ; TicksTarget n'a aucun paramètre.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tickstarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-tickstarget-uotickstarget--uotickstarget"></a>
#### `UO.TicksTarget()` — `UO.TicksTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksTarget`](FR-Runtime-Helpers-1#helper-1b7ec99ebaac6a6e).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[Українська](UO-Topic-targeting#uo-waitforclienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-waitforclienttargetresponse) · [English](EN-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitforclienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-waitforclienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-waitforclienttargetresponse)

<a name="uo-waitforclienttargetresponse-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.WaitForClientTargetResponse(object? maxWaitTimeMS);
```

Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.

<a name="uo-waitforclienttargetresponse-paramètres"></a>
### Paramètres

- `maxWaitTimeMS` — Durée maximale en millisecondes. 0 et les valeurs négatives donnent un chèque, sans attendre indéfiniment.

<a name="uo-waitforclienttargetresponse-valeur-de-retour"></a>
### Valeur de retour

int 1 - la réponse a déjà été reçue, y compris l'annulation ; 0 - le délai d'attente a expiré. Pour 1, vérifiez toujours la longueur de ClientTargetResponse. Avec 0, le curseur lui-même ne se ferme pas automatiquement.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-waitforclienttargetresponse-comportement"></a>
### Comportement

- L'attente se produit dans le thread de script à des intervalles allant jusqu'à 25 ms et est interrompue par l'arrêt du script.
- Sans le précédent ClientRequest*, la nouvelle sélection ne démarre pas.

<a name="uo-waitforclienttargetresponse-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waitforclienttargetresponse-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitforclienttargetresponse-1-sélectionnez-un-élément-ou-un-personnage---script-direct"></a>
#### 1. Sélectionnez un élément ou un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- 5000 — cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le résultat précédent.
- Un tableau de cinq champs indique l'objet sélectionné. result[0] est serial, pas type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitforclienttargetresponse-2-lire-les-coordonnées-de-la-tuile-sélectionnée---fonction-script"></a>
#### 2. Lire les coordonnées de la tuile sélectionnée - fonction script

**Paramètres et déroulement de l’exécution :**

- résultat[1] - graphic, résultat[2]/[3]/[4] - X/Y/Z. La tuile monde serial a un résultat[0] égal à 0.
- Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche statique dans ce tableau.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitforclienttargetresponse-3-délai-dexpiration-séparé-de-la-structure-de-réponse-complète---classe-de-script"></a>
#### 3. Délai d'expiration séparé de la structure de réponse complète - classe de script

**Paramètres et déroulement de l’exécution :**

- Le délai d'attente est spécifié en millisecondes. Une attente réussie signifie une réponse dont le contenu doit être vérifié séparément.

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitforclienttargetresponse-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waitforclienttargetresponse-uowaitforclienttargetresponsemaxwaittimems--uowaitforclienttargetresponseany"></a>
#### `UO.WaitForClientTargetResponse(maxWaitTimeMS)` — `UO.WaitForClientTargetResponse(Any)`

**Paramètres:** `maxWaitTimeMS` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-20001757852bc73e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](FR-Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitfortarget"></a>
## UO.WaitForTarget

[Українська](UO-Topic-targeting#uo-waitfortarget) · [Русский](RU-UO-Topic-targeting#uo-waitfortarget) · [English](EN-UO-Topic-targeting#uo-waitfortarget) · [Deutsch](DE-UO-Topic-targeting#uo-waitfortarget) · [Français](FR-UO-Topic-targeting#uo-waitfortarget) · [Italiano](IT-UO-Topic-targeting#uo-waitfortarget) · [Español](ES-UO-Topic-targeting#uo-waitfortarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitfortarget) · [日本語](JA-UO-Topic-targeting#uo-waitfortarget) · [한국어](KO-UO-Topic-targeting#uo-waitfortarget)

<a name="uo-waitfortarget-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.WaitForTarget(object? maxWaitTimeMS);
```

Attend que le curseur cible actif apparaisse dans le délai imparti.

<a name="uo-waitfortarget-paramètres"></a>
### Paramètres

- `maxWaitTimeMS` — Attente maximale en millisecondes. Les valeurs nulles et négatives donnent un contrôle immédiat ; Ce n'est pas une attente interminable.

<a name="uo-waitfortarget-valeur-de-retour"></a>
### Valeur de retour

int 1 — le curseur était actif lors de la vérification ; 0 - timeout sans curseur. La cible de rappel locale satisfait également à ce test. Ceci ne constitue pas une confirmation de l'utilisation du WaitTarget préparé : la réponse automatique a peut-être déjà utilisé le curseur avant la vérification.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-waitfortarget-comportement"></a>
### Comportement

- La vérification est effectuée avec des pauses allant jusqu'à 25 ms dans le fil de script et peut être interrompue en l'arrêtant.
- La méthode elle-même ne crée pas de réticule ni ne sélectionne de cible.

<a name="uo-waitfortarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waitfortarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.WaitForTarget(3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitfortarget-1-attendez-la-vue-des-compétences---script-direct"></a>
#### 1. Attendez la vue des compétences - script direct

**Paramètres et déroulement de l’exécution :**

- MaxWaitTimeMS=3000, alors self est sélectionné.
- WaitTargetSelf n'est pas prédéfini : cet exemple répond explicitement.

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitfortarget-2-une-vérification---fonction-de-script"></a>
#### 2. Une vérification - fonction de script

**Paramètres et déroulement de l’exécution :**

- MaxWaitTimeMS=0.
- prêt - 1 ou 0 ; Il n'y a pas de longue pause.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

<a name="uo-waitfortarget-3-gérer-le-délai-dattente---classe-de-script"></a>
#### 3. Gérer le délai d'attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- 500 - une demi-seconde.
- L'absence de vue peut signifier que l'action a échoué ou est en cours de traitement automatique : consultez le journal de jeu.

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitfortarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waitfortarget-uowaitfortargetmaxwaittimems--uowaitfortargetany"></a>
#### `UO.WaitForTarget(maxWaitTimeMS)` — `UO.WaitForTarget(Any)`

**Paramètres:** `maxWaitTimeMS` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-65df593943a129e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`](FR-Runtime-Helpers-A#helper-ace2f0e0c4f1f2b4): `bridge.WaitUntilTargeting(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittarget"></a>
## UO.WaitTarget

[Українська](UO-Topic-targeting#uo-waittarget) · [Русский](RU-UO-Topic-targeting#uo-waittarget) · [English](EN-UO-Topic-targeting#uo-waittarget) · [Deutsch](DE-UO-Topic-targeting#uo-waittarget) · [Français](FR-UO-Topic-targeting#uo-waittarget) · [Italiano](IT-UO-Topic-targeting#uo-waittarget) · [Español](ES-UO-Topic-targeting#uo-waittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittarget) · [日本語](JA-UO-Topic-targeting#uo-waittarget) · [한국어](KO-UO-Topic-targeting#uo-waittarget)

<a name="uo-waittarget-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

Place serial dans la file d'attente de la prochaine demande de cible, ou sélectionne une cible à l'aide de filtres.

<a name="uo-waittarget-paramètres"></a>
### Paramètres

- `target` — Positif autorisé serial/alias est défini directement, les autres paramètres sont ignorés. 0 ou -1 active la recherche ; une autre sentinelle numérique annule la cible suivante.
- `type` - Facultatif graphic/type ou masque de type ; -1 sans limitation. Les types nommés sont résolus par ResolveType/ParseTypeMask.
- `color` - Optionnel hue : -1 ou 0xFFFF sans limitation.
- `distance` — Distance maximale facultative dans les cellules ; la valeur par défaut est GetFindDistance. L'analyse ResolveCompactDistance autorise des valeurs spéciales en fonction du paramètre de recherche.
- `notoriety` - Notoriété numéro/masque optionnelle. Un masque non vide restreint les candidats mobiles ; sans cela, les mobiles et les articles world sont pris en compte.
- `nearest` - Optionnel bool, par défaut true : trie par distance, puis serial.
- `maxZ` — Abs maximum facultatif (Z-selfZ), par défaut GetFindVertical.

<a name="uo-waittarget-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-waittarget-comportement"></a>
### Comportement

- Lors de la recherche, exclut self, serial=0, la liste d'ignorés standard et les filtres sélectionnés nommés type ; les doublons sont supprimés. Le positif direct serial ne passe pas ces filtres.
- La recherche lit uniquement les objets chargés. Aucune correspondance/sentinelle invalide - message et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas la cible et n'attend pas que le serveur le traite.

<a name="uo-waittarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="uo-waittarget-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Place serial dans la file d'attente de la prochaine demande de cible, ou sélectionne une cible à l'aide de filtres.

```csharp
UO.WaitTarget("self");
```

<a name="uo-waittarget-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lors de la recherche, exclut self, serial=0, la liste d'ignorés standard et les filtres sélectionnés nommés type ; les doublons sont supprimés. Le positif direct serial ne passe pas ces filtres.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="uo-waittarget-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La recherche lit uniquement les objets chargés. Aucune correspondance/sentinelle invalide - message et CancelNextTarget. Une sélection réussie appelle WaitTargetObject et met à jour TicksTarget. WaitTarget lui-même n'utilise pas l'élément, n'ouvre pas la cible et n'attend pas que le serveur le traite.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**Paramètres:** `target` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](FR-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**Paramètres:** `target` (Any), `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](FR-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**Paramètres:** `target` (Any), `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](FR-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**Paramètres:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](FR-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**Paramètres:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](FR-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](FR-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](FR-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](FR-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetground"></a>
## UO.WaitTargetGround

[Українська](UO-Topic-targeting#uo-waittargetground) · [Русский](RU-UO-Topic-targeting#uo-waittargetground) · [English](EN-UO-Topic-targeting#uo-waittargetground) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetground) · [Français](FR-UO-Topic-targeting#uo-waittargetground) · [Italiano](IT-UO-Topic-targeting#uo-waittargetground) · [Español](ES-UO-Topic-targeting#uo-waittargetground) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetground) · [日本語](JA-UO-Topic-targeting#uo-waittargetground) · [한국어](KO-UO-Topic-targeting#uo-waittargetground)

<a name="uo-waittargetground-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.

<a name="uo-waittargetground-paramètres"></a>
### Paramètres

- `type` - Graphique/type int, chaîne hexadécimale ou ensemble nommé type. Ce n'est pas un article serial.
- `color` - Facultatif int hue ; par défaut -1 - n'importe quelle couleur.

<a name="uo-waittargetground-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-waittargetground-comportement"></a>
### Comportement

- Portée : ground/sélecteur de conteneur 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 bridge.WaitTargetObject est appelé. Ces méthodes ne mettent pas directement à jour le runtime TicksTarget.
- Aucun élément - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; La commande n'utilise pas l'élément trouvé et n'attend pas le curseur.

<a name="uo-waittargetground-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargetground-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Portée : ground/sélecteur de conteneur 1 sans recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 bridge.WaitTargetObject est appelé. Ces méthodes ne mettent pas directement à jour le runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetground-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Aucun élément - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; La commande n'utilise pas l'élément trouvé et n'attend pas le curseur.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetground-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**Paramètres:** `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](FR-Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](FR-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**Paramètres:** `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](FR-Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](FR-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](FR-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetlast"></a>
## UO.WaitTargetLast

[Українська](UO-Topic-targeting#uo-waittargetlast) · [Русский](RU-UO-Topic-targeting#uo-waittargetlast) · [English](EN-UO-Topic-targeting#uo-waittargetlast) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetlast) · [Français](FR-UO-Topic-targeting#uo-waittargetlast) · [Italiano](IT-UO-Topic-targeting#uo-waittargetlast) · [Español](ES-UO-Topic-targeting#uo-waittargetlast) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetlast) · [日本語](JA-UO-Topic-targeting#uo-waittargetlast) · [한국어](KO-UO-Topic-targeting#uo-waittargetlast)

<a name="uo-waittargetlast-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetLast();
```

Prépare une réponse à la prochaine cible du serveur via l'alias lasttarget.

<a name="uo-waittargetlast-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-waittargetlast-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-waittargetlast-comportement"></a>
### Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

<a name="uo-waittargetlast-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargetlast-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-1-préparer-la-cible---script-direct"></a>
#### 1. Préparer la cible - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; lasttarget est utilisé.
- La commande n'ouvre pas le viseur et n'effectue pas l'action elle-même.

```csharp
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-2-vérifier-la-présence-de-lobjet-sélectionné---fonction-script"></a>
#### 2. Vérifier la présence de l'objet sélectionné - fonction script

**Paramètres et déroulement de l’exécution :**

- lasttarget doit se résoudre sur le personnage chargé pour cette compétence.
- La vérification Exists élimine l'objet inconnu ; le choix du type d'objet et la validité des compétences restent des conditions du script.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetlast-3-annuler-la-cible-préparée---classe-de-script"></a>
#### 3. Annuler la cible préparée - Classe de script

**Paramètres et déroulement de l’exécution :**

- IsWaitTargetActive vérifie la file d'attente de réponses.
- CancelWaitTarget annule la préparation sans fermer le réticule personnalisé déjà ouvert.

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetlast-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](FR-Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetobject"></a>
## UO.WaitTargetObject

[Українська](UO-Topic-targeting#uo-waittargetobject) · [Русский](RU-UO-Topic-targeting#uo-waittargetobject) · [English](EN-UO-Topic-targeting#uo-waittargetobject) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobject) · [Français](FR-UO-Topic-targeting#uo-waittargetobject) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobject) · [Español](ES-UO-Topic-targeting#uo-waittargetobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobject) · [日本語](JA-UO-Topic-targeting#uo-waittargetobject) · [한국어](KO-UO-Topic-targeting#uo-waittargetobject)

<a name="uo-waittargetobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetObject(object? objID);
void UO.WaitTargetObject(object? id1, object? id2);
```

Prépare une ou deux réponses serial consécutives aux vues du serveur.

<a name="uo-waittargetobject-paramètres"></a>
### Paramètres

- `objID / id1 / id2` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, cochez Exists ; un alias non résolu donne serial 0. Un seul argument spécifie un objectif. Les formes numériques et chaîne mettent à jour TicksTarget de la même manière.
- `objID` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, cochez Exists ; un alias non résolu donne serial 0. Un seul argument spécifie un objectif. Les formes numériques et chaîne mettent à jour TicksTarget de la même manière.
- `id1` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, vérifiez Exists ; un alias non résolu donne serial 0. Le premier objectif du formulaire est constitué de deux lignes.
- `id2` — Série/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject ou d'un nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, vérifiez Exists ; un alias non résolu donne serial 0. Le deuxième objectif du formulaire est composé de deux lignes ; s’applique au périmètre individuel suivant.

<a name="uo-waittargetobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-waittargetobject-comportement"></a>
### Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

<a name="uo-waittargetobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargetobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="uo-waittargetobject-1-pré-sélectionnez-vous-pour-une-compétence---script-direct"></a>
#### 1. Pré-sélectionnez-vous pour une compétence - script direct

**Paramètres et déroulement de l’exécution :**

- id="self" - serial de votre personnage. CancelWaitTarget supprime les réponses précédemment préparées.
- UseSkill demande une compétence ; son viseur de serveur reçoit une cible préparée.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="uo-waittargetobject-2-sélectionnez-un-objet-connu-par-numérique-serial---fonction-de-script"></a>
#### 2. Sélectionnez un objet connu par numérique serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- objectId - exemple serial : remplacez par le vôtre. Ce n'est pas graphic/type.
- Ici, la cible vient d'être préparée. L'étape suivante du script doit appeler une action qui attend réellement la cible.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetobject-3-deux-vues--le-premier-objet-et-le-deuxième-objet---la-classe-de-script"></a>
#### 3. Deux vues : le premier objet et le deuxième objet - la classe de script

**Paramètres et déroulement de l’exécution :**

- la source et la destination sont des noms prédéfinis AddObject. GetSerial renvoie les lignes correspondant au formulaire id1/id2.
- Le premier serveur utilise le premier, le second - le second. Convient uniquement pour l'action avec deux viseurs séquentiels ; Éliminez une deuxième cible inutile avant d’entreprendre une autre action.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetobject-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectany"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(Any)`

**Paramètres:** `objID` (Any/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-87940edd095a8ce0).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectstring"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(String)`

**Paramètres:** `objID` (Any/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a name="uo-waittargetobject-uowaittargetobjectid1-id2--uowaittargetobjectstringstring"></a>
#### `UO.WaitTargetObject(id1, id2)` — `UO.WaitTargetObject(String,String)`

**Paramètres:** `id1` (String), `id2` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-B#helper-bc82b8d5576134d1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetobjecttype"></a>
## UO.WaitTargetObjectType

[Українська](UO-Topic-targeting#uo-waittargetobjecttype) · [Русский](RU-UO-Topic-targeting#uo-waittargetobjecttype) · [English](EN-UO-Topic-targeting#uo-waittargetobjecttype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobjecttype) · [Français](FR-UO-Topic-targeting#uo-waittargetobjecttype) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobjecttype) · [Español](ES-UO-Topic-targeting#uo-waittargetobjecttype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobjecttype) · [日本語](JA-UO-Topic-targeting#uo-waittargetobjecttype) · [한국어](KO-UO-Topic-targeting#uo-waittargetobjecttype)

<a name="uo-waittargetobjecttype-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetObjectType(object? id, object? @type);
void UO.WaitTargetObjectType(object? id, object? @type, object? color);
```

Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

<a name="uo-waittargetobjecttype-paramètres"></a>
### Paramètres

- `id` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `type` — Graphique/type du deuxième élément, int/hex/type nommé.
- `color` - Optionnel hue du deuxième sujet ; -1 n'importe lequel par défaut.

<a name="uo-waittargetobjecttype-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-waittargetobjecttype-comportement"></a>
### Comportement

- Autorise d'abord serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(premier,second). L'ordre des cibles est maintenu.
- Si au moins un objectif est manquant/non positif - message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

<a name="uo-waittargetobjecttype-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargetobjecttype-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetObjectType");
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Autorise d'abord serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(premier,second). L'ordre des cibles est maintenu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetobjecttype-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Si au moins un objectif est manquant/non positif - message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetobjecttype-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargetobjecttype-uowaittargetobjecttypeid-type--uowaittargetobjecttypeanyany"></a>
#### `UO.WaitTargetObjectType(id, type)` — `UO.WaitTargetObjectType(Any,Any)`

**Paramètres:** `id` (Any), `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](FR-Runtime-Helpers-4#helper-4765b1a464e17a90).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](FR-Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a name="uo-waittargetobjecttype-uowaittargetobjecttypeid-type-color--uowaittargetobjecttypeanyanyany"></a>
#### `UO.WaitTargetObjectType(id, type, color)` — `UO.WaitTargetObjectType(Any,Any,Any)`

**Paramètres:** `id` (Any), `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](FR-Runtime-Helpers-8#helper-8cc3fe90ea182ad3).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetObjectType: object or ground item not found")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](FR-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](FR-Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(first, second)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)

        {

            int first = GetObject(id);

            int second = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (first <= 0 || second <= 0)

            {

                SystemMessage("UO.WaitTargetObjectType: object or ground item not found");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetObject(first, second);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetself"></a>
## UO.WaitTargetSelf

[Українська](UO-Topic-targeting#uo-waittargetself) · [Русский](RU-UO-Topic-targeting#uo-waittargetself) · [English](EN-UO-Topic-targeting#uo-waittargetself) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetself) · [Français](FR-UO-Topic-targeting#uo-waittargetself) · [Italiano](IT-UO-Topic-targeting#uo-waittargetself) · [Español](ES-UO-Topic-targeting#uo-waittargetself) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetself) · [日本語](JA-UO-Topic-targeting#uo-waittargetself) · [한국어](KO-UO-Topic-targeting#uo-waittargetself)

<a name="uo-waittargetself-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetSelf();
```

Prépare une réponse à la prochaine cible du serveur via l'alias self.

<a name="uo-waittargetself-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-waittargetself-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-waittargetself-comportement"></a>
### Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

<a name="uo-waittargetself-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargetself-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetSelf");
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-1-préparer-la-cible---script-direct"></a>
#### 1. Préparer la cible - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; self est utilisé.
- La commande n'ouvre pas le viseur et n'effectue pas l'action elle-même.

```csharp
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-2-vérifier-la-présence-de-lobjet-sélectionné---fonction-script"></a>
#### 2. Vérifier la présence de l'objet sélectionné - fonction script

**Paramètres et déroulement de l’exécution :**

- self doit se résoudre sur le personnage chargé pour cette compétence.
- La vérification Exists élimine l'objet inconnu ; le choix du type d'objet et la validité des compétences restent des conditions du script.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetself-3-annuler-la-cible-préparée---classe-de-script"></a>
#### 3. Annuler la cible préparée - Classe de script

**Paramètres et déroulement de l’exécution :**

- IsWaitTargetActive vérifie la file d'attente de réponses.
- CancelWaitTarget annule la préparation sans fermer le réticule personnalisé déjà ouvert.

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
        UO.WaitTargetSelf();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetself-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargetself-uowaittargetself--uowaittargetself"></a>
#### `UO.WaitTargetSelf()` — `UO.WaitTargetSelf()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](FR-Runtime-Helpers-D#helper-d4c5fc651b84da08).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("self")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargettile"></a>
## UO.WaitTargetTile

[Українська](UO-Topic-targeting#uo-waittargettile) · [Русский](RU-UO-Topic-targeting#uo-waittargettile) · [English](EN-UO-Topic-targeting#uo-waittargettile) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettile) · [Français](FR-UO-Topic-targeting#uo-waittargettile) · [Italiano](IT-UO-Topic-targeting#uo-waittargettile) · [Español](ES-UO-Topic-targeting#uo-waittargettile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettile) · [日本語](JA-UO-Topic-targeting#uo-waittargettile) · [한국어](KO-UO-Topic-targeting#uo-waittargettile)

<a name="uo-waittargettile-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetTile(object? selector);
void UO.WaitTargetTile(object? x, object? y, object? z);
void UO.WaitTargetTile(object? @type, object? x, object? y, object? z);
```

Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.

<a name="uo-waittargettile-paramètres"></a>
### Paramètres

- `selector` - Uniquement sous forme d'un seul argument : la chaîne "lasttile" répétant le point stocké.
- `type` - Tuile Graphique/type, 0..65535, pas serial. Zéro indique une cible de coordonnées sans graphiques spécifiés. Présenté sous forme de quatre arguments ; sous la forme x/y/z est égal à 0.
- `x` — Coordonnée du monde X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `y` — Coordonnée Y du monde sur la carte actuelle, 0..65535.
- `z` - Hauteur du point de jeu, pour une cible réseau, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

<a name="uo-waittargettile-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-waittargettile-comportement"></a>
### Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

<a name="uo-waittargettile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargettile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetTile");
UO.WaitTargetTile("lasttile");
```

<a name="uo-waittargettile-1-coordonnées-sans-graphic---script-direct"></a>
#### 1. Coordonnées sans graphic - script direct

**Paramètres et déroulement de l’exécution :**

- x=1445, y=1690, z=0 ; le type manquant est 0.
- C'est le but du monde. La commande ne déplace pas le personnage et ne place pas l'objet dans le gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

<a name="uo-waittargettile-2-spécifiez-explicitement-la-tuile-graphic---fonction-de-script"></a>
#### 2. Spécifiez explicitement la tuile graphic - fonction de script

**Paramètres et déroulement de l’exécution :**

- type=0x0CCA — exemples de graphiques ; utiliser le type réel de la tuile sélectionnée. x/y/z est sa position mondiale.
- Le graphique et les coordonnées doivent décrire l'objet cartographique souhaité ; le serveur vérifie la validité de la cible.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

<a name="uo-waittargettile-3-répéter-le-point-enregistré-de-la-dernière-cible---classe-de-script"></a>
#### 3. Répéter le point enregistré de la dernière cible - classe de script

**Paramètres et déroulement de l’exécution :**

- le sélecteur autorise uniquement la chaîne lasttile, non sensible à la casse. Une autre chaîne ou un autre nombre sous forme d'un seul argument provoque une erreur.
- Les derniers champs de la tuile en TargetManager sont utilisés. Avant le premier choix, ils peuvent être nuls : sélectionnez d'abord le point souhaité dans le jeu. Trois ou quatre arguments vous permettent de le définir explicitement.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargettile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargettile-uowaittargettileselector--uowaittargettileany"></a>
#### `UO.WaitTargetTile(selector)` — `UO.WaitTargetTile(Any)`

**Paramètres:** `selector` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](FR-Runtime-Helpers-8#helper-8ab9f78c6f8a4f9f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](FR-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](FR-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](FR-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue selector)

        {

            string name = selector.Kind == InjectionValueKind.String

                ? (selector.String ?? string.Empty).Trim()

                : string.Empty;

            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");



            int[] tile = bridge.LastTile() ?? Array.Empty<int>();

            if (tile.Length < 4)

            {

                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);

            ticksTarget = Timer();

        }
```

<a name="uo-waittargettile-uowaittargettilex-y-z--uowaittargettileanyanyany"></a>
#### `UO.WaitTargetTile(x, y, z)` — `UO.WaitTargetTile(Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](FR-Runtime-Helpers-C#helper-cbbadbdf9fb639ac).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](FR-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), x, y, z)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

<a name="uo-waittargettile-uowaittargettiletype-x-y-z--uowaittargettileanyanyanyany"></a>
#### `UO.WaitTargetTile(type, x, y, z)` — `UO.WaitTargetTile(Any,Any,Any,Any)`

**Paramètres:** `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](FR-Runtime-Helpers-A#helper-a9bda87af54bd258).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](FR-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)

        {

            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));

            ticksTarget = Timer();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargettype"></a>
## UO.WaitTargetType

[Українська](UO-Topic-targeting#uo-waittargettype) · [Русский](RU-UO-Topic-targeting#uo-waittargettype) · [English](EN-UO-Topic-targeting#uo-waittargettype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettype) · [Français](FR-UO-Topic-targeting#uo-waittargettype) · [Italiano](IT-UO-Topic-targeting#uo-waittargettype) · [Español](ES-UO-Topic-targeting#uo-waittargettype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettype) · [日本語](JA-UO-Topic-targeting#uo-waittargettype) · [한국어](KO-UO-Topic-targeting#uo-waittargettype)

<a name="uo-waittargettype-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetType(object? @type);
void UO.WaitTargetType(object? @type, object? color);
```

Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.

<a name="uo-waittargettype-paramètres"></a>
### Paramètres

- `type` - Graphique/type int, chaîne hexadécimale ou ensemble nommé type. Ce n'est pas un article serial.
- `color` - Facultatif int hue ; par défaut -1 - n'importe quelle couleur.

<a name="uo-waittargettype-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-waittargettype-comportement"></a>
### Comportement

- Portée : Sac à dos avec recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 bridge.WaitTargetObject est appelé. Ces méthodes ne mettent pas directement à jour le runtime TicksTarget.
- Aucun élément - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; La commande n'utilise pas l'élément trouvé et n'attend pas le curseur.

<a name="uo-waittargettype-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargettype-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetType");
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.

```csharp
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Portée : Sac à dos avec recherche récursive. Bridge.FindType renvoie le serial trouvé ; lorsque serial>0 bridge.WaitTargetObject est appelé. Ces méthodes ne mettent pas directement à jour le runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargettype-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Aucun élément - message et CancelNextTarget. La recherche peut modifier le général FindItem/FoundItems ; La commande n'utilise pas l'élément trouvé et n'attend pas le curseur.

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
        UO.WaitTargetType("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargettype-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargettype-uowaittargettypetype--uowaittargettypeany"></a>
#### `UO.WaitTargetType(type)` — `UO.WaitTargetType(Any)`

**Paramètres:** `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](FR-Runtime-Helpers-0#helper-0ea55e88db2a87cd).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](FR-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```

<a name="uo-waittargettype-uowaittargettypetype-color--uowaittargettypeanyany"></a>
#### `UO.WaitTargetType(type, color)` — `UO.WaitTargetType(Any,Any)`

**Paramètres:** `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](FR-Runtime-Helpers-B#helper-b15f43fecd5b6920).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](FR-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittargetxyz"></a>
## UO.WaitTargetXYZ

[Українська](UO-Topic-targeting#uo-waittargetxyz) · [Русский](RU-UO-Topic-targeting#uo-waittargetxyz) · [English](EN-UO-Topic-targeting#uo-waittargetxyz) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetxyz) · [Français](FR-UO-Topic-targeting#uo-waittargetxyz) · [Italiano](IT-UO-Topic-targeting#uo-waittargetxyz) · [Español](ES-UO-Topic-targeting#uo-waittargetxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetxyz) · [日本語](JA-UO-Topic-targeting#uo-waittargetxyz) · [한국어](KO-UO-Topic-targeting#uo-waittargetxyz)

<a name="uo-waittargetxyz-signatures-c"></a>
### Signatures C#

```csharp
void UO.WaitTargetXYZ(object? x, object? y, object? z);
```

Prépare une cible de coordonnées avec graphic=0 pour la prochaine vue du serveur.

<a name="uo-waittargetxyz-paramètres"></a>
### Paramètres

- `x` — Coordonnée du monde X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `y` — Coordonnée Y du monde sur la carte actuelle, 0..65535.
- `z` - Hauteur du point de jeu, pour une cible réseau, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

<a name="uo-waittargetxyz-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

<a name="uo-waittargetxyz-comportement"></a>
### Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

<a name="uo-waittargetxyz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-waittargetxyz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.WaitTargetXYZ");
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-1-spécifier-un-point-dans-le-monde---script-direct"></a>
#### 1. Spécifier un point dans le monde - script direct

**Paramètres et déroulement de l’exécution :**

- X=1445, Y=1690, Z=0. Le graphique est égal à 0.
- La réponse sera envoyée lorsque la vue des coordonnées du serveur apparaîtra.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-2-utiliser-le-point-sous-le-caractère---fonction-de-script"></a>
#### 2. Utiliser le point sous le caractère - fonction de script

**Paramètres et déroulement de l’exécution :**

- X/Y/Z sont lus à partir de votre propre personnage.
- Il s'agit d'une cible de coordonnées, pas d'une cible object sur le serial du personnage. Pour ce dernier, vous avez besoin de WaitTargetSelf.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

<a name="uo-waittargetxyz-3-préparer-le-point-doutil---classe-de-script"></a>
#### 3. Préparer le point d'outil - Classe de script

**Paramètres et déroulement de l’exécution :**

- Remplacez les coordonnées par le point d'extraction. UseType recherche une pelle type=0x0F39 de n'importe quelle couleur dans le sac à dos.
- Si aucun outil adapté n'est disponible, retirez la préparation via CancelWaitTarget avant de passer à une autre action.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittargetxyz-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-waittargetxyz-uowaittargetxyzx-y-z--uowaittargetxyzanyanyany"></a>
#### `UO.WaitTargetXYZ(x, y, z)` — `UO.WaitTargetXYZ(Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-cef153fea5fceef5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](FR-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
