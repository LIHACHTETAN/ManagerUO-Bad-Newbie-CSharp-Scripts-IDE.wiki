# UO.GetFoundedTextSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie serial l'auteur de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.GetFoundedTextSerial() -> String
```

## Paramètres

Aucun paramètre.

## Retour

String - serial de l'auteur au format 0x00001234 (8 hex-chiffres). Pas le choix – 0x00000000. Ce n'est pas le type du sujet ni l'index de la revue.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetFoundedTextSerial

Renvoie serial l'auteur de l'entrée de journal sélectionnée. Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection. Getter n'exécute pas de recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche. Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextSerial() => selectedJournalEntry != null
            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetFoundedTextSerial`.

Le résultat de la commande externe : String - serial de l'auteur au format 0x00001234 (8 hex-chiffres). Pas le choix – 0x00000000. Ce n'est pas le type du sujet ni l'index de la revue.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie serial l'auteur de l'entrée de journal sélectionnée.
#
# String - serial de l'auteur au format 0x00001234 (8 hex-chiffres). Pas le choix – 0x00000000.
# Ce n'est pas le type du sujet ni l'index de la revue.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après
    # une recherche réussie.
    # String - serial de l'auteur au format 0x00001234 (8 hex-chiffres). Pas le choix – 0x00000000.
    # Ce n'est pas le type du sujet ni l'index de la revue.

    # notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- String - serial de l'auteur au format 0x00001234 (8 hex-chiffres). Pas le choix – 0x00000000. Ce n'est pas le type du sujet ni l'index de la revue.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie serial l'auteur de l'entrée de journal sélectionnée.
#
# String - serial de l'auteur au format 0x00001234 (8 hex-chiffres). Pas le choix – 0x00000000.
# Ce n'est pas le type du sujet ni l'index de la revue.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ
    # nul ou vide valide.

    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextSerial()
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
# Renvoie serial l'auteur de l'entrée de journal sélectionnée.
#
# String - serial de l'auteur au format 0x00001234 (8 hex-chiffres). Pas le choix – 0x00000000.
# Ce n'est pas le type du sujet ni l'index de la revue.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection.
    # saved contient déjà une copie du champ obligatoire.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de
    # messages.

    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextSerial()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-GetFoundedTextSerial) · [en](API-UO-GetFoundedTextSerial-en) · [uk](API-UO-GetFoundedTextSerial-uk) · [de](API-UO-GetFoundedTextSerial-de) · [fr](API-UO-GetFoundedTextSerial-fr) · [it](API-UO-GetFoundedTextSerial-it) · [es](API-UO-GetFoundedTextSerial-es) · [zh-tw](API-UO-GetFoundedTextSerial-zh-tw) · [ja](API-UO-GetFoundedTextSerial-ja) · [ko](API-UO-GetFoundedTextSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
