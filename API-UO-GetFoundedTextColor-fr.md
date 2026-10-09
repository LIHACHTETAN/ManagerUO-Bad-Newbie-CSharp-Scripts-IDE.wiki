# UO.GetFoundedTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie la couleur de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.GetFoundedTextColor() -> String
```

## Paramètres

Aucun paramètre.

## Retour

String - UO hue au format 0x0044 (chiffres 4 hex). Pas le choix - 0x0000 ; hue=0 est également acceptable pour le message. Ce n'est pas RGB.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetFoundedTextColor

Renvoie la couleur de l'entrée de journal sélectionnée. Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection. Getter n'exécute pas de recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche. Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetFoundedTextColor`.

Résultat de la commande externe : String - UO hue au format 0x0044 (4 hex-chiffres). Pas le choix - 0x0000 ; hue=0 est également acceptable pour le message. Ce n'est pas RGB.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie la couleur de l'entrée de journal sélectionnée.
#
# String - UO hue au format 0x0044 (chiffres 4 hex). Pas le choix - 0x0000 ; hue=0 est également
# acceptable pour le message. Ce n'est pas RGB.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après
    # une recherche réussie.
    # String - UO hue au format 0x0044 (chiffres 4 hex). Pas le choix - 0x0000 ; hue=0 est également
    # acceptable pour le message. Ce n'est pas RGB.

    # notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- String - UO hue au format 0x0044 (chiffres 4 hex). Pas le choix - 0x0000 ; hue=0 est également acceptable pour le message. Ce n'est pas RGB.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie la couleur de l'entrée de journal sélectionnée.
#
# String - UO hue au format 0x0044 (chiffres 4 hex). Pas le choix - 0x0000 ; hue=0 est également
# acceptable pour le message. Ce n'est pas RGB.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ
    # nul ou vide valide.

    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextColor()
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
# Renvoie la couleur de l'entrée de journal sélectionnée.
#
# String - UO hue au format 0x0044 (chiffres 4 hex). Pas le choix - 0x0000 ; hue=0 est également
# acceptable pour le message. Ce n'est pas RGB.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection.
    # saved contient déjà une copie du champ obligatoire.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de
    # messages.

    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-GetFoundedTextColor) · [en](API-UO-GetFoundedTextColor-en) · [uk](API-UO-GetFoundedTextColor-uk) · [de](API-UO-GetFoundedTextColor-de) · [fr](API-UO-GetFoundedTextColor-fr) · [it](API-UO-GetFoundedTextColor-it) · [es](API-UO-GetFoundedTextColor-es) · [zh-tw](API-UO-GetFoundedTextColor-zh-tw) · [ja](API-UO-GetFoundedTextColor-ja) · [ko](API-UO-GetFoundedTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
