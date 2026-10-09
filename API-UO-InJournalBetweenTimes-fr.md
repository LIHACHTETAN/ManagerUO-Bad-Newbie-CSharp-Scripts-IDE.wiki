# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.

## Syntaxe exacte

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## Paramètres

- `pattern` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `text` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `startTime` — Étiquette obligatoire Now() : Integer millisecondes à partir du début de runtime. 0 - début de l'exécution. Il ne s'agit pas de l'âge du dossier ni de la date fractionnaire LineTime.
- `endTime` — Étiquette de fin facultative Now(). En cas d'omission ou de non-positif, l'heure actuelle est utilisée. Les limites positives peuvent être transmises dans l’ordre inverse ; la limite future est limitée à l'heure actuelle.
- `limit` — Quatrième argument facultatif : -1 - aucune limite et insensible à la casse ; nombre positif : nombre maximum de lignes dans l'intervalle, sensible à la casse ; 0 et valeurs négatives sauf -1 - ne vérifiez pas les lignes.
- `maxLinesOrIgnoreCase` — Un autre nom pour le quatrième argument de limit dans l'enregistrement compatible est : -1 désactive la limite et la sensibilité à la casse, sinon la limite de lignes non négatives.

## Retour

Integer - 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1 est l'entrée la plus récente, 2 est la précédente). Ce n'est pas le nombre de correspondances ou serial. Découvrez result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Ce BASIC API utilise l'indice plus 1 ; zéro signifie aucune correspondance.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Les formulaires avec deux ou trois arguments sont sensibles à la casse. Les bordures sont incluses. Le calcul de l'intervalle ne met pas le script en pause.
- Ici, transmettez des étiquettes entières à Now(). LineTime renvoie une autre unité. Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. InJournalBetweenTimes

Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.

Formulaires enregistrés :
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les formulaires avec deux ou trois arguments sont sensibles à la casse. Les bordures sont incluses. Le calcul de l'intervalle ne met pas le script en pause.

Fragment testé C# :
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ici, transmettez des étiquettes entières à Now(). LineTime renvoie une autre unité. Répertoire principal : 

Fragment testé C# :
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ici, transmettez des étiquettes entières à Now(). LineTime renvoie une autre unité. Répertoire principal : 

Fragment testé C# :
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer - 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1 est l'entrée la plus récente, 2 est la précédente). Ce n'est pas le nombre de correspondances ou serial. Découvrez result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Ce BASIC API utilise l'indice plus 1 ; zéro signifie aucune correspondance.


## Exemples

### Vérifier les messages après l'action

```vb
# Vérifier les messages après l'action
#
# Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # started est enregistré jusqu'à UseSkill. endTime omis - jusqu'à l'heure actuelle ; hidden - exemple
    # texte du serveur.
    # Le cas est pris en compte. Le message ne prouve pas l'état actuel ; UO.Hidden() lit l'état
    # personnage.

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- started est enregistré jusqu'à UseSkill. endTime omis - jusqu'à l'heure actuelle ; hidden est un exemple de texte de serveur.
- Le cas est pris en compte. Le message ne prouve pas l'état actuel ; UO.Hidden() lit l'état du personnage.

### Intervalle fixe depuis le début

```vb
# Intervalle fixe depuis le début
#
# Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # startTime=0 — début de l'exécution ; ended est l'étiquette de fin enregistrée en millisecondes.
    # Les nouveaux messages après ended ne sont pas inclus. Les anciennes entrées avant le lancement de runtime sont également disponibles
    # intervalle.

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**Explication des paramètres et du déroulement:**

- startTime=0 — début de l'exécution ; ended est l'étiquette de fin enregistrée en millisecondes.
- Les nouveaux messages après ended ne sont pas inclus. Les anciens records avant le lancement de runtime sont également en dehors de l'intervalle.

### Alternatives insensibles aux intervalles et à la casse

```vb
# Alternatives insensibles aux intervalles et à la casse
#
# Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.
#
# Integer — 0, s'il n'y a pas de correspondance ; sinon, l'index actuel de la ligne correspondante la plus récente plus 1 (1
# - l'entrée la plus récente, 2 - la précédente). Ce n'est pas le nombre de correspondances ou serial. Vérifier
# result > 0. Pour le texte, utilisez GetFoundedText(), pour la quantité, utilisez LineCount(). Dans ce
# BASIC API l'index plus 1 est utilisé ; zéro signifie aucune correspondance.

SUB Main()
    # Le dernier -1 supprime la limite de lignes et désactive la casse. Le troisième argument est l'étiquette de fin,
    # pas un retard.
    # Résultat ID : 0 pour success, 1 pour failed. La vérification de found > 0 est requise.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le dernier -1 supprime la limite de lignes et désactive la casse. Le troisième argument est l'étiquette de fin, pas le délai.
- Résultat ID : 0 pour success, 1 pour failed. La vérification de found > 0 est requise.

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
