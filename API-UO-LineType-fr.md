# UO.LineType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie la catégorie de texte de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.LineType() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer - catégorie client TextType : 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Pas le choix 0. Il s'agit d'une catégorie d'affichage, et non de serial, ni de graphic, ni de MessageType.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie la catégorie de texte de l'entrée de journal sélectionnée.

Formulaires enregistrés :
```text
UO.LineType() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer - catégorie client TextType : 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Pas le choix 0. Il s'agit d'une catégorie d'affichage, et non de serial, ni de graphic, ni de MessageType.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie la catégorie de texte de l'entrée de journal sélectionnée.
#
# Integer - catégorie client TextType : 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Pas le choix
# 0. Il s'agit d'une catégorie d'affichage, et non de serial, ni de graphic, ni de MessageType.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres seulement après une réussite
    # recherche.
    # Integer - catégorie client TextType : 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Pas le choix
    # 0. Il s'agit d'une catégorie d'affichage, et non de serial, ni de graphic, ni de MessageType.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineType()
        UO.Print('Text category: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- Integer - catégorie client TextType : 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Pas le choix 0. Il s'agit d'une catégorie d'affichage, et non de serial, ni de graphic, ni de MessageType.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie la catégorie de texte de l'entrée de journal sélectionnée.
#
# Integer - catégorie client TextType : 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Pas le choix
# 0. Il s'agit d'une catégorie d'affichage, et non de serial, ni de graphic, ni de MessageType.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineType()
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
# Renvoie la catégorie de texte de l'entrée de journal sélectionnée.
#
# Integer - catégorie client TextType : 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Pas le choix
# 0. Il s'agit d'une catégorie d'affichage, et non de serial, ni de graphic, ni de MessageType.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie
    # le champ requis.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-LineType) · [en](API-UO-LineType-en) · [uk](API-UO-LineType-uk) · [de](API-UO-LineType-de) · [fr](API-UO-LineType-fr) · [it](API-UO-LineType-it) · [es](API-UO-LineType-es) · [zh-tw](API-UO-LineType-zh-tw) · [ja](API-UO-LineType-ja) · [ko](API-UO-LineType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
