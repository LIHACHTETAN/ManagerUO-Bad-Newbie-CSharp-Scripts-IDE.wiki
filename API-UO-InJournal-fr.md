# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.

## Syntaxe exacte

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## Paramètres

- `pattern` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `Str` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `maxLinesOrIgnoreCase` — Uniquement sous la forme de deux arguments : -1 - l'intégralité du journal disponible, insensible à la casse ; 0 - ne cochez aucune ligne ; nombre positif - ne vérifiez pas plus que ce nombre de dernières lignes, sensible à la casse. Les autres valeurs négatives sont limitées à 0.
- `serial` — Le troisième argument et les suivants incluent la forme étendue. Le deuxième argument de ce formulaire est le serial numérique de l'auteur du message, et non graphic/type. -1 désactive le filtre ; 0 choisit serial=0. La chaîne Hex avec un nombre est également convertie en nombre ; le nom d'alias d'objet n'est pas autorisé ici.
- `color` — Le troisième argument de la forme étendue est le numérique UO hue ; -1 ou 0xFFFF désactive le filtre. 0 choisit hue=0. Ce n'est pas RGB.
- `startTime` — Étiquette de départ facultative Now(), Integer en millisecondes. Lorsqu'un endTime positif est spécifié, la valeur startTime=0 signifie le début de l'exécution. Si les deux marques sont manquantes/non positives, il n'y a pas de filtre temporel.
- `endTime` — Étiquette de fin facultative Now(), Integer en millisecondes. Absent ou 0 - heure actuelle. L’ordre des frontières positives n’est pas significatif. Le futur label est limité à l'heure actuelle.
- `newestOnly` — Boolean en option, FALSE par défaut. TRUE arrête la recherche après la première correspondance ; LineCount puis 0 ou 1. FALSE compte toutes les lignes correspondantes, en choisissant toujours la plus récente.
- `caseSensitive` — Forme étendue facultative Boolean, FALSE par défaut. TRUE est sensible à la casse. En revanche, le formulaire pattern uniquement est toujours sensible à la casse.

## Retour

Integer - 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1 est l'entrée la plus récente, 2 est la précédente). Ce n'est pas le nombre de correspondances ou serial. Découvrez result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Ce BASIC API utilise l'indice plus 1 ; zéro signifie aucune correspondance.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- La recherche n'attend pas de nouveau texte. Le modèle vide dans le InJournal actuel correspond à n'importe quelle chaîne, mais ne spécifie pas d'alternative ID ; pour vérifier les chaînes, utilisez HighJournal/LowJournal.
- La forme à deux arguments spécifie la limite/le registre, et non serial. Pour serial, il est obligatoire de transmettre également color. Le SetJournalLine à un argument peut limiter la zone de recherche.
- Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. InJournal

Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.

Formulaires enregistrés :
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InJournal`.

#### 2. InJournal

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La recherche n'attend pas de nouveau texte. Le modèle vide dans le InJournal actuel correspond à n'importe quelle chaîne, mais ne spécifie pas d'alternative ID ; pour vérifier les chaînes, utilisez HighJournal/LowJournal.

Fragment testé C# :
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InJournal`.

#### 3. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La forme à deux arguments spécifie la limite/le registre, et non serial. Pour serial, il est obligatoire de transférer également color. Le SetJournalLine à un argument peut limiter la zone de recherche.

Fragment testé C# :
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 4. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Fragment vérifié C# :
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 5. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Fragment vérifié C# :
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 6. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Fragment vérifié C# :
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

Integer - 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1 est l'entrée la plus récente, 2 est la précédente). Ce n'est pas le nombre de correspondances ou serial. Découvrez result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Ce BASIC API utilise l'indice plus 1 ; zéro signifie aucune correspondance.


## Exemples

### Vérifier le message en respectant la casse

```vb
# Vérifier le message en respectant la casse
#
# Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # pattern=You see est une sous-chaîne, la casse est importante. found=0 signifie absence.
    # Le texte est copié à partir de l'entrée trouvée ; l'arrivée d'un nouveau message ne le remplace pas.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- pattern=You see est une sous-chaîne, la casse est importante. found=0 signifie absence.
- Le texte est copié à partir de l'entrée trouvée ; l'arrivée d'un nouveau message ne le remplace pas.

### Les sélections multiples ne sont pas sensibles à la casse

```vb
# Les sélections multiples ne sont pas sensibles à la casse
#
# Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # Le deuxième argument -1 supprime la limite de ligne et désactive le respect de la casse.
    # outcome=0 pour success, 1 pour failed ; il s'agit du numéro de l'alternative, et non du ID de l'enceinte.

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le deuxième argument -1 supprime la limite de ligne et désactive le respect de la casse.
- outcome=0 pour success, 1 pour failed ; il s'agit du numéro de l'alternative, et non du ID de l'enceinte.

### Vérifiez uniquement les vingt dernières lignes

```vb
# Vérifiez uniquement les vingt dernières lignes
#
# Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # 20 - nombre maximum de lignes à vérifier, la casse est importante. matches - nombre de lignes appropriées dans
    # zone vérifiée.
    # found contient la position plus 1, et non matches. L'enregistrement du texte de diagnostic peut également
    # reconstituer le magazine.

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**Explication des paramètres et du déroulement:**

- 20 - nombre maximum de lignes à vérifier, la casse est importante. matches est le nombre de lignes correspondantes dans la zone cochée.
- found contient la position plus 1, et non matches. L'écriture d'un texte de diagnostic peut également être ajoutée au journal.

### Toutes les options avancées

```vb
# Toutes les options avancées
#
# Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # serial=0x00001234 - exemple de l'auteur, color=0x0044 - hue. Remplacez par de vraies valeurs.
    # started/endTime - marques en millisecondes.
    # TRUE arrête la recherche à la première ligne ; FALSE n'est pas sensible à la casse. En attente de 350 ms
    # séparément, InJournal lui-même n'attend pas.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- serial=0x00001234 - exemple de l'auteur, color=0x0044 - hue. Remplacez par de vraies valeurs. started/endTime - marques en millisecondes.
- TRUE arrête la recherche à la première ligne ; FALSE n'est pas sensible à la casse. 350 attend ms séparément, InJournal ne s'attend pas lui-même.

### Filtrer par heure uniquement

```vb
# Filtrer par heure uniquement
#
# Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # serial=-1 et color=-1 désactivent les deux filtres. Deux marqueurs limitent le temps.
    # newestOnly et caseSensitive sont omis : FALSE et FALSE. Sans correspondance, 0 est renvoyé.

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- serial=-1 et color=-1 désactivent les deux filtres. Deux marqueurs limitent le temps.
- newestOnly et caseSensitive sont omis : FALSE et FALSE. Sans correspondance, 0 est renvoyé.

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
