# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nombre de lignes correspondantes de la dernière recherche.

## Syntaxe exacte

```text
UO.LineCount() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer est le nombre d'enregistrements correspondants dans la dernière zone cochée. 0 s’il n’y a aucune correspondance ; avec newestOnly=TRUE pas plus que 1. Il ne s'agit pas du nombre de lignes dans l'ensemble du journal, ni du nombre d'occurrences d'une sous-chaîne dans un message, ni de la position du texte trouvé.

## Comportement

- La recherche prend en compte la limite, le temps, serial, hue et SetJournalLine à argument unique. Direct Journal/GetJournal ne recalcule pas le compteur. Le nettoyage le réinitialise. Le compteur appartient au pont du script courant.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le nombre de lignes correspondantes de la dernière recherche.

Formulaires enregistrés :
```text
UO.LineCount() -> Any
```

La recherche prend en compte la limite, le temps, serial, hue et SetJournalLine à argument unique. Direct Journal/GetJournal ne recalcule pas le compteur. Le nettoyage le réinitialise. Le compteur appartient au pont du script courant.

Fragment testé C# :
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoire principal : 

Fragment testé C# :
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `JournalMatchCount`.

Integer est le nombre d'enregistrements correspondants dans la dernière zone cochée. 0 s’il n’y a aucune correspondance ; avec newestOnly=TRUE pas plus que 1. Il ne s'agit pas du nombre de lignes dans l'ensemble du journal, ni du nombre d'occurrences d'une sous-chaîne dans un message, ni de la position du texte trouvé.


## Exemples

### Tous les matchs

```vb
# Tous les matchs
#
# Lit le nombre de lignes correspondantes de la dernière recherche.
#
# Integer est le nombre d'enregistrements correspondants dans la dernière zone cochée. 0 en l'absence
# coïncidences; avec newestOnly=TRUE pas plus que 1. Ce n'est pas le nombre de lignes du journal entier, ni le nombre
# occurrences de la sous-chaîne dans un message et non la position du texte trouvé.

SUB Main()
    # Recherchez sans limite et inscrivez-vous. Les lignes sont comptées, pas le nombre de ore à l'intérieur de la ligne.
    # result - position plus 1 ; matches - quantité séparée.

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**Explication des paramètres et du déroulement:**

- Recherchez sans limite et inscrivez-vous. Les lignes sont comptées, pas le nombre de ore à l'intérieur de la ligne.
- result - position plus 1 ; matches - quantité séparée.

### Matchs parmi les dix dernières lignes

```vb
# Matchs parmi les dix dernières lignes
#
# Lit le nombre de lignes correspondantes de la dernière recherche.
#
# Integer est le nombre d'enregistrements correspondants dans la dernière zone cochée. 0 en l'absence
# coïncidences; avec newestOnly=TRUE pas plus que 1. Ce n'est pas le nombre de lignes du journal entier, ni le nombre
# occurrences de la sous-chaîne dans un message et non la position du texte trouvé.

SUB Main()
    # 10 — nombre maximum de lignes à vérifier ; le cas est pris en compte.
    # Le numéro peut aller de 0 à 10, même s'il existe de nombreuses correspondances plus anciennes.

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**Explication des paramètres et du déroulement:**

- 10 — nombre maximum de lignes à vérifier ; le cas est pris en compte.
- Le numéro peut aller de 0 à 10, même s'il existe de nombreuses correspondances plus anciennes.

### Recherche de fin anticipée

```vb
# Recherche de fin anticipée
#
# Lit le nombre de lignes correspondantes de la dernière recherche.
#
# Integer est le nombre d'enregistrements correspondants dans la dernière zone cochée. 0 en l'absence
# coïncidences; avec newestOnly=TRUE pas plus que 1. Ce n'est pas le nombre de lignes du journal entier, ni le nombre
# occurrences de la sous-chaîne dans un message et non la position du texte trouvé.

SUB Main()
    # serial/color=-1, time=0/0 - les filtres sont désactivés. TRUE arrête la recherche au premier approprié
    # ligne.
    # checkedMatches est égal à 0 ou 1 et n'indique pas le nombre total de correspondances dans l'ensemble du journal.

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**Explication des paramètres et du déroulement:**

- serial/color=-1, time=0/0 - les filtres sont désactivés. TRUE arrête la recherche à la première ligne correspondante.
- checkedMatches est égal à 0 ou 1 et n'indique pas le nombre total de correspondances dans l'ensemble du journal.

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
