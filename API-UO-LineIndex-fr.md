# UO.LineIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.

## Syntaxe exacte

```text
UO.LineIndex() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou que l'entrée sélectionnée a déjà été supprimée/expulsée. Ce n'est pas le résultat de InJournal : il n'est pas nécessaire de soustraire 1 de l'index.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- L'index est recalculé en fonction de l'identité de l'enregistrement. Les nouveaux messages l’augmentent. L'ancien index stocké n'est pas permanent ID ; GetFoundedText est plus sûr pour le texte.
- Répertoire principal :  ; l'ordre des index est adapté à Basic : https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.

Formulaires enregistrés :
```text
UO.LineIndex() -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetFoundedTextIndex

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'index est recalculé en fonction de l'identité de l'enregistrement. Les nouveaux messages l’augmentent. L'ancien index enregistré n'est pas ID permanent ; GetFoundedText est plus sûr pour le texte.

Fragment testé C# :
```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetFoundedTextIndex`.

Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou que l'entrée sélectionnée a déjà été supprimée/expulsée. Ce n'est pas le résultat de InJournal : il n'est pas nécessaire de soustraire 1 de l'index.


## Exemples

### Index de l'enregistrement trouvé

```vb
# Index de l'enregistrement trouvé
#
# Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
#
# Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou sélectionné
# l'entrée a déjà été supprimée/expulsée. Ce n'est pas le résultat de InJournal : 1 n'a pas besoin d'être soustrait de l'index.

SUB Main()
    # Getter sans arguments lit la sélection du script actuel. 0 - nouvelle ligne, -1 - pas de ligne entrante
    # tampon actuel.
    # Le texte est extrait de l'entrée enregistrée afin que de nouveaux messages ne le remplacent pas.

    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.LineIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Getter sans arguments lit la sélection du script actuel. 0 - nouvelle ligne, -1 - aucune ligne dans le tampon actuel.
- Le texte est extrait de l'entrée enregistrée afin que de nouveaux messages ne le remplacent pas.

### Vérifier la lecture en avant

```vb
# Vérifier la lecture en avant
#
# Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
#
# Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou sélectionné
# l'entrée a déjà été supprimée/expulsée. Ce n'est pas le résultat de InJournal : 1 n'a pas besoin d'être soustrait de l'index.

SUB Main()
    # Journal(0) sélectionne la dernière entrée ; la vérification exclut un journal vide.
    # Un text vide est autorisé pour une entrée valide.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Journal(0) sélectionne la dernière entrée ; la vérification exclut un journal vide.
- Un text vide est autorisé pour une entrée valide.

### Mettre à jour l'index après avoir attendu

```vb
# Mettre à jour l'index après avoir attendu
#
# Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
#
# Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou sélectionné
# l'entrée a déjà été supprimée/expulsée. Ce n'est pas le résultat de InJournal : 1 n'a pas besoin d'être soustrait de l'index.

SUB Main()
    # L'attente de 100 ms permet l'arrivée de nouveaux messages. after retrouve la même entrée.
    # after peut augmenter ou devenir -1 une fois supprimé ; GetFoundedText contient toujours enregistré
    # texte.

    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.LineIndex()
        UO.Wait(100)
        VAR after = UO.LineIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'attente de 100 ms permet l'arrivée de nouveaux messages. after retrouve la même entrée.
- after peut augmenter ou devenir -1 une fois supprimé ; GetFoundedText contient toujours le texte enregistré.

---

[ru](API-UO-LineIndex) · [en](API-UO-LineIndex-en) · [uk](API-UO-LineIndex-uk) · [de](API-UO-LineIndex-de) · [fr](API-UO-LineIndex-fr) · [it](API-UO-LineIndex-it) · [es](API-UO-LineIndex-es) · [zh-tw](API-UO-LineIndex-zh-tw) · [ja](API-UO-LineIndex-ja) · [ko](API-UO-LineIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
