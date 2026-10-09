# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie l'horodatage en millisecondes de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.GetFoundedTextTimer() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer — moment d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). Les inscriptions avant le départ donnent 0. Pas le choix également 0 ; une marque de calendrier incorrecte donne -1. Ce n'est pas du temps passé ni des dixièmes de seconde UO.Timer().

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetFoundedTextTimer

Renvoie l'horodatage en millisecondes de l'entrée de journal sélectionnée. Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection. Getter n'exécute pas de recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche. Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetFoundedTextTimer`.

Résultat de la commande externe : Integer - moment d'enregistrement en millisecondes depuis le début de runtime, compatible avec Now(). Les inscriptions avant le départ donnent 0. Pas le choix également 0 ; une marque de calendrier incorrecte donne -1. Ce n'est pas du temps passé ni des dixièmes de seconde UO.Timer().


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie l'horodatage en millisecondes de l'entrée de journal sélectionnée.
#
# Integer — moment d'enregistrement en millisecondes à partir du début de runtime, compatible
# avec Now(). Les inscriptions avant le départ donnent 0. Pas le choix également 0 ; une marque
# de calendrier incorrecte donne -1. Ce n'est pas du temps passé ni des dixièmes de seconde
# UO.Timer().

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après
    # une recherche réussie.
    # Integer — moment d'enregistrement en millisecondes à partir du début de runtime, compatible
    # avec Now(). Les inscriptions avant le départ donnent 0. Pas le choix également 0 ; une marque
    # de calendrier incorrecte donne -1. Ce n'est pas du temps passé ni des dixièmes de seconde
    # UO.Timer().

    # notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- Integer — moment d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). Les inscriptions avant le départ donnent 0. Pas le choix également 0 ; une marque de calendrier incorrecte donne -1. Ce n'est pas du temps passé ni des dixièmes de seconde UO.Timer().

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie l'horodatage en millisecondes de l'entrée de journal sélectionnée.
#
# Integer — moment d'enregistrement en millisecondes à partir du début de runtime, compatible
# avec Now(). Les inscriptions avant le départ donnent 0. Pas le choix également 0 ; une marque
# de calendrier incorrecte donne -1. Ce n'est pas du temps passé ni des dixièmes de seconde
# UO.Timer().

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ
    # nul ou vide valide.

    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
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
# Renvoie l'horodatage en millisecondes de l'entrée de journal sélectionnée.
#
# Integer — moment d'enregistrement en millisecondes à partir du début de runtime, compatible
# avec Now(). Les inscriptions avant le départ donnent 0. Pas le choix également 0 ; une marque
# de calendrier incorrecte donne -1. Ce n'est pas du temps passé ni des dixièmes de seconde
# UO.Timer().

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection.
    # saved contient déjà une copie du champ obligatoire.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de
    # messages.

    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
