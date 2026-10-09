# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le serial numérique de l'auteur de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.LineID() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer - 32-bit serial auteur. Pas le choix – 0. Le bit le plus significatif peut donner un nombre négatif en raison de signed Integer ; GetFoundedTextSerial conserve la représentation complète de hex. Ce n'est pas graphic/type.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie le serial numérique de l'auteur de l'entrée de journal sélectionnée.

Formulaires enregistrés :
```text
UO.LineID() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer - 32-bit serial auteur. Pas le choix – 0. Le bit le plus significatif peut donner un nombre négatif en raison de signed Integer ; GetFoundedTextSerial conserve la représentation complète de hex. Ce n'est pas graphic/type.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie le serial numérique de l'auteur de l'entrée de journal sélectionnée.
#
# Integer - 32-bit serial de l'auteur. Pas le choix – 0. Le bit de poids fort peut donner un nombre négatif
# en raison de signed Integer ; GetFoundedTextSerial conserve la représentation complète de hex. Ce n'est pas
# graphic/type.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres seulement après une réussite
    # recherche.
    # Integer - 32-bit serial de l'auteur. Pas le choix – 0. Le bit de poids fort peut donner un nombre négatif
    # en raison de signed Integer ; GetFoundedTextSerial conserve la représentation complète de hex. Ce n'est pas
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- Integer - 32-bit serial auteur. Pas le choix – 0. Le bit le plus significatif peut donner un nombre négatif en raison de signed Integer ; GetFoundedTextSerial conserve la représentation complète de hex. Ce n'est pas graphic/type.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie le serial numérique de l'auteur de l'entrée de journal sélectionnée.
#
# Integer - 32-bit serial de l'auteur. Pas le choix – 0. Le bit de poids fort peut donner un nombre négatif
# en raison de signed Integer ; GetFoundedTextSerial conserve la représentation complète de hex. Ce n'est pas
# graphic/type.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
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
# Renvoie le serial numérique de l'auteur de l'entrée de journal sélectionnée.
#
# Integer - 32-bit serial de l'auteur. Pas le choix – 0. Le bit de poids fort peut donner un nombre négatif
# en raison de signed Integer ; GetFoundedTextSerial conserve la représentation complète de hex. Ce n'est pas
# graphic/type.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie
    # le champ requis.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
