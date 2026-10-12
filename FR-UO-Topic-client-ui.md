[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Client UI

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Affichez les messages, les fenêtres de service, affichez les objets et ouvrez IDE. Ces étapes ne remplacent pas l'envoi de la parole au serveur.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Print | [UO.Print](FR-UO-Topic-client-ui#uo-print) |
| ClientPrint | [UO.ClientPrint](FR-UO-Topic-client-ui#uo-clientprint) |
| Info Window | [UO.FillInfoWindow](FR-UO-Topic-client-ui#uo-fillinfowindow) · [UO.ClearInfoWindow](FR-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillNewWindow](FR-UO-Topic-client-ui#uo-fillnewwindow) |
| Text Window | [UO.TextOpen](FR-UO-Topic-client-ui#uo-textopen) · [UO.TextPrint](FR-UO-Topic-client-ui#uo-textprint) · [UO.TextClear](FR-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](FR-UO-Topic-client-ui#uo-textclose) |
| Des gommes simples | [UO.CloseSimpleGump](FR-UO-Topic-client-ui#uo-closesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](FR-UO-Topic-client-ui#uo-closeclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](FR-UO-Topic-client-ui#uo-circletrans) |
| Show Z | [UO.SetShowZ](FR-UO-Topic-client-ui#uo-setshowz) |
| Open IDE | [UO.OpenIDE](FR-UO-Topic-client-ui#uo-openide) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Messages

[UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.ClientPrint](FR-UO-Topic-client-ui#uo-clientprint) · [UO.ClientPrintEx](FR-UO-Topic-client-ui#uo-clientprintex) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.ColorPrint](FR-UO-Topic-client-ui#uo-colorprint) · [UO.ConsolePrint](FR-UO-Topic-client-ui#uo-consoleprint) · [UO.ServerPrint](FR-UO-Topic-client-ui#uo-serverprint) · [UO.SetSilentMode](FR-UO-Topic-client-ui#uo-setsilentmode) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor) · [UO.FontColor](FR-UO-Topic-client-ui#uo-fontcolor)

### Fenêtres

[UO.ClearInfoWindow](FR-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillInfoWindow](FR-UO-Topic-client-ui#uo-fillinfowindow) · [UO.FillNewWindow](FR-UO-Topic-client-ui#uo-fillnewwindow) · [UO.TextOpen](FR-UO-Topic-client-ui#uo-textopen) · [UO.TextClear](FR-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](FR-UO-Topic-client-ui#uo-textclose) · [UO.TextPrint](FR-UO-Topic-client-ui#uo-textprint) · [UO.CloseSimpleGump](FR-UO-Topic-client-ui#uo-closesimplegump) · [UO.CloseClientUIWindow](FR-UO-Topic-client-ui#uo-closeclientuiwindow) · [UO.ShowJournal](FR-UO-Topic-client-ui#uo-showjournal) · [UO.OpenIDE](FR-UO-Topic-client-ui#uo-openide) · [UO.HelpRequest](FR-UO-Topic-client-ui#uo-helprequest) · [UO.ActivateHandle](FR-UO-Topic-client-ui#uo-activatehandle) · [UO.CloseHandle](FR-UO-Topic-client-ui#uo-closehandle) · [UO.Snap](FR-UO-Topic-client-ui#uo-snap)

### Affichage des objets

[UO.Hide](FR-UO-Topic-client-ui#uo-hide) · [UO.ClientHide](FR-UO-Topic-client-ui#uo-clienthide) · [UO.ClientMarkChar](FR-UO-Topic-client-ui#uo-clientmarkchar) · [UO.CircleTrans](FR-UO-Topic-client-ui#uo-circletrans) · [UO.SetShowZ](FR-UO-Topic-client-ui#uo-setshowz) · [UO.Morph](FR-UO-Topic-client-ui#uo-morph)

### Chiffres

[UO.AddFigure](FR-UO-Topic-client-ui#uo-addfigure) · [UO.UpdateFigure](FR-UO-Topic-client-ui#uo-updatefigure) · [UO.RemoveFigure](FR-UO-Topic-client-ui#uo-removefigure) · [UO.ClearFigures](FR-UO-Topic-client-ui#uo-clearfigures)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Print

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-client-ui#uo-print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-client-ui#uo-fillinfowindow)

```csharp
UO.FillInfoWindow("Status ready");
```

## Référence complète des commandes

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uo-activatehandle) · [Русский](RU-UO-Topic-client-ui#uo-activatehandle) · [English](EN-UO-Topic-client-ui#uo-activatehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-activatehandle) · [Français](FR-UO-Topic-client-ui#uo-activatehandle) · [Italiano](IT-UO-Topic-client-ui#uo-activatehandle) · [Español](ES-UO-Topic-client-ui#uo-activatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-activatehandle) · [日本語](JA-UO-Topic-client-ui#uo-activatehandle) · [한국어](KO-UO-Topic-client-ui#uo-activatehandle)

<a name="uo-activatehandle-signatures-c"></a>
### Signatures C#

```csharp
void UO.ActivateHandle();
```

Demande à Windows/SDL d'amener la fenêtre client actuelle au premier plan. Il n’y a ni arguments ni résultats. Il s'agit d'une commande de fenêtre, et non d'un élément, d'une compétence ou d'une application cible ; la mise au point réelle dépend du système de fenêtres.

<a name="uo-activatehandle-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-activatehandle-valeur-de-retour"></a>
### Valeur de retour

`void`. L'appel demande uniquement l'activation de la fenêtre ; il ne reconnaît pas que le système de fenêtrage l'a mis au premier plan.

<a name="uo-activatehandle-comportement"></a>
### Comportement

- Le client ouvre la fenêtre d'affichage du jeu via SDL. La commande n'envoie pas de paquet de jeu et n'effectue pas d'action dans le monde. Une fenêtre réduite ou des limitations du système de fenêtres peuvent empêcher la mise au point réelle.
- RequireGameView nécessite Client.Game. Si la fenêtre graphique de ClassicUO n'est pas ouverte, le pont lance InvalidOperationException. SDL_RaiseWindow demande qu'une fenêtre existante soit levée ; La décision concernant la mise au point est laissée au système de fenêtres.

<a name="uo-activatehandle-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-activatehandle-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="uo-activatehandle-1-demander-que-la-fenêtre-client-soit-mise-au-premier-plan---scénario-direct"></a>
#### 1. Demander que la fenêtre client soit mise au premier plan. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Demander que la fenêtre client soit mise au premier plan.

```csharp
UO.ActivateHandle();
```

<a name="uo-activatehandle-2-ne-demandez-pas-le-focus-de-la-fenêtre-avant-de-vous-connecter-au-jeu---fonction-de-script"></a>
#### 2. Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Ne demandez pas le focus de la fenêtre avant de vous connecter au jeu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-activatehandle-3-enveloppez-laction-de-la-fenêtre-dans-une-procédure-réutilisable---cours-de-script"></a>
#### 3. Enveloppez l’action de la fenêtre dans une procédure réutilisable. - cours de script

**Paramètres et déroulement de l’exécution :**

- Enveloppez l’action de la fenêtre dans une procédure réutilisable.
- Exécutez la demande via une procédure auxiliaire.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-activatehandle-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](FR-Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](FR-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uo-addfigure) · [Русский](RU-UO-Topic-client-ui#uo-addfigure) · [English](EN-UO-Topic-client-ui#uo-addfigure) · [Deutsch](DE-UO-Topic-client-ui#uo-addfigure) · [Français](FR-UO-Topic-client-ui#uo-addfigure) · [Italiano](IT-UO-Topic-client-ui#uo-addfigure) · [Español](ES-UO-Topic-client-ui#uo-addfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-addfigure) · [日本語](JA-UO-Topic-client-ui#uo-addfigure) · [한국어](KO-UO-Topic-client-ui#uo-addfigure)

<a name="uo-addfigure-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.AddFigure(object? figure);
```

Ajoute une figure locale à la carte du monde ClassicUO et renvoie son identifiant. Le chiffre est stocké côté client, le serveur de jeu n'est pas averti.

<a name="uo-addfigure-paramètres"></a>
### Paramètres

<a name="uo-addfigure-valeur-de-retour"></a>
### Valeur de retour

`int` est le positif ID du chiffre ajouté. `0` est renvoyé si les données du chiffre sont incorrectes ou si la carte refuse de les ajouter. Transférez le ID reçu vers `UO.UpdateFigure` ou `UO.RemoveFigure`.

<a name="uo-addfigure-comportement"></a>
### Comportement

- Crée une figure locale pour `WorldMapGump`. Les lignes, les ellipses, les rectangles, les flèches directionnelles et le texte sont pris en charge. Les coordonnées `fcWorld` suivent la transformation et l'échelle de la carte ; `fcScreen` sont mesurés par rapport à la fenêtre de la carte. Les formes de la facette sélectionnée s'affichent.

Format du tableau : `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind` : `0` ligne, `1` ellipse, `2` rectangle, `3` flèche directionnelle, `4` texte. `coord` : `0` world, `1` écran. `color` utilise l'ordre des octets Delphi `TColor` (`0x00BBGGRR`). Pour une flèche avec des coordonnées mondiales et `x2=0,y2=0`, le point de départ est le caractère actuel. Les historiques `brushColor` et `brushStyle` sont adoptés pour des raisons de compatibilité ; l'ombrage visuel ne garantit pas une correspondance complète avec Delphi.

La figure reste dans la collection client jusqu'à ce qu'elle soit supprimée/purgée ou que le processus se termine. Changer de facette masque uniquement les figures appartenant à une autre facette.
- Un minimum de champs 9 est accepté. Si worldNum manque, la carte actuelle est utilisée ; sans texte, une chaîne vide est prise. le type est limité à 0..4, coord - 0..1 ; d'autres significations donnent 0. Le négatif worldNum permet l'affichage sur n'importe quelle facette. Le compteur ID est incrémenté avant la vérification de SetYokoMapFigure, donc une pièce rejetée peut laisser un vide dans ID. Collecte WorldMapGump statique en cours ; les scripts réguliers d'un gestionnaire utilisent un état d'exécution persistant commun.
- brushColor et brushStyle sont enregistrés dans l'entrée, mais le moteur de rendu actuel ne les utilise pas. La ligne et le rectangle sont dessinés comme un contour ; l'ellipse est constituée de segments 32. La signature textuelle est dessinée uniquement pour kind=4 ; les autres types ne le produisent pas. color spécifie le contour au format COLORREF 0x00BBGGRR.

<a name="uo-addfigure-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addfigure-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-addfigure-1-contour-rouge-dun-rectangle-sur-la-carte-du-jeu---script-direct"></a>
#### 1. Contour rouge d'un rectangle sur la carte du jeu - script direct

**Paramètres et déroulement de l’exécution :**

- kind=2 dessine un contour rouge. Le champ de texte avec la valeur Area est enregistré, mais pour ce type, l'étiquette n'est pas dessinée ; le texte affiche kind=4.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="uo-addfigure-2-une-flèche-dun-personnage-vers-un-point-de-la-carte-du-jeu---une-fonction-de-script"></a>
#### 2. Une flèche d'un personnage vers un point de la carte du jeu - une fonction de script

**Paramètres et déroulement de l’exécution :**

- Avec les coordonnées world et x2=0,y2=0 l'origine de la flèche est prise à partir de la position du personnage lorsqu'il est dessiné. le texte avec la valeur Est pour kind=3 n'est pas affiché.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="uo-addfigure-3-créez-une-ligne-bleue-entre-deux-points-de-la-facette-actuelle---cours-de-script"></a>
#### 3. Créez une ligne bleue entre deux points de la facette actuelle. - cours de script

**Paramètres et déroulement de l’exécution :**

- Créez une ligne bleue entre deux points de la facette actuelle.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addfigure-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**Paramètres:** `figure` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](FR-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](FR-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](FR-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uo-charprint) · [Русский](RU-UO-Topic-client-ui#uo-charprint) · [English](EN-UO-Topic-client-ui#uo-charprint) · [Deutsch](DE-UO-Topic-client-ui#uo-charprint) · [Français](FR-UO-Topic-client-ui#uo-charprint) · [Italiano](IT-UO-Topic-client-ui#uo-charprint) · [Español](ES-UO-Topic-client-ui#uo-charprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-charprint) · [日本語](JA-UO-Topic-client-ui#uo-charprint) · [한국어](KO-UO-Topic-client-ui#uo-charprint)

<a name="uo-charprint-signatures-c"></a>
### Signatures C#

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage. Il ne s'agit pas du discours du personnage ni du message en bas de la fenêtre de jeu.

<a name="uo-charprint-paramètres"></a>
### Paramètres

- `id` est la série de l'objet, pas graphic/type ou une coordonnée. UO.CharPrint sous forme de trois arguments comprend également self, lasttarget et les noms d'objets stockés. Pour SenderID dans UO.ClientPrintEx, utilisez un numéro, tel que UO.Hex2Int(UO.GetSerial("self")); les alias de chaîne n'y sont pas résolus en tant qu'objets.
- `color` est UO hue, pas RGB. Les bits 16 de poids faible du nombre sont pris ; 0x0044 en est un exemple. -1 devient 0xFFFF plutôt que de signifier "n'importe quelle couleur". La couleur ConColor n'est pas utilisée ici.

<a name="uo-charprint-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-charprint-comportement"></a>
### Comportement

- L'objet doit exister dans le monde chargé et ne pas être supprimé ; le texte vide ou la cible manquante ne sont pas dessinés. La commande ne télécharge pas l'objet depuis le serveur. Le serveur et les autres joueurs ne reçoivent pas ce message. Sans la fenêtre de jeu, l’inscription ne peut être vue dans le monde ; ce n'est pas un remplacement pour le syslog du gestionnaire.
- UO.CharPrint(color, msg) sélectionne son personnage. UO.CharPrint(id, color, msg) sélectionne l'objet spécifié. Les deux formulaires utilisent la police 3. UO.ClientPrintEx nécessite les quatre arguments dans l'ordre SenderID, Color, Font, Text.
- Le numéro de police est UO, et non la taille en points ou le nom de la police Windows. Le nombre est limité à la plage 0..255 ; La disponibilité d'une police spécifique dépend des fichiers du jeu. Dans l'exemple, 3 est le numéro de police normal.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](FR-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](FR-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-charprint-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-charprint-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-1-uocharprint---1---script-direct"></a>
#### 1. UO.CharPrint - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- La première forme CharPrint place Ready au-dessus de son caractère. ClientPrintEx le reçoit serial via UO.Hex2Int(UO.GetSerial("self")) et transmet explicitement la police à 3. L'inscription n'inclut aucun mode de jeu.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-2-uocharprint--2--fonction-de-script"></a>
#### 2. UO.CharPrint — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- target — serial de la dernière cible. Zéro signifie qu’il n’y a personne à taguer dans cet exemple. Cible sélectionnée - signature locale uniquement : la cible n'est pas attaquée et la cible du serveur actif n'est pas remplie.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charprint-3-uocharprint---3---classe-de-scénario"></a>
#### 3. UO.CharPrint - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ShowWeightWarning est déclaré intégralement ci-dessous. Elle compare le poids à une limite positive connue et n'écrit sur son personnage qu'en cas de surcharge ; ne jette rien. Convert.ToString transforme le poids en texte.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charprint-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**Paramètres:** `color` (Integer/String), `msg` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Paramètres:** `color` (Integer/String), `msg` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Paramètres:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**Paramètres:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](FR-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uo-circletrans) · [Русский](RU-UO-Topic-client-ui#uo-circletrans) · [English](EN-UO-Topic-client-ui#uo-circletrans) · [Deutsch](DE-UO-Topic-client-ui#uo-circletrans) · [Français](FR-UO-Topic-client-ui#uo-circletrans) · [Italiano](IT-UO-Topic-client-ui#uo-circletrans) · [Español](ES-UO-Topic-client-ui#uo-circletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-circletrans) · [日本語](JA-UO-Topic-client-ui#uo-circletrans) · [한국어](KO-UO-Topic-client-ui#uo-circletrans)

<a name="uo-circletrans-signatures-c"></a>
### Signatures C#

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

Lit ou modifie le paramètre de cercle de transparence du profil actif.

<a name="uo-circletrans-paramètres"></a>
### Paramètres

- `enabled` - int : 0 est désactivé, toute valeur non nulle est activée. Sans argument, le paramètre est en lecture seule.

<a name="uo-circletrans-valeur-de-retour"></a>
### Valeur de retour

Sans argument int 1/0; le formulaire avec un argument renvoie null.

<a name="uo-circletrans-comportement"></a>
### Comportement

- La lecture en l'absence de profil donne 0. Une entrée sans profil imprime une erreur ; s'il existe un profil, modifie UseCircleOfTransparency et enregistre le profil. Il s'agit d'une personnalisation visuelle du client.

<a name="uo-circletrans-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-circletrans-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="uo-circletrans-1-paramètres-de-lecture---script-direct"></a>
#### 1. Paramètres de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- La lecture ne change pas le profil.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-circletrans-2-activer-la-transparence---fonction-de-script"></a>
#### 2. Activer la transparence - Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'enregistrement maintient le cercle de transparence activé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="uo-circletrans-3-restaurer-la-valeur-précédente---classe-de-script"></a>
#### 3. Restaurer la valeur précédente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le drapeau enregistré est restauré après un changement temporaire de réglage.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-circletrans-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](FR-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](FR-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Paramètres:** `enabled` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](FR-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](FR-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uo-clearfigures) · [Русский](RU-UO-Topic-client-ui#uo-clearfigures) · [English](EN-UO-Topic-client-ui#uo-clearfigures) · [Deutsch](DE-UO-Topic-client-ui#uo-clearfigures) · [Français](FR-UO-Topic-client-ui#uo-clearfigures) · [Italiano](IT-UO-Topic-client-ui#uo-clearfigures) · [Español](ES-UO-Topic-client-ui#uo-clearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearfigures) · [日本語](JA-UO-Topic-client-ui#uo-clearfigures) · [한국어](KO-UO-Topic-client-ui#uo-clearfigures)

<a name="uo-clearfigures-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearFigures();
```

Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.

<a name="uo-clearfigures-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clearfigures-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-clearfigures-comportement"></a>
### Comportement

- Efface WorldMapGump.ClearYokoMapFigures et state.MapFigures. La carte de base et UserStatics ne sont pas modifiés.
- ClearYokoMapFigures efface la collection statique de WorldMapGump en cours, puis la commande efface MapFigures de son état d'exécution. Cette étendue de nettoyage est déterminée par la collection globale de clients, et pas seulement par le nom du script appelant.
- Les étiquettes de carte personnalisées habituelles (userMarkers.usr) sont conservées.

<a name="uo-clearfigures-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearfigures-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="uo-clearfigures-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.

```csharp
UO.ClearFigures();
```

<a name="uo-clearfigures-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Créez une forme locale pour la carte actuelle, puis supprimez toutes les formes personnalisées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="uo-clearfigures-3-re-purge---classe-de-script"></a>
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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearfigures-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](FR-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uo-clearinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-clearinfowindow) · [English](EN-UO-Topic-client-ui#uo-clearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-clearinfowindow) · [Français](FR-UO-Topic-client-ui#uo-clearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-clearinfowindow) · [Español](ES-UO-Topic-client-ui#uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-clearinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-clearinfowindow)

<a name="uo-clearinfowindow-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearInfoWindow();
```

Efface les lignes de la fenêtre de texte du client.

<a name="uo-clearinfowindow-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clearinfowindow-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-clearinfowindow-comportement"></a>
### Comportement

- TextClear efface le tampon ; si la fenêtre était ouverte, la met à jour avec un contenu vide. La fenêtre ne se ferme pas nécessairement.

<a name="uo-clearinfowindow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearinfowindow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Efface les lignes de la fenêtre de texte du client.

```csharp
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Effacez une ligne de fenêtre de texte précédemment ajoutée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="uo-clearinfowindow-3-re-purge---classe-de-script"></a>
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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearinfowindow-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](FR-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uo-clienthide) · [Русский](RU-UO-Topic-client-ui#uo-clienthide) · [English](EN-UO-Topic-client-ui#uo-clienthide) · [Deutsch](DE-UO-Topic-client-ui#uo-clienthide) · [Français](FR-UO-Topic-client-ui#uo-clienthide) · [Italiano](IT-UO-Topic-client-ui#uo-clienthide) · [Español](ES-UO-Topic-client-ui#uo-clienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clienthide) · [日本語](JA-UO-Topic-client-ui#uo-clienthide) · [한국어](KO-UO-Topic-client-ui#uo-clienthide)

<a name="uo-clienthide-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ClientHide(object? objID);
```

Masque serial un objet chargé ou un autre personnage dans l'affichage ClassicUO uniquement, y compris les conteneurs, les poupées en papier et les objets équipés.

<a name="uo-clienthide-paramètres"></a>
### Paramètres

- `objID` — Série de l'objet chargé spécifique : int ou chaîne hexadécimale/décimale. Ce n'est pas graphic/type. Pour un nom enregistré, utilisez GetSerial(nom). Le paramètre est obligatoire ; la vue n'apparaît pas.

<a name="uo-clienthide-valeur-de-retour"></a>
### Valeur de retour

int 1 après avoir transmis la commande du pont. Le résultat historique ne confirme pas la présence de l'objet : même pour un pont serial ou self inconnu génère un échec, et le runtime renvoie 1. N'utilisez pas cette valeur comme test de masquage réussi. Les métadonnées de compatibilité affichent object?.

<a name="uo-clienthide-comportement"></a>
### Comportement

- Exactement un argument est requis. Pour sélectionner avec la souris, utilisez UO.Hide().
- Hide(serial) agit immédiatement sur un objet chargé connu. Passez serial d'une pile/un élément spécifique plutôt que graphic/type. La pile sélectionnée est entièrement masquée, quel que soit le montant.
- L'article reste dans le conteneur : la quantité, le propriétaire, le contenu et l'état du serveur ne changent pas. FindType/GetContent peuvent toujours le trouver. Le masquage n'est pas un filtre de recherche, un report, une suppression, une compétence de masquage ou une invisibilité côté serveur.
- Le conteneur normal, la fenêtre d'échange et la grille de butin ne dessinent pas l'objet caché et n'acceptent pas les clics/glisser dessus. L'indicateur persiste lorsque la fenêtre est reconstruite et rouverte alors que le même objet chargé est en cours d'utilisation.
- L'objet équipé disparaît de la poupée en papier, de la petite fente et de l'image du personnage. Il reste équipé : le layer, l'armure et l'état sur le serveur ne changent pas. La robe cachée ne chevauche plus les sous-vêtements. L'image du personnage dans le gestionnaire est mise à jour en utilisant le même indicateur ; la liste des équipements actuels reste disponible.
- Hide ne cache pas son propre caractère, son terrain et sa statique. Le serial inexistant donne un message. Masquer le sac lui-même ne ferme pas la fenêtre de contenu déjà ouverte et ne masque pas automatiquement chaque élément inclus.
- Il n'y a pas de commande Afficher distincte dans le API actuel. Le masquage appartient à l'instance d'objet chargée : la supprimer du monde client et la charger à nouveau (par exemple, lors de la reconnexion) réinitialise l'indicateur. Le simple fait de fermer/ouvrir un coffre ne constitue pas un moyen garanti de retourner un article.

<a name="uo-clienthide-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clienthide-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienthide-1-masquer-lélément-par-id-connu---script-direct"></a>
#### 1. Masquer l'élément par ID connu - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID est un élément spécifique, pas son type. Il disparaît de l'écran et reste dans son contenant.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-2-masquer-la-pile-trouvée---fonction-de-script"></a>
#### 2. Masquer la pile trouvée - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindType recherche graphic 0x0EED de n'importe quelle couleur dans backpack. Le serial renvoyé est transmis à ClientHide ; la pile entière est entièrement masquée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-3-utiliser-un-objet-nommé---classe-de-script"></a>
#### 3. Utiliser un objet nommé - Classe de script

**Paramètres et déroulement de l’exécution :**

- GetSerial résout le nom de décoration précédemment enregistré. L'article doit d'abord être chargé, par exemple en ouvrant son conteneur.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienthide-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](FR-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uo-clientmarkchar) · [Русский](RU-UO-Topic-client-ui#uo-clientmarkchar) · [English](EN-UO-Topic-client-ui#uo-clientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uo-clientmarkchar) · [Français](FR-UO-Topic-client-ui#uo-clientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uo-clientmarkchar) · [Español](ES-UO-Topic-client-ui#uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar) · [日本語](JA-UO-Topic-client-ui#uo-clientmarkchar) · [한국어](KO-UO-Topic-client-ui#uo-clientmarkchar)

<a name="uo-clientmarkchar-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

Met à jour les étiquettes client LastTarget et/ou LastAttack.

<a name="uo-clientmarkchar-paramètres"></a>
### Paramètres

- `actionIndex` - int : 1 - LastTarget ; 2 - LastAttack ; 3 - les deux. D'autres valeurs impriment une erreur.
- `id` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="uo-clientmarkchar-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-clientmarkchar-comportement"></a>
### Comportement

- ClientMarkChar modifie les cibles enregistrées sans envoyer d'attaque ni répondre à la cible du serveur. Les commandes suivantes peuvent utiliser la nouvelle étiquette.

<a name="uo-clientmarkchar-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientmarkchar-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="uo-clientmarkchar-1-mise-à-jour-lasttarget---script-direct"></a>
#### 1. Mise à jour LastTarget - script direct

**Paramètres et déroulement de l’exécution :**

- La cible enregistrée devient votre propre personnage.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="uo-clientmarkchar-2-mettre-à-jour-les-deux-étiquettes---fonction-de-script"></a>
#### 2. Mettre à jour les deux étiquettes - fonction de script

**Paramètres et déroulement de l’exécution :**

- Cette dernière cible est utilisée pour les deux balises client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientmarkchar-3-action-incorrecte---classe-de-script"></a>
#### 3. Action incorrecte - Classe de script

**Paramètres et déroulement de l’exécution :**

- Zéro ne fait pas partie de l'ensemble d'actions et génère un message d'erreur.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientmarkchar-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**Paramètres:** `actionIndex` (Any), `id` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](FR-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](FR-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uo-clientprint) · [Русский](RU-UO-Topic-client-ui#uo-clientprint) · [English](EN-UO-Topic-client-ui#uo-clientprint) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprint) · [Français](FR-UO-Topic-client-ui#uo-clientprint) · [Italiano](IT-UO-Topic-client-ui#uo-clientprint) · [Español](ES-UO-Topic-client-ui#uo-clientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprint) · [日本語](JA-UO-Topic-client-ui#uo-clientprint) · [한국어](KO-UO-Topic-client-ui#uo-clientprint)

<a name="uo-clientprint-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClientPrint(object? text);
```

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-clientprint-paramètres"></a>
### Paramètres

<a name="uo-clientprint-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-clientprint-comportement"></a>
### Comportement

- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- `UO.Print` ajoute une nouvelle entrée au journal des messages du jeu : lisez ou enregistrez d'abord la chaîne/le résultat de recherche souhaité, puis enregistrez le message de diagnostic. Dans une boucle rapide, enregistrez les messages lorsque des changements se produisent plutôt qu'à chaque itération.
- La couleur des messages système de ce runtime de script est utilisée : initialement 0x0440, modifiée UO.ConColor. Il s'agit d'une entrée locale ; le nom de la commande ne signifie pas son envoi au serveur.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-clientprint-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientprint-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="uo-clientprint-1-bref-rapport---script-direct"></a>
#### 1. Bref rapport - script direct

**Paramètres et déroulement de l’exécution :**

- Processed=12 — nombre de démonstration d'éléments déjà traités. Convert.ToString le transforme en chaîne. Cet exemple ne rapporte qu'un nombre ; il ne transfère pas les objets eux-mêmes.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-clientprint-2-avertissement-de-surcharge---fonction-de-script"></a>
#### 2. Avertissement de surcharge - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le poids et le maximum du personnage sont lus. Un maximum nul/inconnu n’est pas considéré comme une surcharge. Si poids >= maximum, une ligne est imprimée et Main se termine ; les objets ne sont pas jetés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprint-3-signaler-les-modifications-de-poids-uniquement---classe-de-script"></a>
#### 3. Signaler les modifications de poids uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Main se souvient du poids, attend 1000 millisecondes et appelle le ReportWeight entièrement déclaré. L'assistant n'imprime que si le poids a changé et renvoie le nouveau poids pour le prochain contrôle. Il ne crée pas lui-même une boucle infinie.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprint-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**Paramètres:** `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uo-clientprintex) · [Русский](RU-UO-Topic-client-ui#uo-clientprintex) · [English](EN-UO-Topic-client-ui#uo-clientprintex) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprintex) · [Français](FR-UO-Topic-client-ui#uo-clientprintex) · [Italiano](IT-UO-Topic-client-ui#uo-clientprintex) · [Español](ES-UO-Topic-client-ui#uo-clientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [日本語](JA-UO-Topic-client-ui#uo-clientprintex) · [한국어](KO-UO-Topic-client-ui#uo-clientprintex)

<a name="uo-clientprintex-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage. Il ne s'agit pas du discours du personnage ni du message en bas de la fenêtre de jeu.

<a name="uo-clientprintex-paramètres"></a>
### Paramètres

- `senderID` est la série de l'objet, pas graphic/type ou une coordonnée. UO.CharPrint sous forme de trois arguments comprend également self, lasttarget et les noms d'objets stockés. Pour SenderID dans UO.ClientPrintEx, utilisez un numéro, tel que UO.Hex2Int(UO.GetSerial("self")); les alias de chaîne n'y sont pas résolus en tant qu'objets.
- `color` est UO hue, pas RGB. Les bits 16 de poids faible du nombre sont pris ; 0x0044 en est un exemple. -1 devient 0xFFFF plutôt que de signifier "n'importe quelle couleur". La couleur ConColor n'est pas utilisée ici.
- `font` — Numéro de police UO, pas la taille en points ou le nom de la police Windows. Le nombre est limité à la plage 0..255 ; La disponibilité d'une police spécifique dépend des fichiers du jeu. Dans l'exemple, 3 est le numéro de police normal.

<a name="uo-clientprintex-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-clientprintex-comportement"></a>
### Comportement

- L'objet doit exister dans le monde chargé et ne pas être supprimé ; le texte vide ou la cible manquante ne sont pas dessinés. La commande ne télécharge pas l'objet depuis le serveur. Le serveur et les autres joueurs ne reçoivent pas ce message. Sans la fenêtre de jeu, l’inscription ne peut être vue dans le monde ; ce n'est pas un remplacement pour le syslog du gestionnaire.
- UO.CharPrint(color, msg) sélectionne son personnage. UO.CharPrint(id, color, msg) sélectionne l'objet spécifié. Les deux formulaires utilisent la police 3. UO.ClientPrintEx nécessite les quatre arguments dans l'ordre SenderID, Color, Font, Text.
- Le numéro de police est UO, et non la taille en points ou le nom de la police Windows. Le nombre est limité à la plage 0..255 ; La disponibilité d'une police spécifique dépend des fichiers du jeu. Dans l'exemple, 3 est le numéro de police normal.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](FR-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](FR-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-clientprintex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clientprintex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-1-uoclientprintex---1---script-direct"></a>
#### 1. UO.ClientPrintEx - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- La première forme CharPrint place Ready au-dessus de son caractère. ClientPrintEx le reçoit serial via UO.Hex2Int(UO.GetSerial("self")) et transmet explicitement la police à 3. L'inscription n'inclut aucun mode de jeu.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-2-uoclientprintex--2--fonction-de-script"></a>
#### 2. UO.ClientPrintEx — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- target — serial de la dernière cible. Zéro signifie qu’il n’y a personne à taguer dans cet exemple. Cible sélectionnée - signature locale uniquement : la cible n'est pas attaquée et la cible du serveur actif n'est pas remplie.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprintex-3-uoclientprintex---3---classe-de-scénario"></a>
#### 3. UO.ClientPrintEx - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ShowWeightWarning est déclaré intégralement ci-dessous. Elle compare le poids à une limite positive connue et n'écrit sur son personnage qu'en cas de surcharge ; ne jette rien. Convert.ToString transforme le poids en texte.
- GetSerial renvoie une chaîne hexadécimale. Hex2Int le transforme en int avant de le comparer avec le nombre 0 ; la chaîne "0x00000000" ne peut pas être vérifiée comme le nombre 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprintex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**Paramètres:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](FR-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uo-closeclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uo-closeclientuiwindow) · [English](EN-UO-Topic-client-ui#uo-closeclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-closeclientuiwindow) · [Français](FR-UO-Topic-client-ui#uo-closeclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uo-closeclientuiwindow) · [Español](ES-UO-Topic-client-ui#uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uo-closeclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uo-closeclientuiwindow)

<a name="uo-closeclientuiwindow-signatures-c"></a>
### Signatures C#

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Ferme la fenêtre client locale du type spécifié pour un objet spécifique. Par exemple, vous pouvez supprimer la poupée de papier du personnage, son statut ou la fenêtre du sac à dos. La commande ne ferme pas le client du jeu et ne répond pas aux boutons Gump du serveur.

<a name="uo-closeclientuiwindow-paramètres"></a>
### Paramètres

- `uiWindowType` — Code de fenêtre numérique obligatoire : 0 — paperdoll (équipement), 1 — statut du personnage, 2 — profil, 3 — conteneur. Il s'agit d'une liste distincte de quatre codes, pas du corps graphic/type ni du gump du serveur ID. Les autres numéros ne trouvent pas la fenêtre.
- `id` — Série de l'objet auquel appartient la fenêtre : caractère self/serial pour les types 0..2, conteneur backpack/serial pour le type 3. Accepte un nombre, une chaîne hexadécimale ou un alias d'objet résoluble. Ce n'est pas le numéro de fenêtre dans la liste InfoGumps. Un alias d'objet inconnu est converti en 0.

<a name="uo-closeclientuiwindow-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. L'appel est écrit sur une ligne séparée, sans var result = et sans if UO.CloseClientUIWindow(...). S’il n’y a pas de fenêtre ouverte appropriée, rien ne se passe ; la commande ne renvoie pas true/false.

<a name="uo-closeclientuiwindow-comportement"></a>
### Comportement

- Les deux paramètres sont obligatoires. La classe window et LocalSerial sont comparées. Appeler avec (3, self) ne signifie pas sac à dos : le sac à dos nécessite backpack.
- Le contournement affecte les fenêtres ouvertes et non encore détruites de ce type/serial ; toutes les fenêtres correspondantes sont fermées sur le fil de jeu. Les fenêtres restantes restent ouvertes.
- L'interface se ferme, les éléments ne sont pas supprimés du conteneur et le personnage ne disparaît pas du monde. On peut le répéter sans risque : si la fenêtre est déjà fermée, il n'y a pas de correspondance.
- Pour les boîtes de dialogue côté serveur, étudiez [UO.CloseSimpleGump](FR-UO-Topic-client-ui#uo-closesimplegump) et [UO.NumGumpButton](FR-UO-Topic-gumps#uo-numgumpbutton) ; les codes 0..3 de cette commande ne s'y appliquent pas.

<a name="uo-closeclientuiwindow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-closeclientuiwindow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-1-retirez-votre-poupée-de-papier---script-direct"></a>
#### 1. Retirez votre poupée de papier - script direct

**Paramètres et déroulement de l’exécution :**

- Seule la fenêtre de l'équipement de votre personnage se ferme ; son statut, son profil et son sac à dos restent des fenêtres séparées.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-2-fermez-la-fenêtre-du-sac-à-dos-après-avoir-travaillé-avec-des-objets---fonction-de-script"></a>
#### 2. Fermez la fenêtre du sac à dos après avoir travaillé avec des objets - fonction de script

**Paramètres et déroulement de l’exécution :**

- Si le sac à dos n’a pas été ouvert, l’action ne changera rien. Cette commande ne déplace pas les éléments et ne renvoie aucun résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientuiwindow-3-supprimer-le-statut-et-le-profil-du-personnage-sélectionné---classe-de-scénario"></a>
#### 3. Supprimer le statut et le profil du personnage sélectionné - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 1 - statut, 2 - profil. L'identifiant est serial du mobile sélectionné. ASC(text,0) analyse ici la chaîne serial en un nombre avec un 0 de rechange. La procédure utilisateur ne promet rien sur la présence d'une fenêtre ; les deux appels ont Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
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
<a name="uo-closeclientuiwindow-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Paramètres:** `uiWindowType` (Any), `id` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](FR-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uo-closehandle) · [Русский](RU-UO-Topic-client-ui#uo-closehandle) · [English](EN-UO-Topic-client-ui#uo-closehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-closehandle) · [Français](FR-UO-Topic-client-ui#uo-closehandle) · [Italiano](IT-UO-Topic-client-ui#uo-closehandle) · [Español](ES-UO-Topic-client-ui#uo-closehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closehandle) · [日本語](JA-UO-Topic-client-ui#uo-closehandle) · [한국어](KO-UO-Topic-client-ui#uo-closehandle)

<a name="uo-closehandle-signatures-c"></a>
### Signatures C#

```csharp
void UO.CloseHandle();
```

Demande à l’application client actuelle de quitter via Client.Game.Exit.

<a name="uo-closehandle-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-closehandle-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-closehandle-comportement"></a>
### Comportement

- CloseUO est envoyé vers le même pont.CloseHandle. La sortie est exécutée sur le thread de jeu ; si Client.Game est manquant, il n'y a aucune action. La commande n'est pas un arrêt d'un Gump séparé.

<a name="uo-closehandle-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-closehandle-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="uo-closehandle-1-terminer-le-client---script-direct"></a>
#### 1. Terminer le client - Script direct

**Paramètres et déroulement de l’exécution :**

- L'appel demande la résiliation de l'application client.

```csharp
UO.CloseHandle();
```

<a name="uo-closehandle-2-condition-de-terminaison-explicite---fonction-de-script"></a>
#### 2. Condition de terminaison explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'exemple montre une condition contrôlée ; la valeur 0 maintient le client ouvert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closehandle-3-procédure-dachèvement---classe-de-script"></a>
#### 3. Procédure d'achèvement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un assistant entièrement déclaré permet une activation explicite de la sortie.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closehandle-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](FR-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](FR-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uo-closesimplegump) · [Русский](RU-UO-Topic-client-ui#uo-closesimplegump) · [English](EN-UO-Topic-client-ui#uo-closesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uo-closesimplegump) · [Français](FR-UO-Topic-client-ui#uo-closesimplegump) · [Italiano](IT-UO-Topic-client-ui#uo-closesimplegump) · [Español](ES-UO-Topic-client-ui#uo-closesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) · [日本語](JA-UO-Topic-client-ui#uo-closesimplegump) · [한국어](KO-UO-Topic-client-ui#uo-closesimplegump)

<a name="uo-closesimplegump-signatures-c"></a>
### Signatures C#

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Ferme localement un serveur Gump qui peut être fermé par un index strict.

<a name="uo-closesimplegump-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="uo-closesimplegump-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien. Le résultat ne doit pas être interprété comme une confirmation du serveur ou de bool.

<a name="uo-closesimplegump-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Un index invalide et NoClose ne changent rien. La commande n'envoie pas la réponse du bouton au serveur. Pour cette réponse, utilisez SendGumpSelect.
- La fermeture modifie la liste et les index. Pour fermer en masse, parcourez la liste du dernier index au premier.

<a name="uo-closesimplegump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-closesimplegump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-1-fermez-la-première-fenêtre---script-direct"></a>
#### 1. Fermez la première fenêtre - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est un index, pas ID. Si la fenêtre interdit la fermeture, elle reste ouverte.

```csharp
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-2-fermez-toutes-les-fenêtres-activées---fonction-de-script"></a>
#### 2. Fermez toutes les fenêtres activées - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le parcours inversé réduit l’impact des changements d’index après la clôture. Lorsque vous ouvrez de nouvelles fenêtres en parallèle, vérifiez à nouveau la liste.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closesimplegump-3-enregistrer-les-informations-avant-de-fermer---classe-de-script"></a>
#### 3. Enregistrer les informations avant de fermer - classe de script

**Paramètres et déroulement de l’exécution :**

- info[1] - GumpID enregistré. L'action ne renvoie rien, le résultat n'est donc pas affecté à la variable.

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
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closesimplegump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](FR-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uo-colorprint) · [Русский](RU-UO-Topic-client-ui#uo-colorprint) · [English](EN-UO-Topic-client-ui#uo-colorprint) · [Deutsch](DE-UO-Topic-client-ui#uo-colorprint) · [Français](FR-UO-Topic-client-ui#uo-colorprint) · [Italiano](IT-UO-Topic-client-ui#uo-colorprint) · [Español](ES-UO-Topic-client-ui#uo-colorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-colorprint) · [日本語](JA-UO-Topic-client-ui#uo-colorprint) · [한국어](KO-UO-Topic-client-ui#uo-colorprint)

<a name="uo-colorprint-signatures-c"></a>
### Signatures C#

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-colorprint-paramètres"></a>
### Paramètres

- `color` - UO hue, pas RGB. Nombre ou chaîne hexadécimale ; le pont utilise les bits faibles 16. A ne pas confondre avec graphic/type. 0x0044 dans l'exemple est le hue sélectionné. Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.

<a name="uo-colorprint-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-colorprint-comportement"></a>
### Comportement

- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- `UO.Print` ajoute une nouvelle entrée au journal des messages du jeu : lisez ou enregistrez d'abord la chaîne/le résultat de recherche souhaité, puis enregistrez le message de diagnostic. Dans une boucle rapide, enregistrez les messages lorsque des changements se produisent plutôt qu'à chaque itération.
- Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-colorprint-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-colorprint-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="uo-colorprint-1-bref-rapport---script-direct"></a>
#### 1. Bref rapport - script direct

**Paramètres et déroulement de l’exécution :**

- Processed=12 — nombre de démonstration d'éléments déjà traités. Convert.ToString le transforme en chaîne. Cet exemple ne rapporte qu'un nombre ; il ne transfère pas les objets eux-mêmes.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-colorprint-2-avertissement-de-surcharge---fonction-de-script"></a>
#### 2. Avertissement de surcharge - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le poids et le maximum du personnage sont lus. Un maximum nul/inconnu n’est pas considéré comme une surcharge. Si poids >= maximum, une ligne est imprimée et Main se termine ; les objets ne sont pas jetés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-colorprint-3-signaler-les-modifications-de-poids-uniquement---classe-de-script"></a>
#### 3. Signaler les modifications de poids uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Main se souvient du poids, attend 1000 millisecondes et appelle le ReportWeight entièrement déclaré. L'assistant n'imprime que si le poids a changé et renvoie le nouveau poids pour le prochain contrôle. Il ne crée pas lui-même une boucle infinie.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-colorprint-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Paramètres:** `color` (Any), `msg` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](FR-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uo-concolor) · [Русский](RU-UO-Topic-client-ui#uo-concolor) · [English](EN-UO-Topic-client-ui#uo-concolor) · [Deutsch](DE-UO-Topic-client-ui#uo-concolor) · [Français](FR-UO-Topic-client-ui#uo-concolor) · [Italiano](IT-UO-Topic-client-ui#uo-concolor) · [Español](ES-UO-Topic-client-ui#uo-concolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-concolor) · [日本語](JA-UO-Topic-client-ui#uo-concolor) · [한국어](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-signatures-c"></a>
### Signatures C#

```csharp
void UO.ConColor(object? color);
```

Définit UO hue pour les messages système ultérieurs de ce runtime de script.

<a name="uo-concolor-paramètres"></a>
### Paramètres

- `color` - UO hue, pas RGB. Nombre ou chaîne hexadécimale ; le pont utilise les bits faibles 16. A ne pas confondre avec graphic/type. 0x0044 dans l'exemple est le hue sélectionné.

<a name="uo-concolor-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-concolor-comportement"></a>
### Comportement

- Affecte les UO.ClientPrint, UO.AddToJournal et UO.AddToSystemJournal suivants. Ne recolore pas les lignes précédentes, ne modifie pas le profil SpeechHue et ne change pas la couleur de UO.Print sans argument de couleur. L'ancien getter de couleur n'est pas là : stockez le hue régulier sélectionné dans sa variable.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-concolor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="uo-concolor-1-uoconcolor---1---script-direct"></a>
#### 1. UO.ConColor - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0044 devient la couleur de la ligne système suivante. ConColor lui-même n'imprime rien.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="uo-concolor-2-uoconcolor--2--fonction-de-script"></a>
#### 2. UO.ConColor — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Le Print normal conserve sa couleur 0x03B2 et AddToJournal utilise le 0x0044 spécifié. Les deux messages sont locaux.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="uo-concolor-3-uoconcolor---3---classe-de-scénario"></a>
#### 3. UO.ConColor - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- usualHue=0x0440 est clairement la couleur normale sélectionnée, pas l'ancienne valeur lue. Le try utilise le 0x0035 temporaire ; `finally` renvoie usualHue, puis la ligne suivante est à nouveau imprimée en couleur normale.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-concolor-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Paramètres:** `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](FR-Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uo-consoleprint) · [Русский](RU-UO-Topic-client-ui#uo-consoleprint) · [English](EN-UO-Topic-client-ui#uo-consoleprint) · [Deutsch](DE-UO-Topic-client-ui#uo-consoleprint) · [Français](FR-UO-Topic-client-ui#uo-consoleprint) · [Italiano](IT-UO-Topic-client-ui#uo-consoleprint) · [Español](ES-UO-Topic-client-ui#uo-consoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-consoleprint) · [日本語](JA-UO-Topic-client-ui#uo-consoleprint) · [한국어](KO-UO-Topic-client-ui#uo-consoleprint)

<a name="uo-consoleprint-signatures-c"></a>
### Signatures C#

```csharp
void UO.ConsolePrint(object? msg);
```

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-consoleprint-paramètres"></a>
### Paramètres

<a name="uo-consoleprint-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-consoleprint-comportement"></a>
### Comportement

- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- `UO.Print` ajoute une nouvelle entrée au journal des messages du jeu : lisez ou enregistrez d'abord la chaîne/le résultat de recherche souhaité, puis enregistrez le message de diagnostic. Dans une boucle rapide, enregistrez les messages lorsque des changements se produisent plutôt qu'à chaque itération.
- Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.
- Malgré le nom de la console, il s'agit de la même sortie de jeu locale, et non d'un terminal Windows distinct.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-consoleprint-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-consoleprint-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="uo-consoleprint-1-bref-rapport---script-direct"></a>
#### 1. Bref rapport - script direct

**Paramètres et déroulement de l’exécution :**

- Processed=12 — nombre de démonstration d'éléments déjà traités. Convert.ToString le transforme en chaîne. Cet exemple ne rapporte qu'un nombre ; il ne transfère pas les objets eux-mêmes.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-consoleprint-2-avertissement-de-surcharge---fonction-de-script"></a>
#### 2. Avertissement de surcharge - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le poids et le maximum du personnage sont lus. Un maximum nul/inconnu n’est pas considéré comme une surcharge. Si poids >= maximum, une ligne est imprimée et Main se termine ; les objets ne sont pas jetés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-consoleprint-3-signaler-les-modifications-de-poids-uniquement---classe-de-script"></a>
#### 3. Signaler les modifications de poids uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Main se souvient du poids, attend 1000 millisecondes et appelle le ReportWeight entièrement déclaré. L'assistant n'imprime que si le poids a changé et renvoie le nouveau poids pour le prochain contrôle. Il ne crée pas lui-même une boucle infinie.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleprint-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Paramètres:** `msg` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](FR-Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uo-fillinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-fillinfowindow) · [English](EN-UO-Topic-client-ui#uo-fillinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillinfowindow) · [Français](FR-UO-Topic-client-ui#uo-fillinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillinfowindow) · [Español](ES-UO-Topic-client-ui#uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-fillinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-fillinfowindow)

<a name="uo-fillinfowindow-signatures-c"></a>
### Signatures C#

```csharp
void UO.FillInfoWindow(object? s);
```

Ajoute une ligne à une fenêtre de texte et l'affiche.

<a name="uo-fillinfowindow-paramètres"></a>
### Paramètres

- `s` — Texte de ligne ; la valeur est convertie en string.

<a name="uo-fillinfowindow-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-fillinfowindow-comportement"></a>
### Comportement

- Les lignes précédemment accumulées sont conservées jusqu'à la limite MaxTextWindowLines.
- TextPrint ajoute une ligne et affiche YokoTextWindowGump lui-même ; TextOpen sécurise l'état ouvert. Lorsque le tampon déborde, les lignes les plus anciennes sont supprimées. Il s'agit d'une fenêtre de texte séparée, pas d'un serveur ni de UO.GetInfo.

<a name="uo-fillinfowindow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-fillinfowindow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-1-show-line---direct-script"></a>
#### 1. Show line - direct script

**Paramètres et déroulement de l’exécution :**

- Le texte est envoyé à la fenêtre de texte du client.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-2-texte-de-la-variable---fonction-de-script"></a>
#### 2. Texte de la variable - fonction de script

**Paramètres et déroulement de l’exécution :**

- La chaîne est formée à partir du courant local HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="uo-fillinfowindow-3-deux-lignes-consécutives---classe-de-script"></a>
#### 3. Deux lignes consécutives - classe de script

**Paramètres et déroulement de l’exécution :**

- La deuxième commande ajoute la seconde après la première.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillinfowindow-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**Paramètres:** `s` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](FR-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](FR-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uo-fillnewwindow) · [Русский](RU-UO-Topic-client-ui#uo-fillnewwindow) · [English](EN-UO-Topic-client-ui#uo-fillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillnewwindow) · [Français](FR-UO-Topic-client-ui#uo-fillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillnewwindow) · [Español](ES-UO-Topic-client-ui#uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) · [日本語](JA-UO-Topic-client-ui#uo-fillnewwindow) · [한국어](KO-UO-Topic-client-ui#uo-fillnewwindow)

<a name="uo-fillnewwindow-signatures-c"></a>
### Signatures C#

```csharp
void UO.FillNewWindow(object? s);
```

Efface la fenêtre de texte, ajoute une ligne et l'affiche.

<a name="uo-fillnewwindow-paramètres"></a>
### Paramètres

- `s` — Texte de ligne ; la valeur est convertie en string.

<a name="uo-fillnewwindow-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-fillnewwindow-comportement"></a>
### Comportement

- Avant TextPrint, TextClear est exécuté ; les lignes précédemment accumulées sont supprimées.
- TextPrint ajoute une ligne et affiche YokoTextWindowGump lui-même ; TextOpen sécurise l'état ouvert. Lorsque le tampon déborde, les lignes les plus anciennes sont supprimées. Il s'agit d'une fenêtre de texte séparée, pas d'un serveur ni de UO.GetInfo.

<a name="uo-fillnewwindow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-fillnewwindow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-1-show-line---direct-script"></a>
#### 1. Show line - direct script

**Paramètres et déroulement de l’exécution :**

- Le texte est envoyé à la fenêtre de texte du client.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-2-texte-de-la-variable---fonction-de-script"></a>
#### 2. Texte de la variable - fonction de script

**Paramètres et déroulement de l’exécution :**

- La chaîne est formée à partir du courant local HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="uo-fillnewwindow-3-deux-lignes-consécutives---classe-de-script"></a>
#### 3. Deux lignes consécutives - classe de script

**Paramètres et déroulement de l’exécution :**

- La deuxième commande remplace le contenu : ce qui reste est le deuxième.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillnewwindow-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Paramètres:** `s` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](FR-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](FR-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](FR-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uo-fontcolor) · [Русский](RU-UO-Topic-client-ui#uo-fontcolor) · [English](EN-UO-Topic-client-ui#uo-fontcolor) · [Deutsch](DE-UO-Topic-client-ui#uo-fontcolor) · [Français](FR-UO-Topic-client-ui#uo-fontcolor) · [Italiano](IT-UO-Topic-client-ui#uo-fontcolor) · [Español](ES-UO-Topic-client-ui#uo-fontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fontcolor) · [日本語](JA-UO-Topic-client-ui#uo-fontcolor) · [한국어](KO-UO-Topic-client-ui#uo-fontcolor)

<a name="uo-fontcolor-signatures-c"></a>
### Signatures C#

```csharp
void UO.FontColor(object? color);
```

Définit hue au UO.UOAMessage local suivant de ce script. Ne change pas la couleur de la parole du personnage, ni le thème normal UO.Print, InfoFindList ou IDE.

<a name="uo-fontcolor-paramètres"></a>
### Paramètres

- `color` — Index numérique obligatoire hue 0..65535, par exemple 0x0044. Ce n'est pas RGB. int est stocké à l'intérieur, et lorsque la sortie est réduite à ushort ; -1 ne signifie PAS réinitialiser et devient 65535. La valeur initiale du nouveau runtime est 0x03B2. Il n’y a pas de forme sans argument.

<a name="uo-fontcolor-valeur-de-retour"></a>
### Valeur de retour

void : aucun résultat, ancienne couleur ou signe de réussite. Pour annuler votre paramètre ultérieurement, stockez le hue sélectionné dans une variable de script.

<a name="uo-fontcolor-comportement"></a>
### Comportement

- Change uniquement l'état.FontColor, n'imprime pas de message et n'envoie pas de paquet réseau.
- Valable jusqu'au prochain FontColor dans le même runtime. Un autre script indépendant possède son propre état. UO.Print(text,color) définit directement la couleur et ne lit pas FontColor.

<a name="uo-fontcolor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-fontcolor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="uo-fontcolor-1-alerte-dinventaire-en-surbrillance---script-direct"></a>
#### 1. Alerte d'inventaire en surbrillance - Script direct

**Paramètres et déroulement de l’exécution :**

- 0x0021 — indice hue ; La teinte finale dépend des fichiers de teintes du client. Le message est visible localement ; ce n'est pas prononcé par le personnage.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-fontcolor-2-procédure-générale-de-notification-des-couleurs---fonction-de-script"></a>
#### 2. Procédure générale de notification des couleurs - Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'avis complet accepte le texte et hue. Le dernier hue installé reste pour le prochain UOAMessage de ce runtime. Il n'y a pas de FontColor() intégré à lire ici.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-fontcolor-3-revenir-à-la-couleur-de-base-connue---classe-de-script"></a>
#### 3. Revenir à la couleur de base connue - Classe de script

**Paramètres et déroulement de l’exécution :**

- 0x03B2 — valeur initiale FontColor du nouveau runtime. Enfin, renvoie exactement la base sélectionnée lors de la gestion normale de l'achèvement/des erreurs ; il ne restaure pas la valeur précédente inconnue.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fontcolor-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**Paramètres:** `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-8#helper-89671fd2258300b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uo-helprequest) · [Русский](RU-UO-Topic-client-ui#uo-helprequest) · [English](EN-UO-Topic-client-ui#uo-helprequest) · [Deutsch](DE-UO-Topic-client-ui#uo-helprequest) · [Français](FR-UO-Topic-client-ui#uo-helprequest) · [Italiano](IT-UO-Topic-client-ui#uo-helprequest) · [Español](ES-UO-Topic-client-ui#uo-helprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-helprequest) · [日本語](JA-UO-Topic-client-ui#uo-helprequest) · [한국어](KO-UO-Topic-client-ui#uo-helprequest)

<a name="uo-helprequest-signatures-c"></a>
### Signatures C#

```csharp
void UO.HelpRequest();
```

Demande le menu d'aide du serveur.

<a name="uo-helprequest-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-helprequest-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-helprequest-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility appelle HelpRequest, qui envoie GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="uo-helprequest-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-helprequest-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="uo-helprequest-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande le menu d'aide du serveur.

```csharp
UO.HelpRequest();
```

<a name="uo-helprequest-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility appelle HelpRequest, qui envoie GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-helprequest-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-helprequest-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](FR-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hide"></a>
## UO.Hide

[Українська](UO-Topic-client-ui#uo-hide) · [Русский](RU-UO-Topic-client-ui#uo-hide) · [English](EN-UO-Topic-client-ui#uo-hide) · [Deutsch](DE-UO-Topic-client-ui#uo-hide) · [Français](FR-UO-Topic-client-ui#uo-hide) · [Italiano](IT-UO-Topic-client-ui#uo-hide) · [Español](ES-UO-Topic-client-ui#uo-hide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-hide) · [日本語](JA-UO-Topic-client-ui#uo-hide) · [한국어](KO-UO-Topic-client-ui#uo-hide)

<a name="uo-hide-signatures-c"></a>
### Signatures C#

```csharp
void UO.Hide();
void UO.Hide(object? serial);
```

Supprime un élément chargé ou un autre personnage de l'écran ClassicUO. Aide à supprimer les objets interférents ; fonctionne avec des objets à l'intérieur des conteneurs et des échanges, des objets équipés sur la poupée de papier et dans ses petits emplacements d'équipement.

<a name="uo-hide-paramètres"></a>
### Paramètres

- `serial` — Numérique serial ou sa chaîne hexadécimale/décimale. Ce n'est pas type. Pour un objet nommé, obtenez d'abord la chaîne numérique via GetSerial(name). Sans argument, une cible locale apparaît.

<a name="uo-hide-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

<a name="uo-hide-comportement"></a>
### Comportement

- Hide() ouvre un réticule local et rend immédiatement le contrôle au script. Cliquez sur un élément de la poupée en papier, un élément dans un conteneur ouvert ou un objet dans le monde. Escape annule la sélection.
- Hide(serial) agit immédiatement sur un objet chargé connu. Passez serial d'une pile/un élément spécifique plutôt que graphic/type. La pile sélectionnée est entièrement masquée, quel que soit le montant.
- L'article reste dans le conteneur : la quantité, le propriétaire, le contenu et l'état du serveur ne changent pas. FindType/GetContent peuvent toujours le trouver. Le masquage n'est pas un filtre de recherche, un report, une suppression, une compétence de masquage ou une invisibilité côté serveur.
- Le conteneur normal, la fenêtre d'échange et la grille de butin ne dessinent pas l'objet caché et n'acceptent pas les clics/glisser dessus. L'indicateur persiste lorsque la fenêtre est reconstruite et rouverte alors que le même objet chargé est en cours d'utilisation.
- L'objet équipé disparaît de la poupée en papier, de la petite fente et de l'image du personnage. Il reste équipé : le layer, l'armure et l'état sur le serveur ne changent pas. La robe cachée ne chevauche plus les sous-vêtements. L'image du personnage dans le gestionnaire est mise à jour en utilisant le même indicateur ; la liste des équipements actuels reste disponible.
- Hide ne cache pas son propre caractère, son terrain et sa statique. Le serial inexistant donne un message. Masquer le sac lui-même ne ferme pas la fenêtre de contenu déjà ouverte et ne masque pas automatiquement chaque élément inclus.
- Il n'y a pas de commande Afficher distincte dans le API actuel. Le masquage appartient à l'instance d'objet chargée : la supprimer du monde client et la charger à nouveau (par exemple, lors de la reconnexion) réinitialise l'indicateur. Le simple fait de fermer/ouvrir un coffre ne constitue pas un moyen garanti de retourner un article.

<a name="uo-hide-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-hide-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Hide");
UO.Hide();
```

<a name="uo-hide-1-cacher-un-objet-dans-un-coffre-ouvert---script-direct"></a>
#### 1. Cacher un objet dans un coffre ouvert - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres. Après avoir cliqué, seul l'élément sélectionné disparaît ; Le contenu du coffre sur le serveur ne change pas.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

<a name="uo-hide-2-masquer-la-pile-trouvée-dans-le-sac-à-dos---fonction-de-script"></a>
#### 2. Masquer la pile trouvée dans le sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- Hide reçoit ID du résultat de la recherche, pas 0x0EED. S'il n'y a aucun résultat, l'appel n'est pas exécuté. L'unité de Hide ne peut pas être comparée à true/false.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hide-3-masquer-un-élément-spécifique-dun-objet-enregistré---classe-de-script"></a>
#### 3. Masquer un élément spécifique d'un objet enregistré - classe de script

**Paramètres et déroulement de l’exécution :**

- L'objet nommé est d'abord résolu via GetSerial. Cocher Exists signifie une présence en mémoire, un masquage non réussi ou une disponibilité pour le transfert.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-hide-4-retirez-la-robe-de-limage-et-laissez-la-en-place---script-direct"></a>
#### 4. Retirez la robe de l'image et laissez-la en place - script direct

**Paramètres et déroulement de l’exécution :**

- 22 est le numéro de couche, pas serial ou type. D'abord ObjAtLayer reçoit serial, puis Hide cache l'image de cette chose particulière. L'enlèvement et le transfert de l'article ne sont pas effectués ; la réouverture de paperdoll ne l'affiche pas.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-hide-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-hide-uohide--uohide"></a>
#### `UO.Hide()` — `UO.Hide()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](FR-Runtime-Helpers-1#helper-1f4b2be49b03433e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](FR-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Hide()

        {

            // Action command: the bridge owns UI/error reporting. A missing/non-interactive

            // target surface must not turn a void compatibility command into a script failure.

            bridge.RequestInteractiveHideTarget();

        }
```

<a name="uo-hide-uohideserial--uohideany"></a>
#### `UO.Hide(serial)` — `UO.Hide(Any)`

**Paramètres:** `serial` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](FR-Runtime-Helpers-1#helper-1e0b78a06ab57ff9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](FR-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(NumberConversions.ToInt(serial))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Hide(InjectionValue serial)

        {

            bridge.ClientHide(NumberConversions.ToInt(serial));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uo-morph) · [Русский](RU-UO-Topic-client-ui#uo-morph) · [English](EN-UO-Topic-client-ui#uo-morph) · [Deutsch](DE-UO-Topic-client-ui#uo-morph) · [Français](FR-UO-Topic-client-ui#uo-morph) · [Italiano](IT-UO-Topic-client-ui#uo-morph) · [Español](ES-UO-Topic-client-ui#uo-morph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-morph) · [日本語](JA-UO-Topic-client-ui#uo-morph) · [한국어](KO-UO-Topic-client-ui#uo-morph)

<a name="uo-morph-signatures-c"></a>
### Signatures C#

```csharp
void UO.Morph(object? @type);
```

Modifie localement le graphic du personnage actuel.

<a name="uo-morph-paramètres"></a>
### Paramètres

- `type` - int body graphic ou la chaîne type résolue par ResolveType. 0 restaure graphic enregistré avec le premier Morph ; un nombre non nul est réduit à ushort.

<a name="uo-morph-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-morph-comportement"></a>
### Comportement

- Bridge.Morph sans Player ne change rien. La première fois qu'il est appelé, il enregistre _originalGraphic, puis l'attribue à Player.Graphic. Mises à jour du runtime ticksAnim=Timer même si le lecteur est manquant.
- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction de pont et sont réduites à 16 bits.

<a name="uo-morph-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-morph-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="uo-morph-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie localement le graphic du personnage actuel.

```csharp
UO.Morph("0x0190");
```

<a name="uo-morph-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.Morph sans Player ne change rien. La première fois qu'il est appelé, il enregistre _originalGraphic, puis l'attribue à Player.Graphic. Mises à jour du runtime ticksAnim=Timer même si le lecteur est manquant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="uo-morph-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction de pont et sont réduites à 16 bits.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-morph-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**Paramètres:** `type` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](FR-Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](FR-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**Paramètres:** `type` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](FR-Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](FR-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uo-openide) · [Русский](RU-UO-Topic-client-ui#uo-openide) · [English](EN-UO-Topic-client-ui#uo-openide) · [Deutsch](DE-UO-Topic-client-ui#uo-openide) · [Français](FR-UO-Topic-client-ui#uo-openide) · [Italiano](IT-UO-Topic-client-ui#uo-openide) · [Español](ES-UO-Topic-client-ui#uo-openide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-openide) · [日本語](JA-UO-Topic-client-ui#uo-openide) · [한국어](KO-UO-Topic-client-ui#uo-openide)

<a name="uo-openide-signatures-c"></a>
### Signatures C#

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? filePath);
```

<a name="uo-openide-paramètres"></a>
### Paramètres

- `filePath` — Chemin facultatif. Vide/espace : ouvrez l'éditeur sans sélectionner de fichier ; le relatif est résolu à partir de _manager.AutoloadPath, l'absolu est conservé.

<a name="uo-openide-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-openide-comportement"></a>
### Comportement

- Bridge.OpenIDE prépare le chemin demandé, puis Invoke appelle YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.
- L'éditeur est une fenêtre graphique, pas une application externe Launch. La lecture/affichage du fichier dépend de l'existence du chemin et de la logique de l'éditeur.

<a name="uo-openide-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-openide-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

<a name="uo-openide-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Ouvre l'éditeur graphique C# IDE.

```csharp
UO.OpenIDE();
```

<a name="uo-openide-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.OpenIDE prépare le chemin demandé, puis Invoke appelle YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

<a name="uo-openide-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'éditeur est une fenêtre graphique, pas une application externe Launch. La lecture/affichage du fichier dépend de l'existence du chemin et de la logique de l'éditeur.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-openide-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-openide-uoopenide--uoopenide"></a>
#### `UO.OpenIDE()` — `UO.OpenIDE()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](FR-Runtime-Helpers-B#helper-b5e0620052939f11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](FR-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(string.Empty)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a name="uo-openide-uoopenidefilepath--uoopenideany"></a>
#### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**Paramètres:** `filePath` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](FR-Runtime-Helpers-5#helper-5cf2a477abae6eea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](FR-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `filePath.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uo-print) · [Русский](RU-UO-Topic-client-ui#uo-print) · [English](EN-UO-Topic-client-ui#uo-print) · [Deutsch](DE-UO-Topic-client-ui#uo-print) · [Français](FR-UO-Topic-client-ui#uo-print) · [Italiano](IT-UO-Topic-client-ui#uo-print) · [Español](ES-UO-Topic-client-ui#uo-print) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-print) · [日本語](JA-UO-Topic-client-ui#uo-print) · [한국어](KO-UO-Topic-client-ui#uo-print)

<a name="uo-print-signatures-c"></a>
### Signatures C#

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-print-paramètres"></a>
### Paramètres

- `color` - UO hue, pas RGB. Nombre ou chaîne hexadécimale ; le pont utilise les bits faibles 16. A ne pas confondre avec graphic/type. 0x0044 dans l'exemple est le hue sélectionné. Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.

<a name="uo-print-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-print-comportement"></a>
### Comportement

- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- `UO.Print` ajoute une nouvelle entrée au journal des messages du jeu : lisez ou enregistrez d'abord la chaîne/le résultat de recherche souhaité, puis enregistrez le message de diagnostic. Dans une boucle rapide, enregistrez les messages lorsque des changements se produisent plutôt qu'à chaque itération.
- Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-print-exemple-csx"></a>
### Exemple .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="uo-print-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-print-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.Print("Hello from C#");
```

<a name="uo-print-1-bref-rapport---script-direct"></a>
#### 1. Bref rapport - script direct

**Paramètres et déroulement de l’exécution :**

- Processed=12 — nombre de démonstration d'éléments déjà traités. Convert.ToString le transforme en chaîne. Cet exemple ne rapporte qu'un nombre ; il ne transfère pas les objets eux-mêmes.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="uo-print-2-avertissement-de-surcharge---fonction-de-script"></a>
#### 2. Avertissement de surcharge - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le poids et le maximum du personnage sont lus. Un maximum nul/inconnu n’est pas considéré comme une surcharge. Si poids >= maximum, une ligne est imprimée et Main se termine ; les objets ne sont pas jetés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-print-3-signaler-les-modifications-de-poids-uniquement---classe-de-script"></a>
#### 3. Signaler les modifications de poids uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Main se souvient du poids, attend 1000 millisecondes et appelle le ReportWeight entièrement déclaré. L'assistant n'imprime que si le poids a changé et renvoie le nouveau poids pour le prochain contrôle. Il ne crée pas lui-même une boucle infinie.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-print-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**Paramètres:** `msg` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](FR-Runtime-Helpers-4#helper-4c2c34ebac4ab5a7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**Paramètres:** `msg` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](FR-Runtime-Helpers-5#helper-53434bcf4a88ec2d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uo-removefigure) · [Русский](RU-UO-Topic-client-ui#uo-removefigure) · [English](EN-UO-Topic-client-ui#uo-removefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-removefigure) · [Français](FR-UO-Topic-client-ui#uo-removefigure) · [Italiano](IT-UO-Topic-client-ui#uo-removefigure) · [Español](ES-UO-Topic-client-ui#uo-removefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-removefigure) · [日本語](JA-UO-Topic-client-ui#uo-removefigure) · [한국어](KO-UO-Topic-client-ui#uo-removefigure)

<a name="uo-removefigure-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

Supprime une figure de carte locale par son ID.

<a name="uo-removefigure-paramètres"></a>
### Paramètres

- `figureID` - int ID, renvoyé AddFigure. Ce n'est pas un article serial ni un idiot ID.

<a name="uo-removefigure-valeur-de-retour"></a>
### Valeur de retour

int — le résultat de bridge.RemoveMapFigure : 1/0 par la présence d'une figure supprimée. L'entrée d'exécution est supprimée quel que soit le résultat du pont.

<a name="uo-removefigure-comportement"></a>
### Comportement

- Appelle d'abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat du pont. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.
- La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.
- WorldMapGump stocke les images dans le dictionnaire statique du processus. Les scripts/chats/macros réguliers d'un monde/profil utilisent un GetPersistentState commun et un compteur ID ; Les processus Individual Manager ne partagent pas de dessins. World.Clear/YokoScripts.Clear et l'état du profil de chargement n'effacent ni ne restaurent ce dictionnaire (le chargeur restaure uniquement UserStatics). Par conséquent, les dessins peuvent survivre à un changement de monde/de profil dans le même processus, en tenant compte de worldNum ; le nouvel état peut mettre à nouveau l'accent sur un dessin ID déjà existant. ClearFigures efface explicitement les dessins et les enregistrements d'état actuel. Succès - écriture/suppression de données, pas de preuve d'affichage.

<a name="uo-removefigure-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-removefigure-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="uo-removefigure-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime une figure de carte locale par son ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="uo-removefigure-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Appelle d'abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat du pont. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefigure-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefigure-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**Paramètres:** `figureID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-375a2e2749cb27c5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](FR-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uo-serverprint) · [Русский](RU-UO-Topic-client-ui#uo-serverprint) · [English](EN-UO-Topic-client-ui#uo-serverprint) · [Deutsch](DE-UO-Topic-client-ui#uo-serverprint) · [Français](FR-UO-Topic-client-ui#uo-serverprint) · [Italiano](IT-UO-Topic-client-ui#uo-serverprint) · [Español](ES-UO-Topic-client-ui#uo-serverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-serverprint) · [日本語](JA-UO-Topic-client-ui#uo-serverprint) · [한국어](KO-UO-Topic-client-ui#uo-serverprint)

<a name="uo-serverprint-signatures-c"></a>
### Signatures C#

```csharp
void UO.ServerPrint(object? message);
```

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-serverprint-paramètres"></a>
### Paramètres

<a name="uo-serverprint-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="uo-serverprint-comportement"></a>
### Comportement

- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- `UO.Print` ajoute une nouvelle entrée au journal des messages du jeu : lisez ou enregistrez d'abord la chaîne/le résultat de recherche souhaité, puis enregistrez le message de diagnostic. Dans une boucle rapide, enregistrez les messages lorsque des changements se produisent plutôt qu'à chaque itération.
- Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.
- Malgré le nom du serveur ou la similitude avec un message réseau, la commande n'imprime que le texte local. Pour parler au monde, utilisez UO.Say.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.Say](FR-UO-Topic-speech-chat#uo-say) · [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

<a name="uo-serverprint-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-serverprint-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="uo-serverprint-1-bref-rapport---script-direct"></a>
#### 1. Bref rapport - script direct

**Paramètres et déroulement de l’exécution :**

- Processed=12 — nombre de démonstration d'éléments déjà traités. Convert.ToString le transforme en chaîne. Cet exemple ne rapporte qu'un nombre ; il ne transfère pas les objets eux-mêmes.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-serverprint-2-avertissement-de-surcharge---fonction-de-script"></a>
#### 2. Avertissement de surcharge - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le poids et le maximum du personnage sont lus. Un maximum nul/inconnu n’est pas considéré comme une surcharge. Si poids >= maximum, une ligne est imprimée et Main se termine ; les objets ne sont pas jetés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-serverprint-3-signaler-les-modifications-de-poids-uniquement---classe-de-script"></a>
#### 3. Signaler les modifications de poids uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Main se souvient du poids, attend 1000 millisecondes et appelle le ReportWeight entièrement déclaré. L'assistant n'imprime que si le poids a changé et renvoie le nouveau poids pour le prochain contrôle. Il ne crée pas lui-même une boucle infinie.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-serverprint-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**Paramètres:** `message` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](FR-Runtime-Helpers-4#helper-4c8b1074e87c7147).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](FR-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uo-setshowz) · [Русский](RU-UO-Topic-client-ui#uo-setshowz) · [English](EN-UO-Topic-client-ui#uo-setshowz) · [Deutsch](DE-UO-Topic-client-ui#uo-setshowz) · [Français](FR-UO-Topic-client-ui#uo-setshowz) · [Italiano](IT-UO-Topic-client-ui#uo-setshowz) · [Español](ES-UO-Topic-client-ui#uo-setshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setshowz) · [日本語](JA-UO-Topic-client-ui#uo-setshowz) · [한국어](KO-UO-Topic-client-ui#uo-setshowz)

<a name="uo-setshowz-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetShowZ(object? stateValue);
```

Modifie le runtime du drapeau local showZ.

<a name="uo-setshowz-paramètres"></a>
### Paramètres

- `stateValue` - 0 s'éteint ; tout entier non nul inclut.

<a name="uo-setshowz-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-setshowz-comportement"></a>
### Comportement

- Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même ne modifie pas les coordonnées et n'envoie pas le paquet.
- Il s'agit du stockage de compatibilité du runtime actuel. Il n'y a aucun consommateur dans le projet privé mulPath/showZ ; le changement ne recharge pas les ressources et ne modifie pas l'affichage de la hauteur.

<a name="uo-setshowz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setshowz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="uo-setshowz-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie le runtime du drapeau local showZ.

```csharp
UO.SetShowZ(1);
```

<a name="uo-setshowz-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même ne modifie pas les coordonnées et n'envoie pas le paquet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="uo-setshowz-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit du stockage de compatibilité du runtime actuel. Il n'y a aucun consommateur dans le projet privé mulPath/showZ ; le changement ne recharge pas les ressources et ne modifie pas l'affichage de la hauteur.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setshowz-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**Paramètres:** `stateValue` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](FR-Runtime-Helpers-0#helper-0001c359ff180853).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uo-setsilentmode) · [Русский](RU-UO-Topic-client-ui#uo-setsilentmode) · [English](EN-UO-Topic-client-ui#uo-setsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uo-setsilentmode) · [Français](FR-UO-Topic-client-ui#uo-setsilentmode) · [Italiano](IT-UO-Topic-client-ui#uo-setsilentmode) · [Español](ES-UO-Topic-client-ui#uo-setsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setsilentmode) · [日本語](JA-UO-Topic-client-ui#uo-setsilentmode) · [한국어](KO-UO-Topic-client-ui#uo-setsilentmode)

<a name="uo-setsilentmode-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetSilentMode(object? value);
```

Modifie le runtime du drapeau local SilentMode.

<a name="uo-setsilentmode-paramètres"></a>
### Paramètres

- `value` - 0 s'éteint ; tout entier non nul inclut.

<a name="uo-setsilentmode-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-setsilentmode-comportement"></a>
### Comportement

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-setsilentmode-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setsilentmode-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.

```csharp
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="uo-setsilentmode-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Stocke SilentMode sous 0/1. GumpLinesResult lit le drapeau : avec 0 les résultats non vides GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription sont en plus imprimés dans une fenêtre de texte et l'ouvrent ; avec 1 cet affichage supplémentaire est supprimé. Le tableau renvoyé ne change pas. Les autres sons Print et les messages du serveur ne sont pas supprimés.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setsilentmode-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-647432a633a9e16d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uo-showjournal) · [Русский](RU-UO-Topic-client-ui#uo-showjournal) · [English](EN-UO-Topic-client-ui#uo-showjournal) · [Deutsch](DE-UO-Topic-client-ui#uo-showjournal) · [Français](FR-UO-Topic-client-ui#uo-showjournal) · [Italiano](IT-UO-Topic-client-ui#uo-showjournal) · [Español](ES-UO-Topic-client-ui#uo-showjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-showjournal) · [日本語](JA-UO-Topic-client-ui#uo-showjournal) · [한국어](KO-UO-Topic-client-ui#uo-showjournal)

<a name="uo-showjournal-signatures-c"></a>
### Signatures C#

```csharp
void UO.ShowJournal();
```

Ouvre une fenêtre de journal du client local.

<a name="uo-showjournal-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-showjournal-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-showjournal-comportement"></a>
### Comportement

- ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-showjournal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-showjournal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="uo-showjournal-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Ouvre une fenêtre de journal du client local.

```csharp
UO.ShowJournal();
```

<a name="uo-showjournal-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="uo-showjournal-3-fonction-dassistance-complète---classe-de-script"></a>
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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-showjournal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-1#helper-1eba0520ab4ebf71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](FR-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uo-snap) · [Русский](RU-UO-Topic-client-ui#uo-snap) · [English](EN-UO-Topic-client-ui#uo-snap) · [Deutsch](DE-UO-Topic-client-ui#uo-snap) · [Français](FR-UO-Topic-client-ui#uo-snap) · [Italiano](IT-UO-Topic-client-ui#uo-snap) · [Español](ES-UO-Topic-client-ui#uo-snap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-snap) · [日本語](JA-UO-Topic-client-ui#uo-snap) · [한국어](KO-UO-Topic-client-ui#uo-snap)

<a name="uo-snap-signatures-c"></a>
### Signatures C#

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

Enregistre un instantané de la fenêtre graphique du client.

<a name="uo-snap-paramètres"></a>
### Paramètres

- `name` — Nom de fichier facultatif. .jpg/.jpeg sélectionne JPEG, autre/aucun sélectionne PNG. Les répertoires du nom sont supprimés ; Seul le nom de base est utilisé.
- `file` — Nom de fichier facultatif. .jpg/.jpeg sélectionne JPEG, autre/aucun sélectionne PNG. Les répertoires du nom sont supprimés ; Seul le nom de base est utilisé.
- `quality` - Facultatif int, par défaut 100, limité à 1..100. Affecte JPEG ; PNG n'utilise pas de qualité avec perte.
- `includeUI` - Facultatif bool, par défaut true. false dessine le monde/éclairage sans UI.

<a name="uo-snap-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 - fichier image enregistré, 0 - erreur de capture/écriture. Sans fenêtre graphique, RequireGameView renvoie une erreur avant TakeScreenshot.

<a name="uo-snap-comportement"></a>
### Comportement

- TakeScreenshot écrit dans ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement le nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.
- Avec UI lit le backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG active temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec restauration ; PNG SaveAsPng. Les erreurs à l'intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

<a name="uo-snap-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-snap-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="uo-snap-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre un instantané de la fenêtre graphique du client.

```csharp
UO.Print(UO.Snap());
```

<a name="uo-snap-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- TakeScreenshot écrit dans ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement le nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="uo-snap-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Avec UI lit le backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG active temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec restauration ; PNG SaveAsPng. Les erreurs à l'intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snap-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](FR-Runtime-Helpers-D#helper-dc807891033dd955).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](FR-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**Paramètres:** `name` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](FR-Runtime-Helpers-D#helper-df92ca5d6a13eed2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](FR-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**Paramètres:** `name` (String), `quality` (Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](FR-Runtime-Helpers-7#helper-73e809a5f83cd494).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](FR-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**Paramètres:** `file` (Any), `quality` (Any), `includeUI` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](FR-Runtime-Helpers-B#helper-bd5c7087ebd39f47).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](FR-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uo-textclear) · [Русский](RU-UO-Topic-client-ui#uo-textclear) · [English](EN-UO-Topic-client-ui#uo-textclear) · [Deutsch](DE-UO-Topic-client-ui#uo-textclear) · [Français](FR-UO-Topic-client-ui#uo-textclear) · [Italiano](IT-UO-Topic-client-ui#uo-textclear) · [Español](ES-UO-Topic-client-ui#uo-textclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclear) · [日本語](JA-UO-Topic-client-ui#uo-textclear) · [한국어](KO-UO-Topic-client-ui#uo-textclear)

<a name="uo-textclear-signatures-c"></a>
### Signatures C#

```csharp
void UO.TextClear();
```

Efface le tampon de la fenêtre de texte locale.

<a name="uo-textclear-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-textclear-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-textclear-comportement"></a>
### Comportement

- Efface _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Une fenêtre fermée reste fermée. Le journal client n'est pas effacé.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

<a name="uo-textclear-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-textclear-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="uo-textclear-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Efface le tampon de la fenêtre de texte locale.

```csharp
UO.TextClear();
```

<a name="uo-textclear-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Efface _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Une fenêtre fermée reste fermée. Le journal client n'est pas effacé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="uo-textclear-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclear-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](FR-Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](FR-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uo-textclose) · [Русский](RU-UO-Topic-client-ui#uo-textclose) · [English](EN-UO-Topic-client-ui#uo-textclose) · [Deutsch](DE-UO-Topic-client-ui#uo-textclose) · [Français](FR-UO-Topic-client-ui#uo-textclose) · [Italiano](IT-UO-Topic-client-ui#uo-textclose) · [Español](ES-UO-Topic-client-ui#uo-textclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclose) · [日本語](JA-UO-Topic-client-ui#uo-textclose) · [한국어](KO-UO-Topic-client-ui#uo-textclose)

<a name="uo-textclose-signatures-c"></a>
### Signatures C#

```csharp
void UO.TextClose();
```

Ferme la fenêtre de texte locale, en enregistrant le tampon.

<a name="uo-textclose-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-textclose-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-textclose-comportement"></a>
### Comportement

- Définit _textWindowOpen=false et supprime le YokoTextWindowGump existant. La liste _textWindow n'est pas effacée ; TextOpen affichera à nouveau ses lignes.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

<a name="uo-textclose-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-textclose-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="uo-textclose-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Ferme la fenêtre de texte locale, en enregistrant le tampon.

```csharp
UO.TextClose();
```

<a name="uo-textclose-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Définit _textWindowOpen=false et supprime le YokoTextWindowGump existant. La liste _textWindow n'est pas effacée ; TextOpen affichera à nouveau ses lignes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="uo-textclose-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclose-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](FR-Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](FR-Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uo-textopen) · [Русский](RU-UO-Topic-client-ui#uo-textopen) · [English](EN-UO-Topic-client-ui#uo-textopen) · [Deutsch](DE-UO-Topic-client-ui#uo-textopen) · [Français](FR-UO-Topic-client-ui#uo-textopen) · [Italiano](IT-UO-Topic-client-ui#uo-textopen) · [Español](ES-UO-Topic-client-ui#uo-textopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textopen) · [日本語](JA-UO-Topic-client-ui#uo-textopen) · [한국어](KO-UO-Topic-client-ui#uo-textopen)

<a name="uo-textopen-signatures-c"></a>
### Signatures C#

```csharp
void UO.TextOpen();
```

Ouvre une fenêtre de texte locale.

<a name="uo-textopen-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-textopen-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-textopen-comportement"></a>
### Comportement

- Stocke _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Le tampon n'est pas effacé ; la réouverture affiche les lignes accumulées.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

<a name="uo-textopen-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-textopen-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="uo-textopen-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Ouvre une fenêtre de texte locale.

```csharp
UO.TextOpen();
```

<a name="uo-textopen-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Stocke _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Le tampon n'est pas effacé ; la réouverture affiche les lignes accumulées.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="uo-textopen-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textopen-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](FR-Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](FR-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uo-textprint) · [Русский](RU-UO-Topic-client-ui#uo-textprint) · [English](EN-UO-Topic-client-ui#uo-textprint) · [Deutsch](DE-UO-Topic-client-ui#uo-textprint) · [Français](FR-UO-Topic-client-ui#uo-textprint) · [Italiano](IT-UO-Topic-client-ui#uo-textprint) · [Español](ES-UO-Topic-client-ui#uo-textprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textprint) · [日本語](JA-UO-Topic-client-ui#uo-textprint) · [한국어](KO-UO-Topic-client-ui#uo-textprint)

<a name="uo-textprint-signatures-c"></a>
### Signatures C#

```csharp
void UO.TextPrint(object? text);
```

Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

<a name="uo-textprint-paramètres"></a>
### Paramètres

- `text` — Envoyez du texte via ToString ; enregistré comme transmis.

<a name="uo-textprint-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-textprint-comportement"></a>
### Comportement

- A la limite, MaxTextWindowLines=2000 supprime les anciennes lignes, puis ajoute du texte ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas UO.Print dans le log et ce n'est pas un discours au serveur.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

<a name="uo-textprint-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-textprint-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="uo-textprint-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

```csharp
UO.TextPrint("Example");
```

<a name="uo-textprint-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- A la limite, MaxTextWindowLines=2000 supprime les anciennes lignes, puis ajoute du texte ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas UO.Print dans le log et ce n'est pas un discours au serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="uo-textprint-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textprint-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**Paramètres:** `text` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](FR-Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](FR-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uo-updatefigure) · [Русский](RU-UO-Topic-client-ui#uo-updatefigure) · [English](EN-UO-Topic-client-ui#uo-updatefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-updatefigure) · [Français](FR-UO-Topic-client-ui#uo-updatefigure) · [Italiano](IT-UO-Topic-client-ui#uo-updatefigure) · [Español](ES-UO-Topic-client-ui#uo-updatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-updatefigure) · [日本語](JA-UO-Topic-client-ui#uo-updatefigure) · [한국어](KO-UO-Topic-client-ui#uo-updatefigure)

<a name="uo-updatefigure-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

Remplace la description d'une figure de carte locale existante.

<a name="uo-updatefigure-paramètres"></a>
### Paramètres

- `figureID` - int ID dans l'état. MapFigures reçu par AddFigure. Inconnu ID donne 0.
- `figure` — Tableau ou chaîne avec | : [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Premiers champs numériques 9 minimum ; worldNum est la carte actuelle par défaut, le texte est vide par défaut.
- `figure[0] (kind)` - le type doit être 0..4, coord - 0..1, FigureID - positif. WorldMapGump.SetYokoMapFigure renvoie 0 lorsque ces limites sont violées.
- `figure[1] (coord)` - le type doit être 0..4, coord - 0..1, FigureID - positif. WorldMapGump.SetYokoMapFigure renvoie 0 lorsque ces limites sont violées.

<a name="uo-updatefigure-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 - l'analyse a réussi et le pont a été établi. SetMapFigure a renvoyé un résultat non nul, après quoi l'enregistrement a été mis à jour ; 0 - non ID, erreur de structure/champ de texte numérique ou échec du pont.

<a name="uo-updatefigure-comportement"></a>
### Comportement

- TryMapFigureArg accepte Array ou |string. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.
- Si le pont échoue, l'entrée d'exécution existante n'est pas remplacée. En cas de succès, enregistre SerializeMapFigure avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.
- genre : 0 ligne, 1 ellipse (32 segment de contour), 2 contour rectangle, 3 flèche, 4 texte. coord=0 — coordonnées mondiales avec conversion en carte, coord=1 — pixels relatifs à la zone de dessin de la carte. x1/y1 et x2/y2 - extrémités/limites ; pour le monde, la flèche x2=y2=0 définit le début du joueur et l'objectif de x1/y1. couleur — 0x00BBGGRR (rouge mineur byte), couleur du contour. brushColor/brushStyle sont sauvegardés, mais le rendu ne les lit pas : il n'y a pas de remplissage. worldNum<0 s'affiche sur n'importe quelle carte, sinon uniquement celle spécifiée. Le texte est dessiné au premier point (+3 pixels pour les formes non textuelles) dans la police de la carte, et non dans la couleur du contour.
- WorldMapGump stocke les images dans le dictionnaire statique du processus. Les scripts/chats/macros réguliers d'un monde/profil utilisent un GetPersistentState commun et un compteur ID ; Les processus Individual Manager ne partagent pas de dessins. World.Clear/YokoScripts.Clear et l'état du profil de chargement n'effacent ni ne restaurent ce dictionnaire (le chargeur restaure uniquement UserStatics). Par conséquent, les dessins peuvent survivre à un changement de monde/de profil dans le même processus, en tenant compte de worldNum ; le nouvel état peut mettre à nouveau l'accent sur un dessin ID déjà existant. ClearFigures efface explicitement les dessins et les enregistrements d'état actuel. Succès - écriture/suppression de données, pas de preuve d'affichage.

<a name="uo-updatefigure-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-updatefigure-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="uo-updatefigure-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Remplace la description d'une figure de carte locale existante.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="uo-updatefigure-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- TryMapFigureArg accepte Array ou |string. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updatefigure-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Si le pont échoue, l'entrée d'exécution existante n'est pas remplacée. En cas de succès, enregistre SerializeMapFigure avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updatefigure-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**Paramètres:** `figureID` (Any), `figure` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](FR-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](FR-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](FR-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
