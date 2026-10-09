# UO.LineTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie la couleur numérique de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.LineTextColor() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer — UO hue de l'enregistrement sélectionné (0…65535) ; sans sélectionner 0. Zéro est acceptable comme couleur. Ce n'est ni RGB ni ID de l'auteur.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie la couleur numérique de l'entrée de journal sélectionnée.

Formulaires enregistrés :
```text
UO.LineTextColor() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "linetextcolor":
                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer — UO hue de l'enregistrement sélectionné (0…65535) ; sans sélectionner 0. Zéro est acceptable comme couleur. Ce n'est ni RGB ni ID de l'auteur.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie la couleur numérique de l'entrée de journal sélectionnée.
#
# Integer — UO hue de l'enregistrement sélectionné (0…65535) ; sans sélectionner 0. Zéro est acceptable comme couleur. Ce n'est pas RGB
# et non ID l'auteur.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres seulement après une réussite
    # recherche.
    # Integer — UO hue de l'enregistrement sélectionné (0…65535) ; sans sélectionner 0. Zéro est acceptable comme couleur. Ce n'est pas RGB
    # et non ID l'auteur.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- Integer — UO hue de l'enregistrement sélectionné (0…65535) ; sans sélectionner 0. Zéro est acceptable comme couleur. Ce n'est ni RGB ni ID de l'auteur.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie la couleur numérique de l'entrée de journal sélectionnée.
#
# Integer — UO hue de l'enregistrement sélectionné (0…65535) ; sans sélectionner 0. Zéro est acceptable comme couleur. Ce n'est pas RGB
# et non ID l'auteur.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextColor()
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
# Renvoie la couleur numérique de l'entrée de journal sélectionnée.
#
# Integer — UO hue de l'enregistrement sélectionné (0…65535) ; sans sélectionner 0. Zéro est acceptable comme couleur. Ce n'est pas RGB
# et non ID l'auteur.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie
    # le champ requis.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-LineTextColor) · [en](API-UO-LineTextColor-en) · [uk](API-UO-LineTextColor-uk) · [de](API-UO-LineTextColor-de) · [fr](API-UO-LineTextColor-fr) · [it](API-UO-LineTextColor-it) · [es](API-UO-LineTextColor-es) · [zh-tw](API-UO-LineTextColor-zh-tw) · [ja](API-UO-LineTextColor-ja) · [ko](API-UO-LineTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
