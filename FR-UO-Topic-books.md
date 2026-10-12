[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Livres

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Lecture et édition de livres de jeux : titre, pages et texte. Consultez la carte pour connaître les numéros de page valides et l'effet d'enregistrement.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Read Page | [UO.BookGetPageText](FR-UO-Topic-books#uo-bookgetpagetext) |
| Set Page | [UO.BookSetPageText](FR-UO-Topic-books#uo-booksetpagetext) |
| Set Header | [UO.BookSetHeader](FR-UO-Topic-books#uo-booksetheader) |
| Set Text | [UO.BookSetText](FR-UO-Topic-books#uo-booksettext) |
| Clear Text | [UO.BookClearText](FR-UO-Topic-books#uo-bookcleartext) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Pages de livre

[UO.BookGetPageText](FR-UO-Topic-books#uo-bookgetpagetext) · [UO.BookSetPageText](FR-UO-Topic-books#uo-booksetpagetext) · [UO.BookSetHeader](FR-UO-Topic-books#uo-booksetheader) · [UO.BookSetText](FR-UO-Topic-books#uo-booksettext) · [UO.BookClearText](FR-UO-Topic-books#uo-bookcleartext)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.BookGetPageText

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-books#uo-bookgetpagetext)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-books#uo-booksetpagetext)

```csharp
UO.BookSetPageText(2, "Camp A");
```

## Référence complète des commandes

---

<a name="uo-bookcleartext"></a>
## UO.BookClearText

[Українська](UO-Topic-books#uo-bookcleartext) · [Русский](RU-UO-Topic-books#uo-bookcleartext) · [English](EN-UO-Topic-books#uo-bookcleartext) · [Deutsch](DE-UO-Topic-books#uo-bookcleartext) · [Français](FR-UO-Topic-books#uo-bookcleartext) · [Italiano](IT-UO-Topic-books#uo-bookcleartext) · [Español](ES-UO-Topic-books#uo-bookcleartext) · [繁體中文](ZH-TW-UO-Topic-books#uo-bookcleartext) · [日本語](JA-UO-Topic-books#uo-bookcleartext) · [한국어](KO-UO-Topic-books#uo-bookcleartext)

<a name="uo-bookcleartext-signatures-c"></a>
### Signatures C#

```csharp
void UO.BookClearText();
```

Supprime le texte de toutes les pages d'un livre modifiable ouvert, en préservant le titre et l'auteur.

<a name="uo-bookcleartext-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-bookcleartext-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="uo-bookcleartext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.
- BookClearText envoie du texte vide pour chaque page. Cela détruit le texte précédent du livre ; utiliser sur votre copie éditée. Le titre et l'auteur restent les mêmes.

<a name="uo-bookcleartext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-bookcleartext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="uo-bookcleartext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookClearText();
```

<a name="uo-bookcleartext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="uo-bookcleartext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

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
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bookcleartext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](FR-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bookgetpagetext"></a>
## UO.BookGetPageText

[Українська](UO-Topic-books#uo-bookgetpagetext) · [Русский](RU-UO-Topic-books#uo-bookgetpagetext) · [English](EN-UO-Topic-books#uo-bookgetpagetext) · [Deutsch](DE-UO-Topic-books#uo-bookgetpagetext) · [Français](FR-UO-Topic-books#uo-bookgetpagetext) · [Italiano](IT-UO-Topic-books#uo-bookgetpagetext) · [Español](ES-UO-Topic-books#uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Topic-books#uo-bookgetpagetext) · [日本語](JA-UO-Topic-books#uo-bookgetpagetext) · [한국어](KO-UO-Topic-books#uo-bookgetpagetext)

<a name="uo-bookgetpagetext-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.BookGetPageText(object? page);
```

Lit le texte d'une page du dernier livre ouvert.

<a name="uo-bookgetpagetext-paramètres"></a>
### Paramètres

- `page` — Numéro de page du livre 1, pas serial. La limite supérieure est le nombre de pages signalées par le serveur.

<a name="uo-bookgetpagetext-valeur-de-retour"></a>
### Valeur de retour

string — lignes de page séparées par un caractère de nouvelle ligne, sans lignes vides à la fin. Une chaîne vide est également renvoyée si le classeur n'est pas ouvert, si la page n'a pas encore été reçue ou si le numéro est incorrect. Cela ne signifie pas que la page existe ou est accessible en écriture.

<a name="uo-bookgetpagetext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.

<a name="uo-bookgetpagetext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-bookgetpagetext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-bookgetpagetext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bookgetpagetext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bookgetpagetext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bookgetpagetext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Paramètres:** `page` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](FR-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksetheader"></a>
## UO.BookSetHeader

[Українська](UO-Topic-books#uo-booksetheader) · [Русский](RU-UO-Topic-books#uo-booksetheader) · [English](EN-UO-Topic-books#uo-booksetheader) · [Deutsch](DE-UO-Topic-books#uo-booksetheader) · [Français](FR-UO-Topic-books#uo-booksetheader) · [Italiano](IT-UO-Topic-books#uo-booksetheader) · [Español](ES-UO-Topic-books#uo-booksetheader) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksetheader) · [日本語](JA-UO-Topic-books#uo-booksetheader) · [한국어](KO-UO-Topic-books#uo-booksetheader)

<a name="uo-booksetheader-signatures-c"></a>
### Signatures C#

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Spécifie le titre et l'auteur du livre modifiable ouvert.

<a name="uo-booksetheader-paramètres"></a>
### Paramètres

- `title` — Titre ; L'éditeur graphique et la commande enregistrent les premiers caractères 47.
- `author` — Auteur ; Les premiers caractères 29 sont enregistrés.

<a name="uo-booksetheader-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="uo-booksetheader-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.

<a name="uo-booksetheader-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-booksetheader-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="uo-booksetheader-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="uo-booksetheader-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="uo-booksetheader-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.
- La fonction auxiliaire est donnée dans son intégralité. Son true signifie effectuer uniquement une vérification et un appel locaux ; il ne renvoie pas de confirmation de l'enregistrement par le serveur.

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
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksetheader-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Paramètres:** `title` (Any), `author` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](FR-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksetpagetext"></a>
## UO.BookSetPageText

[Українська](UO-Topic-books#uo-booksetpagetext) · [Русский](RU-UO-Topic-books#uo-booksetpagetext) · [English](EN-UO-Topic-books#uo-booksetpagetext) · [Deutsch](DE-UO-Topic-books#uo-booksetpagetext) · [Français](FR-UO-Topic-books#uo-booksetpagetext) · [Italiano](IT-UO-Topic-books#uo-booksetpagetext) · [Español](ES-UO-Topic-books#uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksetpagetext) · [日本語](JA-UO-Topic-books#uo-booksetpagetext) · [한국어](KO-UO-Topic-books#uo-booksetpagetext)

<a name="uo-booksetpagetext-signatures-c"></a>
### Signatures C#

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Remplace le texte d'une page d'un livre modifiable ouvert.

<a name="uo-booksetpagetext-paramètres"></a>
### Paramètres

- `page` — Numéro de page du livre 1, pas serial. La limite supérieure est le nombre de pages signalées par le serveur.
- `text` — Texte. Les lignes sont séparées par Chr(10); Chr(13) est supprimé. Jusqu'à 10 lignes par page et 53 caractères par ligne. Le caractère nul est interdit.

<a name="uo-booksetpagetext-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="uo-booksetpagetext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.

<a name="uo-booksetpagetext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-booksetpagetext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="uo-booksetpagetext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="uo-booksetpagetext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksetpagetext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.
- La fonction auxiliaire est donnée dans son intégralité. Son true signifie effectuer uniquement une vérification et un appel locaux ; il ne renvoie pas de confirmation de l'enregistrement par le serveur.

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
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksetpagetext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Paramètres:** `page` (Any), `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](FR-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksettext"></a>
## UO.BookSetText

[Українська](UO-Topic-books#uo-booksettext) · [Русский](RU-UO-Topic-books#uo-booksettext) · [English](EN-UO-Topic-books#uo-booksettext) · [Deutsch](DE-UO-Topic-books#uo-booksettext) · [Français](FR-UO-Topic-books#uo-booksettext) · [Italiano](IT-UO-Topic-books#uo-booksettext) · [Español](ES-UO-Topic-books#uo-booksettext) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksettext) · [日本語](JA-UO-Topic-books#uo-booksettext) · [한국어](KO-UO-Topic-books#uo-booksettext)

<a name="uo-booksettext-signatures-c"></a>
### Signatures C#

```csharp
void UO.BookSetText(object? text);
```

Écrit le texte de la première page d'un livre modifiable ouvert.

<a name="uo-booksettext-paramètres"></a>
### Paramètres

- `text` — Texte. Les lignes sont séparées par Chr(10); Chr(13) est supprimé. Jusqu'à 10 lignes par page et 53 caractères par ligne. Le caractère nul est interdit.

<a name="uo-booksettext-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="uo-booksettext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.
- BookSetText : Chr(12) sépare explicitement les pages. Si Chr(12) n'est pas présent, toutes les lignes 10 forment une page. Les anciennes pages restantes ne sont pas effacées : pour les remplacer complètement, appelez d'abord BookClearText séparément. Le texte vide remplace uniquement la première page.

<a name="uo-booksettext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-booksettext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="uo-booksettext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksettext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksettext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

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
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksettext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Paramètres:** `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](FR-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
