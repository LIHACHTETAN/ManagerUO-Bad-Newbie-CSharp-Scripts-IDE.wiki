# UO.LineTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.

## Syntaxe exacte

```text
UO.LineTime() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Decimal — OLE Automation Date, nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Pas le choix 0. Il ne s'agit pas de millisecondes Now() ni de la totalité de Unix timestamp. La différence entre deux de ces marques est multipliée par 86400000 en millisecondes.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas la recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.

Formulaires enregistrés :
```text
UO.LineTime() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Decimal — OLE Automation Date, nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Pas le choix 0. Il ne s'agit pas de millisecondes Now() ni de la totalité de Unix timestamp. La différence entre deux de ces marques est multipliée par 86400000 en millisecondes.


## Exemples

### Lire le champ après la recherche

```vb
# Lire le champ après la recherche
#
# Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.
#
# Decimal — OLE Automation Date, le nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Sans
# sélectionnez 0. Il ne s'agit pas de millisecondes Now() ni de la totalité de Unix timestamp. La différence entre deux de ces marques
# multiplié par 86400000 pour les millisecondes.

SUB Main()
    # notice est un exemple du texte recherché. Getter est appelé sans paramètres seulement après une réussite
    # recherche.
    # Decimal — OLE Automation Date, le nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Sans
    # sélectionnez 0. Il ne s'agit pas de millisecondes Now() ni de la totalité de Unix timestamp. La différence entre deux de ces marques
    # multiplié par 86400000 pour les millisecondes.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTime()
        UO.Print('OLE date: ' + STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- notice est un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- Decimal — OLE Automation Date, nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Pas le choix 0. Il ne s'agit pas de millisecondes Now() ni de la totalité de Unix timestamp. La différence entre deux de ces marques est multipliée par 86400000 en millisecondes.

### Lire le champ d'une ligne spécifique

```vb
# Lire le champ d'une ligne spécifique
#
# Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.
#
# Decimal — OLE Automation Date, le nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Sans
# sélectionnez 0. Il ne s'agit pas de millisecondes Now() ni de la totalité de Unix timestamp. La différence entre deux de ces marques
# multiplié par 86400000 pour les millisecondes.

SUB Main()
    # Journal(0) sélectionne une nouvelle entrée. index et value sont lus avant Print.
    # Le contrôle index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTime()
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
# Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.
#
# Decimal — OLE Automation Date, le nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Sans
# sélectionnez 0. Il ne s'agit pas de millisecondes Now() ni de la totalité de Unix timestamp. La différence entre deux de ces marques
# multiplié par 86400000 pour les millisecondes.

SUB Main()
    # La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie
    # le champ requis.
    # Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTime()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première recherche sélectionne success, la seconde remplace ou réinitialise la sélection. saved contient déjà une copie du champ obligatoire.
- Le VAR enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

---

[ru](API-UO-LineTime) · [en](API-UO-LineTime-en) · [uk](API-UO-LineTime-uk) · [de](API-UO-LineTime-de) · [fr](API-UO-LineTime-fr) · [it](API-UO-LineTime-it) · [es](API-UO-LineTime-es) · [zh-tw](API-UO-LineTime-zh-tw) · [ja](API-UO-LineTime-ja) · [ko](API-UO-LineTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
