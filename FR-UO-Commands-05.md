# Commandes UO 5

<a name="entry-api-uo-count"></a>

[Українська](UO-Commands-05#entry-api-uo-count) · [Русский](RU-UO-Commands-05#entry-api-uo-count) · [English](EN-UO-Commands-04#entry-api-uo-count) · [Deutsch](DE-UO-Commands-04#entry-api-uo-count) · [Français](FR-UO-Commands-05#entry-api-uo-count) · [Italiano](IT-UO-Commands-04#entry-api-uo-count) · [Español](ES-UO-Commands-04#entry-api-uo-count) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-count) · [日本語](JA-UO-Commands-05#entry-api-uo-count) · [한국어](KO-UO-Commands-05#entry-api-uo-count)

<a name="entry-api-uo-count-uocount"></a>
## UO.Count

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-count-signatures-c"></a>
### Signatures C

```csharp
int UO.Count(object? @type);
int UO.Count(object? @type, object? color);
int UO.Count(object? @type, object? color, object? container);
```

Effectue une recherche et résume les unités des éléments trouvés.

<a name="entry-api-uo-count-paramètres"></a>
### Paramètres

- `type` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `container` - Dans Count(type,color,container) : my ou numérique -1 - tous les éléments dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF signifient également le sol, mais le concret serial ne signifie que le contenu direct. CountEx prend backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial résultant avant d'appeler : un null explicite sélectionne le sol plutôt que le conteneur manquant.

<a name="entry-api-uo-count-valeur-de-retour"></a>
### Valeur de retour

int — somme max(1, Montant) des éléments trouvés ; Chaque mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

<a name="entry-api-uo-count-comportement"></a>
### Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, y compris l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris les mobiles correspondants, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les contraintes FindDistance/FindVertical s'appliquent au terrain ; Ignore s'applique aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.

<a name="entry-api-uo-count-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-count-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="entry-api-uo-count-1-calculer-les-unités-dor---script-direct"></a>
#### 1. Calculer les unités d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED, couleur=-1. Zone - sac à dos ; considérons la différence de récursivité Count/CountEx.
- Un pied de 1000 dast unités = 1000, pas 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-count-2-afficher-les-unités-et-le-nombre-dobjets-séparément---fonction-de-script"></a>
#### 2. Afficher les unités et le nombre d'objets séparément - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindCount est lu immédiatement après Count, avant une autre recherche.
- Deux piles de 50 donnent des objets 2 et des unités 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-count-3-continuer-seulement-sil-y-a-suffisamment-de-quantité---classe-de-scénario"></a>
#### 3. Continuer seulement s'il y a suffisamment de quantité - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 100 est le seuil d'unités dans cet exemple.
- Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités peuvent changer entre la révision et le transfert.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-count-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-count-uocounttype--uocountany"></a>
#### `UO.Count(type)` — `UO.Count(Any)`

**Paramètres:** `type` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](FR-Runtime-Helpers-6#helper-65026387df1d63d1).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](FR-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), -1, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```

<a name="entry-api-uo-count-uocounttype-color--uocountanyany"></a>
#### `UO.Count(type, color)` — `UO.Count(Any,Any)`

**Paramètres:** `type` (Any), `color` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](FR-Runtime-Helpers-8#helper-86286c7d9d442e61).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](FR-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

<a name="entry-api-uo-count-uocounttype-color-container--uocountanyanyany"></a>
#### `UO.Count(type, color, container)` — `UO.Count(Any,Any,Any)`

**Paramètres:** `type` (Any), `color` (Any), `container` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](FR-Runtime-Helpers-3#helper-3a9452d01780895a).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](FR-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](FR-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-countground"></a>

[Українська](UO-Commands-05#entry-api-uo-countground) · [Русский](RU-UO-Commands-05#entry-api-uo-countground) · [English](EN-UO-Commands-04#entry-api-uo-countground) · [Deutsch](DE-UO-Commands-04#entry-api-uo-countground) · [Français](FR-UO-Commands-05#entry-api-uo-countground) · [Italiano](IT-UO-Commands-04#entry-api-uo-countground) · [Español](ES-UO-Commands-04#entry-api-uo-countground) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-countground) · [日本語](JA-UO-Commands-05#entry-api-uo-countground) · [한국어](KO-UO-Commands-05#entry-api-uo-countground)

<a name="entry-api-uo-countground-uocountground"></a>
## UO.CountGround

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-countground-signatures-c"></a>
### Signatures C

```csharp
int UO.CountGround(object? @type);
int UO.CountGround(object? @type, object? color);
```

Effectue une recherche et résume les unités des éléments trouvés.

<a name="entry-api-uo-countground-paramètres"></a>
### Paramètres

- `type` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.

<a name="entry-api-uo-countground-valeur-de-retour"></a>
### Valeur de retour

int — somme max(1, Montant) des éléments trouvés ; Chaque mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

<a name="entry-api-uo-countground-comportement"></a>
### Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, y compris l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris les mobiles correspondants, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les contraintes FindDistance/FindVertical s'appliquent au terrain ; Ignore s'applique aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.

<a name="entry-api-uo-countground-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-countground-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-countground-1-calculer-les-unités-dor---script-direct"></a>
#### 1. Calculer les unités d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED, couleur=-1. La zone est le terrain à côté du personnage.
- Un pied de 1000 dast unités = 1000, pas 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-countground-2-afficher-les-unités-et-le-nombre-dobjets-séparément---fonction-de-script"></a>
#### 2. Afficher les unités et le nombre d'objets séparément - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindCount est lu immédiatement après Count, avant une autre recherche.
- Deux piles de 50 donnent des objets 2 et des unités 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-countground-3-continuer-seulement-sil-y-a-suffisamment-de-quantité---classe-de-scénario"></a>
#### 3. Continuer seulement s'il y a suffisamment de quantité - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 100 est le seuil d'unités dans cet exemple.
- Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités peuvent changer entre la révision et le transfert.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-countground-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-countground-uocountgroundtype--uocountgroundany"></a>
#### `UO.CountGround(type)` — `UO.CountGround(Any)`

**Paramètres:** `type` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](FR-Runtime-Helpers-E#helper-e0d32a58ab49360d).
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](FR-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-countground-uocountgroundtype-color--uocountgroundanyany"></a>
#### `UO.CountGround(type, color)` — `UO.CountGround(Any,Any)`

**Paramètres:** `type` (Any), `color` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](FR-Runtime-Helpers-E#helper-e87bdd60496176ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](FR-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-date"></a>

[Українська](UO-Commands-05#entry-api-uo-date) · [Русский](RU-UO-Commands-05#entry-api-uo-date) · [English](EN-UO-Commands-04#entry-api-uo-date) · [Deutsch](DE-UO-Commands-05#entry-api-uo-date) · [Français](FR-UO-Commands-05#entry-api-uo-date) · [Italiano](IT-UO-Commands-05#entry-api-uo-date) · [Español](ES-UO-Commands-05#entry-api-uo-date) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-date) · [日本語](JA-UO-Commands-05#entry-api-uo-date) · [한국어](KO-UO-Commands-05#entry-api-uo-date)

<a name="entry-api-uo-date-uodate"></a>
## UO.Date

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-date-signatures-c"></a>
### Signatures C

```csharp
int UO.Date();
```

Lit la date du calendrier local de l'ordinateur avec le numéro YYMMDD. Utile pour nommer une série d’activités quotidiennes ou détecter des changements de date.

<a name="entry-api-uo-date-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-date-valeur-de-retour"></a>
### Valeur de retour

int YYMMDD : 2026-09-30 -> 260930. Aucun délimiteur ni zéro non significatif n'est stocké. Ce n'est pas la durée, ce n'est pas l'heure Unix, et ce n'est pas true/false.

<a name="entry-api-uo-date-comportement"></a>
### Comportement

- Il n'y a pas de paramètres, pas de formulaires avec arguments. Les parenthèses vides ne lisent que l'heure : l'appel n'attend pas, ne démarre pas de chronomètre et n'envoie pas de paquets au jeu.
- RealTimeSource.Lit maintenant DateTime.Maintenant : la date/heure locale de l'ordinateur, pas UTC, ni l'heure du fragment, ni l'horloge du jeu. Le fuseau horaire, l’heure d’été et le changement manuel de l’horloge affectent les résultats. Chaque appel capture un moment différent.
- Seuls les deux derniers chiffres de l'année sont conservés : les deux 2000-01-01 et 2100-01-01 donnent 101. Les différents siècles ne sont pas différents. Les appels individuels Date et Time peuvent atterrir du côté opposé de minuit.
- Ne soustrayez pas les codes de calendrier pour calculer le retard. Utilisez Timer() et deux marques d'une exécution. L'horloge du calendrier peut revenir en arrière.

<a name="entry-api-uo-date-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-date-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Date();
UO.Print("Date: " + Convert.ToString(result));
```

<a name="entry-api-uo-date-1-nommez-la-série-de-collecte-de-ressources-quotidiennes---script-direct"></a>
#### 1. Nommez la série de collecte de ressources quotidiennes - script direct

**Paramètres et déroulement de l’exécution :**

- Le résultat de l'appel sans paramètres est enregistré une fois. sessionLabel est une chaîne comme Harvest-260930. Print affiche uniquement le nom : le fichier n'est pas créé, la collecte des ressources ne démarre pas.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

<a name="entry-api-uo-date-2-terminer-la-série-lorsque-le-jour-local-change---fonction-script"></a>
#### 2. Terminer la série lorsque le jour local change - fonction script

**Paramètres et déroulement de l’exécution :**

- originalDate stocke la date d'origine. Timer limite l'observation à 60 secondes, UO.Wait(1000) vérifie environ une fois par seconde. Changer la date termine Main. L'exemple n'attend pas indéfiniment minuit et ne prétend pas que le jour a changé sur le serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-date-3-sélectionnez-lannée-le-mois-et-le-jour---classe-de-script"></a>
#### 3. Sélectionnez l'année, le mois et le jour - classe de script

**Paramètres et déroulement de l’exécution :**

- MonthPart(timbre) est affiché dans son intégralité : division arrondie et MOD 100 extrait le mois. jour : les deux derniers chiffres ; shortYear—année incomplète. Pour 260930 nous obtenons 26, 9, 30.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-date-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-date-uodate--uodate"></a>
#### `UO.Date()` — `UO.Date()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Date`](FR-Runtime-Helpers-7#helper-7f10b330acaf02c0).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dead"></a>

[Українська](UO-Commands-05#entry-api-uo-dead) · [Русский](RU-UO-Commands-05#entry-api-uo-dead) · [English](EN-UO-Commands-04#entry-api-uo-dead) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dead) · [Français](FR-UO-Commands-05#entry-api-uo-dead) · [Italiano](IT-UO-Commands-05#entry-api-uo-dead) · [Español](ES-UO-Commands-05#entry-api-uo-dead) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dead) · [日本語](JA-UO-Commands-05#entry-api-uo-dead) · [한국어](KO-UO-Commands-05#entry-api-uo-dead)

<a name="entry-api-uo-dead-uodead"></a>
## UO.Dead

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dead-signatures-c"></a>
### Signatures C

```csharp
int UO.Dead();
int UO.Dead(object? id);
```

Vérifie la mort du personnage.

<a name="entry-api-uo-dead-paramètres"></a>
### Paramètres

- `id` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-dead-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsDead, 0 n'a aucun signe ou mobile est absent. HP=0 en soi ne signifie pas la mort.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-dead-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-dead-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dead-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="entry-api-uo-dead-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.Dead();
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

<a name="entry-api-uo-dead-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return  RunScenario();
 object? RunScenario()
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
    return UO.Dead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dead-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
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
        var before = UO.Dead();
        await Delay(500);
        var after = UO.Dead();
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dead-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dead-uodead--uodead"></a>
#### `UO.Dead()` — `UO.Dead()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](FR-Runtime-Helpers-0#helper-073c12548d615b55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](FR-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a name="entry-api-uo-dead-uodeadid--uodeadany"></a>
#### `UO.Dead(id)` — `UO.Dead(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](FR-Runtime-Helpers-F#helper-fdb6ac45845269ee).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](FR-Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](FR-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletefindlist"></a>

[Українська](UO-Commands-05#entry-api-uo-deletefindlist) · [Русский](RU-UO-Commands-05#entry-api-uo-deletefindlist) · [English](EN-UO-Commands-04#entry-api-uo-deletefindlist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletefindlist) · [Français](FR-UO-Commands-05#entry-api-uo-deletefindlist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletefindlist) · [Español](ES-UO-Commands-05#entry-api-uo-deletefindlist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletefindlist) · [日本語](JA-UO-Commands-05#entry-api-uo-deletefindlist) · [한국어](KO-UO-Commands-05#entry-api-uo-deletefindlist)

<a name="entry-api-uo-deletefindlist-uodeletefindlist"></a>
## UO.DeleteFindList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-deletefindlist-signatures-c"></a>
### Signatures C

```csharp
void UO.DeleteFindList(object? list);
void UO.DeleteFindList(object? list, object? @type);
void UO.DeleteFindList(object? list, object? @type, object? color);
```

Supprime toutes les définitions qui correspondent au préfixe list, list/type ou list/type/color spécifié. Vous permet de supprimer un type d'élément ou un hue spécifique, tout en conservant le reste des règles définies.

<a name="entry-api-uo-deletefindlist-paramètres"></a>
### Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "butin". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés.
- `type` - Graphique/type d'un élément ou body mobile, pas son serial. Généralement int 0..65535, y compris 0x0EED ; -1 ou 0xFFFF signifie n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés. Pour supprimer, le texte du champ est comparé ; sauter supprime toutes les entrées de nom.
- `color` — Teinte d'un objet/corps, pas RGB. int 0..65535; 0 - régulier hue 0, -1 ou 0xFFFF - n'importe lequel. Dans AddFindList, sauter la couleur signifie n'importe quel hue lors de la recherche. Pour la suppression, il s'agit d'un champ littéral, pas d'un caractère générique : -1 supprime uniquement les entrées avec -1 explicitement stockées. L'omission de la couleur supprime toutes les entrées de liste/type indépendamment de hue.

<a name="entry-api-uo-deletefindlist-valeur-de-retour"></a>
### Valeur de retour

void : Aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas sur true/1. L'état des définitions peut être déduit UO.InfoFindList() ; la recherche elle-même est lancée séparément via UO.FindList().

<a name="entry-api-uo-deletefindlist-comportement"></a>
### Comportement

- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- DeleteFindList(list,type,-1) ne supprime pas l'enregistrement à deux paramètres AddFindList(list,type) : il ne possède pas de troisième champ. Les doublons correspondants sont tous supprimés ; une correspondance inexistante ne change rien.

<a name="entry-api-uo-deletefindlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-deletefindlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="entry-api-uo-deletefindlist-1-exclure-toutes-les-couleurs-du-même-type---script-direct"></a>
#### 1. Exclure toutes les couleurs du même type - script direct

**Paramètres et déroulement de l’exécution :**

- Deux arguments suppriment les deux entrées dorées : à la fois hue et hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-deletefindlist-2-supprimez-un-seul-hue---fonction-de-script"></a>
#### 2. Supprimez un seul hue - fonction de script

**Paramètres et déroulement de l’exécution :**

- Trois arguments : couleurs, graphic or, spécifique hue. Il ne reste plus que hue 0. Dans d'autres ensembles, ce graphic n'est pas supprimé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-deletefindlist-3-supprimer-lensemble-entier-et-créer-un-remplacement---classe-de-script"></a>
#### 3. Supprimer l'ensemble entier et créer un remplacement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un argument supprime toutes les anciennes entrées. Si les règles ont été spécifiées par la ligne "0x0190", supprimez-les avec la même ligne ou supprimez l'ensemble par son nom.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletefindlist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist--uodeletefindlistany"></a>
#### `UO.DeleteFindList(list)` — `UO.DeleteFindList(Any)`

**Paramètres:** `list` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](FR-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type--uodeletefindlistanyany"></a>
#### `UO.DeleteFindList(list, type)` — `UO.DeleteFindList(Any,Any)`

**Paramètres:** `list` (Any), `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](FR-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type-color--uodeletefindlistanyanyany"></a>
#### `UO.DeleteFindList(list, type, color)` — `UO.DeleteFindList(Any,Any,Any)`

**Paramètres:** `list` (Any), `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](FR-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deleteignorelist"></a>

[Українська](UO-Commands-06#entry-api-uo-deleteignorelist) · [Русский](RU-UO-Commands-06#entry-api-uo-deleteignorelist) · [English](EN-UO-Commands-04#entry-api-uo-deleteignorelist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deleteignorelist) · [Français](FR-UO-Commands-05#entry-api-uo-deleteignorelist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deleteignorelist) · [Español](ES-UO-Commands-05#entry-api-uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deleteignorelist) · [日本語](JA-UO-Commands-05#entry-api-uo-deleteignorelist) · [한국어](KO-UO-Commands-05#entry-api-uo-deleteignorelist)

<a name="entry-api-uo-deleteignorelist-uodeleteignorelist"></a>
## UO.DeleteIgnoreList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-deleteignorelist-signatures-c"></a>
### Signatures C

```csharp
void UO.DeleteIgnoreList(object? list);
void UO.DeleteIgnoreList(object? list, object? @type);
void UO.DeleteIgnoreList(object? list, object? @type, object? color);
```

Supprime l'intégralité du filtre nommé ou les règles sélectionnées qu'il contient. À utiliser lorsqu'un type ou un hue particulier doit être autorisé à nouveau dans la recherche, en conservant les autres exceptions.

<a name="entry-api-uo-deleteignorelist-paramètres"></a>
### Paramètres

- `list` — Nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'élément, ni le conteneur serial, ni le nom de FindList.
- `type` - Graphique/type d'un article ou body mobile. Par exemple, 0x0EED est de l'or, 0x0191 est un corps humain féminin. Nombre ou chaîne numérique ("0x0EED", "3821"); -1/autre négatif/0xFFFF - tout type. Les valeurs supérieures à 65535 ne sont pas autorisées. Pour plusieurs type, ajoutez plusieurs règles. S'il n'est pas transféré, supprimez toute la liste ; si elles sont adoptées sans couleur, toutes les règles sont exactement celles-ci type.
- `color` - Teinte : 0 - non coloré uniquement, 0x0044 - exemple de couleur exacte ; négatif ou 0xFFFF - n'importe lequel. Les valeurs supérieures à 65535 ne sont pas autorisées. Dans Ajouter, la valeur par défaut est 1. Le type et hue au sein d'une même règle sont connectés par une condition AND ; règles différentes - OU. Lors de la suppression, définit le masque de règle exact ; -1 supprime la règle "n'importe quelle couleur" plutôt que toutes les couleurs individuelles.

<a name="entry-api-uo-deleteignorelist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Utiliser sur une ligne séparée sans var result = et sans vérifier =true. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

<a name="entry-api-uo-deleteignorelist-comportement"></a>
### Comportement

- Le nombre 3821 et la chaîne "0x0EED" indiquent un type. Supprimer une règle inexistante ne change rien. Le nom de la liste sélectionnée est conservé même si la liste elle-même est supprimée ; il devient vide.
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient la serial spécifique. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles pour diriger UseObject/MoveItem ; ce n'est pas Hide ou interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement par défaut. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, le cas échéant, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments, et l'énumération verbale FindMobile(humain, proche,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) supprime une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.

<a name="entry-api-uo-deleteignorelist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-deleteignorelist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="entry-api-uo-deleteignorelist-1-supprimer-lensemble-entier---script-direct"></a>
#### 1. Supprimer l'ensemble entier - script direct

**Paramètres et déroulement de l’exécution :**

- Seul le temporaire est supprimé. Les autres listes et Ignore(serial) sont conservées.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="entry-api-uo-deleteignorelist-2-autoriser-toutes-les-colorations-du-même-type---fonction-script"></a>
#### 2. Autoriser toutes les colorations du même type - fonction script

**Paramètres et déroulement de l’exécution :**

- Les deux règles vestimentaires ont été supprimées, mais la règle d’or demeure. La règle générale -1,type-any d'un autre type, si elle est ajoutée, n'est pas elle-même supprimée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="entry-api-uo-deleteignorelist-3-supprimer-la-règle-de-couleur-exacte-uniquement---classe-de-script"></a>
#### 3. Supprimer la règle de couleur exacte uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- 68 = 0x0044 : les formes numériques sont les mêmes. Les robes non teintes restent exclues. S'il existe également une règle de ce type avec hue=-1, elle continuera à exclure la couleur 68.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deleteignorelist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist--uodeleteignorelistany"></a>
#### `UO.DeleteIgnoreList(list)` — `UO.DeleteIgnoreList(Any)`

**Paramètres:** `list` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](FR-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist-type--uodeleteignorelistanyany"></a>
#### `UO.DeleteIgnoreList(list, type)` — `UO.DeleteIgnoreList(Any,Any)`

**Paramètres:** `list` (Any), `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](FR-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist-type-color--uodeleteignorelistanyanyany"></a>
#### `UO.DeleteIgnoreList(list, type, color)` — `UO.DeleteIgnoreList(Any,Any,Any)`

**Paramètres:** `list` (Any), `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](FR-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletejournal"></a>

[Українська](UO-Commands-06#entry-api-uo-deletejournal) · [Русский](RU-UO-Commands-06#entry-api-uo-deletejournal) · [English](EN-UO-Commands-04#entry-api-uo-deletejournal) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletejournal) · [Français](FR-UO-Commands-05#entry-api-uo-deletejournal) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletejournal) · [Español](ES-UO-Commands-05#entry-api-uo-deletejournal) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletejournal) · [日本語](JA-UO-Commands-05#entry-api-uo-deletejournal) · [한국어](KO-UO-Commands-05#entry-api-uo-deletejournal)

<a name="entry-api-uo-deletejournal-uodeletejournal"></a>
## UO.DeleteJournal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-deletejournal-signatures-c"></a>
### Signatures C

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? text);
```

Supprime les lignes du journal local partagé.

<a name="entry-api-uo-deletejournal-paramètres"></a>
### Paramètres

- `text` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide. Facultatif uniquement pour DeleteJournal : lors de la transmission, les chaînes correspondantes sont supprimées sans tenir compte de la casse ; sans argument, la totalité du tampon est supprimée.

<a name="entry-api-uo-deletejournal-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur d'accès et la sélection de script actuelle sont réinitialisés.

<a name="entry-api-uo-deletejournal-comportement"></a>
### Comportement

- Le buffer partagé est disponible pour tous les scripts : les lignes supprimées ne sont plus présentes. Les instantanés précédemment enregistrés par d'autres scripts peuvent rester, mais leur index deviendra -1.
- Sans filtre de texte, l'intégralité du tampon Classic UO est effacée, y compris le système. Le fichier journal local et les messages du serveur ne sont pas supprimés.

<a name="entry-api-uo-deletejournal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-deletejournal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.DeleteJournal");
UO.DeleteJournal();
```

<a name="entry-api-uo-deletejournal-1-effacer-la-zone-de-journal-sélectionnée---script-direct"></a>
#### 1. Effacer la zone de journal sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. Toutes les lignes du buffer partagé sont supprimées.
- Le dernier compteur de recherche devient 0 ; Print peut ajouter une nouvelle ligne après l'effacement.

```csharp
UO.DeleteJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-deletejournal-2-effacer-avant-dattendre---fonction-de-script"></a>
#### 2. Effacer avant d'attendre - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La suppression a lieu avant que l'horodatage ne soit enregistré. 1000 - attente limitée en millisecondes.
- Un horodatage suffit généralement pour exclure les anciens messages ; Le nettoyage affecte également d'autres scripts.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-deletejournal-3-cocher-réinitialiser-lentrée-sélectionnée---classe-de-script"></a>
#### 3. Cocher Réinitialiser l'entrée sélectionnée - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après avoir nettoyé le script actuel index=-1, même si seule une partie du tampon a été supprimée.
- La variable texte stocke la copie précédemment lue et GetFoundedText a déjà été effacé.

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
        var text = UO.Journal(0);
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<a name="entry-api-uo-deletejournal-4-supprimer-uniquement-le-texte-correspondant---script-direct"></a>
#### 4. Supprimer uniquement le texte correspondant - script direct

**Paramètres et déroulement de l’exécution :**

- le texte contient deux sous-chaînes. Les lignes de l'un d'entre eux sont supprimées sans tenir compte de la casse ; les messages restants restent.
- found=0 s'il n'y a pas de nouveaux messages correspondants après la suppression. Le modèle vide dans cette implémentation correspond à toutes les chaînes.

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletejournal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-deletejournal-uodeletejournal--uodeletejournal"></a>
#### `UO.DeleteJournal()` — `UO.DeleteJournal()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](FR-Runtime-Helpers-9#helper-9e196c36580c027b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`](FR-Runtime-Helpers-F#helper-fda6a446931d9cc3): `bridge.DeleteJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](FR-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal()

        {

            bridge.DeleteJournal();

            SelectJournalEntry(null);

        }
```

<a name="entry-api-uo-deletejournal-uodeletejournaltext--uodeletejournalany"></a>
#### `UO.DeleteJournal(text)` — `UO.DeleteJournal(Any)`

**Paramètres:** `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](FR-Runtime-Helpers-7#helper-71e8848d1c868570).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](FR-Runtime-Helpers-6#helper-64562784cdf6cc56): `DeleteJournal((string)text)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deleteobject"></a>

[Українська](UO-Commands-06#entry-api-uo-deleteobject) · [Русский](RU-UO-Commands-06#entry-api-uo-deleteobject) · [English](EN-UO-Commands-04#entry-api-uo-deleteobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deleteobject) · [Français](FR-UO-Commands-05#entry-api-uo-deleteobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-deleteobject) · [Español](ES-UO-Commands-05#entry-api-uo-deleteobject) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deleteobject) · [日本語](JA-UO-Commands-05#entry-api-uo-deleteobject) · [한국어](KO-UO-Commands-05#entry-api-uo-deleteobject)

<a name="entry-api-uo-deleteobject-uodeleteobject"></a>
## UO.DeleteObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-deleteobject-signatures-c"></a>
### Signatures C

```csharp
void UO.DeleteObject(object? name);
```

Supprime le nom de l'objet stocké de la table d'exécution.

<a name="entry-api-uo-deleteobject-paramètres"></a>
### Paramètres

- `name` - Nom string dans la table Objets ; Seule cette entrée est supprimée.

<a name="entry-api-uo-deleteobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-deleteobject-comportement"></a>
### Comportement

- Lorsqu'un nom est trouvé, supprime l'entrée et imprime une confirmation ; S'il n'y a pas de nom, il imprime le message introuvable. L'objet serveur et son contenu ne sont pas supprimés.

<a name="entry-api-uo-deleteobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-deleteobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="entry-api-uo-deleteobject-1-supprimer-le-nom-créé---script-direct"></a>
#### 1. Supprimer le nom créé - script direct

**Paramètres et déroulement de l’exécution :**

- Seule la connexion temporaire avec le serial du personnage est supprimée.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="entry-api-uo-deleteobject-2-nom-manquant--fonction-de-script"></a>
#### 2. Nom manquant – Fonction de script

**Paramètres et déroulement de l’exécution :**

- Un nom manquant provoque un message de diagnostic.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="entry-api-uo-deleteobject-3-nom-du-magasin-dans-la-variable---classe-de-script"></a>
#### 3. Nom du magasin dans la variable - classe de script

**Paramètres et déroulement de l’exécution :**

- La variable string spécifie l'entrée exacte à supprimer.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deleteobject-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-deleteobject-uodeleteobjectname--uodeleteobjectstring"></a>
#### `UO.DeleteObject(name)` — `UO.DeleteObject(String)`

**Paramètres:** `name` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteObject`](FR-Runtime-Helpers-6#helper-685209be526cb232).
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](FR-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out int value)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](FR-Runtime-Helpers-C#helper-c398e54996674988): `objects.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} has been deleted")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void DeleteObject(string name)

        {

            if (objects.TryGet(name, out int value))

            {

                objects.Remove(name);

                SystemMessage($"Object {name} has been deleted");

            }

            else

                SystemMessage($"Object {name} not found");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dex"></a>

[Українська](UO-Commands-06#entry-api-uo-dex) · [Русский](RU-UO-Commands-06#entry-api-uo-dex) · [English](EN-UO-Commands-04#entry-api-uo-dex) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dex) · [Français](FR-UO-Commands-05#entry-api-uo-dex) · [Italiano](IT-UO-Commands-05#entry-api-uo-dex) · [Español](ES-UO-Commands-05#entry-api-uo-dex) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dex) · [日本語](JA-UO-Commands-05#entry-api-uo-dex) · [한국어](KO-UO-Commands-05#entry-api-uo-dex)

<a name="entry-api-uo-dex-uodex"></a>
## UO.Dex

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dex-signatures-c"></a>
### Signatures C

```csharp
int UO.Dex();
```

Lit l'agilité actuelle (Dexterity, DEX) du personnage.

<a name="entry-api-uo-dex-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-dex-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="entry-api-uo-dex-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Dexterity si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-dex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Dex();
UO.Print("Dex: " + Convert.ToString(result));
```

<a name="entry-api-uo-dex-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.Dex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-dex-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dex();
    await Delay(1000);
    var after = UO.Dex();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-dex-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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

        var value = UO.Dex();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dex-uodex--uodex"></a>
#### `UO.Dex()` — `UO.Dex()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-370b10fb1e8f9df6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](FR-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dexterity"></a>

[Українська](UO-Commands-06#entry-api-uo-dexterity) · [Русский](RU-UO-Commands-06#entry-api-uo-dexterity) · [English](EN-UO-Commands-04#entry-api-uo-dexterity) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dexterity) · [Français](FR-UO-Commands-05#entry-api-uo-dexterity) · [Italiano](IT-UO-Commands-05#entry-api-uo-dexterity) · [Español](ES-UO-Commands-05#entry-api-uo-dexterity) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dexterity) · [日本語](JA-UO-Commands-05#entry-api-uo-dexterity) · [한국어](KO-UO-Commands-05#entry-api-uo-dexterity)

<a name="entry-api-uo-dexterity-uodexterity"></a>
## UO.Dexterity

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dexterity-signatures-c"></a>
### Signatures C

```csharp
int UO.Dexterity();
```

Lit l'agilité actuelle (Dexterity, DEX) du personnage.

<a name="entry-api-uo-dexterity-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-dexterity-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="entry-api-uo-dexterity-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Dexterity si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-dexterity-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dexterity-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(result));
```

<a name="entry-api-uo-dexterity-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-dexterity-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dexterity();
    await Delay(1000);
    var after = UO.Dexterity();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-dexterity-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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

        var value = UO.Dexterity();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dexterity-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dexterity-uodexterity--uodexterity"></a>
#### `UO.Dexterity()` — `UO.Dexterity()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`](FR-Runtime-Helpers-1#helper-15de8bcbcf0cc470).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](FR-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dir"></a>

<a name="entry-api-uo-dir-uodir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="entry-api-uo-dir-uo-dir-signatures-c"></a>
<a name="entry-api-uo-dir-signatures-c"></a>
### Signatures C

```csharp
int UO.Dir();
```

Lit la direction du caractère à partir du modèle client.

<a name="entry-api-uo-dir-uo-dir-paramètres"></a>
<a name="entry-api-uo-dir-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-dir-uo-dir-valeur-de-retour"></a>
<a name="entry-api-uo-dir-valeur-de-retour"></a>
### Valeur de retour

int — direction mobile sans bit d'exécution : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour un mobile inconnu, 0 est renvoyé, ce qui signifie également le nord.

<a name="entry-api-uo-dir-uo-dir-comportement"></a>
<a name="entry-api-uo-dir-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dir-uo-dir-scripts-c-autonomes"></a>
<a name="entry-api-uo-dir-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dir-uo-dir-exemple-simple"></a>
<a name="entry-api-uo-dir-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="entry-api-uo-dir-uo-dir-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
<a name="entry-api-uo-dir-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La direction du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="entry-api-uo-dir-uo-dir-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
<a name="entry-api-uo-dir-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dir-uo-dir-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
<a name="entry-api-uo-dir-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Changement par rapport : direction du personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dir-uo-dir-implémentation-de-la-commande"></a>
<a name="entry-api-uo-dir-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dir-uo-dir-uodir--uodir"></a>
<a name="entry-api-uo-dir-uodir--uodir"></a>
#### `UO.Dir()` — `UO.Dir()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`](FR-Runtime-Helpers-3#helper-313e2091bc968b14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](FR-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-dir-uo-direction"></a>


<a name="entry-api-uo-direction"></a>

<a name="entry-api-uo-direction-uodirection"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="entry-api-uo-direction-uo-direction-signatures-c"></a>
<a name="entry-api-uo-direction-signatures-c"></a>
### Signatures C

```csharp
int UO.Direction();
```

Lit la direction du caractère à partir du modèle client.

<a name="entry-api-uo-direction-uo-direction-paramètres"></a>
<a name="entry-api-uo-direction-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-direction-uo-direction-valeur-de-retour"></a>
<a name="entry-api-uo-direction-valeur-de-retour"></a>
### Valeur de retour

int — direction mobile sans bit d'exécution : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour un mobile inconnu, 0 est renvoyé, ce qui signifie également le nord.

<a name="entry-api-uo-direction-uo-direction-comportement"></a>
<a name="entry-api-uo-direction-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-direction-uo-direction-scripts-c-autonomes"></a>
<a name="entry-api-uo-direction-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-direction-uo-direction-exemple-simple"></a>
<a name="entry-api-uo-direction-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="entry-api-uo-direction-uo-direction-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
<a name="entry-api-uo-direction-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La direction du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="entry-api-uo-direction-uo-direction-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
<a name="entry-api-uo-direction-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-direction-uo-direction-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
<a name="entry-api-uo-direction-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Changement par rapport : direction du personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-direction-uo-direction-implémentation-de-la-commande"></a>
<a name="entry-api-uo-direction-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-direction-uo-direction-uodirection--uodirection"></a>
<a name="entry-api-uo-direction-uodirection--uodirection"></a>
#### `UO.Direction()` — `UO.Direction()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`](FR-Runtime-Helpers-2#helper-28f4310893d7bccc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](FR-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-disarm"></a>

[Українська](UO-Commands-06#entry-api-uo-disarm) · [Русский](RU-UO-Commands-06#entry-api-uo-disarm) · [English](EN-UO-Commands-05#entry-api-uo-disarm) · [Deutsch](DE-UO-Commands-05#entry-api-uo-disarm) · [Français](FR-UO-Commands-05#entry-api-uo-disarm) · [Italiano](IT-UO-Commands-05#entry-api-uo-disarm) · [Español](ES-UO-Commands-05#entry-api-uo-disarm) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-disarm) · [日本語](JA-UO-Commands-05#entry-api-uo-disarm) · [한국어](KO-UO-Commands-05#entry-api-uo-disarm)

<a name="entry-api-uo-disarm-uodisarm"></a>
## UO.Disarm

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-disarm-signatures-c"></a>
### Signatures C

```csharp
int UO.Disarm();
```

Supprime les armes et les boucliers des mains : couches 1 et 2. N'affecte pas les vêtements.

<a name="entry-api-uo-disarm-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-disarm-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie) - opération locale acceptée, 0 (condition non remplie) - refus. Ceci n'est pas une confirmation du serveur, ni ID, ni une quantité. Le serveur peut échouer plus tard ; vérifiez l'équipement réel après avoir répondu.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-disarm-comportement"></a>
### Comportement

- Besoin d'éléments chargés et de glisser à main levée. Une fois retiré, le sac à dos lui-même self est requis : le sac à dos de rechange GrabBag n'est pas utilisé. Les articles inconnus, détruits et inadaptés sont rejetés. Les éléments d'autres personnes ne peuvent pas être supprimés via UnequipItems. Un ensemble n'est pas une transaction atomique.
- EquipItems/UnequipItems applique DressSpeed après l'opération acceptée avant l'élément suivant ; Disarm/Undress - après chaque couche occupée. Le retrait respecte en outre DropDelay lorsque le carry est accepté. Les mêmes paramètres des autres environnements d'exécution ne changent pas ; l'accélération ne remplace pas les limitations du serveur.
- Un formulaire d'appel incorrect, un nom de couche inconnu ou une valeur qui n'est pas convertible en nombre peuvent provoquer une erreur de script au lieu de 0. L'instantané de l'équipement contient uniquement des données déjà chargées. Dans l'assistant, ChangeAndConfirm layer=1 est la main droite : autre chose, passer son vrai layer.
- Pour un tableau, 1 signifie que toutes les opérations répertoriées sont acceptées ; en cas de refus 0 est renvoyé. Les éléments restants sont toujours traités, il n'y a pas de restauration. Un tableau vide produit 1 sans action. Disarm/Undress donne 1 également lorsque les couches requises sont déjà vides ; un échec partiel donne 0.
- [UO.EquipItems](FR-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](FR-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](FR-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](FR-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](FR-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-disarm-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-disarm-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Disarm();
UO.Print("Disarm: " + Convert.ToString(result));
```

<a name="entry-api-uo-disarm-1-disarm---un-élément-ou-un-calque-sélectionné---script-direct"></a>
#### 1. Disarm - Un élément ou un calque sélectionné - script direct

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, sélectionnez l'élément approprié dans le jeu : lasttarget - son ID. Dans l'exemple Equip/WearItem, la couche 1 nécessite une arme secondaire. Unequip(1) retire la main droite ; Disarm/Undress fonctionnent avec leurs propres calques fixes. Il n'y a pas de replay automatique après un refus.

```csharp
return UO.Disarm();
```

<a name="entry-api-uo-disarm-2-disarm---deux-éléments-et-enregistrés-id---fonction-de-script"></a>
#### 2. Disarm - Deux éléments et enregistrés ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- Pour équiper, 0x0F5E est un exemple d'épée, 0x1B76 est un exemple de bouclier. FindType les recherche parmi les éléments chargés du sac à dos, ASC convertit l'hex-ID renvoyé. Pour la suppression, les propres couches actuelles sont lues. Si l'élément requis n'est pas disponible, le script se termine. Le tableau stocke deux ID ; Chaque élément est transféré entièrement.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Disarm();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-disarm-3-disarm---fonction-complète-avec-attente-limitée---classe-de-script"></a>
#### 3. Disarm - Fonction complète avec attente limitée - classe de script

**Paramètres et déroulement de l’exécution :**

- ChangeAndConfirm exécute la commande une fois. Vérifie ensuite l'état réel jusqu'à 20 fois avec une pause de 100 ms. 1 - le contrôle a vu l'état attendu, 0 - échec ou attente expirée. C'est le résultat de notre assistant, pas une nouvelle commande intégrée. L’appel de l’opération elle-même peut également prendre du temps.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Disarm())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(1) + 1)];
        layers[0] = 1;
        layers[1] = 2;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-disarm-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-disarm-uodisarm--uodisarm"></a>
#### `UO.Disarm()` — `UO.Disarm()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Disarm`](FR-Runtime-Helpers-B#helper-b6fdeabdeb9dfb7a).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](FR-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(weaponLayers, "Weapons disarmed.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dist"></a>

[Українська](UO-Commands-06#entry-api-uo-dist) · [Русский](RU-UO-Commands-06#entry-api-uo-dist) · [English](EN-UO-Commands-05#entry-api-uo-dist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dist) · [Français](FR-UO-Commands-05#entry-api-uo-dist) · [Italiano](IT-UO-Commands-05#entry-api-uo-dist) · [Español](ES-UO-Commands-05#entry-api-uo-dist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dist) · [日本語](JA-UO-Commands-05#entry-api-uo-dist) · [한국어](KO-UO-Commands-05#entry-api-uo-dist)

<a name="entry-api-uo-dist-uodist"></a>
## UO.Dist

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dist-signatures-c"></a>
### Signatures C

```csharp
int UO.Dist(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calcule la distance en cellules entre deux points du monde : la plus grande des différences absolues entre X et Y.

<a name="entry-api-uo-dist-paramètres"></a>
### Paramètres

- `xfrom` — Coordonnée X du point de départ.
- `yfrom` — Coordonnée Y du point de départ.
- `xto` — La coordonnée d'affectation X.
- `yto` — La coordonnée d'affectation Y.

<a name="entry-api-uo-dist-valeur-de-retour"></a>
### Valeur de retour

int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.

<a name="entry-api-uo-dist-comportement"></a>
### Comportement

- Calculez uniquement les coordonnées : pas de lots, pas d'attente, pas de chargement de carte, pas de vérification d'obstacles, pas de Z, pas de carte du monde. L'équipe ne recherche pas de parcours praticable et ne garantit pas la réalisation de l'objectif. Les points doivent appartenir au même système de coordonnées ; éviter les obstacles peut allonger le chemin.
- Les quatre paramètres sont nécessaires. Envoyez les coordonnées mondiales int dans la plage documentée 0..65535. object ? dans la signature indique un adaptateur universel, pas le ID de l'article. Ces commandes n'ont pas de valeurs par défaut, de coordonnées à l'intérieur du coffre, de cinquième Z et de surcharge avec un seul objet.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

<a name="entry-api-uo-dist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="entry-api-uo-dist-1-calcul-direct---script-direct"></a>
#### 1. Calcul direct - script direct

**Paramètres et déroulement de l’exécution :**

- De (100,100) à (103,104) : les différences absolues sont 3 et 4, avec un maximum de 4. Les retours principaux int 4.
- int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

```csharp
return UO.Dist(100,100,103,104);
```

<a name="entry-api-uo-dist-2-vérifier-correctement-le-résultat-est-une-fonction-du-script"></a>
#### 2. Vérifier correctement le résultat est une fonction du script

**Paramètres et déroulement de l’exécution :**

- De (100,100) à (101,99) la distance est de 1. Une comparaison distincte de la distance <=2 donne true=1. Main renvoie "1:1" : la première unité est la distance, la seconde est le résultat logique de la comparaison.
- int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="entry-api-uo-dist-3-analyse-complète-du-script---classe-de-script"></a>
#### 3. Analyse complète du script - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Dist renvoie 4. RebuildTileDistance calcule les différences via Abs, les compare et renvoie la plus grande, tout comme 4. Principal renvoie "4:4". L'assistant est entièrement représenté dans l'exemple et n'est pas une autre commande moteur.
- int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dist-uodistxfrom-yfrom-xto-yto--uodistanyanyanyany"></a>
#### `UO.Dist(xfrom, yfrom, xto, yto)` — `UO.Dist(Any,Any,Any,Any)`

**Paramètres:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-65b6dee44d64cb21).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](FR-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](FR-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drag"></a>

[Українська](UO-Commands-06#entry-api-uo-drag) · [Русский](RU-UO-Commands-06#entry-api-uo-drag) · [English](EN-UO-Commands-05#entry-api-uo-drag) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drag) · [Français](FR-UO-Commands-05#entry-api-uo-drag) · [Italiano](IT-UO-Commands-05#entry-api-uo-drag) · [Español](ES-UO-Commands-05#entry-api-uo-drag) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drag) · [日本語](JA-UO-Commands-05#entry-api-uo-drag) · [한국어](KO-UO-Commands-05#entry-api-uo-drag)

<a name="entry-api-uo-drag-uodrag"></a>
## UO.Drag

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-drag-signatures-c"></a>
### Signatures C

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
```

Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans une fenêtre Windows.

<a name="entry-api-uo-drag-paramètres"></a>
### Paramètres

- `id` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `amount` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. S'il est absent, est égal à 0.
- `timeout` - Troisième argument facultatif : attendez le Picking observé jusqu'au nombre de millisecondes spécifié ; la valeur par défaut est 0. Une valeur négative équivaut à 0.
- `fromX` — Quatre formulaires int uniquement : le X initial de la souris en pixels de la fenêtre client.
- `fromY` — Souris initiale Y en pixels de la fenêtre client.
- `toX` — La fin X de la souris en pixels.
- `toY` — La fin Y de la souris en pixels.

<a name="entry-api-uo-drag-valeur-de-retour"></a>
### Valeur de retour

Avec les arguments 1..3 int : 1 — la demande de levage a été acceptée par le client (avec timeout>0 un curseur occupé a également été observé) ; 0 — levée rejetée ou délai d'attente expiré. Avec quatre arguments null : aucune valeur de retour. Ce n'est pas un élément ID.

<a name="entry-api-uo-drag-comportement"></a>
### Comportement

- Pour le transfert de jeu, la forme préférée est id[,amount[,timeout]] suivi de DropItem ou d'un simple MoveItem.
- Le formulaire fromX/fromY/toX/toY utilise les événements de la souris Windows : déplacer, appuyer, déplacer, relâcher. Il n'y a pas de confirmation du serveur et dépend du contenu/focus réel de la fenêtre.
- Un curseur occupé n'équivaut pas à un transfert réussi vers la destination. La capture et la libération sont des actions distinctes.

<a name="entry-api-uo-drag-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-drag-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="entry-api-uo-drag-1-ramassez-la-pile-entière-et-mettez-la-dans-votre-sac-à-dos---script-direct"></a>
#### 1. Ramassez la pile entière et mettez-la dans votre sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- butin - serial à AddObject. montant=0 signifie la pile entière ; -1/-1 définit la place automatique dans le gump.
- DropItem termine la capture du même runtime. La première signifie que la demande a été envoyée, pas la confirmation du serveur.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-2-participez-à-la-pile-avec-une-attente-limitée---fonction-de-script"></a>
#### 2. Participez à la pile avec une attente limitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- montant=10 — jusqu'à dix unités d'une pile ; timeout=500 ms.
- 44/55 - coordonnées à l'intérieur du sac à dos, pas sur la carte. Si l'élément ne peut pas être pris, DropItem n'est pas appelé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-3-vérifiez-les-mains-occupées-avant-de-saisir---cours-de-script"></a>
#### 3. Vérifiez les mains occupées avant de saisir - cours de script

**Paramètres et déroulement de l’exécution :**

- Un argument Drag signifie la pile entière et timeout=0.
- Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en même temps.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-drag-4-quatre-coordonnées-de-souris---script-direct"></a>
#### 4. Quatre coordonnées de souris - script direct

**Paramètres et déroulement de l’exécution :**

- Ce sont les pixels de la fenêtre : début (100,120), fin (260,180). Il n'y a pas de serial, de montant ou de délai d'attente.
- À utiliser uniquement lorsque les éléments requis se trouvent à ces endroits ; Pour les objets, l'adressage par serial est plus fiable.

```csharp
UO.Drag(100, 120, 260, 180);
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drag-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](FR-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](FR-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**Paramètres:** `id` (Any), `amount` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](FR-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](FR-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**Paramètres:** `id` (Any), `amount` (Any), `timeout` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](FR-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](FR-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](FR-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a name="entry-api-uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**Paramètres:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](FR-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](FR-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dragitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dragitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dragitem) · [English](EN-UO-Commands-05#entry-api-uo-dragitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dragitem) · [Français](FR-UO-Commands-05#entry-api-uo-dragitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dragitem) · [Español](ES-UO-Commands-05#entry-api-uo-dragitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dragitem) · [日本語](JA-UO-Commands-05#entry-api-uo-dragitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dragitem)

<a name="entry-api-uo-dragitem-uodragitem"></a>
## UO.DragItem

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dragitem-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

Récupère un élément spécifique et s'en souvient pour DropItem ce runtime.

<a name="entry-api-uo-dragitem-paramètres"></a>
### Paramètres

- `objID` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove.

<a name="entry-api-uo-dragitem-valeur-de-retour"></a>
### Valeur de retour

int 1 — le client a accepté la hausse ; 0 - article non trouvé ou PickUp refusé. Métadonnées de compatibilité object ? ne signifie pas un type de résultat arbitraire. Ce n'est pas serial.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-dragitem-comportement"></a>
### Comportement

- Les deux arguments sont requis. Il n’y a pas d’attente de confirmation intégrée ; le formulaire Drag(id,amount,timeout) ajoute une attente pour le Picking local.
- Après une capture réussie, terminez l'action DropItem. Un élément récupéré manuellement par la souris ne définit pas la mémoire DragItem de ce runtime.

<a name="entry-api-uo-dragitem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dragitem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dragitem-1-augmenter-la-pile-entière---script-direct"></a>
#### 1. Augmenter la pile entière - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=loot via AddObject, Count=0 est la pile entière.
- La deuxième équipe laisse tomber le même objet ramassé.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-2-augmenter-cinq-unités---fonction-de-script"></a>
#### 2. Augmenter cinq unités - fonction de script

**Paramètres et déroulement de l’exécution :**

- Remplacez ObjID par votre serial. Count=5 fait référence aux unités de la même pile.
- L'emplacement 44/55 se trouve à l'intérieur du sac à dos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-3-afficher-léchec-de-la-capture---classe-de-script"></a>
#### 3. Afficher l'échec de la capture - Classe de script

**Paramètres et déroulement de l’exécution :**

- picked — int 1/0.
- N'appelez pas DropItem après un échec de capture : le curseur peut appartenir à une autre activité.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dragitem-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**Paramètres:** `objID` (Any), `count` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](FR-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dress"></a>

[Українська](UO-Commands-06#entry-api-uo-dress) · [Русский](RU-UO-Commands-06#entry-api-uo-dress) · [English](EN-UO-Commands-05#entry-api-uo-dress) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dress) · [Français](FR-UO-Commands-05#entry-api-uo-dress) · [Italiano](IT-UO-Commands-05#entry-api-uo-dress) · [Español](ES-UO-Commands-05#entry-api-uo-dress) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [日本語](JA-UO-Commands-05#entry-api-uo-dress) · [한국어](KO-UO-Commands-05#entry-api-uo-dress)

<a name="entry-api-uo-dress-uodress"></a>
## UO.Dress

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dress-signatures-c"></a>
### Signatures C

```csharp
void UO.Dress(object? name);
```

Restaure un ensemble de vêtements nommé précédemment enregistré.

<a name="entry-api-uo-dress-paramètres"></a>
### Paramètres

- `name` — Nom de chaîne de l'ensemble, tel que « voyage » ou « bataille ». Les noms ne sont pas sensibles à la casse. Les ensembles de vêtements et d'armes sont conservés séparément : le même nom est autorisé dans les deux cas. Ce n'est pas une chose ID ou un nom de fichier. Seul SetDress autorise l'absence de nom : alors un ensemble séparé est enregistré pour DressSavedSet/EquipDressSet.

<a name="entry-api-uo-dress-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; n'attribuez pas le résultat et ne le comparez pas à true. L'enregistrement et la suppression modifient l'entrée et non l'équipement.

<a name="entry-api-uo-dress-comportement"></a>
### Comportement

- Vêtements : couches 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armes : 1 et 2 uniquement. Les cheveux, la barbe, le sac à dos, l'animal et la banque ne sont pas inclus dans ces ensembles.
- Les éléments spécifiques serial déjà chargés sont enregistrés dans leurs propres couches. Enregistrer à nouveau le même nom remplace l'entrée. Les calques vides ont également du sens : une fois restaurés, les calques occupés correspondants seront libérés dans leur propre sac à dos. Par conséquent, un ensemble complètement vide enregistré supprime les éléments de ses calques.
- L'ensemble est stocké dans l'état d'exécution. L'appel lui-même ne crée pas de fichier et ne garantit pas que l'ensemble sera transféré vers un autre profil ou un nouveau runtime. Tout d’abord, enregistrez l’ensemble souhaité dans son état utilisé. Le chargement/sauvegarde de l'état général du client est un mécanisme distinct.
- Une correspondance exacte entre le ID actuel et enregistré est ignorée, sans être à nouveau utilisée/relancée. Un élément manquant n'est pas remplacé par un type similaire. L'échec d'une opération n'annule pas celles qui ont réussi et n'interfère pas avec les tentatives des autres ; Il n'y a pas de restauration automatique. Besoin d'une connexion et de trucs chargés. Une fois retiré, un véritable sac à dos est utilisé.
- UO.Set("equipfordress", 0) sélectionne la demande d'utilisation de l'élément (mode initial) ; valeur non nulle - ramassage/équipement. La couche portable souhaitée est vérifiée dans les deux modes. Un article déjà porté ne peut pas être remplacé par un usage répété. DressSpeed est valable après la demande acceptée, le retrait respecte en outre DropDelay.
- Dress et Arm renvoient void même en cas d'échec. Le message indiquant que les demandes ont été acceptées ne signifie pas une confirmation par le serveur. Pour une continuation en fonction de l'enfilage, vérifiez les couches réelles avec des attentes limitées.
- [UO.SetDress](FR-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](FR-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](FR-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](FR-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](FR-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](FR-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dress-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dress-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="entry-api-uo-dress-1-utilisation-directe---script-direct"></a>
#### 1. Utilisation directe - script direct

**Paramètres et déroulement de l’exécution :**

- L'ensemble requis doit être enregistré au préalable dans le même état d'exécution. N'appelez pas SetDress/SetArm juste avant chaque restauration : cela écrasera la cible avec les éléments actuels.

```csharp
UO.Dress("travel");
```

<a name="entry-api-uo-dress-2-noms-et-mode-de-requête---fonction-de-script"></a>
#### 2. Noms et mode de requête - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Une adresse d'équipement non nulle sélectionne le ramassage/l'équipement ; 350 — millisecondes DressSpeed. Ces paramètres restent au moment de l'exécution après l'exemple. Le retrait et l'enfilage sont décidés par le serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

<a name="entry-api-uo-dress-3-script-dassistance-complet---classe-de-script"></a>
#### 3. Script d'assistance complet - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — ID éléments qui doivent être inclus dans un ensemble précédemment enregistré. La couche de contrôle 3 signifie chaussures, 1 signifie main droite. AwaitSlot effectue des vérifications jusqu'à 20 avec une pause ms de 100 et ne répète pas la commande. Cela confirme uniquement l'élément sélectionné, pas l'ensemble de l'ensemble.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dress-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dress-uodressname--uodressstring"></a>
#### `UO.Dress(name)` — `UO.Dress(String)`

**Paramètres:** `name` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Dress`](FR-Runtime-Helpers-B#helper-b3be775c9379309e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](FR-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dresssavedset"></a>

[Українська](UO-Commands-06#entry-api-uo-dresssavedset) · [Русский](RU-UO-Commands-06#entry-api-uo-dresssavedset) · [English](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [Français](FR-UO-Commands-05#entry-api-uo-dresssavedset) · [Italiano](IT-UO-Commands-05#entry-api-uo-dresssavedset) · [Español](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [日本語](JA-UO-Commands-06#entry-api-uo-dresssavedset) · [한국어](KO-UO-Commands-05#entry-api-uo-dresssavedset)

<a name="entry-api-uo-dresssavedset-uodresssavedset"></a>
## UO.DressSavedSet

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dresssavedset-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.DressSavedSet();
```

Restaure un ensemble de vêtements enregistré en appelant UO.SetDress() sans nom.

<a name="entry-api-uo-dresssavedset-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-dresssavedset-valeur-de-retour"></a>
### Valeur de retour

En fait, drapeau numérique int : 1 (condition remplie) - toutes les demandes nécessaires sont acceptées localement ou les couches nécessaires correspondent déjà ; 0 (condition non remplie) - aucune numérotation, aucune connexion ou au moins une demande a été rejetée. Inscription object ? permet cela int. Il ne s'agit pas de ID, du nombre d'articles portés ou de la confirmation du serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-dresssavedset-comportement"></a>
### Comportement

- Vêtements : couches 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armes : 1 et 2 uniquement. Les cheveux, la barbe, le sac à dos, l'animal et la banque ne sont pas inclus dans ces ensembles.
- Les éléments spécifiques serial déjà chargés sont enregistrés dans leurs propres couches. Enregistrer à nouveau le même nom remplace l'entrée. Les calques vides ont également du sens : une fois restaurés, les calques occupés correspondants seront libérés dans leur propre sac à dos. Par conséquent, un ensemble complètement vide enregistré supprime les éléments de ses calques.
- L'ensemble est stocké dans l'état d'exécution. L'appel lui-même ne crée pas de fichier et ne garantit pas que l'ensemble sera transféré vers un autre profil ou un nouveau runtime. Tout d’abord, enregistrez l’ensemble souhaité dans son état utilisé. Le chargement/sauvegarde de l'état général du client est un mécanisme distinct.
- Une correspondance exacte entre le ID actuel et enregistré est ignorée, sans être à nouveau utilisée/relancée. Un élément manquant n'est pas remplacé par un type similaire. L'échec d'une opération n'annule pas celles qui ont réussi et n'interfère pas avec les tentatives des autres ; Il n'y a pas de restauration automatique. Besoin d'une connexion et de trucs chargés. Une fois retiré, un véritable sac à dos est utilisé.
- UO.Set("equipfordress", 0) sélectionne la demande d'utilisation de l'élément (mode initial) ; valeur non nulle - ramassage/équipement. La couche portable souhaitée est vérifiée dans les deux modes. Un article déjà porté ne peut pas être remplacé par un usage répété. DressSpeed est valable après la demande acceptée, le retrait respecte en outre DropDelay.
- Dress et Arm renvoient null même en cas d'échec. Le message indiquant que les demandes ont été acceptées ne signifie pas une confirmation par le serveur. Pour une continuation en fonction de l'enfilage, vérifiez les couches réelles avec des attentes limitées.
- [UO.SetDress](FR-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](FR-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](FR-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](FR-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](FR-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](FR-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dresssavedset-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dresssavedset-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dresssavedset-1-utilisation-directe---script-direct"></a>
#### 1. Utilisation directe - script direct

**Paramètres et déroulement de l’exécution :**

- L'ensemble requis doit être enregistré au préalable dans le même état d'exécution. N'appelez pas SetDress/SetArm juste avant chaque restauration : cela écrasera la cible avec les éléments actuels.

```csharp
return UO.DressSavedSet();
```

<a name="entry-api-uo-dresssavedset-2-noms-et-mode-de-requête---fonction-de-script"></a>
#### 2. Noms et mode de requête - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Une adresse d'équipement non nulle sélectionne le ramassage/l'équipement ; 350 — millisecondes DressSpeed. Ces paramètres restent au moment de l'exécution après l'exemple. Le retrait et l'enfilage sont décidés par le serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

<a name="entry-api-uo-dresssavedset-3-script-dassistance-complet---classe-de-script"></a>
#### 3. Script d'assistance complet - Classe de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — ID éléments qui doivent être inclus dans un ensemble précédemment enregistré. La couche de contrôle 3 signifie chaussures, 1 signifie main droite. AwaitSlot effectue des vérifications jusqu'à 20 avec une pause ms de 100 et ne répète pas la commande. Cela confirme uniquement l'élément sélectionné, pas l'ensemble de l'ensemble.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dresssavedset-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dresssavedset-uodresssavedset--uodresssavedset"></a>
#### `UO.DressSavedSet()` — `UO.DressSavedSet()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-574baa3a98f5d093).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](FR-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dressspeed"></a>

[Українська](UO-Commands-06#entry-api-uo-dressspeed) · [Русский](RU-UO-Commands-06#entry-api-uo-dressspeed) · [English](EN-UO-Commands-05#entry-api-uo-dressspeed) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dressspeed) · [Français](FR-UO-Commands-05#entry-api-uo-dressspeed) · [Italiano](IT-UO-Commands-05#entry-api-uo-dressspeed) · [Español](ES-UO-Commands-05#entry-api-uo-dressspeed) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [日本語](JA-UO-Commands-06#entry-api-uo-dressspeed) · [한국어](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dressspeed-uodressspeed"></a>
## UO.DressSpeed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dressspeed-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? value);
```

Lit ou définit la pause entre les opérations d'habillage/déshabillage dans l'exécution en cours. Permet d'éviter d'envoyer une série d'actions trop rapidement pour les règles du serveur.

<a name="entry-api-uo-dressspeed-paramètres"></a>
### Paramètres

- `value` - Millisecondes facultatives. Sans argument - lecture ; avec argument, la valeur est limitée à 10..10000. La valeur initiale du temps d'exécution peut être 0 si le délai n'a pas encore été spécifié ; Vous ne pouvez pas écrire 0 en utilisant cette commande.

<a name="entry-api-uo-dressspeed-valeur-de-retour"></a>
### Valeur de retour

Sans argument : int, millisecondes actuelles. Avec argument : null, pas de valeur de retour ; puis lisez UO.DressSpeed() séparément. Ce n'est pas bool.

<a name="entry-api-uo-dressspeed-comportement"></a>
### Comportement

- EquipItems/UnequipItems applique DressSpeed après l'opération acceptée avant l'élément suivant ; Disarm/Undress - après chaque couche occupée. Le retrait respecte en outre DropDelay lorsque le carry est accepté. Les mêmes paramètres des autres environnements d'exécution ne changent pas ; l'accélération ne remplace pas les limitations du serveur.
- [UO.EquipItems](FR-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](FR-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](FR-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](FR-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](FR-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-dressspeed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dressspeed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dressspeed-1-dressspeed---1---script-direct"></a>
#### 1. DressSpeed - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Lisez la pause en cours et sélectionnez le minimum pour la prochaine série ; 0 signifie un délai qui n'a pas encore été spécifié.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dressspeed-2-dressspeed--2--fonction-de-script"></a>
#### 2. DressSpeed — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Réglez 350 ms et vérifiez la valeur stockée séparément. Vous ne pouvez pas affecter le résultat d'un setter à une variable : setter renvoie Unit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="entry-api-uo-dressspeed-3-dressspeed---3---classe-de-scénario"></a>
#### 3. DressSpeed - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ConfigureDressDelay accepte le paramètre de script. 15000 est limité à 10000 ms ; L'assistant renvoie les millisecondes réellement enregistrées.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dressspeed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dressspeed-uodressspeed--uodressspeed"></a>
#### `UO.DressSpeed()` — `UO.DressSpeed()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](FR-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a name="entry-api-uo-dressspeed-uodressspeedvalue--uodressspeedany"></a>
#### `UO.DressSpeed(value)` — `UO.DressSpeed(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](FR-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drop"></a>

[Українська](UO-Commands-06#entry-api-uo-drop) · [Русский](RU-UO-Commands-06#entry-api-uo-drop) · [English](EN-UO-Commands-05#entry-api-uo-drop) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drop) · [Français](FR-UO-Commands-05#entry-api-uo-drop) · [Italiano](IT-UO-Commands-05#entry-api-uo-drop) · [Español](ES-UO-Commands-05#entry-api-uo-drop) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drop) · [日本語](JA-UO-Commands-06#entry-api-uo-drop) · [한국어](KO-UO-Commands-05#entry-api-uo-drop)

<a name="entry-api-uo-drop-uodrop"></a>
## UO.Drop

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-drop-signatures-c"></a>
### Signatures C

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.

<a name="entry-api-uo-drop-paramètres"></a>
### Paramètres

- `object` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `objID` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. En abrégé, sans compter, c'est 0.
- `destination` - Uniquement sous la forme à trois arguments : Numéro de série du conteneur ou nom de l'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans lui un sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le bon conteneur. ground ou 0 sélectionne explicitement le terrain ; -1—le même sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `x` - Uniquement sous forme de cinq arguments : destination du monde X sur terre.
- `y` — Monde Y pour la forme à cinq arguments.
- `z` — Hauteur du monde pour la forme à cinq arguments.

<a name="entry-api-uo-drop-valeur-de-retour"></a>
### Valeur de retour

int 1—demande de transfert complet acceptée par le client ; 0 - échec. La forme compatible à cinq arguments a les métadonnées de object?, mais renvoie en réalité également int 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris : utilisez DropItem pour cela.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-drop-comportement"></a>
### Comportement

- Les formulaires avec les arguments 1, 2, 3 et 5 sont enregistrés. Il n’existe pas de formulaire à quatre arguments.
- Drop(item) transfère la totalité de la pile au sol en dessous ; Drop(item,count) spécifie les unités ; Drop(item,count,destination) autorise le conteneur.
- Drop(item,count,X,Y,Z) signifie toujours atterrir. Pour un conteneur avec des coordonnées gump, utilisez MoveItem.
- Des restrictions de levage, DropCheckCoord et de vérification du serveur s'appliquent. L'équipe n'attend pas de confirmation séparée de livraison.

<a name="entry-api-uo-drop-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-drop-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="entry-api-uo-drop-1-toute-la-pile-est-sous-vos-pieds---un-script-direct"></a>
#### 1. Toute la pile est sous vos pieds - un script direct

**Paramètres et déroulement de l’exécution :**

- object=loot via AddObject, count=0 par défaut.
- Destination - le point actuel du personnage au sol.

```csharp
var ok = UO.Drop("loot");
```

<a name="entry-api-uo-drop-2-cinq-unités-dans-un-sac-à-dos---fonction-de-script"></a>
#### 2. Cinq unités dans un sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- count=5 unités d'une pile ; destination=backpack.
- Le troisième argument ici est un conteneur, pas X.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="entry-api-uo-drop-3-point-explicite-sur-le-terrain---classe-de-scénario"></a>
#### 3. Point explicite sur le terrain - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Remplacez ObjID par votre serial ; Count=0 pile entière ; X/Y/Z=1445/1690/0.
- Pour ce formulaire, la troisième valeur est X. Le Drag préliminaire n'est pas nécessaire.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drop-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**Paramètres:** `object` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**Paramètres:** `object` (Any), `count` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**Paramètres:** `object` (Any), `count` (Any), `destination` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**Paramètres:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](FR-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropcheckcoord"></a>

[Українська](UO-Commands-06#entry-api-uo-dropcheckcoord) · [Русский](RU-UO-Commands-06#entry-api-uo-dropcheckcoord) · [English](EN-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Français](FR-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Español](ES-UO-Commands-05#entry-api-uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropcheckcoord) · [日本語](JA-UO-Commands-06#entry-api-uo-dropcheckcoord) · [한국어](KO-UO-Commands-05#entry-api-uo-dropcheckcoord)

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord"></a>
## UO.DropCheckCoord

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dropcheckcoord-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
```

Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.

<a name="entry-api-uo-dropcheckcoord-paramètres"></a>
### Paramètres

- `value` — Valeur facultative : 0 désactive, int non nul est activé. Sans argument, l'état est seulement lu.

<a name="entry-api-uo-dropcheckcoord-valeur-de-retour"></a>
### Valeur de retour

int 0/1 — état actuel après un éventuel enregistrement ; les deux formes renvoient un nombre.

<a name="entry-api-uo-dropcheckcoord-comportement"></a>
### Comportement

- MoveItemChecked lorsqu'il est attribué à un terrain et que le drapeau est allumé, rejette la distance Chebyshev X/Y supérieure aux cellules 2 du personnage. La vérification ne modifie pas les coordonnées et ne vérifie pas l'autorisation de transfert du serveur. Les affectations de conteneurs ne se limitent pas à cet indicateur.

<a name="entry-api-uo-dropcheckcoord-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dropcheckcoord-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropcheckcoord-1-indicateur-de-lecture---script-direct"></a>
#### 1. Indicateur de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Read renvoie le paramètre normalisé actuel.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-dropcheckcoord-2-activer-la-protection-de-plage---fonction-de-script"></a>
#### 2. Activer la protection de plage - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les transferts terrestres via MoveItemChecked sont désormais limités à deux cases.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="entry-api-uo-dropcheckcoord-3-restaurer-les-paramètres---classe-de-script"></a>
#### 3. Restaurer les paramètres - Classe de script

**Paramètres et déroulement de l’exécution :**

- La valeur d'origine est enregistrée et restaurée explicitement.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropcheckcoord-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropdelay"></a>

[Українська](UO-Commands-06#entry-api-uo-dropdelay) · [Русский](RU-UO-Commands-06#entry-api-uo-dropdelay) · [English](EN-UO-Commands-05#entry-api-uo-dropdelay) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropdelay) · [Français](FR-UO-Commands-05#entry-api-uo-dropdelay) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropdelay) · [Español](ES-UO-Commands-05#entry-api-uo-dropdelay) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [日本語](JA-UO-Commands-06#entry-api-uo-dropdelay) · [한국어](KO-UO-Commands-05#entry-api-uo-dropdelay)

<a name="entry-api-uo-dropdelay-uodropdelay"></a>
## UO.DropDelay

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dropdelay-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
```

Lit ou modifie le délai d'exécution GrabDelay utilisé par les transferts d'éléments.

<a name="entry-api-uo-dropdelay-paramètres"></a>
### Paramètres

- `value` — Délai facultatif en millisecondes ; les limites du pont à 50..10000.

<a name="entry-api-uo-dropdelay-valeur-de-retour"></a>
### Valeur de retour

Sans argument int avec le courant GrabDelay. Le formulaire de saisie renvoie null, bien que les métadonnées des deux formulaires contiennent object?.

<a name="entry-api-uo-dropdelay-comportement"></a>
### Comportement

- SetDropDelay et GetDropDelay utilisent State. GrabDelay. Le paramètre spécifie le délai client des transferts, plutôt que la confirmation de leur achèvement par le serveur.

<a name="entry-api-uo-dropdelay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dropdelay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropdelay-1-délai-de-lecture---script-direct"></a>
#### 1. Délai de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Read renvoie des millisecondes.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="entry-api-uo-dropdelay-2-définir-le-délai---fonction-de-script"></a>
#### 2. Définir le délai - Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'entrée définit 250 ms.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="entry-api-uo-dropdelay-3-bordure-inférieure---classe-de-script"></a>
#### 3. Bordure inférieure - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le zéro est limité à 50 ms, après quoi il revient à sa valeur précédente.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropdelay-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](FR-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](FR-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="entry-api-uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](FR-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](FR-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drophere"></a>

[Українська](UO-Commands-06#entry-api-uo-drophere) · [Русский](RU-UO-Commands-06#entry-api-uo-drophere) · [English](EN-UO-Commands-05#entry-api-uo-drophere) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drophere) · [Français](FR-UO-Commands-05#entry-api-uo-drophere) · [Italiano](IT-UO-Commands-05#entry-api-uo-drophere) · [Español](ES-UO-Commands-05#entry-api-uo-drophere) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drophere) · [日本語](JA-UO-Commands-06#entry-api-uo-drophere) · [한국어](KO-UO-Commands-05#entry-api-uo-drophere)

<a name="entry-api-uo-drophere-uodrophere"></a>
## UO.DropHere

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-drophere-signatures-c"></a>
### Signatures C

```csharp
int UO.DropHere(object? @object);
```

Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.

<a name="entry-api-uo-drophere-paramètres"></a>
### Paramètres

- `object` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.

<a name="entry-api-uo-drophere-valeur-de-retour"></a>
### Valeur de retour

int 1 — la demande de transfert a été acceptée par le client ; 0 - non terminé. Ce n'est pas serial ou une confirmation du serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-drophere-comportement"></a>
### Comportement

- Un formulaire a été enregistré avec exactement un argument. Pour une partie de la pile, utilisez Drop(item,count) ou MoveItem.
- X/Y/Z sont extraits du personnage lors de l'appel. Aucun DragItem préalable n'est requis.

<a name="entry-api-uo-drophere-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-drophere-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="entry-api-uo-drophere-1-lancer-un-objet-connu---script-direct"></a>
#### 1. Lancer un objet connu - script direct

**Paramètres et déroulement de l’exécution :**

- object - serial, remplacer par réel.
- La pile entière est transférée au personnage.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="entry-api-uo-drophere-2-utiliser-le-nom-enregistré---fonction-de-script"></a>
#### 2. Utiliser le nom enregistré - Fonction de script

**Paramètres et déroulement de l’exécution :**

- le butin est spécifié via AddObject.
- Exists vérifie la disponibilité plutôt que l'autorisation du serveur à migrer.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drophere-3-gérer-léchec-du-client---classe-de-script"></a>
#### 3. Gérer l'échec du client - Classe de script

**Paramètres et déroulement de l’exécution :**

- ok — int 1/0.
- Pour confirmer le résultat du serveur, vérifiez séparément la position et le conteneur de l'élément.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drophere-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**Paramètres:** `object` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](FR-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](FR-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](FR-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dropitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dropitem) · [English](EN-UO-Commands-05#entry-api-uo-dropitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropitem) · [Français](FR-UO-Commands-05#entry-api-uo-dropitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropitem) · [Español](ES-UO-Commands-05#entry-api-uo-dropitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropitem) · [日本語](JA-UO-Commands-06#entry-api-uo-dropitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dropitem)

<a name="entry-api-uo-dropitem-uodropitem"></a>
## UO.DropItem

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dropitem-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

Réinitialise un élément précédemment récupéré avec succès par Drag/DragItem dans le même runtime.

<a name="entry-api-uo-dropitem-paramètres"></a>
### Paramètres

- `moveIntoID` — Destination série, backpack ou nom d'ensemble AddObject. Le chiffre 0 signifie terre. Utilisez backpack plutôt que self : cet argument de bas niveau résout self en serial d'un personnage.
- `x` — Pour un récipient — placer à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde X.
- `y` — Pour un récipient — placer à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde Y.
- `z` — Réinitialiser la hauteur ; dans le conteneur généralement 0, au sol le point Z réel.

<a name="entry-api-uo-dropitem-valeur-de-retour"></a>
### Valeur de retour

int 1 - la réinitialisation a été envoyée et le curseur est marqué Dropped ; 0 - Il n'y a pas eu de DragItem réussi, le curseur a changé/n'est pas accessible ou l'affectation n'est pas valide. Métadonnées object ? la compatibilité ne change pas ce résultat. Ce n'est pas une quantité ou un serial.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-dropitem-comportement"></a>
### Comportement

- Les quatre arguments sont requis. Cette option ne reprend pas l'élément ; Drop et MoveItem effectuent un report complet serial.
- On vérifie que c'est bien l'élément mémorisé par ce runtime qui est retenu. Un objet pris par quelqu’un d’autre ou pris à la main ne doit pas tomber accidentellement.
- Après l'envoi, la mémoire de capture est effacée. Le paramètre GrabDelay ajoute une pause au flux de script. Une panne de serveur est possible après le retour.

<a name="entry-api-uo-dropitem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dropitem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropitem-1-espace-sac-à-dos-automatique---script-direct"></a>
#### 1. Espace sac à dos automatique - script direct

**Paramètres et déroulement de l’exécution :**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- La capture réussie est vérifiée avant la publication.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-2-espace-à-lintérieur-du-coffre---fonction-script"></a>
#### 2. Espace à l'intérieur du coffre - fonction script

**Paramètres et déroulement de l’exécution :**

- la poitrine est spécifiée via AddObject. X=60/Y=70 — coordonnées dans son gump.
- montant=10 fait référence au Drag, DropItem n'a pas son propre montant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-3-placer-au-sol-sous-le-personnage---classe-scénario"></a>
#### 3. Placer au sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- MoveIntoID=0 sélectionne clairement le terrain.
- X/Y/Z est le point du monde, pas les coordonnées du conteneur.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropitem-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**Paramètres:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](FR-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dump"></a>

[Українська](UO-Commands-06#entry-api-uo-dump) · [Русский](RU-UO-Commands-06#entry-api-uo-dump) · [English](EN-UO-Commands-05#entry-api-uo-dump) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dump) · [Français](FR-UO-Commands-05#entry-api-uo-dump) · [Italiano](IT-UO-Commands-05#entry-api-uo-dump) · [Español](ES-UO-Commands-05#entry-api-uo-dump) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dump) · [日本語](JA-UO-Commands-06#entry-api-uo-dump) · [한국어](KO-UO-Commands-05#entry-api-uo-dump)

<a name="entry-api-uo-dump-uodump"></a>
## UO.Dump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dump-signatures-c"></a>
### Signatures C

```csharp
void UO.Dump();
void UO.Dump(object? @object);
```

Imprime un instantané de diagnostic d'un objet connu du client.

<a name="entry-api-uo-dump-paramètres"></a>
### Paramètres

- `object` - Facultatif serial/lien. Sans argument, bridge.LastTarget est utilisé.

<a name="entry-api-uo-dump-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-dump-comportement"></a>
### Comportement

- Le message contient serial sous la forme 0xXXXXXXX, nom, graphic/type, hue et X/Y/Z. Les champs sont lus à partir du modèle local ; un objet manquant donne un nom vide et des champs nuls. La commande ne demande pas les dernières propriétés du serveur.

<a name="entry-api-uo-dump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="entry-api-uo-dump-1-instantané-de-la-dernière-cible---script-direct"></a>
#### 1. Instantané de la dernière cible - script direct

**Paramètres et déroulement de l’exécution :**

- Un argument manquant signifie LastTarget.

```csharp
UO.Dump();
```

<a name="entry-api-uo-dump-2-self-shot---fonction-script"></a>
#### 2. Self-shot - fonction script

**Paramètres et déroulement de l’exécution :**

- Tous les champs sont spécifiques à votre propre personnage.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Dump("self");
    return null;
}
```

<a name="entry-api-uo-dump-3-instantané-de-lobjet-inspecté---classe-de-script"></a>
#### 3. Instantané de l'objet inspecté - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le test Exists sépare un modèle manquant d'un objet avec zéro champ.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="entry-api-uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**Paramètres:** `object` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dye"></a>

[Українська](UO-Commands-06#entry-api-uo-dye) · [Русский](RU-UO-Commands-06#entry-api-uo-dye) · [English](EN-UO-Commands-05#entry-api-uo-dye) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dye) · [Français](FR-UO-Commands-05#entry-api-uo-dye) · [Italiano](IT-UO-Commands-05#entry-api-uo-dye) · [Español](ES-UO-Commands-05#entry-api-uo-dye) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dye) · [日本語](JA-UO-Commands-06#entry-api-uo-dye) · [한국어](KO-UO-Commands-06#entry-api-uo-dye)

<a name="entry-api-uo-dye-uodye"></a>
## UO.Dye

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-dye-signatures-c"></a>
### Signatures C

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
```

Utilise l'élément de coloration transféré ; le deuxième argument prédéfinit l'objet UO.Wait-target.

<a name="entry-api-uo-dye-paramètres"></a>
### Paramètres

- `dyeObject` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.
- `target` - Objet facultatif/serial prochaine cible. Sans le deuxième argument, aucun nouvel objectif n’est fixé.

<a name="entry-api-uo-dye-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-dye-comportement"></a>
### Comportement

- La forme à deux arguments appelle d'abord WaitTargetObject(target), puis UseObject(dyeObject). La forme à un argument utilise uniquement le sujet. Il s'agit d'envoyer des actions ; la couleur, le droit de coloration et le total sont déterminés par le serveur.

<a name="entry-api-uo-dye-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-dye-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="entry-api-uo-dye-1-utiliser-un-objet-de-teinture--script-direct"></a>
#### 1. Utiliser un objet de teinture – Script direct

**Paramètres et déroulement de l’exécution :**

- Un appel à un argument ne spécifie pas de cible.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-2-cible-sélectionnée-de-couleur---fonction-de-script"></a>
#### 2. Cible sélectionnée de couleur - fonction de script

**Paramètres et déroulement de l’exécution :**

- Target est placé avant de double-cliquer sur le colorant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-3-noms-enregistrés---classe-de-script"></a>
#### 3. Noms enregistrés - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'exemple utilise les noms de teinture et de tissu précédemment enregistrés.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dye-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**Paramètres:** `dyeObject` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](FR-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](FR-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="entry-api-uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**Paramètres:** `dyeObject` (Any), `target` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](FR-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](FR-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


