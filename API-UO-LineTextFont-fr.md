# UO.LineTextFont

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie la police de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.LineTextFont() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer — UO font ID de l'enregistrement sélectionné (0...255 dans le client) ; sans sélectionner 0. Il s'agit de la police du jeu ID, et non de la taille de police IDE.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie la police de l'entrée de journal sélectionnée.

Formulaires enregistrés :
```text
UO.LineTextFont() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer — UO font ID de l'enregistrement sélectionné (0...255 dans le client) ; sans sélectionner 0. Il s'agit de la police du jeu ID, et non de la taille de police IDE.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie la police de l'entrée de journal sélectionnée.
#
# Integer — UO font ID de l'enregistrement sélectionné (0...255 dans le client) ; sans sélectionner 0. Il s'agit de la police de jeu ID,
# pas la taille de police IDE.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres seulement après une réussite
    # recherche.
    # Integer — UO font ID de l'enregistrement sélectionné (0...255 dans le client) ; sans sélectionner 0. Il s'agit de la police de jeu ID,
    # pas la taille de police IDE.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextFont()
        UO.Print('Font ID: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- Integer — UO font ID de l'enregistrement sélectionné (0...255 dans le client) ; sans sélectionner 0. Il s'agit de la police du jeu ID, et non de la taille de police IDE.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie la police de l'entrée de journal sélectionnée.
#
# Integer — UO font ID de l'enregistrement sélectionné (0...255 dans le client) ; sans sélectionner 0. Il s'agit de la police de jeu ID,
# pas la taille de police IDE.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextFont()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
- Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

### Enregistrer le champ avant la prochaine recherche

```vb
# Enregistrer le champ avant la prochaine recherche
#
# Renvoie la police de l'entrée de journal sélectionnée.
#
# Integer — UO font ID de l'enregistrement sélectionné (0...255 dans le client) ; sans sélectionner 0. Il s'agit de la police de jeu ID,
# pas la taille de police IDE.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie
    # le champ requis.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextFont()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-LineTextFont) · [en](API-UO-LineTextFont-en) · [uk](API-UO-LineTextFont-uk) · [de](API-UO-LineTextFont-de) · [fr](API-UO-LineTextFont-fr) · [it](API-UO-LineTextFont-it) · [es](API-UO-LineTextFont-es) · [zh-tw](API-UO-LineTextFont-zh-tw) · [ja](API-UO-LineTextFont-ja) · [ko](API-UO-LineTextFont-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
