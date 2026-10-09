# UO.GetFoundedTextIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.

## Syntaxe exacte

```text
UO.GetFoundedTextIndex() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou que l'entrée sélectionnée a déjà été supprimée/expulsée. Ce n'est pas le résultat de InJournal : il n'est pas nécessaire de soustraire 1 de l'index.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- L'index est recalculé en fonction de l'identité de l'enregistrement. Les nouveaux messages l’augmentent. L'ancien index stocké n'est pas permanent ID ; GetFoundedText est plus sûr pour le texte.
- Répertoire principal :  ; l'ordre des index est adapté à Basic : https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetFoundedTextIndex

Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal. Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection. L'index est recalculé en fonction de l'identité de l'enregistrement. Les nouveaux messages l’augmentent. L'ancien index enregistré n'est pas permanent ID ; GetFoundedText est plus sûr pour le texte. Répertoire principal :  ; l'ordre d'index est adapté à Basic : https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetFoundedTextIndex`.

Résultat de la commande externe : Integer - index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou que l'entrée sélectionnée a déjà été supprimée/expulsée. Ce n'est pas le résultat de InJournal : il n'est pas nécessaire de soustraire 1 de l'index.


## Exemples

### Index de l'enregistrement trouvé

```vb
# Index de l'enregistrement trouvé
#
# Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
#
# Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix
# ou que l'entrée sélectionnée a déjà été supprimée/expulsée. Ce n'est pas le résultat de
# InJournal : il n'est pas nécessaire de soustraire 1 de l'index.

SUB Main()
    # Getter sans arguments lit la sélection du script actuel. 0 - nouvelle ligne, -1 - aucune ligne
    # dans le tampon actuel.
    # Le texte est extrait de l'entrée enregistrée afin que de nouveaux messages ne le remplacent
    # pas.

    # Getter sans arguments lit la sélection du script actuel. 0 - nouvelle ligne, -1 - aucune ligne dans le tampon actuel.
    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.GetFoundedTextIndex()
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
# Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix
# ou que l'entrée sélectionnée a déjà été supprimée/expulsée. Ce n'est pas le résultat de
# InJournal : il n'est pas nécessaire de soustraire 1 de l'index.

SUB Main()
    # Journal(0) sélectionne la dernière entrée ; la vérification exclut un journal vide.
    # Un text vide est autorisé pour une entrée valide.

    # Journal(0) sélectionne la dernière entrée ; la vérification exclut un journal vide.
    VAR text = UO.Journal(0)
    IF UO.GetFoundedTextIndex() >= 0 THEN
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
# Integer est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix
# ou que l'entrée sélectionnée a déjà été supprimée/expulsée. Ce n'est pas le résultat de
# InJournal : il n'est pas nécessaire de soustraire 1 de l'index.

SUB Main()
    # L'attente de 100 ms permet l'arrivée de nouveaux messages. after retrouve la même entrée.
    # after peut augmenter ou devenir -1 une fois supprimé ; GetFoundedText contient toujours le
    # texte enregistré.

    # L'attente de 100 ms permet l'arrivée de nouveaux messages. after retrouve la même entrée.
    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.GetFoundedTextIndex()
        UO.Wait(100)
        VAR after = UO.GetFoundedTextIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'attente de 100 ms permet l'arrivée de nouveaux messages. after retrouve la même entrée.
- after peut augmenter ou devenir -1 une fois supprimé ; GetFoundedText contient toujours le texte enregistré.

---

[ru](API-UO-GetFoundedTextIndex) · [en](API-UO-GetFoundedTextIndex-en) · [uk](API-UO-GetFoundedTextIndex-uk) · [de](API-UO-GetFoundedTextIndex-de) · [fr](API-UO-GetFoundedTextIndex-fr) · [it](API-UO-GetFoundedTextIndex-it) · [es](API-UO-GetFoundedTextIndex-es) · [zh-tw](API-UO-GetFoundedTextIndex-zh-tw) · [ja](API-UO-GetFoundedTextIndex-ja) · [ko](API-UO-GetFoundedTextIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
