# UO.LowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie l'index de journal minimum disponible.

## Syntaxe exacte

```text
UO.LowJournal() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer - 0 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'index 0 est la ligne la plus récente, l'index maximum est la plus ancienne. Il s'agit de la limite de l'index, pas du nombre de correspondances.

## Comportement

- Les nouveaux messages et le nettoyage changent les limites. L'ordre ici est Journal(0) du nouvel enregistrement à l'ancien.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie l'index de journal minimum disponible.

Formulaires enregistrés :
```text
UO.LowJournal() -> Any
```

Les nouveaux messages et le nettoyage changent les limites. L'ordre ici est Journal(0) du nouvel enregistrement à l'ancien.

Fragment testé C# :
```csharp
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoire principal : 

Fragment testé C# :
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `JournalEntryCount`.

Integer - 0 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'index 0 est la ligne la plus récente, l'index maximum est la plus ancienne. Il s'agit de la limite de l'index, pas du nombre de correspondances.


## Exemples

### Vérifier les entrées

```vb
# Vérifier les entrées
#
# Renvoie l'index de journal minimum disponible.
#
# Integer - 0 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'index 0 est la ligne la plus récente,
# indice maximum - le plus ancien. Il s'agit de la limite de l'index, pas du nombre de correspondances.

SUB Main()
    # Une limite négative signifie un tampon vide.
    # Si le tampon n'est pas vide, Journal(0) lit une nouvelle entrée.

    IF UO.LowJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Une limite négative signifie un tampon vide.
- Si le tampon n'est pas vide, Journal(0) lit une nouvelle entrée.

### Nombre de lignes disponibles

```vb
# Nombre de lignes disponibles
#
# Renvoie l'index de journal minimum disponible.
#
# Integer - 0 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'index 0 est la ligne la plus récente,
# indice maximum - le plus ancien. Il s'agit de la limite de l'index, pas du nombre de correspondances.

SUB Main()
    # HighJournal=-1 lorsque le journal est vide, donc total=0. LowJournal décrit la limite inférieure, et non
    # nombre de lignes.
    # Il s'agit du nombre total de lignes stockées localement ; LineCount fait référence à la dernière recherche.

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**Explication des paramètres et du déroulement:**

- HighJournal=-1 lorsque le journal est vide, donc total=0. LowJournal décrit la limite inférieure, pas le nombre de lignes.
- Il s'agit du nombre total de lignes stockées localement ; LineCount fait référence à la dernière recherche.

### Lire la ligne sur la bordure

```vb
# Lire la ligne sur la bordure
#
# Renvoie l'index de journal minimum disponible.
#
# Integer - 0 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'index 0 est la ligne la plus récente,
# indice maximum - le plus ancien. Il s'agit de la limite de l'index, pas du nombre de correspondances.

SUB Main()
    # index est transféré directement vers Journal, sans en soustraire un.
    # L'index peut changer avec les messages entrants ; Le tampon n'est pas gelé entre les appels.

    VAR index = UO.LowJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- index est transféré directement vers Journal, sans en soustraire un.
- L'index peut changer avec les messages entrants ; Le tampon n'est pas gelé entre les appels.

---

[ru](API-UO-LowJournal) · [en](API-UO-LowJournal-en) · [uk](API-UO-LowJournal-uk) · [de](API-UO-LowJournal-de) · [fr](API-UO-LowJournal-fr) · [it](API-UO-LowJournal-it) · [es](API-UO-LowJournal-es) · [zh-tw](API-UO-LowJournal-zh-tw) · [ja](API-UO-LowJournal-ja) · [ko](API-UO-LowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
