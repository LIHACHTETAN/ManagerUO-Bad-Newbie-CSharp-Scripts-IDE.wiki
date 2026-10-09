# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le texte de la dernière entrée du journal local.

## Syntaxe exacte

```text
UO.LastMessage() -> String
```

## Paramètres

Aucun paramètre.

## Retour

String — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient du texte vide.

## Comportement

- Ce getter lit la nouvelle entrée mais conserve la sélection précédente GetFoundedText/Line*. Pour sélectionner la dernière entrée, utilisez LastJournalMessage ou Journal(0).
- Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. LastMessage

Lit le texte de la dernière entrée du journal local.

Formulaires enregistrés :
```text
UO.LastMessage() -> String
```

Ce getter lit la nouvelle entrée mais conserve la sélection précédente GetFoundedText/Line*. Pour sélectionner la dernière entrée, utilisez LastJournalMessage ou Journal(0).

Fragment testé C# :
```csharp
public string LastMessage() => bridge.LastMessage();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `LastMessage`.

#### 2. LastMessage

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

Fragment testé C# :
```csharp
public string LastMessage() => GetJournalText(0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `LastMessage`.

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

    VAR text = UO.LastMessage()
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

    VAR text = UO.LastMessage()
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
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Explication des paramètres et du déroulement:**

- matched est enregistré jusqu'à ce que latest soit lu, il ne change donc pas avec une nouvelle sélection.
- Le dernier message peut être différent de celui trouvé ; found > 0 signifie une recherche réussie.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
