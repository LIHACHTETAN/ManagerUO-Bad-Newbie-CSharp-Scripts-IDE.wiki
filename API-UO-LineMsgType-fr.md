# UO.LineMsgType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le type de message réseau de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.LineMsgType() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer - code MessageType : 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Pas le choix 0. Ces codes sont Classic UO ; ne les remplacez pas par des numéros différents d’exemples tiers.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie le type de message réseau de l'entrée de journal sélectionnée.

Formulaires enregistrés :
```text
UO.LineMsgType() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer - code MessageType : 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Pas le choix 0. Ces codes sont Classic UO ; ne les remplacez pas par des numéros différents d’exemples tiers.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie le type de message réseau de l'entrée de journal sélectionnée.
#
# Integer - code MessageType : 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. Pas le choix 0. Ce sont les codes Classic UO ; ne les remplacez pas par des numéros différents provenant de tiers
# exemples.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres seulement après une réussite
    # recherche.
    # Integer - code MessageType : 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
    # Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
    # Party. Pas le choix 0. Ce sont les codes Classic UO ; ne les remplacez pas par des numéros différents provenant de tiers
    # exemples.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineMsgType()
        UO.Print('Message type: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- Integer - code MessageType : 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Pas le choix 0. Ces codes sont Classic UO ; ne les remplacez pas par des numéros différents d’exemples tiers.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie le type de message réseau de l'entrée de journal sélectionnée.
#
# Integer - code MessageType : 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. Pas le choix 0. Ce sont les codes Classic UO ; ne les remplacez pas par des numéros différents provenant de tiers
# exemples.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineMsgType()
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
# Renvoie le type de message réseau de l'entrée de journal sélectionnée.
#
# Integer - code MessageType : 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. Pas le choix 0. Ce sont les codes Classic UO ; ne les remplacez pas par des numéros différents provenant de tiers
# exemples.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie
    # le champ requis.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineMsgType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-LineMsgType) · [en](API-UO-LineMsgType-en) · [uk](API-UO-LineMsgType-uk) · [de](API-UO-LineMsgType-de) · [fr](API-UO-LineMsgType-fr) · [it](API-UO-LineMsgType-it) · [es](API-UO-LineMsgType-es) · [zh-tw](API-UO-LineMsgType-zh-tw) · [ja](API-UO-LineMsgType-ja) · [ko](API-UO-LineMsgType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
