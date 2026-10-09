# UO.HighJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie l'index de journal maximum disponible.

## Syntaxe exacte

```text
UO.HighJournal() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer — nombre de lignes moins 1 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'index 0 est la ligne la plus récente, l'index maximum est la plus ancienne. Il s'agit de la limite de l'index, pas du nombre de correspondances.

## Comportement

- Les nouveaux messages et le nettoyage changent les limites. L'ordre ici est Journal(0) du nouvel enregistrement à l'ancien.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie l'index de journal maximum disponible.

Formulaires enregistrés :
```text
UO.HighJournal() -> Any
```

Les nouveaux messages et le nettoyage changent les limites. L'ordre ici est Journal(0) du nouvel enregistrement à l'ancien.

Fragment testé C# :
```csharp
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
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

Integer — nombre de lignes moins 1 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'index 0 est la ligne la plus récente, l'index maximum est la plus ancienne. Il s'agit de la limite de l'index, pas du nombre de correspondances.


## Exemples

### Vérifier les entrées

```vb
# Vérifier les entrées
#
# Renvoie l'index de journal maximum disponible.
#
# Integer — nombre de lignes moins 1 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'indice 0 est
# la ligne la plus récente, l'index maximum est le plus ancien. Il s'agit de la limite de l'index, pas du nombre
# des coïncidences.

SUB Main()
    # Une limite négative signifie un tampon vide.
    # Si le tampon n'est pas vide, Journal(0) lit une nouvelle entrée.

    IF UO.HighJournal() >= 0 THEN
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
# Renvoie l'index de journal maximum disponible.
#
# Integer — nombre de lignes moins 1 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'indice 0 est
# la ligne la plus récente, l'index maximum est le plus ancien. Il s'agit de la limite de l'index, pas du nombre
# des coïncidences.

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
# Renvoie l'index de journal maximum disponible.
#
# Integer — nombre de lignes moins 1 pour un journal non vide, -1 pour un journal vide. Dans Basic, l'indice 0 est
# la ligne la plus récente, l'index maximum est le plus ancien. Il s'agit de la limite de l'index, pas du nombre
# des coïncidences.

SUB Main()
    # index est transféré directement vers Journal, sans en soustraire un.
    # L'index peut changer avec les messages entrants ; Le tampon n'est pas gelé entre les appels.

    VAR index = UO.HighJournal()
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

[ru](API-UO-HighJournal) · [en](API-UO-HighJournal-en) · [uk](API-UO-HighJournal-uk) · [de](API-UO-HighJournal-de) · [fr](API-UO-HighJournal-fr) · [it](API-UO-HighJournal-it) · [es](API-UO-HighJournal-es) · [zh-tw](API-UO-HighJournal-zh-tw) · [ja](API-UO-HighJournal-ja) · [ko](API-UO-HighJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
