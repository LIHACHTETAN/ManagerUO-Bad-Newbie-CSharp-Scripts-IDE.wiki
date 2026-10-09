# UO.LineName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.LineName() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String - le nom de l'auteur de l'entrée sélectionnée, par exemple System ou le nom du personnage ; chaîne vide sans sélection/sans nom. Un nom ne garantit pas le caractère unique d'un personnage.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.

Formulaires enregistrés :
```text
UO.LineName() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

String - le nom de l'auteur de l'entrée sélectionnée, par exemple System ou le nom du personnage ; chaîne vide sans sélection/sans nom. Un nom ne garantit pas le caractère unique d'un personnage.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.
#
# String - le nom de l'auteur de l'entrée sélectionnée, par exemple System ou le nom du personnage ; ligne vide sans
# choix/pas de nom. Un nom ne garantit pas le caractère unique d'un personnage.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres seulement après une réussite
    # recherche.
    # String - le nom de l'auteur de l'entrée sélectionnée, par exemple System ou le nom du personnage ; ligne vide sans
    # choix/pas de nom. Un nom ne garantit pas le caractère unique d'un personnage.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineName()
        UO.Print('Speaker: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- String - le nom de l'auteur de l'entrée sélectionnée, par exemple System ou le nom du personnage ; chaîne vide sans sélection/sans nom. Un nom ne garantit pas le caractère unique d'un personnage.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.
#
# String - le nom de l'auteur de l'entrée sélectionnée, par exemple System ou le nom du personnage ; ligne vide sans
# choix/pas de nom. Un nom ne garantit pas le caractère unique d'un personnage.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineName()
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
# Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.
#
# String - le nom de l'auteur de l'entrée sélectionnée, par exemple System ou le nom du personnage ; ligne vide sans
# choix/pas de nom. Un nom ne garantit pas le caractère unique d'un personnage.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie
    # le champ requis.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineName()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-LineName) · [en](API-UO-LineName-en) · [uk](API-UO-LineName-uk) · [de](API-UO-LineName-de) · [fr](API-UO-LineName-fr) · [it](API-UO-LineName-it) · [es](API-UO-LineName-es) · [zh-tw](API-UO-LineName-zh-tw) · [ja](API-UO-LineName-ja) · [ko](API-UO-LineName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
