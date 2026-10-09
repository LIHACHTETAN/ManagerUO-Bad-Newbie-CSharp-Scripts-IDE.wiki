# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le texte de la dernière entrée du journal local.

## Syntaxe exacte

```text
UO.LastJournalMessage() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient du texte vide.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Met à jour la sélection et les champs de Line* de la même manière que Journal(0).
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le texte de la dernière entrée du journal local.

Formulaires enregistrés :
```text
UO.LastJournalMessage() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Met à jour la sélection et les champs de Line* de la même manière que Journal(0).

Fragment testé C# :
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetJournalText`.

String — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient du texte vide.


## Exemples

### Lire et enregistrer du texte

```vb
# Lire et enregistrer du texte
#
# Lit le texte de la dernière entrée du journal local.
#
# String — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient une chaîne vide
# texte.

SUB Main()
    # Il n’y a pas d’arguments ; text copie la dernière ligne actuelle.
    # L'impression après lecture peut elle-même devenir le dernier message.

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; text copie la dernière ligne actuelle.
- L'impression après lecture peut elle-même devenir le dernier message.

### Vérifier la sous-chaîne

```vb
# Vérifier la sous-chaîne
#
# Lit le texte de la dernière entrée du journal local.
#
# String — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient une chaîne vide
# texte.

SUB Main()
    # InStr renvoie la position de 1 ou 0. Seule la dernière ligne est vérifiée.
    # Pour effectuer une recherche dans l'intégralité du magazine, utilisez InJournal.

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- InStr renvoie la position de 1 ou 0. Seule la dernière ligne est vérifiée.
- Pour effectuer une recherche dans l'intégralité du magazine, utilisez InJournal.

### Comparer avec le résultat de la recherche

```vb
# Comparer avec le résultat de la recherche
#
# Lit le texte de la dernière entrée du journal local.
#
# String — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient une chaîne vide
# texte.

SUB Main()
    # matched est enregistré jusqu'à ce que latest soit lu, il ne change donc pas avec une nouvelle sélection.
    # Le dernier message peut être différent de celui trouvé ; found > 0 signifie une recherche réussie.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Explication des paramètres et du déroulement:**

- matched est enregistré jusqu'à ce que latest soit lu, il ne change donc pas avec une nouvelle sélection.
- Le dernier message peut être différent de celui trouvé ; found > 0 signifie une recherche réussie.

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
